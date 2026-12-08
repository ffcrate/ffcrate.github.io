# Slint — FFCrate (英语).

将 Slint 组件的属性、回调和列表模型移植到 Rust 场景。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `export component, in property, callback` | 视图 !, Rust - 参数, 动作 |
| `VerticalLayout, HorizontalLayout, GridLayout` | `View::column, View::row, grid` |
| `property binding, for, ModelRc` | `use_memo, Node::children, VirtualRows` |
| `Window, invoke callback, event loop` | `WindowSpec, Scene::update` |
| `slint-interpreter, no_std board, platform` | Canvas 主机, 硬件适配器 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 组件、 属性和调用

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```slint
export component OrderRow inherits Rectangle {
    in property <string> title;
    in property <bool> urgent;

    HorizontalLayout {
        Text { text: root.title; }
        if root.urgent : Text { text: "Urgent"; }
    }
}
```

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

Toggle the flag and keep the enclosing row identity unchanged.

### 纵向和横向容器

移动间隔、 垫、 最小大小和拉伸, 然后按原始分辨率测量网格 。

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**检查修改**

以小宽检查单元格的宽度并增加字体大小.

[示例参考](/zh-hans/libraries/layout/)

### 装订、型号和中继器

从属性绑定中删除隐藏的计算, 从显式输入中计算。 对于一个数组, 从值中取一个稳定的密钥 。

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

修改现有模型的一个元素,检查过滤器和位置.

[示例参考](/zh-hans/libraries/hooks/#api)

### 窗口和事件交付

指定特定窗口的事件并保持更新的顺序。嵌入到已有的循环中时,请识别命令的拥有者。

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**检查修改**

从两个窗口按下按钮,并检查状态的改变位置.

### 内建的东道主和原型

首先确认可用的主机、 输入和显示。 对于一个非标准控制器, 请锁定协议并将硬件渲染留在旧侧, 直到检查适配器为止 。

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**检查修改**

测量棋盘上的内存和帧率,并检查一个触觉的丢失.

24,812 GitHub星等为2026-12-04. [指标来源](https://github.com/slint-ui/slint).

## 与 FFCrate 的比较

### 屏幕描述

#### `Slint`

斯林特描述了属性,召回,和.slint中的一棵视觉树,将其与Rust或C++代码对齐.

[项目文档](https://docs.slint.dev/latest/docs/slint/)

#### FFCrate

FFCrate 通过 Rust 描述树并查看 ! 使用 Rust - 类型校验 。 用户部件可以和它的状态处理器在同一文件中写入 。

[FFCrate 文档](/zh-hans/libraries/macros/)

### 基于本地和浏览器的输出

#### `Slint`

Slint 允许您选择各种输出接口,包括嵌入式接口.

[项目文档](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)

#### FFCrate

原生FFCrate主机读取了常见的Canvas树,网络主机项目语义输入DOM,并从同一代码导出页面.

[FFCrate 文档](/zh-hans/libraries/web/)

## 记录原有行为

从公共属性、召回、标准ListView和状态/过渡中拆卸组件。删除最小窗口大小和平台构建。

## 移植视图

收集视图/ 节点和部件, 将绑定在可计算值上的属性转移、 回调到动作。 单独声明转换或移动, 并保存到动态列表中 。

## 数据与宿主

直接连接共享的Rust域名,替换窗口和事件环路。对于微控制器,请为特定的棋盘准备Canvas和输入适配器。

## 比较两个版本

比较1×/2×比例,焦点顺序和布局相位计数器,对于MCU,需要在棋盘上进行RAM测量,二进制大小和刷新周期.

[项目文档](https://docs.slint.dev/latest/docs/slint/)

## 库与工具

- [embedded-graphics](/zh-hans/migrate/slint/embedded-graphics/index.md)
- [嵌入式斯林特 / 嵌入式绘图](/zh-hans/migrate/slint/embedded/index.md)
- [斯林特口译](/zh-hans/migrate/slint/slint-interpreter/index.md)
- [斯林特模型/模型Rc](/zh-hans/migrate/slint/slint-model/index.md)
- [Wayland / Linux 桌面](/zh-hans/migrate/slint/wayland/index.md)
