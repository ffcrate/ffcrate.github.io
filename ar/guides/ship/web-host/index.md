# صدّر الشاشة الأولى إلى HTML

ارسم مشهد Rust نفسه بصيغة HTML وقارنه بالنسخة التفاعلية في المتصفح.

[التحقق من صحة السفن واستعراضها العام](/ar/guides/ship/index.md)

## تصدير الرأي الأولي {#export}

```sh
cargo run --locked --offline -p ffcrate-night-signal --no-default-features --features web --bin night-signal-html -- target/night-signal-web
```

افتح `target/night-signal-web/index.html`. يتضمّن التصدير الأغلفة في `media/` ويعرض تخطيط سطح المكتب الأولي. لتجربة البحث والتشغيل، افتح مرحلة المتصفح التي تشغّل مشهد Rust في Wasm وتشغّل الصوت عبر Web Audio. [Live Night Signal](/ar/guides/start/playback/#preview)

## المشهد المشترك {#scene}

يستقبل `Dom::new` شجرة العقد نفسها التي يستقبلها المضيف الأصلي. يحتوي HTML المصدّر على العناوين والحقول ذات الأسماء والصور والأزرار. في جلسة تفاعلية يعيد المضيف تقييم المشهد عند وصول الإجراءات.

```rust src/html.rs
let scene = NightSignal::new(Lesson::Playback, "media");
let mut model = Model::default();
let view = View {
    window: 1,
    route: "/".into(),
};
model.publish_viewport(
    view.window,
    ViewportSample::new(
        Dimensions::new(Extent::new(870.0, 670.0), 1.0),
        Orientation::default(),
    ),
);
let document = Dom::new(&scene.view(&model, &view));
```

## قارن بالنسخة التفاعلية {#hydrate}

ابحث عن `glass` في المثال التفاعلي وشغّل مقطوعة. يعالج مشهد Rust عبارة البحث والتنقّل. يبدأ المتصفح الصوت استجابة للضغط.

في تطبيق DOM تفاعلي، استخدم البيانات الأولية والمسار والمفاتيح نفسها عند رسم HTML وإعادة ربطه بمنطق التطبيق. جرّب Storybook للويب لرؤية مضيف DOM بصفحات مرسومة مسبقًا وService Worker. [الصادرات الثابتة على الشبكة العالمية](/ar/guides/web/) · [Web Storybook](/playground/)
