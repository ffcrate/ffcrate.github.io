# 按氛围筛选混音

通过自定义按钮把选中的氛围传给场景，只显示符合条件的混音。

[快速启动概览](/zh-hans/guides/start/index.md)

## 试用筛选功能 {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- actions
```

选择 `Focus` 会看到 Relay at Dusk 和 Blue Hour，选择 `Unwind` 会看到 Glass Tide。`All` 恢复全部三张卡片。推荐区不受筛选影响。

## 为按钮共用一个操作 ID {#dispatch}

`<Pressable>` 处理激活、悬停和键盘焦点。类列表设置按钮形状和涟漪效果。`selected` 属性随当前筛选条件变化，两种颜色均来自应用的调色板。三个按钮使用相同的操作 ID，各自传入不同的 `action_item`。场景会收到包含选中项的 `ActionKind::ItemPress`。

```rust src/artwork.rs
pub(crate) fn chip(key: u64, action: u64, item: u64, name: &str, selected: bool) -> Node {
    let background = if selected { VIOLET } else { PANEL };
    let foreground = if selected { INK } else { PAPER };
    view! {
        <Pressable class="justify-center rounded-full ripple" key={key} action={action}
            action_item={item} accessible_name={name} selected={selected}
            height={36.0} padding_xy={(11.0, 0.0)} background={background}>
            <Text text={name} font_size={13.0} color={foreground} bold={selected} />
        </Pressable>
    }
}
```

## 同步列表和数量 {#derived}

将选中的氛围存到窗口模型。构建界面时把它传给 `matching_tracks`。卡片和标题里的数量都使用同一个结果。

```rust src/lib.rs
fn mood_key(window: u64) -> String {
    format!("signal:{window}:mood")
}

fn mood(model: &Model, window: u64) -> Option<Mood> {
    match model.get(&mood_key(window)) {
        "focus" => Some(Mood::Focus),
        "unwind" => Some(Mood::Unwind),
        _ => None,
    }
}

fn set_mood(model: &mut Model, action: &Action) {
    let value = match action.item {
        Some(1) => "focus",
        Some(2) => "unwind",
        _ => "",
    };
    model.set(mood_key(action.window), value);
}

fn matching_tracks(mood: Option<Mood>, query: &str) -> impl Iterator<Item = &'static Track> {
    let query = query.trim().to_ascii_lowercase();
    TRACKS.iter().filter(move |track| {
        mood.is_none_or(|value| track.mood == value)
            && (track.title.to_ascii_lowercase().contains(&query)
                || track.artist.to_ascii_lowercase().contains(&query))
    })
}
```

试着在打开窗口时默认选择 `Unwind`。你可以为模型设置初始值，也可以修改 `mood` 的默认值，并给 `All` 存一个明确的值。启动时曲库应显示一张卡片，选择 `All` 后仍显示三张。
