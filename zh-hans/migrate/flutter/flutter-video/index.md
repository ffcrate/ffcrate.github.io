# 视频 _ 播放器 _ FFCrate

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `VideoPlayerController, VideoPlayer` | Player::open_inline 和源代码 |
| `seekTo, setLooping, dispose` | `Control, PlaybackOptions, fullscreen, close` |

## 移植步骤

移动控制器初始化和源状态、进度和错误。选择内置的 ffcrate-video 表面,并在关闭屏幕时明确暂停。

### 主计长和水面

给一个控制器一个ID,给同样的表面,在播放按钮出现前响应状态.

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

检查卡片中缺失的来源,准备和暂停.

### 搜索、循环、处置和全屏

独立设置位置和循环。 删除所有者时关闭资源, 只检查右侧主机上的 PiP 。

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

在播放时翻转屏幕,比较位置.

## 验证结果

在缓冲、更新、 PiP 和源码更改时检查搜索, 以激活回放 。

## FFCrate 支持的功能

系统解码器,HLS,和格式支持取决于主机.

[FFCrate 文档](/zh-hans/api/#ffcrate-video) · [主要来源](https://pub.dev/packages/video_player)
