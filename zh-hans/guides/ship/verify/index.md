# 测试搜索、导航和播放

先用 Testkit 运行场景，然后在应用中检查声音和键盘输入。

[核查和船舶概览](/zh-hans/guides/ship/index.md)

## 运行行为测试 {#run}

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

测试按艺人搜索、收藏混音，并确认返回时保留搜索词。手机尺寸的测试检查播放器仍可操作。播放测试在切换曲目后故意送达一条旧状态，确认选中的仍是新曲目。

```rust tests/listening_flow.rs
#[test]
fn keeps_the_query_on_back_and_saves_the_correct_mix() {
    let mut app = host(Lesson::Playback, 850.0, 680.0);
    search(&mut app, "glass");
    press(&mut app, "Open Glass Tide");
    press(&mut app, "Save mix");
    press(&mut app, "Go back");
    let field = app
        .find(AccessibleRole::TextField, "Search tracks")
        .unwrap();
    assert_eq!(field.value, "glass");
    press(&mut app, "Saved");
    assert!(app.find(AccessibleRole::Button, "Open Glass Tide").is_ok());
    assert!(app.find(AccessibleRole::Button, "Open Blue Hour").is_err());
}
```

## 使用键盘 {#keyboard}

在完成的应用中，用 Tab 和 Enter 进入 `Search tracks`，筛选列表、打开混音并收藏。选择 `Back`，确认搜索词保留，且下一个焦点位置可见。从 `Saved` 按 Tab 移到播放器按钮。[试卷](/zh-hans/api/#ffcrate-testkit) · [WCAG 键盘操作指南](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

## 在目标设备上试听 {#audio}

在桌面应用或浏览器预览中播放 Relay at Dusk。确认有声音且时间在增加。暂停并确认声音停止，再切到下一个混音。这一过程同时测试场景、设备解码器和音频输出。[DevTools](/zh-hans/libraries/devtools/)
