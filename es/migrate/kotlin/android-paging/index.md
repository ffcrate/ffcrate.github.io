# AndroidX Paging → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `PagingSource, Flow<PagingData>, LoadState` | solicitar clave, pendiente y resultado |
| `LazyPagingItems, itemKey, placeholders` | VirtualRows, llave de registro, esqueleto |

## Porta la función

Separar la tecla PagingSource y RemoteMediator de la lista. Post page status, errores y IDs estables a la escena, mostrar las cadenas FlashList descargadas.

### Page Key and LoadState

Guardar remotoKey, tamaño de página y errores de actualización/aplicación separados. Deduplicación de páginas superpuestas por ID de entrada.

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

Añadir una página duplicada y repetir después del terrorismo.

### Artículos perezosos y ancla

Modelo separado del marcador de posición y los registros registrados. Guardar el ancla por ID cuando se prependieron los índices de cambios.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Verifica los cambios**

Test prependieron sobre el desplazamiento al cargar lentamente.

[Referencia del ejemplo](/es/components/virtual-rows/)

## Comprueba el resultado

Replay refrescante después de reconectarse, prependiendo de la llave anterior, y repetir después de fallar el apéndice.

## Qué admite FFCrate

La virtualización está ahí. Se sigue aplicando orquestación de paging, cancelación de inter-cuestión y escritura de bases de datos locales.

[Documentación de FFCrate](/es/libraries/layout/) · [Fuente primaria](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
