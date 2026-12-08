# 冻结的 FFCrate

库 需要适配器

2,198 GitHub 星等为2026-12-04. [指标来源](https://github.com/rrousselGit/freezed) ⁇ ⁇ ⁇

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@freezed, union, copyWith` | `Rust struct, enum, pattern matching` |
| `fromJson, toJson, unionKey` | DTO 和 版本分析 |

## 移植步骤

将结合变体与Rust enum,值对象与struct进行比较. 定义 Clone/PartialEq和序列化方案与UI分开.

### 记录、工会和副本

错误或动作选项 enum, 平等字段 - 明确的 Rust - 类型。 CopyWith 替换想要的结构记录 。

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**检查修改**

在固定装置上检查所有旧的分支/图时.

### 序列化和兼容性

保存电线名称、 enum 值和历史可注销字段。 当您更改方案时输入导出版本 。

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

解码旧载荷,不熟悉的选项,以及缺失的值.

## 验证结果

请检查access-date=中的日期值 (帮助) 已有的JSON,未知标记,无效性,以及变种匹配测试的圆通.

## FFCrate 支持的功能

达特发电机及其JSON常规不运行在货运内部.

[FFCrate 文档](/zh-hans/guides/project-structure/) · [主要来源](https://pub.dev/packages/freezed)
