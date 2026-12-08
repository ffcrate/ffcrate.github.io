# 材料UI → FFCrate

· 部分报道

99,438 GitHub 星等为2026-12-04. [指标来源](https://github.com/mui/material-ui).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Button, TextField, CircularProgress` | `Button, Field, Progress` |
| `createTheme, sx, palette` | 主题、 颜色乐、 类 |
| `MUI Dialog, Popover, Menu` | `Dialog, Popover, ContextMenu` |
| `MUI X DataGrid, getRowId, sortModel` | ffcrate-table, 线路标识, 过滤器 |

## 移植步骤

将主题符号传输到语义上的 ColorRole 和 类. Match Button/Text Field/Select/Dialog 并突出显示 DataGrid, DatePicker 或 ComboBox 单独合同中.

### 按钮、 文本字段和指标

比较大小、 变体、 标签、 禁用和错误规则。 要输入、 保存草稿/ 值并检查发送时。

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**检查修改**

仅检查Readly, request, 错误和负担得起的焦点.

### 主题提供和选项

移动符号和压倒性优先级. sx 带有 CSS 选择器表达组件选项.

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

切换两个主题,检查是否禁用和高对比度.

[示例参考](/zh-hans/libraries/theme/)

### 对话框、 菜单、 翻页和焦点

明确指定关闭和返回焦点的因果过渡。确认嵌入式菜单中层的顺序。

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**检查修改**

用键盘打开对话框,关闭逃逸并返回焦点.

[示例参考](/zh-hans/components/dialog/)

### 数据网格和线条选择

将扬声器图、排序模型和过滤器移动到状态。检查编辑单元格和真实音量的虚拟化。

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

应用时段和排序,然后编辑所选行.

[示例参考](/zh-hans/libraries/table/)

## 验证结果

检查这两个主题中的残疾、焦点、要求/错误状态、密度和本地化格式。

## FFCrate 支持的功能

组件可用于目的,变体,MUI X包,虚拟化和嵌套相互作用分别检查.

[FFCrate 文档](/zh-hans/libraries/controls/) · [主要来源](https://mui.com/material-ui/getting-started/)
