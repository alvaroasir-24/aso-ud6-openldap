# Parte 6B — Interfaz gráfica del directorio LDAP (Evolution y LAM)

**Ciclo Formativo:** CFGS Administración de Sistemas Informáticos en Red (2.º ASIR)  
**Módulo:** Administración de Sistemas Operativos (ASO)  
**Unidad Didáctica:** UD6 — Instalación y configuración de OpenLDAP (RA1 · Criterio j)  
**Alumno:** Álvaro Martín (`alvaro214` · Equipo 214)  
**Fecha:** 18/12/2026

En esta parte se documenta la verificación y administración gráfica del directorio OpenLDAP mediante la libreta de direcciones en **Evolution** y el panel web **LDAP Account Manager (LAM v9.8)**.

---

## 1. Comprobación de contactos en Evolution

En la libreta de direcciones LDAP `alvaro214cliente` dentro de **Evolution** aparecen los **6 contactos** sincronizados (`CarmonaSanchez, rcarmona`, `DominguezHuertas, mdominguez`, `fernandez, juan`, `LopezSuarez, alopez`, `PerezGonzalez, lperez` y `sistemas`).

![Libreta LDAP en Evolution con los 6 contactos](../capturas/parte6/06_evolution_contactos_masivos.png)
*Figura 1. Libreta `alvaro214cliente` en Evolution mostrando los 6 contactos del directorio LDAP.*

---

## 2. Gestión gráfica vía web con LDAP Account Manager (LAM)

### 2.1. Instalación y configuración del perfil de servidor en LAM

Se instala el paquete `ldap-account-manager` (v9.8), se configura la conexión hacia `ldap://172.26.5.214:389` (sin TLS) con el método `Lista fijada` (`cn=admin,dc=megainfo214,dc=com`) y los sufijos `ou=people,dc=megainfo214,dc=com` y `ou=group,dc=megainfo214,dc=com`.

![Instalación de ldap-account-manager](../capturas/parte6/07_lam_instalacion.png)
*Figura 2. Paquete `ldap-account-manager` (versión 9.8) instalado en el sistema.*

![Preferencias del servidor en LAM](../capturas/parte6/08_lam_ajustes_servidor.png)
*Figura 3. Pestaña `Ajustes generales` en LAM configurando `ldap://172.26.5.214:389` y `cn=admin,dc=megainfo214,dc=com`.*

![Tipos de cuentas activos en LAM](../capturas/parte6/09_lam_tipos_cuentas.png)
*Figura 4. Pestaña `Tipos de cuentas` definiendo `ou=people,dc=megainfo214,dc=com` y `ou=group,dc=megainfo214,dc=com`.*

### 2.2. Listado de usuarios y ficha de `alopez` con fotografía

Dentro de LAM se listan los **5 usuarios** presentes en `ou=people` (`alopez`, `juan`, `lperez`, `mdominguez` y `rcarmona`) y se abre la ficha de `alopez LopezSuarez`, verificando su correo (`alopez@gmail.com`) y su fotografía (`jpegPhoto`).

![Listado de usuarios en LAM](../capturas/parte6/10_lam_lista_usuarios.png)
*Figura 5. Vista `Usuarios` en LAM listando los 5 usuarios del directorio con sus UIDs y GIDs.*

![Ficha de alopez LopezSuarez en LAM con fotografía](../capturas/parte6/11_lam_detalle_alopez_foto.png)
*Figura 6. Ficha del usuario `alopez LopezSuarez` en LAM mostrando `alopez@gmail.com` y su fotografía.*
