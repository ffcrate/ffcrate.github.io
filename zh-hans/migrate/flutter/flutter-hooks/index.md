# 闪烁_呼喊_FFCrate

· 部分报道

3,327 GitHub 星等为2026-12-04. [指标来源](https://github.com/rrousselGit/flutter_hooks).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `HookWidget, useState, useMemoized` | `Scope, use_state, use_memo` |
| `useEffect, useTextEditingController` | use_effect, 元素参考和清理 |

## 移植步骤

将使用状态/ 使用状态 Memoized/ use effect/ use Ref 按原意移动。 动画控制器、 滚动控制器和焦点所有者被替换为 FFCrate 平台接口 。

### HookWidget , 使用状态和使用 Memoized

将调用命令存储替换为命名的槽,这取决于您是否打开了任何正在变化的输入.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**检查修改**

添加一个新的视觉节点并检查旧状态.

[示例参考](/zh-hans/libraries/hooks/#api)

### 使用效果、控制器和处置

将输入控制器除以字段值和必须的主机命令, 链接外部订阅清理以生效 。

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

**检查修改**

检查焦点和离开后不订阅.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查date=中的日期值 (帮助) 校对:Soup

## FFCrate 支持的功能

它与达特钩和现成的控制钩不兼容.

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://pub.dev/packages/flutter_hooks)
