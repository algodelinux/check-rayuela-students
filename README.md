# 📂 check-rayuela-students

Este script en **Perl** permite identificar y generar archivos de limpieza para aquellos alumnos que no se encuentran en el fichero de exportación de datos de **Rayuela** (el sistema de gestión educativa de Extremadura) pero que aún mantienen cuentas activas en el servidor **LDAP** del centro.

---

## 🛠️ ¿Qué hace este script?

El script realiza una comparación cruzada entre una exportación oficial de Rayuela y los usuarios actuales en el directorio LDAP. Su funcionamiento se divide en tres pasos principales:

1.  **Extracción 📦**: Descomprime el archivo `.zip` de Rayuela y procesa el archivo `Alumnos.xml`.
2.  **Comparación 🔍**: Cruza los `uid` (logins) del XML con los usuarios de la unidad organizativa (OU) de alumnos en LDAP.
3.  **Generación de salida 📄**: Si detecta un alumno en LDAP que NO está en el XML (y cuyo *home* esté en `/home/alumnos/`), genera:
    * `bajas_alumnos.ldif`: Instrucciones para eliminar al usuario y su grupo de LDAP.
    * `borrar_homes.sh`: Comandos de Bash para eliminar sus directorios personales.

---

## 📋 Requisitos Previos

Para que el script funcione correctamente, asegúrate de tener instaladas las siguientes dependencias de Perl:

* `Net::LDAP` (Para la conexión con el servidor de identidades).
* `XML::LibXML` (Para el parseo eficiente del archivo de alumnos).
* `Archive::Extract` (Para manejar el archivo comprimido).

---

## 🚀 Guía de Uso

### 1. Configuración inicial
Antes de ejecutarlo, edita las variables de configuración en el inicio del script:
* `$ldap_server`: IP o nombre de tu servidor LDAP.
* `$base_dn`: El DN base de tu centro (ej. `dc=instituto,dc=extremadura,dc=es`).

### 2. Ejecución
Dale permisos de ejecución y pásale como argumento el archivo ZIP exportado de Rayuela:

```bash
chmod +x check-rayuela-students.pl
./check-rayuela-students.pl ExportacionDatosAlumnado.zip
