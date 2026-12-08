# SnapKit ⁇ FFCrate

المكتبة؛ التغطية الجزئية

20,345 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/SnapKit/SnapKit)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `makeConstraints, edges, priority` | الرؤية، الشبكة، الرصيف، الأبعاد |
| `updateConstraints, remakeConstraints` | ضربة من الحجم، مروحة من الفيو |

## انقل الوظيفة

Constraints and updateConstraints to size resolution, indentation and space allocation in View. Save different layouts for compact and wide mode.

### القيود والإقامة

أولاً، التعبير عن المحور الرئيسي والحوادث، وإلغاء القيود المشتركة المعقدة التي يفرضها الفريق على الحاويات المحورة.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Compare the narrow and wide versions of the screen.

[مرجع المثال](/ar/libraries/layout/)

### القيود الدينامية واستعادة القدرة على العمل

ابدلوا التصميم إلى الطلقة المتفق عليها للنافذة، وإذا كان الجيولوجيا محاكاة، فحددوا وقت الانتقال بشكل منفصل.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**التحقّق من التغييرات**

اقلب الجهاز وتحقق من نقطة الانطلاق الجديدة

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من النص الكبير، وخبرات مختلفة، والانتقال بين التوجهات والحدود الرئيسية.

## ما يدعمه FFCrate

وفيما يتعلق بالقيود التعسفية بين فروع الأشجار، سيلزم إجراء حسابات بُعدية صريحة أو تكييف لتمثيل السكان الأصليين.

[توثيق FFCrate](/ar/libraries/layout/) · [المصدر الرئيسي](https://snapkit.github.io/SnapKit/)
