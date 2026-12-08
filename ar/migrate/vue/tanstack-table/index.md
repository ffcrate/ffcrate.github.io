# T TanStack Table ⁇ FFCrate

المكتبة؛ التغطية الجزئية

28,706 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/TanStack/table)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `useReactTable, columnDefs, getCoreRowModel` | ffcrate-table, diagram and filter state |
| `getRowId, rowSelection, pagination` | كتابة المفتاح، الإسقاط الخطي والرؤية الافتراضية |

## انقل الوظيفة

إزالة تعاريف الأعمدة، تحديد هوية الصف، مرشحات، فرز، تمهيد من نموذج الصف الأمامي، وربط خطوط مطبوعة إلى ffcrate-table وجعل مرشح الولاية جزءا من الطريق/النموذج.

### اللومونات، ونموذج الصفوف والمرشحات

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

**التحقّق من التغييرات**

Give two orders the same title. Confirm that their row keys remain distinct.

### الدولة الخاضعة للمراقبة والاختيار والافتراض

تحديد ما إذا كان الخادم أو وحدة التفتيش المشتركة يفرز ويرشّح ويخزن الاختيار بالمفتاح، وليس الرقم القياسي للصفحة الحالية.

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

**التحقّق من التغييرات**

غيّر الصفحة وارجع إلى المدخل المختار

[مرجع المثال](/ar/components/virtual-rows/)

## تحقّق من النتيجة

تحقق من الفرز بعد المرشّح، تغيير الصفحات، الأعمدة القابلة للحساب، وتركّز الخيط المحرّر.

## ما يدعمه FFCrate

The ffcrate-table لها مرشحات وأعمدة، وتتوقف الأشجار، والتجميع، وربط الأعمدة على تنفيذ الشاشة.

[توثيق FFCrate](/ar/libraries/table/) · [المصدر الرئيسي](https://tanstack.com/table/latest)
