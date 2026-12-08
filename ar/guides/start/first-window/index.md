# شغّل النافذة الأولى

افتح Night Signal وتتبّع كيف يوفّر مشهد مكتوب بلغة Rust محتوى نافذة أصلية.

[استعراض البداية السريعة](/ar/guides/start/index.md)

## شغّل مثال الدرس {#run}

نفّذ الأمر من مستودع FFCrate باستخدام الإصدار المستقر من Rust. ثبّت أدوات سطر أوامر Xcode على macOS. على Windows، ثبّت سلسلة أدوات Rust الخاصة بـ MSVC وأدوات بناء C++. [تثبيت Rust](https://www.rust-lang.org/tools/install)

```sh
cargo run --locked --offline -p ffcrate-night-signal -- first-window
```

تفتح نافذة يظهر فيها Relay at Dusk بجوار صورة تلسكوب راديوي. ضيّق النافذة حتى تنتقل الصورة إلى أعلى العنوان. تحدّد الوسيطة بعد `--` المرحلة التي يشغّلها المثال.

## اربط المشهد بالنافذة {#entry}

يشغّل `Application` المضيف الأصلي مع المشهد. يحدّد `WindowSpec` حجم النافذة وعنوانها عند الفتح. عند معالجة الأحداث، يمرّر المضيف النافذة والمسار إلى `Scene::view` لرسم الواجهة.

```rust src/main.rs
fn start(lesson: Lesson, path: &str) -> Result<(), String> {
    let scene = NightSignal::new(lesson, path).poll_on_native();
    Application::new(scene)
        .task(POLL_PLAYHEAD, || {
            std::thread::sleep(Duration::from_millis(330));
            Ok(String::new())
        })
        .run(WindowSpec::new("Night Signal", "/", 870, 670))
}
```

## اضبط حجم منطقة التمرير {#tree}

في `artwork.rs` يظهر الرأس ومنطقة التمرير والمشغّل الاختياري في عمود واحد. تشغل منطقة التمرير الارتفاع المتبقي باستخدام `flex(1.0)`. عندما تكبر المكتبة، تتمرّر البطاقات داخلها ويظل المشغّل ظاهرًا أسفلها.

```rust src/artwork.rs
pub(crate) fn shell(
    lesson: Lesson,
    route: &str,
    page: Node,
    dock: Option<Node>,
    wide: bool,
) -> Node {
    let bottom = (!wide && lesson >= Lesson::Navigation)
        .then(|| crate::panel::bottom_navigation(route, lesson));
    view! {
        <View class="flex-1" theme={Theme::Dark} background={PAGE}>
            {header(lesson, route, wide)}
            <ScrollView class="flex-1" key={if route == "discover" { 10 } else { 11 }} padding_xy={(16.0, 10.0)}>
                {page}
            </ScrollView>
            <View padding_xy={(if wide { 14.0 } else { 12.0 }, 6.0)} gap={7.0}>
                {dock}
                {bottom}
            </View>
        </View>
    }
}
```

غيّر الحشوة عند حواف منطقة التمرير من `16.0` إلى `24.0` وأعد التشغيل. تبتعد البطاقة البارزة عن الحافتين بينما يظل الرأس في مكانه.

## أنشئ مشروعًا منفصلًا {#own-project}

استخدم مولّد المشاريع لإنشاء تطبيق مستقل مع Storybook يشتركان في مكتبة واجهة محلية. يمكنك متابعة الدروس في مثال Night Signal.

```sh
tools/agent/ffcrate-agent new listening-app --directory ../listening-app
cd ../listening-app
cargo run --locked --offline
```

في PowerShell، شغّل المولّد باستخدام `python tools/agent/ffcrate-agent new listening-app --directory ../listening-app`. [بنية المشروع](/ar/guides/project-structure/)
