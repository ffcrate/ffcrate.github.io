# Progress

Muestra el avance o indica que el trabajo sigue cuando no se conoce el total.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/progress/) · [Ejemplo incorporado](/playground/embed/components/progress/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, fraction: f32) -> Node {
    let id = cx.action("reading");
    view! { <Progress key={id} value={fraction} label="Reading the report"/> }
}
```

## Ejemplo

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn progress(cx: &mut Scope<'_>) -> Node {
    let percent = use_state(|| 25_u32);
    let advance = on_press(|e| percent.update(e, |n| (n + 25).min(100)));
    view! {
        <Column gap={12.0}>
            <Progress key={18} value={*percent.get() as f32 / 100.0}
                      text={format!("{}%", percent.get())}/>
            <Button key={advance} action={advance} label="Added 25%"/>
        </Column>
    }
}
```

## Métodos

- `value` ( `f32` ) — Los números finales se limitan al rango 0....1.
- `size` ( `ProgressSize` ) — La altura de 4, 8 o 12 píxeles lógicos.
- `text / label` ( `impl Into<String>` ) — Firma visible y nombre accesible independiente.
- `color / loading` ( `ColorRole / bool` ) - Papel de la vierte color y la animación de tira.

### El volumen conocido

Transmitir la proporción de trabajo realizado de 0 a 1. Por ejemplo, para 60 de los 100 registros, utilice `value(0.6)`.

### Volumen desconocido

Mantenga el valor vacío mientras el servidor prepara el resultado y el tamaño de la operación no se sabe. `loading(true)` añade las barras en la parte llenada cuando la proporción ya está conocida.

[Rust API](/api/rust/ffcrate/struct.Progress.html)
