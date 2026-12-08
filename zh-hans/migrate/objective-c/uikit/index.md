# UIKit – FFCrate (英语).

SDK 需要适配器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `UIViewController, UITableView, UIStackView` | `Scene, View, FlashList` |
| `addChild, delegate, safeAreaInsets` | 嵌入式、 视图、 信件 |

## 移植步骤

在一个 UIView 控制器下选择一个屏幕。 保存父导航、 键盘管理器和权限。 FFCrate 表面通过嵌入和 Canvas 执行连接, 代表指定事件 。

### UIView 控制器和列表

删除控制器对数据和输入的责任。将表格按稳定的区段和行高移动。

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**检查修改**

以混合高度打开列表,更改动态类型.

[示例参考](/zh-hans/components/flash-list/)

### 代表、代表和安全区

将 UIKit 保存为场景的母版 。 一次通过安全区和维度, 一次通过已知的协议进行备份 。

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

检查容器的转弯,键盘和关闭.

## 验证结果

将生命周期与解雇、工作表、旋转和任务切换、VoiceOver和原生手势相比较。

## FFCrate 支持的功能

任何工程都没有现成的自动UIView Captain包装器. UIKit API集成由应用程序适配器保存.

[FFCrate 文档](/zh-hans/api/#ffcrate-brownfield) · [主要来源](https://developer.apple.com/documentation/uikit)
