# 用混音记录构建卡片

从同一条曲库记录读取混音标题、封面和卡片键，让封面适应宽窄不同的窗口。

[快速启动概览](/zh-hans/guides/start/index.md)

## 打开曲库 {#data}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- components
```

Relay at Dusk 出现在推荐区，也出现在下方的曲库。两处都读取 `TRACKS`。每条记录包含一个混音的标题、艺人、氛围和封面。

```rust src/tracks.rs
pub(crate) const TRACKS: [Track; 3] = [
    Track {
        id: 1,
        slug: "relay",
        title: "Relay at Dusk",
        artist: "Signal Atlas",
        mood: Mood::Focus,
        seconds: 18,
        description: "Slow pulses from the edge of the desert.",
        art_description: "A radio telescope against a copper desert sunset",
    },
    Track {
        id: 2,
        slug: "glass",
        title: "Glass Tide",
        artist: "Low Current",
        mood: Mood::Unwind,
        seconds: 16,
        description: "Soft keys and a slow current for the end of the day.",
        art_description: "A green glass slab standing in still ocean water",
    },
    Track {
        id: 3,
        slug: "blue",
        title: "Blue Hour",
        artist: "Last Platform",
        mood: Mood::Focus,
        seconds: 20,
        description: "A steady arpeggio under the lights of an empty bridge.",
        art_description: "A blue footbridge lit by amber lamps in fog",
    },
];
```

## 裁剪封面 {#row}

给图像设置边框尺寸和 `ImageFit::Cover`。图片按原比例填满区域，超出的边缘会裁掉。在圆角父容器上设置 `clip_children`，使图片沿圆角裁剪。给推荐封面添加无障碍名称。普通卡片的图片旁已有混音标题。

```rust src/artwork.rs
pub(crate) fn cover(app: &NightSignal, track: &Track, height: f32, describe: bool) -> Node {
    let description = if describe { track.art_description } else { "" };
    view! {
        <View height={height} radius={11.0} background={TILE} clip_children>
            <Image src={app.asset(track, "jpg")} fit={ImageFit::Cover} height={height} accessible_name={description} />
        </View>
    }
}
```

## 从一条记录构建卡片 {#keys}

用混音 ID 作为卡片键。相邻卡片消失时，这张卡片仍保留原来的标识。窗口宽度达到 630 个逻辑点时，卡片排成等宽三列。窗口更窄时，每行并排显示封面和标题。

```rust src/browse.rs
fn card(app: &NightSignal, track: &Track, wide: bool) -> Node {
    let key = 300 + track.id;
    let art = if wide {
        cover(app, track, 80.0, false)
    } else {
        view! { <Image class="rounded-xl" width={49.0} height={49.0}
        src={app.asset(track, "jpg")} fit={ImageFit::Cover} /> }
    };
    let artist = format!("{} · {}", track.artist, track.mood.label());
    let arrow = (app.lesson >= Lesson::Navigation).then(|| Glyph::Open.paint(SUBTLE));
    let metadata = view! {
        <Row class="items-center gap-1" flex={if wide { 0.0 } else { 1.0 }}>
            <View class="flex-1" gap={3.0}>
                <Text class="font-bold" text={track.title} font_size={15.0} color={PAPER} />
                <Text class="text-xs" text={artist} color={SUBTLE} />
            </View>
            {arrow}
        </Row>
    };
    let direction = if wide {
        Direction::Column
    } else {
        Direction::Row
    };
    let align = if wide { Align::Stretch } else { Align::Center };
    if app.lesson >= Lesson::Navigation {
        view! {
            <Pressable class="p-2 gap-2 justify-center ripple" key={key} action={DETAIL}
                action_item={track.id} accessible_name={format!("Open {}", track.title)}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </Pressable>
        }
    } else {
        view! {
            <View class="p-2 gap-2" key={key} semantic={Semantic::ListItem}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </View>
        }
    }
}
```

在 `TRACKS` 中调换 Glass Tide 和 Blue Hour 的顺序。重新运行，确认两种布局中标题和封面依然对应。[布局与样式](/zh-hans/guides/styling/)
