# 第118n号——FFCrate

· 部分报道

2026-12-04. [指标来源](https://github.com/intlify/vue-i18n)时为2,723颗GitHub星.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `createI18n, t, plural, fallbackLocale` | 地方、目录和多元 |
| `d(), n(), locale.value, lazy messages` | 语言和设置快照 |

## 移植步骤

导出消息密钥, 易懂值和复数/ 选择规则。 调整格式以适应 ffcrate-i18n 目录, 保存语言回落和日期格式 。

### 目录、 倒置和复数

将密钥放入可验证的目录。 比较复数表和缺失翻译的倒数 。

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

检查 0, 1, 2 和 5 以及不熟悉的本地标记 。

### 格式和动态区域

日期和编号由当前 Llocale 格式化。要更改语言,在下载后切换提供者和目录版本 。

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

使用开放的可编辑字段更改语言并检查输入.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查date=中的日期值 (帮助) bidi,阿拉伯语复数,每个地方缺少关键和可变格式.

## FFCrate 支持的功能

需要调整信件格式和懒惰语言连接。 ICU/ 插件不会自动导入 。

[FFCrate 文档](/zh-hans/api/#ffcrate-i18n) · [主要来源](https://vue-i18n.intlify.dev/guide/)
