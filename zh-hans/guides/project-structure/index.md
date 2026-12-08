# 项目结构

从一个 Rust 包开始。共享页面、业务规则和平台入口需要独立使用时，再将它们拆开。

## 何时拆出新包 {#where-to-put-repository-boundaries}

如果只有一个可执行文件，把入口放在 `src/main.rs`，每个页面放入类似 `src/orders/` 的模块。资源放在 `assets/`，集成测试放在 `tests/`。

新增宿主或有独立入口的工具时，在同一 Cargo 工作区中为它创建包。成员共享 `Cargo.lock`。在 `[workspace.dependencies]` 中声明共用版本和路径，再为各宿主启用所需特性。[Cargo 工作区](https://doc.rust-lang.org/cargo/reference/workspaces.html)

把 Storybook、示例和工具放在它们使用的 API 旁边。如果应用和 SDK 独立发布，在应用中固定 SDK 版本。使用本地仓库开发时，设置 Cargo 的 `path` 依赖。

## Develop in parallel Git worktrees {#worktrees}

Give each worktree its own Cargo target and build directories. Cargo already shares downloaded registry and Git sources through `CARGO_HOME`. The `target` directory holds compiled objects and libraries for your workspace and its dependencies, incremental state, tests, executables and debugging symbols. On macOS, the default `unpacked` debugging format also keeps object files for the debugger. Features, platforms and profiles can produce additional copies. Sharing the compiler output directory can make a build in one worktree reuse stale code from another. [Cargo build cache](https://doc.rust-lang.org/cargo/reference/build-cache.html) · [Cargo debug information](https://doc.rust-lang.org/cargo/reference/profiles.html#split-debuginfo) · [Cargo worktree freshness issue](https://github.com/rust-lang/cargo/issues/12516)

For `ffcrate = { path = "../ffcrate" }`, resolve that sibling in each worktree. From an application checkout with a sibling SDK, run the following in a POSIX shell.

```sh
sdk=$(cd ../ffcrate && pwd -P)
mkdir -p ../feature-a
git worktree add -b feature-a ../feature-a/app
ln -s "$sdk" ../feature-a/ffcrate
cd ../feature-a/app
```

Keep the shared SDK checkout at a fixed revision during app-only work. When a branch changes the SDK, give that branch its own SDK checkout at the sibling path.

使用( U) `cargo check` in worktrees where you only need compiler feedback. It writes metadata and builds tools needed at compile time. Build, run and link tests in the worktrees that need executables.

```sh
CARGO_PROFILE_DEV_INCREMENTAL=false cargo check --locked --offline
```

For a worktree that runs an app and needs to save disk space, set these options before the first build and keep them in the launch environment for Fast Refresh.

```sh
export CARGO_PROFILE_DEV_DEBUG=0
export CARGO_PROFILE_DEV_INCREMENTAL=false
cargo build --locked --offline
```

使用( U) `CARGO_PROFILE_DEV_DEBUG=line-tables-only` to keep file and line information for backtraces. On macOS, `CARGO_PROFILE_DEV_SPLIT_DEBUGINFO=packed` puts that information in `.dSYM` bundles and can reduce disk use further. Leave incremental compilation enabled in worktrees where faster repeated builds matter more than disk use. Changing these settings creates a new set of build artifacts. [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)

Desktop Storybook uses the same Cargo target directory for its host and its local Fast Refresh worker. The default is `target` in its worktree. When you move that directory, pass `CARGO_TARGET_DIR` in the launch environment. Other desktop apps using `Reloadable::new` can opt in with `Watch::target_dir`. When migrating from an older Desktop Storybook, the previous `target/ffcrate-live/build` can be removed after stopping any older instances that use it.

Start with plain Cargo. If the second worktree still spends a lot of time rebuilding dependencies, measure a compiler cache with the same commit, compiler, profile, target and features in two fresh worktrees. On APFS, Kache and mbx can restore matching files as copy-on-write clones when the cache and targets share a volume. Absolute paths and compiler settings can change artifact bytes even when source code matches. [Kache configuration](https://ninja.kunobi.com/docs/kache/getting-started/configuration) · [sccache](https://github.com/mozilla/sccache#usage) · [mbx output restoration](https://mr-boxington.jdx.dev/installation#supported-platforms)

Let each running Storybook use the source checkout that built it. Give web servers different ports and choose a different simulator or emulator for each native mobile worktree. [Web Storybook development server](/zh-hans/guides/web/#live-reload)

## 桌面、移动和网络主机

示例有三个入口和一个共享 UI 库。生成的应用与 Storybook 同样共用一个库，分别构建为独立的可执行文件。

```text
orders-app/
  Cargo.toml
  Cargo.lock
  README.md
  apps/
    desktop/             # Windows, menus and packaging
    mobile/              # iOS and Android entry points, manifests and permissions
    web/                 # HTTP entry point, SSR, Wasm loading and PWA
  crates/
    orders-ui/
      src/
        lib.rs
        app.rs           # Shared shell and scene composition
        routes.rs        # Route table
        screens/
          orders.rs      # Screen composition and actions
        features/
          order_filter/  # Shared by screens that use the same filter
        shared/
          theme.rs       # Product roles and styling
    orders-domain/       # Order types, validation and rules
    orders-data/         # Data adapters, requests and persistence
  assets/
  docs/
  scripts/
  tests/
```

在 `orders-domain` 中定义 `OrderSource`，启动时提供实现。界面就可以在各宿主通过同一个接口读取订单。iOS 清单、Windows Share Target 和 Service Worker 配置随各自使用它们的宿主存放。

```text
desktop / mobile / web ──→ orders-ui   ──┐
                      └──→ orders-data ──┴──→ orders-domain
```

## 把改动放在哪儿 {#where-new-code-belongs}

| 变动 | 位置 |
| --- | --- |
| 一个屏幕的布局和事件 | `screens/` 中的模块 |
| 审定或业务规则 | 领域类型和普通 Rust 测试 |
| 多个页面共用的流程 | `features/` 中具有精简公共 API 的模块 |
| HTTP, SQL, 文件及缓存 | 将传输记录转换为领域类型的适配器 |
| 多个页面共享的组件或主题角色 | `shared/ui` 或 `shared/theme` |
| OS 设置和服务初始化 | 该宿主的包 |

把同一流程的文件放在一起。用 `pub use` 重新导出调用方需要的类型。如果两个模块需要同一种类型，把类型放在它描述的规则或数据旁边。[Feature-Sliced Design](https://feature-sliced.design/docs/reference/slices-segments) · [Rust 可见度](https://doc.rust-lang.org/reference/visibility-and-privacy.html)

## 状况和活动

在 `Scene::view` 中根据模型构建 `Node` 树。在 `Scene::update` 中更新模型或发送 `WindowCommand`。慢速 I/O 交给服务或宿主任务，跨线程传递拥有所有权的值。

Write screens with `ffcrate::view!`. Use the short hook forms in `#[component]` for local state, effects and events. Mount a root function with `ComponentScene`. Inside an existing scene, pair `Scope::render` with `Scope::dispatch`. [B. 国家与影响](/zh-hans/guides/hooks/)

字段草稿留在所属页面的状态中。如果分享链接需要恢复筛选条件，就把条件放入 URL。只有在重启后仍需恢复时，才把设置或草稿写入存储。

行键使用记录 ID，每个导航栈条目用自己的键。移除组件时关闭它拥有的订阅。隔离各窗口模型和每次请求的 `Services` 作用域。[场景建筑](/zh-hans/guides/architecture/) · [导航和深层链接](/zh-hans/libraries/routing/)

## 项目文件

Show JSX first when teaching UI. Use the short hook forms in the first example, and show a named call when the example requires an explicit key. Put Rust models, host setup and build commands next to the step that uses them.

在 `README.md` 记录运行和测试命令、固定的 SDK 版本和入口。在 `docs/` 记录架构决策。

描述可复现的预期结果。对于 `/orders/`，检查从详情返回后保留筛选条件，以及新打开的列表从空筛选开始。

- 在 `llms.txt` 和版本目录中查找对应 SDK 的 Markdown、Rust API 和 Storybook 示例。
- 用 `ffcrate-testkit` 检查共享场景。在目标宿主检查系统键盘、权限提示和签名。
- 按实际发布的特性和目标检查 `normal,build` 依赖图。跟踪工具和测试数据留在开发构建中。

[与本地代理开发](/zh-hans/agents/) · [从反应中移走](/zh-hans/guides/migrate-react/)
