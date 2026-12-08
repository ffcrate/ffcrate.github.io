# Vue – FFCrate (英语:FDOC0X).

将 Vue 组件的模板、计算属性和侦听器迁移到场景及其订阅。

## Migration examples

- [Render a filtered list](/zh-hans/migrate/vue/filtered-list/index.md)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `SFC, defineProps, v-if, v-for, slot` | Rust 函数, 视图!, Node::children |
| `ref(), reactive(), computed()` | `use_state, use_derived, use_memo` |
| `watch, watchEffect, onMounted` | use_effect,处理器 |
| `v-model, defineEmits` | `Field, Change, State::set` |
| `provide/inject, Pinia` | 上下文<T>, 服务, 外部存储 |
| `Vue Router, RouterView, route.params` | `file_routes!, render_layouts, recognize` |
| `Transition, Teleport, template refs` | `Transition, Portal, ElementRef` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 模板、道具和插槽

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```vue
<script setup lang="ts">
defineProps<{ title: string; urgent: boolean }>();
</script>
<template>
  <div style="display: flex; align-items: center; gap: 8px">
    <span>{{ title }}</span>
    <span v-if="urgent">Urgent</span>
  </div>
</template>
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**检查修改**

Toggle the flag and keep the enclosing row identity unchanged.

### 参考、反应和计算

以显式值拆解代理对象。 衍生物由所观测到的输入进行重新计算, 用于记忆, 通过比较的依赖性 。

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**检查修改**

将查询和外部列表分别更改,以检查结果的相关性.

[示例参考](/zh-hans/libraries/hooks/#api)

### 观察员和生命周期

将同步所需的观察和事件改变模型分开。 明确指定依赖和清理。 Vue 冲转时间将转移到主机的相应承诺边界 。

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

两次切换登录, 并确保撤销先前的订阅.

[示例参考](/zh-hans/libraries/hooks/#api)

### 双边投入和投入

从状态设置一个值,并将更改写入同一来源,用动作ID或打字处理器输入来表达孩子的公开事件.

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

Type text,从模型中更新值,检查重置和错误.

### 现状领域和执行情况

对于被动视图,请使用上下文或快照订阅。在输入区域执行服务,并在渲染和发送时保持相同的边界。

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**检查修改**

打开两个巢穴区域,比较哪个重要.

[示例参考](/zh-hans/libraries/hooks/#api)

### 路由器视图和参数

在传输前删除名称和动态片段。 守护和同步下载传输作为过渡, 每一个都具有自己的可核查状态 。

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**检查修改**

检查直接登录,无效的ID,返回和重定向.

### 过渡、远程传送和DOM 参考

指定外观的层和过渡。 一个节点的传输需要一个 GlobalId 匹配, 焦点被导向 Element Ref 。

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**检查修改**

通过Teleport等效打开窗体并检查焦点和草稿.

[示例参考](/zh-hans/libraries/layers/)

55,275 GitHub星等为2026-12-04. [指标来源](https://github.com/vuejs/core).

## 与 FFCrate 的比较

### 模式和现状

#### `Vue`

SFC Vue收集模板,脚本和组件样式. Reactive链接参与计算和订阅.

[项目文档](https://vuejs.org/guide/scaling-up/sfc.html)

#### FFCrate

FFCrate在Rust函数中收集标记和事件,可以使用钩子或带有打字输入的清晰场景来表示桌面和Web.

[FFCrate 文档](/zh-hans/libraries/hooks/)

### 主题和布局

#### `Vue`

Vue在SFC内部使用属性,类,和范围CSS.

[项目文档](https://vuejs.org/guide/essentials/class-and-style.html)

#### FFCrate

语义角色和可核查的FFCrate Rust类设置了共同的调色板和布局,原版和浏览器主机读取了相同的项目符号.

[FFCrate 文档](/zh-hans/guides/styling/)

## 记录原有行为

选择一个带有 v 模型、 插槽、 计算和监视器的组件。 删除调用顺序, 检查监视器执行 I/ O 的所在 。

## 移植视图

将 SFC 标记替换为视图 ! 或 节点 。 槽成为命名参数或节点, v- 模组成为事件和模型值, 计算成为 Rust 函数或 use_memo 。

## 数据与宿主

在模型中安全地拥有财宝,将订阅的use_effect以清理方式移动,将范围化的CSS替换为主题和明确样式,将Vue路由器和Pinia通过合同分开.

## 比较两个版本

检查重新挂载,销毁订阅,通过IME编辑,路由守护,并直接前往嵌入的URL.

[项目文档](https://vuejs.org/guide/introduction.html)

## 库与工具

- [轴线](/zh-hans/migrate/vue/axios/index.md)
- [维特](/zh-hans/migrate/vue/vite/index.md)
- [纳克斯特和硝基](/zh-hans/migrate/vue/nuxt/index.md)
- [TanStack 查询](/zh-hans/migrate/vue/tanstack-query/index.md)
- [检查](/zh-hans/migrate/vue/vuetify/index.md)
- [GSAP](/zh-hans/migrate/vue/gsap/index.md)
- [种子标签表](/zh-hans/migrate/vue/tanstack-table/index.md)
- [VueUse](/zh-hans/migrate/vue/vueuse/index.md)
- [维特](/zh-hans/migrate/vue/vitest/index.md)
- [皮尼亚](/zh-hans/migrate/vue/pinia/index.md)
- [PrimeVue](/zh-hans/migrate/vue/primevue/index.md)
- [VeeValidate](/zh-hans/migrate/vue/vee-validate/index.md)
- [TanStack 虚拟](/zh-hans/migrate/vue/tanstack-virtual/index.md)
- [Vue 路由器](/zh-hans/migrate/vue/vue-router/index.md)
- [第118号](/zh-hans/migrate/vue/vue-i18n/index.md)
