# 小蝶 → FFCrate 风毛菊

移植一个 Widget 流程，与 Flutter 原应用对照布局、焦点和路由状态。

## Migration examples

- [Generate the next word pair](/zh-hans/migrate/flutter/word-pair/index.md)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `StatelessWidget, Widget build, child` | `view!, Node` |
| `BoxConstraints, Flexible, Expanded, GridView` | `View, Basis, flex, grid` |
| `StatefulWidget, setState, initState, dispose` | `Scope, use_state, use_effect` |
| `TextEditingController, FocusNode, Form` | `Field, ElementRef` |
| `ListView.builder, SliverList, ScrollController` | `ScrollView, FlashList, VirtualRows` |
| `Navigator.push, PopScope, go_router` | `NavigationStack, file_routes!, DeepLinks` |
| `FutureBuilder, StreamBuilder` | `Resource, Suspense, StoreSignal` |
| `MethodChannel, Semantics, plugin` | `Request, Reply, AccessibleRole` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### Widget 参数与子元素

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```dart
import 'package:flutter/widgets.dart';

class OrderRow extends StatelessWidget {
  const OrderRow({super.key, required this.title, required this.urgent});
  final String title;
  final bool urgent;

  @override
  Widget build(BuildContext context) => Row(
    children: [Text(title), if (urgent) const Text('Urgent')],
  );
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

### 约束、flex 与 grid

测量在 Flutter 中依赖的布局。为 `View` 设置所需的边界、伸展、收缩和换行，再对比子元素如何排列。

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

分别在 320 和 1024 逻辑像素宽度下对照行内长标签。

[示例参考](/zh-hans/libraries/layout/)

### 组件状态与清理

用 `use_state` 将状态保存在命名槽位。通过 `use_effect` 建立订阅，并返回清理函数以释放 Flutter 在 `dispose` 中处理的资源。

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

打开两个实例。只改动其中一个，再关闭两者。确认状态各自独立，且两个订阅均已取消。

[示例参考](/zh-hans/libraries/hooks/#api)

### 文本编辑与焦点

将文本草稿与模型保存的值分开。通过 `ElementRef` 向字段发送聚焦和选择命令。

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

用按钮移动焦点，选中文本并测试宿主编辑命令。

[示例参考](/zh-hans/libraries/hooks/#api)

### 滚动与长列表

选择滚动容器和行高策略。追加数据时保留当前可见记录。页面依赖的自定义 sliver 行为需要明确迁移。

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**检查修改**

加载下一页，离开列表后返回。确认列表恢复到正确的记录和滚动偏移。

[示例参考](/zh-hans/components/virtual-rows/)

### 导航与状态恢复

给每个导航栈条目分配独立状态。在导航模型中处理系统返回、未保存草稿和已关闭页面的返回值。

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

打开同一条目两次，分别修改草稿。关闭顶部页面，确认第一个页面仍保留原草稿。

[示例参考](/zh-hans/libraries/routing/)

### 异步结果与流

明确表示请求等待、成功和失败。对持续变化的数据流提供当前快照和组件可取消的订阅。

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

渲染加载、成功和错误三种状态。在响应返回前离开，并确认它不会更新下一屏。

### 插件与无障碍

列出各插件的请求、响应与权限。在场景节点上声明无障碍名称、角色和操作，并在目标设备上验证宿主桥接。

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**检查修改**

拒绝一项权限并检查界面。使用屏幕阅读器找到并激活相关控件。

181,582 GitHub 星等为2026-12-04. [指标来源](https://github.com/flutter/flutter).

## 与 FFCrate 的比较

### 屏幕和输出

#### `Flutter`

Flutter 用 Dart Widget 构建页面。Element 树和 RenderObject 树驱动 Flutter 渲染器中的布局与绘制。

[项目文档](https://docs.flutter.dev/resources/architectural-overview)

#### FFCrate

FFCrate 在 Rust 中构建节点树。原生宿主通过 Canvas 绘制。Web 宿主渲染语义化 HTML，并从 Wasm 更新 DOM。

[FFCrate 文档](/zh-hans/libraries/web/)

### 与平台合作

#### `Flutter`

Flustter插件通过平台频道或FFI向主机发送呼叫.

[项目文档](https://docs.flutter.dev/platform-integration/platform-channels)

#### FFCrate

FFCrate在第一当事方货物图中为文件,窗口,媒体和系统事件提供平台Rust - APIs.

[FFCrate 文档](/zh-hans/api/)

### 屏幕恢复

#### `Flutter`

Flutter使用密钥和恢复机制存储UI状态.

[项目文档](https://docs.flutter.dev/platform-integration/android/restore-state-android)

#### FFCrate

在NavigationStack FFCrate中,每个记录都有自己的密钥,草稿,输入历史,以及滚动位置.

[FFCrate 文档](/zh-hans/components/navigation-stack/)

## 记录原有行为

选择带有 StatefulWidget 、 列表、 窗体和插件的屏幕。 Lock WidgetKey、 恢复 ID、 导航和平台通道。

## 移植视图

向节点、 视图和可压缩层部署构建( ) 。 在 Scene/ ConfessentScene 中保留一个状态。 测量约束、 弹性、 安全区域、 语义, 并关注每个主机 。

## 数据与宿主

从 Dart 中提取规则,并在删除 MethodChannel 之前将输入和结果传输到 Rust .Agree 在数据所有者和平台适配器边界上.

## 比较两个版本

将第一个框架,滚动和文本与扩展字体尺度比较,返回屏幕,重启后恢复草稿.

[项目文档](https://docs.flutter.dev/resources/architectural-overview)

## 库与工具

- [萝蒂](/zh-hans/migrate/flutter/lottie/index.md)
- [狄欧](/zh-hans/migrate/flutter/dio/index.md)
- [Bloc / flutter_ bloc 组合键](/zh-hans/migrate/flutter/flutter-bloc/index.md)
- [小蝶火/火炮基地](/zh-hans/migrate/flutter/flutter-firebase/index.md)
- [里弗波德语Name](/zh-hans/migrate/flutter/riverpod/index.md)
- [提供者/变更通知](/zh-hans/migrate/flutter/flutter-provider/index.md)
- [flutter_hooks](/zh-hans/migrate/flutter/flutter-hooks/index.md)
- [漂流](/zh-hans/migrate/flutter/drift/index.md)
- [已冻结](/zh-hans/migrate/flutter/freezed/index.md)
- [permission_handler](/zh-hans/migrate/flutter/flutter-permission-handler/index.md)
- [里弗语Name](/zh-hans/migrate/flutter/rive/index.md)
- [浮点数_测试/ 集成_测试](/zh-hans/migrate/flutter/flutter-test/index.md)
- [go_router](/zh-hans/migrate/flutter/go-router/index.md)
- [shared_preferences](/zh-hans/migrate/flutter/shared-preferences/index.md)
- [video_player](/zh-hans/migrate/flutter/flutter-video/index.md)
