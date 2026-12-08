# svelte-i18n → FFCrate (英语).

· 部分报道

1,378 GitHub星等为2026-12-04. [指标来源](https://github.com/kaisermann/svelte-i18n).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `init, addMessages, $format` | 地区、目录和地区倒置 |
| `locale.set, waitLocale, dictionary` | 上传上下文和照片 |

## 移植步骤

将您的信件词典、 地方商店和回落到 FFCrate 目录中, 并定义第一个 SSR 框架的互换格式、 货币、 日期和语言 。

### 词典登记和问题

保存命名空间密钥和倒置。 使用旧的固定装置检查数字的不同形状 。

`locale.rs`

```rust
#[cfg(feature = "i18n")]
use ffcrate::i18n::Locale;

#[cfg(feature = "i18n")]
fn format_count(preferred: &[&str], fallback: Locale, total: i64) -> String {
    let locale = Locale::choose(preferred.iter().copied(), fallback);
    locale.integer(total)
}
```

**检查修改**

用两种语言打开页面并检查数字.

### 更改本地地址和同步消息

词典准备好后更新区域。 对于 SSR , 将第一个语言和数据一起通过, 以避免在水化时更改签名 。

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

打开想要的语言的第一个HTML,并更改窗体中的语境.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

直接登录到 URL 和下载 Wasm 后检查语言。添加 RTL 测试、 复数和未知密钥 。

## FFCrate 支持的功能

对于复杂消息,首先要将ICU的原始语法与本地目录格式匹配.

[FFCrate 文档](/zh-hans/api/#ffcrate-i18n) · [主要来源](https://github.com/kaisermann/svelte-i18n)
