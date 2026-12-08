# Arquitectura de escena

Sigue una pulsación hasta la escena y decide cuánto tiempo debe conservar cada valor la pantalla.

## Seguir una acción {#action-flow}

Al elegir `Focus` en Night Signal, el entorno envía un `Action` a `Scene::update`. El controlador lee el identificador de acción y la opción seleccionada, y guarda el ambiente en el modelo de la ventana. `Scene::view` filtra el catálogo con ese valor.

```text
input → host → Action → Scene::update → Model
                           ↓             ↓
                     WindowCommand   Scene::view → Node → renderer
```

Construye el árbol en `Scene::view` con las entradas actuales. Delega las solicitudes de red y el foco de un campo en el entorno o en un servicio. Incluye los identificadores de la solicitud y de la pantalla en las respuestas asíncronas para poder descartar las que lleguen a una pantalla cerrada. [Lección de las acciones](/es/guides/start/actions/)

## Asigna el estado según su duración {#state}

| Hora de la vida | Ejemplo | Dónde guardarlo |
| --- | --- | --- |
| Un renderizado | Número de mezclas que coinciden | Calcúlalo a partir de las entradas de la vista |
| Una visita a la pantalla | Texto de la búsqueda | Un espacio de estado con nombre en un hook o en la entrada de la pila |
| Mientras la ventana está abierta | Mezcla guardada en Night Signal | Una clave que incluye el identificador de la mezcla en el modelo de la ventana |
| Después de cerrar la aplicación | Preferencias del usuario | Un archivo, una base de datos o un servidor |

Si guardas en caché una lista filtrada, incluye la consulta y la versión de los datos en sus dependencias. Así, al llegar nuevos registros se recalcula el resultado. [Estado y efectos](/es/guides/hooks/)

## Elige claves para filas, pantallas y portales {#identity}

Usa el identificador del registro como clave de la fila. Da una clave propia a cada entrada de la pila, porque dos visitas al mismo registro pueden tener borradores distintos. Usa `GlobalId` para conservar el estado de un nodo al moverlo a un portal dentro de la misma ventana. El identificador de acción dirige la pulsación o edición a un controlador. Varias filas pueden compartirlo con claves de nodo distintas. [Navegación](/es/libraries/routing/) · [Las capas y los portales](/es/libraries/layers/)

## Separar la escena y el anfitrión {#host}

Prueba la escena sin ventana, dibújala en una ventana nativa o proyéctala en el DOM. El entorno proporciona el área visible y ejecuta los comandos de plataforma disponibles. Al renderizar en el servidor, usa un modelo distinto por solicitud y usa esa instantánea inicial para hidratar el navegador. Registra los adaptadores con `Services` para ejecutar la escena con un servicio de prueba o una implementación del entorno. [Estructura del proyecto](/es/guides/project-structure/) · [Host web](/es/guides/web/)
