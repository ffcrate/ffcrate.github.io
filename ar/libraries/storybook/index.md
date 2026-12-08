# Storybook

جرّب المشاهد المشتركة في المضيفات الأصلية والويب، وعدّل عناصر التحكّم وشغّل أمثلة JSX.

المنصات - macOS · Windows :: الشبكة العالمية.

يحتوي `ffcrate-gallery-scene` على الأمثلة المشتركة. يفتحها `ffcrate-gallery` على سطح المكتب ويصدّرها `ffcrate-web-storybook` إلى HTML وWasm.

يمكن لمضيف التصحيح الأصلي إعادة تحميل وحدة المشهد من `ffcrate-gallery-live-scene`. يضمّن التوثيق أمثلة المتصفح.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

اختر مكوّنًا أو مكتبة أو شاشة أو سيناريو من الشريط الجانبي. تظهر القصص المشتركة في المتصفح وفي الفهرس الأصلي.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Button key={switch} action={switch} label={label}/>
            <View class="gap-2">{rows}</View>
        </View>
    }
}
```

## Rust API

### كتالوج

- [`Story`](/api/rust/ffcrate_gallery_scene/catalog/struct.Story.html) Name, description, platform and stage construction function.
- [`StoryView`](/api/rust/ffcrate_gallery_scene/catalog/struct.StoryView.html) Model, page settings and current host.
- [`Availability`](/api/rust/ffcrate_gallery_scene/catalog/enum.Availability.html) General, native or browser history.
- [`catalog::listed`](/api/rust/ffcrate_gallery_scene/catalog/fn.listed.html) Stories available at the host.

### المضيفين

- [`Gallery`](/api/rust/ffcrate_gallery_scene/struct.Gallery.html) - Scene and handlers of the native catalog.
- [`Storybook`](/api/rust/ffcrate_web_storybook/struct.Storybook.html) - Browser catalog scene.

## القيود

- تحاكي ملفات تعريف المتصفح أبعاد الجهاز ومناطقه الآمنة. تحقّق من ميزات النظام في التطبيق الأصلي على المنصة المستهدفة.
