# Freezed → FFCrate

Biblioteca · Necesita un adaptador

2,198 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/rrousselGit/freezed)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@freezed, union, copyWith` | `Rust struct, enum, pattern matching` |
| `fromJson, toJson, unionKey` | DTO y Análisis Versionizado |

## Porta la función

Compare las variantes sindicales con Rust enum, objetos de valor con struct. Define Clone/PartialEq y el esquema de serialización separadamente de la UI.

### Registros, sindicatos y copiaCon

Opciones de error o acción enum, campos de igualdad -tipos Rust explícitos. CopiaReemplazar el registro estructural deseado.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Verifica los cambios**

Compruebe todas las ramas de la vieja cuando / Map en los accesorios.

### Serialización y compatibilidad

Guardar nombres de alambre, valores de enum y campos nulos históricos. Introduzca la versión de exportación cuando cambie el esquema.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Verifica los cambios**

Decodifica la vieja carga útil, la opción desconocida, y el valor perdido.

## Comprueba el resultado

Echa un vistazo a la ida y vuelta de un JSON existente, etiqueta desconocida, nulabilidad y variante de pruebas de juego.

## Qué admite FFCrate

El generador Dart y su convención JSON no funcionan dentro de Cargo.

[Documentación de FFCrate](/es/guides/project-structure/) · [Fuente primaria](https://pub.dev/packages/freezed)
