# VeeValidate → FFCrate 变压器

· 部分报道

11,255 GitHub星等为2026-12-04. [指标来源](https://github.com/logaretm/vee-validate).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `useField, defineField, validateOnBlur` | 脏/触摸的现场和状态 |
| `useForm, handleSubmit, useFieldArray` | Rust 窗体模型、 稳定键、 错误 |

## 移植步骤

匹配 Field 和 Field 箭头, 并带有稳定的密钥、 路径错误和主值。 请选择脏/ 触摸过的模型并发送处理器 。

### 字段值、模糊度和验证度

将文本和产生的类型分开。如果模糊,请记录检查规则。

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

输入错误的值,并检查焦点改变前后的反应.

### 计划、结果和清单

将服务器错误链接到字段ID, 包括重复出现的组。 在提交前进行本地检查 。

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

删除数组元素, 并确保错误与正确的记录保持一致.

[示例参考](/zh-hans/components/form/)

## 验证结果

删除数组的中间元素,并确保名称、错误和焦点属于正确的字段。

## FFCrate 支持的功能

检查电路和同步响应由应用模型进行.

[FFCrate 文档](/zh-hans/components/form/) · [主要来源](https://vee-validate.logaretm.com/)
