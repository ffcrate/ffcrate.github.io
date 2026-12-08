# Iconos e Icon Studio

Convierte contornos SVG en una fuente TrueType, compara los glifos con sus SVG y genera nombres de icono tipados.

Plataformas — macOS · Windows · Web.

La CLI convierte contornos SVG en una fuente y genera nombres de glifos en Rust. En Icon Studio, compara los SVG y los glifos en cuadrículas desplazables.

Registra varias fuentes de iconos en una aplicación. Elige el tamaño y el color en cada uso de un glifo.

## Inicio rápido

De la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-icon-font --bin ffcrate-icon -- \
  --family "Factory Navigation" --enum NavIcon \
  --out target/docs-icons/navigation.ttf --bindings target/docs-icons/navigation.rs \
  --preview-dir target/docs-icons/originals \
  apps/storybook/assets/icon-source/arrow-left.svg \
  apps/storybook/assets/icon-source/arrow-right.svg \
  apps/storybook/assets/icon-source/sidebar.svg
```

En target/docs-icons aparecerá una letra, un anuncio de texto Rust y los prefixos de salida.

## JSX

```rust
use ffcrate::{Align, ColorRole, IconSize, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Column align={Align::Center} gap={8.0}>
            <Icon glyph={glyph} icon_size={IconSize::L} color_role={color}/>
            <Button key={toggle} action={toggle} label="Change glyph"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Button key={toggle} action={toggle} label="Glyph from TTF"
                leading={<Icon glyph={glyph} color_role={color}/>}/>
    }
}
```

## Rust API

### Compilador

- [`compile`](/api/rust/ffcrate_icon_font/fn.compile.html) - Construye TTF y Rust descripción de fuentes locales.
- [`Options`](/api/rust/ffcrate_icon_font/struct.Options.html) Familia, nombre enum y fuente base existente.
- [`Pack`](/api/rust/ffcrate_icon_font/struct.Pack.html) Resultado de compilación y datos de glifos.

### Conectar y dibujar

- [`register_font`](/api/rust/ffcrate/desktop/fn.register_font.html) - Conecta tu fuente en la aplicación nativa.
- [`IconGlyph`](/api/rust/ffcrate/trait.IconGlyph.html) Corresponde al símbolo y a la familia.
- [`Node::icon`](/api/rust/ffcrate/struct.Node.html#method.icon) - Dibuja un glifo con tema y tamaño.

## Limitaciones

- Cuando se combina, proporcione el color estático TrueType en --base. El color del original SVG se mantiene en el original para la comparación y el glif generado heredará el color del nodo.
