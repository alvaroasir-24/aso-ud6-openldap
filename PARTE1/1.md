# Memoria Técnica — Instalación y Configuración de Servidor OpenLDAP (`megainfo214.com`)

**Ciclo Formativo:** CFGS Administración de Sistemas Informáticos en Red (2.º ASIR)  
**Módulo:** Administración de Sistemas Operativos (ASO)  
**Unidad Didáctica:** UD6 — Instalación y configuración de OpenLDAP  
**Resultado de Aprendizaje / Criterio:** RA1 — Criterio j) Se ha documentado la estructura e implantación del servicio de directorio  
**Alumno:** Álvaro Martín  
**Equipo:** 214 (`servidor214.megainfo214.com`)  
**Fecha:** 09/12/2026

---

## Índice

1. [Entorno de implantación](#1-entorno-de-implantación)
2. [Estructura del directorio (Árbol DIT)](#2-estructura-del-directorio-árbol-dit)
3. [Instalación y configuración del servidor](#3-instalación-y-configuración-del-servidor)
4. [Ficheros LDIF e incorporación de entradas](#4-ficheros-ldif-e-incorporación-de-entradas)
5. [Verificación, modificaciones y evidencias](#5-verificación-modificaciones-y-evidencias)
6. [Incidencias detectadas, soluciones y fuentes consultadas](#6-incidencias-detectadas-soluciones-y-fuentes-consultadas)

---

## 1. Entorno de implantación

El servicio de directorio **OpenLDAP** se ha desplegado sobre una máquina virtual con **Debian 13 (Trixie)** de 64 bits (`amd64`), con el objetivo de centralizar las cuentas de usuario, los grupos y sus atributos asociados dentro del dominio **`megainfo214.com`**.

| Parámetro | Detalle |
| :--- | :--- |
| **Nombre de la máquina virtual** | `servidor214` |
| **Sistema operativo** | Debian 13 (Trixie) `amd64` |
| **Nombre de equipo (FQDN)** | `servidor214.megainfo214.com` |
| **Dirección IP y máscara** | `172.26.5.214/16` (adaptador en modo puente) |
| **Usuario local de administración** | `alvaro214` (con privilegios `sudo` / `root`) |
| **Dominio LDAP (Base DN)** | `megainfo214.com` (`dc=megainfo214,dc=com`) |
| **DN del administrador LDAP** | `cn=admin,dc=megainfo214,dc=com` |
| **Software instalado** | `slapd` (`2.6.10+dfsg-1`) y `ldap-utils` (`2.6.10+dfsg-1`) |
| **Backend de datos** | `mdb` (LMDB) almacenado en `/var/lib/ldap` |
| **Puerto de escucha** | `389/tcp` (`ldap:///`) y socket UNIX (`ldapi:///`) |

### Finalidad del servicio e integración en la red

En un entorno con múltiples equipos, gestionar usuarios de forma local en `/etc/passwd`, `/etc/group` y `/etc/shadow` en cada máquina resulta ineficiente y propenso a inconsistencias. **OpenLDAP** implementa el protocolo **LDAPv3** sobre TCP/IP (puerto estándar `389`) siguiendo un modelo **cliente-servidor**.

Al situar `servidor214` (`172.26.5.214/16`) en la misma red puente que los equipos clientes, cualquier estación cliente configurada mediante NSS/PAM puede consultar de forma centralizada las identidades, grupos POSIX, directorios personales y credenciales almacenados en el árbol del directorio, sustituyendo con ventajas de escalabilidad y seguridad a soluciones heredadas como NIS.

---

## 2. Estructura del directorio (Árbol DIT)

El **DIT (*Directory Information Tree*)** organiza jerárquicamente las entradas partiendo de la raíz del dominio `dc=megainfo214,dc=com`. En la práctica se han creado dos unidades organizativas principales (`ou=people` y `ou=group`), dos grupos POSIX (`sistemas` y `aweb`) y el usuario `juan`.

```text
dc=megainfo214,dc=com
│  [objectClass: top, dcObject, organization | o: megainfo214.com]
│
├── cn=admin,dc=megainfo214,dc=com
│      (Administrador del directorio definido en olcRootDN)
│
├── ou=people,dc=megainfo214,dc=com
│   │  [objectClass: top, organizationalUnit]
│   │
│   └── uid=juan,ou=people,dc=megainfo214,dc=com
│          [objectClass: top, posixAccount, inetOrgPerson, shadowAccount]
│          [uidNumber: 2000 | gidNumber: 2000* | homeDirectory: /home/juan]
│          [loginShell: /bin/bash | mail: juan@g.educaand.es | jpegPhoto]
│
└── ou=group,dc=megainfo214,dc=com
       [objectClass: top, organizationalUnit]
       │
       ├── cn=sistemas,ou=group,dc=megainfo214,dc=com
       │      [objectClass: posixGroup, top | gidNumber: 2000]
       │
       └── [cn=aweb,ou=group,dc=megainfo214,dc=com — creado inicialmente (gidNumber: 3000) y eliminado al final con ldapdelete]
```

> \* **Nota sobre pertenencia al grupo:** En `juan.ldif`, el usuario `juan` se dio de alta inicialmente con `gidNumber: 2000`, coincidente con el `gidNumber: 2000` del grupo `cn=sistemas,ou=group,dc=megainfo214,dc=com` (grupo primario POSIX). Posteriormente, en los ejercicios de modificación con `ldapmodify` (`juanvizuete2.ldif`), se probó el cambio de `gidNumber` a `4000`.

### Relación completa de DN y funciones

| Entrada | Distinguished Name (DN) completo | Clases principales (`objectClass`) | Función en el directorio |
| :--- | :--- | :--- | :--- |
| **Raíz del dominio** | `dc=megainfo214,dc=com` | `top`, `dcObject`, `organization` | Nodo raíz del dominio `megainfo214.com`. |
| **UO Usuarios** | `ou=people,dc=megainfo214,dc=com` | `top`, `organizationalUnit` | Contenedor de cuentas de usuario. |
| **UO Grupos** | `ou=group,dc=megainfo214,dc=com` | `top`, `organizationalUnit` | Contenedor de grupos POSIX del sistema. |
| **Grupo `sistemas`** | `cn=sistemas,ou=group,dc=megainfo214,dc=com` | `posixGroup`, `top` | Grupo principal de sistemas con `gidNumber: 2000`. |
| **Grupo `aweb`** | `cn=aweb,ou=group,dc=megainfo214,dc=com` | `posixGroup`, `top` | Grupo de prueba (`gidNumber: 3000`) creado en `sistemas.ldif` y eliminado posteriormente con `ldapdelete`. |
| **Usuario `juan`** | `uid=juan,ou=people,dc=megainfo214,dc=com` | `top`, `posixAccount`, `inetOrgPerson`, `shadowAccount` | Cuenta de usuario con datos personales, POSIX y foto JPEG. |

---

## 3. Instalación y configuración del servidor

### 3.1. Preparación de nombre del equipo y resolución local

Antes y durante la puesta en marcha se configura el nombre completo (FQDN) del servidor en `/etc/hostname` y su correspondencia en `/etc/hosts` para garantizar que `slapd` resuelva correctamente el dominio `megainfo214.com`.

![Configuración de /etc/hostname](../capturas/08_etc_hostname.png)
*Figura 1. Definición del nombre completo (FQDN) `servidor214.megainfo214.com` en el fichero `/etc/hostname` mediante `nano`.*

![Configuración de /etc/hosts](../capturas/09_etc_hosts.png)
*Figura 2. Asociación en `/etc/hosts` de la dirección `127.0.1.1` con `servidor214.megainfo214.com` para resolución local.*

### 3.2. Instalación de paquetes (`slapd` y `ldap-utils`)

Se instalan el demonio servidor **OpenLDAP** (`slapd`) y las utilidades de administración en línea de comandos (`ldap-utils`: `ldapadd`, `ldapsearch`, `ldapmodify`, etc.) mediante `aptitude`. Durante la instalación se instala la versión `2.6.10+dfsg-1` junto con `libodbc2` y `libodbccr2`, se crea el usuario de sistema `openldap`, se genera la configuración inicial en `/etc/ldap/slapd.d` y la base de datos inicial en `/var/lib/ldap`.

```bash
sudo aptitude install slapd ldap-utils
apt show slapd
```

![Instalación de slapd y ldap-utils](../capturas/01_instalacion_slapd_ldap_utils.png)
*Figura 3. Instalación de los paquetes `slapd` y `ldap-utils` en Debian 13 (`trixie`) con `aptitude`, creando el usuario `openldap` y habilitando el servicio `slapd.service`.*

![Información del paquete slapd](../capturas/04_apt_show_slapd.png)
*Figura 4. Consulta de la ficha del paquete `slapd` (`2.6.10+dfsg-1`) mediante `apt show slapd`.*

### 3.3. Puesta en funcionamiento, estado del servicio y puerto en escucha

Una vez instalado, el servicio `slapd.service` queda habilitado en `systemd` y escuchando en `ldap:///` (puerto TCP `389`) y `ldapi:///` bajo el usuario sin privilegios `openldap`.

```bash
sudo systemctl status slapd
nmap -p 389 localhost
```

![Estado del servicio slapd](../capturas/02_estado_servicio_slapd.png)
*Figura 5. Comprobación del servicio con `sudo systemctl status slapd`: activo (`active (running)`), habilitado al arranque y en ejecución como usuario `openldap`.*

![Escaneo de puerto 389 con nmap](../capturas/03_nmap_puerto_389_localhost.png)
*Figura 6. Verificación de conectividad de red local con `nmap -p 389 localhost`, confirmando el puerto `389/tcp` abierto (`open ldap`).*

### 3.4. Ficheros de configuración principales

#### `/etc/ldap/ldap.conf` (parámetros cliente por defecto)

Define la base de búsqueda y los servidores por defecto para las herramientas cliente (`ldapsearch`, `ldapadd`, `ldapmodify`), evitando tener que especificar el URI en cada consulta local:

```text
BASE    dc=megainfo214,dc=com
URI     ldap://localhost ldap://sevidor214.megainfo214.com
```

![Configuración de /etc/ldap/ldap.conf](../capturas/05_config_etc_ldap_conf.png)
*Figura 7. Edición de `/etc/ldap/ldap.conf` estableciendo el `BASE` (`dc=megainfo214,dc=com`) y la directiva `URI` por defecto.*

#### `/etc/ldap/slapd.d/cn=config` (configuración dinámica OLC)

Desde OpenLDAP 2.4+, la configuración del servidor se almacena en el árbol dinámico `cn=config` dentro de `/etc/ldap/slapd.d/cn=config`, con permisos restringidos al usuario `openldap`. En `olcDatabase={1}mdb.ldif` se definen el sufijo (`olcSuffix: dc=megainfo214,dc=com`), el directorio de la base de datos (`olcDbDirectory: /var/lib/ldap`), el administrador (`olcRootDN: cn=admin,dc=megainfo214,dc=com`), su contraseña cifrada (`olcRootPW: <OCULTO>`), las listas de control de acceso (`olcAccess`) y los índices (`objectClass`, `cn,uid`, `uidNumber,gidNumber`, `member,memberUid`).

![Listado de /etc/ldap/slapd.d/cn=config](../capturas/14_ls_slapd_d_cn_config.png)
*Figura 8. Inspección de los ficheros y permisos dentro de `/etc/ldap/slapd.d/cn=config` (`cn=module{0}.ldif`, `cn=schema.ldif`, `olcDatabase={0}config.ldif`, `olcDatabase={1}mdb.ldif`).*

![Contenido de olcDatabase={1}mdb.ldif](../capturas/15_olcDatabase_1_mdb_ldif.png)
*Figura 9. Revisión de `olcDatabase={1}mdb.ldif` mostrando el sufijo `dc=megainfo214,dc=com`, el directorio `/var/lib/ldap`, las ACLs e índices de búsqueda.*

### 3.5. Verificación inicial del directorio recién instalado

Antes de añadir nuevas entradas, se comprueba mediante `slapcat` y `ldapsearch` que el dominio raíz `dc=megainfo214,dc=com` ha sido creado correctamente por el instalador.

![Consulta inicial con slapcat](../capturas/06_slapcat_inicial.png)
*Figura 10. Salida de `sudo slapcat` verificando la existencia de la entrada raíz inicial `dc=megainfo214,dc=com`.*

![Consulta inicial con ldapsearch](../capturas/07_ldapsearch_inicial.png)
*Figura 11. Búsqueda inicial mediante `ldapsearch -LL -x -b "dc=megainfo214, dc=com" "dn"` y formato extendido sin `-LL`, devolviendo `1` entrada y `result: 0 Success`.*

---

## 4. Ficheros LDIF e incorporación de entradas

Todos los ficheros LDIF se han creado en el directorio de trabajo `~/Escritorio/LDAP/` (disponibles en la carpeta [`ldif/`](../ldif) del repositorio con las contraseñas ocultadas). La incorporación sigue estrictamente la jerarquía del árbol DIT: primero las unidades organizativas padre, después los grupos y finalmente los usuarios.

Las opciones utilizadas con `ldapadd` y `ldapmodify` son:
- `-x`: autenticación simple (sin SASL).
- `-D "cn=admin,dc=megainfo214,dc=com"`: DN del usuario administrador con permisos de escritura.
- `-W`: solicita interactivamente la contraseña del administrador.
- `-f <fichero.ldif>`: ruta del fichero LDIF a procesar.

### 4.1. Creación de las unidades organizativas (`base.ldif`)

Define las dos unidades organizativas base (`ou=people` y `ou=group`) utilizando la clase estructural `organizationalUnit` y la clase abstracta `top`.

```ldif
dn: ou=people,dc=megainfo214,dc=com
ou: people
ObjectClass: top
ObjectClass: organizationalUnit

dn: ou=group,dc=megainfo214,dc=com
ou: group
ObjectClass: top
ObjectClass: organizationalUnit
```

```bash
ldapadd -x -W -D cn=admin,dc=megainfo214,dc=com -f base.ldif
```

![Edición de base.ldif](../capturas/10_edicion_base_ldif.png)
*Figura 12. Edición de `base.ldif` en `~/Escritorio/LDAP` definiendo las unidades organizativas `ou=people` y `ou=group`.*

![Inserción de base.ldif con ldapadd](../capturas/11_ldapadd_base_ldif.png)
*Figura 13. Aplicación de `base.ldif` mediante `ldapadd`, confirmando la creación de las dos entradas.*

![Comprobación con ldapsearch tras base.ldif](../capturas/12_ldapsearch_tras_base.png)
*Figura 14. Verificación con `ldapsearch` tras cargar `base.ldif`: se muestran las `3` entradas existentes (dominio y dos UO).*

![Volcado con slapcat tras base.ldif](../capturas/13_slapcat_tras_base.png)
*Figura 15. Comprobación local de los atributos completos de las `3` entradas mediante `sudo slapcat`.*

### 4.2. Creación de los grupos POSIX (`sistemas.ldif`)

Crea los grupos `sistemas` (`gidNumber: 2000`) y `aweb` (`gidNumber: 3000`) bajo `ou=group,dc=megainfo214,dc=com` mediante el `objectClass: posixGroup`.

```ldif
dn: cn=sistemas,ou=group,dc=megainfo214,dc=com
objectClass: posixGroup
objectClass: top
cn: sistemas
gidnumber: 2000

dn: cn=aweb,ou=group,dc=megainfo214,dc=com
objectClass: posixGroup
objectClass: top
cn: aweb
gidnumber: 3000
```

```bash
ldapadd -x -W -D cn=admin,dc=megainfo214,dc=com -f sistemas.ldif
```

![Edición de sistemas.ldif](../capturas/16_edicion_sistemas_ldif.png)
*Figura 16. Edición de `sistemas.ldif` definiendo los grupos POSIX `sistemas` (GID `2000`) y `aweb` (GID `3000`).*

![Inserción y verificación de sistemas.ldif](../capturas/17_ldapadd_y_ldapsearch_sistemas.png)
*Figura 17. Incorporación de `sistemas.ldif` con `ldapadd` y verificación inmediata con `ldapsearch -LL`, pasando a `5` entradas en el directorio.*

### 4.3. Creación del usuario `juan` (`juan.ldif`)

Crea la entrada `uid=juan,ou=people,dc=megainfo214,dc=com` combinando las clases `posixAccount` (datos de cuenta Linux: `uidNumber`, `gidNumber`, `homeDirectory`, `loginShell`), `inetOrgPerson` (datos personales: `cn`, `sn`, `givenName`, `mail`, `jpegPhoto`) y `shadowAccount` (atributos de caducidad/autenticación). La contraseña se generó con `slappasswd -h {MD5}` y la fotografía se codificó en Base64 (`jpegPhoto:: ...`).

```ldif
dn: uid=juan,ou=people,dc=megainfo214,dc=com
ObjectClass: top
ObjectClass: posixAccount
ObjectClass: inetOrgPerson
ObjectClass: shadowAccount
uid: juan
sn: fernandez
givenName: juan
cn: juan fernandez
uidNumber: 2000
gidNumber: 2000
userPassword: {MD5}<OCULTO>
homeDirectory: /home/juan
loginShell: /bin/bash
mail: juan@gmail.com
# jpegPhoto:: <CADENA_BASE64_DE_LA_IMAGEN_JPEG>
```

```bash
ldapadd -x -W -D cn=admin,dc=megainfo214,dc=com -f juan.ldif
```

![Edición de juan.ldif](../capturas/18_edicion_juan_ldif.png)
*Figura 18. Edición de `juan.ldif` con los atributos de identidad, POSIX, correo, contraseña cifrada en `{MD5}` y fotografía `jpegPhoto` en Base64.*

![Inserción y verificación de juan.ldif](../capturas/19_ldapadd_y_ldapsearch_juan.png)
*Figura 19. Alta de `uid=juan` mediante `ldapadd` y comprobación con `ldapsearch -LL`, listando las `6` entradas del árbol DIT.*

### 4.4. Creación del directorio personal de `juan` (`/home/juan`)

Una vez dado de alta `uid=juan` en el directorio LDAP (`uidNumber: 2000`, `gidNumber: 2000`, `homeDirectory: /home/juan`), se prepara su carpeta personal copiando las plantillas de `/etc/skel/.*` y asignando la propiedad recursiva al UID y GID `2000:2000` (`juan:sistemas`).

```bash
cp -r /etc/skel/.* /home/juan
chown -R 2000:2000 /home/juan
ls -la /home/juan
```

![Creación y permisos de /home/juan](../capturas/31_creacion_home_juan.png)
*Figura 20. Copia de ficheros base desde `/etc/skel/.*` hacia `/home/juan`, cambio de propietario/grupo a `2000:2000` con `chown -R` y verificación de permisos mediante `ls -la /home/juan`.*

---

## 5. Verificación, modificaciones y evidencias

Además de la verificación tras cada alta (`ldapsearch` y `slapcat`), se realizaron cuatro operaciones de mantenimiento con **`ldapmodify`** y archivos LDIF incrementales (`changetype: modify`) sobre `uid=juan,ou=people,dc=megainfo214,dc=com`, comprobando cada cambio sobre la base de datos real.

### 5.1. Reemplazo del atributo `mail` (`juanvizuete.ldif`)

```ldif
dn: uid=juan,ou=people,dc=megainfo214,dc=com
changetype:modify
replace: mail
mail: juan@g.educaand.es
```

![Edición de juanvizuete.ldif](../capturas/20_edicion_juanvizuete_ldif.png)
*Figura 21. Fichero `juanvizuete.ldif` preparado para reemplazar el atributo `mail` por `juan@g.educaand.es`.*

![Aplicación de juanvizuete.ldif con ldapmodify](../capturas/21_ldapmodify_juanvizuete_mail.png)
*Figura 22. Ejecución de `ldapmodify -x -D "cn=admin,dc=megainfo214,dc=com" -W -f juanvizuete.ldif` modificando la entrada de `juan`.*

![Verificación en slapcat del nuevo correo](../capturas/22_slapcat_verificacion_mail.png)
*Figura 23. Salida de `slapcat` confirmando la actualización de `mail: juan@g.educaand.es` y la marca temporal `modifyTimestamp`.*

### 5.2. Modificación del atributo `gidNumber` (`juanvizuete2.ldif`)

```ldif
dn: uid=juan,ou=people,dc=megainfo214,dc=com
changetype:modify
replace: gidnumber
gidnumber: 4000
```

![Edición de juanvizuete2.ldif](../capturas/23_edicion_juanvizuete2_ldif.png)
*Figura 24. Fichero `juanvizuete2.ldif` con `replace: gidnumber` para asignar el valor `4000`.*

![Aplicación de juanvizuete2.ldif con ldapmodify](../capturas/24_ldapmodify_juanvizuete2_gid.png)
*Figura 25. Ejecución de `ldapmodify` aplicando `juanvizuete2.ldif` sobre `uid=juan`.*

![Verificación en slapcat del nuevo gidNumber](../capturas/25_slapcat_verificacion_gid.png)
*Figura 26. Comprobación en `slapcat` de que `gidNumber` ha pasado a valer `4000`.*

### 5.3. Eliminación del atributo `mail` (`juanvizuete3.ldif`)

```ldif
dn: uid=juan,ou=people,dc=megainfo214,dc=com
changetype:modify
delete: mail
```

![Edición de juanvizuete3.ldif](../capturas/26_edicion_juanvizuete3_ldif.png)
*Figura 27. Fichero `juanvizuete3.ldif` con la directiva `delete: mail` para suprimir el correo electrónico de `juan`.*

![Aplicación y verificación de borrado con slapcat](../capturas/27_ldapmodify_y_slapcat_delete_mail.png)
*Figura 28. Ejecución de `ldapmodify -f juanvizuete3.ldif` y verificación mediante `slapcat | grep "mail"`, sin devolver coincidencias.*

### 5.4. Adición de nuevo del atributo `mail` (`juanvizuete4.ldif`)

```ldif
dn: uid=juan,ou=people,dc=megainfo214,dc=com
changetype:modify
add: mail
mail: juan@g.educaand.es
```

![Edición de juanvizuete4.ldif](../capturas/28_edicion_juanvizuete4_ldif.png)
*Figura 29. Fichero `juanvizuete4.ldif` con `add: mail` para volver a añadir `juan@g.educaand.es`.*

![Aplicación y comprobación de alta con slapcat](../capturas/29_ldapmodify_y_slapcat_add_mail.png)
*Figura 30. Copia, aplicación de `juanvizuete4.ldif` con `ldapmodify` y confirmación con `slapcat | grep "mail"` mostrando de nuevo `mail: juan@g.educaand.es`.*

### 5.5. Eliminación del grupo de prueba `aweb` con `ldapdelete`

Finalmente se elimina el grupo adicional `cn=aweb,ou=group,dc=megainfo214,dc=com` mediante `ldapdelete` para dejar en `ou=group` únicamente el grupo `sistemas` requerido en la práctica, comprobando el borrado con `slapcat | grep aweb`.

```bash
ldapdelete -x -D "cn=admin,dc=megainfo214,dc=com" -W "cn=aweb,ou=group,dc=megainfo214,dc=com"
slapcat | grep aweb
```

![Eliminación de cn=aweb con ldapdelete y verificación con slapcat](../capturas/30_ldapdelete_y_slapcat_aweb.png)
*Figura 31. Borrado de la entrada `cn=aweb,ou=group,dc=megainfo214,dc=com` mediante `ldapdelete` y comprobación con `slapcat | grep aweb` sin resultados.*

---

## 6. Incidencias detectadas, soluciones y fuentes consultadas

### Incidencias y observaciones

1. **Errata tipográfica en `/etc/ldap/ldap.conf`:** En la línea `URI` se escribió `ldap://sevidor214.megainfo214.com` (falta la `r` en `servidor214`). En local las consultas funcionaron correctamente porque el primer URI de la lista es `ldap://localhost`, pero para uso remoto o resolución de nombre es necesario corregirlo a `ldap://servidor214.megainfo214.com`.
2. **Coherencia entre `gidNumber` del usuario y grupos POSIX:** Tras ejecutar `juanvizuete2.ldif`, el atributo `gidNumber` de `juan` quedó en `4000`, mientras que en `ou=group` permanece `sistemas` (`2000`) tras eliminar `aweb`. En producción o al integrar un cliente PAM/NSS conviene restaurar `gidNumber: 2000` (o crear el grupo correspondiente / añadir `memberUid: juan` en `cn=sistemas`).
3. **Estado de avance respecto a la presentación de clase:** Las 31 evidencias documentadas cubren hasta la instalación del servidor, configuración en `cn=config` / `ldap.conf`, carga de estructura DIT, creación del directorio personal `/home/juan` y operaciones CRUD completas (`ldapadd`, `ldapsearch`, `slapcat`, `ldapmodify` y `ldapdelete`). La integración con un equipo cliente (`libnss-ldap`/`libpam-ldap`/`nscd`) y las copias de seguridad (`slapcat`/`slapadd`) quedan pendientes de completar en la siguiente fase de la práctica.

### Fuentes consultadas

- Material docente de clase: *UD6 — Instalación y configuración de OpenLDAP* (`Ud6.-Instalación_configuración_OpenLDAP(1).pptx`).
- Documentación oficial de OpenLDAP 2.6: [https://www.openldap.org/doc/admin26/](https://www.openldap.org/doc/admin26/).
- Páginas de manual en Debian 13: `slapd(8)`, `slapd-config(5)`, `ldap.conf(5)`, `ldapadd(1)`, `ldapmodify(1)`, `ldapsearch(1)`, `slapcat(8)`.
