# التنسيق

استخدم أدوار الألوان التي تتبع المظهر الفاتح أو الداكن، وأصنافًا للمسافات والتخطيط والحالات.

المنصات - macOS · Windows :: الشبكة العالمية.

استخدم دورًا دلاليًا للون الذي يتبع المظهر. اختر درجة ثابتة لسلسلة رسم بياني تبقى باللون نفسه في المظهرين.

تضبط الأصناف الألوان والمسافات والتخطيط وحالات التفاعل. يمكن لخصائص Rust تمرير القياسات والقيم المعتمدة على الحالة.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

في الرموز السيمانتية، مقارنة كل دور في موضوع خفيف ومظلم.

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

### اللون والموضوع

- [`Theme`](/api/rust/ffcrate/enum.Theme.html) - النور والنمط المظلم.
- [`ColorRole::resolve`](/api/rust/ffcrate/enum.ColorRole.html#method.resolve) يَختارُ لونَ الدورِ الرَسميِ في a موضوع بعينه.
- [`Hue`](/api/rust/ffcrate/enum.Hue.html) Fixed scales for graphs and visualization.

### الفصول والأساليب

- [`classes!`](/api/rust/ffcrate/macro.classes.html) التحقّق من المرافق في مرحلة التجميع.
- [`StyleRule`](/api/rust/ffcrate/struct.StyleRule.html) قيمة الممتلكات بشرط التطبيق.
- [`Node::theme`](/api/rust/ffcrate/struct.Node.html#method.theme) - يسمي موضوعا لفرعية.

## القيود

- استخدم حالة الواجهة ColorRole.للحصول على مقياس بيانات ثابت، خذ ظلال من Hue.
