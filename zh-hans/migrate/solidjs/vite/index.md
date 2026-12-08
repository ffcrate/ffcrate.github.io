# 维特 – FFCrate

工具 − 需要一个适配器

84,356 GitHub星等为2026-12-04. [指标来源](https://github.com/vitejs/vite).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `import.meta.env, dev server, HMR` | Rust / Wasm 构建, dev 站点,主机配置 |
| `base, publicDir, dist` | FFCrate 输出和静态资源跟踪 |

## 移植步骤

保存 URL 基础,别名,变量和资产策略。 对于 Rust / Wasm , 请从 FFCrate 导出脚本开始, 将现有的 Vite 留给 JS 部分, 直至其输出 。

### 构建客户端、 env 和代理

将代理,公共变量和Web入口分别移动. Rust / Wasm 和本地dev模式有自己的更新步骤.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**检查修改**

运行一个本地路线,其相对的 API 和 expercent 来源.

[示例参考](/zh-hans/libraries/web/)

### 资产、基地和释放

检查站点根部和缓存政策,将公共资产投放出口或明确传递给收藏家.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**检查修改**

打开一个深层URL,更新页面,并比较字体和图片的加载.

[示例参考](/zh-hans/libraries/pack/)

## 验证结果

检查没有 Vite 的构建、 资源 URL 、 源 SSR 替换, 并禁用 dev- only env 密钥 。

## FFCrate 支持的功能

Vite和JS HMR的插头只在自己的树上工作.

[FFCrate 文档](/zh-hans/guides/web/) · [主要来源](https://vite.dev/guide/)
