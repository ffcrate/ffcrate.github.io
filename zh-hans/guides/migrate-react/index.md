# 从反应中移走

把 React 的可搜索列表移植到 FFCrate，用相同的记录和操作对比两个页面。

## 记录路由要实现的行为 {#start-with-the-route-behavior}

运行 `ffcrate-agent migrate` 列出源项目的依赖，并用受支持的 JSX 生成独立原型。移植手写的处理函数和服务前，先查看报告。[移徙 CLI](/zh-hans/migrate/tool/)

选一条路由，记下 URL、源组件、API 调用和返回路径。准备加载、有结果、无结果和出错的示例响应。记清何时应使用空筛选，何时返回后恢复之前的筛选。

| 记录 | 顺序列表示例 |
| --- | --- |
| 条目 | 通过菜单链接直接通过 URL 打开 `/orders/` |
| 数据 | 相同的清单合同和定着装置,包括空答复和错误 |
| 状态 | 从细节返回时保留当前过滤器。 打开新列表实例, 用空过滤器 。 |
| 核查 | 输入 `summary`,打开唯一匹配并返回。检查键盘、焦点和空结果。 |
| 推出 | 发送一条路由给新主机,并带回原应用程序. |

原型沿用原有 API 和认证约定。Web 上只将选中的 URL 交给新宿主。React 和 FFCrate 各有独立根节点。[Next.js 渐进迁移](https://nextjs.org/docs/app/guides/migrating/from-vite)

在 React Native 中运行独立原型，或通过 `ffcrate-brownfield::Embedded` 嵌入场景。宿主提供绘制表面并转发输入和命令。在两个目标平台上检查键盘、触摸和生命周期。[FFCrate 布朗菲尔德](/zh-hans/api/#ffcrate-brownfield)

## 映射 React API {#map-the-code}

保存搜索词和原始列表。在渲染时根据这两个输入计算可见的行及数量。[在反应中思考](https://react.dev/learn/thinking-in-react) · [React 中的派生值](https://react.dev/learn/you-might-not-need-an-effect)

| 反应 | FFCrate |
| --- | --- |
| JSX 和道具 | 用 `view!` 编写界面，Rust 表达式放在花括号中。 |
| `useState` 和 `useReducer` | 使用( U) `let value = use_state(initializer)` in `#[component]` for a local value and `Scene::update` for transitions that belong to the screen. |
| `useMemo` 和 `useEffect` | Cache an expensive calculation with `let result = use_memo(dependencies, compute)`. Subscribe with a `use_effect(dependencies, setup)` statement and return cleanup. |
| `useContext` 和外部仓库 | 树内使用 `Context<T>`，适配器使用 `Services`，存储快照使用 `use_sync_external_store`。 |
| 引用和 `useImperativeHandle` | 用 `use_ref` 存可变数据，用 `ElementRef` 发送节点命令，用 `ImperativeRef` 暴露子组件 API。 |
| React Router、Next.js 和 Expo Router | 用 `file_routes!` 编译路由表，在 `NavigationStack` 中保存各次访问的状态。单独移植数据加载和登录。 |
| `Suspense` 和数据请求 | Put the loading view in `<Suspense fallback={…}>` and call `resource.read()?` inside its child. Keep each reply tied to the resource for its request. |
| CSS、Tailwind 和原生视图 | 使用带类型的属性和经过检查的类。在各宿主上测试焦点和平台集成。 |

行键用记录 ID，页面访问用独立的键。返回时，根据访问键复用原页面实例及其草稿。[反应状态保存](https://react.dev/learn/preserving-and-resetting-state) · [FFCrate 状态与效果](/zh-hans/guides/hooks/)

## 移植命令过滤器

React 版接收订单记录，把搜索词保存在组件状态里。每行用记录 ID 作为键。

```tsx
import { useState } from "react";

type Order = { id: number; title: string };

export function Orders({ orders }: { orders: Order[] }) {
  const [query, setQuery] = useState("");
  const needle = query.trim().toLowerCase();
  const visible = orders.filter(({ title }) => title.toLowerCase().includes(needle));

  return (
    <section>
      <label>
        Find orders
        <input value={query} onChange={(event) => setQuery(event.target.value)} />
      </label>
      <p>{visible.length} of {orders.length} orders</p>
      {visible.length === 0 ? (
        <p>No matching orders</p>
      ) : (
        <ul>{visible.map((order) => <li key={order.id}>{order.title}</li>)}</ul>
      )}
    </section>
  );
}
```

Rust 版的输入框发送 `ActionKind::Change`。`Scene::update` 保存搜索词，`Scene::view` 筛选行。输入值变化时，输入框的键保持不变。

```rust
use ffcrate::{
    Action, ActionKind, Model, Node, Scene, View, WindowCommand, WindowSpec,
    desktop::Application, view,
};

const QUERY: &str = "orders.query";
const QUERY_FIELD: u64 = 20;
const QUERY_CHANGED: u64 = 21;

struct Order {
    id: u64,
    title: &'static str,
}

const ORDERS: &[Order] = &[
    Order { id: 501, title: "Review the design" },
    Order { id: 502, title: "Check the draft" },
    Order { id: 503, title: "Prepare the summary" },
];

struct OrderList;

impl Scene for OrderList {
    fn view(&self, model: &Model, _: &View) -> Node {
        let query = model.get(QUERY);
        let needle = query.trim().to_lowercase();
        let visible: Vec<_> = ORDERS.iter()
            .filter(|order| order.title.to_lowercase().contains(&needle))
            .collect();
        let summary = format!("{} of {} orders", visible.len(), ORDERS.len());
        let rows = if visible.is_empty() {
            view! { <Text text="No matching orders" /> }
        } else {
            let items: Vec<_> = visible.into_iter().map(|order| {
                view! { <Text key={order.id} text={order.title} /> }
            }).collect();
            view! { <View gap={6.0}>{items}</View> }
        };

        view! {
            <View class="p-6 gap-3 bg-canvas">
                <Field key={QUERY_FIELD} action={QUERY_CHANGED} label="Find orders" value={query} />
                <Text text={summary}/>
                {rows}
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        if action.id == QUERY_CHANGED && action.kind == ActionKind::Change {
            model.set(QUERY, action.value.as_str());
        }
    }
}

fn main() -> Result<(), String> {
    Application::new(OrderList).run(WindowSpec::new("Orders", "orders", 480, 320))
}
```

仓库中的 Rust 示例可用默认 Cargo 特性在 macOS 和 Windows 上运行。请在 FFCrate 仓库中执行命令。

```sh
cargo run --locked --offline --example order_filter
```

搜索框为空时显示全部三个订单。输入 `summary` 匹配 Prepare the summary，输入 `123` 查看空结果。如果可以同时打开多个列表，请按窗口和访问键保存搜索词。如果分享链接应恢复搜索，则把查询放在 URL 中。

## 推出前验证新路线

让两版接收相同的响应。用键盘输入、保存草稿、打开详情并返回。用 `ffcrate-testkit` 重放场景中的步骤，检查无障碍名称和操作。再在实际窗口中重复一次。[FFCrate Testkit](/zh-hans/api/#ffcrate-testkit) · [从 CLI 校验 UI](/zh-hans/agents/#verify)

在浏览器直接打开 SSR URL。确认 Wasm 首次渲染使用与 HTML 相同的数据和键。测试重新加载、返回和离线路由。如果来源改变，在新来源检查登录和已保存草稿。[网络和静态导出](/zh-hans/guides/web/) · [反应水合](https://react.dev/reference/react-dom/client/hydrateRoot)

移动端检查系统键盘、权限提示和深层链接打开，并测试 Android 返回操作。桌面端检查焦点、快捷键和窗口操作。

直接打开路由和主要流程在各目标上都通过后，再切换路由。启用回滚前，确认旧构建可以读取新构建持久化的数据。[项目结构](/zh-hans/guides/project-structure/)
