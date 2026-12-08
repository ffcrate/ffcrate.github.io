# Vuetify → FFCrate (英语:FDOC0X).

· 部分报道

41,048 GitHub星等为2026-12-04. [指标来源](https://github.com/vuetifyjs/vuetify).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `v-container, v-row, v-col, useDisplay` | 视图、网格、彩色调和视图 |
| `v-text-field, v-dialog, v-menu` | `Field, Dialog, Popup/Popover` |

## 移植步骤

重编码主题角色和大小,v-model to value and Action,v-data-table to ffcrate-table. 复合弹出和菜单与图层和焦点控制重新组合.

### 网格、主题和断点

跨工作空间的转换跨度和断点,将符记带入语义角色.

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

检查从一列切换到两列并更改话题.

[示例参考](/zh-hans/libraries/layout/)

### 字段、对话框和 VMenu

图层打开和字段值由状态设置。保存明显的标签, 禁用和退出 。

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

比较焦点,并点击外部关闭.

[示例参考](/zh-hans/components/dialog/)

## 验证结果

比较字段错误,键盘导航,排序,以及反应密度.

## FFCrate 支持的功能

主题生成器和材料组件行为不同,您需要每个主题的图片 。

[FFCrate 文档](/zh-hans/libraries/controls/) · [主要来源](https://vuetifyjs.com/en/)
