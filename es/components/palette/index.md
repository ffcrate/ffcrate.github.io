# Palette

Elige un tono de la escala o un rol semántico que siga el tema activo.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/palette/) · [Ejemplo incorporado](/playground/embed/components/palette/)

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! { <Column background_role={ColorRole::Surface} class="p-3 rounded-lg">
        <Text color_role={ColorRole::Positive} text="Task complete"/>
    </Column> }
}
```

## Ejemplo

```rust
use ffcrate::{ColorRole, Node, Track, hooks::Scope, view};

fn palette(cx: &mut Scope<'_>) -> Node {
    let highlighted = match knob(cx, "palette", "tone") {
        "positive" => ColorRole::Positive,
        "danger" => ColorRole::Danger,
        _ => ColorRole::Accent,
    };
    let height = knob(cx, "palette", "scale").parse::<f32>().unwrap_or(36.0);
    let swatches = [
        (highlighted.name(), highlighted, ColorRole::OnAccent),
        ("Surface", ColorRole::Surface, ColorRole::Text),
        ("Control", ColorRole::Control, ColorRole::Text),
    ]
    .map(|(name, background, text)| {
        view! {
            <Text text={name} height={height} font_size={12.0} padding={8.0} radius={8.0}
                  background_role={background} color_role={text}/>
        }
    });
    view! {
        <Grid class="gap-2" columns={[Track::Fr(1.0); 3]}>{swatches}</Grid>
    }
}
```

## Métodos

- `ColorRole::shade` ( `Theme → (Hue, u16)` ) — Muestra la escala y la etapa del papel en el tema elegido.
- `ColorRole::resolve / Hue::color` ( `Theme / u16 → Color` ) — Devuelve el color del papel o el tono constante de la escala.
- `Node::theme` ( `Theme` ) — Especifica un tema ligero o oscuro a un subárbol.

### Roles del tema

Indicar el color del botón y el texto a través de los roles, por ejemplo `Accent` y `OnAccent`. Cuando cambia el tema FFCrate presenta las tonalidades necesarias.

### Tono fijo

`Hue::color` elige un grado específico de la escala. Utilice para un color firmamental constante. Estatus, fondo neutral y texto ordinario son más convenientes para configurar a través de `ColorRole`.

[Rust API](/api/rust/ffcrate/enum.ColorRole.html)
