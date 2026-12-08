# Expo Imprimir → FFCrate

Biblioteca · Cobertura parcial

1,333,689 npm · descargas de impresión para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-print)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `printAsync({ uri }), PDF` | `ffcrate-print::pdf, Source` |
| `printToFileAsync, html, margins` | Preparación de PDF y publicación escenificada |

## Porta la función

Generación de documentos separada, vista previa y impresión PDF. Para un PDF terminado, abra un diálogo de sistema, exporte HTML a PDF por servidor o plataforma separado.

### Imprimir PDF y documentos

Transfiera la fuente como Fuente verificable, y considere el resultado como una respuesta sistémica.

`print.rs`

```rust
#[cfg(feature = "document-services")]
use ffcrate::{
    print,
    system::{Reply, Request, Source, Status},
};

#[cfg(feature = "document-services")]
fn print_order(path: &str) -> Option<Request> {
    let document = Source::new(path)?;
    Some(print::pdf(52, &document, "Orders"))
}

#[cfg(feature = "document-services")]
fn print_result(reply: &Reply) -> &'static str {
    match reply.status {
        Status::Ready => "Print request accepted",
        Status::Cancelled => "Cancelled",
        _ => "Printing unavailable",
    }
}

#[cfg(feature = "document-services")]
fn print_command(path: &str) -> Option<ffcrate::WindowCommand> {
    Some(print_order(path)?.into())
}
```

**Verifica los cambios**

Compruebe para cancelar el diálogo del sistema y PDF con múltiples páginas.

### Producción HTML y archivo temporal

Guardar la plantilla de impresión HTML en un generador PDF adecuado. Antes de imprimir, guardar el archivo temporal y comprobar su integridad.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**Verifica los cambios**

Compare campos, pausas de página y carga de imagen offline.

## Comprueba el resultado

Compruebe el A4 y la letra, tamaño del campo, cancelación y fracaso de la impresora seleccionada.

## Qué admite FFCrate

El diseño universal del navegador HTML en PDF no está incluido en ffcrate-print .

[Documentación de FFCrate](/es/api/#ffcrate-print) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/print/)
