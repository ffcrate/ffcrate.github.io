# 喷气包 编织 FFCrate

UI-tulkit − 部分涂层

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | 节点、视图和内容特征 |
| `remember, LaunchedEffect, DisposableEffect` | `Scope, use_state, use_effect` |

## 移植步骤

将可堆叠器、 修饰器布局/ 输入语义, 并记住可保存到节点、 手势探测器、 钩子和明确保存的快照。 请检查平面、 懒惰、 和嵌入式滚动树 。

### 可编译和槽

将输入作为 Rust 值发送。 接收子为槽组件; 从模型中保存列表 ID 。

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**检查修改**

比较两条不同线的替换.

### 重组、记忆和效果

槽是钩子的名称,效果是承诺的外部工作,需要依赖关系才能重新注册.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**检查修改**

检查使用新键的再创作以及效果的生命周期.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查dateback,RTL和Android在重新组合和转弯后返回运输.

## FFCrate 支持的功能

AndroidView和内置表面需要本地适配器,Confose Runtime不运行.

[FFCrate 文档](/zh-hans/libraries/layout/) · [主要来源](https://developer.android.com/compose)
