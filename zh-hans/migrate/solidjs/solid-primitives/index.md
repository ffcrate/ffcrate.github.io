# 固体原生物 → FFCrate

库 需要适配器

1,580 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/solidjs-community/solid-primitives) (英语).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `createResizeObserver, createElementSize` | `use_dimensions, use_viewport` |
| `makeEventListener, makePersisted, createRoot` | use_effect , 清理和存储 |

## 移植步骤

识别使用的浏览器原始. 订阅和网络处理器连接到场景的主人, 干净的计算移动到备忘.

### 计量的初级性和规模的调整

对于窗口布局,请使用工作空间的测量。在主机的适当布局中观察元素尺寸。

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

两次更改窗口大小并检查紧凑模式.

[示例参考](/zh-hans/libraries/hooks/#api)

### 储存、事件和范围

选择您想要的生命周期原始文件, 并随清理一起移动订阅。 将持久设置记录在单独的动作中 。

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

删除组件并重复外部事件.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

离开路由时检查清理,重新订阅和SSR中的行为.

## FFCrate 支持的功能

与浏览器 API 链接的源,通过主机检查并单独传输.

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://primitives.solidjs.community/)
