# GStreamer → FFCrate 高压电源

库 需要适配器

3,381 GitHub → GStreamer 镜像星等,位于2026-12-04. [指标来源](https://github.com/GStreamer/gstreamer)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `uridecodebin, appsink, video sink` | 回放或GStreamer 端口的ffcrate-video |
| `GstBus, EOS, pipeline state` | 行动、结果、结束和主办活动 |

## 移植步骤

突出源码,解码,变换和流处理的要求. 使用ffcrate-video播放,并将复杂的管道留在主机服务中.

### 管道、汇和嵌入式视频

对于正常的回放,请指定源和ID。将您的管道与帧处理放在专门的本地适配器中。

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

比较文件打开和解码器错误.

### 公共汽车、EOS和清理

翻译装入/ 播放/ error 状态和终止信号。 使用仍在运行的资源的ID处理信件 。

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**检查修改**

在EOS处理前关闭视频并打开另一个.

## 验证结果

检查位置变化、源错误、资源释放和网络恢复。

## FFCrate 支持的功能

FFCrate提供玩家的表面和操作. 通过单独的适配器连接用户解码器.

[FFCrate 文档](/zh-hans/api/#ffcrate-video) · [主要来源](https://gstreamer.freedesktop.org/documentation/)
