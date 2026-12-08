# 尾风 CSS → FFCrate

· 部分涂层

99,118 GitHub 星等为2026-12-04. [指标来源](https://github.com/tailwindlabs/tailwindcss).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `flex, grid, gap, p-*` | 风景和课! |
| `dark:, hover:, sm:, arbitrary values` | 颜色、UI状态、窗口度量衡的作用 |

## 移植步骤

将调色板和间隔移到语义类。 使用支持的 FFCrate 工具替换 flex/ grid 和 悬浮/ 聚焦状态。 屏幕大小选项, 将其置于布局中 。

### 水电和布局

将支持的公用设备重写为兼容的 FFCrate 类。 CSS 特定值由 View 字段代表 。

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**检查修改**

在窄容器中检查方向,间隙,包装和小尺寸.

[示例参考](/zh-hans/libraries/layout/)

### 二. 主题和方式

将主题的含义转换为角色。 断点计算从测量中, 以及从特定组件的状态下拉选择器 。

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**检查修改**

更改主题,并在一个窄宽的屏幕上重复测试.

[示例参考](/zh-hans/libraries/theme/)

## 验证结果

比较过度定义的顺序,行转移,大小为320和1440px,RTL和高对比度.

## FFCrate 支持的功能

框架不会在本地画布上拆解 Tailwind 配置和任意 CSS 。

[FFCrate 文档](/zh-hans/guides/styling/) · [主要来源](https://tailwindcss.com/docs/styling-with-utility-classes)
