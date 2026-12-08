# Crea una tarjeta para una mezcla

Usa el mismo registro del catálogo para el título, la portada y la clave de la tarjeta. Adapta las portadas a ventanas anchas y estrechas.

[Resumen de inicio rápido](/es/guides/start/index.md)

## Abre el catálogo {#data}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- components
```

Relay at Dusk aparece en la sección destacada y en el catálogo de abajo. Ambas secciones leen `TRACKS`. Cada registro guarda el título, el artista, el ambiente y la portada de una mezcla.

```rust src/tracks.rs
pub(crate) const TRACKS: [Track; 3] = [
    Track {
        id: 1,
        slug: "relay",
        title: "Relay at Dusk",
        artist: "Signal Atlas",
        mood: Mood::Focus,
        seconds: 18,
        description: "Slow pulses from the edge of the desert.",
        art_description: "A radio telescope against a copper desert sunset",
    },
    Track {
        id: 2,
        slug: "glass",
        title: "Glass Tide",
        artist: "Low Current",
        mood: Mood::Unwind,
        seconds: 16,
        description: "Soft keys and a slow current for the end of the day.",
        art_description: "A green glass slab standing in still ocean water",
    },
    Track {
        id: 3,
        slug: "blue",
        title: "Blue Hour",
        artist: "Last Platform",
        mood: Mood::Focus,
        seconds: 20,
        description: "A steady arpeggio under the lights of an empty bridge.",
        art_description: "A blue footbridge lit by amber lamps in fog",
    },
];
```

## Recorta la portada {#row}

Da a la imagen un marco y configura `ImageFit::Cover`. La portada llena el marco sin deformarse, por lo que pueden recortarse los bordes. Activa `clip_children` en el contenedor padre para respetar sus esquinas redondeadas. Pon un nombre accesible a la portada destacada. En la tarjeta, el título ya aparece al lado de la imagen.

```rust src/artwork.rs
pub(crate) fn cover(app: &NightSignal, track: &Track, height: f32, describe: bool) -> Node {
    let description = if describe { track.art_description } else { "" };
    view! {
        <View height={height} radius={11.0} background={TILE} clip_children>
            <Image src={app.asset(track, "jpg")} fit={ImageFit::Cover} height={height} accessible_name={description} />
        </View>
    }
}
```

## Crea la tarjeta a partir de un registro {#keys}

Usa el identificador de la mezcla como clave de la tarjeta. Así conserva su identidad cuando desaparecen las tarjetas vecinas. A partir de 630 puntos lógicos, las tarjetas ocupan tres columnas iguales. Si la ventana es más estrecha, cada fila muestra una portada junto a su título.

```rust src/browse.rs
fn card(app: &NightSignal, track: &Track, wide: bool) -> Node {
    let key = 300 + track.id;
    let art = if wide {
        cover(app, track, 80.0, false)
    } else {
        view! { <Image class="rounded-xl" width={49.0} height={49.0}
        src={app.asset(track, "jpg")} fit={ImageFit::Cover} /> }
    };
    let artist = format!("{} · {}", track.artist, track.mood.label());
    let arrow = (app.lesson >= Lesson::Navigation).then(|| Glyph::Open.paint(SUBTLE));
    let metadata = view! {
        <Row class="items-center gap-1" flex={if wide { 0.0 } else { 1.0 }}>
            <View class="flex-1" gap={3.0}>
                <Text class="font-bold" text={track.title} font_size={15.0} color={PAPER} />
                <Text class="text-xs" text={artist} color={SUBTLE} />
            </View>
            {arrow}
        </Row>
    };
    let direction = if wide {
        Direction::Column
    } else {
        Direction::Row
    };
    let align = if wide { Align::Stretch } else { Align::Center };
    if app.lesson >= Lesson::Navigation {
        view! {
            <Pressable class="p-2 gap-2 justify-center ripple" key={key} action={DETAIL}
                action_item={track.id} accessible_name={format!("Open {}", track.title)}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </Pressable>
        }
    } else {
        view! {
            <View class="p-2 gap-2" key={key} semantic={Semantic::ListItem}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </View>
        }
    }
}
```

Intercambia Glass Tide y Blue Hour en `TRACKS`. Vuelve a ejecutar el ejemplo y comprueba que cada título conserva su portada en ambos diseños. [Diseño y estilos](/es/guides/styling/)
