# Nails Studio para Android

Este repositorio crea solo el archivo **NailsStudio.apk** para instalar en el celular.

- Funciona **sin internet**: citas, clientas, pagos, fotos e imágenes se guardan y se crean en el celular.
- Solo usan internet WhatsApp y el envío de respaldos a Google Drive. Al tocar *Respaldo* sale la opción "Compartir"; elegí **Drive**.
- Las imágenes (facturas, datos de pago, promociones, tarjeta de fidelidad) abren el menú "Compartir" para guardarlas o mandarlas por WhatsApp.

## Cómo subirlo a GitHub (una sola vez)

1. Entrá a github.com → **New repository** → nombre `nails-studio` → elegí **Private** → *Create repository*.
2. En el repositorio nuevo tocá **uploading an existing file**.
3. Descomprimí `nails-studio-android.zip` en la computadora y arrastrá **todo el contenido** de la carpeta (no la carpeta misma) → **Commit changes**.
4. Revisá que exista la carpeta `.github/workflows`. Si no aparece (la compu a veces esconde las carpetas que empiezan con punto):
   **Add file → Create new file**, escribí como nombre `.github/workflows/apk.yml`, pegá el contenido del archivo `apk.yml` → **Commit changes**.

## Cómo descargar la app

1. Entrá a la pestaña **Actions**: verás "Crear APK de Nails Studio" trabajando (tarda unos 10 minutos).
2. Cuando tenga ✅, andá a **Releases** (a la derecha en la página principal) y descargá **NailsStudio.apk** desde el celular.
3. Abrilo y aceptá "Instalar apps de origen desconocido" si el celular lo pide.
4. Activá con tu nombre de licenciataria y tu código.

Cada vez que se cambie algo en el repositorio se crea una versión nueva en Releases. Instalala encima de la anterior: **tus datos no se borran**.

## Importante

- Mantené el repositorio **privado**: la carpeta `firma` tiene la firma de la app.
- Antes de cambiar de celular o borrar la app, hacé un respaldo.

© 2026 Angie Pamela García Flores. Todos los derechos reservados. Ver `LICENSE`.
