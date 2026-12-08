# 为曲库添加搜索

把搜索词保存在页面状态中，同时按搜索词和氛围筛选。

[快速启动概览](/zh-hans/guides/start/index.md)

## 按标题或艺人搜索 {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- search
```

输入 `current`，用艺人名字找到 Glass Tide。保留搜索词，选择 `Focus`，曲库应提示没有匹配项。清空搜索词后，两个 Focus 混音会重新出现。

## 读取并更新搜索词 {#state}

Use the short `use_state` 财务报告和已审计财务报表 `on` calls inside `#[component]`. The `query` binding gives this screen its state key. The field displays the current value. In the `Change` handler, use `HookEvent` to store the edited text. The next view reads that text and the selected mood before filtering the catalog.

```rust src/browse.rs
#[component]
fn search_field(cx: &mut Scope<'_>) -> (Node, String) {
    let query = use_state(String::new);
    let search = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let value = query.get().clone();
    let field = view! {
        <Input key={search} action={search} accessible_name="Search tracks"
            placeholder="Search tracks or artists" text={&value} background={PANEL}
            border={BORDER} color={PAPER} font_size={13.0} radius={10.0} />
    };
    (field, value)
}

pub(crate) fn dispatch(
    model: &mut Model,
    action: &Action,
    commands: &mut Vec<WindowCommand>,
    key: u64,
) -> bool {
    Scope::dispatch(model, action, commands, key, |cx| search_field(cx).0)
}
```

## 渲染和分发共用同一个键 {#scope}

把同一个作用域键传给 `Scope::render` 和 `Scope::dispatch`，这样处理函数更新的就是输入框读取的状态槽。下一课会从导航栈条目取得这个键。打开混音再返回时，键保持不变。

三个条目可以直接在构建界面时筛选。曲库更大时，先测量筛选耗时，再决定是否加上 `use_memo`。[B. 国家与影响](/zh-hans/guides/hooks/) · [全部 Hook](/zh-hans/libraries/hooks/#api)

## 添加描述搜索 {#exercise}

在 `matching_tracks` 中加入对混音描述的匹配。搜索 `desert`。Relay at Dusk 的描述包含这个词，因此它应出现在结果中。
