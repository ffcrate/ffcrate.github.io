# 角 → FFCrate

移植含表单的路由，保留注入器所提供服务的生命周期。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Component, @if, @for, ng-content` | 视图 !, Rust - 类型, 儿童节点 |
| `signal, computed, effect` | `use_state, use_memo, use_effect` |
| `@Injectable, inject, providers` | `Services, use_service, provide_services` |
| `HttpClient, switchMap, AsyncPipe` | HTTP 端口、 请求身份、 外部图像 |
| `FormControl, FormGroup, ControlValueAccessor` | 字段, Rust Form Model, ActionKind::: 变化 |
| `RouterOutlet, CanActivate, Resolve` | 文件_路由!,布局匹配,检查边框 |
| `Overlay, MatDialog, MAT_DIALOG_DATA` | `Dialog, Portal, Context` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 构成部分、模板和预测内容

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "order-row",
  template: `
    <div style="display: flex; align-items: center; gap: 8px">
      <span>{{ title() }}</span>
      @if (urgent()) { <span>Urgent</span> }
    </div>`,
})
export class OrderRow {
  readonly title = input.required<string>();
  readonly urgent = input.required<boolean>();
}
```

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

Toggle the flag and keep the enclosing row identity unchanged.

### 信号和计算

角跟踪信号的读数。 对于 FFCrate 缓存, 请明确指定依赖性; 执行后与资源同步 。

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**检查修改**

替换一个输入, 只检查您需要的数 。

[示例参考](/zh-hans/libraries/hooks/#api)

### 服务、注射和地区

将注射符与 Rust 类型或 treit 相匹配。 使应用程序依赖性一次, 重新定义场景区域的测试符 。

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

打开两个有不同顺序源的区域,并比较结果.

[示例参考](/zh-hans/libraries/hooks/#api)

### 可观察的、 HTTP 和 答案

转移依赖上一个请求与取消运输分开。 模型只接受匹配的ID。 订阅和处置仍然是适配方的责任 。

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**检查修改**

旧查询的答案应该最后来, 并留下新的结果 。

### 反应表单和验证符

如果模式中的错误改变了窗体的行为,则保持污秽、触摸和服务器错误。在检查时拆解数字值,保存输入的文本。

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**检查修改**

错误输入不应发送,重置重置重置草稿和错误.

### 出去,警卫,下定决心

将一般布局与文件路由分支链接,在服务器上保存数据保护,并单独配置公页和私页的显示.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**检查修改**

比较没有会话的直接请求,登录后返回和404.

### CDK 重叠和焦点

将图层的配置替换为数据和场景焦点。通过道具或上下文传送特定对话框的依赖性。

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**检查修改**

关闭逃逸并返回焦点到打开按钮.

[示例参考](/zh-hans/libraries/layers/)

101,717 GitHub 星等为2026-12-04. [指标来源](https://github.com/angular/angular).

## 与 FFCrate 的比较

### 扶养管理

#### `Angular`

Angular使用等级注射器和提供者来进行应用依赖和组件树.

[项目文档](https://angular.dev/guide/di/hierarchical-dependency-injection)

#### FFCrate

服务创建有超载的键盘区域。 一个寄存器接口可以替换为测试执行, 并用于不同的主机 。

[FFCrate 文档](/zh-hans/guides/architecture/)

### 标记和发展

#### `Angular`

角模板将输入,输出和信号与DOM连接.

[项目文档](https://angular.dev/guide/templates)

#### FFCrate

视图 ! 从可编译器测试属性中构建节点。 事件会通过一个可以在 Testkit 中运行的单一场景合同 。

[FFCrate 文档](/zh-hans/libraries/macros/)

## 记录原有行为

库存独立组件,在注射器中的依赖性,路由守护,验证器和RxJS操作器用于一个单一路由.

## 移植视图

将模板和主机听众传送到查看!,键入窗体和一般部件或函数到指令中。使用景色或组件景色进行寿命周期。

## 数据与宿主

通过 Services::scope 或参数连接您的 Rust 服务。 描述串流的取消/ 合并语义, 并将图像输入到现场。 将服务器的 SSR 注射从木头中取出 。

## 比较两个版本

请检查access-date=中的日期值 (帮助) 两个嵌入范围,订阅销毁,async验证,路由安全,以及键盘语义顺序.

[项目文档](https://angular.dev/guide/di)

## 库与工具

- [剧作家](/zh-hans/migrate/angular/playwright/index.md)
- [Tailwind CSS](/zh-hans/migrate/angular/tailwind/index.md)
- [佐德 佐德 佐德 佐德](/zh-hans/migrate/angular/zod/index.md)
- [RxJS](/zh-hans/migrate/angular/rxjs/index.md)
- [角材料/ CDK](/zh-hans/migrate/angular/angular-material/index.md)
- [NgRx](/zh-hans/migrate/angular/ngrx/index.md)
- [ngx-translate](/zh-hans/migrate/angular/ngx-translate/index.md)
- [角路由器](/zh-hans/migrate/angular/angular-router/index.md)
