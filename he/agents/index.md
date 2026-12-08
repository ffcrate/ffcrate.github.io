# FFCrate 0.9.0

## פיתוח עם סוכן FFCrate המקומי

CLI משתמשת Python 3.9 או מאוחר יותר ואת הספרייה הסטנדרטית.גשר אפליקציה Native זמין ב debug בונה עם התכונה `agent` מופעלת.שרת MCP משתמש ב stdio. גשר האפליקציה מקשיב על לולאה ומקבל את הסימון הפגישה שנוצר כאשר CLI מתחיל את היישום. a שחרור אין גשר סוכן.

### התחל פרויקט עם Storybook

```sh
python3 tools/agent/ffcrate-agent new inventory-app
cd inventory-app
cargo run --locked --offline
cargo run --locked --offline --bin storybook
cargo test --locked --offline
```

The generated project builds the app and Storybook as separate executables. Both share the same JSX screens and Rust state. Follow the generated counter for the short hook forms in `#[component]`. Nest children in `view!` and keep fixed styles in literal classes. Pass `--no-storybook` when the app owner has chosen to skip Storybook. An existing project can remove `storybook` מתכונות ברירת המחדל של Cargo כדי להשבית את בניין Storybook ברירת המחדל.

### פתח יעד debug

```sh
cargo build --locked --offline -p ffcrate-gallery --features agent
python3 tools/agent/ffcrate-agent launch macos

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh ios
python3 tools/agent/ffcrate-agent launch ios --device DEVICE --artifact 'target/mobile/ios/debug/FFCrate Storybook.app'

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh android
python3 tools/agent/ffcrate-agent launch android --device emulator-5554 --artifact target/mobile/android/debug/ffcrate-storybook.apk
```

שימוש בשימוש `launch windows` על ידי A exetable Built on Windows עם אותה תכונה.באפליקציית Native שלך, התקשר `Application::agent_from_launcher()` מאחור `#[cfg(all(debug_assertions, feature = "agent"))]` להגדיר את האפליקציה שלך `agent` תכונה `ffcrate/agent`ההשקה הניידת מקבלת `--app-id` ובאופן מלא Android `--activity`. Android השקה זקוקה ל-API פגום כך `adb run-as` ניתן להעביר את הסימון לאפליקציית.

עבור האינטרנט, השתמש `FFCRATE_WEB_PROFILE=web-dev FFCRATE_WEB_AGENT=1 sh scripts/build-web-storybook.sh` .פתח את Storybook בשירות מקומי בפרופיל Chromi נפרד עם נמל DevTools לולאה, ולאחר מכן להפעיל `launch web --device PORT --artifact URL` .המתאם משתמש Node.js 22 או מאוחר יותר. מטרות Native להשתמש עץ FFCrate זרע וספק קלט.

### חיבור ובדיקה

```sh
python3 tools/agent/ffcrate-agent --session SESSION config codex
python3 tools/agent/ffcrate-agent --session SESSION inspect --details
python3 tools/agent/ffcrate-agent --session SESSION test chat-composer
```

השתמש `config claude` , `config cursor` או `config vscode` עבור תצורת JSON. `tools` הדפסת את schemas for CLI ו- MCP `sessions` רשימות שנשמרו.השרת מנהל משא ומתן על MCP 2026-28 ותיקון לחיצות הידיים הנתמכות.

השתמש בסלקציה סמנטית עם `role`, `name` או A Opaque `id`מסגרות Native משתמשות בקואורדינטות החלון הלוגיות. Web Check כולל אלמנטים מתחת לתצוגה עם `presented: false`. a Web מקל גלילים למטרה ובדיקות אשר אלמנט יקבל את הסימון. Inspection מחזירים בקרה, מיקוד, מקלדת נמדדת התחלה, זהויות רכיב, תצוגה מקדימה, להפוך שינויים, שיעורי שיחות חוט ומיקומים מקור. `ffcrate_edit_hook` עקבו אחרי The Typed Edit Through the DevTools קידוד. `ffcrate_reload` דוחות אם מודול סצינה Native ביים הוחל.הפקודה האינטרנט מדקנת את המסמך.

המפקח הילידים ומפקח האינטרנט יכולים להעתיק את ההקשר של רכיב נבחר, כולל המקור שלו, ערכי הנג, המסלול הנוכחי ומבצעים אחרונים.עבור אוטומציה, להשתמש `ffcrate_element_context` . `ffcrate_preview` פותח סיפור מהקטלוג המותקן ומחזיר תמונה והעץ המוצב לאחר הכותרת מופיעה.

בחר **המונחים:** ב- debug Web Canvas Toolbar או **DevTools** ביישום. בחר תצוגה ממוקדת או רכיב כדי לנסות רקע, צבע טקסט, רדיוס, ⁇ , פער, גודל גופני או הסתברות. החל בסעיף התצוגה ולהשתמש בהופעת איפוס כדי לשחזר את הערכים מן הסצינה.

### לכידת ראיות חוזרות

`ffcrate_test` קורא תרחיש מהחלל העבודה.דוגמה של צ'אט פותחת את הסיפור, בודקת מיקוד ומסגרות סביב מקלדת התוכנה האמיתית, סוגים מספר קווים, שולח את הטיוטה, ולוכדת צילומי מסך וקובץ Chrome Trace. הדו"ח מתעד כישלונות וממצאים לצעד תחת `target/ffcrate-agent/artifacts/` . `counter` הוא תרחיש קצר יותר עבור Native או את קובץ הצ'אט הראשוני מניח לוח זמנים זהה.

השתמש `ffcrate_evaluate` בדוחות תרחיש מרובים על כשלים קבוצתיים וזמני צניחה על ידי פלטפורמה וסיפור. Pass `baseline` דוחות כדי להשוות רץ עם הוראות הסוכן או כלים שונים. לשמור על התרחיש, יעד והתחל המדינה אותו הדבר על פני ריצה. השתמש `ffcrate_trace_summary` עבור שלב-leveln, p95 ו-bitrance, זיכרון, ותצוגה נגד דוחות כדי לשמור על ראיות חלקית.

השתמש `ffcrate_accessibility` כדי למצוא שמות נגישים חסרים, המזהים כפולים והתמקדות לא יסולא בפז. אזורים קטנים הם מסומנים לסקירה ידנית.בדוק קורא מסך סדר קריאה ואינטראקציה על המטרה OS בעת קבלת שינוי.

### המחבר, בונה ואבחון

- `ffcrate_catalog` חיפושים, API רכיבים, ספריות ומדריכים. `ffcrate_docs` קורא ו `ffcrate_tokens` מציג את ערכי הנושא SDK שימושים. Run `scripts/build-docs.sh` לשמור על הנברא `agents/<version>/` במאי לכל מפרסם SDKשימוש `--project PATH` לזהות את היישום SDK או או `--version VERSION --docs PATH` כדי למקם קטלוג ארכיון.
- `ffcrate_scaffold` מדפיס מסך JSX, סיפור או טופס. `ffcrate_map_design` קורא מסמך פיגמה מקומי ונתונים משתנים בתוספת מיפוי מפורש.זה מחזיר תצוגות JSX ותעודות זהות הדורשות מיפוי ידני.
- `ffcrate_check` מחזירה את האבחון ואת יומן מקומי. `ffcrate_migrations` תמציתיות מן ה- SDK בפועל . `ffcrate_release_dependencies` בודק את הגרף הרגיל והבנייה.
- `ffcrate_build_artifact` מדווח על גודל ו- SHA-256 עבור יצירה או חתימה על מסמך עדכון. `ffcrate_verify` משלבת בדיקות חבילה, בדיקות תלותיות, קידודים וראיות תרחיש.
- `ffcrate_crash_report` מקבל דוחות Apple `.ips`, Android ו- Play Vitals `reportText`, אירוע Sentry JSON, ו- FFCrate 'היצוא המקומי של המסגרת.סמל משתמש בזיהוי הבניין וקובץ מקומי מאומת.Java/Swift תפעול ללא כתובות וספקי API אחוריים נשארים מחוץ לפקד זה.
- `ffcrate_skills` מגלה מתכונים למרחב העבודה או קורא חבילה שהכריזה במפורש על `[package.metadata.ffcrate]` `skills`.

### Hook keys in generated code

Use the short forms in examples for readers. When editing app code, preserve any existing explicit key. Use the named `cx` methods in helpers without `#[component]` and where a key is part of the component's contract. Derive keys for repeated calls in one scope from stable item IDs.

| API | When to use an explicit name |
| --- | --- |
| `use_state` | Preserve a state slot when renaming a binding. The window, component instance, key and value schema determine which saved value is read. |
| `use_memo`, `use_ref`, `use_imperative_ref` | Give repeated calls in one scope distinct cache or reference slots. |
| `use_element_ref` | Keep a target key stable when callers address the same element, or assign a distinct key to each target in a loop. |
| `use_effect`, `use_imperative_handle` | Give each effect or handle publication in a reusable helper its own lifecycle slot. Setup and cleanup match by that slot. The short statements have separate slots per call site. |
| `use_sync_external_store` | Choose one slot per subscription when a helper runs several times in one scope. Pass store identity separately to control when to resubscribe. |
| `on`, `on_press` | Preserve an existing action ID or use the same key intentionally for a control's different event kinds. Render and dispatch must calculate the same ID. |
| `use_worklet` | Preserve a lane ID or choose a recognizable thread name for diagnostics. Keep the host program ID as a separate argument. |
| `use_debug_value` | Give diagnostics distinct inspector labels. The label is display text. |

`use_derived`, `use_context`, `use_service`, `use_safe_area`, `use_dimensions`, `use_orientation` ו `use_viewport` have no slot-name parameter. `on_worklet` takes the existing worklet handle. See short and named examples in the [hook reference](/he/libraries/hooks/#api).

### עיצוב מקומי ושחרור קלטות

לעבור את מפתח רכיב Figma או מזהה את המפתח ב `components` . A Mapped Control צריך מזהה פעולה. השתמש `tokens` כדי למפות מזהה משתנה, שם או מפתח לתפקיד FFCrate.

```json
{
  "components": {"figma-send-button-key": {"type": "Button", "action": 101, "label": "Send"}},
  "tokens": {"VariableID:31:5": "accent"}
}
```

קובץ סמל הארכיון לצד השחרור ורשום את ה- per-file SHA-256 באמצעות שימוש `ffcrate_build_artifact`ארכיון תגיות: JSON has `schema: 1` ו `builds` מקור: Crash-report Build ID. כל אספקת כניסה `path`, `sha256` ו `format` (`macho`, `elf`, `pe`(הדגשות של מאך-O יכולות גם להגדיר) `arch`נקודה `path` בקובץ DSYM's DRFWA, אל-F שבור, או בתמונה PE עם הנתונים התואמים שלה. `xcrun atos`אלפא ו- PE משתמשים בהתקן `llvm-symbolizer`רולס ללא בניין מתאים נשאר ללא פתור.

```sh
python3 tools/agent/ffcrate-agent call ffcrate_verify --args '{"package":"ffcrate","replays":["target/ffcrate-agent/artifacts/SESSION/runs/RUN/report.json"],"artifacts":["target/release/app"],"output":"ci"}'
```

### הפניות

Next.js מספק את ההתייחסות לתיעוד תואם את הגירסה, ו- Storybook מספק את קטלוג הרכיב ואת התייחסות האינטראקציה. [Next.js AI Tooling](https://nextjs.org/docs/app/guides/ai-agents) , [Storybook MCP](https://storybook.js.org/docs/ai/reference/mcp-server) .

Slint ו- Flutter מראים כיצד להפריד בדיקה מהירה לאחור מבדיקות אינטגרציה UI. תרחיש FFCrate ממריץ את האפליקציה הריצה עם לוח המקלדת של המערכת שלה. [בדיקות סלינט בחזרה](https://github.com/slint-ui/slint/blob/master/internal/backends/testing/README.md) , [Flutter Widgettester](https://api.flutter.dev/flutter/flutter_test/WidgetTester-class.html) , [דרט MCP](https://dart.googlesource.com/ai/+/HEAD/pkgs/dart_mcp_server/README.md) .

מתאםי הקלט וההתרסקות עוקבים אחר חוזי הנתונים שפורסמו. [פיגמה Node](https://developers.figma.com/docs/rest-api/file-node-types/) , [Apple סימבול](https://developer.apple.com/documentation/xcode/adding-identifiable-symbol-names-to-a-crash-report) , [קבצים Sentry debug](https://docs.sentry.io/platforms/native/data-management/debug-files/) .

גילוי וכלי קורא לגרסה של חוזים MCP. [גילוי MCP](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) , [גרסת MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) .
