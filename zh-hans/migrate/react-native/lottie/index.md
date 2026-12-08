# Lottie — FFCrate (英语).

· 部分报道

32,786 GitHub ^ Lottie-web 星等为2026-12-04. [指标来源](https://github.com/airbnb/lottie-web) ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇ ⁇

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Lottie JSON, TGS, dotLottie` | `Lottie::parse, DotLottie::animation, Node::lottie_frame` |
| `markers, playSegments, dotLottie themes` | `Playback, Lottie::markers, DotLottie::animation_with_theme` |

## 移植步骤

用 `Lottie::parse` 打开 Lottie JSON 或 TGS。从 dotLottie 归档中用 `DotLottie::animation` 选择合成。启用 `lottie` 特性后，可以在场景里绘制给定帧。

### 加载合成并采样一帧

只解析一次文件，在应用中保留合成。JSON 引用资源加载器提供的文件时，用 `Lottie::parse_with_assets`。把当前帧传给视图。

`lottie_frame.rs`

```rust
use ffcrate::{
    Node,
    media::animation::{DotLottie, Error, Lottie, Palette},
    view,
};

fn open_animation(bundle: &[u8], animation: &str) -> Result<Lottie, Error> {
    DotLottie::parse(bundle)?.animation(animation)
}

fn animation_view(clip: &Lottie, frame: f64) -> Result<Node, Error> {
    let art = Node::lottie_frame(clip, frame, [144, 144], Palette::default())?
        .accessible_name("Orbit animation");
    Ok(view! { <View>{art}</View> })
}
```

**检查修改**

打开打包的合成，与源播放器比较首帧、中间帧和最后一帧。

### 保留播放位置并处理不支持的特效

用 `Playback` 管理播放区段和已过时间。对于 dotLottie 2，用 `animation_with_theme` 选择具名主题，切换主题时保留帧位置。如果 `unsupported()` 报告了应用必需的特效，请为该合成提供预渲染资源。

**检查修改**

在标记处暂停，切换主题后继续播放。确认显示的帧仍在同一区段内。

## 验证结果

在 Animation 示例中播放 Orbit，暂停并选择 Step。切换调色板，确认帧编号保持不变。将自己的合成在两个播放器中定位到同一帧进行对比。

## FFCrate 支持的功能

渲染器支持 2D 形状、渐变、遮罩、轨道遮罩、PNG 图像和导出的文字字形。高级 After Effects 特效、表达式和 dotLottie 状态机需要另行处理。发布前检查 Lottie::unsupported 并对比渲染帧。

[FFCrate 文档](/zh-hans/libraries/animation/) · [主要来源](https://lottie.github.io/lottie-spec/1.0.1/)
