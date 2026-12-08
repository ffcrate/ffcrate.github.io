# FFCrate 0.9.0

## 与本地 FFCrate 代理开发

CLI 使用 Python 3.9 或 以后使用标准库。 本地应用程序桥在调试构建中可用, 并启用了 Cargo 特性 `agent`。 MCP 服务器使用 stdio 。 应用程序桥在回转上听, 并接受 CLI 启动应用程序时创建的会话符号。 释放构建没有代理桥 。

### 用 Storybook 启动一个项目

```sh
python3 tools/agent/ffcrate-agent new inventory-app
cd inventory-app
cargo run --locked --offline
cargo run --locked --offline --bin storybook
cargo test --locked --offline
```

The generated project builds the app and Storybook as separate executables. Both share the same JSX screens and Rust state. Follow the generated counter for the short hook forms in `#[component]`. Nest children in `view!` and keep fixed styles in literal classes. Pass `--no-storybook` when the app owner has chosen to skip Storybook. An existing project can remove `storybook` 从默认的 Cargo 特性中禁用默认的 Storybook 构建。

### 启动调试目标

```sh
cargo build --locked --offline -p ffcrate-gallery --features agent
python3 tools/agent/ffcrate-agent launch macos

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh ios
python3 tools/agent/ffcrate-agent launch ios --device DEVICE --artifact 'target/mobile/ios/debug/FFCrate Storybook.app'

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh android
python3 tools/agent/ffcrate-agent launch android --device emulator-5554 --artifact target/mobile/android/debug/ffcrate-storybook.apk
```

使用 `launch windows` 执行器 使用 Windows 创建的具有相同特性的可执行器。 在您自己的本地应用程序中, 请在 `#[cfg(all(debug_assertions, feature = "agent"))]` 后方拨打 `Application::agent_from_launcher()` , 并将您的应用程序的 `agent` 特性设置为 `ffcrate/agent` 。 移动发射接受 `--app-id` , 并接受 Android `--activity` 的完全合格 。 Android 发射需要调试的 APK , 这样 `adb run-as` 就可以向 app 发送 。

对于web,使用`FFCRATE_WEB_PROFILE=web-dev FFCRATE_WEB_AGENT=1 sh scripts/build-web-storybook.sh`. 在单独的Chromium配置中打开本地服务Storybook,并附带一个回转的DevTools端口,然后运行`launch web --device PORT --artifact URL`. 适配器使用Node.js 22或以后,原生目标使用FFCrate语义树和主机输入管道. web适配器使用Chromium的DOM和输入协议.

### 连接和检查

```sh
python3 tools/agent/ffcrate-agent --session SESSION config codex
python3 tools/agent/ffcrate-agent --session SESSION inspect --details
python3 tools/agent/ffcrate-agent --session SESSION test chat-composer
```

`config claude`,`config cursor`或`config vscode`用于JSON配置. `tools`打印了CLI和MCP的输入计划. `sessions`列表保存会话. 服务器谈判了MCP 2026-07-28以及支持的遗留握手修改.

使用语义选择器 `role`, `name` 或不透明字符串 `id`。原版框架使用逻辑窗口坐标。网页检查包括视图端口下方的元素。 `presented: false`。一个网络水龙头滚动到目标并检查哪个元素将接收指针。检查返回控制、焦点、测量键盘内置、组件身份、打入的钩预览、渲染变化、线程回调率和源位置。 `ffcrate_edit_hook` 应用通过 DevTools 钩子解码器。 `ffcrate_reload` 报告是否应用了已上演的本地场景模块。web命令重新装入文档。

本地检查员和网络检查员可以复制一个选中组件的上下文, 包括其源、 钩值、 当前路由和最近的承诺。 对于自动化, 请使用 `ffcrate_element_context`. `ffcrate_preview` 从已安装的目录中打开一个故事, 并在故事标题出现后返回一个图像和渲染的树 。

在调试网络 Canvas 工具栏或应用程序中的 **Dev 菜单 → 打开 DevTools** 中选择 **检查**。 选择一个按键视图或组件, 以尝试背景、 文本颜色、 半径、 粘贴、 空白、 字体大小或不透明 。 应用到外观区域, 并使用重置外观来恢复场景中的值。 覆盖属于当前调试窗口和路由, 检查者在渲染器测量树前应用它 。

### 获取可重复的证据

`ffcrate_test` 从工作空间读取一个情景。 Chat 作曲家示例打开故事,检查焦点和框绕真实的软件键盘,键入数行,发送草稿,并抓取截图和一个Chrome Trace文件。报告记录了每一步在 `target/ffcrate-agent/artifacts/` 下的失败和文物。 `counter` 是本地或网络的较短情景。 初始的 Chat 作曲家设想假设了一个新的过程。 重播一个会话, 并带有一个相同的现有消息, 可能会产生一个模棱两可的选择器 。

在多个情景报告上使用 `ffcrate_evaluate` 到平台和故事的分组失败和中间通过时间. Pass `baseline` 报告可以比较运行和不同的代理指令或工具. 保持情景,目标,并开始状态相同 跨运行. 使用 `ffcrate_trace_summary` 用于相位中位,p95和最大持续时间,召回cadence,内存,以及查看计数器. 报告在情景失败时保存部分证据.

使用 `ffcrate_accessibility` 查找缺失的可访问名称,重复语义标识符和无效焦点。小命中区会被标记为手动审查。在接受更改时,检查屏幕阅读器读取顺序和目标OS的交互性。

### 作者、构建和诊断

- `ffcrate_catalog`搜索故事,API组件,库和向导. `ffcrate_docs`读取Markdown,`ffcrate_tokens`显示主题值 SDK使用. 运行 `scripts/build-docs.sh`,并保留每个已发布的SDK生成的`agents/<version>/`目录. 使用`--project PATH`检测应用程序的SDK或`--version VERSION --docs PATH`来标注存档目录.
- `ffcrate_scaffold`打印一个JSX的屏幕,故事或形式. `ffcrate_map_design`读取本地的Figma文档和可变数据加上明确的映射,它返回一个需要人工映射的JSX视图和ID.
- `ffcrate_check`返回编译器诊断和本地日志. `ffcrate_migrations`提取了实际SDK的折射. `ffcrate_release_dependencies`检查锁定的正常并构建图表.
- `ffcrate_build_artifact`报告一个建筑大小和SHA-256的更新文物. `ffcrate_verify`结合了包件测试,依赖性检查,文物散列和情景证据. CLI和MCP都报告机器可读格式的故障.
- `ffcrate_crash_report`接受Apple `.ips`报告,Android本土墓碑和Play Vitals `reportText`,哨兵事件JSON,以及FFCrate的本地帧导出. 符号化使用构建ID和经验证的本地符号文件. Java/Swift操作没有本土帧地址,供应商后端API仍然不在此命令范围内.
- `ffcrate_skills`发现工作空间配方或读取一个包明确声明的`[package.metadata.ffcrate]` `skills`条目.

### Hook keys in generated code

Use the short forms in examples for readers. When editing app code, preserve any existing explicit key. Use the named `cx` methods in helpers without `#[component]` and where a key is part of the component's contract. Derive keys for repeated calls in one scope from stable item IDs.

| API | When to use an explicit name |
| --- | --- |
| `use_state` | Preserve a state slot when renaming a binding. The window, component instance, key and value schema determine which saved value is read. |
| `use_memo`, `use_ref`, `use_imperative_ref` | Give repeated calls in one scope distinct cache or reference slots. |
| `use_element_ref` | Keep a target key stable when callers address the same element, or assign a distinct key to each target in a loop. |
| `use_effect`, `use_imperative_handle` | Give each effect or handle publication in a reusable helper its own lifecycle slot. Setup and cleanup match by that slot. The short statements have separate slots per call site. |
| `use_sync_external_store` | Choose one slot per subscription when a helper runs several times in one scope. Pass store identity separately to control when to resubscribe. |
| `on`, `on_press` | Preserve an existing action ID or use the same key intentionally for a control's different event kinds. Render and dispatch must calculate the same ID. |
| `use_worklet` | Preserve a lane ID or choose a recognizable thread name for diagnostics. Keep the host program ID as a separate argument. |
| `use_debug_value` | Give diagnostics distinct inspector labels. The label is display text. |

`use_derived`, `use_context`, `use_service`, `use_safe_area`, `use_dimensions`, `use_orientation` 财务报告和已审计财务报表 `use_viewport` have no slot-name parameter. `on_worklet` takes the existing worklet handle. See short and named examples in the [hook reference](/zh-hans/libraries/hooks/#api).

### 当地设计和发布投入

将 Figma 组件密钥或实例 ID 作为 `components` 的密钥。 映射到的控制需要动作 ID。 使用 `tokens` 来映射一个变量的ID、 名称或 FFCrate 角色的密钥。 CLI 报告限制它不能推断。 最小的映射看起来是这样的 。

```json
{
  "components": {"figma-send-button-key": {"type": "Button", "action": 101, "label": "Send"}},
  "tokens": {"VariableID:31:5": "accent"}
}
```

使用 `ffcrate_build_artifact` 发布并记录每个文件SHA-256的存档符号文件。 存档 JSON 拥有 `schema: 1` 和一个按崩溃报告构建 ID 键的 `builds` 对象。 每个条目都提供 `path` 、 `sha256` 和 `format` (`macho` , `elf` , `pe` ) 。 Mach-O 条目也可以设置 `arch` 。 `path` 位于 dSYM 的 DWARF 文件, 一个未显示的 ELF , 或带有其相应的调试数据的 PE 图像。 Mach-O 使用 `xcrun atos` 。 ELF 和 PE 使用一个安装的 `llvm-symbolizer` , 而无需匹配的构建未解决的列 。

```sh
python3 tools/agent/ffcrate-agent call ffcrate_verify --args '{"package":"ffcrate","replays":["target/ffcrate-agent/artifacts/SESSION/runs/RUN/report.json"],"artifacts":["target/release/app"],"output":"ci"}'
```

### 参考资料

Next.js提供版本匹配的文档参考,Storybook提供组件目录和交互参考. [Next.js AI 工具](https://nextjs.org/docs/app/guides/ai-agents),[Storybook MCP 软件](https://storybook.js.org/docs/ai/reference/mcp-server).

Slint和Flustter演示了如何从UI整合测试中分离快速测试后端. FFCrate情景用它的系统键盘来练习运行的应用. [Slint 测试后端](https://github.com/slint-ui/slint/blob/master/internal/backends/testing/README.md),[小蝶部件测试器](https://api.flutter.dev/flutter/flutter_test/WidgetTester-class.html),[达特MCP](https://dart.googlesource.com/ai/+/HEAD/pkgs/dart_mcp_server/README.md).

输入和崩溃适配器遵循已公布的数据合同. [图片节点类型](https://developers.figma.com/docs/rest-api/file-node-types/),[苹果符号](https://developer.apple.com/documentation/xcode/adding-identifiable-symbol-names-to-a-crash-report),[哨兵调试文件](https://docs.sentry.io/platforms/native/data-management/debug-files/).

发现和工具呼叫使用版本的MCP合同. [MCP发现](https://modelcontextprotocol.io/specification/2026-07-28/server/discover),[MCP 版本](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning).
