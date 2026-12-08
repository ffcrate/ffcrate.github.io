# Zod — FFCrate 导弹发射系统

库 需要适配器

44,601 GitHub星等为2026-12-04. [指标来源](https://github.com/colinhacks/zod).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `z.object, coerce, safeParse` | DTO, 从斯特尔和结果 |
| `discriminatedUnion, refine, optional` | Rust enum, 选项, 域验证 |

## 移植步骤

保存 parse/safeParse 规则、 改进和登录转换。 Express DTO 作为 Rust 类型, 将错误路径返回到特定的字段, 并保持ASync 检查与 parse 分开 。

### 方案分析和转变

明确描述线到类型转换、强制字段和限制。在窗体边界上收集与字段路径相关的错误。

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

检查空输入, 0, 文本和允许值.

### 备选办法、改进和无效

拆分歧视者和每个选项。 如果 API 需要的话, 在正常化前区分缺失值和空值 。

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**检查修改**

从旧有效载荷中获得相同的值,拒绝未知选项.

## 验证结果

使用同样有效且无效的 JSON 固定装置,包括未知的字段、结合和数字边界。

## FFCrate 支持的功能

FFCrate并不包括来自Zod的普通电路引擎或schema生成.

[FFCrate 文档](/zh-hans/components/form/) · [主要来源](https://zod.dev/)
