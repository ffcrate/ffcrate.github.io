# Jackson → FFCrate

Biblioteca · Necesita un adaptador

2,378 GitHub · Jackson Core estrellas a 2026-12-04. [Fuente del indicador](https://github.com/FasterXML/jackson-core)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ObjectMapper, @JsonProperty, @JsonTypeInfo` | Rust struct/enum y codec |
| `@JsonIgnoreProperties, @JsonCreator, defaults` | checkable |

## Porta la función

Retire las reglas para serializar objetos Java y el nombre de cada campo de protocolo. Asegurar la representación externa de la DTO con pruebas de contrato y transferir sólo los codecs requeridos por el script.

### DTO, campos y polimorfismo

Guardar los nombres de alambre y los valores discriminadores al transferir los modelos. El enum generado de las acciones conduce a las ramas explícitas.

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

Ejecutar todo tipo de objeto histórico.

### Predeterminados y compatibilidad con la versión

Determinar qué hacer con campos desconocidos, desaparecidos y nulos. Asignar una versión al circuito cuando el significado del cuerpo cambia.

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

Lee la antigua ficción y la versión sin soporte.

## Comprueba el resultado

Compare los mismos JSONs para fechas, nulls, campos desconocidos, enum y colecciones anidadas.

## Qué admite FFCrate

El servidor Jackson se puede dejar detrás de la API anterior. Para Rust, seleccione explícitamente el enfoque de serialización y su lugar en el gráfico de construcción.

[Documentación de FFCrate](/es/guides/project-structure/) · [Fuente primaria](https://github.com/FasterXML/jackson-core)
