# El universo de Lunita — v1.0.1
Aplicación web instalable (PWA) para colorear. No usa cuentas infantiles, API externas ni anuncios. Incluye 30 ilustraciones originales y un editor con herramientas de dibujo, relleno, borrado, historial, zoom y exportación.

## 1. Requisitos
- Windows 10/11, navegador moderno (Edge/Chrome), Visual Studio Code y extensión Live Server de Ritwick Dey.
- Cuenta gratuita de GitHub y un iPad con Safari actualizado.
- El Apple Pencil es opcional. La presión se usa si el dispositivo la proporciona.
- No requiere Python, Node.js ni Git para ejecutar o publicar.
- Un navegador debe poder almacenar datos localmente (IndexedDB).

## 2. Probar en Windows
1. Extrae el ZIP. Conserva las carpetas icons y dibujos.
2. Abre VS Code > File > Open Folder y selecciona la carpeta que contiene index.html.
3. Instala Live Server desde Extensions (Ctrl+Shift+X) si todavía no lo tienes.
4. Clic derecho sobre index.html > Open with Live Server.
5. Se abrirá una URL tipo http://127.0.0.1:5500/index.html. No abras el archivo con doble clic (file:// no es un servidor).
6. Elige una imagen. Dibuja, rellena, deshaz, reház, cambia el tamaño de la punta, borra y guarda.
7. Abre Mis creaciones y vuelve a entrar al dibujo.

## 3. Publicar gratis
1. En github.com, crea un repositorio nuevo público con el nombre el-universo-de-lunita.
2. Selecciona el contenido de esta carpeta (archivos y subcarpetas), no la carpeta envolvente ni el ZIP. En GitHub elige Add file > Upload files; arrastra los archivos y las carpetas. Verifica que index.html, service-worker.js y las carpetas icons y dibujos estén en la raíz del repositorio.
3. Commit changes en main. En Settings > Pages selecciona Deploy from a branch, main, /(root), Save.
4. Espera a que Pages muestre el estado de despliegue. Abre Visit site. La URL será https://TU-USUARIO.github.io/el-universo-de-lunita/.
5. No subas dibujos importados privados, respaldos, fotografías, PIN ni otros datos personales. El sitio es público; el PIN de la aplicación solo protege la edición local de forma básica, no el acceso al sitio.
6. No necesitas tener tu PC encendida después de publicar.

## 4. Instalar en iPad
1. Abre la URL HTTPS publicada en Safari.
2. Usa Compartir > Añadir a pantalla de inicio (puede estar en Ver más).
3. Activa Abrir como app web si aparece, y toca Añadir.
4. Abre desde su icono. Espera a que la galería descargue las imágenes con internet.
5. Completa un dibujo y toca Guardar.
6. Activa modo avión; cierra y vuelve a abrir la app. Comprueba que se muestran imágenes y creaciones. La primera descarga requiere internet y el modo offline depende de que Safari conserve el caché.

## 5. Gestión de dibujos y respaldo
- Padres (engranaje): crea un PIN de 4–8 cifras la primera vez. Es un control local de conveniencia, no seguridad fuerte.
- Selecciona una o varias imágenes PNG/JPEG/WebP, escribe la categoría (se aplica a todas) y pulsa Agregar dibujos. El nombre es opcional: si lo dejas vacío se usa el del archivo; si lo escribes y eliges varias, se numeran. Usa contornos oscuros cerrados y fondo blanco, con un máximo de 10 MB por imagen. Se almacenará localmente, no se subirá a GitHub.
- Elimina imágenes importadas desde Padres (también se elimina su progreso).
- Exportar respaldo guarda un JSON que contiene tus importaciones y creaciones, no el PIN. Guárdalo en Archivos o en almacenamiento seguro de tu preferencia.
- Restaurar combina los datos; los registros con el mismo ID se reemplazan. No publiques el JSON ni lo compartas con desconocidos.
- Al borrar el almacenamiento de Safari, reinstalar o cambiar de dispositivo/sitio, los datos locales pueden perderse. Haz respaldo frecuentemente y antes de actualizaciones.
- Si olvidas el PIN no hay cuenta central: exporta los respaldos con anticipación; borrar datos locales puede eliminar los dibujos y el PIN.
- Puedes importar dibujos de personajes que tengas derecho a usar. El paquete incluye solo diseños originales, no material de franquicias.

## 6. Mantener el catálogo común para todos los dispositivos
Opcional: agregar imágenes originales o con permiso de redistribución a dibujos/; añade una entrada con ID único en dibujos.json, por ejemplo:
```json
{"id":"original-31","name":"Mi dibujo nuevo","category":"Fantasía","src":"dibujos/31.png"}
```
Agrega el archivo a FILES en service-worker.js y sube el número de versión de CACHE (por ejemplo, de lunita-v1.0.1 a lunita-v1.0.2). Sube todos los archivos modificados en un mismo commit. Comprueba la publicación, abre la app con internet, espera y vuelve a abrirla para activar la nueva versión. No cambies el nombre del repositorio ni los ID existentes si deseas conservar las creaciones. No subas dibujos privados al catálogo público.

## 7. Herramientas
Pincel, lápiz, marcador, crayón y acuarela (simulados mediante Canvas), relleno de áreas delimitadas por el dibujo original, borrador que no destruye los contornos, historial de 15 acciones, zoom hasta 250%, herramienta Mover para desplazar el lienzo ampliado, guardado local y exportación PNG. Los pinceles no son un motor de pintura profesional. El relleno puede salir de un área si el contorno tiene huecos.

## 8. Validación
El código y los archivos se verificaron estáticamente. Se comprobó el algoritmo de relleno en una prueba aislada. El entorno de creación no contaba con un ejecutable funcional de Chromium para realizar todas las pruebas visuales/end-to-end. Se necesita confirmar el comportamiento en tu PC y, especialmente, en Safari/iPad con el Apple Pencil real.
