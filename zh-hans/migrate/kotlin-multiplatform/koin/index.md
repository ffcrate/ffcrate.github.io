# Koin — FFCrate (英语:FDOC0X) (英语).

图书馆 · 可移动

10,032 GitHub星等为2026-12-04. [指标来源](https://github.com/InsertKoinIO/koin).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `module, single, factory` | 服务、特征和生活空间拥有者 |
| `main scope, scoped, test module` | 提供 _ 服务和孤立的固定装置 |

## 移植步骤

比较单个/ 构件/ 镜像。 使用 Services::scope 来进行覆盖, 并使用自己的工厂设计器。 一次, 设定进程组成和测试依赖性 。

### 模块和类型依赖

将 Kotlin 中的接口与 Rust 特性匹配。对于工厂,在构建想要的范畴时,请明确创建对象。

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**检查修改**

替换试验区的适配器,返回原版.

[示例参考](/zh-hans/libraries/hooks/#api)

### 范围大小实例和测试

通过profession_service的屏幕区域只包含局部变化,其余主播是继承的.

**检查修改**

检查离开区域后,原始服务返回.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查两个窗口的不同实例, 在女儿树上覆盖, 启动时没有自行车块 。

## FFCrate 支持的功能

汽车扫描和集装箱生命周期 Koin是不可携带的。

[FFCrate 文档](/zh-hans/guides/architecture/) · [主要来源](https://insert-koin.io/docs/reference/introduction/)
