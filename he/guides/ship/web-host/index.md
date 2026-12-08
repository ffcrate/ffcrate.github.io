# ייצאו את המסך הראשון ל־HTML

רנדרו את אותה סצנת Rust ל־HTML והשוו את הקובץ לגרסה האינטראקטיבית בדפדפן.

[בדיקת וסקירה של הספינה](/he/guides/ship/index.md)

## ייצוא הנוף הראשוני {#export}

```sh
cargo run --locked --offline -p ffcrate-night-signal --no-default-features --features web --bin night-signal-html -- target/night-signal-web
```

פתחו את `target/night-signal-web/index.html`. הייצוא כולל את התמונות ב־`media/` ומציג את הפריסה ההתחלתית למחשב. כדי לבדוק חיפוש ונגינה, פתחו את השלב בדפדפן. הוא מריץ את סצנת Rust ב־Wasm ומשתמש ב־Web Audio. [תגית: Live Night Signal](/he/guides/start/playback/#preview)

## רונדר הסצנה המשותפת {#scene}

`Dom::new` מקבל את אותו עץ צמתים כמו המארח המקומי. ה־HTML המיוצא כבר כולל כותרות, שדות בעלי שם, תמונות וכפתורים. בהפעלה אינטראקטיבית המארח מעבד את הסצנה מחדש כשנכנסות פעולות.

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

## השוו לגרסה האינטראקטיבית {#hydrate}

בדוגמה האינטראקטיבית חפשו `glass` והפעילו מיקס. סצנת Rust מטפלת בשאילתה ובניווט, והדפדפן מתחיל לנגן בעקבות הלחיצה.

באפליקציית DOM אינטראקטיבית, השתמשו באותם נתונים התחלתיים, נתיב ומפתחות ליצירת ה־HTML ולחיבורו לקוד בדפדפן. ב־Storybook לווב אפשר לראות מארח DOM עם דפים מרונדרים מראש ו־Service Worker. [אינטרנט ויצוא סטטי](/he/guides/web/) · [Web Storybook](/playground/)
