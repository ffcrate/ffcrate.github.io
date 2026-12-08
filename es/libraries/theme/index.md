# Estilos

Usa roles de color que siguen el tema claro u oscuro y clases para espaciado, diseño y estados.

Plataformas — macOS · Windows · Web.

Usa un rol semántico para un color que siga el tema. Elige un tono fijo para una serie que deba verse igual en ambos temas.

Las clases fijan colores, espaciado, diseño y estados de interacción. Las propiedades de Rust pueden proporcionar medidas y valores que dependen del estado.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

En Semantic tokens comparar cada papel en un tema oscuro y brillante. Colores muestran escalas fixas.

## JSX

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} class="p-3 gap-2 bg-accent rounded-lg">
            <Text class="text-on-accent" text="Accent color role"/>
            <Button key={toggle} action={toggle} label="Light / dark"/>
        </Column>
    }
}
```

## Rust API

### Colore y tema

- [`Theme`](/api/rust/ffcrate/enum.Theme.html) - Ligero y oscuro patrón.
- [`ColorRole::resolve`](/api/rust/ffcrate/enum.ColorRole.html#method.resolve) Elige el color del papel semántico en un tema dado.
- [`Hue`](/api/rust/ffcrate/enum.Hue.html) Escalas fijas para gráficos y visualización.

### Clases y estilos

- [`classes!`](/api/rust/ffcrate/macro.classes.html) Comprobando las utilidades en la etapa de montaje.
- [`StyleRule`](/api/rust/ffcrate/struct.StyleRule.html) El valor de la propiedad con la condición de aplicación.
- [`Node::theme`](/api/rust/ffcrate/struct.Node.html#method.theme) - Asigna un tema a un subárbol.

## Limitaciones

- Para el estado de la interfaz, utilice ColorRole. Para una escala de datos fija, toma una sombra de Hue.
