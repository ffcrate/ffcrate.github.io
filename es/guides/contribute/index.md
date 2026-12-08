# Desarrollar y verificar un cambio

Muestra el cambio en Storybook, prueba la escena y ejecuta el entorno afectado.

## Reproduce el comportamiento en una historia {#story}

Construye la historia con el componente y las funciones de respuesta que usa la aplicación. Usa datos de prueba locales para estados como listas vacías o solicitudes fallidas. Si el comportamiento requiere una API del sistema, inclúyelo en la historia nativa y comprueba el diseño compartido en el navegador. [Storybook](/es/libraries/storybook/)

## Elige una prueba que detecte la regresión {#tests}

Usa una prueba de Rust para una regla sin interfaz. Con Testkit, monta una escena en un área de tamaño conocido y envía las acciones relevantes. Si el paso depende del teclado, un diálogo o un permiso del sistema, ejecútalo en la plataforma de destino.

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

La prueba de Night Signal comprueba que Atrás conserva la consulta y que una respuesta de audio tardía mantiene seleccionada la nueva pista. [Clase de prueba de la UI](/es/guides/ship/verify/)

## Inspect development builds {#debug}

Abre DevTools para inspeccionar un nodo montado, el estado de sus hooks y las acciones recientes. Con Fast Refresh, el entorno puede recargar una escena compatible en el mismo proceso. Si se pierde el estado al recargar, revisa la ABI de la escena y comprueba si cambiaron las claves del nodo o del hook. [DevTools](/es/libraries/devtools/) · [Fast Refresh](/es/libraries/fast-refresh/)

## Reconstruir los docs y los objetivos de liberación {#docs}

Actualiza el ejemplo y la API juntos. Los fragmentos del curso salen de los archivos Rust enlazados. Vuelve a compilar el sitio y prueba la vista previa, los enlaces y el botón de copia. Antes de publicar, compila con las características previstas y ejecuta el binario final. [Rust API](/es/api/) · [Guía de lanzamiento](/es/guides/delivery/)
