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
├── ldif/                                      # Ficheros LDIF (contraseñas ocultadas)
│   ├── base.ldif
│   ├── sistemas.ldif
│   ├── juan.ldif
│   ├── juanvizuete.ldif
│   ├── juanvizuete2.ldif
│   ├── juanvizuete3.ldif
│   └── juanvizuete4.ldif
├── capturas/
│   ├── 01_instalacion_slapd_ldap_utils.png ... 31_creacion_home_juan.png
│   └── parte2/
│       ├── 01_cliente_ip_a.png
│       ├── 02_cliente_hostname.png
│       ├── 03_cliente_hosts.png
│       ├── 04_cliente_ping_servidor.png
│       ├── 05_cliente_nmap_389.png
│       ├── 06_cliente_config_nslcd_uri.png
│       ├── 07_cliente_config_libnss_ldapd.png
│       ├── 08_cliente_ldap_conf.png
│       ├── 09_cliente_nscd_stop.png
│       ├── 10_cliente_nsswitch_conf.png
│       ├── 11_cliente_nscd_start_status.png
│       ├── 12_cliente_getent_passwd.png
│       ├── 13_cliente_getent_group.png
│       ├── 14_cliente_pam_common_session.png
│       └── 15_cliente_su_juan_home.png
└── docs/                                      # Entregables en DOCX y PDF (plantilla oficial)
    ├── Tarea.-Act.Evaluable-Instalación y configuración Servidor Openldap.docx
    ├── Tarea.-Act.Evaluable-Instalación y configuración Servidor Openldap.pdf
    ├── Tarea.-Act.Evaluable-Configuración Cliente Openldap.docx
    └── Tarea.-Act.Evaluable-Configuración Cliente Openldap.pdf
```
