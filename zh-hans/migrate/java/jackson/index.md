# 杰克逊 — FFCrate

库 需要适配器

2,378 GitHub ^ Jackson 核心星等为2026-12-04. [指标来源](https://github.com/FasterXML/jackson-core) 星等为2026-12-04.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ObjectMapper, @JsonProperty, @JsonTypeInfo` | Rust 结构/enum和编码c |
| `@JsonIgnoreProperties, @JsonCreator, defaults` | 可检查 |

## 移植步骤

删除 Java 对象的序列规则和每个协议字段的名称。 通过合同测试来保证 DTO 的外部表达, 并只传输脚本所需的代码 。

### DTO, 字段和多态性

传输模型时保存线条名称和歧视者值。 生成的集合动作会导致显切分支 。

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

跑开每一种历史类型的对象.

### 默认和版本兼容性

确定对未知、缺失和无效字段的处理方式。当机体的含义发生变化时,将一个版本指定给电路。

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

读取旧的虚构和不支持的版本.

## 验证结果

比较相同的JSONs的枣,无果,未知的田野,enum和巢集.

## FFCrate 支持的功能

服务器杰克逊可以被留下之前的API. 对于Rust,明确选择序列化方法及其在构建图中的位置.

[FFCrate 文档](/zh-hans/guides/project-structure/) · [主要来源](https://github.com/FasterXML/jackson-core)
