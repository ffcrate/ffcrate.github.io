# ScrollView

مرّر مجموعة عناصر واحتفظ بالموضع ما دامت الحاوية مثبتة.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/scroll-view/) · [مثال على البناء](/playground/embed/components/scroll-view/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, entries: Vec<Node>) -> Node {
    let list = cx.action("entries");
    view! { <ScrollView key={list} height={220.0}>{entries}</ScrollView> }
}
```

## مثال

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

## الطرائق

- `key` (`u64`) - Scrolling area identifier.
- `height / flex` (`f32`) - Limits the size of the scroll window.
- `on_scroll_end` (`u64`-عمل (سكرول إند) في صانعة أصلية، يمكن أن يأتي في الصدر الأول إذا كان كل المحتوى مناسب.

### حجم منطقة العرض

عيّن `height` أو خصّص `flex(1.0)` داخل حاوية محدودة الارتفاع. يمكن أن تتفاوت ارتفاعات الصفوف وأن تتضمّن عناصر تفاعلية مختلفة.

### التمرير وإعادة التصيير

استخدم `key` ثابتًا للاحتفاظ بموضع التمرير عند تحديث المشهد. استخدم FlashList أو VirtualRows لمئات الصفوف المتماثلة ذات الارتفاع الثابت.

### التمرير بالقصور الذاتي على شاشة اللمس

في معاينة iOS أو Android، اسحب القائمة وأفلتها بسرعة. في iOS يتجاوز المحتوى الحافة ثم يعود بسلاسة. في Android ١٢ فأحدث يتمدّد المحتوى عند الحافة. أوقف الحركة بلمسة أخرى.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.scroll_view)
