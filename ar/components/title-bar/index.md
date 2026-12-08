# TitleBar

أضف منطقة عنوان قابلة للسحب إلى نافذة بتزيين مخصّص.

والمنصات هي macOS و Windows.

[Storybook Controls](/playground/components/title-bar/) · [مثال على البناء](/playground/embed/components/title-bar/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, title: &str) -> Node {
    view! { <TitleBar><Text text={title}/></TitleBar> }
}
```

## مثال

```rust
use ffcrate::{ActionKind, Align, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn title_bar(cx: &mut Scope<'_>) -> Node {
    let x = use_state(|| 0_f32);
    let y = use_state(|| 0_f32);
    let pan = on(ActionKind::PanMove, |event| {
        if let Some(gesture) = event.action.gesture {
            x.update(event, |offset| {
                (offset + gesture.delta.x).clamp(-20.0, 20.0)
            });
            y.update(event, |offset| {
                (offset + gesture.delta.y).clamp(-32.0, 32.0)
            });
        }
    });
    let restore = on_press(|e| restore_window(e, "title-bar"));
    let bar = view! {
        <TitleBar key={pan} action={pan} gestures={Gesture::PAN} background_role={ColorRole::Control}>
            <Text text="Project summary"/>
        </TitleBar>
    };
    preview_window(
        bar,
        knob(cx, "title-bar", "window-mode"),
        restore,
        *x.get(),
        *y.get(),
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

- `WindowSpec::custom_chrome` (`bool`) - بما في ذلك تصميم النوافذ المعتادة.
- `Node::title_bar` (`() → Node`- يبني قبعة مع منطقة جر.
- `window_drag_region` (`bool`) - يسجل مجالا إضافيا من مجالات سحب النظام وهبوطه.

### شريط العنوان المخصص

إنشاء نافذة مع `WindowSpec::custom_chrome(true)`.وضع اسم التطبيق، وأوامر الملاحة، وأزرار النظام في القفص.ترك مساحة مجانية لدفع النوافذ.

### اختبار على سطح المكتب

افتح سطح المكتب في الأصلي Storybook واحقق من وضع التزلج والانزلاق والشاشة الكاملة.يمكن اختيار لون القبعة من نفس الدور الذي يظهر خلفية لوحة.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.title_bar)
