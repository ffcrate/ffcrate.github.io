# מבנה הפרויקט

התחילו בחבילת Rust אחת. הפרידו מסכים משותפים, כללים עסקיים ונקודות כניסה כשצריך להשתמש בהם בנפרד.

## מתי להוסיף חבילה {#where-to-put-repository-boundaries}

לקובץ הפעלה יחיד, שימו את נקודת הכניסה ב־`src/main.rs` וכל מסך במודול כמו `src/orders/`. שימו משאבים ב־`assets/` ובדיקות אינטגרציה ב־`tests/`.

למארח או לכלי עם נקודת כניסה משלו, צרו חבילה באותה סביבת עבודה של Cargo. החברים חולקים את `Cargo.lock`. הגדירו גרסאות ונתיבים משותפים ב־`[workspace.dependencies]` והפעילו בכל מארח את התכונות שהוא צריך. [סביבות עבודה של Cargo](https://doc.rust-lang.org/cargo/reference/workspaces.html)

שמרו את Storybook, הדוגמאות והכלים ליד ה־API שהם מפעילים. אם האפליקציה וה־SDK מתפרסמים בנפרד, קבעו את גרסת ה־SDK באפליקציה. בפיתוח מול עותק מקומי, השתמשו בתלות Cargo עם `path`.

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

שימוש בשימוש `cargo check` in worktrees where you only need compiler feedback. It writes metadata and builds tools needed at compile time. Build, run and link tests in the worktrees that need executables.

```sh
CARGO_PROFILE_DEV_INCREMENTAL=false cargo check --locked --offline
```

For a worktree that runs an app and needs to save disk space, set these options before the first build and keep them in the launch environment for Fast Refresh.

```sh
export CARGO_PROFILE_DEV_DEBUG=0
export CARGO_PROFILE_DEV_INCREMENTAL=false
cargo build --locked --offline
```

שימוש בשימוש `CARGO_PROFILE_DEV_DEBUG=line-tables-only` to keep file and line information for backtraces. On macOS, `CARGO_PROFILE_DEV_SPLIT_DEBUGINFO=packed` puts that information in `.dSYM` bundles and can reduce disk use further. Leave incremental compilation enabled in worktrees where faster repeated builds matter more than disk use. Changing these settings creates a new set of build artifacts. [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)

Desktop Storybook uses the same Cargo target directory for its host and its local Fast Refresh worker. The default is `target` in its worktree. When you move that directory, pass `CARGO_TARGET_DIR` in the launch environment. Other desktop apps using `Reloadable::new` can opt in with `Watch::target_dir`. When migrating from an older Desktop Storybook, the previous `target/ffcrate-live/build` can be removed after stopping any older instances that use it.

Start with plain Cargo. If the second worktree still spends a lot of time rebuilding dependencies, measure a compiler cache with the same commit, compiler, profile, target and features in two fresh worktrees. On APFS, Kache and mbx can restore matching files as copy-on-write clones when the cache and targets share a volume. Absolute paths and compiler settings can change artifact bytes even when source code matches. [Kache configuration](https://ninja.kunobi.com/docs/kache/getting-started/configuration) · [sccache](https://github.com/mozilla/sccache#usage) · [mbx output restoration](https://mr-boxington.jdx.dev/installation#supported-platforms)

Let each running Storybook use the source checkout that built it. Give web servers different ports and choose a different simulator or emulator for each native mobile worktree. [Web Storybook development server](/he/guides/web/#live-reload)

## Desktop, Mobile and web Hosting Hosts

בדוגמה יש שלוש נקודות כניסה וספריית ממשק משותפת. גם האפליקציה שנוצרת ו־Storybook חולקים ספרייה ורצים כקובצי הפעלה נפרדים.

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

הגדירו את `OrderSource` ב־`orders-domain` וספקו מימוש בהפעלה. כך הממשק יכול לקרוא הזמנות דרך אותו חוזה בכל מארח. שימו את מניפסט iOS, יעד השיתוף של Windows והגדרות ה־Service Worker ליד המארח שמשתמש בהם.

```text
desktop / mobile / web ──→ orders-ui   ──┐
                      └──→ orders-data ──┴──→ orders-domain
```

## איפה לשים שינוי {#where-new-code-belongs}

| שינוי שינוי | מיקום |
| --- | --- |
| אירועים ואירועים למסך אחד | מודול ב־`screens/` |
| אימות או כללי עסקים | טיפוסי דומיין ובדיקות Rust רגילות |
| תהליך עבודה לכמה מסכים | מודול ב־`features/` עם API ציבורי מצומצם |
| HTTP, SQL, קבצים ו- cache | מתאם שממיר רשומות תעבורה לטיפוסי דומיין |
| רכיב או תפקיד צבע משותף לכמה מסכים | `shared/ui` או `shared/theme` |
| הגדרות מערכת ההפעלה וראשי תיבות השירות | החבילה של אותו מארח |

שמרו יחד את הקבצים של אותו תהליך. יצאו מחדש עם `pub use` את הטיפוסים שהקוד הקורא צריך. אם שני מודולים צריכים אותו טיפוס, שימו אותו ליד הכלל או הנתונים שהוא מתאר. [Feature-Sliced Design](https://feature-sliced.design/docs/reference/slices-segments) · [Rust](https://doc.rust-lang.org/reference/visibility-and-privacy.html)

## מדינה ואירועים

בנו את עץ `Node` מהמודל ב־`Scene::view`. ב־`Scene::update` עדכנו את המודל או שלחו `WindowCommand`. הריצו קלט ופלט איטיים דרך שירות או משימת מארח, והעבירו ערכים בבעלות בין תהליכונים.

Write screens with `ffcrate::view!`. Use the short hook forms in `#[component]` for local state, effects and events. Mount a root function with `ComponentScene`. Inside an existing scene, pair `Scope::render` with `Scope::dispatch`. [מדינה ואפקטים](/he/guides/hooks/)

השאירו טיוטת שדה במסך שלו. שימו מסנן בכתובת אם קישור משותף צריך לשחזר אותו. כתבו הגדרות וטיוטות לאחסון כשהן צריכות לשרוד הפעלה מחדש.

תנו לשורות מפתחות לפי מזהי הרשומות ולכל רשומת ניווט מפתח משלה. סגרו מינויים כשהרכיב שמחזיק אותם מוסר. הפרידו בין מודלי חלונות ותחומי `Services` לכל בקשה. [אדריכלות סצנה](/he/guides/architecture/) · [ניווט וקישורים עמוקים](/he/libraries/routing/)

## פרויקט תיעוד

Show JSX first when teaching UI. Use the short hook forms in the first example, and show a named call when the example requires an explicit key. Put Rust models, host setup and build commands next to the step that uses them.

שימו את פקודות ההרצה והבדיקה, גרסת ה־SDK ונקודות הכניסה ב־`README.md`. שמרו החלטות ארכיטקטורה ב־`docs/`.

תארו תוצאה שאפשר לשחזר. ב־`/orders/` בדקו שבחזרה מהפרטים המסנן נשמר ושפתיחת רשימה חדשה מתחילה במסנן ריק.

- מצאו תיעוד Markdown, ממשק Rust ודוגמאות Storybook של גרסת ה־SDK ב־`llms.txt` ובקטלוג הגרסה.
- בדקו סצנה משותפת עם `ffcrate-testkit`. בדקו את המקלדת, בקשות ההרשאה והחתימה במארח היעד.
- בדקו את עץ התלויות `normal,build` לפי היעד והתכונות של ההפצה. השאירו כלי מעקב ונתוני בדיקה בבניית הפיתוח.

[פיתוח עם הסוכן המקומי](/he/agents/) · [Migrate from React](/he/guides/migrate-react/)
