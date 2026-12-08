# 分解 → FFCrate

· 部分报道

2026-12-04. 2,887 吉特胡布星等. [指标来源](https://github.com/arkivanov/Decompose).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ChildStack, ComponentContext` | `NavigationStack + Scope` |
| `StateKeeper, InstanceKeeper, backHandler` | 公众快照和过渡模式 |

## 移植步骤

匹配孩子堆栈、 实例保存者和状态保存者。 将每个孩子的ID 传输到 NavigationStack 并写入序列化恢复数据 。

### 目的地和儿童背景

儿童对象的配置会转换成视图和参数,身份会转换成实例键。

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

两次打开同一个球门,并比较条件.

[示例参考](/zh-hans/libraries/routing/)

### 复原和反向过渡

写入序列字段和版本。 恢复和建立运行时控件 。

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**检查修改**

模拟过程的死亡和以前活动的孩子的打开.

## 验证结果

检查进程死亡堆栈, 保存一个不活动的孩子的草稿, 并取消远程的孩子任务 。

## FFCrate 支持的功能

您需要自己的恒定模型和生命周期适配器。 分解库不会运行在 FFCrate 上 。

[FFCrate 文档](/zh-hans/libraries/routing/) · [主要来源](https://arkivanov.github.io/Decompose/)
