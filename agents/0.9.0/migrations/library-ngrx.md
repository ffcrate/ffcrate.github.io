# NgRx → FFCrate

Library · Partial coverage

8,339 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/ngrx/platform)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `createReducer, createSelector, store.dispatch` | Type Message, Reduce and Memotion |
| `createEffect, EntityAdapter, ofType` | command, relevance of the query and index |

## Port the feature

Emphasize Action → Reducer → Selector and effect side effects. Save action replay, transfer subscriptions to computable images, place IO execution behind the service.

### Store, actions and select

Reschedule the transitions and normalization, leave the selectors clean and memoize only the expensive ones.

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

**Check your changes**

Run the transcript of input actions and compare the result.

### Effects, Entity and Error Processing

Attach the IO to a specific event and the ID. Keep the collection key and the network operation error a separate branch of the model.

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

**Check your changes**

Check the cancellation of the previous download and the absence of duplicate collection.

## Verify the result

Replay action logs, cancel effect, and update one of the nested scopes.

## What FFCrate supports

NgRx code generation, integration effects, and store devtools are not portable. Use DevTools FFCrate for stage state.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://ngrx.io/guide/store)
