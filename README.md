# Rep & Ser — web estática

Réplica de las seis páginas exportadas de repser.es, hecha con HTML, CSS y JavaScript sin frameworks, dependencias de npm ni proceso de compilación.

## Archivos

```text
index.html          Inicio
cafe-camali-y-repser-unidos-para-donar-sus-beneficios-a-adace.html  Noticia de ADACE
cafe-camali.html    Café Camali
servicios.html      Nuestros servicios / Otros productos
conocenos.html      Conócenos y contacto
politica-de-privacidad.html  Política de privacidad
css/styles.css     Estilos y adaptación a móvil
js/main.js         Menú móvil
images/            Todas las imágenes, logotipos y favicon
fonts/             Poppins y Montserrat, servidas localmente
videos/            Vídeo local de la noticia de ADACE
.nojekyll          Publicación directa en GitHub Pages
```

Las seis páginas contienen su HTML completo. La navegación y los datos de contacto funcionan sin JavaScript. No se necesita WordPress, PHP ni una base de datos.

## Ver el proyecto

Abre `index.html` en el navegador. También puedes iniciar un servidor local desde esta carpeta:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Después abre `http://127.0.0.1:8000`. Para detener el servidor, pulsa `Ctrl+C`.

## Subir a GitHub y publicar

1. Crea un repositorio en tu cuenta de GitHub.
2. Sube el contenido de esta carpeta a la raíz del repositorio. `index.html` debe quedar en la raíz, junto con las carpetas `css`, `js`, `images`, `fonts` y `videos`.
3. En el repositorio, abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta **/ (root)**, y guarda.
6. Cuando termine la publicación, GitHub mostrará la dirección de la web.

Si prefieres usar Git desde la terminal, después de crear el repositorio vacío en GitHub:

```sh
git init -b main
git add .
git commit -m "Añadir web estática de Rep & Ser"
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git push -u origin main
```

Sustituye `TU_USUARIO` y `TU_REPOSITORIO` por los tuyos. Todas las rutas internas son relativas, por lo que también funcionan bajo una dirección como `https://TU_USUARIO.github.io/TU_REPOSITORIO/`.

## Contenido y contacto

- Se han conservado los textos, colores, imágenes y secciones de las seis páginas aportadas, con ajustes de distribución para pantallas pequeñas.
- Las imágenes de fondo y fuentes que la exportación seguía enlazando a distancia se han guardado en el proyecto. El diseño no necesita cargar recursos del tema de WordPress.
- Los formularios de Jetpack estaban vacíos en los HTML exportados. Se han sustituido por enlaces de correo (`info@repser.es`) y teléfono (`670 21 86 08`). No existe un formulario con envío automático. Para añadirlo será necesario conectar un servicio de formularios o un servidor.
- El vídeo explicativo de la cafetera se abre en YouTube desde una imagen local. El mapa de Albacete se carga desde Google Maps y la entrevista abre en COPE. Estos servicios necesitan conexión a Internet. El vídeo de la noticia de ADACE está en la carpeta `videos/`.
- La política de privacidad está guardada en `politica-de-privacidad.html`. El catálogo PDF sigue apuntando a repser.es. La noticia de ADACE, sus seis imágenes y el vídeo (`videos/VIDEO-2023-09-13-10-08-20.mp4`) están guardados localmente. Antes de retirar esa instalación, habrá que aportar el catálogo PDF y cambiar su enlace por un archivo local.
- Las fotos de la Feria de Albacete son estáticas, sin enlaces ni ampliación.

## Editar

Los textos están en los archivos `.html`. Los colores, tamaños, espaciados y reglas para móvil están en `css/styles.css`. El correo y teléfono aparecen en las páginas correspondientes y en el pie compartido: al cambiarlos, actualiza sus apariciones en todos los HTML.

El proyecto está preparado para subirlo; no se ha creado ni publicado ningún repositorio remoto.
