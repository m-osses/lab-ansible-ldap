# Runbook: unir un servidor Linux a Active Directory (realmd + SSSD)

Paso a paso para que los usuarios de un dominio de Active Directory puedan entrar a un
Linux (SSH y consola) con su usuario y contraseña de AD, con home automático y sudo
por grupo.

| Familia | Aplica a |
|---|---|
| **Debian / Ubuntu** | Debian 11, 12, 13 · Ubuntu 20.04, 22.04, 24.04 |
| **RHEL y derivados** | RHEL, Rocky, AlmaLinux, Oracle Linux 8, 9, 10 · Fedora |

Donde los comandos cambian según la distro hay dos bloques: **Debian/Ubuntu** y **RHEL**.
Todo se corre como root (`sudo -i`).

---

## Índice

1. [Datos que necesitás antes de empezar](#1-datos-que-necesitás-antes-de-empezar)
2. [Definir las variables](#2-definir-las-variables)
3. [Comprobar la red hacia los DCs](#3-comprobar-la-red-hacia-los-dcs)
4. [Hostname](#4-hostname)
5. [DNS](#5-dns)
6. [Instalar paquetes](#6-instalar-paquetes)
7. [Hora](#7-hora)
8. [Kerberos](#8-kerberos)
9. [Descubrir el dominio](#9-descubrir-el-dominio)
10. [Unirse al dominio](#10-unirse-al-dominio)
11. [Ajustar SSSD](#11-ajustar-sssd)
12. [Restringir quién puede entrar](#12-restringir-quién-puede-entrar)
13. [Crear el home en el primer login](#13-crear-el-home-en-el-primer-login)
14. [Sudo para un grupo de AD](#14-sudo-para-un-grupo-de-ad)
15. [SSH](#15-ssh)
16. [Verificar](#16-verificar)
- [Permisos de la cuenta de AD que hace el join](#permisos-de-la-cuenta-de-ad-que-hace-el-join)
- [Salir del dominio](#salir-del-dominio)
- [Problemas frecuentes](#problemas-frecuentes)

---

## Cómo funciona

| Pieza | Para qué |
|---|---|
| **DNS** | El Linux encuentra los DCs por registros SRV (`_ldap._tcp.<dominio>`, `_kerberos._tcp.<dominio>`). Sin el DNS del dominio no hay join |
| **Hora** | Kerberos rechaza la autenticación si los relojes difieren más de 5 minutos |
| **Kerberos** | Valida las contraseñas de los usuarios contra el DC |
| **realmd + adcli** | Hacen el join: crean la cuenta de equipo en AD y el keytab `/etc/krb5.keytab` |
| **SSSD** | Después del join resuelve usuarios y grupos de AD (LDAP) y autentica (Kerberos). Usa la **cuenta de equipo** del keytab, no la del usuario que hizo el join |
| **NSS / PAM** | Hacen que `id`, `getent`, `login`, `ssh` y `sudo` vean a los usuarios de SSSD |

La cuenta de AD que hace el join **se usa una sola vez**: no queda guardada en el
servidor ni hace falta para el día a día.

---

## 1. Datos que necesitás antes de empezar

Pedilos al equipo que administra AD:

| Dato | Ejemplo | Dónde se usa |
|---|---|---|
| Dominio DNS de AD | `corp.ejemplo.com` | Todo |
| Al menos dos DCs (IP) | `192.168.10.11`, `192.168.10.12` | DNS, hora, pruebas |
| OU donde se crean los equipos Linux | `OU=Linux,OU=Servidores,DC=corp,DC=ejemplo,DC=com` | Join |
| Cuenta con permiso para unir equipos a esa OU | `svc-linux-join` | Join (ver [permisos](#permisos-de-la-cuenta-de-ad-que-hace-el-join)) |
| Grupos de AD que pueden entrar | `linux-users`, `linux-admins` | Acceso |
| Grupo de AD con sudo | `linux-admins` | Sudo |
| Un usuario de prueba de esos grupos | `juan.perez` | Verificación |

Y en el servidor: acceso root y una forma de entrar que **no dependa de AD**
(usuario local con clave SSH, o consola), por si algo sale mal con sshd o PAM.

---

## 2. Definir las variables

Todos los comandos de este runbook usan estas variables. Cargalas en la shell de root
y dejala abierta hasta terminar:

```bash
export AD_DOMAIN="corp.ejemplo.com"                        # dominio DNS, en minúsculas
export AD_REALM="${AD_DOMAIN^^}"                           # realm Kerberos: el mismo en MAYÚSCULAS
export AD_DCS="192.168.10.11 192.168.10.12"                # IPs de los DCs, separadas por espacio
export AD_OU="OU=Linux,OU=Servidores,DC=corp,DC=ejemplo,DC=com"
export AD_JOIN_USER="svc-linux-join"
export AD_LOGIN_GROUPS="linux-users linux-admins"          # grupos que pueden entrar
export AD_SUDO_GROUP="linux-admins"
export AD_TEST_USER="juan.perez"
export HOST_SHORT="srv-app01"                              # nombre del equipo, máx. 15 caracteres
```

> Si un grupo tiene espacios en el nombre (`Linux Admins`), no uses las variables para
> ese grupo: escribilo entre comillas en cada comando. En sudoers el espacio va
> escapado: `%linux\ admins`.

---

## 3. Comprobar la red hacia los DCs

Puertos que el Linux tiene que poder abrir **hacia** los DCs:

| Puerto | Protocolo | Uso |
|---|---|---|
| 53 | TCP/UDP | DNS |
| 88 | TCP/UDP | Kerberos |
| 123 | UDP | NTP (si la hora viene de los DCs) |
| 389 | TCP/UDP | LDAP / CLDAP (búsqueda del DC) |
| 464 | TCP/UDP | Kerberos, cambio de contraseña (incluida la de la cuenta de equipo) |
| 636 | TCP | LDAPS (si se usa) |
| 3268 | TCP | Global Catalog |

No hace falta abrir nada **entrante** en el Linux para AD.

```bash
for dc in $AD_DCS; do
  for p in 53 88 389 464 3268; do
    timeout 3 bash -c "</dev/tcp/$dc/$p" 2>/dev/null \
      && echo "$dc:$p OK" || echo "$dc:$p CERRADO"
  done
done
```

Todo tiene que dar `OK`. Si algo está cerrado, hay un firewall entre el servidor y los
DCs: no sigas hasta resolverlo.

---

## 4. Hostname

El nombre corto del equipo se convierte en el nombre de la cuenta en AD (`SRV-APP01$`).

- **Máximo 15 caracteres** (límite NetBIOS). Si es más largo se recorta, y dos
  servidores con el mismo prefijo pueden terminar compartiendo la cuenta.
- Único en el dominio.
- El FQDN tiene que ser `<nombre>.<dominio de AD>`.

```bash
hostnamectl set-hostname "${HOST_SHORT}.${AD_DOMAIN}"
hostname -s      # srv-app01
hostname -f      # srv-app01.corp.ejemplo.com
```

Si `hostname -f` no devuelve el FQDN, revisá `/etc/hosts`: la línea de `127.0.1.1`
(Debian/Ubuntu) o la de la IP del servidor tiene que tener
`srv-app01.corp.ejemplo.com srv-app01`.

---

## 5. DNS

El servidor tiene que resolver con los **DCs** (o con un DNS que reenvíe la zona de AD
a ellos). Cómo se configura depende de quién maneja la red en tu distro.

**NetworkManager** (RHEL, Fedora, Ubuntu desktop):

```bash
nmcli connection show                                # nombre de la conexión, ej. "ens18"
CON="ens18"
nmcli connection modify "$CON" ipv4.dns "${AD_DCS}" ipv4.dns-search "${AD_DOMAIN}" ipv4.ignore-auto-dns yes
nmcli connection up "$CON"
```

**netplan** (Ubuntu server): en `/etc/netplan/*.yaml`, dentro de la interfaz:

```yaml
      nameservers:
        addresses: [192.168.10.11, 192.168.10.12]
        search: [corp.ejemplo.com]
```

y después `netplan apply`.

**ifupdown** (Debian sin NetworkManager): en `/etc/network/interfaces`, dentro de la
interfaz, `dns-nameservers 192.168.10.11 192.168.10.12` y `dns-search corp.ejemplo.com`
(requiere el paquete `resolvconf`), o directamente `/etc/resolv.conf` si nada lo regenera.

> Si el servidor toma la IP por DHCP y el DHCP ya entrega los DCs como DNS, no hay que tocar nada.

Comprobar:

```bash
host -t SRV _ldap._tcp."${AD_DOMAIN}"           # tiene que listar los DCs
host -t SRV _kerberos._tcp."${AD_DOMAIN}"
host "${AD_DOMAIN}"                              # las IPs de los DCs
```

(`host` viene en `bind9-host` o `dnsutils` en Debian/Ubuntu y en `bind-utils` en RHEL.)

**Si los SRV no aparecen, no sigas**: el join va a fallar con "Couldn't connect to
domain" o "No such realm found".

---

## 6. Instalar paquetes

**Debian/Ubuntu:**

```bash
apt update
DEBIAN_FRONTEND=noninteractive apt install -y \
    realmd sssd sssd-tools libnss-sss libpam-sss adcli \
    krb5-user samba-common-bin packagekit chrony
```

**RHEL / Rocky / Alma / Fedora:**

```bash
dnf install -y realmd sssd sssd-tools oddjob oddjob-mkhomedir adcli \
    krb5-workstation samba-common-tools chrony
```

| Paquete | Qué aporta |
|---|---|
| `realmd` | Comando `realm` (discover, join, leave, permit) |
| `adcli` | Crea la cuenta de equipo en AD y el keytab |
| `sssd`, `sssd-tools` | Demonio de identidad y `sssctl` para diagnosticar |
| `libnss-sss`, `libpam-sss` | (Debian/Ubuntu) integración con NSS y PAM; en RHEL vienen con `sssd` |
| `krb5-user` / `krb5-workstation` | `kinit` y `klist`, para probar Kerberos |
| `oddjob-mkhomedir` | (RHEL) crea el home en el primer login |
| `samba-common-bin` / `samba-common-tools` | `realm discover` los pide como dependencia |
| `packagekit` | (Debian/Ubuntu) realmd lo usa para comprobar paquetes. Si no lo instalás, usá `--install=/` en el join |
| `chrony` | Sincronización de hora |

---

## 7. Hora

Lo más seguro es tomar la hora de los DCs (el DC con el rol PDC es la referencia del dominio).

Ubicar el archivo de configuración de chrony:

```bash
CHRONY_CONF=$( [ -f /etc/chrony/chrony.conf ] && echo /etc/chrony/chrony.conf || echo /etc/chrony.conf )
echo "$CHRONY_CONF"
```

Comentar los `pool`/`server` que trae la distro y agregar los DCs:

```bash
cp "$CHRONY_CONF" "${CHRONY_CONF}.bak"
sed -i -E 's/^(pool|server) /# &/' "$CHRONY_CONF"
for dc in $AD_DCS; do echo "server $dc iburst"; done >> "$CHRONY_CONF"
systemctl enable --now chronyd 2>/dev/null || systemctl enable --now chrony
systemctl restart chronyd 2>/dev/null || systemctl restart chrony
```

Comprobar (puede tardar unos segundos en elegir fuente):

```bash
chronyc sources        # algún DC marcado con ^*
chronyc tracking       # "System time" en milisegundos, no en minutos
```

> Si en tu organización la hora viene de un NTP corporativo que también usan los DCs,
> podés dejar ese. Lo importante es que el Linux y los DCs estén a menos de 5 minutos.

---

## 8. Kerberos

```bash
cp /etc/krb5.conf /etc/krb5.conf.bak 2>/dev/null
cat > /etc/krb5.conf <<EOF
[libdefaults]
    default_realm = ${AD_REALM}
    dns_lookup_realm = false
    dns_lookup_kdc = true
    rdns = false
    ticket_lifetime = 24h
    renew_lifetime = 7d
    forwardable = true
    udp_preference_limit = 0

[domain_realm]
    .${AD_DOMAIN} = ${AD_REALM}
    ${AD_DOMAIN} = ${AD_REALM}
EOF
```

- `dns_lookup_kdc = true`: los KDC (los DCs) se encuentran por los registros SRV, no
  hay que listarlos a mano.
- `rdns = false`: no usar DNS inverso, que en muchas redes no está bien cargado.
- `udp_preference_limit = 0`: Kerberos por TCP; evita problemas con tickets grandes
  (usuarios en muchos grupos).
- **RHEL:** el `/etc/krb5.conf` original incluye `/etc/krb5.conf.d/` (crypto policies
  y SSSD). Agregá `includedir /etc/krb5.conf.d/` como primera línea del archivo nuevo.

Probar con el usuario de prueba (cualquier usuario del dominio sirve):

```bash
kinit "${AD_TEST_USER}@${AD_REALM}"     # el realm siempre en MAYÚSCULAS
klist                                   # krbtgt/CORP.EJEMPLO.COM@CORP.EJEMPLO.COM
kdestroy
```

Si `kinit` falla, el problema es DNS, hora o contraseña. Resolvelo antes de seguir: el
join no va a funcionar.

---

## 9. Descubrir el dominio

```bash
realm discover "${AD_DOMAIN}"
```

Tiene que mostrar algo así:

```
corp.ejemplo.com
  type: kerberos
  realm-name: CORP.EJEMPLO.COM
  domain-name: corp.ejemplo.com
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: ...
```

Si falta algún `required-package`, instalalo (o usá `--install=/` en el paso siguiente).

---

## 10. Unirse al dominio

```bash
realm join "${AD_DOMAIN}" \
    --membership-software=adcli \
    --client-software=sssd \
    --computer-ou="${AD_OU}" \
    --user="${AD_JOIN_USER}" \
    --verbose
```

- Pide la contraseña de `AD_JOIN_USER`. No queda guardada en el servidor.
- `--computer-ou`: la OU donde se crea la cuenta. La cuenta de join tiene que tener
  permisos **ahí**; sin esta opción va a `CN=Computers`.
- En imágenes sin PackageKit (cloud, mínimas), agregá `--install=/`. Si no, falla con
  "Necessary packages are not installed".
- **Sin interacción** (scripts, Ansible): pasá la contraseña por stdin, nunca como
  argumento (quedaría visible en `ps` y en el historial):
  `printf '%s' "$PASSWORD" | realm join ... --user="${AD_JOIN_USER}"`.

Qué hace por debajo:

1. Crea el objeto `CN=SRV-APP01,<AD_OU>` (o reusa uno pre-creado, ver más abajo).
2. Le pone una contraseña aleatoria, `dNSHostName` y los SPNs (`host/srv-app01`,
   `host/srv-app01.corp.ejemplo.com`, ...).
3. Escribe `/etc/krb5.keytab` con esa contraseña.
4. Genera `/etc/sssd/sssd.conf`, habilita SSSD y configura NSS y PAM.

Comprobar:

```bash
realm list                     # configured: kerberos-member
klist -k /etc/krb5.keytab      # entradas SRV-APP01$@REALM y host/...
systemctl is-active sssd       # active
```

---

## 11. Ajustar SSSD

`realm join` deja los usuarios como `juan.perez@corp.ejemplo.com` y el home en
`/home/juan.perez@corp.ejemplo.com`. Para usar nombres cortos (`juan.perez`):

```bash
cp /etc/sssd/sssd.conf /etc/sssd/sssd.conf.bak
sed -i -E \
    -e 's/^use_fully_qualified_names *=.*/use_fully_qualified_names = False/' \
    -e 's|^fallback_homedir *=.*|fallback_homedir = /home/%u|' \
    /etc/sssd/sssd.conf
```

Opciones útiles para agregar en la sección `[domain/<dominio>]` si las necesitás:

```ini
# Que el login siga funcionando si el DC no responde (credenciales cacheadas)
cache_credentials = True
# Shell para usuarios de AD que no tienen loginShell cargado
default_shell = /bin/bash
# Dominios grandes: no traer los miembros de cada grupo (login más rápido)
ignore_group_members = True
# Usar uidNumber/gidNumber de AD en lugar de calcular el UID desde el SID.
# Solo si esos atributos están cargados en AD.
# ldap_id_mapping = False
```

Aplicar:

```bash
chmod 600 /etc/sssd/sssd.conf
sssctl config-check
systemctl restart sssd
sss_cache -E
```

> Cambiar `use_fully_qualified_names` o `ldap_id_mapping` **después** de que los
> usuarios ya entraron cambia nombres o UIDs y deja homes con el dueño equivocado.
> Decidilo antes de abrir el acceso.

---

## 12. Restringir quién puede entrar

Por defecto, **cualquier** usuario del dominio puede entrar. Limitarlo a los grupos elegidos:

```bash
realm deny --all
realm permit -g ${AD_LOGIN_GROUPS}
```

Esto escribe `access_provider = simple` y `simple_allow_groups = ...` en `sssd.conf`:

```bash
grep -E 'access_provider|simple_allow' /etc/sssd/sssd.conf
```

Para permitir un usuario puntual: `realm permit juan.perez`. Para volver a abrirlo a
todos: `realm permit --all`.

---

## 13. Crear el home en el primer login

**Debian/Ubuntu:**

```bash
pam-auth-update --enable mkhomedir
grep mkhomedir /etc/pam.d/common-session       # pam_mkhomedir.so
```

**RHEL / Rocky / Alma / Fedora:**

```bash
authselect select sssd with-mkhomedir --force
systemctl enable --now oddjobd
authselect current                             # Profile ID: sssd, with-mkhomedir
```

---

## 14. Sudo para un grupo de AD

```bash
cat > /etc/sudoers.d/ad-admins <<EOF
# Grupos de AD con sudo (pide la contraseña del dominio)
%${AD_SUDO_GROUP} ALL=(ALL:ALL) ALL
EOF
chmod 0440 /etc/sudoers.d/ad-admins
visudo -cf /etc/sudoers.d/ad-admins
```

- Si dejaste `use_fully_qualified_names = True`, el grupo se escribe
  `%linux-admins@corp.ejemplo.com`.
- Grupo con espacios: `%linux\ admins`.
- Evitá `NOPASSWD` para usuarios humanos.

---

## 15. SSH

Los usuarios de AD normalmente no tienen clave SSH: entran con contraseña, o con
Kerberos (GSSAPI) desde un equipo del dominio sin escribir la contraseña.

```bash
cat > /etc/ssh/sshd_config.d/10-ad.conf <<'EOF'
PasswordAuthentication yes
KbdInteractiveAuthentication yes
GSSAPIAuthentication yes
GSSAPICleanupCredentials yes
UsePAM yes
EOF
sshd -t && (systemctl reload ssh 2>/dev/null || systemctl reload sshd)
```

Revisar la configuración **efectiva**. sshd usa el primer valor que encuentra, y
cloud-init suele dejar un `50-cloud-init.conf` con `PasswordAuthentication no`:

```bash
sshd -T | grep -Ei 'passwordauthentication|kbdinteractive|gssapiauthentication|allowgroups|allowusers'
```

- Si hay `AllowGroups` o `AllowUsers`, tienen que incluir los grupos de AD (y el
  usuario o grupo local de administración).
- En OpenSSH anteriores a 8.2 (sin `sshd_config.d`), poné las líneas en `/etc/ssh/sshd_config`.
- Con fail2ban, cuidá que no banee tu IP mientras probás contraseñas.

**No cierres tu sesión actual** hasta probar desde otra terminal en el paso siguiente.

---

## 16. Verificar

```bash
# Identidad
id "${AD_TEST_USER}"                       # uid/gid y grupos de AD
getent passwd "${AD_TEST_USER}"
getent group "${AD_SUDO_GROUP}"

# Estado de SSSD
sssctl domain-status "${AD_DOMAIN}"        # Online status: Online
sssctl user-checks "${AD_TEST_USER}"       # simula el login con PAM

# Login real, desde OTRA terminal
ssh "${AD_TEST_USER}@$(hostname -f)"
#   adentro: pwd (-> /home/juan.perez), id, sudo -l
```

Checklist final:

- [ ] `realm list` muestra el dominio como `kerberos-member`
- [ ] `id <usuario>` devuelve los grupos de AD
- [ ] Un usuario de un grupo permitido entra por SSH y se le crea el home
- [ ] Un usuario fuera de los grupos permitidos es rechazado
- [ ] El grupo de sudo puede usar `sudo`; los demás no
- [ ] La cuenta local de administración sigue entrando
- [ ] El equipo aparece en AD en la OU correcta (`Get-ADComputer SRV-APP01`)

---

## Permisos de la cuenta de AD que hace el join

### Qué NO hace falta

- **No** hace falta Domain Admins ni Administrator. Usarlos es el error más común: la
  contraseña de un admin del dominio termina en scripts, historiales o variables de CI,
  y con ella se controla todo AD.
- **No** hace falta ningún permiso para que SSSD lea usuarios y grupos: después del
  join se autentica con la **cuenta de equipo** (`SRV-APP01$`), y cualquier cuenta
  autenticada del dominio puede leer el directorio.

### Qué hace falta: una cuenta común con delegación sobre una OU

1. Crear una cuenta de servicio, por ejemplo `svc-linux-join`: usuario normal (solo
   `Domain Users`), contraseña larga guardada en un vault, sin otros privilegios.
2. Delegarle permisos **solo** sobre la OU de los equipos Linux:

| Aplica a | Permiso | Para qué |
|---|---|---|
| Esta OU y descendientes | **Create Computer objects** | Crear la cuenta del equipo en el join |
| Esta OU y descendientes | **Delete Computer objects** | `realm leave --remove` y volver a unir un equipo con el mismo nombre (opcional) |
| Objetos Computer descendientes | **Reset password** | Fijar la contraseña de la cuenta de equipo |
| Objetos Computer descendientes | **Read/Write Account Restrictions** | `userAccountControl` (tipo de cuenta, habilitada) |
| Objetos Computer descendientes | **Validated write to DNS host name** | `dNSHostName` |
| Objetos Computer descendientes | **Validated write to service principal name** | SPNs `host/...`, `RestrictedKrbHost/...` |
| Objetos Computer descendientes | **Read/Write `msDS-SupportedEncryptionTypes`** | Tipos de cifrado Kerberos (AES) de la cuenta |
| Objetos Computer descendientes | Read/Write `operatingSystem`, `operatingSystemVersion`, `operatingSystemServicePack` | Opcional: adcli los completa; sin el permiso da un aviso pero el join sigue |

### Cómo delegarlo

**Con la interfaz gráfica** (*Active Directory Users and Computers*): clic derecho en la
OU → *Delegate Control…* → agregar la cuenta → *Create a custom task to delegate*:

1. *Only the following objects in the folder* → **Computer objects**, y marcar
   **Create selected objects in this folder** y **Delete selected objects in this folder**.
2. En permisos, marcar *General* y *Property-specific*, y elegir: **Reset password**,
   **Read and write Account Restrictions**, **Validated write to DNS host name**,
   **Validated write to service principal name** y **Read/Write
   msDS-SupportedEncryptionTypes** (y los `operatingSystem*` si querés).

**Con `dsacls`** (PowerShell en un DC o con RSAT). Revisá el resultado con
`dsacls "<OU>"` antes de usarlo en producción:

```powershell
$ou  = "OU=Linux,OU=Servidores,DC=corp,DC=ejemplo,DC=com"
$who = "CORP\svc-linux-join"

# Crear y borrar objetos computer en la OU (y sub-OUs)
dsacls $ou /I:T /G "${who}:CCDC;computer"

# Sobre los objetos computer que hay debajo
dsacls $ou /I:S /G "${who}:CA;Reset Password;computer"
dsacls $ou /I:S /G "${who}:RPWP;userAccountControl;computer"
dsacls $ou /I:S /G "${who}:WS;Validated write to DNS host name;computer"
dsacls $ou /I:S /G "${who}:WS;Validated write to service principal name;computer"
dsacls $ou /I:S /G "${who}:RPWP;msDS-SupportedEncryptionTypes;computer"
# Opcional
dsacls $ou /I:S /G "${who}:RPWP;operatingSystem;computer"
dsacls $ou /I:S /G "${who}:RPWP;operatingSystemVersion;computer"
dsacls $ou /I:S /G "${who}:RPWP;operatingSystemServicePack;computer"
```

### Cerrar la puerta de atrás: `ms-DS-MachineAccountQuota`

Por defecto **cualquier usuario del dominio** puede crear hasta 10 cuentas de equipo en
`CN=Computers`. Con la delegación de arriba ya no hace falta, así que conviene ponerlo
en 0 (coordinalo con el equipo de AD: puede haber procesos que dependan de eso):

```powershell
Get-ADObject (Get-ADDomain).DistinguishedName -Properties ms-DS-MachineAccountQuota
Set-ADDomain -Identity (Get-ADDomain).DNSRoot -Replace @{"ms-DS-MachineAccountQuota"="0"}
```

### Alternativa sin cuenta de join: equipos pre-creados

Un administrador de AD crea la cuenta de equipo y le fija una contraseña de un solo
uso; el Linux se une con ella. Ninguna credencial de usuario pasa por el servidor:

```powershell
# En AD
New-ADComputer -Name "SRV-APP01" -Path "OU=Linux,OU=Servidores,DC=corp,DC=ejemplo,DC=com"
Set-ADAccountPassword 'SRV-APP01$' -Reset -NewPassword (Read-Host -AsSecureString "Contraseña de un solo uso")
```

```bash
# En el Linux
realm join "${AD_DOMAIN}" --one-time-password='<contraseña>' --computer-ou="${AD_OU}"
```

Sirve cuando quien instala los servidores no debe tener ningún permiso en AD.

---

## Salir del dominio

```bash
realm leave "${AD_DOMAIN}"                                    # sale; la cuenta de equipo queda en AD
realm leave "${AD_DOMAIN}" --remove --user="${AD_JOIN_USER}"  # además la borra (requiere "Delete Computer objects")
```

Los archivos de `/etc/sudoers.d/` y `/etc/ssh/sshd_config.d/` de este runbook quedan:
borralos si ya no hacen falta.

---

## Problemas frecuentes

| Síntoma | Causa probable / qué revisar |
|---|---|
| `Couldn't connect to domain` / `No such realm found` | DNS (paso 5): `host -t SRV _ldap._tcp.<dominio>` |
| `Necessary packages are not installed` | Falta PackageKit: agregar `--install=/` |
| `Clock skew too great` / `Preauthentication failed` sin razón aparente | Hora (paso 7): `chronyc tracking` |
| `Insufficient permissions` / `Couldn't create computer account` | La delegación está en otra OU, o `--computer-ou` está mal escrito |
| `Couldn't set password for computer account` | Falta **Reset password** |
| Avisos de `operatingSystem` o `msDS-SupportedEncryptionTypes` | Faltan esos permisos opcionales; el join igual funcionó |
| `KDC has no support for encryption type` (RHEL 9+) | AD solo ofrece RC4 y la distro lo desactiva. Lo correcto es habilitar AES en AD; como parche temporal: `update-crypto-policies --set DEFAULT:AD-SUPPORT` |
| Dos servidores se pisan la cuenta y uno se cae del dominio | Hostnames de más de 15 caracteres con el mismo prefijo (paso 4) |
| `id usuario` no devuelve nada | `sssctl domain-status`, `journalctl -u sssd`, `sss_cache -E` |
| El usuario existe pero no puede entrar | `realm permit`, `AllowGroups` de sshd, `sssctl user-checks <usuario>` |
| Entra pero sin home | Paso 13 (mkhomedir / oddjobd) |
| `sudo`: el usuario no está en sudoers | Nombre del grupo (corto o con `@dominio`); `sss_cache -E` si lo agregaste recién al grupo |
| Login lento | DCs lejanos o grupos enormes: `ad_server = dc-cercano.corp.ejemplo.com` y `ignore_group_members = True` en `sssd.conf` |
| Un cambio de grupos en AD no se refleja | Caché de SSSD: `sss_cache -E`, y el usuario tiene que volver a entrar |

Logs:

```bash
journalctl -u sssd -e
ls /var/log/sssd/
journalctl -u ssh -u sshd -e
```

Para más detalle, agregar `debug_level = 6` en la sección `[domain/<dominio>]` de
`sssd.conf`, reiniciar SSSD y reproducir el problema. Sacarlo al terminar.
