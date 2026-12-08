# Grid

رتّب المحتوى في شبكة بأعمدة ثابتة أو متناسبة العرض.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/grid/) · [مثال على البناء](/playground/embed/components/grid/)

## JSX

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, cells: Vec<Node>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>{cells}</Grid>
    }
}
```

## مثال

```rust
use ffcrate::{Node, Track, hooks::Scope, view};

fn grid(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>
            <Text text="Plan"/>
            <Text text="90 items"/>
            <Text text="Facts"/>
            <Text text="87 items"/>
        </Grid>
    }
}
```

## الطرائق

- `columns` (`Iterable<Track>`) - يحدد حجم وعدد الأعمدة.
- `Track::Pixels / Track::Fr` (`f32`) - Size in logical pixels or fraction of the remaining width.
- `gap` (`f32`) - The gap between cells and rows.

### تثبيت وتقاسم الأعمدة

تقسيم العرض الثابت تحت رقم الخط وإعطاء الباقي للوصف.الخدعة `Fr(1.0)` و `Fr(2.0)` تقسيم الباقي في نسبة واحدة إلى اثنين.

### ارتفاع الخط

تحت الخلايا ملء الخلايا في ترتيب. يستخدم الخصم الأصلي ارتفاع أعلى محتوى في خط.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.grid)
