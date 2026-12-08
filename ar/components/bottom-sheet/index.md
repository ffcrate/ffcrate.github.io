# صحيفة القاع

افتح لوحة من الأسفل مع مواضع توقف ومحتوى قابل للتمرير ودعم لوحة المفاتيح.

منابر - macOS, Windows, iOS, Android والشبكة

[Storybook Controls](/playground/components/bottom-sheet/) · [مثال على البناء](/playground/embed/components/bottom-sheet/)

المكتبات المستخدمة هي ffcrate-bottom-sheet

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, sheet: &ffcrate_bottom_sheet::BottomSheet<'_>, state: ffcrate_bottom_sheet::State, size: ffcrate::Size, insets: ffcrate::Edges) -> Node {
    let panel = sheet.render(
        state, size, insets, Some(sheet.close_button("Close")),
        [view! { <Text text="Period" /> }], None,
    );
    view! {
        <View class="gap-2">
            <Button key={1} action={sheet.open_action()} label="Filters" />
            {panel}
        </View>
    }
}
```

## مثال

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

## الطرائق

- `new` (FDOC1X) - `(GlobalId, u64, &str, &[Detent])`: dentifier, range of actions, available name and position.
- `render` (`(State, Size, Edges, Option<Node>, impl IntoIterator<Item = Node>, Option<Node>)`) - تجمع لوحة تحمل قبعة وقائمة وقبو.
- `update` (`(&mut State, &Action, Size, Edges)`- تجهيزات جر الحدث المطبعي وإسقاطه وإعادته.
- `mode` (`Mode`) - طبقة متحركة أو متاحة بصفة دائمة.
- `dismiss_on_backdrop / dismiss_on_drag / dismiss_on_escape` (`bool`) - يُدين أسباب الإغلاق بصورة مستقلة.
- `sequential` (`bool`) - Limits the swipe to a neighboursing position.

### وظائف الفريق

وضع نظام Detent::Points أو Detent::Fraction في ترتيب الإقراض، وتخزن الدولة الرقم القياسي، وتختار موقعاً عن طريق الكسر أو سحب القلم.

### لوحة المفاتيح والتنظيف

وترتفع اللوحة فوق اللوحة الرئيسية، وتتم تلف المحتويات بين القبعة الثابتة والقبو، وبعد إخفاء لوحة المفاتيح، يعود الفريق إلى الموقع المختار.

### النظام النموذجي والأحداث

Mode::Modal يبقي التركيز داخل اللوحة.Mode::Persistent يجعلك تتفاعل مع الشاشةChange::Dismissed تقارير بأنها أغلقت الفريق.

[Rust API](/api/rust/ffcrate_bottom_sheet/struct.BottomSheet.html)
