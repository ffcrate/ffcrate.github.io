# Prueba y publica Night Signal

Ejecuta las pruebas de interfaz, compila el ejecutable de escritorio y exporta la primera pantalla a HTML.

## Lecciones

1. [Prueba la búsqueda, la navegación y la reproducción](/es/guides/ship/verify/index.md)

   Ejecuta la escena con Testkit y luego comprueba el sonido y el teclado en la aplicación abierta.

2. [Compila una versión de escritorio](/es/guides/ship/desktop-release/index.md)

   Compila Night Signal con sus portadas y archivos de audio, y comprueba las dependencias del destino de publicación.

3. [Exporta la primera pantalla a HTML](/es/guides/ship/web-host/index.md)

   Renderiza la misma escena de Rust a HTML y compara el archivo con la versión interactiva en el navegador.

4. [Comprueba el diseño y la entrada nativa en móviles](/es/guides/ship/mobile-host/index.md)

   Prueba el reproductor compacto en el navegador. Luego comprueba el teclado del sistema y la navegación en el Storybook nativo.

## Empieza por el ejemplo completo {#starting-point}

Usa la etapa `playback` del repositorio. Contiene la aplicación completa, así que puedes empezar aquí sin pasar por el resto del curso. [Crea Night Signal](/es/guides/start/)

## Qué se comprueba en cada lección {#host}

Empieza por las pruebas de comportamiento. La lección de escritorio compila el ejecutable con el audio y las portadas. La lección web exporta la escena inicial a HTML. En móviles, compara la vista previa con la entrada del sistema en el Storybook nativo.

## Prueba en la plataforma de destino {#boundary}

Las pruebas sin ventana comprueban la búsqueda y la navegación hacia atrás. Antes de publicar, revisa el grafo de dependencias con el destino y las características exactas. Después comprueba el sonido y el foco de teclado en la aplicación instalada.
