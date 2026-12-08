# 离子/电容器 FFCrate

移植一个 Ionic 页面，将 Capacitor 插件调用映射到受支持的设备服务。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ion-button, ion-input, Shadow DOM` | `Button, Field, Actions` |
| `IonRouterOutlet, ion-tabs, IonBackButton` | 导航程序, 文件_ 路由!, 标签模式 |
| `Capacitor plugins, registerPlugin` | 请求/回复, 平台适配器 |
| `Capacitor webDir, service worker` | FFCrate 网络、导出和离线现金 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 离子元件和活动

Keep the same supplied draft, valid flag and action handlers. Both views display a labeled field and enable Save only for a valid draft.

```html
<ion-input label="Quantity" labelPlacement="stacked" [value]="draft"
           (ionInput)="onAmountInput($event)"></ion-input>
<ion-button [disabled]="!valid" (click)="save()">Save</ion-button>
```

`quantity_fields.rs`

```rust
use ffcrate::{Node, view};

fn quantity(draft: &str, valid: bool, edit: u64, save: u64) -> Node {
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft}/>
            <Button action={save} label="Save" enabled={valid}/>
        </View>
    }
}
```

**检查修改**

Type into Quantity and toggle valid from the parent. Verify field updates and whether Save can be pressed.

### 离子路透门, 标签和背面

删除保存每个标签和硬件的堆栈的规则。 外部 URL 不分标签可拆解 。

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**检查修改**

返回到先前打开的标签并检查草稿和历史是否保存下来.

[示例参考](/zh-hans/libraries/routing/)

### 电容和原生操作

比较插件与目标主机和权限的方法,如果操作不在内核中,则将您的桥作为应用程序保存到主机中.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**检查修改**

检查浏览器上没有本地插件的启动,并用它在设备上发布.

### PWA,网络资产和离线

分离 SSR 、 离线资源和本地 shell 配置。 离线测试应该从成功安装正确的资源版本开始 。

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**检查修改**

运行主页, 重新开机, 并在返回网络时检查授权 。

[示例参考](/zh-hans/libraries/web/)

52,788 GitHub → 2026-12-04. [指标来源](https://github.com/ionic-team/ionic-framework) 光子框架星等

## 与 FFCrate 的比较

### 移动主机接口

#### `Ionic / Capacitor`

Ionic在浏览器或混合应用程序中使用了web组件和CSS.

[项目文档](https://ionicframework.com/docs)

#### FFCrate

FFCrate给浏览器一个语义DOM树,本地主机为Canvas,本地输入和窗口提供了一个常见的Rust场景.

[FFCrate 文档](/zh-hans/libraries/core/)

### 系统插件

#### `Ionic / Capacitor`

Capacitor通过主机插件为系统API提供网络代码访问权限.

[项目文档](https://capacitorjs.com/docs)

#### FFCrate

FFCrate为分辨率,介质和生命周期事件提供Rust类型. 构建系统检查每个OS所需的表列条目.

[FFCrate 文档](/zh-hans/api/#ffcrate-system)

## 记录原有行为

解插件、 路由/ 输出、 安全区域、 计划 URL 以及 CSS Shadow DOM 的使用。 注意哪些特性取决于 WebView 。

## 移植视图

将Ionic 元素放在视图、 字段、 门户和堆栈上。 必要时将外部 HTML 保存在 WebView 中。 在比较时, 记录滚动嵌入区和逃生/ 返回。

## 数据与宿主

从 JS 将查询转换到平台上, 向 FFCrate 模块或适配器 , 检查权限和结果类型。 如果您迁移浏览器状态, 请保存来源 。

## 比较两个版本

在 iOS / Android 上,检查键盘,从相机返回,Link/intent和权限. 在网络上,SSR和清除缓存后形状的能见度.

[项目文档](https://ionicframework.com/docs)

## 库与工具

- [Tailwind CSS](/zh-hans/migrate/ionic/tailwind/index.md)
- [反应路由器](/zh-hans/migrate/ionic/react-router/index.md)
- [电容](/zh-hans/migrate/ionic/capacitor/index.md)
- [@ionic/storage](/zh-hans/migrate/ionic/ionic-storage/index.md)
- [Expo FileSystem](/zh-hans/migrate/ionic/expo-file-system/index.md)
- [角路由器](/zh-hans/migrate/ionic/angular-router/index.md)
- [曝光相机](/zh-hans/migrate/ionic/expo-camera/index.md)
