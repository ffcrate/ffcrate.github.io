# Expose SecureStore – FFCrate 互联网档案馆的存檔。

· 部分报道

12,116,240 npm ^ Expo-security-solde下载2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-secure-store) 互联网档案馆的存檔,存档日期2013-09-02.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `setItemAsync, requireAuthentication` | ffcrate-secrets和当地授权 |
| `keychainService, access groups, backup` | 在核准的储存设施内搬迁 |

## 移植步骤

将逻辑名称和密钥限制移动到 ffcrate-secrets 中。 对于旧条目,请组织一个可验证的迁移,其版本对 Keychain 或 Keystore 具有相同的访问权限 。

### 关键和准入政策

匹配命名空间、 密钥和主机。 请检查系统库可用性和合同重授权 。

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**检查修改**

检查无法进入的金库,生物鉴别技术取消,以及密钥移除.

### 在密钥链/ 密钥存储版本之间切换

只导出版本和状态标志。 通过应用程序中的 API 内部移动这些秘密, 并带有正确的访问或请求重入 。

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

用保存的会话检查升级, 用不可用的密钥检查拒绝 。

## 验证结果

检查重新盘点、更新、改变生物鉴别技术,不向常规储存出口秘密。

## FFCrate 支持的功能

键链组和Android别名取决于应用程序的身份,浏览器不会保证同样的安全模型.

[FFCrate 文档](/zh-hans/api/#ffcrate-secrets) · [主要来源](https://docs.expo.dev/versions/latest/sdk/securestore/)
