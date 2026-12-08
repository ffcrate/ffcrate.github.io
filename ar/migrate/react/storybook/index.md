# Storybook → FFCrate

المعاطف الجزئية

" 873 91 نجوم " جيت هوب " في 2026-12-04 [مصدر المؤشر](https://github.com/storybookjs/storybook)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `CSF, args, decorators` | المشهد، مدخلات التاريخ، التثبيت |
| `play, viewport, addons` | FFCrate Testkit and Storybook by Host |

## انقل الوظيفة

نقل كل قصة من قصص (سي إس إف) إلى مشهد مع بيانات وخيارات يمكن التنبؤ بها، استخدم دليل مشترك للحواسيب المكتبية و إدارة الشؤون الداخلية، وكتابة نصوص البرامج حيثما تريدها.

### القصص والبارامترات

يستعاض عن الأفران بمدخلات مطبوعة، وأجهزة لإزالة المشهد العام، ويسلط الضوء على الحمل السابق/الفرغ/الطوارئ كخيارات.

`storybook.rs`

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

**التحقّق من التغييرات**

فتح صلة مباشرة مع حالة الخطأ وتكرار على البلد المضيف.

[مرجع المثال](/ar/libraries/storybook/)

### التفاعلات والصور والمنصات

ربط النص بإسم العقد أو الدور وحجم ثابت، وللاطلاع على أمثلة المنبر، توثق الجهة المضيفة الدعم.

`preview.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

تحقق من تركيز ونقرة وإطار قصة واحدة على المنهاجات المزعومة.

[مرجع المثال](/ar/libraries/preview/)

## تحقّق من النتيجة

تحقق من التاريخ، وموضوعه، ومفتاحه، وتوافره، وربط الإطار المقارن بالبلد المضيف والحجم.

## ما يدعمه FFCrate

المتحكمون، مصممو الديكور والإضافات من "الورقة المشتركة" لا يحمّلون، خذوا مواقع التاريخ و "الاختبار" بدلاً من ذلك.

[توثيق FFCrate](/ar/libraries/storybook/) · [المصدر الرئيسي](https://storybook.js.org/docs/writing-stories)
