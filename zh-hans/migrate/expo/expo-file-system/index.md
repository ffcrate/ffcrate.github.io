# Expo FileSystem → FFCrate 互联网档案馆的存檔,存档日期2013-03-02.

· 部分报道

17,230,652 npm ^ Expo-file-system下载2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-file-system) 互联网档案馆的存檔,存档日期2011-07-02.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `File, Directory, Paths` | ffcrate-files , 目录类型和舞台写 |
| `downloadFileAsync, DownloadResumable` | ffcrate-transfer, HTTP 范围, 日志 |

## 移植步骤

将 ffcrate-files 用于路径, 将 ffcrate-blob 用于片段, 将 ffcrate-transfer 用于对接。 在每一个操作器上, 将私有、 缓存、 共享和共享表导入 。

### 路径和记录文件/文件系统

将文档、缓存和临时文件分开。 保存在目标目录中, 以便原子出版在文件系统内工作 。

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**检查修改**

模拟验证错误,并确保最终文件没有更改.

### 下载、暂停和恢复

在对接前保存启动标识并检查ETag/ Range。 在构建用户界面时不要调用阻塞运输 。

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**检查修改**

在下载中间重启,并检查最终散列.

## 验证结果

检查取消,缓存验证器,SHA-256和重启后恢复,单独测试系统URI.

## FFCrate 支持的功能

网页使用浏览器模型并保存下载. 本地路径和SAF URI行为不同.

[FFCrate 文档](/zh-hans/api/#ffcrate-files) · [主要来源](https://docs.expo.dev/versions/latest/sdk/filesystem/)
