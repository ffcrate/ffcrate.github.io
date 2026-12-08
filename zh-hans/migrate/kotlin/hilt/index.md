# 匕首/希尔特 FFCrate

库 需要适配器

17,689 GitHub ^ 匕首星,位于2026-12-04. [指标来源](https://github.com/google/dagger) 星等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Module, @Binds, @Qualifier` | 服务,Rust 特性或新型 |
| `@AndroidEntryPoint, @TestInstallIn` | 主机组成和提供_服务 |

## 移植步骤

将模块/绑定,范围化的单子和限定符翻译为构造器和打字服务. Android活动/Service存储平台桥依赖.

### 约束、范围和限定词

降低对 Rust - 类型的绑定, 并用新类型分隔模棱两可的例。 请指定应用程序或屏幕的区域 。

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

允许在各自的字段内进行工作和测试实例.

[示例参考](/zh-hans/libraries/hooks/#api)

### 部件和试验替代

主机创建了根区域,屏幕只接收想要的端口,测试通过女儿范围替换一个端口.

**检查修改**

以无法获取的服务和固定方式运行现场.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查测试覆盖, 缺少服务错误, 多个窗口范围, 以及活动重现 。

## FFCrate 支持的功能

注解和Dagger图不会自动为Rust编译.

[FFCrate 文档](/zh-hans/guides/architecture/) · [主要来源](https://dagger.dev/hilt/)
