# UD6 — Instalación y Configuración de Servidor OpenLDAP (`megainfo214.com`)

> **Módulo:** Administración de Sistemas Operativos (ASO — 2.º CFGS ASIR)  
> **Unidad:** UD6 — Instalación y configuración de OpenLDAP (RA1 · Criterio j)  
> **Alumno:** Álvaro Martín (`alvaro214` · Equipo 214)  
> **Última actualización:** 09/12/2026

Repositorio técnico con la memoria de implantación, los ficheros `.ldif` utilizados (con credenciales ocultadas) y las 31 evidencias paso a paso de la instalación y configuración del servicio de directorio **OpenLDAP** sobre **Debian 13 (Trixie)**.

---

## 1. Entorno de implantación

| Parámetro | Valor |
| :--- | :--- |
| **Máquina virtual** | `servidor214` (usuario local `alvaro214`) |
| **Sistema operativo** | Debian 13 (Trixie) `amd64` |
| **Nombre de equipo (FQDN)** | `servidor214.megainfo214.com` |
| **Dirección IP** | `172.26.5.214/16` (adaptador en modo puente) |
| **Dominio LDAP / Base DN** | `megainfo214.com` (`dc=megainfo214,dc=com`) |
| **Servicio y paquetes** | `slapd` (`2.6.10+dfsg-1`) + `ldap-utils` (`2.6.10+dfsg-1`) |
| **Puerto y protocolos** | TCP `389` (`ldap:///`) y socket local (`ldapi:///`) |
| **Backend de almacenamiento** | `mdb` (LMDB) en `/var/lib/ldap` |

---

## 2. Árbol DIT implementado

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
    └── [cn=aweb,ou=group,dc=megainfo214,dc=com — creado en sistemas.ldif y eliminado posteriormente con ldapdelete]
```

---

## 3. Estructura del repositorio

```text
aso-ud6-openldap/
├── README.md                                  # Resumen, entorno, DIT e índice del repositorio
├── docs/
│   ├── memoria-tecnica.md                     # Memoria técnica completa con las 29 capturas comentadas
│   └── Memoria_UD6_OpenLDAP_AlvaroMartin_214.pdf  # Memoria entregable en formato PDF
├── ldif/
│   ├── base.ldif                              # Unidades organizativas ou=people y ou=group
│   ├── sistemas.ldif                          # Grupos POSIX cn=sistemas (2000) y cn=aweb (3000)
│   ├── juan.ldif                              # Usuario uid=juan (contraseña e imagen ocultadas/abreviadas)
│   ├── juanvizuete.ldif                       # Modificación del atributo mail (replace)
│   ├── juanvizuete2.ldif                      # Modificación de gidNumber a 4000 (replace)
│   ├── juanvizuete3.ldif                      # Eliminación del atributo mail (delete)
│   └── juanvizuete4.ldif                      # Alta de nuevo del atributo mail (add)
└── capturas/                                  # 31 capturas numeradas secuencialmente
    ├── 01_instalacion_slapd_ldap_utils.png
    ├── ...
    ├── 30_ldapdelete_y_slapcat_aweb.png
    └── 31_creacion_home_juan.png
```

---

## 4. Orden de aplicación de los ficheros LDIF

1. **[`ldif/base.ldif`](ldif/base.ldif)** — Crea los contenedores `ou=people` y `ou=group` bajo `dc=megainfo214,dc=com`.
2. **[`ldif/sistemas.ldif`](ldif/sistemas.ldif)** — Crea los grupos `sistemas` (`gidNumber: 2000`) y `aweb` (`gidNumber: 3000`) dentro de `ou=group`.
3. **[`ldif/juan.ldif`](ldif/juan.ldif)** — Crea el usuario `juan` dentro de `ou=people`, con `gidNumber: 2000` (asociado al grupo primario `sistemas`), hash `{MD5}` y `jpegPhoto`, seguido de la creación de su directorio `/home/juan` a partir de `/etc/skel` con permisos `2000:2000`.
4. **Modificaciones y borrado con `ldapmodify` / `ldapdelete`** — Pruebas de reemplazo (`juanvizuete.ldif`, `juanvizuete2.ldif`), borrado (`juanvizuete3.ldif`) y adición (`juanvizuete4.ldif`) de atributos sobre `uid=juan`, además del borrado final del grupo de prueba `cn=aweb` mediante `ldapdelete`.

---

## 5. Documentación completa y entregable

- **Documentación en Markdown (con las 31 capturas y subtítulos):** [docs/memoria-tecnica.md](docs/memoria-tecnica.md)
- **Memoria técnica en PDF:** [docs/Memoria_UD6_OpenLDAP_AlvaroMartin_214.pdf](docs/Memoria_UD6_OpenLDAP_AlvaroMartin_214.pdf)
