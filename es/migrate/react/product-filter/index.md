# Build a searchable product list

Follow Thinking in React. Start with product data, add a search field and filter by stock from the same source list.

## Reacción {#upstream}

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

Keep the catalogue as a function argument. Store the query and checkbox in hooks, derive visible rows on render and keep each product's key.

This exercise focuses on the filters. If the original groups products by category, carry the group and row keys over as in the [grouped contact list](/es/migrate/react-native/contact-sections/).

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

## Verificación {#verify}

- Use two products with the same search term and different stock flags. Toggle the checkbox and clear the query independently.
- Change the catalogue while a filter is active. The visible list updates without resetting the form.

[React · Thinking in React](https://react.dev/learn/thinking-in-react) · [FFCrate hooks](/es/libraries/hooks/)
