# VueUse – FFCrate 变压器

库 需要适配器

22,403 GitHub星等为2026-12-04. [指标来源](https://github.com/vueuse/vueuse).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `useWindowSize, useElementSize, useMediaQuery` | use_dimensions, use_viewport, 主机措施 |
| `useEventListener, useStorage, useDebounceFn` | use_effect, 存储, 应用程序计时器 |

## 移植步骤

将可调试器分割为主机订阅、计算和浏览器独占功能。每次使用 EventListener/useStorage/useMediaQuery 时,请询问所有者、执行和倒置。

### 窗口、视图和测量

对于工作空间解决方案,使用窗口大小,对于浏览器介质特性,提供单独的适配器.

`use_dimensions.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

**检查修改**

检查没有中间负大小的调整计数.

[示例参考](/zh-hans/libraries/hooks/#api)

### 媒体、事件和清理

将您的堆肥移动到它们的寿命。 通过清理记录事件; 卸载时卸载 。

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

在计时器被触发前关闭屏幕, 检查无效果.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查复录订阅,清理,无窗口对象的SSR,以及未知设备.

## FFCrate 支持的功能

VueUse公用事业单独与钩、系统模块或专有代码匹配。

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://vueuse.org/guide/)
