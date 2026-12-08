# FFCrate

ארכיון תגיות: Partial Cover

28706 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/TanStack/table)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `useReactTable, columnDefs, getCoreRowModel` | ffcrate-table, דיאגרמה ופילטר המדינה |
| `getRowId, rowSelection, pagination` | כתיבת מפתח, הקרנה קו ו-VirtualRows |

## הסבת התכונה

להסיר הגדרות עמודה, מזהה שורות, מסננים, מיון ודמיון ממודל השורה חסר הראש.הגשת קווים מטיפוס ל- ffcrate-table ולהפוך את המדינה המסנן חלק מהתוואי / המודל.

### טורים, מודל שורות ומסננים

Both schemas expose an Order column and a Title column, use the order ID as the row key and derive display cells before drawing.

**Исходная интеграция**

```tsx
const table = useReactTable({
  data: orders,
  columns: [{ accessorKey: "id", header: "Order" }, { accessorKey: "title", header: "Title" }],
  getRowId: order => String(order.id),
  getCoreRowModel: getCoreRowModel(),
});
```

**API FFCrate для переноса**

`order_columns.rs`

```rust
const COLUMNS: [&str; 2] = ["Order", "Title"];

fn order_cells(id: u64, title: &str) -> (u64, [String; 2]) {
    (id, [id.to_string(), title.to_owned()])
}
```

**בדיקת השינויים**

Give two orders the same title. Confirm that their row keys remain distinct.

### המדינה המבוקרת, הברירה וה וירטואליזציה

לקבוע אם השרת או UI סוגים ופילטרים.אחסן את הבחירה על ידי מפתח, לא את המדד של הדף הנוכחי.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**בדיקת השינויים**

משנה את הדף וחוזרים אל הכניסה שנבחרה.

[תיעוד הדוגמה](/he/components/virtual-rows/)

## בדקו את התוצאה

בדוק את מיון לאחר המסנן, שינוי דף, עמודות ניתנות לחתימה, ואת המיקוד של המחרוזת המעודכנת.

## במה FFCrate תומך

ל- ffcrate-table יש מסננים ועמודות. עצי קו, קיבוץ ועמודות תלויות ביישום המסך.

[תיעוד FFCrate](/he/libraries/table/) · [מקור ראשוני](https://tanstack.com/table/latest)
