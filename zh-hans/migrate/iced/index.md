# - FFCrate(冰块)

保留消息和更新逻辑，替换 Widget 树，并把任务和订阅接到宿主。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `application, view, update, Message` | `Scene::view, Scene::update, Action` |
| `Task::perform, Subscription` | 工作室、清洁效果、 StoreSignal |
| `Row, Column, Length::Fill, Theme` | 视图、 弹性、 基础、 颜色的作用 |
| `text_input::Id, scrollable::Id` | 元素参考和节点命令 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 榆树视图/更新和信件

Both reducers receive a typed message and modify the supplied counter.

```rust
enum Message { Add, Reset }

fn update(count: &mut u32, message: Message) {
    match message {
        Message::Add => *count = count.saturating_add(1),
        Message::Reset => *count = 0,
    }
}
```

`counter_reducer.rs`

```rust
enum Message {
    Add,
    Reset,
}

fn update(count: &mut u32, message: Message) {
    *count = match message {
        Message::Add => count.saturating_add(1),
        Message::Reset => 0,
    };
}
```

**检查修改**

Dispatch Add twice and Reset. Both reducers produce 1, 2 and 0.

### 任务和订阅

单一成果任务和长期订阅会延续不同的合同,通过身份识别和相关性测试,事件会出现在模型中。

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**检查修改**

取消计算,比较进度并重新启动.

[示例参考](/zh-hans/libraries/hooks/#api)

### 部件、长度和视图设置

计算每个轴的空间分配规则,将主题转移到语义角色和可测试的变体.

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

比较窗口大小相同的短文本和长文本.

[示例参考](/zh-hans/libraries/layout/)

### 焦点、卷轴和程序命令

对于卷轴,将抵消部分与焦点分开,并在施工后恢复.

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

用按钮检查焦点移,然后返回列表位置.

[示例参考](/zh-hans/libraries/hooks/#api)

32200 GitHub 星等为2026-12-04. [指标来源](https://github.com/iced-rs/iced).

## 与 FFCrate 的比较

### 行动模式

#### `iced`

Iced 链接信件、更新和视图在一个类似榆树的应用周期中 。

[项目文档](https://book.iced.rs/)

#### FFCrate

FFCrate还允许您保留更新的明文,并从节点建立独立的标记。同样的模式可以在不覆盖事件的情况下被输入浏览器SSSR.

[FFCrate 文档](/zh-hans/libraries/core/)

### 供应和实例

#### `iced`

Iced 在桌面和Web 上运行可重复使用的部件,并设置主机 。

[项目文档](https://book.iced.rs/)

#### FFCrate

FFCrate为桌面,移动主机和浏览器提供了共享故事的目录,以及自己的Windows和macOS的构建工具.

[FFCrate 文档](/zh-hans/libraries/storybook/)

## 记录原有行为

写下信件 – 更新, 订阅和任务对。 选择带有 Canvas 的屏幕和具有竞争性查询的同步结果 。

## 移植视图

保持更新 Rust 分离,并从 Scene::update 中调用,将树转移到节点. 订阅和Tick连接通过主机事件. Width/长转换为明显的 View限制.

## 数据与宿主

将任务转移到工作包, 将取消和独占留给所有者。 Canvas- premitives 转移给操作, 并检查 GPU 阴影器的输出 。

## 比较两个版本

检查状态跟踪, 关闭窗口并使用主动订阅, 系统剪贴板的行为和键盘的顺序 。

[项目文档](https://book.iced.rs/)

## 库与工具

- [维基月球](/zh-hans/migrate/iced/wgpu/index.md)
- [德鲁伊 / 派特](/zh-hans/migrate/iced/druid/index.md)
- [旋转](/zh-hans/migrate/iced/winit/index.md)
- [iced_aw](/zh-hans/migrate/iced/iced-aw/index.md)
- [冰块](/zh-hans/migrate/iced/iced-canvas/index.md)
