# 嵌入式Slint / 嵌入式图形 → FFCrate

APIs 和标准 需要添加

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `no_std, Display, Platform` | 外部 Canvas 主机和输入协议 |
| `DrawTarget, dirty region` | Canvas, 组成限制区域 |

## 移植步骤

选择显示、 内存、 输入和帧速率。 将 Rust 目录放在它支持它的地方而不用std, 定义自己的 Canvas 和帧管道, 然后移动一个小屏幕 。

### 输入、显示和内存

锁定 ABI 显示、 输入类型和内存预算。 在整个应用程序迁移前选择一个屏幕 。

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

测量特定设备的内存和内存输入.

### 像素输出和部分更新

匹配坐标,大小,并更新区域。如果没有后端,则将卡片输出保存到适配器。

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

检查屏幕的角落,并使用最小的缓冲器工作.

## 验证结果

收集一个目标板,测量RAM/闪光,触摸懒惰度和不进行硬件加速度的重新绘制.

## FFCrate 支持的功能

在FFCrate中,没有现成的BSP,HAL供板,排程和显示驱动程序使用.

[FFCrate 文档](/zh-hans/libraries/core/) · [主要来源](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)
