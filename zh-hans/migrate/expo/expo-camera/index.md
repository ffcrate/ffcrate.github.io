# 展览相机 FFCrate

· 部分报道

4,957,664 npm ^ Expo-camera下载2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-camera).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `CameraView, useCameraPermissions` | Camera::open, 表面键 |
| `onBarcodeScanned, takePictureAsync` | Camera::scan 和 media::camera 双双双双 |

## 移植步骤

将相机路由移动到单独的场景,并带有分辨率,内置预览,附加/调试状态以及扫描订阅. 分离照片,记录和处理帧作为独立特性.

### 相机、分辨率和内置窗口

指定一个永久的 ID 到表面的一例。 处理分辨率和相机的存在分开, 离开时关闭资源 。

**Исходная интеграция**

```tsx
import { CameraView, useCameraPermissions } from "expo-camera";
import { Button } from "react-native";

export function Scanner({ scan }: { scan: (data: string) => void }) {
  const [permission, ask] = useCameraPermissions();
  if (!permission?.granted) return <Button title="Enable camera" onPress={ask} />;
  return <CameraView facing="back" barcodeScannerSettings={{ barcodeTypes: ["qr"] }}
    onBarcodeScanned={event => scan(event.data)} />;
}
```

**API FFCrate для переноса**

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

打开相机,离开场景,确保资源自由.

### 条码、照片和处理

对于扫描仪,请选择支持的BarcodeFormat. 照片和扫描返回不同的有效载荷,你可以用动作ID来稀释它们.

**检查修改**

识别一个QR,并确认重击不会触发两次动作.

## 验证结果

拒绝许可,重新创建窗口,转动设备并检查每个需要的条码.

## FFCrate 支持的功能

记录模式和相机的选择取决于OS,设备版本和可用的接口.

[FFCrate 文档](/zh-hans/api/#ffcrate-media) · [主要来源](https://docs.expo.dev/versions/latest/sdk/camera/)
