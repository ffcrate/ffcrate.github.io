# ScrollView

Desplaza un grupo de elementos y conserva la posición mientras el contenedor siga montado.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/scroll-view/) · [Ejemplo incorporado](/playground/embed/components/scroll-view/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, entries: Vec<Node>) -> Node {
    let list = cx.action("entries");
    view! { <ScrollView key={list} height={220.0}>{entries}</ScrollView> }
}
```

## Ejemplo

```rust
use ffcrate::{Node, hooks::Scope, view};

fn scroll_view(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=60)
        .map(|i| view! { <Text text={format!("Entry {i:02}")} height={25.0}/> })
        .collect();
    view! {
        <ScrollView class="p-2 bg-surface" key={10} height={159.0} gap={7.0}>
            {rows}
        </ScrollView>
    }
}
```

## Métodos

- `key` ( `u64` ) — identificador de área de desplazamiento.
- `height / flex` ( `f32` ) — Limita el tamaño de la ventana de desplazamiento.
- `on_scroll_end` ( `u64` ) — Acción de ScrollEnd en un renderizador nativo. Puede venir en el primer render si todo el contenido se ajusta.

### tamaño de la zona

Tome `height` o separar `flex(1.0)` en un contenedor con altura limitada. Las líneas pueden tener una altura diferente y cualquier nodo interativo de la filiación.

### El recorrido y el reencuentro

Utilice una posición estable `key`, para que la posición de girar se encuentre actualizada. Para cientos de líneas de altura fija, utilice FlashList o VirtualRows.

### Inercia en la pantalla sensorial

En los perfiles iOS y Android estirar la lista dentro de la barra y librar rápidamente. iOS retira el contenido por el extremo y lo devuelve suavemente. El perfil Android 12+ estende el contenido por el límite.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.scroll_view)
