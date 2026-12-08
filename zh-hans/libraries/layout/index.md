# 布局与列表

用 Flex 或 Grid 排列子节点，长列表可滚动并按需渲染行。

平台 — macOS → Windows → Web.

在 `View` 上设置方向、间距和对齐。网格可用固定或比例轨道。要叠放子节点，可以用 Stack。

`FlashList` 和 `VirtualRows` 挂载视口附近的一段内容。滚动容器要有稳定的键，每行使用对应记录的键。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

打开 Layout 并比较固定和灵活的行列。 在列表中，有旋转和虚拟化。

## JSX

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

## 使用量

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
        <Column gap={8.0}>
            <Grid columns={columns} gap={6.0}>
                <Text text="Plan" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="1,200 items" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Rebuild grid"/>
        </Column>
    }
}
```

## Rust API

### 容器

- [`Node::row`](/api/rust/ffcrate/struct.Node.html#method.row) - 水平定位女儿节点.
- [`Node::column`](/api/rust/ffcrate/struct.Node.html#method.column) - 垂直定位女儿节点.
- [`Node::grid`](/api/rust/ffcrate/struct.Node.html#method.grid) 创建带有固定和共享的音轨的网格.
- [`Node::stack`](/api/rust/ffcrate/struct.Node.html#method.stack) - 设定孩子元素的顺序 。

### 旋转和列表

- [`Node::scroll_view`](/api/rust/ffcrate/struct.Node.html#method.scroll_view) 将女儿树卷入有限区域.
- [`Node::flash_list`](/api/rust/ffcrate/struct.Node.html#method.flash_list) 虚拟化 Flash 项目字符串 。
- [`Node::virtual_rows`](/api/rust/ffcrate/struct.Node.html#method.virtual_rows) 虚拟化它自己的节点,具有给定的字符串高度.
- [`StickySidebar`](/api/rust/ffcrate/struct.StickySidebar.html)在其容器的可见部分中持有一个长的面板.

### 类型

- [`Track`](/api/rust/ffcrate/enum.Track.html) 在逻辑像素或自由空间的分数中指定音轨。
- [`Align`](/api/rust/ffcrate/enum.Align.html) - 选择横轴对齐.
- [`FlashItem`](/api/rust/ffcrate/struct.FlashItem.html)存储该行的ID,文本和额外的签名.

## 限制

- 将密钥放在旋转的节点上，并限制其高度. 为自己的虚拟线条，选择的高度必须与其配置相匹配。
