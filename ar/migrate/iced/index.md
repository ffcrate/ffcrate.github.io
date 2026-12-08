# FFCrate

احتفظ بالرسائل ومنطق التحديث. استبدل شجرة العناصر واربط المهام والاشتراكات بالمضيف.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `application, view, update, Message` | `Scene::view, Scene::update, Action` |
| `Task::perform, Subscription` | عامل، أثر تنظيف، ستوري سيغلا |
| `Row, Column, Length::Fill, Theme` | View, Flex, Basis, Roles of Colors |
| `text_input::Id, scrollable::Id` | ElementRef and node commands |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### Elm view/update and Message

Both reducers receive a typed message and modify the supplied counter.

```rust
enum Message { Add, Reset }

fn update(count: &mut u32, message: Message) {
    match message {
        Message::Add => *count = count.saturating_add(1),
        Message::Reset => *count = 0,
    }
}
```

`counter_reducer.rs`

```rust
enum Message {
    Add,
    Reset,
}

fn update(count: &mut u32, message: Message) {
    *count = match message {
        Message::Add => count.saturating_add(1),
        Message::Reset => 0,
    };
}
```

**التحقّق من التغييرات**

Dispatch Add twice and Reset. Both reducers produce 1, 2 and 0.

### المهمة والاشتراك

وتتحمل مهمة وحيدة النتائج واشتراك طويل الأجل عقودا مختلفة، وتأتي الأحداث إلى النموذج من خلال تحديد الهوية واختبار مدى أهميتها.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**التحقّق من التغييرات**

إلغاء الحساب، ومقارنة التقدم والبدء من جديد.

[مرجع المثال](/ar/libraries/hooks/#api)

### الأرامل، والطولات، ومواقع النظر

(ب) حساب قاعدة لتوزيع الحيز في كل محور، ونقل الموضوع إلى أدوار ساكنة وإلى متغيرات قابلة للاختبار.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Compare short and long text with the same window size.

[مرجع المثال](/ar/libraries/layout/)

### التركيز، والتكسير، والقيادات البرنامجية

بالنسبة للخراطيم، أبقي التعويض منفصلاً عن التركيز والانتعاش بعد البناء.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**التحقّق من التغييرات**

تحقق من تحول التركيز مع الزر والعودة إلى موقع القائمة.

[مرجع المثال](/ar/libraries/hooks/#api)

32,200 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/iced-rs/iced)

## مقارنة مع FFCrate

### نموذج العمل

#### `iced`

وصلات مُسبقة للرسالة، تحديث، والرؤية في دورة تطبيقية شبيهة بـ(إلم).

[توثيق المشروع](https://book.iced.rs/)

#### FFCrate

FFCrate كما تسمح لك بترك التحديث صريحاً وبناء علامة مستقلة من (نود) نفس النموذج يمكن إطعامه لـ (برووزر سى) دون أحداث مُبالغ فيها

[توثيق FFCrate](/ar/libraries/core/)

### الإمدادات والأمثلة

#### `iced`

ويدير الأسلاك القابلة لإعادة الاستخدام على الحاسوب المكتبي والشبكة مع تجهيزات المضيف.

[توثيق المشروع](https://book.iced.rs/)

#### FFCrate

ووفرت شركة FFCrate كتيبا عن القصص المشتركة للحواسيب المكتبية والمضيفين المتنقلين والمصفوفين، فضلا عن أدوات البناء الخاصة بها لمؤسسة Windows و macOS.

[توثيق FFCrate](/ar/libraries/storybook/)

## سجّل السلوك الأصلي

حرر رسالة مستجدة واشتراك وزوج عمل، واختيار شاشات مع كانفاس ونتيجة غير واضحة لها استفسارات تنافسية.

## انقل الواجهة

تابعوا التحديث Rust منفصلين و اتصلي به Scene::updateنقل الشجرة إلى (نود) ، الاشتراكات و(تيك) يتواصلان عبر أحداث مضيفة

## البيانات والمضيف

نقل المهام إلى مجموعة العمل، وترك الإلغاء والتوقع مع المالك، ونقل البدائيات إلى العمليات والتحقق من ناتج وحدة التفتيش المشتركة.

## قارن النسختين

تحقق من أثر الدولة، أغلق النافذة مع اشتراك نشط، سلوك لوحة تسجيل النظام، وأمر لوحة المفاتيح.

[توثيق المشروع](https://book.iced.rs/)

## المكتبات والأدوات

- [wgpu](/ar/migrate/iced/wgpu/index.md)
- [دريد/بييت](/ar/migrate/iced/druid/index.md)
- [يفوز](/ar/migrate/iced/winit/index.md)
- [iced_aw](/ar/migrate/iced/iced-aw/index.md)
- [كانفاس الجليدية](/ar/migrate/iced/iced-canvas/index.md)
