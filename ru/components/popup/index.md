# Popup

Откройте компактный всплывающий слой рядом с элементом, к которому он привязан.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/popup/) · [Встроенный пример](/playground/embed/components/popup/)

## JSX

```rust
use ffcrate::{GlobalId, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, shown: bool) -> Node {
    if shown {
        view! {
            <Popup id={GlobalId::new(cx.action("popup"))} anchor={anchor} placement={Placement::Below}>
                <Text text="Data ready."/>
            </Popup>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## Пример

```rust
use ffcrate::{ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popup(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| view! {
        <Popup id={GlobalId::new(28)} anchor={trigger} on_dismiss={dismiss}>
            <Text text="Design · Research · Writing" padding={12.0} background_role={ColorRole::Surface}/>
        </Popup>
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Categories" />
            {layer}
        </View>
    }
}
```

## Методы

- `new` (`(GlobalId, u64, impl Into<Node>)`) — Стабильный ID слоя, ключ якоря и содержимое.
- `placement` (`Placement`) — Предпочтительная сторона размещения панели.
- `on_dismiss / pass_through_on_outside` (`u64 / bool`) — Действие закрытия и передача внешнего клика.

### Привязка к элементу

Сохраните ключ кнопки и покажите Popup при её активации. Положение рассчитывается относительно видимой области окна. В примере выберите сторону и откройте слой.

### Закрытие и внешний клик

Обработайте `on_dismiss`, чтобы убрать слой из дерева по Escape или щелчку снаружи. `pass_through_on_outside(true)` позволяет тем же щелчком активировать соседний элемент.

[Rust API](/api/rust/ffcrate/struct.Popup.html)
