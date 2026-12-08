# gx-翻译 → FFCrate

· 部分报道

4,660 GitHub 星等为2026-12-04. [指标来源](https://github.com/ngx-translate/core) 星等为1等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `TranslateService, TranslateLoader` | 语言和目录 |
| `translate pipe, onLangChange, instant` | 上下文 < locale > 和所观察到的图像 |

## 移植步骤

将密钥,语言回落和替换到 FFCrate 目录中。 切换语言到应用程序状态 。

### JSON 目录和倒置

将密钥放入目录中, 并保存回落规则。 对于可下载语言, 在获取目录后更改活动快照 。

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

检查缺失的密钥和不支持的标记 。

### 管道和语言切换

将管道替换为上下文的格式化函数。修改语言更新相关的快照和字段签名。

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

用活动窗体切换语言并检查草稿.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查打开对话框时的语言变化、 缺少密钥和 RTL 方向 。

## FFCrate 支持的功能

作为适配器合同的缺失翻译转移的下载者和处理者.

[FFCrate 文档](/zh-hans/api/#ffcrate-i18n) · [主要来源](https://ngx-translate.org/)
