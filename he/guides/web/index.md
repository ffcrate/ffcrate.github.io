# אינטרנט ויצוא סטטי

רנדרו HTML בשרת או בזמן הבנייה והוסיפו הפעלת דפדפן אם הדף צריך להגיב לקלט.

## בחרו בין HTML,‏ DOM ו־Canvas {#rendering}

| Goal | API או מארח | מה הקורא מקבל |
| --- | --- | --- |
| HTML מהשרת או ייצוא סטטי | `Dom::new` ו־`Dom::html` | HTML שהמסך הראשון כבר מצויר בו |
| אפליקציית ווב אינטראקטיבית | `Session`,‏ Wasm ומתאם דפדפן | עדכוני DOM, קלט וניווט בדפדפן |
| מכשיר ומרכיב תצוגה מקדימה | `ffcrate-preview` ומתאם ה־Canvas שלו | סצנה פעילה במידות התצוגה והאזור הבטוח שנבחרו |

הייצוא של Night Signal כותב לדיסק את המסך הראשון והתמונות. Storybook לווב מחבר גם הפעלת Wasm ויכול להתחיל משורש ריק במצב SPA. [ייצאו את המסך הראשון ל־HTML](/he/guides/ship/web-host/)

## עקבו אחרי Web Storybook {#storybook}

הריצו את הפקודות ממאגר ה־SDK במעטפת POSIX. הן בונות ומגישות את ייצוא ברירת המחדל להפצה. [יעד WebAssembly של Rust](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html)

```sh
rustup target add wasm32-unknown-unknown
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

פתחו את הדוגמה Navigation, הקלידו טיוטה, היכנסו לדף הפרטים ולחצו על חזרה בדפדפן. הטיוטה אמורה להישאר. פתחו את נקודת הכניסה של SPA כדי לראות אותה אפליקציה מתחילה ברינדור בצד הלקוח. בפרופיל בנייה מותאם, החליפו את נתיב קובץ ההפעלה והפלט. [דוגמת Navigation](http://127.0.0.1:4387/navigation/) · [נקודת כניסה של SPA](http://127.0.0.1:4387/?render=spa) · [Webמודול](/he/libraries/web/)

## Rebuild and reload during development {#live-reload}

From the SDK root, start the debug development server.

```sh
cargo run --locked --offline -p ffcrate-web-storybook -- dev 127.0.0.1:0
```

Open the address printed by the server. Port `0` picks a free port, so another worktree can run the same command concurrently. To open Storybook from another device on your network, supply the development machine's LAN address and a port, and open the printed URL on that device.

If your Rust toolchain has no bundled WebAssembly linker, set `CARGO_TARGET_WASM32_UNKNOWN_UNKNOWN_LINKER` to the absolute path of an installed `wasm-ld` before starting the server.

The server watches scene, SDK and asset sources and publishes a complete build after a successful export. The browser reloads its current URL, which starts a new Wasm session. If a build fails, the page keeps the last successful export and shows a notice while the compiler errors stay in the terminal. The development page skips service-worker registration. Use the release export to exercise offline installation.

## שמור על הראשון להפוך עקבי {#hydration}

ב־SSR רנדרו את ה־HTML הראשוני מאותם נתיב, ערכה, נתוני מודל ומפתחות צומת שהדפדפן יקרא בחיבור לקוד. הפעילו אפקטים של הדפדפן אחרי חיבור התצוגה. הקצו לכל בקשת שרת מצב נפרד ושמרו תשובות פרטיות מחוץ למטמון הציבורי של ה־Service Worker.

## בדוק פריסה לא מקוונת {#offline}

הגישו את האפליקציה ב־HTTPS בנתיב הבסיס שהוגדר. הגישו Wasm עם `application/wasm`. פתחו דף וחכו שה־Service Worker יתחיל לשלוט בו, נתקו את הרשת וטענו נתיב ציבורי שוב. התחברו מחדש, הגישו בנייה חדשה ובדקו שהמשאבים החדשים נטענים. העובד שולט רק בכתובות שבתחום שלו, לכן בדקו בנתיב שתפרסמו. [תחום ה־Service Worker](https://web.dev/learn/pwa/service-workers#scope)

## לעבור למארח ילידי {#mobile}

השתמשו ב־Storybook המקורי לבדיקת הרשאות, מקלדת על המסך ופעולות של קורא מסך. תצוגת הטלפון עוזרת לבדוק פריסה ואזורים בטוחים. המכשיר או הסימולטור מריצים את השילוב עם המערכת. [שיעור על מארח מובייל](/he/guides/ship/mobile-host/)
