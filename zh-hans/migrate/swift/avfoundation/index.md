# AVFoundation — FFCrate (英语:FRDOC0X) (英语).

SDK 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `AVPlayer, AVPlayerLayer, AVPlayerItem` | `ffcrate-video, inline Player, Source` |
| `AVCaptureSession, AVCaptureDeviceInput` | 特殊格式的相机、 相机和适配器 |

## 移植步骤

单独的 AVCapsession, AVPlayer 和媒体编辑。 对于相机和播放, 请使用 ffcrate-media /video/ audio。 对于复杂的过滤器和导出, 请离开 AVFoundation 桥 。

### AVPlayer 和 层

移动玩家的源控和状态,根据主机的能力选择字幕/媒体会话.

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

进入全屏并回到内线,检查位置.

### 相机、捕捉会话和格式

使可见屏幕的启动/停止部分。 单独检查帧格式和获取输出权限 。

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**检查修改**

在相机事件前关闭屏幕,确认会话发布.

## 验证结果

请检查date=中的日期值 (帮助) 视频/音频会话,相机关闭,中断和提供所需音轨和编码器.

## FFCrate 支持的功能

时间线编辑器,长出口和员工的全程访问取决于适配器.

[FFCrate 文档](/zh-hans/api/#ffcrate-media) · [主要来源](https://developer.apple.com/av-foundation/)
