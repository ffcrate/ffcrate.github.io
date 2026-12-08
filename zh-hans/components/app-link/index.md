# AppLink

验证 URI，再交给注册为其打开程序的应用。

平台:一个网络链接和macOS或Windows处理器.

[Storybook 控制器](/playground/components/app-link/) · [内建实例](/playground/embed/components/app-link/)

## JSX

```rust
use ffcrate::{DeepLink, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, link: &DeepLink) -> Node {
    view! { <AppLink link={link}><Text text="Return to the appendix"/></AppLink> }
}
```

## 示例

```rust
use ffcrate::{Align, BuiltinIcon, DeepLinks, GlobalId, IconSize, Node, component, hooks::Scope, view};

#[component]
fn app_link(cx: &mut Scope<'_>) -> Node {
    let stage = use_state(|| 0_u8);
    let open = on_press(|e| stage.set(e, 1));
    let confirm = on_press(|e| stage.set(e, 2));
    let cancel = on_press(|e| stage.set(e, 0));
    let links = DeepLinks::new("ffcrate-preview", "app", open).unwrap();
    let link = links.url("/session?state=verified").unwrap();
    let trigger = view! {
        <AppLink link={&link} key={open} action={open}>
            <Row align={Align::Center} gap={4.0}>
                <Text text="Open app"/>
                {BuiltinIcon::ExternalLink.render(IconSize::Xs)}
            </Row>
        </AppLink>
    };
    let content = match *stage.get() {
        1 => Some(view! {
            <Dialog id={GlobalId::new(36)} title="Open the application?" on_dismiss={cancel}>
                <Button key={confirm} action={confirm} label="Continued"/>
            </Dialog>
        }),
        2 => Some(view! { <Text text={format!("Received link {}", link.path())}/> }),
        _ => None,
    };
    view! {
        <View class="items-center gap-2">{trigger}{content}</View>
    }
}
```

## 方法

- `DeepLinks::new`(`(scheme, authority, action)`)——创建URI处理器配置.
- `DeepLinks::url`(`&str → Option<DeepLink>`)——从路径和参数形成地址.
- `Node::app_link`(`&DeepLink → Node`)——在浏览器中输出一个注册方案的链接.

### 從瀏覽器回來

设置应用程序和系统包中的相同的 URI 图表. 登录完成页面可以提取返回链接. 浏览器和操作系统处理注册处理器的打开。

### 获取参数

`DeepLinks` 检查图表、接收器和合成地址. 收到呼叫后，单独检查路线指定和会议参数. 要输入，请比较`state`与应用程序在启动时保存的值。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.app_link)
