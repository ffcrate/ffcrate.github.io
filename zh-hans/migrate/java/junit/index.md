# J股 FFCrate

库 需要适配器

2026-12-04. [指标来源](https://github.com/junit-team/junit-framework)的GitHub星等为7,065等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Test, @ParameterizedTest, @BeforeEach` | `Cargo test, Rust fixtures` |
| `JUnit extensions, UI assertions` | 舞台测试 Kit, 主机的单独运行 |

## 移植步骤

将参数表和定着物移动到 Rust 上,将两个执行的合同测试留在旧的 API 的边缘.

### 定型、断言和参数化

传输输入和期望,在每次测试开始时固定状态. Rust案例收集一个值表或单个测试.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**检查修改**

比较成功过渡和偏差的覆盖范围.

### 一体化和系统边界

在服务器旁边保存 Java 服务测试。 对于 FFCrate , 请检查节点语义和事件, 然后确认 OS 。

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**检查修改**

做一个运行,有真正的焦点,一个没有平台窗口.

[示例参考](/zh-hans/components/button/)

## 验证结果

运行一个旧/新数据集,数据相同,检查拆解和一般状态隔离.

## FFCrate 支持的功能

JVM的测试扩展和JDK访问只在之前的模块中使用.

[FFCrate 文档](/zh-hans/api/#ffcrate-testkit) · [主要来源](https://docs.junit.org/current/user-guide/)
