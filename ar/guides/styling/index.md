# الإطارات والمواضيع

اضبط المسافات والألوان بأصناف تنسيق يتحقّق منها المترجم. مرّر القياسات وحالة التحديد عبر خصائص Rust.

## تتبّع مثال العدّاد {#counter}

يستقبل العدّاد العدد ومعرّف الإجراء. استخدم الأصناف للمسافات وألوان المظهر. ضع النص المنسّق ومعرّف الإجراء بين أقواس معقوفة لتمريرهما من Rust. [جرّب العدّاد](/playground/counter/)

```rust counter.rs
use ffcrate::{Node, view};

fn counter_view(count: u32, increment: u64) -> Node {
    let label = format!("Count {count}");
    view! {
        <View class="p-6 gap-4 bg-canvas">
            <Text class="text-2xl text-primary">{label}</Text>
            <Pressable class="p-3 bg-accent rounded-lg" action={increment}>
                <Text class="text-on-accent">Increment</Text>
            </Pressable>
        </View>
    }
}
```

Put plain text between `Text` أو `Heading` tags. Insert a value with `<Text>{label}</Text>`. Use a quoted Rust string in braces for characters such as emoji or the typographic ellipsis.

Inside a `View`, insert an optional node with `{child}` or a list or iterator with `{rows}`الاستخدام `{if error { <Text>Try again</Text> }}` for a conditional child. Interactive tags use their `action` as the key when you omit `key`. Give each control its own key when several controls share an action. If a class and a prop set the same property, the explicit prop wins.

الاستخدام `sm:` و `md:` for viewport thresholds. Mark a parent with `@container` and use `@sm:` on its children for a width threshold inside the parent. See the [Tailwind utility map](/ar/migrate/react-native/tailwind-classes/) for supported classes and host differences.

## ترتيب صف أو عمود {#layout}

يعرض Night Signal البطاقات في ثلاثة أعمدة متساوية في النافذة العريضة. على الهاتف يُعرض الغلاف والعنوان في صف. اضبط الفجوة في الحاوية لتوحيد التباعد بين العناصر. [درس الفنون والتصميم](/ar/guides/start/components/)

```rust src/browse.rs
fn card(app: &NightSignal, track: &Track, wide: bool) -> Node {
    let key = 300 + track.id;
    let art = if wide {
        cover(app, track, 80.0, false)
    } else {
        view! { <Image class="rounded-xl" width={49.0} height={49.0}
        src={app.asset(track, "jpg")} fit={ImageFit::Cover} /> }
    };
    let artist = format!("{} · {}", track.artist, track.mood.label());
    let arrow = (app.lesson >= Lesson::Navigation).then(|| Glyph::Open.paint(SUBTLE));
    let metadata = view! {
        <Row class="items-center gap-1" flex={if wide { 0.0 } else { 1.0 }}>
            <View class="flex-1" gap={3.0}>
                <Text class="font-bold" text={track.title} font_size={15.0} color={PAPER} />
                <Text class="text-xs" text={artist} color={SUBTLE} />
            </View>
            {arrow}
        </Row>
    };
    let direction = if wide {
        Direction::Column
    } else {
        Direction::Row
    };
    let align = if wide { Align::Stretch } else { Align::Center };
    if app.lesson >= Lesson::Navigation {
        view! {
            <Pressable class="p-2 gap-2 justify-center ripple" key={key} action={DETAIL}
                action_item={track.id} accessible_name={format!("Open {}", track.title)}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </Pressable>
        }
    } else {
        view! {
            <View class="p-2 gap-2" key={key} semantic={Semantic::ListItem}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </View>
        }
    }
}
```

اضبط الاتجاه والمحاذاة عرضيًا والالتفاف والحجم الأساسي على `View` بالخصائص أو الأصناف. إذا تغيّر التخطيط عند عرض معيّن، فاقرأ مساحة العرض عند اتخاذ هذا القرار. [اليقظة والتصميم](/ar/libraries/layout/) · [خطاف فيوبورت](/ar/libraries/hooks/#hook-window) · [محاور CSS Flexbox](https://www.w3.org/TR/css-flexbox-1/#box-model)

## يعطي الألوان دوراً {#theme}

استخدم `ColorRole` عندما يتغيّر اللون وفق المظهر. أعطِ اللوحة وخلفية الصفحة دورين منفصلين، واستخدم لون النص الخافت لحالة ثانوية. ثبّت لون سلسلة الرسم البياني إذا أردته ثابتًا في المظهرين. [المواضيع](/ar/libraries/theme/) · [Palette](/ar/components/palette/)

## تطبيق البديل {#variants}

اختر من النموذج تنسيق العنصر المحدّد أو المعطّل. يغيّر Night Signal لون زر المزاج النشط ويعلن حالة تحديده للتقنيات المساعدة. إذا أخطأ المستخدم في حقل، فاعرض رسالة إلى جانب العلامة المرئية. [المواد الصحفية العرفية](/ar/guides/start/actions/)

## اختبار عند الحدود {#check}

جرّب عنوانًا أطول في نافذة ضيّقة. افحص التفاف النص ووضوح التركيز وسهولة لمس الأزرار في المظهرين. غيّر نهاية الانتقال أثناء الحركة، وكرّر الاختبار مع تفعيل تقليل الحركة. [التقدير](/ar/libraries/animation/)
