# 线程与任务

在具名后台 Worker 中运行任务，将进度、结果或取消消息返回给场景。

平台 — macOS → Windows → Web.

在宿主中注册程序，从操作处理函数启动。场景会以操作的形式收到进度或结果。

桌面宿主在原生线程中执行后台任务。Web Storybook 在 Web Worker 中运行 Wasm 任务。DevTools 列出已注册的循环。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

在 Thread load 中，启动两个流程. 将 UI 元素转移到前进的场景。

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={10.0}>
            <Text text={status} wrap={true}/>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={6.0}>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
            <Text text={status} wrap={true}/>
        </Column>
    }
}
```

## Rust API

### 舞台上的方面

- [`Scope::use_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet) 将命名的流链接到组件实例.
- [`Worklet`](/api/rust/ffcrate/hooks/struct.Worklet.html) 发送启动,取消和停止命令.
- [`WorkletCommand`](/api/rust/ffcrate/enum.WorkletCommand.html) - 舞台和主机之间的命令协议.
- [`Scope::on_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet) 进程在一个组件的语境下主机事件.

### 主机和背景任务

- [`Application::worklet`](/api/rust/ffcrate/desktop/struct.Application.html#method.worklet) - 用程序ID注册处理器.
- [`WorkletContext`](/api/rust/ffcrate/desktop/struct.WorkletContext.html) 它传输进度并提供一个取消信号.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) 调整主机的定期背景工作.

## 限制

- 主机工作是合作的. 处理器必须检查取消信号，并在部分之间完成。
