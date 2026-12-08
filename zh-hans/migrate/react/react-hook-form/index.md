# 反应钩形 → FFCrate

· 部分报道

44,933 GitHub星等为2026-12-04. [指标来源](https://github.com/react-hook-form/react-hook-form).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `register, Controller, defaultValues` | Field, ActionKind:::Change, 形式模型 |
| `resolver, formState.errors, handleSubmit` | Rust - 检查和返回字段错误 |
| `useFieldArray, setFocus` | 稳定键行, 元素参考 |

## 移植步骤

匹配字段/ 输入和窗体状态。 移动脏/ 触摸、 同步和同步错误, 并为列表指定字符串 ID 密钥 。

### 登记和管理领域

Pass the same save callback. Both fields accept a positive decimal integer and enable Save only when the value is valid.

```tsx
import { useForm } from "react-hook-form";

export function Quantity({ save }: { save: (value: number) => void }) {
  const form = useForm<{ draft: string }>({ mode: "onChange", defaultValues: { draft: "" } });
  const valid = (draft: string) => /^\+?\d+$/.test(draft) && +draft > 0 && +draft <= 4_294_967_295;
  return <>
    <label>Quantity <input {...form.register("draft", { validate: valid })} /></label>
    <button disabled={!form.formState.isValid} onClick={form.handleSubmit(values => save(+values.draft))}>
      Save
    </button>
  </>;
}
```

`quantity_submit.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};
#[component]
fn quantity_form(cx: &mut Scope<'_>, save: impl Fn(u32)) -> Node {
    let draft = use_state(String::new);
    let edit = on(ActionKind::Change, |e| draft.set(e, e.action.value.clone()));
    let value = draft.get().parse::<u32>().ok().filter(|value| *value > 0);
    let submit = on_press(|_| value.into_iter().for_each(save));
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft.get()}/>
            <Button action={submit} label="Save" enabled={value.is_some()}/>
        </View>
    }
}
```

**检查修改**

Enter 0, invalid text, then 3. Check that Save is only enabled for 3 and calls save once.

### 规则、解决者和错误

解析同步错误, 远程验证和提交反应。 当同步时, 请检查草稿版本 。

`form.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let sent = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let save = on_press(|e| sent.set(e, draft.get().clone()));
    view! {
        <Form gap={9.0}>
            <Field key={edit} action={edit} label="Comment" value={draft.get().as_str()}/>
            <Button key={save} action={save} label="sending" enabled={!draft.get().trim().is_empty()}/>
            <Text text={format!("Submitted: {}", sent.get())}/>
        </Form>
    }
}
```

**检查修改**

连续运行两次检查。 过时的答案不应标记新值 。

[示例参考](/zh-hans/components/form/)

### 字段阵列和焦点

选择与其位置不同的线条。 将它的值和错误与密钥一起存储, 在构建后应用焦点 。

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**检查修改**

删除第一行并检查后续错误和焦点.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

发送空值, 删除数组的中行, 并检查过时的 Aync 验证响应 。

## FFCrate 支持的功能

控制与语义已经准备好,电路引擎,嵌套场和自动错误映射需要自己的代码.

[FFCrate 文档](/zh-hans/components/form/) · [主要来源](https://react-hook-form.com/)
