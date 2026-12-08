# FFCrate (千兆赫) 电磁学(千兆赫)

· 部分报道

8,339 吉特Hub恒星,位于2026-12-04. [指标来源](https://github.com/ngrx/platform) (中文(简体) ).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `createReducer, createSelector, store.dispatch` | 输入信件、 减少和记忆 |
| `createEffect, EntityAdapter, ofType` | 命令、查询和索引的相关性 |

## 移植步骤

强调动作 → 减少器 → 选择器和效果副作用 。 保存动作重播, 传输订阅到可计算图像, 将 IO 执行放在服务后面 。

### 存储、 动作和选择

重新安排过渡和正常化,让选择者保持干净,只回忆那些昂贵的.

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

运行输入动作的记录并比较结果.

### 影响、实体和错误处理

将 IO 附加到特定事件和ID 中。 保留收藏密钥和网络操作错误, 并将其作为模型的一个单独的分支 。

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

请检查取消之前的下载和没有重复的收藏.

## 验证结果

重放动作日志,取消效果,并更新一个嵌入式瞄准镜.

## FFCrate 支持的功能

NgRx 代码生成,集成效果,以及存储的devtool是不可携带的. DevTools FFCrate用于舞台状态.

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://ngrx.io/guide/store)
