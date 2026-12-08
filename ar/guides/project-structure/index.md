# بنية المشروع

ابدأ بحزمة Rust واحدة. افصل الشاشات المشتركة وقواعد العمل ومداخل المنصّات عندما يصبح لكل منها استخدام مستقل.

## متى تضيف حزمة {#where-to-put-repository-boundaries}

إذا كان لديك ملف تنفيذي واحد، فضع مدخله في `src/main.rs` وكل شاشة في وحدة مثل `src/orders/`. ضع الموارد في `assets/` واختبارات التكامل في `tests/`.

عند إضافة مضيف أو أداة بمدخل مستقل، ضعها في حزمة ضمن مساحة عمل Cargo نفسها. تشترك الحزم في `Cargo.lock`. عرّف الإصدارات والمسارات المشتركة في `[workspace.dependencies]` وفعّل ميزات كل مضيف. [مساحات عمل Cargo](https://doc.rust-lang.org/cargo/reference/workspaces.html)

احتفظ بـ Storybook والأمثلة والأدوات إلى جانب واجهة API التي تستخدمها. إذا نُشر التطبيق وSDK منفصلين، فثبّت إصدار SDK في التطبيق. للتطوير على نسخة محلية، استخدم اعتمادية Cargo عبر `path`.

## Develop in parallel Git worktrees {#worktrees}

Give each worktree its own Cargo target and build directories. Cargo already shares downloaded registry and Git sources through `CARGO_HOME`. The `target` directory holds compiled objects and libraries for your workspace and its dependencies, incremental state, tests, executables and debugging symbols. On macOS, the default `unpacked` debugging format also keeps object files for the debugger. Features, platforms and profiles can produce additional copies. Sharing the compiler output directory can make a build in one worktree reuse stale code from another. [Cargo build cache](https://doc.rust-lang.org/cargo/reference/build-cache.html) · [Cargo debug information](https://doc.rust-lang.org/cargo/reference/profiles.html#split-debuginfo) · [Cargo worktree freshness issue](https://github.com/rust-lang/cargo/issues/12516)

For `ffcrate = { path = "../ffcrate" }`, resolve that sibling in each worktree. From an application checkout with a sibling SDK, run the following in a POSIX shell.

```sh
sdk=$(cd ../ffcrate && pwd -P)
mkdir -p ../feature-a
git worktree add -b feature-a ../feature-a/app
ln -s "$sdk" ../feature-a/ffcrate
cd ../feature-a/app
```

Keep the shared SDK checkout at a fixed revision during app-only work. When a branch changes the SDK, give that branch its own SDK checkout at the sibling path.

الاستخدام `cargo check` in worktrees where you only need compiler feedback. It writes metadata and builds tools needed at compile time. Build, run and link tests in the worktrees that need executables.

```sh
CARGO_PROFILE_DEV_INCREMENTAL=false cargo check --locked --offline
```

For a worktree that runs an app and needs to save disk space, set these options before the first build and keep them in the launch environment for Fast Refresh.

```sh
export CARGO_PROFILE_DEV_DEBUG=0
export CARGO_PROFILE_DEV_INCREMENTAL=false
cargo build --locked --offline
```

الاستخدام `CARGO_PROFILE_DEV_DEBUG=line-tables-only` to keep file and line information for backtraces. On macOS, `CARGO_PROFILE_DEV_SPLIT_DEBUGINFO=packed` puts that information in `.dSYM` bundles and can reduce disk use further. Leave incremental compilation enabled in worktrees where faster repeated builds matter more than disk use. Changing these settings creates a new set of build artifacts. [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)

Desktop Storybook uses the same Cargo target directory for its host and its local Fast Refresh worker. The default is `target` in its worktree. When you move that directory, pass `CARGO_TARGET_DIR` in the launch environment. Other desktop apps using `Reloadable::new` can opt in with `Watch::target_dir`. When migrating from an older Desktop Storybook, the previous `target/ffcrate-live/build` can be removed after stopping any older instances that use it.

Start with plain Cargo. If the second worktree still spends a lot of time rebuilding dependencies, measure a compiler cache with the same commit, compiler, profile, target and features in two fresh worktrees. On APFS, Kache and mbx can restore matching files as copy-on-write clones when the cache and targets share a volume. Absolute paths and compiler settings can change artifact bytes even when source code matches. [Kache configuration](https://ninja.kunobi.com/docs/kache/getting-started/configuration) · [sccache](https://github.com/mozilla/sccache#usage) · [mbx output restoration](https://mr-boxington.jdx.dev/installation#supported-platforms)

Let each running Storybook use the source checkout that built it. Give web servers different ports and choose a different simulator or emulator for each native mobile worktree. [Web Storybook development server](/ar/guides/web/#live-reload)

## مضيفو حواسيب مكتبية وأجهزة متنقلة وشبكة

للمثال ثلاثة مداخل ومكتبة واجهة مشتركة. يستخدم التطبيق المولّد وStorybook أيضًا المكتبة نفسها ويعملان كملفّين تنفيذيّين منفصلين.

```text
orders-app/
  Cargo.toml
  Cargo.lock
  README.md
  apps/
    desktop/             # Windows, menus and packaging
    mobile/              # iOS and Android entry points, manifests and permissions
    web/                 # HTTP entry point, SSR, Wasm loading and PWA
  crates/
    orders-ui/
      src/
        lib.rs
        app.rs           # Shared shell and scene composition
        routes.rs        # Route table
        screens/
          orders.rs      # Screen composition and actions
        features/
          order_filter/  # Shared by screens that use the same filter
        shared/
          theme.rs       # Product roles and styling
    orders-domain/       # Order types, validation and rules
    orders-data/         # Data adapters, requests and persistence
  assets/
  docs/
  scripts/
  tests/
```

عرّف `OrderSource` في `orders-domain` ومرّر تنفيذه عند البدء. تقرأ الواجهة الطلبات عبر العقد نفسه على كل مضيف. ضع بيان iOS وWindows Share Target وإعدادات Service Worker في المضيف الذي يستخدمها.

```text
desktop / mobile / web ──→ orders-ui   ──┐
                      └──→ orders-data ──┴──→ orders-domain
```

## أين تضع التغيير {#where-new-code-belongs}

| التغيير | الموقع |
| --- | --- |
| العيون والمناسبات لشاشة واحدة | وحدة في `screens/` |
| قواعد التقييم أو العمل | أنواع المجال واختبارات Rust عادية |
| سير عمل تستخدمه عدّة شاشات | وحدة في `features/` بواجهة عامة صغيرة |
| HTTP, SQL, files and cache | مكيّف يحوّل سجلات النقل إلى أنواع المجال |
| عنصر أو دور مظهر مشترك بين الشاشات | `shared/ui` أو `shared/theme` |
| وضع الخدمات العامة وبدء الخدمة | حزمة ذلك المضيف |

اجمع ملفات سير العمل في مكان واحد، وأعد تصدير الأنواع المطلوبة للمستدعين باستخدام `pub use`. إذا احتاجت وحدتان إلى النوع نفسه، فضعه بجانب القاعدة أو البيانات التي يصفها. [Feature-Sliced Design](https://feature-sliced.design/docs/reference/slices-segments) · [Rust](https://doc.rust-lang.org/reference/visibility-and-privacy.html)

## الدولة والمناسبات

ابنِ شجرة `Node` من النموذج في `Scene::view`. غيّر النموذج في `Scene::update` أو أرسل `WindowCommand`. نفّذ الإدخال والإخراج البطيء عبر خدمة أو مهمّة في المضيف، ومرّر قيمًا مملوكة بين الخيوط.

Write screens with `ffcrate::view!`. Use the short hook forms in `#[component]` for local state, effects and events. Mount a root function with `ComponentScene`. Inside an existing scene, pair `Scope::render` with `Scope::dispatch`. [الدولة والآثار](/ar/guides/hooks/)

أبقِ مسودة الحقل في شاشته. ضع الفلتر في عنوان URL إذا كان الرابط المشترك يجب أن يستعيده. خزّن الإعدادات والمسودات عندما تحتاج إلى بقائها بعد إعادة تشغيل التطبيق.

استخدم معرّف السجل مفتاحًا للصف ومفتاحًا خاصًا لكل عنصر تنقّل. أنهِ الاشتراكات عند إزالة المكوّن مالكها. افصل نماذج النوافذ ونطاقات `Services` لكل طلب. [بنية المشهد](/ar/guides/architecture/) · [الملاحة والروابط العميقة](/ar/libraries/routing/)

## وثائق المشاريع

Show JSX first when teaching UI. Use the short hook forms in the first example, and show a named call when the example requires an explicit key. Put Rust models, host setup and build commands next to the step that uses them.

ضع أوامر التشغيل والاختبار وإصدار SDK المثبّت والمداخل في `README.md`. احتفظ بقرارات البنية في `docs/`.

صف نتيجة يمكن تكرارها. في `/orders/`، تحقّق من بقاء الفلتر بعد الرجوع من التفاصيل، ومن أن قائمة جديدة تبدأ بفلتر فارغ.

- اعثر على Markdown وواجهة Rust وأمثلة Storybook لإصدار SDK المثبّت في `llms.txt` وكتالوج الإصدار.
- استخدم `ffcrate-testkit` لاختبار مشهد مشترك. اختبر لوحة المفاتيح وطلبات الأذونات والتوقيع على المضيف المستهدف.
- افحص مخطّط اعتماديات `normal,build` بالميزات والهدف الفعليين للنشر. أبقِ أدوات التتبّع وبيانات الاختبار في بناء التطوير.

[تطوير مع العميل المحلي](/ar/agents/) · [Migrate from React](/ar/guides/migrate-react/)
