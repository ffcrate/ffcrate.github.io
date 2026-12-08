# المادة UI ⁇ FFCrate

المكتبة؛ التغطية الجزئية

99,438 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/mui/material-ui)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Button, TextField, CircularProgress` | `Button, Field, Progress` |
| `createTheme, sx, palette` | الموضوع، كولورول، الفصول |
| `MUI Dialog, Popover, Menu` | `Dialog, Popover, ContextMenu` |
| `MUI X DataGrid, getRowId, sortModel` | ffcrate-table, line ID, filter |

## انقل الوظيفة

نقل المواد إلى كولورول والصفوف الرطبة. ماتش بوتون/تيكست في الميدان/الانتخاب/الطبولوجي، وإبراز نظام البيانات Grid، أو DatePicker أو ComboBox في عقود منفصلة.

### Button, Text Field and Indicators

مقارنه بحجم المتغيرات و الملصقات و المعاقين و قواعد الخطأ للدخول و حفظ المسودات و القيمة و التحقق عندما ترسل

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**التحقّق من التغييرات**

تَحقّقُ من القراءة فقط، Required, Error and Affordable Focus.

### المؤن والخيارات

نقل الأكوام والأولويات المغلوطة، والتبادل مع صانعي البرمجيات الموحّدة المصدر، يُعربون عن خيارات المكوّن.

`theme.rs`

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

**التحقّق من التغييرات**

Switch both themes, check for disabled and high contrast.

[مرجع المثال](/ar/libraries/theme/)

### Dialog, Menu, Popover and Focus

يحدد بوضوح الانتقال السببي للاختتام وإعادة التركيز، ويؤكد ترتيب الطبقات في القائمة المحجوزة.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**التحقّق من التغييرات**

افتحي جهاز الاتصال باللوحة وأغلقي الكبّار وأعيدي التركيز

[مرجع المثال](/ar/components/dialog/)

### Data Grid and Line Selection

حرّكوا مكبر الصوت و النموذج و المرشح إلى الولاية تحققوا من خلايا التحرير و الفرضية على الحجم الحقيقي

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

Apply the period and sort, then edit the selected line.

[مرجع المثال](/ar/libraries/table/)

## تحقّق من النتيجة

تحقق من المعوقين، والتركيز، والولايات المطلوبة/الدول، والكثافة، والتشكيل المحلي في الموضوعين.

## ما يدعمه FFCrate

والمكونات متاحة لغرض معين، ويجري التحقق بصورة منفصلة من المتغيرات، ومجموعة المواد X من نظام الرصد المتعدد المؤشرات، والافتراضات، والتفاعلات المستنيرة.

[توثيق FFCrate](/ar/libraries/controls/) · [المصدر الرئيسي](https://mui.com/material-ui/getting-started/)
