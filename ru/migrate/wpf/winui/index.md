# WinUI / Windows App SDK → FFCrate

SDK · Нужен адаптер

8 662 звёзд GitHub · WinUI на 2026-12-04. [Источник показателя](https://github.com/microsoft/microsoft-ui-xaml)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `AppWindow, TitleBar, DesktopWindowXamlSource` | WindowSpec и TitleBar |
| `DependencyProperty, AutomationPeer` | Node, свойства и семантические действия |

## Как перенести

Перенесите нужные XAML controls и обработчики в Scene. Сохраните AppInstance, MSIX, notifications и платформенные HWND-интеграции в общей обвязке.

### Окно и chrome

Перенесите drag region и команды окна. XAML Islands с собственным вводом сохраняйте отдельной нативной поверхностью.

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

**Что проверить**

Проверьте перетаскивание и масштабирование между дисплеями.

[Документация к примеру](/ru/libraries/desktop/)

### Контролы и AutomationPeer

Укажите имя, роль и соответствующую команду FFCrate. Императивные операции области фокуса выполняйте через ElementRef.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Что проверить**

Проверьте Narrator и фокус после удаления элемента.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте Share Target и deep link при холодном старте, Narrator, DPI, режим полноэкранного окна.

## Что поддерживается в FFCrate

Системные Windows APIs используют обвязку хоста. WinUI controls и XAML islands не импортируются.

[Документация FFCrate](/ru/libraries/desktop/) · [Первоисточник](https://learn.microsoft.com/en-us/windows/apps/winui/)
