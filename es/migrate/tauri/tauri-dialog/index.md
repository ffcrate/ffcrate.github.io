# Diálogo de Tauri → FFCrate

Biblioteca · Cobertura parcial

1.595,452 npm · @tauri-apps/plugin-dialog descargas para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-dialog)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `open, filters, directory` | ffcrate-pickers y tipo de solicitud |
| `save, ask, confirm` | Elegir un sistema, Dialog, archivo en estadio |

## Porta la función

Coincide con apertura/salida, tipos de documentos, opción múltiple y la fuente de la carpeta estándar. Vincular el archivo resultante a la escena a través del resultado tipo.

### Selección de archivo a abrir

Especifique el tipo de recurso seleccionado y filtros por OS. Procese el resultado de la cancelación por separado de la función no disponible.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Verifica los cambios**

Compruebe la selección, cancelación y falta de disponibilidad de los recolectores en el host.

### Conservación y confirmación

Guardar un nombre claro, cheque de extensión y solicitud de reemplazo. Publicar contenido que ya se ha verificado con las reglas del sistema operativo en mente.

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

Compruebe la negativa a sobreescribir y guardar a una carpeta inaccesible.

## Comprueba el resultado

Compruebe la cancelación, seleccionar varios archivos, y la grabación después de elegir explícitamente una ruta.

## Qué admite FFCrate

El acceso a archivos y los permisos del sistema dependen de la plataforma.

[Documentación de FFCrate](/es/api/#ffcrate-pickers) · [Fuente primaria](https://v2.tauri.app/plugin/dialog/)
