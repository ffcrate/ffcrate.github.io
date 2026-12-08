# AndroidX 介质3 → FFCrate

· 部分报道

3,104 GitHub 星等为2026-12-04. [指标来源](https://github.com/androidx/media).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ExoPlayer, PlayerView, MediaItem` | `ffcrate-video, inline Player, Source` |
| `MediaSessionService, TrackSelection, PiP` | MediaMetadata, 字幕_ 语言和 PiP |

## 移植步骤

Dilute Player, Exoplayer 数据源和MediaSession。 移动表面、 播放状态和外部 ffcrate-video 命令, 并离开 Media3 主机用于 DRM 和特殊源 。

### Exoplayer 和 表面

玩家的一例按键被链到一个表面. Dilute Play When Ready, 网络准备和错误.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**检查修改**

先播放,然后关闭并重复开机.

### 媒体会议、字幕和PiP

检查主机系统会话的可用性。 如果脚本使用, 请将缓存和跟踪选择分开 。

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**检查修改**

检查锁屏,跟踪更改和从PiP返回.

## 验证结果

检查 BT/ 锁屏命令, 关闭窗口时更改音轨, 位置和播放 。

## FFCrate 支持的功能

FFCrate使用主机系统播放器. Media3数据源/DRM/离线管道需要单独集成.

[FFCrate 文档](/zh-hans/api/#ffcrate-video) · [主要来源](https://developer.android.com/media/media3)
