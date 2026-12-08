# 反应测试库 → FFCrate

· 部分报道

19,706 GitHub星等为2026-12-04. [指标来源](https://github.com/testing-library/react-testing-library).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `render, getByRole, userEvent` | FFCrate 调色调, 无障碍角色, 动作 |
| `waitFor, findBy*, act` | Harness::tick, 明确的资源状态 |

## 移植步骤

围绕可用名称、角色和用户动作重写测试。 在 Testkit 中进行场景检查, 在 E2E 中保留浏览器脚本 。

### 角色搜索和用户活动

Use the same counter fixture and activate its button by accessible name. The FFCrate control recipe below supplies the button role. Connect the scene to Testkit.

**Исходная интеграция**

```tsx
const user = userEvent.setup();
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Count 0" }));
expect(screen.getByRole("button", { name: "Count 1" })).toBeVisible();
```

**API FFCrate для переноса**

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

Click Count 0 and verify that the accessible button name changes to Count 1.

[示例参考](/zh-hans/components/button/)

### 期望、清理和同步

使等待与测试制作人一起复制,检查期望,结果和清理,而不附着在内树的细节.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**检查修改**

离开后,您不需要从完成的请求中收到新的文本 。

## 验证结果

比较初始焦点、格式提交和在同一输入数据上的错误声明。

## FFCrate 支持的功能

测试图书馆 DOM 查询仍然适用于网页。对于本地主机,请使用其语义树 。

[FFCrate 文档](/zh-hans/api/#ffcrate-testkit) · [主要来源](https://testing-library.com/docs/react-testing-library/intro/)
