# Parte 6A — Script de inserción masiva de usuarios en OpenLDAP

**Ciclo Formativo:** CFGS Administración de Sistemas Informáticos en Red (2.º ASIR)  
**Módulo:** Administración de Sistemas Operativos (ASO)  
**Unidad Didáctica:** UD6 — Instalación y configuración de OpenLDAP (RA1 · Criterio j)  
**Alumno:** Álvaro Martín (`alvaro214` · Equipo 214)  
**Fecha:** 18/12/2026

En esta parte se automatiza el alta masiva de usuarios en el servidor **OpenLDAP** (`servidor214.megainfo214.com` · `dc=megainfo214,dc=com`) mediante el script `creacionUsuarios.sh`, leyendo los datos desde `datos.txt` y sus fotografías desde `imagenes/` para generar `usuarios.ldif` e insertarlos con `ldapadd`.

---

## 1. Estructura de `~/creacionMasiva` y `datos.txt`

Se descomprime `script_usuarios.tar.gz` dentro de `~/creacionMasiva` obteniendo `datos.txt` y el directorio `imagenes/` (`adrian.jpg`, `luisa.jpg`, `maria.jpg`, `rosa.jpg`).

```bash
tree
cat datos.txt
```

![Estructura de creacionMasiva y datos.txt](../capturas/parte6/01_creacion_masiva_tree_datos.png)
*Figura 1. Árbol de directorios en `~/creacionMasiva` (`tree`) y contenido de `datos.txt` con los 4 usuarios a dar de alta.*

---

## 2. Script `creacionUsuarios.sh` y generación de `usuarios.ldif`

El script `creacionUsuarios.sh` recorre cada línea de `datos.txt`, extrae los campos separados por comas (`cut -d, -f1..5`), incrementa `uidNumber` a partir de `2001`, cifra las contraseñas en `{MD5}` con `slappasswd` y genera `usuarios.ldif`.

```bash
./creacionUsuarios.sh
cat usuarios.ldif
```

![Contenido del script creacionUsuarios.sh](../capturas/parte6/02_script_creacion_usuarios.png)
*Figura 2. Edición de `creacionUsuarios.sh` en `~/creacionMasiva` con `nano`.*

![Salida de usuarios.ldif generado](../capturas/parte6/03_usuarios_ldif_generado.png)
*Figura 3. Ejecución de `./creacionUsuarios.sh` y visualización del fichero `usuarios.ldif` generado.*

---

## 3. Inserción en OpenLDAP (`ldapadd`) y verificación (`slapcat`)

Se insertan las 4 nuevas cuentas (`rcarmona`, `alopez`, `mdominguez`, `lperez`) mediante `ldapadd` y se comprueba con `sudo slapcat` que las entradas quedan almacenadas correctamente.

```bash
ldapadd -x -W -D "cn=admin,dc=megainfo214,dc=com" -f usuarios.ldif
sudo slapcat
```

![Inserción de usuarios con ldapadd](../capturas/parte6/04_ldapadd_usuarios.png)
*Figura 4. Inserción masiva de `rcarmona`, `alopez`, `mdominguez` y `lperez` mediante `ldapadd`.*

![Verificación con slapcat de uid=lperez](../capturas/parte6/05_slapcat_lperez.png)
*Figura 5. Salida de `sudo slapcat` mostrando la entrada `uid=lperez,ou=people,dc=megainfo214,dc=com`.*
