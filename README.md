# Pinkeli Store — Panel de Administración Móvil / Web

Aplicación web ligera (SPA sin servidor) diseñada para gestionar el inventario de **Pinkeli Store** directamente desde dispositivos móviles o navegadores web, conectada en tiempo real con Google Drive, Google Sheets y Google Apps Script.

## Arquitectura y Funcionamiento

* **Frontend estático (`index.html`):** Interfaz responsiva con identidad visual de Pinkeli en tonos **rojo vino, crema y beige cálido**, hospedada en GitHub Pages. No almacena credenciales ni llaves privadas en el código fuente.
* **Inventario visual en tarjetas:** Lista de prendas en cuadrícula adaptable (**4 columnas en PC, 3 en tablet y 2 en celular**) que muestra la imagen principal de portada de cada producto junto con su código, nombre, tallas, precio, stock, etiquetas de estado (*Nuevo* / *Agotada*) y botón directo de eliminación.
* **Autenticación OAuth 2.0 (Google Identity Services):** El acceso de escritura está protegido mediante inicio de sesión con Google. Solo las cuentas autorizadas con rol de **Editor** en la carpeta de Drive y en la hoja de cálculo pueden modificar datos o subir archivos.
* **Procesamiento de imágenes en cliente:** Antes de subir cada fotografía, un `<canvas>` redimensiona automáticamente la imagen a un máximo de `1400px` en formato JPEG (calidad 88%) para optimizar el consumo de datos móviles y acelerar la carga en el catálogo público.
* **Automatización de Drive y Sheets:**
  * Calcula automáticamente el siguiente código correlativo (`PK-001`, `PK-002`, etc.).
  * Crea o reutiliza la subcarpeta correspondiente al código en Google Drive.
  * Renombra secuencialmente los archivos (`IMG_001.jpg`, `IMG_002.jpg`, ...) según el orden de selección y asigna permisos públicos de lectura (`anyone: reader`).
  * Inserta o actualiza la fila en Google Sheets y envía una petición de sincronización (`?accion=sincronizar`) a Google Apps Script para refrescar la caché del catálogo web al instante.

## Estructura del Repositorio

```text
├── index.html      # Aplicación web completa (UI visual vino/beige, lógica OAuth, compresión y APIs de Google)
├── .gitignore      # Exclusión de credenciales locales y archivos temporales
└── README.md       # Documentación del proyecto
```