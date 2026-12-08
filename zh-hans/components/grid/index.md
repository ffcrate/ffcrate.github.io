# Grid

将内容排成固定列宽或按比例分配列宽的网格。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/grid/) · [内建实例](/playground/embed/components/grid/)

## JSX

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, cells: Vec<Node>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>{cells}</Grid>
    }
}
```

## 示例

```rust
use ffcrate::{Node, Track, hooks::Scope, view};

fn grid(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>
            <Text text="Plan"/>
            <Text text="90 items"/>
            <Text text="Facts"/>
            <Text text="87 items"/>
        </Grid>
    }
}
```

## 方法

- `columns`(`Iterable<Track>`) —指定列的大小和数量。
- `Track::Pixels / Track::Fr`(`f32`)——以逻辑像素或剩余宽度的一小部分表示大小.
- `gap`(`f32`)——单元格与行间的差距.

### 固定和分支列

将固定宽分为线号，然后将其余的列表列入描述中。 曲线`Fr(1.0)`和`Fr(2.0)`将其余的比例分为两部分。

### 线的高度

子节点按顺序填补细胞. 原始输送器使用行中最高内容的高度. 用于分类和标题的记录，请使用表。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.grid)
