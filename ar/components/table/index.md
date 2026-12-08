# Table

اعرض السجلات في أعمدة محدّدة الأنواع مع الترتيب والتحديد والتصفية حسب التاريخ.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/table/) · [مثال على البناء](/playground/embed/components/table/)

المكتبات المستخدمة هي ffcrate-table

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_table::{Column, Table};

#[component]
fn example(cx: &mut Scope<'_>, columns: &[Column<(u64, String)>], rows: &[(u64, String)]) -> Node {
    let key = cx.action("results");
    view! { <Table key={key} label="Activity" columns={columns} rows={rows} row_id={|row| row.0}/> }
}
```

## مثال

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Sort, Table};

#[component]
fn table(cx: &mut Scope<'_>) -> Node {
    let sorting = knob(cx, "table", "sort").to_owned();
    let count = knob(cx, "table", "rows").parse::<u64>().unwrap_or(6);
    let ascending = use_state(|| true);
    let observed = use_state(String::new);
    let direction = if *observed.get() == sorting {
        *ascending.get()
    } else {
        sorting != "desc"
    };
    let reorder = on_press(|e| {
        observed.set(e, sorting.clone());
        ascending.set(e, !direction);
    });
    let data: Vec<_> = (1..=count)
        .map(|id| (id, (720 + id * 233 % 524) as i32))
        .collect();
    let columns = [
        Column::new(
            "project",
            "Project",
            Track::Pixels(76.0),
            |row: &(u64, i32)| {
                view! { <Text text={format!("№{}", row.0)}/> }
            },
        ),
        Column::new("run", "Completed", Track::Fr(1.0), |row: &(u64, i32)| {
            view! { <Text text={row.1.to_string()}/> }
        })
        .sortable(reorder, |a, b| a.1.cmp(&b.1)),
    ];
    let sort = Sort {
        column: "run",
        ascending: direction,
    };
    view! {
        <Table key={15} label="Projects" columns={&columns} rows={&data}
               row_id={|row| row.0} height={130.0} sort={Some(sort)}/>
    }
}
```

## الطرائق

- `new` (`key, name, &[Column<T>], &[T], fn(&T) → u64`) - تستخدم البيانات ومحددات الهوية الخاصة بالموقع.
- `sort` (`Option<Sort>`) - العمود النشط واتجاه الفرز.
- `period` (`(DateRange, fn(&T) → Date)`) - خطوط الإجازات التي تقع ضمن الفترة.
- `selection` (`(u64, &BTreeSet<u64>)`) - Communicates the ID of the selected line via ItemPress.
- `height` (`f32`) - Height of the scrollable part of the table.

### الأقواس والترتيب

`Column::new` يربط العنوان والطريق العريض والوظيفة التي تجعل الخلية من `&T` إبلاغ المقارن عبر `sortable` وتخزين قيمة جديدة `Sort` إلى `Scene::update`.

### فترة واختيار الخطوط

يتم تعيين الفلتر حسب نطاق التاريخ المسموح به. تحديثات `DateRange` بعد التحقق من الحقول، نقل إلى `period` وظيفة استلام التاريخ من الخط والخروج `matching_rows` بجانب الفلتر. حفظ الهوية المختارة منفصلة عن الطلب المعروضة.

### تحقق في المثال

حددي نطاق التاريخ و رتبي عموداً و اختاري صفاً، غيري النظام وتحققي من أن الرقم القياسي نفسه يبقى مختاراً

[Rust API](/api/rust/ffcrate_table/struct.Table.html)
