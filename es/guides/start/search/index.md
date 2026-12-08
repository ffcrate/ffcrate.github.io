# Añade un buscador al catálogo

Guarda la consulta en el estado de la pantalla y filtra por la consulta y el ambiente seleccionado.

[Resumen de inicio rápido](/es/guides/start/index.md)

## Busca por título o artista {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- search
```

Escribe `current` para encontrar Glass Tide por el artista. Sin borrar la consulta, selecciona `Focus`. El catálogo no debe mostrar coincidencias. Borra la consulta y volverán las dos mezclas de Focus.

## Lee y actualiza la consulta {#state}

Use the short `use_state` y `on` calls inside `#[component]`. The `query` binding gives this screen its state key. The field displays the current value. In the `Change` handler, use `HookEvent` to store the edited text. The next view reads that text and the selected mood before filtering the catalog.

```rust src/browse.rs
#[component]
fn search_field(cx: &mut Scope<'_>) -> (Node, String) {
    let query = use_state(String::new);
    let search = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let value = query.get().clone();
    let field = view! {
        <Input key={search} action={search} accessible_name="Search tracks"
            placeholder="Search tracks or artists" text={&value} background={PANEL}
            border={BORDER} color={PAPER} font_size={13.0} radius={10.0} />
    };
    (field, value)
}

pub(crate) fn dispatch(
    model: &mut Model,
    action: &Action,
    commands: &mut Vec<WindowCommand>,
    key: u64,
) -> bool {
    Scope::dispatch(model, action, commands, key, |cx| search_field(cx).0)
}
```

## Comparte una clave entre la vista y el evento {#scope}

Pasa la misma clave de ámbito a `Scope::render` y `Scope::dispatch`. Así el controlador actualiza el estado que lee el campo. En la próxima lección, la clave saldrá de la entrada de navegación y se conservará al abrir una mezcla y volver.

Filtra los tres registros en la vista. Para un catálogo más grande, mide cuánto tarda el filtrado antes de añadir `use_memo`. [Estado y efectos](/es/guides/hooks/) · [Todos los hooks](/es/libraries/hooks/#api)

## Añade la descripción a la búsqueda {#exercise}

Incluye la descripción de la mezcla en `matching_tracks`. Busca `desert`. Relay at Dusk debe aparecer porque su descripción contiene esa palabra.
