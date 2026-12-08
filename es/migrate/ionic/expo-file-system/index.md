# Expo FileSystem → FFCrate

Biblioteca · Cobertura parcial

17,230,652 npm · descargas de sistemas de archivos de archivo para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-file-system)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `File, Directory, Paths` | ffcrate-files , tipo de directorio y escritura escenificada |
| `downloadFileAsync, DownloadResumable` | ffcrate-transfer, HTTP Range, log |

## Porta la función

Tome ffcrate-files para caminos, ffcrate-blob para segmentos, y ffcrate-transfer para acoplamiento. En cada sistema operativo, dividir las importaciones privadas, caché, compartido y hoja de acción.

### Caminos y registros Archivo/FileSystem

Documentos separados, caché y archivos temporales. Guardar el estadificación en el directorio de destino para que la publicación atómica funcione dentro del sistema de archivos.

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

Simular el error de validación y asegúrese de que el archivo final no ha cambiado.

### Descarga, pausa y reanudación

Guardar el ID de arranque y comprobar ETag/Range antes de acoplamiento. No llame al transporte de bloqueo cuando construya la interfaz de usuario.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Verifica los cambios**

Reinicie en medio de la descarga y verifique el hash final.

## Comprueba el resultado

Compruebe la cancelación, validadores de caché, SHA-256 y la reanudación después de reiniciar, sistema de prueba por separado URIs.

## Qué admite FFCrate

La Web utiliza un modelo de navegador y guarda descargas. Los caminos locales y las URI SAF se comportan de manera diferente.

[Documentación de FFCrate](/es/api/#ffcrate-files) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/filesystem/)
