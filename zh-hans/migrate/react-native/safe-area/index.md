# 反应-内置-安全区域-文本 → FFCrate

图书馆 · 可移动

2,772 GitHub星等于2026-12-04. [指标来源](https://github.com/AppAndFlow/react-native-safe-area-context) (英语).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `SafeAreaProvider, useSafeAreaInsets` | `Scope::use_safe_area, SafeArea` |
| `initialWindowMetrics, metrics update` | `use_viewport, ViewportSnapshot` |

## 移植步骤

将提供者和钩子转换成安全区域 FFCrate 图像。 将已经使用的边缘传递到嵌入的树上, 并加入一次缩进 。

### 安全区的边界

检查 OS 或 parent 已经消耗了边缘 。 只添加剩下的套件和您自己的垫片 。

`use_safe_area.rs`

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

**检查修改**

以剪切方式检查顶部区域,没有双缩进.

[示例参考](/zh-hans/libraries/hooks/#api)

### 第一帧和转弯

在第一次测量之前, 请使用所选的倒计时。 转弯后, 如果决定既取决于大小, 也取决于方向, 请用一致的图像 。

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**检查修改**

比较文本的冷进,旋转,和系统大小变化.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查第一个帧、 转弯、 屏幕剪切和键盘。 单独比较快照和主机 。

## FFCrate 支持的功能

系统与自有面板之间的缩进分布由应用程序决定.

[FFCrate 文档](/zh-hans/api/#ffcrate-safe-area) · [主要来源](https://appandflow.github.io/react-native-safe-area-context/)
