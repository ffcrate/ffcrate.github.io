# Qt 多媒体 FFCrate

SDK 部分覆盖率

123 GitHub 星等为2026-12-04. [指标来源](https://github.com/qt/qtmultimedia) 星等为1等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `QMediaPlayer, QVideoSink, QMediaFormat` | ffcrate-video 与玩家关系 |
| `QCamera, QMediaCaptureSession` | `Camera::open/close, media capture` |

## 移植步骤

选择 MediaPlayer, captalSession 和音频输入, 向 ffcrate-video, ffcrate-media 和 ffcrate-audio 扩展。 自定义编码器和 D- Bus 集成离开主机 。

### 视频和运输状况

切换前检查所支持的解码器。 以 ID 链接玩家状态和表面 。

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

检查未支持的格式处理和查找.

### 照相机、捕获和装置

将捕获会话的寿命与屏幕链接。 设置每个主机所需的格式和权限 。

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

撤销权限, 重新打开并停止会话 。

## 验证结果

请检查date=中的日期值 (帮助) 权限,解码器的能力,体积和表面恢复.

## FFCrate 支持的功能

在FFCrate共享运行时间中不支持访问Linux和第三方后端编码器.

[FFCrate 文档](/zh-hans/api/#ffcrate-video) · [主要来源](https://doc.qt.io/qt-6/qtmultimedia-index.html)
