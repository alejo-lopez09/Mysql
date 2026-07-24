# Instalación y Configuración de MySQL

## Información del Estudiante
* **Nombre completo:** Alejandro Lopez Quintero
* **Sistema Operativo:** Windows 11

---

## Proceso de Instalación

El proceso de Onboarding e instalación del entorno local de base de datos se realizó siguiendo estos pasos generales:

1. **Descarga e Inicio del Instalador:** Se descargó el ejecutable oficial `MySQL Installer` y se seleccionó la instalación de los componentes de **MySQL Server 8.0** y la herramienta gráfica **MySQL Workbench 8.0**.
2. **Configuración de Credenciales:** Durante la fase de configuración (*Accounts and Roles*), se definió la clave de seguridad para el usuario administrador `root` y se estableció el servicio para ejecutarse automáticamente en el sistema.
3. **Completado de Configuración:** Se aplicaron las configuraciones del servidor y se verificó que el servicio de MySQL estuviese en ejecución correctamente.
4. **Verificación en MySQL Workbench:** Se abrió la aplicación MySQL Workbench y se comprobó la disponibilidad del bloque de conexión por defecto **Local instance MySQL80** (`localhost:3306`).
5. **Prueba y Validación del Entorno:** Se ingresó a la instancia local y se ejecutó la sentencia SQL de comprobación para confirmar la versión del motor, el usuario conectado y la fecha/hora actual del servidor.

---

## Galería de Evidencias

### 1. Instalador en Ejecución
Proceso de descarga y aplicación de cambios durante la instalación de MySQL Server y MySQL Workbench.

![Proceso de Instalación](image7.png)

---

### 2. Configuración de Credenciales del Usuario Root
Definición de la contraseña del usuario administrador `root` durante el asistente de configuración.

![Configuración de Contraseña](contrasena.png)

---

### 3. Interfaz de MySQL Workbench
Pantalla principal de MySQL Workbench mostrando la conexión **Local instance MySQL80** lista para ingresar.

![Instancia Local de Workbench](/img/workbench_home.png)

---

## Validación del Entorno

Para certificar que el motor de base de datos y la interfaz gráfica están completamente funcionales, se ejecutó la siguiente consulta en el editor SQL:

```sql
-- Consulta de validación de entorno
SELECT VERSION() AS 'Versión de MySQL', 
       CURRENT_USER() AS 'Usuario Actual', 
       NOW() AS 'Fecha y Hora del Servidor';