# Slint ⁇ FFCrate

انقل خصائص مكوّن Slint واستدعاءاته ونموذج قائمته إلى مشهد Rust.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `export component, in property, callback` | مشاهده, Rust -Arguments, Action |
| `VerticalLayout, HorizontalLayout, GridLayout` | `View::column, View::row, grid` |
| `property binding, for, ModelRc` | `use_memo, Node::children, VirtualRows` |
| `Window, invoke callback, event loop` | `WindowSpec, Scene::update` |
| `slint-interpreter, no_std board, platform` | مضيفة للأجهزة، مكيفة للمعدات |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### المكونات والاختبارات والنداءات

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```slint
export component OrderRow inherits Rectangle {
    in property <string> title;
    in property <bool> urgent;

    HorizontalLayout {
        Text { text: root.title; }
        if root.urgent : Text { text: "Urgent"; }
    }
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**التحقّق من التغييرات**

Toggle the flag and keep the enclosing row identity unchanged.

### الحاويات العمودية والأفقية

حرك المباعدة، التمجيد، الحد الأدنى من الحجم والتمديد، ثم قياس الشبكة في القرارات الأصلية.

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

تحقق من روايات الخلايا في شعر مستعار صغير و تزيد من حجمها

[مرجع المثال](/ar/libraries/layout/)

### الملزمة والنموذج والمكررين

إزالة الحوسبة الخفية من الممتلكات الملزمة، والحساب من المدخلات الصريحة، وبالنسبة لمجموعة من الصفائح، تأخذ مفتاحا مستقرا من القيمة.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**التحقّق من التغييرات**

تعديل عنصر من النموذج الحالي، والتحقق من المرشح والموقع.

[مرجع المثال](/ar/libraries/hooks/#api)

### تسليم النوافذ والأحداث

إرسال الأحداث إلى نافذة محددة وإبقاء ترتيب التحديثات، وعند دمجها في دورة قائمة، تحديد هوية صاحب الأوامر.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**التحقّق من التغييرات**

يضغط الزر من نوافذين ويتحقق من حيث تتغير الدولة.

### مضيف البناء والتجهيز

أولاً، تأكيد المضيف والمدخلات والعرض المتاحين، وأغلق النظام، وترك الأجهزة التي تصدر في الجانب القديم إلى أن يتم فحص المكيف.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**التحقّق من التغييرات**

Measure the memory and frame rate on the board and check for the loss of a touch.

24,812 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/slint-ui/slint)

## مقارنة مع FFCrate

### الوصف المقدس

#### `Slint`

تصف العينة الممتلكات، والرد، والشجرة المرئية في الصفراء، مقترنة بها مع Rust أو C+ الرمز.

[توثيق المشروع](https://docs.slint.dev/latest/docs/slint/)

#### FFCrate

ويصف FFCrate الشجرة من خلال Rust ونظرة، مع التحقق من نوع Rust، ويمكن كتابة نبات المستخدم في نفس الملف الذي كتبه مسؤول الدولة.

[توثيق FFCrate](/ar/libraries/macros/)

### النواتج القائمة على أساس السكان الأصليين والمصفوفين

#### `Slint`

سمينت يسمح لك باختيار مختلف واجهات الإنتاج، بما في ذلك تلك التي تحت مظلة.

[توثيق المشروع](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)

#### FFCrate

Native FFCrate ويقرأ المستضيفون شجرة كانفاس المشتركة، ويضعون شبكة الإنترنت سائلاً في إدارة الشؤون الإدارية ويصدرون صفحات من نفس الرمز.

[توثيق FFCrate](/ar/libraries/web/)

## سجّل السلوك الأصلي

تفكيك المكوّن من الخواص العامة، والرد على المكالمات، والزيارة الموحدة، والولاية/النقل، وإزالة الحد الأدنى لحجم النافذة وبناء المنصات.

## انقل الواجهة

جمع الفيديو/النوود والنباتات ونقل الممتلكات الملزمة لقيمة قابلة للحساب، واستعادة العمل، والتخلي عن الانتقال أو الحركة بصورة منفصلة، وإنقاذ مفاتيح القوائم الدينامية.

## البيانات والمضيف

Connect the shared Rust المجال المباشر، يستعاض عن النافذة وحلقة الحدث، أما بالنسبة للمتحكمات الدقيقة، فيقومون بإعداد الكانتفاس ومكيف المدخلات من أجل مجلس محدد.

## قارن النسختين

(ب) مقارنة مع الجدول 1 × 2 ×، ونظام التركيز، ونظام الاستدلال التدريجي، وبالنسبة لوحدات التصنيع المتعددة الأطراف، تحتاج وحدات الإزالة إلى قياس حجمها الثنائي ودورة تجديدها على متنها.

[توثيق المشروع](https://docs.slint.dev/latest/docs/slint/)

## المكتبات والأدوات

- [embedded-graphics](/ar/migrate/slint/embedded-graphics/index.md)
- [ملعونة مدمجة/رسوم بيانية مدمجة](/ar/migrate/slint/embedded/index.md)
- [مترجم تحريري](/ar/migrate/slint/slint-interpreter/index.md)
- [النموذج Slint Model/ ModelRc](/ar/migrate/slint/slint-model/index.md)
- [Wayland / Linux officetop](/ar/migrate/slint/wayland/index.md)
