# WindowButton

أغلق النافذة أو صغّرها أو بدّل حالة تكبيرها من شريط عنوان مخصّص.

والمنصات هي macOS و Windows.

[Storybook Controls](/playground/components/window-button/) · [مثال على البناء](/playground/embed/components/window-button/)

## JSX

```rust
use ffcrate::{Node, WindowControl, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={8.0}>
            <WindowButton control={WindowControl::Minimize} accessible_name="Minimize"/>
            <Text text="Work window"/>
        </Row>
    }
}
```

## مثال

```rust
use ffcrate::{Align, ColorRole, Node, WindowControl, component, hooks::Scope, view};

#[component]
fn window_button(cx: &mut Scope<'_>) -> Node {
    let restore = on_press(|e| restore_window(e, "window-button"));
    let bar = view! {
        <Row align={Align::Center} height={35.0} gap={9.0}
             padding_xy={(10.0, 0.0)} background_role={ColorRole::Control}>
            <WindowButton control={WindowControl::Close} accessible_name="Close"/>
            <WindowButton control={WindowControl::Minimize} accessible_name="Minimize"/>
            <WindowButton control={WindowControl::ToggleMaximized} accessible_name="size of window"/>
            <Text text="Project Atlas"/>
        </Row>
    };
    preview_window(
        bar,
        knob(cx, "window-button", "window-mode"),
        restore,
        0.0,
        0.0,
    )
}

fn preview_window(bar: Node, mode: &str, restore: u64, x: f32, y: f32) -> Node {
    if mode == "minimized" || mode == "closed" {
        let status = if mode == "closed" {
            "The window closed"
        } else {
            "The window turned"
        };
        return view! {
            <Column align={Align::Center} gap={9.0}>
                <Text text={status}/>
                <Button key={restore} action={restore} label="Open the window"/>
            </Column>
        };
    }
    if mode == "maximized" {
        view! {
            <Column gap={6.0} radius={11.0} border_role={ColorRole::Border}
                    background_role={ColorRole::Surface} height={142.0}>
                {bar}
                <Text text="The window opened" padding={13.0}/>
            </Column>
        }
    } else {
        view! {
            <Column align={Align::Center}>
                <Column gap={6.0} radius={11.0} border_role={ColorRole::Border}
                        background_role={ColorRole::Surface} translate={(x, y)}>
                    {bar}
                    <Text text="Working area" padding={13.0}/>
                </Column>
            </Column>
        }
    }
}
```

## الطرائق

- `Node::window_button` (`WindowControl → Node`) - يُختار الإقفال، أو الطي، أو التحويل إلى أقصى حد.
- `WindowSpec::custom_chrome` (`bool`) - يزيل غطاء النظام لتجميع أزرارك الخاصة.

### نظام العمل

استخدم `WindowControl` للعمل فوق النافذة الحالية.وضع الأزرار في قبعة المستخدم وترك بينهما منطقة متاحة للمؤشر.

### النوافذ الوضع

تحقق من الأزرار في النافذة العادية والحد الأقصى.لإجراء المستخدم على الشاشة الكاملة، يمكنك إرسال الأمر المناسب من النافذة من `Scene::update`.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.window_button)
