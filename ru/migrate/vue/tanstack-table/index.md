# Таблица TanStack - FFCrate

Библиотека · Частичное покрытие

28 706 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/TanStack/table)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `useReactTable, columnDefs, getCoreRowModel` | ffcrate-table, схема и состояние фильтра |
| `getRowId, rowSelection, pagination` | ключ записи, проекция строк и VirtualRows |

## Как перенести

Извлеките column definitions, row ID, фильтры, сортировку и pagination из headless row model. Подайте в ffcrate-table типизированные строки и сделайте state фильтра частью route/model.

### Колонки, row model и фильтры

Обе схемы описывают колонки Order и Title, берут ключ строки из ID заказа и вычисляют содержимое ячеек до отрисовки.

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

**Что проверить**

Задайте двум заказам один заголовок. Проверьте, что ключи строк различаются.

### Controlled state, выбор и виртуализация

Определите, сортирует и фильтрует ли сервер или UI. Выбор храните по ключу, а не индексу текущей страницы.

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

**Что проверить**

Смените страницу и вернитесь к выбранной записи.

[Документация к примеру](/ru/components/virtual-rows/)

## Проверка результата

Проверьте сортировку после фильтра, смену страницы, вычисляемые колонки и фокус редактируемой строки.

## Что поддерживается в FFCrate

В ffcrate-table есть фильтры и колонки. Деревья строк, группировка и column pinning зависят от реализации экрана.

[Документация FFCrate](/ru/libraries/table/) · [Первоисточник](https://tanstack.com/table/latest)
