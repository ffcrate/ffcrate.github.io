# Crea Field Notes

Descarga un archivo de texto, recupera un borrador después de cerrar la aplicación y exige desbloquear el espacio antes de abrirlo.

## Lecciones

1. [Descarga un archivo y verifica su contenido](/es/guides/field-notes/network-request/index.md)

   Inicia una descarga HTTP desde un botón y muestra el archivo después de que el entorno verifique su huella.

2. [Guarda y recupera un borrador](/es/guides/field-notes/session-files/index.md)

   Guarda una nota editada en un archivo y léela después de recargar.

3. [Bloquea y desbloquea el espacio de trabajo](/es/guides/field-notes/local-access/index.md)

   Crea una pantalla de bloqueo que compruebe el desbloqueo antes de permitir recuperar un borrador.

## Qué harás en las tres etapas {#what-you-will-build}

Pide al navegador que descargue el informe adjunto a esta guía y muéstralo tras verificar su huella. Luego guarda una nota en un archivo y recupérala tras recargar. Añade una pantalla de bloqueo para que el borrador solo se abra después de desbloquearla.

## Ejecuta los ejemplos {#what-to-bring}

Abre las vistas previas de las lecciones para ejecutar la escena de `examples/field-notes`. Si sirves la documentación en tu equipo, usa HTTPS o una dirección de bucle local para que el navegador pueda abrir el sistema de archivos privado del origen. [Especificación del sistema de archivos](https://fs.spec.whatwg.org/)

## Decide qué se conserva al recargar {#what-to-carry-into-your-app}

La vista previa guarda el borrador en un archivo y conserva el desbloqueo en memoria. Al recargar tendrás que desbloquear otra vez. La pantalla se actualiza cuando el entorno anfitrión devuelve el resultado del comando.
