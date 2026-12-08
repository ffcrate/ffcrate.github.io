# 活性喷射器 FFCrate

工具 − 需要一个适配器

17,633 GitHub 星等为2026-12-04. [指标来源](https://github.com/vitest-dev/vitest).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `test, expect, vi.mock` | 货物测试、特性和测试的实施 |
| `jsdom, fake timers, render` | FFCrate 测试和场景时间 |

## 移植步骤

行为测试转移到Rust单元测试和场景测试中,使用ffcrate-testkit. 保存固定,控制时钟和原始的动作顺序.

### 清洁检验和依赖性

重写 Rust 中的商业规则测试 。 将外部源替换为明显的特性, 保存原始输入和答案 。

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

相同的固定装置应产生相同的结果和错误. .

[示例参考](/zh-hans/libraries/hooks/#api)

### DOM、定时器和UI 效果

对于UI,从网络中分离出场景. 浏览器部分继续检查E2E,以及Rust场景运行时有可控时间.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**检查修改**

比较在手动不拖延的情况下进行敲击,过渡和等待.

## 验证结果

比较两个版本的测试结果,在相同的大小和字体集上检查图片.

## FFCrate 支持的功能

假计时器和JS模拟API正在被假的Rust服务所取代. 瀏覽器E2E正在被单独删除.

[FFCrate 文档](/zh-hans/api/#ffcrate-testkit) · [主要来源](https://vitest.dev/guide/)
