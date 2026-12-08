# AndroidX Page → FFCrate (英语).

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `PagingSource, Flow<PagingData>, LoadState` | 请求密钥、待决和结果 |
| `LazyPagingItems, itemKey, placeholders` | VirtualRows , 记录密钥, 骨架 |

## 移植步骤

将 PageSource 密钥和远程解析器从列表中分离出来。 Post page status, 错误和稳定的ID到现场, 显示下载的 FlashList 字符串 。

### 页面密钥和装入状态

保存远程密钥、 页面大小和单独的刷新/ 附加错误。 重复的页面通过条目 ID 来复制 。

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

添加一个重复的页面并重复后刻.

### 懒惰物品和锚

单独建模占位符和已注册记录。在预置更改索引时用 ID 保存锁定 。

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**检查修改**

测试在缓慢加载时预留于滚动中.

[示例参考](/zh-hans/components/virtual-rows/)

## 验证结果

重新连接后重新播放刷新, 从上一个密钥中预留, 并在失败的附加后重复 。

## FFCrate 支持的功能

虚拟化存在。 仍然应用了引导管弦乐、 问题间取消和本地数据库写入 。

[FFCrate 文档](/zh-hans/libraries/layout/) · [主要来源](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
