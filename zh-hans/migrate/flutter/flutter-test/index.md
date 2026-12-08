# flutter_test / institution_test – FFCrate 变速器

· 部分涂层

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `WidgetTester, pump, tap, find` | FFCrate 调制、调制、调制和语义 |
| `integration_test, golden, Semantics` | Storybook、 Testkit 和 Real 主机 |

## 移植步骤

在 Testkit 中收集场景和语义,确定明确的Tick时间和状态/路由测试. 系统表面,键盘和通知检查模拟器或设备.

### 抽水和抚摸

创建带有固定和固定时间的场景。 按角色/ 名称搜索元素, 并将动作传送给通常的测试主机 。

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**检查修改**

按下后,该按钮的现有文本应更改.

[示例参考](/zh-hans/components/button/)

### 导航、图像和语义

执行一个无头方案, 然后确认本地焦点和返回设备。 对于金框, 捕获大小和主题 。

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**检查修改**

检查草稿的返回,并由屏幕阅读器读取.

[示例参考](/zh-hans/libraries/routing/)

## 验证结果

通过水龙头/输入/滚动播放测试,并将图像与大小,字体和平台进行比较.

## FFCrate 支持的功能

Golden Flutter 与其他渲染器不匹配字节。 您需要一个 FFCrate 基准 。

[FFCrate 文档](/zh-hans/api/#ffcrate-testkit) · [主要来源](https://docs.flutter.dev/testing)
