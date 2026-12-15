# Amigo secreto

La página pública es solo para los participantes. No muestra herramientas de administración. La lista aparece leyendo `sorteo.txt`, que se publica junto a `index.html` en GitHub Pages.

## Crear el sorteo en el computador del administrador

1. Descarga este paquete y descomprímelo.
2. Instala Python 3 si todavía no está instalado.
3. Abre una terminal en esta carpeta y ejecuta:

   ```bash
   python -m pip install -r requirements.txt
   python generar_sorteo.py
   ```

4. Escribe un nombre por línea. Presiona Enter en una línea vacía para terminar.
5. El script crea dos archivos:
   - `sorteo.txt`: lista de nombres y asignaciones cifradas. Este archivo se sube al repositorio público junto a `index.html`.
   - `claves_admin.csv`: asignaciones y claves para el administrador. Es privado y está excluido de Git por `.gitignore`; no lo subas ni lo compartas completo.
6. Envía a cada participante su clave de cuatro dígitos por separado.

Cada ejecución crea un nuevo sorteo y reemplaza esos archivos. El sorteo nunca asigna a una persona a sí misma.

## Publicar en GitHub Pages

Sube `index.html` y `sorteo.txt` a la raíz del repositorio. No subas `claves_admin.csv`. Activa GitHub Pages desde **Settings → Pages**, seleccionando la rama `main` y la carpeta `/ (root)`. Comparte la dirección publicada del sitio. Los participantes eligen su nombre, ingresan su clave y ven su asignación.

## Privacidad

Los nombres son visibles para que cada persona pueda encontrar el suyo. Las asignaciones se cifran individualmente con AES-GCM y una clave derivada de la clave de cuatro dígitos. El archivo público no contiene las claves. Una clave de cuatro dígitos ofrece privacidad casual; alguien con conocimientos técnicos puede intentar adivinarla. No uses este sistema para información sensible.
