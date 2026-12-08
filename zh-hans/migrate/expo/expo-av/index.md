# 博览会音频/博览会视频 FFCrate

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `useVideoPlayer, VideoView, replace` | `ffcrate-video, Player::open_inline, close` |
| `useAudioPlayer, media controls, subtitles` | `ffcrate-audio, ffcrate-video, MediaMetadata` |

## 移植步骤

稀释音频,视频和媒体会话政治. 使用ffcrate-audio来进行音响,使用ffcrate-video来进行表面,位置,字幕和命令,单独测试背景模式.

### 内置玩家并关闭

玩家需要永久的ID和正确的表面所有者,所以保持你的位置,进行全屏和后向过渡.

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

开始播放,进入全屏并返回卡片.

### 声音、媒体会议和字幕

将音频和视频传播到包中,只添加想要的功能. Media session和PiP在检查主机API后连接.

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

检查锁屏暂停,在不支持的OS上没有功能.

## 验证结果

用活动音频重新启动屏幕,检查媒体密钥,PiP,字幕,呼叫中断,以及不支持的响应.

## FFCrate 支持的功能

支持PiP,DRM,缓冲,和格式取决于主机和源.

[FFCrate 文档](/zh-hans/api/#ffcrate-video) · [主要来源](https://docs.expo.dev/versions/latest/sdk/video/)
