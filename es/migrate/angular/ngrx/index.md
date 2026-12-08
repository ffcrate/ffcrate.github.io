# NgRx → FFCrate

Biblioteca · Cobertura parcial

8,339 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/ngrx/platform)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `createReducer, createSelector, store.dispatch` | Tipo Mensaje, Reducir y Memotion |
| `createEffect, EntityAdapter, ofType` | comando, relevancia de la consulta e índice |

## Porta la función

Emphasize Action → Reductor → Efectos secundarios selectos y de efecto. Guardar la repetición de acciones, transferir suscripciones a imágenes computables, colocar la ejecución de IO detrás del servicio.

### Tienda, acciones y seleccione

Reproduzca las transiciones y la normalización, deje los selectores limpios y memoice sólo los costosos.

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

Ejecute la transcripción de las acciones de entrada y compare el resultado.

### Efectos, Entidad y Procesamiento de Errores

Adjunte el IO a un evento específico y el ID. Mantenga la clave de recogida y el error de operación de red una rama separada del modelo.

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

Compruebe la cancelación de la descarga anterior y la ausencia de la colección duplicada.

## Comprueba el resultado

Reproduce los registros de acción, cancele el efecto y actualice uno de los alcances anidados.

## Qué admite FFCrate

NgRx generación de código, efectos de integración y devtools de la tienda no son portátiles. DevTools FFCrate para el estado del escenario.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://ngrx.io/guide/store)
