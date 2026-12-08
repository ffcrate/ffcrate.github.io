# 目标-C-FFCrate

移植一个 UIKit 控制器的界面，把生命周期回调留在原生宿主。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `UIView, NSView, IBOutlet` | 节点、场景、动作标识 |
| `delegate, target/action, KVO` | `Action, Host adapter, StoreSignal` |
| `NSLayoutConstraint, intrinsicContentSize` | 视图、住宿、景点属性 |
| `UIViewController, NSViewController, NSObject` | 嵌入式、窗口命令、 键入的有效载荷 |
| `NSManagedObjectContext, NSUserDefaults` | ffcrate-db 或存储, 版本导入 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 窗口、视图和控件的等级

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```objective-c
#import <UIKit/UIKit.h>

static UIView *OrderRow(NSString *title, BOOL urgent) {
    UILabel *label = [UILabel new];
    label.text = title;
    UIStackView *row = [[UIStackView alloc] initWithArrangedSubviews:@[label]];
    if (urgent) {
        UILabel *badge = [UILabel new];
        badge.text = @"Urgent";
        [row addArrangedSubview:badge];
    }
    return row;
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

### 代表、KVO和主机电话

删除已知目标/ 动作到场景事件, 外部 KVO 到修改和清除镜头。 断开时删除监视 。

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**检查修改**

两次移除容器,并检查一次更新以获取通知.

[示例参考](/zh-hans/libraries/hooks/#api)

### 自动布局和测量点

删除多个窗口大小的制约。 表达主轴、 最小大小和溢出规则 。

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

检查两个地方,长签名和更改的尺度.

[示例参考](/zh-hans/libraries/layout/)

### 嵌入、代表和本土数据

将嵌入场景上方的ObjC容器保存下来,记录指针的所有权和边框的数据翻译,并允许命令到已知的集合.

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

发送正确且未知的回调,检查所有者关闭.

### 管理对象和文件导出

解码ObjC一侧的旧类型,并准备中性导出值和版本.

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

检查一个不熟悉的版本, 缺少密钥, 并在崩溃后重新导入 。

## 与 FFCrate 的比较

### 应用程序内部的场景

#### `Objective-C`

UIKit和AppKit拥有本地窗口,提交和代表.

[项目文档](https://developer.apple.com/documentation/uikit)

#### FFCrate

嵌入允许您将一个Rust场景放置在由已有应用程序控制的表面. 代表继续拥有窗口,场景内的事件被打字.

[FFCrate 文档](/zh-hans/api/#ffcrate-brownfield)

### 数据和系统 API

#### `Objective-C`

目标-C物体通过代表和完成区块传送结果。

[项目文档](https://developer.apple.com/documentation/foundation/urlsession)

#### FFCrate

FFCrate可以将系统请求留给原生层,并将现成值发送给通用模型,其他主机使用相同的域码.

[FFCrate 文档](/zh-hans/api/#ffcrate-system)

## 记录原有行为

寻找UIView Captain/NSWindow的拥有者,ARC平衡,代表,选择者/KVO链条和背景完成块.

## 移植视图

将主机导航留在飞行员上,并在检查 FFI 后将嵌入式连接到控制表面. 按下元素的代表想象为Action,屏幕想象为Scene.

## 数据与宿主

将 NSString/ NSData 转换为 UTF-8 和 清除寿命缓冲器。 NSURLSession 和 Core Data 的背景中的任何调用都返回队列给所有者 。

## 比较两个版本

关闭后检查NS通知,系统输入截取,VoiceOver,控制器重制,没有桥接漏漏.

[项目文档](https://developer.apple.com/documentation/uikit)

## 库与工具

- [阿拉摩火( 阿拉摩火)](/zh-hans/migrate/objective-c/alamofire/index.md)
- [AFNetworking](/zh-hans/migrate/objective-c/afnetworking/index.md)
- [SDWebImage](/zh-hans/migrate/objective-c/sdwebimage/index.md)
- [AppKit](/zh-hans/migrate/objective-c/appkit/index.md)
- [AVFoundation](/zh-hans/migrate/objective-c/avfoundation/index.md)
- [核心数据](/zh-hans/migrate/objective-c/core-data/index.md)
- [Metal](/zh-hans/migrate/objective-c/metal/index.md)
- [UIKit](/zh-hans/migrate/objective-c/uikit/index.md)
- [URLSession](/zh-hans/migrate/objective-c/urlsession/index.md)
