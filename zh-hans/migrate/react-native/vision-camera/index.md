# 展望卡梅拉 FFCrate

· 部分报道

2026-12-04. [指标来源](https://github.com/margelo/react-native-vision-camera)时为9,676颗GitHub星.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Camera, useCameraDevice, useCameraPermission` | `Camera, Facing, Request/Reply` |
| `CodeScanner, FrameProcessor, isActive` | Camera::Scan 或原生框架适配器 |

## 移植步骤

比较相机、内置表面、分辨率和扫描格式。从相机开始,然后取框,在适当的本地路径中传送分析数据。

### 预览、 面部和权限

稳定相机密钥, 并仅在正解析度后打开它。 离开页面时关闭它 。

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

撤销权限,更改相机,并重复输入.

### 扫描器和框架处理器

将扫描转换为支持的格式。 将一个带有框架预算的本地合同应用到自己的帧处理器中 。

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

检查一个模糊和正确的标签,关闭后没有事件.

## 验证结果

检查方向变化,拒绝许可,支持条码,相机发布和同步滚动.

## FFCrate 支持的功能

编码器,条码格式和器件设置的一套依赖于主机. VisualCamera Frame Processor 插件和 ML 添加器是分开传输的.

[FFCrate 文档](/zh-hans/api/#ffcrate-media) · [主要来源](https://visioncamera.margelo.com/docs)
