# Web desde cero

Guía práctica en español para crear tu primera página web. Aprende los fundamentos de HTML, CSS y JavaScript con una lista de estudio interactiva.

## Empieza aquí

1. Descarga el repositorio desde **Code → Download ZIP** o clónalo con Git.
2. Abre `index.html` en tu navegador.
3. Añade una tarea, márcala como completada y vuelve a abrir la página para comprobar que se conserva.
4. Abre `index.html` en un editor de texto y prueba a cambiar el título o los colores.

## Qué contiene

- [index.html](index.html) — ejemplo completo con estructura, estilos e interacción.
- Este README — explicación de los conceptos y ejercicios para practicar.

## 1. HTML: estructura

HTML describe el contenido. Usa etiquetas según su función: `h1` para el título principal, `p` para párrafos, `button` para acciones y `ul` para listas. El atributo `lang="es"` indica el idioma del documento.

Ejemplo mínimo:

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Mi primera web</title>
  </head>
  <body>
    <h1>Hola, mundo</h1>
    <p>Esta es mi primera página.</p>
  </body>
</html>
```

Guarda el contenido como `index.html` y ábrelo en el navegador. El bloque `head` contiene datos del documento y `body` contiene lo que se muestra.

## 2. CSS: presentación

CSS define el aspecto. Un selector elige elementos y una regla cambia sus propiedades. Puedes añadir este bloque dentro de `head`:

```html
<style>
  body { font-family: system-ui, sans-serif; margin: 2rem; }
  h1 { color: #2457a7; }
</style>
```

Los espacios como `margin` separan elementos. Usa `max-width` para limitar el ancho y `@media` cuando necesites adaptar el diseño a pantallas pequeñas.

## 3. JavaScript: interacción

JavaScript permite responder a acciones. Este ejemplo cambia un mensaje al pulsar un botón. Colócalo dentro de `body`, cerca del final:

```html
<button id="saludar" type="button">Saludar</button>
<p id="mensaje" aria-live="polite"></p>
<script>
  document.querySelector('#saludar').addEventListener('click', () => {
    document.querySelector('#mensaje').textContent = '¡Hola!';
  });
</script>
```

`querySelector` encuentra un elemento, `addEventListener` escucha un evento y `textContent` cambia el texto visible.

## 4. Explora el ejemplo

En `index.html` busca estas tres partes:

- `<style>`: colores, espacios y diseño adaptable.
- `<main>`: formulario, contador y lista de tareas.
- `<script>`: añade tareas, cambia su estado y guarda la lista en el navegador cuando el almacenamiento local está disponible.

Los datos se guardan en ese navegador y dispositivo. Si borras los datos del sitio, se pueden perder.

## 5. Practica

1. Cambia el título y el color principal. Recarga la página para ver el resultado.
2. Añade una descripción debajo del título con una etiqueta `p`.
3. Crea una tarea, complétala y recarga. Comprueba que mantiene su estado.
4. Abre la página en una ventana estrecha y revisa que todo siga siendo legible.
5. Crea una página nueva con una lista de tus recursos favoritos y enlázalos con etiquetas `a`.

## Publicación

Puedes compartir los archivos directamente. También puedes usar GitHub Pages desde la configuración del repositorio, en **Settings → Pages**, si está disponible para tu cuenta. Selecciona la rama `main` y la carpeta raíz como origen cuando aparezcan esas opciones. La dirección publicada se muestra en esa sección.

## Más recursos

- [MDN Web Docs: aprendizaje de desarrollo web](https://developer.mozilla.org/es/docs/Learn)
- [Guía de inicio de GitHub](https://docs.github.com/es/get-started)
