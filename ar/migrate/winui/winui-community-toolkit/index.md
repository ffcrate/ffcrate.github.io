# Windows Community Toolkit ⁇ FFCrate

المكتبة؛ التغطية الجزئية

099 1 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/CommunityToolkit/Windows)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `AdaptiveGridView, WrapPanel, StaggeredPanel` | اليقظة والشبكة والغطاء والمنظر |
| `Behaviors, DataGrid, SettingsCard` | `Node, Action, ffcrate-table` |

## انقل الوظيفة

تحديد المخططات، والسلوك، والملامح التي تستخدمها، ومطابقتها مع Node، وتصرفات من النوع، و WindowCommand، مع إبقاء التطبيق المحلي ملزما.

### Adaptive GridView, WrapPanel and layout

حرّكْ قاعدةَ استخدام البطاقاتِ الدنياِ وقواعد نقلِ، تَحقّقُ المخططَ المُعقدِ المُتَخَلَّقَ مَع مستويات مختلفة من العناصرِ.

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

عندما تضيق النافذة، تنتقل البطاقات إلى الخط التالي.

[مرجع المثال](/ar/libraries/layout/)

### السلوكيات والضوابط المتقدمة

الإجراءات السلوكية تسجل بوضوح في الموقع. Windows الكروم.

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

Compare sorting and implementing commands from the keyboard.

[مرجع المثال](/ar/libraries/table/)

## تحقّق من النتيجة

تحققوا من الملاحية و الأحجام في مختلف إدارة شؤون الإعلام و الحصول على أوامر النظام من نوافذ متعددة

## ما يدعمه FFCrate

تحقق من كل سمة تستخدمها كجزء من خاصتك Windows مضيف.

[توثيق FFCrate](/ar/libraries/desktop/) · [المصدر الرئيسي](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/)
