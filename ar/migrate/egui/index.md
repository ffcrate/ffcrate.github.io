# Egui ⁇ FFCrate

انقل لوحة من النمط الفوري إلى مشهد بإجراءات صريحة ومفاتيح ثابتة للعناصر.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Ui::vertical, ui.label, response.clicked` | Node, Scene::view and Scene:update |
| `Id, Memory, persistent state` | Scope::use_state and stable keys |
| `CentralPanel, Grid, ScrollArea` | `View, ScrollView, ffcrate-table` |
| `Painter, Shape, paint callback` | `Vector/Canvas, ffcrate-graphics` |
| `eframe::App, winit Window, EventLoop` | حاسوب مكتبي: الطلب وويندو سبيك |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### بناء الأفراد والتعيينات الصريحة

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```rust
fn counter(ui: &mut egui::Ui, count: &mut u32) {
    ui.label(format!("Count {count}"));
    if ui.button("Add").clicked() { *count = count.saturating_add(1); }
    if ui.button("Reset").clicked() { *count = 0; }
}
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**التحقّق من التغييرات**

Press Add twice, then Reset. The counter shows 2 and then 0.

### الحالة ومحددات الهوية

اختيار حالة الأداة والبارامترات الثابتة، وخزن القيمة الزمنية في النطاق، ووفر صور التعافي في شكلك الخاص.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**التحقّق من التغييرات**

Duplicate the panel and check the independent status of the instances.

[مرجع المثال](/ar/libraries/hooks/#api)

### الفريق، سكرولارايا، الجدول

حركوا حدود الألواح، وطول الصف، و حالة الفرز، الطاولات الكبيرة تحكم عليها الصفوف المرئية و التنظيف.

`table.rs`

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

غيّرْ إستعارة النافذةَ ونظّفْ الطاولةَ مَع تصفيةِ نشطةِ.

[مرجع المثال](/ar/libraries/table/)

### منطقة السحب والملكية

(ب) تحويل المقياس الأيكوني والجيولوجي الثابت بمعزل عن ممر وحدة تحديد المواقع، وإذا ما سحبت النسيجات السائلة، تصمم سطحاً مضيفاً له دورة حياة واضحة.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**التحقّق من التغييرات**

Compare the scale of the DPI and separate the cost of drawing from the data calculation.

[مرجع المثال](/ar/components/icon/)

### الإمداد والنوافذ والأحداث

(ب) تحديد هوية مالك حلقة الحدث، ومصدر إدارة شؤون الإعلام، ووضع النافذة، وفحص الدعم المقدم من المنصة قبل استبداله.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**التحقّق من التغييرات**

roll, restore and open a second window with the correct name and focus.

[مرجع المثال](/ar/libraries/desktop/)

32,637 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/emilk/egui)

## مقارنة مع FFCrate

### دورة الحياة المشتركة

#### `egui`

ويبني إيغي وحدة التفتيش المشتركة على نحو فوري ويربط الذاكرة الداخلية للموجات بعهدها.

[توثيق المشروع](https://github.com/emilk/egui)

#### FFCrate

وتنظم شركة FFCrate مفاتيح وولاية قابلة للتجزئة ودورة حياة في شجرة محتفظ بها، على سبيل المثال، يحتفظ المحرر بالولاية والتركيز عند نقله عبر بورتال.

[توثيق FFCrate](/ar/components/portal/)

### وصلة بينية بينية

#### `egui`

(إيغي) يستخدم الحاسوب الإلكتروني لتشغيل تطبيق في بيئة محلية أو على شبكة الإنترنت.

[توثيق المشروع](https://docs.rs/eframe/latest/eframe/)

#### FFCrate

FFCrate يمكن أن ينتج حامض حامض نووي رئوي، حامض نووي، ويستخدم استمارات بروزر، ويربط دليل قصة بمشاهد محددة بضيف محلي.

[توثيق FFCrate](/ar/libraries/web/)

## سجّل السلوك الأصلي

ابحثوا عن جميع المصادر، اعتماد على المدخلات، مكالمات الطلاء اليدوي، إيغي: الذاكرة، والاستماع Ctrl/Command.

## انقل الواجهة

إعادة كتابة (سنترال بانيل) و(سايدبانل) كـ (فيو) و(كولابسيبل سيدبار) المستقرة، مصاريف كـ (فلاش ليت)

## البيانات والمضيف

وفّر البيانات المتسلسلة ووضع الحمولة المعاد سحبها في مغسلة أحداث مستقلة، ولا تخزن نموذج النطاق ضمن الاستجابة الزمنية أو الرقم القياسي الحالي للسلسلة.

## قارن النسختين

Compare the keyboard, DPI and window when relaying, panning a large graphic and recovering save data after updating.

[توثيق المشروع](https://github.com/emilk/egui)

## المكتبات والأدوات

- [wgpu](/ar/migrate/egui/wgpu/index.md)
- [يفوز](/ar/migrate/egui/winit/index.md)
- [embedded-graphics](/ar/migrate/egui/embedded-graphics/index.md)
- [Rive](/ar/migrate/egui/rive/index.md)
- [egui_plot](/ar/migrate/egui/egui-plot/index.md)
- [الإطار الإلكتروني](/ar/migrate/egui/eframe/index.md)
- [egui_extras](/ar/migrate/egui/egui-extras/index.md)
- [ملعونة مدمجة/رسوم بيانية مدمجة](/ar/migrate/egui/embedded/index.md)
