# Поиск и фильтрация товаров

Повторите упражнение из Thinking in React. Добавьте поиск по товарам и фильтр наличия. Оба фильтра работают с одним исходным списком.

## React {#upstream}

```tsx Products.tsx
import { useState } from "react";

type Product = [id: number, name: string, inStock: boolean];

export function Products({ products }: { products: Product[] }) {
  const [query, setQuery] = useState("");
  const [inStock, setInStock] = useState(false);
  const needle = query.toLowerCase();
  const visible = products.filter(([, name, available]) =>
    name.toLowerCase().includes(needle) && (!inStock || available)
  );

  return (
    <>
      <label>Search <input value={query} onChange={e => setQuery(e.target.value)} /></label>
      <label>
        <input type="checkbox" checked={inStock} onChange={e => setInStock(e.target.checked)} />
        In stock only
      </label>
      <ul>{visible.map(([id, name]) => <li key={id}>{name}</li>)}</ul>
    </>
  );
}
```

## FFCrate {#ffcrate}

Передайте каталог аргументом. Храните запрос и состояние флажка в хуках. При отрисовке вычисляйте видимые строки и сохраняйте ключи товаров.

Этот пример посвящён фильтрам. Если исходный экран группирует товары по категориям, сохраните ключи групп и строк, как в примере [списка контактов с секциями](/ru/migrate/react-native/contact-sections/).

```rust product_filter.rs
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

type Product<'a> = (u64, &'a str, bool);

#[component]
fn product_filter(cx: &mut Scope<'_>, products: &[Product<'_>]) -> Node {
    let query = use_state(String::new);
    let in_stock = use_state(|| false);
    let edit = on(ActionKind::Change, |e| query.set(e, e.action.value.clone()));
    let toggle = on_press(|e| in_stock.update(e, |checked| !checked));
    let needle = query.get().to_lowercase();
    let rows = products
        .iter()
        .filter(|(_, name, stock)| {
            name.to_lowercase().contains(&needle) && (!*in_stock.get() || *stock)
        })
        .map(|&(id, name, _)| view! { <Text key={id} text={name}/> });
    view! {
        <View class="p-3 gap-2">
            <Field action={edit} label="Search" value={query.get()}/>
            <Checkbox action={toggle} label="In stock only" state={*in_stock.get()}/>
            {rows}
        </View>
    }
}
```

## Проверка {#verify}

- Возьмите два товара, подходящих под один запрос, но с разным наличием. Переключите флажок и очистите запрос отдельно.
- Обновите каталог при включённом фильтре. Список обновится, а введённый текст и флажок сохранятся.

[React · Thinking in React](https://react.dev/learn/thinking-in-react) · [Хуки FFCrate](/ru/libraries/hooks/)
