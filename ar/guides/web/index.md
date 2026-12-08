# الصادرات الثابتة على الشبكة العالمية

ولّد HTML على الخادم أو أثناء البناء. أضف جلسة متصفح إذا احتاجت الصفحة إلى التفاعل مع الإدخال.

## اختر HTML أو DOM أو Canvas {#rendering}

| الهدف | API or host | ما يراه القارئ |
| --- | --- | --- |
| HTML من الخادم أو تصدير ثابت | `Dom::new` و`Dom::html` | HTML يحتوي على الواجهة الأولى مرسومة |
| تطبيق ويب تفاعلي | `Session` وWasm ومكيّف المتصفح | تحديثات DOM والإدخال والتنقّل في المتصفح |
| جهاز وجهاز استعراض أولي | `ffcrate-preview` ومكيّف Canvas الخاص به | مشهد تفاعلي بمساحة العرض والمنطقة الآمنة المختارتين |

يكتب تصدير Night Signal الواجهة الأولى والأغلفة إلى القرص. يربط Storybook للويب أيضًا جلسة Wasm، ويمكنه البدء بجذر فارغ في وضع SPA. [صدّر الشاشة الأولى إلى HTML](/ar/guides/ship/web-host/)

## تشغيل الشبكة Storybook {#storybook}

نفّذ الأوامر في صدفة POSIX من مستودع SDK. تبني الأوامر تصدير الإصدار الافتراضي وتقدّمه محليًا. [هدف WebAssembly في Rust](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html)

```sh
rustup target add wasm32-unknown-unknown
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

افتح مثال Navigation واكتب مسودة، ثم افتح صفحة التفاصيل واضغط على الرجوع في المتصفح. ينبغي أن تبقى المسودة. افتح مدخل SPA لترى التطبيق نفسه يبدأ بالرسم في المتصفح. إذا استخدمت إعداد بناء مخصّصًا، فاستبدل مسار الملف التنفيذي ومسار المخرجات. [مثال Navigation](http://127.0.0.1:4387/navigation/) · [مدخل SPA](http://127.0.0.1:4387/?render=spa) · [نموذج الشبكة العالمية](/ar/libraries/web/)

## Rebuild and reload during development {#live-reload}

From the SDK root, start the debug development server.

```sh
cargo run --locked --offline -p ffcrate-web-storybook -- dev 127.0.0.1:0
```

Open the address printed by the server. Port `0` picks a free port, so another worktree can run the same command concurrently. To open Storybook from another device on your network, supply the development machine's LAN address and a port, and open the printed URL on that device.

If your Rust toolchain has no bundled WebAssembly linker, set `CARGO_TARGET_WASM32_UNKNOWN_UNKNOWN_LINKER` to the absolute path of an installed `wasm-ld` before starting the server.

The server watches scene, SDK and asset sources and publishes a complete build after a successful export. The browser reloads its current URL, which starts a new Wasm session. If a build fails, the page keeps the last successful export and shows a notice while the compiler errors stay in the terminal. The development page skips service-worker registration. Use the release export to exercise offline installation.

## أبقوا أول تطابق {#hydration}

عند استخدام SSR، ولّد HTML الأولي بالمسار والمظهر وبيانات النموذج ومفاتيح العقد التي سيقرأها المتصفح عند إعادة الربط. شغّل التأثيرات الخاصة بالمتصفح بعد التثبيت. أعطِ كل طلب حالة منفصلة وأبقِ الردود الخاصة خارج ذاكرة Service Worker العامة.

## تحقق من النشر خارج الخط {#offline}

قدّم التطبيق عبر HTTPS بالمسار الأساسي المضبوط، وقدّم Wasm بنوع `application/wasm`. افتح صفحة وانتظر تولّي Service Worker إدارتها، ثم اقطع الاتصال وأعد تحميل مسار عام. أعد الاتصال وقدّم بناءً جديدًا وتحقّق من تحميل موارده. لا يتحكّم العامل إلا في عناوين ضمن نطاقه، لذا كرّر الاختبار على مسار النشر الفعلي. [نطاق Service Worker](https://web.dev/learn/pwa/service-workers#scope)

## الانتقال إلى مضيف محلي {#mobile}

استخدم Storybook الأصلي لاختبار الأذونات ولوحة المفاتيح على الشاشة وإجراءات قارئ الشاشة. تساعد معاينة الهاتف في فحص التخطيط والمناطق الآمنة. يعمل التكامل مع النظام على الجهاز أو المحاكي. [درس مضيف الهاتف](/ar/guides/ship/mobile-host/)
