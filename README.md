# UD6 — Instalación y Configuración de OpenLDAP (`megainfo214.com`)

> **Módulo:** Administración de Sistemas Operativos (ASO — 2.º CFGS ASIR)  
> **Unidad:** UD6 — Instalación y configuración de OpenLDAP (RA1 · Criterio j)  
> **Alumno:** Álvaro Martín (`alvaro214` · Equipo 214)

Repositorio técnico con la documentación paso a paso, los ficheros `.ldif` utilizados (con credenciales ocultadas) y las evidencias de implantación tanto del **servidor OpenLDAP** como del **cliente LDAP** sobre **Debian 13 (Trixie)**.

---

## Índice

| Parte | Documento | Descripción |
| :--- | :--- | :--- |
| **Parte 1** | [`PARTE1/1.md`](PARTE1/1.md) | **Configuración del servidor OpenLDAP** (`servidor214.megainfo214.com` · `172.26.5.214/16`): instalación, `cn=config`, árbol DIT, ficheros LDIF, `/home/juan` y pruebas CRUD (`ldapadd`, `ldapsearch`, `slapcat`, `ldapmodify`, `ldapdelete`). |
| **Parte 2** | [`PARTE2/2.md`](PARTE2/2.md) | **Configuración del cliente LDAP** (`cliente214.megainfo214.com` · `172.26.5.114/16`): preparación de red, `/etc/hostname`, `/etc/hosts`, `ping`, `nmap`, `nslcd`, `libnss-ldapd`, `ldap.conf`, `nsswitch.conf`, `nscd`, `getent`, `pam_mkhomedir.so` y acceso con `su juan` (15 capturas). |
| **Parte 3** | [`PARTE3/3.md`](PARTE3/3.md) | **Configuración de NFS** (`servidor214` ↔ `cliente214`): instalación de `nfs-kernel-server` / `nfs-common`, `/etc/exports`, `showmount`, montaje persistente en `/etc/fstab`, `mount -a` (`nfs4`), prueba compartida y migración de `/home/nfs/juan` en OpenLDAP (14 capturas). |
| **Parte 4** | [`PARTE4/4.md`](PARTE4/4.md) | **Servicio de Correo LDAP** (Evolution): libreta de direcciones `alvaro214cliente` conectada a `servidor214.megainfo214.com:389` (`dc=megainfo214,dc=com`, `Subárbol`) y verificación de contactos (`juan@g.educaand.es`, `jpegPhoto`) (3 capturas). |
| **Parte 5** | [`PARTE5/5.md`](PARTE5/5.md) | **Moodle con OpenLDAP** (`cliente214`): instalación de Moodle 5.0.11+ sobre Apache/PHP 8.4/MariaDB, configuración de `auth_ldap` contra `servidor214.megainfo214.com` e inicio de sesión con `juan` (20 capturas). |
| **Parte 6A** | [`PARTE6/6_script.md`](PARTE6/6_script.md) | **Script de inserción de usuarios LDAP** (`servidor214`): `datos.txt`, `imagenes/`, `creacionUsuarios.sh`, `usuarios.ldif`, `ldapadd` y `slapcat` (5 capturas). |
| **Parte 6B** | [`PARTE6/6_interfaz_grafica.md`](PARTE6/6_interfaz_grafica.md) | **Interfaz gráfica LDAP** (Evolution y LAM): libreta de contactos en Evolution y administración web con **LDAP Account Manager v9.8** (6 capturas). |
| **Parte 7** | [`PARTE7/7.md`](PARTE7/7.md) | **Script de perfiles móviles** (`servidor214` ↔ `cliente214`): creación automatizada de `/home/nfs/<usuario>`, `ejer5.sh`, `ldapmodify` y comprobación en `cliente214`/`servidor214` (5 capturas). |

---

## 1. Esquema del entorno

| Rol | Equipo / Hostname | Sistema Operativo | Dirección IP | Dominio / Base DN |
| :--- | :--- | :--- | :--- | :--- |
| **Servidor OpenLDAP** | `servidor214.megainfo214.com` | Debian 13 (Trixie) `amd64` | `172.26.5.214/16` | `megainfo214.com` (`dc=megainfo214,dc=com`) |
| **Cliente LDAP** | `cliente214.megainfo214.com` | Debian 13 (Trixie) `amd64` | `172.26.5.114/16` | `megainfo214.com` (`dc=megainfo214,dc=com`) |

---

## 2. Árbol DIT implementado en el servidor

```text
dc=megainfo214,dc=com (organization, dcObject, top)
├── cn=admin,dc=megainfo214,dc=com (olcRootDN — administrador del directorio)
├── ou=people,dc=megainfo214,dc=com (organizationalUnit, top)
│   └── uid=juan,ou=people,dc=megainfo214,dc=com (posixAccount, inetOrgPerson, shadowAccount, top)
│       ├── uidNumber: 2000 | gidNumber: 2000 (en prueba posterior modificado a 4000)
│       ├── homeDirectory: /home/juan | loginShell: /bin/bash
│       └── mail: juan@g.educaand.es | jpegPhoto (Base64)
└── ou=group,dc=megainfo214,dc=com (organizationalUnit, top)
    ├── cn=sistemas,ou=group,dc=megainfo214,dc=com (posixGroup, top — gidNumber: 2000)
    └── [cn=aweb,ou=group,dc=megainfo214,dc=com — creado en sistemas.ldif y eliminado con ldapdelete]
```

---

## 3. Estructura del repositorio

```text
aso-ud6-openldap/
├── README.md                                  # Índice general del repositorio
├── PARTE1/
│   └── 1.md                                   # Documentación completa del servidor (31 capturas)
├── PARTE2/
│   └── 2.md                                   # Documentación del cliente LDAP (15 capturas)
├── PARTE3/
│   └── 3.md                                   # Documentación de NFS y home centralizado (14 capturas)
├── PARTE4/
│   └── 4.md                                   # Documentación del servicio de correo LDAP en Evolution (3 capturas)
├── PARTE5/
│   └── 5.md                                   # Documentación de Moodle 5.0.11+ con OpenLDAP (20 capturas)
├── PARTE6/
│   ├── 6_script.md                            # Script de inserción masiva de usuarios (5 capturas)
│   └── 6_interfaz_grafica.md                  # Gestión gráfica en Evolution y LAM (6 capturas)
├── PARTE7/
│   └── 7.md                                   # Documentación del script de perfiles móviles (5 capturas)
├── ldif/                                      # Ficheros LDIF (contraseñas ocultadas)
│   ├── base.ldif
│   ├── sistemas.ldif
│   ├── juan.ldif
│   ├── juannfs.ldif
│   ├── juanvizuete.ldif
│   ├── juanvizuete2.ldif
│   ├── juanvizuete3.ldif
│   └── juanvizuete4.ldif
├── capturas/
│   ├── 01_instalacion_slapd_ldap_utils.png ... 31_creacion_home_juan.png
│   └── parte2/
│       ├── 01_cliente_ip_a.png
│       ├── ...
│       └── 15_cliente_su_juan_home.png
│   └── parte3/
│       ├── 01_nfs_servidor_instalacion.png
│       ├── 02_nfs_servidor_exports.png
│       ├── 03_nfs_servidor_exportfs_showmount.png
│       ├── 04_nfs_cliente_instalacion.png
│       ├── 05_nfs_cliente_showmount.png
│       ├── 06_nfs_cliente_fstab.png
│       ├── 07_nfs_cliente_mount_df.png
│       ├── 08_nfs_cliente_touch.png
│       ├── 09_nfs_servidor_ls.png
│       ├── 10_nfs_servidor_rm_home_juan.png
│       ├── 11_nfs_servidor_mkdir_chown_juan.png
│       ├── 12_nfs_juannfs_ldif.png
│       ├── 13_nfs_ldapmodify_slapcat_home.png
│       └── 14_nfs_cliente_ls_nfs_juan.png
│   └── parte4/
│       ├── 01_correo_ldap_conexion.png
│       ├── 02_correo_ldap_busqueda.png
│       └── 03_correo_ldap_contactos_evolution.png
│   └── parte5/
│       └── 01_moodle_mariadb_bd.png ... 20_moodle_perfil_juan.png
│   └── parte6/
│       ├── 01_creacion_masiva_tree_datos.png ... 06_evolution_contactos_masivos.png
│       └── 07_lam_instalacion.png ... 11_lam_detalle_alopez_foto.png
│   └── parte7/
│       ├── 01_listado_final_perfiles_moviles.png
│       ├── 02_script_ejer5_sh.png
│       ├── 03_ejer5_ldapmodify.png
│       ├── 04_comprobacion_cliente214_perfil_movil.png
│       └── 05_confirmacion_servidor214_pruebarcarmona.png
└── docs/                                      # Entregables en PDF (plantilla oficial)
    ├── Tarea.-Act.Evaluable-Instalación y configuración Servidor Openldap.pdf
    ├── Tarea.-Act.Evaluable-Configuración Cliente Openldap.pdf
    ├── Tarea.-Act.Evaluable-Configuración NFS Openldap.pdf
    ├── Tarea.-Act.Evaluable-Servicio de Correo Openldap.pdf
    ├── Tarea.-Act.Evaluable-Moodle Openldap.pdf
    ├── Tarea.-Act.Evaluable-Script Usuarios y LAM Openldap.pdf
    └── Tarea.-Act.Evaluable-Perfiles Moviles Openldap.pdf
```
