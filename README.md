# ⌨️ Comandos de Windows

Una chuleta web con los comandos de Windows (CMD) que vamos dando en clase: qué hace cada uno, ejemplos con captura de pantalla, redirectores y atajos.

🌐 **Web:** https://palittaa.github.io/Comandos-de-Windows/

## ✨ Qué incluye

- **Tabla de comandos** con descripción y captura de pantalla (clic en la imagen para verla grande).
- **Redirectores** (`>` y `>>`) explicados aparte.
- **Atajos** del teclado y de `doskey`.
- **Buscador** para encontrar un comando rápido.
- **Temas y personalización** (🎨 Tema): colores, modo claro/oscuro, fuente, fondo, esquinas y hasta confeti.

> En los comandos, lo que va entre `[corchetes]` es algo que tú tienes que escribir. Por ejemplo, `cd [carpeta]` sería `cd Documentos`.

## 👀 Para ver la web

Solo entra al enlace de arriba. Se abre en **modo lectura**, así nadie puede romper nada.

## ✏️ Para editar (solo la autora)

1. Pulsa **🔒 Editar** e introduce la contraseña.
2. Añade, edita o borra comandos, redirectores y atajos. Las imágenes se pueden subir o pegar con `Ctrl+V`.
3. Los cambios se guardan solos en el repositorio (`data.json`), así que se ven igual en cualquier dispositivo.
4. Al terminar, pulsa **🔓 Salir de edición**.

## 🗂️ Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La web completa (diseño y funcionamiento). |
| `data.json` | Los datos: comandos, imágenes, redirectores, atajos y tema. |
| `README.md` | Este archivo. |

## 🛠️ Cómo está hecho

- HTML, CSS y JavaScript en un único archivo, sin frameworks ni dependencias.
- Publicado con **GitHub Pages**.
- Los datos se guardan en `data.json` mediante la API de GitHub. El token de acceso se guarda **cifrado** (AES-GCM) con la contraseña, así que solo quien la conozca puede editar.

## 🚀 Usarlo en tu propio repositorio

1. Haz un fork o copia `index.html` y `data.json` en tu repo.
2. Activa Pages en *Settings → Pages* (rama `main`, carpeta `/ (root)`).
3. Crea un token fine-grained en GitHub con permiso **Contents: Read and write** solo para ese repo.
4. Abre tu web, pulsa **🔒 Editar**, pega el token y elige una contraseña larga.
