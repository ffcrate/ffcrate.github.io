# Crea Night Signal

Crea una aplicación de música con un catálogo donde buscar, una lista de mezclas guardadas y un reproductor que sigue sonando al cambiar de pantalla.

## Lecciones

1. [Abre la primera ventana](/es/guides/start/first-window/index.md)

   Abre Night Signal y observa cómo una escena de Rust proporciona el contenido de una ventana nativa.

2. [Crea una tarjeta para una mezcla](/es/guides/start/components/index.md)

   Usa el mismo registro del catálogo para el título, la portada y la clave de la tarjeta. Adapta las portadas a ventanas anchas y estrechas.

3. [Filtra las mezclas por ambiente](/es/guides/start/actions/index.md)

   Envía el ambiente seleccionado desde un botón personalizado a la escena y muestra las mezclas que coincidan.

4. [Añade un buscador al catálogo](/es/guides/start/search/index.md)

   Guarda la consulta en el estado de la pantalla y filtra por la consulta y el ambiente seleccionado.

5. [Abre una mezcla y vuelve a la búsqueda](/es/guides/start/navigation/index.md)

   Usa una pila de navegación para el estado de cada pantalla y el identificador de la mezcla para guardar las favoritas.

6. [Mantén el reproductor activo al navegar](/es/guides/start/playback/index.md)

   Controla el reproductor de audio a través del entorno anfitrión, muestra su posición y mantenlo montado cuando cambien las pantallas de encima.

## Prueba la aplicación terminada {#result}

Elige `Listen now` para reproducir Relay at Dusk. Mientras suena, selecciona `Unwind`, abre Glass Tide y pulsa `Save`. Abre `Saved` para encontrar Glass Tide. Relay at Dusk debería seguir sonando. En la vista de teléfono, arrastra el minirreproductor hacia arriba para mostrar la barra de progreso y los controles.

## Cómo seguir el curso {#how-to-follow}

Empieza por la primera lección. Cada etapa se puede ejecutar por separado desde el mismo ejemplo en `examples/night-signal`. Usarás `ffcrate::view!` para la interfaz y Rust para el estado, las acciones y las peticiones al entorno anfitrión. El ejemplo incluye los tres clips de audio y sus portadas.

Puedes probar cada etapa en el navegador. Para ejecutarla en tu equipo, instala Rust y las herramientas de compilación nativas de macOS o Windows. [Instalar Rust](https://www.rust-lang.org/tools/install)

## Después de la última lección {#next}

Ejecuta las pruebas de teclado y accesibilidad, compila la aplicación de escritorio y exporta una página que puedas servir por HTTP. [Prueba y publica Night Signal](/es/guides/ship/)

Con Field Notes descargarás un archivo, recuperarás un borrador después de cerrar la aplicación y manejarás un permiso denegado. [Crea Field Notes](/es/guides/field-notes/)
