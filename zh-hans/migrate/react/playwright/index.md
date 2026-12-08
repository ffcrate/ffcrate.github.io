# Playwright – FFCrate (英语).

工具 − 需要一个适配器

101,704 GitHub星等为2026-12-04. [指标来源](https://github.com/microsoft/playwright).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `getByRole, click, expect` | 节点语义、角色和事件 |
| `test fixtures, page.goto, context.setOffline` | 已出版的网络艺术和 Testkit |

## 移植步骤

将浏览器测试留在网络文物的边缘。 将定位器更改为 FFCrate 角色/ 签名, 并重复水合前/ 后测试。 对于本地场景, 请使用 FFCrate Testkit 并运行在设备上 。

### 水化后的地点和事件

将 Playwright 保留在 dev. 稳定的角色和可用名称会更容易在更改树后重复测试.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**检查修改**

按角色和名称查找按钮,并确认文本的更改.

[示例参考](/zh-hans/components/button/)

### 安保部门改革、后线和离线

为浏览器主机保存 E2E, 本地脚本运行 Testkit. 在下载 Wasm 之前和第一个事件之后比较 HTML.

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

打开直接路径,在正则和安装的离线应用程序中点击返回.

[示例参考](/zh-hans/libraries/web/)

## 验证结果

在不同的引擎上运行直接链接,后置,SSR,离线,键盘和截图.

## FFCrate 支持的功能

Playwright 作为开发工具是合适的,应用程序包并不依赖于它.

[FFCrate 文档](/zh-hans/guides/web/) · [主要来源](https://playwright.dev/docs/intro)
