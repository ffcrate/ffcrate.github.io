# Slint 口译员 FFCrate

图书馆 · 需要增加

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ComponentCompiler, ComponentInstance` | 视图 !, 场景和编译时间布局 |
| `Slint live preview, runtime source load` | `FFCrate preview, debug scene replacement` |

## 移植步骤

抓取下载自定义 .slint 文件的能力。 将界面编译为 Rust , 开发时使用 Fast Refresh 场景替换。 在运行时, 将输入限制为主题方案 。

### 正在装入 UI 和绑定属性

提取结构,绑定和回调从.slint键入 Rust. 动态加载屏幕在合同下分别计价.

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

比较原始场景的输入属性和召回.

### 编辑工作周期

在同一固定装置上将直播预览移动到dev周期。对于运行时配置,请选择一个支持的数据模型,而不是程序文本。

`fast_refresh.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

**检查修改**

更改签名并检查是否幸运还在调试场景中.

[示例参考](/zh-hans/libraries/fast-refresh/)

## 验证结果

检查未知选项的失败, 刷新时状态保存, 并允许动态数据表单 。

## FFCrate 支持的功能

FFCrate不包含用户文件的声明UI解释器.

[FFCrate 文档](/zh-hans/libraries/fast-refresh/) · [主要来源](https://docs.slint.dev/latest/docs/rust/slint_interpreter/)
