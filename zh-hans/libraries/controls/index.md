# 控件

用有标签的字段、按钮、开关和可搜索的选择器构建表单。

平台 — macOS → Windows → Web.

`Field` 在输入框旁显示标签、帮助和校验消息。将字段值保存在模型或组件状态中。

用 `Select` 实现可搜索的单选或多选。打开控件和选项行都可以自定义。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

打开控制器，更改字段值，然后按下“先进”Select 显示搜索和多选项。

## JSX

```rust
use ffcrate::{CheckState, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={checked}/>
            <Checkbox key={12} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={13} action={0} label="Project complete" state={true} enabled={false}/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Draft reviewed" state={checked}/>
            <Text text={if checked { "Ready to submit" } else { "Awaiting review" }}/>
        </Column>
    }
}
```

## Rust API

### 按钮和状态

- [`Button`](/api/rust/ffcrate/struct.Button.html) 大小,变体,可用性,加载和触摸区.
- [`ButtonGroup`](/api/rust/ffcrate/struct.ButtonGroup.html) 一组带有独立动作的按钮.
- [`Progress`](/api/rust/ffcrate/struct.Progress.html) 可测量尺度或预期指标.

### 领域与选择

- [`Field`](/api/rust/ffcrate/struct.Field.html) 字段,带有签名,提示,输入类型和错误.
- [`Select`](/api/rust/ffcrate/struct.Select.html) 单项或多项选择,搜索和自行设计.
- [`SelectState`](/api/rust/ffcrate/struct.SelectState.html) 选择、请求和打开菜单。
- [`Checkbox`](/api/rust/ffcrate/struct.Checkbox.html) A旗具有正常和混合状态.
- [`RadioGroup`](/api/rust/ffcrate/struct.RadioGroup.html) 与键盘导航相互独占选择.
- [`Switch`](/api/rust/ffcrate/struct.Switch.html) - 双位开关.

## 限制

- 错误描述 Field 显示应用程序所设置的状态. 检查和保存规则由您的场景执行。
