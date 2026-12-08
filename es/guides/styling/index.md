# Estilos y temas

Define espaciado y color con clases verificadas. Pasa anchos o el estado de selección como propiedades de Rust.

## Examina el contador {#counter}

El contador recibe el valor y el identificador de acción. Las clases fijan los espacios y colores del tema. Pon el valor formateado y el identificador entre llaves para que Rust los proporcione. [Prueba el contador](/playground/counter/)

```rust counter.rs
use ffcrate::{Node, view};

fn counter_view(count: u32, increment: u64) -> Node {
    let label = format!("Count {count}");
    view! {
        <View class="p-6 gap-4 bg-canvas">
            <Text class="text-2xl text-primary">{label}</Text>
            <Pressable class="p-3 bg-accent rounded-lg" action={increment}>
                <Text class="text-on-accent">Increment</Text>
            </Pressable>
        </View>
    }
}
```

Put plain text between `Text` o `Heading` tags. Insert a value with `<Text>{label}</Text>`. Use a quoted Rust string in braces for characters such as emoji or the typographic ellipsis.

Inside a `View`, insert an optional node with `{child}` or a list or iterator with `{rows}`. Uso `{if error { <Text>Try again</Text> }}` for a conditional child. Interactive tags use their `action` as the key when you omit `key`. Give each control its own key when several controls share an action. If a class and a prop set the same property, the explicit prop wins.

Uso `sm:` y `md:` for viewport thresholds. Mark a parent with `@container` and use `@sm:` on its children for a width threshold inside the parent. See the [Tailwind utility map](/es/migrate/react-native/tailwind-classes/) for supported classes and host differences.

## Arregle una fila o columna {#layout}

Night Signal reparte las tarjetas en tres columnas iguales en una ventana ancha y usa filas con portada y título en un teléfono. Fija la separación en el contenedor para que sea igual entre todos sus hijos. [Lección de arte y diseño](/es/guides/start/components/)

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

Define en `View` la dirección, la alineación en el eje transversal, el salto y el tamaño base. Usa propiedades o clases. Si el diseño cambia a un ancho concreto, lee allí el tamaño del área visible. [Vista y diseño](/es/libraries/layout/) · [Ganchos de mirador](/es/libraries/hooks/#hook-window) · [Ejes de CSS Flexbox](https://www.w3.org/TR/css-flexbox-1/#box-model)

## Dar colores un papel {#theme}

Usa `ColorRole` cuando el color deba seguir el tema. Asigna un rol al panel y otro al fondo, y usa texto atenuado para un estado secundario. Elige un tono fijo si una serie del gráfico debe mantener su color en ambos temas. [Temas](/es/libraries/theme/) · [Palette](/es/components/palette/)

## Aplicar una variante {#variants}

Elige desde el modelo un estilo de selección o de desactivación. Night Signal cambia el relleno del botón de ambiente activo y comunica su selección a las tecnologías de asistencia. Si un campo tiene un error, acompaña la marca visual con un mensaje. [Impresos aduaneros](/es/guides/start/actions/)

## Prueba en los límites {#check}

Prueba un título largo en una ventana estrecha. Comprueba en ambos temas que el texto salta de línea, el foco se ve y se puede pulsar cómodamente. Si hay una transición animada, cambia su destino a mitad de camino y repite con la reducción de movimiento activada. [Animación](/es/libraries/animation/)
