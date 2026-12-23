# 第4章 ArkUI（上）学习笔记

本章从“界面是什么”入手，学习用组件搭建界面、用状态驱动刷新，并掌握布局、样式与交互的配合。

## 本章速览

ArkUI 用组件树描述界面。组件有独立功能和样式，既可用内置组件，也可用 `struct` 自定义；属性和事件通过链式方法调用设置。`@State` 把数据接入刷新机制：状态一变，所在组件重新渲染。布局容器决定子组件的排列方向与对齐，常用内容组件负责显示、输入和操作；`stateStyles()` 针对组件内部状态切换样式，`$$this` 则让组件与状态变量双向同步。

## 1. 组件、属性与事件

组件是可复用、可独立使用的界面单元。按用途可分为基础、容器、媒体、绘制、画布及其他组件：按钮、输入框等是基础组件，Column、Row 等负责布局，媒体组件承载音视频，绘制和画布用于图形，弹出框等归入其他。组件暴露通用与特有属性和事件：属性管样式、数据或特性，事件管交互逻辑，二者都以方法调用设置，并可链式连续书写。例如 `width()` 设宽度，`onClick()` 设点击处理。

宽高默认以 `vp` 计，能随屏幕像素密度保持一致的视觉大小；也可用字符串百分比表达相对值。颜色可用 `Color.Red`、十六进制、`rgb()`、`rgba()` 或 `$r('app.color.资源名')`。`rgba` 的最后一项是 0～1 的不透明度，不是 0～255；十六进制字符串可带不透明度（如 `#FFFF0000`），省略时写成 `#FF0000` 或 `#F00`，以 `0x` 开头的数字不写透明度。常见通用属性还有 `height`、`margin`、`padding`、`backgroundColor`、`border`、`borderRadius`。

## 2. 自定义组件与页面入口

`@Component` 装饰的 `struct` 具有组件化能力，名字不能与内置组件重名，内部要用 `build()` 描述 UI。`@Entry` 把该组件标为页面入口，一个页面只能有一个入口组件；页面还要在 `main_pages.json` 中注册，用“Empty Page”创建会自动注册，删除入口组件后要同步删除注册，否则编译出错。页面文件宜用 Empty Page 创建，普通非页面代码再用 ArkTS File。`@Preview` 用于预览非入口组件；入口组件不加 `@Preview` 也能预览。

`@State` 修饰组件内的状态变量，必须给初始值；状态变化会触发所在组件重绘。`build()` 若有内容，必须只有一个根组件：入口组件还要求根组件能容纳子组件，普通自定义组件允许根组件无子组件。

```ts
@Entry
@Component
struct Index {
  @State message: string = '你好';
  build() {
    Column() {
      Text(this.message)
    }
  }
}
```

## 3. 常用内容组件

- **Text**：建文本，内容可为字符串或 `$r()` 资源。常用 `textAlign` 对齐、`textOverflow` 控制超长、`lineHeight`、`fontSize`、`fontColor`。超出部分显示省略号用 `TextOverflow.Ellipsis`。不传内容时可嵌套 `Span` 和 `ImageSpan`，分别放行内文字和图片；材料指出嵌套 `Span` 时 `Text` 的样式不生效。
- **Image**：`Image(src)` 的源可为字符串、`PixelMap` 或资源。网络字符串要声明网络权限；相对路径从 `ets` 起算但不能跨包，`$r('app.media.icon')`、`$rawfile('icon.png')` 从资源目录读取。`objectFit` 中默认 `Cover` 等比铺满并可能裁剪，`Contain` 等比完整显示，`Fill` 可拉伸变形，`None` 保持原尺寸；`alt` 是加载占位图。
- **TextInput**：单行输入框，用选项对象设置 `placeholder` 和 `text`。`type(InputType.Password)` 用于密码输入；`onChange` 在输入内容变化时触发，`onSubmit` 在按回车时触发。`Button(label, options)` 可设 `type` 为 `ButtonType.Circle` 等，并用 `stateEffect(false)` 关闭按压效果。
- **Slider**：用 `{ value, min, max, step }` 配置范围与步长，默认范围是 0～100、步长是 1；`showTips(true)` 显示百分比气泡，`showSteps(true)` 显示步长刻度，二者不是同一个属性。

## 4. 布局：先看主轴和交叉轴

排列方向决定谁叫主轴。`Column` 的轴竖直向下、交叉轴水平，`alignItems(HorizontalAlign.Center)` 才能让子组件水平居中，`justifyContent` 才负责竖直方向；`Row` 的轴水平、交叉轴竖直，此时交叉轴对齐用 `VerticalAlign.Center`。把两组轴分清，就能避免“内容居中却写错属性”。`space` 设相邻间距；普通 Column/Row 溢出时不会自动换行或滚动。

`Flex` 也是弹性容器：默认主轴水平、交叉轴竖直，子组件先沿主轴排。`direction` 改轴方向，`wrap` 的默认值 `NoWrap` 可能溢出，`FlexWrap.Wrap` 允许换行；`justifyContent` 管主轴分布，`alignItems` 管单行交叉轴对齐，`alignContent` 才管多行整体。三个 Space 选项不同：`SpaceBetween` 首尾贴边、内部均分；`SpaceAround` 两端留出的间距是内部间距的一半；`SpaceEvenly` 把两端和内部间隙都算成等距。

```ts
Column({ space: 10 }) {
  Text('标题')
  Row({ space: 20 }) {
    Button('确定')
    Button('取消')
  }.justifyContent(FlexAlign.Center)
}.alignItems(HorizontalAlign.Center)
```

检查布局可按“主轴分配、交叉轴对齐、间距尺寸”的顺序：先确认子组件向哪条轴排列，再看 `justifyContent` 控制哪条轴，最后核对 `space` 与容器宽高。`Column` 的 `justifyContent` 只改变竖直分布，不能代替 `alignItems` 做水平居中；`Row` 中的 `justifyContent` 也管不了竖直居中。

## 5. 滚动与专门容器

| 容器 | 使用要点 | 易错点 |
| --- | --- | --- |
| `Scroll` | 可滚动容器，子内容超过尺寸时可滑动；用 `scrollable` 设方向、`scrollBar` 设滚动条、`edgeEffect` 设边缘效果 | 只能有一个子组件；边缘效果默认 `None` |
| `List` | 用 `ListItem` 表示各项，也可用 `ListItemGroup` 分组；`listDirection` 设置纵向或横向，`divider` 对象设置分割线宽度和颜色 | 分割线默认不显示；边缘效果默认是 `Spring`，与 Scroll 不同 |
| `Grid` | 用行列模板按比例分空间，如 `'1fr 1fr 2fr'` 是三列、宽度比 1∶1∶2；`columnsGap`、`rowsGap` 分别设列、行间距 | 直接子组件只能是 `GridItem` |
| `Stack` | 子组件依次入栈，后放的盖住先放的，适合叠字或蒙层；用 `alignContent` 设九个方位之一 | 默认居中对齐；覆盖关系取决于书写顺序 |

`Scroll` 只有一个子组件，常用一个 Column 包住多项内容再整体滚动；`List` 的子项超出屏幕后会自带滚动，适合连续而规则的数据。`Scroll` 只负责把已有布局放进可滚动视口，`List` 才理解 ListItem 的身份和分割线，`Grid` 以 GridItem 为分格单位，`Stack` 则按书写顺序叠放，不能互相替代。`Scroll`、`List`、`Grid` 都可绑定 `Scroller` 控制滚动，但一个控制器不能同时控制多个容器。

## 6. 多态样式与双向绑定

组件有 `normal`、`pressed`、`disabled`、`focused`、`clicked`、`selected` 等内部状态。`stateStyles()` 接收一个按状态组织样式的对象，可分别设定不同状态下的外观；例如让按钮在 `normal` 为蓝色、`pressed` 为红色，松开后回到常态。它描述的是组件此刻处在什么交互状态，不应与“哪些数据让组件可用”混为一谈；即使写了 `disabled` 的样式，也要在业务上真正关闭相应交互。

双向数据绑定先要有 `@State` 变量。写法有两种：作为组件参数时用 `$$this.变量名`，作为组件属性时写 `.属性名($$this.变量名)`；具体组件支持参数还是属性，要看其文档。普通 `this.变量名` 只是把状态值提供给组件，组件内部变化不会自动写回变量；`$$` 才会双向同步。例如 `TextInput({ text: $$this.message })` 能让输入框内容与 `message` 同步，但输入事件是否适合直接写回仍要结合业务判断。

## 自测

1. 为什么在 `Column` 中写 `.alignItems(VerticalAlign.Center)` 不合适？换成 `Row` 后又该用什么方向的对齐枚举？
2. `@Entry`、`@Component`、`@State`、`@Preview` 各自解决什么问题？入口组件从页面文件删除后还要做什么？
3. `ImageFit.Cover` 与 `Contain` 都保持比例，视觉结果差在哪里？`Grid` 中为什么不能直接塞一个 `Text`？
4. `Flex` 的 `justifyContent`、`alignItems`、`alignContent` 分别作用于哪条轴或哪几行？`SpaceAround` 与 `SpaceEvenly` 两端间距有何不同？
5. 用 `this.message` 与 `$$this.message` 绑定输入框，输入后变量是否同步？这会影响你怎样写后续逻辑？

> 依据课程平台《移动终端开发》第4章课件整理；本笔记为学习归纳，不是官方讲义。
