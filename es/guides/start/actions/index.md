# Filtra las mezclas por ambiente

Envía el ambiente seleccionado desde un botón personalizado a la escena y muestra las mezclas que coincidan.

[Resumen de inicio rápido](/es/guides/start/index.md)

## Prueba el filtro {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- actions
```

Elige `Focus` para ver Relay at Dusk y Blue Hour y `Unwind` para ver Glass Tide. `All` vuelve a mostrar las tres tarjetas. La mezcla destacada se queda en su sitio.

## Usa un identificador de acción para los botones {#dispatch}

`<Pressable>` maneja la activación, el puntero y el foco de teclado. Las clases definen la forma del botón y su efecto de onda. La propiedad `selected` sigue el filtro actual y los dos colores salen de la paleta de la aplicación. Da a los tres botones el mismo identificador de acción y un `action_item` distinto. La escena recibe un `ActionKind::ItemPress` con la opción elegida.

```rust src/artwork.rs
pub(crate) fn chip(key: u64, action: u64, item: u64, name: &str, selected: bool) -> Node {
    let background = if selected { VIOLET } else { PANEL };
    let foreground = if selected { INK } else { PAPER };
    view! {
        <Pressable class="justify-center rounded-full ripple" key={key} action={action}
            action_item={item} accessible_name={name} selected={selected}
            height={36.0} padding_xy={(11.0, 0.0)} background={background}>
            <Text text={name} font_size={13.0} color={foreground} bold={selected} />
        </Pressable>
    }
}
```

## Mantén sincronizados el recuento y la lista {#derived}

Guarda el ambiente elegido en el modelo de la ventana. Llama a `matching_tracks` con ese valor al construir la vista. Usa el resultado tanto para las tarjetas como para el recuento de la cabecera.

```rust src/lib.rs
fn mood_key(window: u64) -> String {
    format!("signal:{window}:mood")
}

fn mood(model: &Model, window: u64) -> Option<Mood> {
    match model.get(&mood_key(window)) {
        "focus" => Some(Mood::Focus),
        "unwind" => Some(Mood::Unwind),
        _ => None,
    }
}

fn set_mood(model: &mut Model, action: &Action) {
    let value = match action.item {
        Some(1) => "focus",
        Some(2) => "unwind",
        _ => "",
    };
    model.set(mood_key(action.window), value);
}

fn matching_tracks(mood: Option<Mood>, query: &str) -> impl Iterator<Item = &'static Track> {
    let query = query.trim().to_ascii_lowercase();
    TRACKS.iter().filter(move |track| {
        mood.is_none_or(|value| track.mood == value)
            && (track.title.to_ascii_lowercase().contains(&query)
                || track.artist.to_ascii_lowercase().contains(&query))
    })
}
```

Prueba a iniciar la ventana con `Unwind` seleccionado. Establece el valor inicial en el modelo o cambia el valor por defecto en `mood` y guarda un valor explícito para `All`. Al arrancar, debería verse una tarjeta. `All` debe seguir mostrando tres.
