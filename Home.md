# CrazyDisplay APP Wiki
## Introducción
CrazyDisplay es una aplicación Android diseñada para facilitar la conexión y control de dispositivos a través de una red. La aplicación permite a los usuarios ingresar una dirección IP específica y establecer una conexión para controlar funciones remotas.

## Configuración y Requisitos
Entorno de Desarrollo
Android Studio: Se recomienda la última versión estable para asegurar la compatibilidad.
SDK de Android
Versión Mínima: Especificar la versión del SDK de Android requerida para la aplicación.
Dependencias Externas
Listar cualquier biblioteca o herramienta adicional necesaria para ejecutar el proyecto.
Estructura del Proyecto
Componentes Principales
MainActivity: La actividad principal que gestiona la interfaz de usuario para la conexión a una dirección IP.
Validación de la Dirección IP
IPADDRESS_PATTERN: Una expresión regular utilizada para validar el formato de la dirección IP ingresada por el usuario.
Manejo de Conexiones
Socket: Se utiliza para establecer una conexión de red con el dispositivo objetivo utilizando la dirección IP y el puerto especificados.

## Guía de Uso
Conectar a un Dispositivo
Ingresar Dirección IP: El usuario debe ingresar una dirección IP válida en el campo proporcionado.
Validación: La aplicación valida el formato de la dirección IP.
Establecimiento de la Conexión: Al presionar el botón de conexión, la aplicación intenta establecer una conexión con el dispositivo.