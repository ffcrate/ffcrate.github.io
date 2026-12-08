# 编译多平台 ^ FFCrate

UI-tulkit − 部分涂层

19,513 吉特赫布星等为2026-12-04. [指标来源](https://github.com/JetBrains/compose-multiplatform).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Composable, Row, Column, MaterialTheme` | `View, Node, ColorRole` |
| `remember, derivedStateOf, DisposableEffect` | `use_state, use_derived, use_effect` |

## 移植步骤

将可堆叠器、 修饰器、 记忆器和组成器移到方案, 单独运行可用性。 复杂的常见释放按目标主机分解 。

### 可编译、修改和主题

移动测量修饰器的布局设置和顺序。在所有主机上使用语义颜色作为应用程序符号。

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

比较 Android 和桌面上的大小和字体.

[示例参考](/zh-hans/libraries/layout/)

### 状态和副作用

将状态密钥明确化。 实际上, 当您更改依赖关系时, 释放资源 。

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**检查修改**

重制卡片,然后删除,检查清理.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

对应的制约,布局方向,动画,以及Android,iOS的生命周期模型,以及Web.

## FFCrate 支持的功能

Compose runtime,Skiko和Kotlin Induct不会自动融合到Rust的木质中.

[FFCrate 文档](/zh-hans/libraries/layout/) · [主要来源](https://www.jetbrains.com/compose-multiplatform/)
