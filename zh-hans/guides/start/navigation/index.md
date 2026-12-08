# 打开混音，再返回搜索结果

用导航栈保存页面状态，用混音 ID 标记已收藏的混音。

[快速启动概览](/zh-hans/guides/start/index.md)

## 试一次打开与返回 {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- navigation
```

搜索 `glass`，打开 Glass Tide 并选择 `Save`。用 `Back` 返回，确认搜索词仍在输入框中。通过手机底部的标签页或宽窗口的页眉打开 `Saved`。列表里应有 Glass Tide。

## 根据曲目记录构建路由 {#stack}

卡片发送混音 ID。场景在曲库中查找它，再将类似 `track/glass` 的路由压入栈中。`NavigationStack::render` 渲染当前页面。搜索框的作用域键来自曲库页面对应的栈条目。

```rust src/lib.rs
fn stack(model: &Model, window: u64) -> NavigationStack {
    NavigationStack::load(model, window, "night-signal", "discover")
}

fn navigate(model: &mut Model, action: &Action, stack: &mut NavigationStack) -> bool {
    match action.id {
        DETAIL => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                stack.push(model, format!("track/{}", track.slug));
            }
        }
        LIBRARY if stack.current().route() != "saved" => {
            stack.push(model, "saved");
        }
        HOME => {
            stack.pop_to_root(model);
        }
        BACK => {
            stack.pop(model);
        }
        SAVE => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                let key = saved_key(action.window, track);
                let next = if model.get(&key) == "yes" { "" } else { "yes" };
                model.set(key, next);
            }
        }
        _ => return false,
    }
    true
}
```

## 按混音 ID 收藏 {#instance}

栈条目的键标识一次页面访问。在窗口模型中，按混音 ID 保存收藏状态，再次打开页面时就能读到同一份状态。示例把收藏列表放在内存中。想在启动时恢复它，可以把混音 ID 写入文件或数据库。[导航](/zh-hans/libraries/routing/) · [储存](/zh-hans/libraries/storage-options/)

## 取消收藏 {#exercise}

从 `Saved` 打开 Glass Tide 并取消收藏。返回后，收藏列表应为空。选择 `Discover`，确认搜索框里仍是 `glass`。
