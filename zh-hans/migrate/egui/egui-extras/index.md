# egui_extras → FFCrate 单曲

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `TableBuilder, Column::auto, striped` | ffcrate-table, RowId, 列图 |
| `install_image_loaders, RetainedImage` | ffcrate-assets, 图像和限制 |

## 移植步骤

将表格构建器和列移动到 ffcrate-table 中。设置列大小、稳定的行键、排序和数据选择政策。

### 列和行栏

比较扬声器的宽度和顺序。 以 ID 存储选择, 并检查视觉穿透保护 。

`table.rs`

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

**检查修改**

修改窗口的宽度并排序表格.

[示例参考](/zh-hans/libraries/table/)

### 下载器和资源渲染

下载从框架中删除的资产, 传输已完成的资源或回落 。

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**检查修改**

打开屏幕,显示本地图像和远程缺失的图像.

[示例参考](/zh-hans/components/image/)

## 验证结果

检查长表格的滚动,保存选择、键盘和空表格状态。

## FFCrate 支持的功能

本地SVG,TIFF和任意的图像加载器检查主机的能力.

[FFCrate 文档](/zh-hans/libraries/table/) · [主要来源](https://docs.rs/egui_extras/latest/egui_extras/)
