# Progress

Show how much work is complete, or indicate ongoing work with an unknown total.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/progress/) · [Built-in example](/playground/embed/components/progress/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, fraction: f32) -> Node {
    let id = cx.action("reading");
    view! { <Progress key={id} value={fraction} label="Reading the report"/> }
}
```

## Example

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

## Methods

- `value` (`f32`) — Final numbers are limited to the range 0....1.
- `size` (`ProgressSize`) — The height of 4, 8 or 12 logical pixels.
- `text / label` (`impl Into<String>`) — Visible signature and separate accessible name.
- `color / loading` (`ColorRole / bool`) — Role of pouring colour and strip animation.

### known volume

For example, for 60 of 100 records use `value(0.6)`. In the signature specify which process is performing.

### Unknown volume

Keep the value empty as long as the server is preparing the result and the operating size is unknown. `loading(true)` adds the bars in the filled part when the share is already known.

[Rust API](/api/rust/ffcrate/struct.Progress.html)
