# Brasa & Punto

Página estática para una tarea de Entorno de Desarrollo Web. Está hecha con HTML, CSS y JavaScript, con cinco imágenes originales generadas para este proyecto. La portada y sus textos son propios; el diseño toma como referencia general una web de parrilla y no representa al restaurante usado como inspiración.

## Contenido

- Portada con imagen principal y llamadas a la acción.
- Secciones de presentación, carta, experiencia, atributos y contacto.
- Diseño adaptable a celulares y menú móvil.
- Sin dependencias ni proceso de compilación.

## Sitio publicado

La versión pública se encuentra en [Brasa & Punto](https://jluisrimari.github.io/brasa-y-punto-estudio/).

## Publicación en Render

1. Crea un repositorio público en GitHub y sube todos los archivos de esta carpeta.
2. En Render, selecciona **New + → Static Site** y conecta ese repositorio.
3. Deja vacíos el comando de compilación y la carpeta de publicación como `.` (raíz del repositorio).
4. Pulsa **Deploy Static Site**. Render generará una dirección pública `onrender.com`.

También se incluye `render.yaml` para describir el servicio estático.

## Enlace público con GitHub Pages

El sitio también puede publicarse directamente desde este repositorio en GitHub Pages, sin un servidor ni proceso de compilación. Una vez activado, el enlace tiene el formato `https://JLuisRimari.github.io/brasa-y-punto-estudio/`.

## Publicación en GitHub desde la terminal

```bash
git init
git add .
git commit -m "Primera versión del sitio Brasa y Punto"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/brasa-y-punto.git
git push -u origin main
```

Luego conecta el repositorio a Render.

## Edición

- Cambia textos y secciones en `index.html`.
- Colores, tamaños y distribución están en `styles.css`.
- El menú móvil está en `script.js`.
- Las imágenes están en `assets/`.

Los precios y el correo de contacto son datos de muestra para el proyecto; cámbialos si tu profesor solicita información distinta.
