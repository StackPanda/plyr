# Plyr

> [!IMPORTANT]
> **来认识一下 Video.js 吧 👋**
>
> Plyr、Vidstack 和 Media Chrome 背后的团队已经联手打造了最新版本的 Video.js：一个集三家之长、现代且无障碍的播放器。Plyr 现已废弃，仅接收安全更新。新项目请使用 Video.js 10。
>
> **[试用 Video.js →](https://videojs.org?utm_source=plyr)** · **[从 Plyr 迁移 →](https://videojs.org/docs/framework/html/guides/migrate-from-plyr?utm_source=plyr)**
>
> 在使用 React？请改为遵循 [React 迁移指南](https://videojs.org/docs/framework/react/guides/migrate-from-plyr?utm_source=plyr)。AI 编程助手可以安装 [Video.js skill](https://github.com/videojs/skills)，或运行 `npx @videojs/cli agents init` 来获取版本匹配的 Video.js 10 文档。

Plyr 是一个简单、轻量、无障碍且可自定义的 HTML5、YouTube 和 Vimeo 媒体播放器，支持 [_现代_](#浏览器支持) 浏览器。

需要视频托管？[试试 Mux！](https://mux.com?ref=plyr-github)

## 特性

- 📼 **HTML 视频与音频、YouTube 与 Vimeo** —— 支持主流格式
- 💪 **无障碍** —— 完整支持 VTT 字幕和屏幕阅读器
- 🔧 **[可自定义](#html)** —— 用你想要的标记，让播放器呈现你想要的样子
- 😎 **干净的 HTML** —— 使用_恰当_的元素。音量和进度用 `<input type="range">` 和 `<progress>`，按钮就用 `<button>`。没有用 `<span>` 或 `<a href="#">` 冒充按钮的取巧做法
- 📱 **响应式** —— 适配任意屏幕尺寸
- 💵 **[变现](#广告)** —— 从你的视频中获利
- 📹 **[流媒体](#演示)** —— 支持 hls.js、Shaka 和 dash.js 的流媒体播放
- 🎛 **[API](#api)** —— 通过标准化 API 控制播放、音量、跳转等
- 🎤 **[事件](#事件)** —— 无需和 Vimeo、YouTube 的 API 纠缠，所有事件在各格式间标准化
- 🔎 **[全屏](#全屏)** —— 支持原生全屏，并可回退到"整窗"模式
- ⌨️ **[快捷键](#快捷键)** —— 支持键盘快捷键
- 🖥 **画中画** —— 支持画中画模式
- 📱 **内联播放（Playsinline）** —— 支持 `playsinline` 属性
- 🏎 **速度控制** —— 随时调整播放速度
- 📖 **多字幕** —— 支持多条字幕轨道
- 🌎 **国际化支持** —— 支持控件界面的国际化
- 👌 **[预览缩略图](#预览缩略图)** —— 支持显示预览缩略图
- 🤟 **无框架依赖** —— 用"原生" ES6 JavaScript 编写，无需 jQuery
- 💁‍♀️ **Sass** —— 可纳入你的构建流程

### 演示

你可以在 Codepen 中使用我们的极简模板试玩 Plyr：[HTML5 视频](https://codepen.io/pen?template=bKeqpr)、[HTML5 音频](https://codepen.io/pen?template=rKLywR)、[YouTube](https://codepen.io/pen?template=GGqbbJ)、[Vimeo](https://codepen.io/pen?template=bKeXNq)。对于流媒体，我们也提供了与以下库的集成示例：[Dash.js](https://codepen.io/pen?template=GRoogML)、[Hls.js](https://codepen.io/pen?template=oyLKQb) 和 [Shaka Player](https://codepen.io/pen?template=ZRpzZO)

## 快速上手

### HTML

Plyr 是在标准 [HTML5 媒体元素](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement)标记基础上进行增强的，因此对于这类媒体，你只需如下标记即可。

#### HTML5 视频

```html
<video id="player" playsinline controls data-poster="/path/to/poster.jpg">
  <source src="/path/to/video.mp4" type="video/mp4" />
  <source src="/path/to/video.webm" type="video/webm" />

  <!-- 字幕是可选的 -->
  <track kind="captions" label="English captions" src="/path/to/captions.vtt" srclang="en" default />
</video>
```

**注意**：海报图应使用 `data-poster` 指定。这是为了防止它[被下载两次](https://github.com/sampotts/plyr/issues/1531)。如果你确定图片会被缓存，仍可使用 `poster` 属性以实现真正的渐进增强。

#### HTML5 音频

```html
<audio id="player" controls>
  <source src="/path/to/audio.mp3" type="audio/mp3" />
  <source src="/path/to/audio.ogg" type="audio/ogg" />
</audio>
```

对于 YouTube 和 Vimeo 播放器，Plyr 使用渐进增强来增强默认的 `<iframe>` 嵌入。下面是一些示例。`plyr__video-embed` 类名会让嵌入具有响应性。你可以在 URL 中添加 `autoplay`、`loop`、`hl`（仅 YouTube）和 `playsinline`（仅 YouTube）查询参数，它们会被自动设置为配置项。对于 YouTube，`origin` 应更新为托管嵌入的域名，你也可以选择省略它。

#### YouTube

我们推荐对嵌入式播放器使用[渐进增强](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)。你可以选择使用 `<iframe>` 作为源元素（Plyr 会对其进行渐进增强），或者用一个普通的 `<div>` 加上两个必要的数据属性 —— `data-plyr-provider` 和 `data-plyr-embed-id`。

```html
<div class="plyr__video-embed" id="player">
  <iframe
    src="https://www.youtube.com/embed/bTqVqk7FSmY?origin=https://plyr.io&amp;iv_load_policy=3&amp;modestbranding=1&amp;playsinline=1&amp;showinfo=0&amp;rel=0&amp;enablejsapi=1"
    allowfullscreen
    allowtransparency
    allow="autoplay"
  ></iframe>
</div>
```

_注意_：`plyr__video-embed` 类名会让播放器成为一个响应式的 16:9（最常见）iframe 嵌入。当 plyr 本身接管后，会使用你自定义的 `ratio` 配置项。

或者使用 `<div>` 的非渐进增强方式：

```html
<div id="player" data-plyr-provider="youtube" data-plyr-embed-id="bTqVqk7FSmY"></div>
```

_注意_：`data-plyr-embed-id` 可以是视频 ID，也可以是媒体的 URL。

#### Vimeo

与上面的 YouTube 大体相同。

```html
<div class="plyr__video-embed" id="player">
  <iframe
    src="https://player.vimeo.com/video/76979871?loop=false&amp;byline=false&amp;portrait=false&amp;title=false&amp;speed=true&amp;transparent=0&amp;gesture=media"
    allowfullscreen
    allowtransparency
    allow="autoplay"
  ></iframe>
</div>
```

或者使用 `<div>` 的非渐进增强方式：

```html
<div id="player" data-plyr-provider="vimeo" data-plyr-embed-id="76979871"></div>
```

### JavaScript

你可以像下面这样将 Plyr 作为 ES6 模块使用：

```js
import Plyr from 'plyr';

const player = new Plyr('#player');
```

或者，你可以在闭合的 `</body>` 标签之前引入 `plyr.js` 脚本，然后在你的 JS 中创建一个 Plyr 实例，如下所示。

```html
<script src="path/to/plyr.js"></script>
<script>
  const player = new Plyr('#player');
</script>
```

有关高级设置的更多信息，请参阅[初始化](#初始化)。

你可以使用我们的 CDN（由 [Cloudflare](https://www.cloudflare.com/) 提供）来加载 JavaScript。共有 2 个版本：一个含 [polyfill](#polyfill)，一个不含。我建议作为应用的一部分单独管理 polyfill，但为了省事，你可以使用含 polyfill 的构建版本。

```html
<script src="https://cdn.plyr.io/3.8.5/plyr.js"></script>
```

……或者……

```html
<script src="https://cdn.plyr.io/3.8.5/plyr.polyfilled.js"></script>
```

### CSS

在你的 `<head>` 中引入 `plyr.css` 样式表。

```html
<link rel="stylesheet" href="path/to/plyr.css" />
```

如果你想为默认 CSS 使用我们的 CDN（由 [Cloudflare](https://www.cloudflare.com/) 提供），可以使用以下内容：

```html
<link rel="stylesheet" href="https://cdn.plyr.io/3.8.5/plyr.css" />
```

### SVG Sprite（图标精灵）

SVG 精灵会自动从我们的 CDN（由 [Cloudflare](https://www.cloudflare.com/) 提供）加载。若要更改此行为，请参阅下方的[配置项](#配置项)。作为参考，CDN 托管的 SVG 精灵位于 `https://cdn.plyr.io/3.8.5/plyr.svg`。

#### 自托管

如果你不想搭建构建系统来以 npm 模块方式引入 Plyr，可以使用预构建的文件。你有几种选择：

- 从上面的 CDN 链接下载文件，它们已经被压缩过了。
- 从 [unpkg](https://unpkg.com/browse/plyr/dist/) 或类似服务下载文件。
- 自己用 `npm i && npm run build` 构建项目，它会安装依赖并在 `dist` 目录输出构建产物。

## 广告

Plyr 已与 [vi.ai](https://vi.ai/publisher-video-monetization/?aid=plyrio) 合作，为你的视频提供变现方案。设置非常简单：

- [注册一个 vi.ai 账号](https://vi.ai/publisher-video-monetization/?aid=plyrio)
- 从代码片段中获取你的发布商 ID（publisher ID）
- 在[配置选项](#配置项)中启用广告并填入你的发布商 ID

有关广告的任何问题可以直接发送给 vi.ai，任何渲染相关的问题请通过 GitHub issues 提出。

如果你不想使用 Vi，可以设置你自己的 `ads.tagUrl` [选项](#配置项)。

## 高级用法

### 自定义 CSS

如果你想更改用于渲染播放器的任何设计令牌（design token），可以使用 [CSS 自定义属性](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)来实现。

以下是这些属性及其用途的列表：

| 名称 | 说明 | 默认值 / 回退值 |
| --- | --- | --- |
| `--plyr-color-main` | 主界面颜色。 | `#00b3ff` |
| `--plyr-video-background` | 视频和海报容器的背景色，用于带 alpha 通道的视频和海报图。 | `rgba(0, 0, 0, 1)` |
| `--plyr-focus-visible-color` | 当元素处于 `:focus-visible`（键盘聚焦）时，焦点样式使用的颜色。 | `--plyr-color-main` |
| `--plyr-badge-background` | 菜单中徽标的背景色。 | `#4a5464` |
| `--plyr-badge-text-color` | 徽标的文字颜色。 | `#ffffff` |
| `--plyr-badge-border-radius` | 徽标使用的圆角。 | `2px` |
| `--plyr-captions-background` | 字幕的背景颜色。 | `rgba(0, 0, 0, 0.8)` |
| `--plyr-captions-text-color` | 字幕文字使用的颜色。 | `#ffffff` |
| `--plyr-control-icon-size` | 控件中图标的尺寸。 | `18px` |
| `--plyr-control-spacing` | 控件之间的间距（有时会用作倍数——例如 `10px / 2 = 5px`）。 | `10px` |
| `--plyr-control-padding` | 控件内部的内边距。 | `--plyr-control-spacing * 0.7`（`7px`） |
| `--plyr-control-radius` | 控件使用的圆角。 | `3px` |
| `--plyr-control-toggle-checked-background` | 已勾选菜单项使用的背景色。 | `--plyr-color-main` |
| `--plyr-video-controls-background` | 视频控件的背景。 | `linear-gradient(rgba(0, 0, 0, 0), rgba(0, 0, 0, 0.75))` |
| `--plyr-video-control-color` | 视频控件的文字/图标颜色。 | `#ffffff` |
| `--plyr-video-control-color-hover` | 当视频控件处于 `:hover`、`:focus` 和 `:focus-visible`（等价）时使用的文字/图标颜色。 | `#ffffff` |
| `--plyr-video-control-background-hover` | 当视频控件处于 `:hover`、`:focus` 和 `:focus-visible`（等价）时使用的背景色。 | `--plyr-color-main` |
| `--plyr-audio-controls-background` | 音频控件的背景。 | `#ffffff` |
| `--plyr-audio-control-color` | 音频控件的文字/图标颜色。 | `#4a5464` |
| `--plyr-audio-control-color-hover` | 当音频控件处于 `:hover`、`:focus` 和 `:focus-visible`（等价）时使用的文字/图标颜色。 | `#ffffff` |
| `--plyr-audio-control-background-hover` | 当音频控件处于 `:hover`、`:focus` 和 `:focus-visible`（等价）时使用的背景色。 | `--plyr-color-main` |
| `--plyr-menu-background` | 菜单的背景色。 | `rgba(255, 255, 255, 0.9)` |
| `--plyr-menu-color` | 菜单项的文字/图标颜色。 | `#4a5464` |
| `--plyr-menu-shadow` | 菜单使用的阴影。 | `0 1px 2px rgba(0, 0, 0, 0.15)` |
| `--plyr-menu-radius` | 菜单的圆角。 | `4px` |
| `--plyr-menu-arrow-size` | 菜单底部箭头的尺寸。 | `6px` |
| `--plyr-menu-item-arrow-color` | 菜单中箭头的颜色。 | `#728197` |
| `--plyr-menu-item-arrow-size` | 菜单中箭头的尺寸。 | `4px` |
| `--plyr-menu-border-color` | 子菜单页顶部返回按钮底部的边框颜色。 | `#dcdfe5` |
| `--plyr-menu-border-shadow-color` | 子菜单页顶部返回按钮边框下方的阴影。 | `#ffffff` |
| `--plyr-progress-loading-size` | 进度条加载状态中条纹的尺寸。 | `25px` |
| `--plyr-progress-loading-background` | 进度条加载状态的背景色。 | `rgba(35, 40, 47, 0.6)` |
| `--plyr-video-progress-buffered-background` | 视频进度条中缓冲指示的填充色。 | `rgba(255, 255, 255, 0.25)` |
| `--plyr-audio-progress-buffered-background` | 音频进度条中缓冲指示的填充色。 | `rgba(193, 200, 209, 0.6)` |
| `--plyr-range-thumb-height` | 进度条拖动滑块（thumb）的高度。 | `13px` |
| `--plyr-range-thumb-background` | 进度条拖动滑块的背景。 | `#ffffff` |
| `--plyr-range-thumb-shadow` | 进度条拖动滑块的阴影。 | `0 1px 1px rgba(215, 26, 18, 0.15), 0 0 0 1px rgba(215, 26, 18, 0.2)` |
| `--plyr-range-thumb-active-shadow-width` | 当进度条拖动滑块处于 `:active`（按下）时阴影的宽度。 | `3px` |
| `--plyr-range-track-height` | 进度条轨道的高度。 | `5px` |
| `--plyr-range-fill-background` | 进度条的填充颜色。 | `--plyr-color-main` |
| `--plyr-video-range-track-background` | 进度条的背景。 | `--plyr-video-progress-buffered-background` |
| `--plyr-video-range-thumb-active-shadow-color` | 当视频进度条滑块处于 `:active`（按下）时阴影的颜色。 | `rgba(255, 255, 255, 0.5)` |
| `--plyr-audio-range-track-background` | 进度条的背景。 | `--plyr-video-progress-buffered-background` |
| `--plyr-audio-range-thumb-active-shadow-color` | 当音频进度条滑块处于 `:active`（按下）时阴影的颜色。 | `rgba(215, 26, 18, 0.1)` |
| `--plyr-tooltip-background` | 提示框（tooltip）的背景色。 | `rgba(255, 255, 255, 0.9)` |
| `--plyr-tooltip-color` | 提示框的文字颜色。 | `#4a5464` |
| `--plyr-tooltip-padding` | 提示框的内边距。 | `calc(var(--plyr-control-spacing) / 2))` |
| `--plyr-tooltip-arrow-size` | 提示框下方箭头的尺寸。 | `4px` |
| `--plyr-tooltip-radius` | 提示框的圆角。 | `3px` |
| `--plyr-tooltip-shadow` | 提示框的阴影。 | `0 1px 2px rgba(0, 0, 0, 0.15)` |
| `--plyr-font-family` | 播放器中使用的字体族。 |  |
| `--plyr-font-size-base` | 基础字号。主要用于字幕。 | `15px` |
| `--plyr-font-size-small` | 较小的字号。主要用于字幕。 | `13px` |
| `--plyr-font-size-large` | 较大的字号。主要用于字幕。 | `18px` |
| `--plyr-font-size-xlarge` | 更大的字号。主要用于字幕。 | `21px` |
| `--plyr-font-size-time` | 时间的字号。 | `--plyr-font-size-small` |
| `--plyr-font-size-menu` | 菜单中使用的字号。 | `--plyr-font-size-small` |
| `--plyr-font-size-badge` | 徽标使用的字号。 | `9px` |
| `--plyr-font-weight-regular` | 常规字重。 | `400` |
| `--plyr-font-weight-bold` | 粗体字重。 | `600` |
| `--plyr-line-height` | 播放器内使用的行高。 | `1.7` |
| `--plyr-font-smoothing` | 是否在播放器内启用字体抗锯齿。 | `false` |

你可以在 CSS 中为所有播放器设置它们：

```css
:root {
  --plyr-color-main: #1ac266;
}
```

……或者针对特定的类名：

```css
.player {
  --plyr-color-main: #1ac266;
}
```

……或者在你的 HTML 中：

```html
<video class="player" style="--plyr-color-main: #1ac266;">...</video>
```

#### Sass

你可以使用 `/src/sass` 中附带的 `plyr.scss` 文件，作为构建流程的一部分，并更改变量以契合你的设计。Sass 要求你使用 [autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer)（你本来就应该用它！），因为所有声明都使用 W3C 标准定义。

HTML 标记采用 BEM 方法论，以 `plyr` 作为块（block），例如 `.plyr__controls`。你可以在配置项中更改类名钩子，以匹配你自己编写的自定义 CSS。更多信息请查看 JavaScript 源码。

### SVG

Plyr 控件中使用的图标是通过一个 SVG 精灵加载的。默认情况下，精灵会自动从我们的 CDN 加载。如果你已经有了一套图标构建系统，可以引入 plyr 的源图标（源图标见 `/src/sprite`）。

#### 使用 `iconUrl` 选项

不过，你可以指定自己的 `iconUrl` 选项，Plyr 会判断该 url 是否为绝对路径、是否因当前浏览器限制而需要通过 AJAX/CORS 加载；如果是相对路径，则直接使用该路径。

如果你的网站使用了 `<base>` 标签，可能需要用到类似这样的方案：[svgfixer.js](https://gist.github.com/leonderijke/c5cf7c5b2e424c0061d2)

关于 SVG 精灵的更多信息：[http://css-tricks.com/svg-sprites-use-better-icon-fonts/](http://css-tricks.com/svg-sprites-use-better-icon-fonts/)；关于 AJAX 技术：[http://css-tricks.com/ajaxing-svg-sprite/](http://css-tricks.com/ajaxing-svg-sprite/)

### 跨域（CORS）

你会注意到示例 `<video>` 元素上的 `crossorigin` 属性。这是因为 TextTrack 字幕是从另一个域名加载的。如果你的 TextTrack 字幕也托管在另一个域名上，你需要添加此属性，并确保你的主机设置了正确的响应头。关于 CORS 的更多信息，请查阅 MDN 文档：[https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS)

如果你需要为预览缩略图请求附带凭据（如 cookie、授权头或证书），请使用 `withCredentials` 选项，如下所示：

```js
const player = new Plyr(video, {
  previewThumbnails: {
    enabled: true,
    src: 'https://cdn.example.com/storyboard.vtt',
    withCredentials: true,
  },
});
```

### 字幕

支持 WebVTT 字幕。要添加字幕轨道，请查看上面的 HTML 示例并找到 `<track>` 元素。务必[校验你的字幕文件](https://quuz.org/webvtt/)。

### JavaScript

#### 初始化

你可以为构造函数指定一系列可用的参数：

- 一个 [CSS 字符串选择器](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)
- 一个 [`HTMLElement`](https://developer.mozilla.org/en/docs/Web/API/HTMLElement)
- 一个 [jQuery](https://jquery.com) 对象

_注意_：如果传入的是 `NodeList`、`Array` 或 jQuery 对象，将使用第一个元素进行设置。要设置多个播放器，请参阅下方的[多个播放器](#多个播放器)。

##### 单个播放器

传入与 [`querySelector`](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector) 兼容的 CSS 字符串选择器：

```js
const player = new Plyr('#player');
```

传入一个 [HTMLElement](https://developer.mozilla.org/en/docs/Web/API/HTMLElement)：

```js
const player = new Plyr(document.getElementById('player'));
```

```js
const player = new Plyr(document.querySelector('.js-player'));
```

HTMLElement 或字符串选择器可以是目标 `<video>`、`<audio>`，或用于嵌入的 `<div>` 容器。

##### 多个播放器

你有两种选择。可以使用简单的数组循环来映射构造函数：

```js
const players = Array.from(document.querySelectorAll('.js-player')).map((p) => new Plyr(p));
```

……或者使用一个静态方法，你可以传入[CSS 字符串选择器](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)、[NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList)、[HTMLElement](https://developer.mozilla.org/en/docs/Web/API/HTMLElement) 的[数组](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)，或 [JQuery](https://jquery.com) 对象：

```js
const players = Plyr.setup('.js-player');
```

两种选项都会返回一个实例数组，顺序与它们在 DOM 中出现的顺序（对于字符串选择器或源 NodeList / Array）一致。

##### 配置项

构造函数的第二个参数是[配置项](#配置项)对象：

```js
const player = new Plyr('#player', {
  title: '示例标题',
});
```

配置可以像上面那样作为对象传给构造函数，也可以在每个目标元素上以 `data-plyr-config` 属性中的 JSON 形式传入：

```html
<video src="/path/to/video.mp4" id="player" controls data-plyr-config='{ "title": "Example Title" }'></video>
```

注意包裹 JSON 的是单引号，对象键名用双引号。只有字符串值需要双引号。

| 选项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enabled` | 布尔值 | `true` | 完全禁用 Plyr。这允许你进行 User Agent 检测或类似操作，以编程方式为特定 UA 启用或禁用 Plyr。见下方示例。 |
| `debug` | 布尔值 | `false` | 在控制台显示调试信息 |
| `controls` | 数组、函数或元素 | `['play-large', 'play', 'progress', 'current-time', 'mute', 'volume', 'captions', 'settings', 'pip', 'airplay', 'fullscreen']` | 如果传入函数，则假定你的方法会返回控件所需的元素或 HTML 字符串。会向你的函数传入三个参数：`id`（播放器的唯一 id）、`seektime`（以秒为单位的跳转步长）和 `title`（媒体标题）。关于 HTML 结构要求，参见 [CONTROLS.md](CONTROLS.md)。 |
| `settings` | 数组 | `['captions', 'quality', 'speed', 'loop']` | 如果使用默认控件，你可以指定在菜单中显示哪些设置项 |
| `i18n` | 对象 | 见 [defaults.js](/src/js/config/defaults.js) | 用于界面内文本的国际化（i18n）。 |
| `loadSprite` | 布尔值 | `true` | 加载通过 `iconUrl` 选项指定的 SVG 精灵（如果是 URL）。如果为 `false`，则假定你自行处理精灵加载。 |
| `iconUrl` | 字符串 | `https://cdn.plyr.io/3.8.5/plyr.svg` | 指定 SVG 精灵的 URL 或路径。更多信息见 [SVG 部分](#svg)。 |
| `iconPrefix` | 字符串 | `plyr` | 为默认控件中使用的图标指定 id 前缀（例如 "plyr-play" 的前缀是 "plyr"）。这是为了防止在你使用自己的 SVG 精灵但使用默认控件时发生冲突。大多数人可以忽略此选项。 |
| `blankVideo` | 字符串 | `https://cdn.plyr.io/static/blank.mp4` | 指定一个空白视频文件的 URL 或路径，用于正确地取消网络请求。 |
| `autoplay`&sup2; | 布尔值 | `false` | 加载时自动播放媒体。如果 `<video>` 或 `<audio>` 元素上存在 `autoplay` 属性，此项会自动设为 true。 |
| `autopause`&sup1; | 布尔值 | `true` | 一次只允许一个播放器播放。 |
| `playsinline`&sup3; | 布尔值 | `true` | 允许在 iOS 上内联播放。注意这对 iPadOS 无效果。 |
| `seekTime` | 数字 | `10` | 用户点击快进或快退时跳转的时间，单位为秒。 |
| `volume` | 数字 | `1` | 0 到 1 之间的数字，表示播放器的初始音量。 |
| `muted` | 布尔值 | `false` | 是否以静音开始播放。如果 `<video>` 或 `<audio>` 元素上存在 `muted` 属性，此项会自动设为 true。 |
| `clickToPlay` | 布尔值 | `true` | 点击（或轻触）视频容器会切换播放/暂停。 |
| `disableContextMenu` | 布尔值 | `true` | 禁用视频上的右键菜单，作为_非常初级_的混淆手段来_辅助_防止内容被下载。 |
| `hideControls` | 布尔值 | `true` | 在以下情况自动隐藏视频控件：2 秒无鼠标或焦点移动、控件元素失焦（tab 切出）、播放开始或进入全屏时。一旦鼠标移动、有控件元素获得焦点或播放被暂停，控件会立即重新出现。 |
| `resetOnEnd` | 布尔值 | false | 播放完成后将播放重置到开头。 |
| `keyboard` | 对象 | `{ focused: true, global: false }` | 为聚焦的播放器启用[键盘快捷键](#快捷键)，或全局启用 |
| `tooltips` | 对象 | `{ controls: false, seek: true }` | `controls`：在 `:hover` 和 `:focus` 时将控件标签显示为提示框（默认情况下标签仅供屏幕阅读器读取）。`seek`：显示一个跳转提示框，指示点击时媒体会跳转到何处。 |
| `duration` | 数字 | `null` | 为媒体指定自定义时长。 |
| `displayDuration` | 布尔值 | `true` | 在 "metadataloaded" 事件时（启动时）在当前时间显示区域显示媒体时长。这仅在 `preload` 属性未设为 `none`（或根本未设置）且你选择不显示时长（见 `controls` 选项）时有效。 |
| `invertTime` | 布尔值 | `true` | 将当前时间显示为倒计时，而非递增计数。 |
| `toggleInvert` | 布尔值 | `true` | 允许用户点击来切换上述显示方式。 |
| `listeners` | 对象 | `null` | 允许在默认处理器之前将事件监听器绑定到控件。可用的监听器见 `defaults.js`。如果你的处理器阻止了事件的默认行为（`event.preventDefault()`），默认处理器将不会触发。 |
| `captions` | 对象 | `{ active: false, language: 'auto', update: false }` | `active`：切换字幕是否默认激活。`language`：设置要加载的默认语言（如果可用）。'auto' 使用浏览器语言。`update`：监听轨道变化并更新菜单。某些流媒体库需要此项，但可能导致语言选项不可选。 |
| `fullscreen` | 对象 | `{ enabled: true, fallback: true, iosNative: false, container: null }` | `enabled`：切换是否启用全屏。`fallback`：允许回退到整窗方案（`true`/`false`/`'force'`）。`iosNative`：进入全屏时是否使用 iOS 原生全屏（无自定义控件）。`container`：播放器元素某个祖先元素的选择器，允许上下文内容在全屏模式下保持可见。非祖先元素会被忽略。 |
| `ratio` | 字符串 | `null` | 为所有视频强制设定宽高比。格式为 `'w:h'` —— 例如 `'16:9'` 或 `'4:3'`。如果不指定，HTML5 和 Vimeo 默认使用视频的原生分辨率。由于 YouTube 通过 SDK 无法获取尺寸信息，因此强制使用 16:9 作为合理的默认值。 |
| `storage` | 对象 | `{ enabled: true, key: 'plyr' }` | `enabled`：允许使用本地存储保存用户设置。`key`：要使用的键名。 |
| `speed` | 对象 | `{ selected: 1, options: [0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 4] }` | `selected`：默认播放速度。`options`：在界面中显示的速度选项。YouTube 和 Vimeo 会忽略 0.5-2 范围之外的任何选项，因此该范围外的选项会被自动隐藏。 |
| `quality` | 对象 | `{ default: 576, options: [4320, 2880, 2160, 1440, 1080, 720, 576, 480, 360, 240] }` | `default` 是默认画质级别（如果你的源中存在）。`options` 是要显示的选项。它用于过滤可用的源。 |
| `loop` | 对象 | `{ active: false }` | `active`：是否循环当前视频。如果 `<video>` 或 `<audio>` 元素上存在 `loop` 属性，此项会自动设为 true。这是一个对象，以便支持未来的功能。 |
| `ads` | 对象 | `{ enabled: false, publisherId: '', tagUrl: '' }` | `enabled`：是否启用广告。`publisherId`：你唯一的 [vi.ai](https://vi.ai/publisher-video-monetization/?aid=plyrio) 发布商 ID。`tagUrl`：如果你不使用 Vi，这是自定义 VAST 标签的 URL。 |
| `urls` | 对象 | 见源码。 | 如果你想覆盖任何 API URL，可以在此进行。你也可以为下载按钮设置自定义下载 URL。 |
| `vimeo` | 对象 | `{ byline: false, portrait: false, title: false, speed: true, transparent: false }` | 见 [Vimeo 嵌入选项](https://github.com/vimeo/player.js/#embed-options)。其中一些会根据其他配置项自动设置，即：`loop`、`autoplay`、`muted`、`gesture`、`playsinline` |
| `youtube` | 对象 | `{ noCookie: false, rel: 0, showinfo: 0, iv_load_policy: 3, modestbranding: 1 }` | 见 [YouTube 嵌入选项](https://developers.google.com/youtube/player_parameters#Parameters)。唯一的自定义选项是 `noCookie`，用于使用不使用 cookie 的 YouTube 替代方案（对 GDPR 等很有用）。一些会根据其他配置项自动设置，即：`autoplay`、`hl`、`controls`、`disablekb`、`playsinline`、`cc_load_policy`、`cc_lang_pref`、`widget_referrer` |
| `previewThumbnails` | 对象 | `{ enabled: false, src: '', withCredentials: false }` | `enabled`：是否启用预览缩略图（需由你自行生成）。`src`：必须是字符串或字符串数组，表示包含图片 URL 的 VTT 文件的 URL。请在下方了解更多关于[预览缩略图](#预览缩略图)的信息。`withCredentials`：是否为请求附带凭据（如 cookie 和授权头）。 |
| `mediaMetadata` | 对象 | `{ title: '', artist: '', album: '', artwork: [] }` | Media Session API 的 [MediaMetadata](https://developer.mozilla.org/en-US/docs/Web/API/MediaMetadata) 接口允许网页提供富媒体元数据，以便在平台 UI 中展示。 |
| `markers` | 对象 | `{ enabled: false, points: [] }` | `enabled`：是否启用标记。`points` 是 `{ time: number; label: string; }` 对象的数组，其中 `time` 表示标记的秒数位置，`label` 是要显示的 HTML 字符串。 |

1. 仅 Vimeo
2. 通常不推荐自动播放，因为它被视为负面的用户体验。许多浏览器也禁用了它。在提 issue 之前，请先做好功课。更多信息见：
   - <https://webkit.org/blog/6784/new-video-policies-for-ios/>
   - <https://developers.google.com/web/updates/2017/09/autoplay-policy-changes>
   - <https://hacks.mozilla.org/2019/02/firefox-66-to-block-automatically-playing-audible-video-and-audio/>
3. YouTube 不支持通过其 API 以编程方式切换原生全屏播放器。这意味着在 iOS 上你有两个选择，都不完美：
   - 使用回退/模拟的全屏选项，覆盖整个视口（这是默认行为）
   - 将 `playsinline` 设为 `false` 和/或 `fullscreen.iosNative` 设为 `true` —— 任一选项都会隐藏界面中的全屏切换按钮（由于上述 API 问题），并意味着 iOS 会用其原生播放器播放视频。

## API

Plyr 对象上有方法、setter 和 getter。

### 对象

访问 Plyr 对象最简单的方式是将你调用构造函数时的返回值赋给一个变量。例如：

```js
const player = new Plyr('#player', {/* 配置项 */});
```

你也可以通过任何事件访问该对象：

```js
element.addEventListener('ready', (event) => {
  const player = event.detail.plyr;
});
```

### 方法

方法使用示例：

```js
player.play(); // 开始播放
player.fullscreen.enter(); // 进入全屏
```

| 方法 | 参数 | 说明 |
| --- | --- | --- |
| `play()`&sup1; | - | 开始播放。 |
| `pause()` | - | 暂停播放。 |
| `togglePlay(toggle)`&sup1; | 布尔值 | 切换播放状态，如果不传参数，将根据当前状态切换。 |
| `stop()` | - | 停止播放并重置到开头。 |
| `restart()` | - | 重新开始播放。 |
| `rewind(seekTime)` | 数字 | 按指定的跳转时间快退。如果不传参数，将使用默认跳转时间。 |
| `forward(seekTime)` | 数字 | 按指定的跳转时间快进。如果不传参数，将使用默认跳转时间。 |
| `increaseVolume(step)` | 数字 | 按指定的步长增加音量。如果不传参数，将使用默认步长。 |
| `decreaseVolume(step)` | 数字 | 按指定的步长降低音量。如果不传参数，将使用默认步长。 |
| `toggleCaptions(toggle)` | 布尔值 | 切换字幕显示。如果不传参数，将根据当前状态切换。 |
| `fullscreen.enter()` | - | 进入全屏。如果不支持全屏，则使用回退的"整窗/整视口"方案。 |
| `fullscreen.exit()` | - | 退出全屏。 |
| `fullscreen.toggle()` | - | 切换全屏。 |
| `airplay()` | - | 在支持的设备上触发 AirPlay 对话框。 |
| `setPreviewThumbnails(source: PreviewThumbnailsOptions)` | - | 为当前源设置预览缩略图。 |
| `toggleControls(toggle)` | 布尔值 | 切换控件显示（仅视频）。可传入真值以强制开启/关闭。 |
| `on(event, function)` | 字符串、函数 | 为指定事件添加一个事件监听器。 |
| `once(event, function)` | 字符串、函数 | 为指定事件添加一次性的事件监听器。 |
| `off(event, function)` | 字符串、函数 | 移除指定事件的事件监听器。 |
| `supports(type)` | 字符串 | 检查是否支持某个 mime 类型。 |
| `destroy()` | - | 销毁实例并回收相关元素的内存。 |

1. 对于 HTML5 播放器，据 MDN 所述，在撰写本文时，`play()` 会在大多数浏览器（如 Chrome、Firefox、Opera、Safari 和 Edge）中返回一个 [`Promise`]。

### Getter 和 Setter

Setter 使用示例：

```js
player.volume = 0.5; // 将音量设为 50%
player.currentTime = 10; // 跳转到 10 秒处
```

Getter 使用示例：

```js
player.volume; // 0.5;
player.currentTime; // 10
player.fullscreen.active; // false;
```

| 属性 | 读取 | 写入 | 说明 |
| --- | --- | --- | --- |
| `isHTML5` | ✓ | - | 返回布尔值，指示当前播放器是否为 HTML5。 |
| `isEmbed` | ✓ | - | 返回布尔值，指示当前播放器是否为嵌入式播放器。 |
| `playing` | ✓ | - | 返回布尔值，指示当前播放器是否正在播放。 |
| `paused` | ✓ | - | 返回布尔值，指示当前播放器是否已暂停。 |
| `stopped` | ✓ | - | 返回布尔值，指示当前播放器是否已停止。 |
| `ended` | ✓ | - | 返回布尔值，指示当前播放器是否已播放完毕。 |
| `buffered` | ✓ | - | 返回 0 到 1 之间的浮点数，指示媒体已缓冲了多少。 |
| `currentTime` | ✓ | ✓ | 获取或设置播放器的当前时间。setter 接受一个以秒为单位的浮点数。 |
| `seeking` | ✓ | - | 返回布尔值，指示当前播放器是否正在跳转。 |
| `duration` | ✓ | - | 返回当前媒体的时长。 |
| `volume` | ✓ | ✓ | 获取或设置播放器的音量。setter 接受 0 到 1 之间的浮点数。 |
| `muted` | ✓ | ✓ | 获取或设置播放器的静音状态。setter 接受一个布尔值。 |
| `hasAudio` | ✓ | - | 返回布尔值，指示当前媒体是否含有音频轨道。 |
| `speed` | ✓ | ✓ | 获取或设置播放速度。setter 接受你在配置中指定的选项之一。通常最小值应为 0.5。 |
| `quality`&sup1; | ✓ | ✓ | 获取或设置播放画质。setter 接受你在配置中指定的选项之一。 |
| `loop` | ✓ | ✓ | 获取或设置播放器当前的循环状态。setter 接受一个布尔值。 |
| `source` | ✓ | ✓ | 获取或设置播放器当前的源。setter 接受一个对象。示例见下方[source setter](#source-setter)。 |
| `poster` | ✓ | ✓ | 获取或设置播放器当前的海报图。setter 接受一个字符串，即更新后的海报图 URL。 |
| `previewThumbnails` | ✓ | ✓ | 获取或设置播放器当前的预览缩略图源。setter 接受一个字符串。 |
| `autoplay` | ✓ | ✓ | 获取或设置播放器的自动播放状态。setter 接受一个布尔值。 |
| `currentTrack` | ✓ | ✓ | 通过索引获取或设置字幕轨道。`-1` 表示轨道缺失或字幕未激活。 |
| `language` | ✓ | ✓ | 获取或设置播放器首选的字幕语言。setter 接受一个 ISO 两位字母语言代码。支持的语言取决于你包含的字幕。如果你的字幕没有任何语言数据，或你有多条相同语言的轨道，你可能想改用 `currentTrack`。 |
| `fullscreen.active` | ✓ | - | 返回布尔值，指示当前播放器是否处于全屏模式。 |
| `fullscreen.enabled` | ✓ | - | 返回布尔值，指示当前播放器是否启用了全屏。 |
| `pip`&sup1; | ✓ | ✓ | 获取或设置播放器的画中画状态。setter 接受一个布尔值。目前仅 Safari 10+（在 MacOS Sierra+ 和 iOS 10+ 上）和 Chrome 70+ 支持。 |
| `ratio` | ✓ | ✓ | 获取或设置视频宽高比。setter 接受一个与 `ratio` 选项格式相同的字符串。 |
| `download` | ✓ | ✓ | 获取或设置下载按钮的 URL。setter 接受一个包含有效绝对 URL 的字符串。 |

1. 仅 HTML5

#### `.source` setter

这允许你动态更改播放器的源和类型。

视频示例：

```js
player.source = {
  type: 'video',
  title: '示例标题',
  sources: [
    {
      src: '/path/to/movie.mp4',
      type: 'video/mp4',
      size: 720,
    },
    {
      src: '/path/to/movie.webm',
      type: 'video/webm',
      size: 1080,
    },
  ],
  poster: '/path/to/poster.jpg',
  previewThumbnails: {
    src: '/path/to/thumbnails.vtt',
  },
  tracks: [
    {
      kind: 'captions',
      label: 'English',
      srclang: 'en',
      src: '/path/to/captions.en.vtt',
      default: true,
    },
    {
      kind: 'captions',
      label: 'French',
      srclang: 'fr',
      src: '/path/to/captions.fr.vtt',
    },
  ],
};
```

音频示例：

```js
player.source = {
  type: 'audio',
  title: '示例标题',
  sources: [
    {
      src: '/path/to/audio.mp3',
      type: 'audio/mp3',
    },
    {
      src: '/path/to/audio.ogg',
      type: 'audio/ogg',
    },
  ],
};
```

YouTube 示例：

```js
player.source = {
  type: 'video',
  sources: [
    {
      src: 'bTqVqk7FSmY',
      provider: 'youtube',
    },
  ],
};
```

Vimeo 示例：

```js
player.source = {
  type: 'video',
  sources: [
    {
      src: '76979871',
      provider: 'vimeo',
    },
  ],
};
```

_注意：_ YouTube 和 Vimeo 的 `src` 属性可以是视频 ID，也可以是完整的 URL。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `type` | 字符串 | `video` 或 `audio`。_注意：_ 目前不支持将 YouTube 和 Vimeo 作为音频源。 |
| `title` | 字符串 | _可选。_ 新媒体的标题。用于播放按钮和外部容器的 `aria-label` 属性。YouTube 和 Vimeo 会自动填充。 |
| `sources` | 数组 | 这是一个源对象数组。对于 HTML5 媒体，此对象的属性会直接映射为 HTML 属性，因此如有需要可以添加更多属性。 |
| `poster`&sup1; | 字符串 | 海报图的 URL（仅 HTML5 视频）。 |
| `tracks`&sup1; | 字符串 | 轨道对象数组。数组中的每个元素直接映射为一个 track 元素，且任何键都直接映射为 HTML 属性，因此如上例会渲染为 `<track kind="captions" label="English" srclang="en" src="..." default>`，法语版本类似。布尔值会被转换为 HTML5 的无值属性。 |
| `previewThumbnails`&sup1; | 对象 | 与 `previewThumbnails` 构造函数选项中的对象相同。这意味着你可以通过 `src` 键更改缩略图 vtt，或通过传入 `{ enabled: false }` 为下一个视频禁用缩略图插件。 |

1. 仅 HTML5

## 事件

你可以在设置了 Plyr 的目标元素上监听事件（见表格下方的示例）。某些事件仅适用于 HTML5 音频和视频。使用你的实例引用，你可以使用 `on()` API 方法或 `addEventListener()`。可以通过 `event.detail.plyr` 属性以这种方式访问 API。示例如下：

```js
player.on('ready', (event) => {
  const instance = event.detail.plyr;
});
```

### 标准媒体事件

| 事件类型 | 说明 |
| --- | --- |
| `progress` | 定期发送，以通知相关方媒体的下载进度。关于当前已下载媒体量的信息可在媒体元素的 `buffered` 属性中获取。 |
| `playing` | 当媒体开始播放时发送（无论是首次、暂停之后，还是结束后重新开始）。 |
| `play` | 当媒体在暂停后开始播放时发送；即在此前的 `pause` 事件之后恢复播放时。 |
| `pause` | 当播放被暂停时发送。 |
| `timeupdate` | 元素的 `currentTime` 属性所指示的时间已改变。 |
| `volumechange` | 当音量改变时发送（包括设置音量时和 `muted` 状态改变时）。 |
| `seeking` | 当跳转操作开始时发送。 |
| `seeked` | 当跳转操作完成时发送。 |
| `ratechange` | 当播放速度改变时发送。 |
| `ended` | 当播放完成时发送。_注意：_ 如果 `autoplay` 为 true，则不会触发。 |
| `enterfullscreen` | 当播放器进入全屏模式时发送（无论是真正的全屏，还是旧版浏览器的整窗回退方案）。 |
| `exitfullscreen` | 当播放器退出全屏模式时发送。 |
| `captionsenabled` | 当字幕被启用时发送。 |
| `captionsdisabled` | 当字幕被禁用时发送。 |
| `languagechange` | 当字幕语言被更改时发送。 |
| `controlshidden` | 当控件被隐藏时发送。 |
| `controlsshown` | 当控件被显示时发送。 |
| `ready` | 当实例已准备好接受 API 调用时触发。 |

#### 仅 HTML5

| 事件类型 | 说明 |
| --- | --- |
| `loadstart` | 当媒体开始加载时发送。 |
| `loadeddata` | 媒体的第一帧已加载完成。 |
| `loadedmetadata` | 媒体的元数据已加载完成；所有属性现在都包含了尽可能多的有用信息。 |
| `qualitychange` | 播放画质已改变。 |
| `canplay` | 当已有足够数据可以播放媒体（至少能播放几帧）时发送。这对应 `HAVE_ENOUGH_DATA` 的 `readyState`。 |
| `canplaythrough` | 当就绪状态变为 `CAN_PLAY_THROUGH` 时发送，表示在下载速率至少保持当前水平的前提下，整个媒体可以不间断地播放。_注意：_ 在 Firefox 中手动设置 `currentTime` 最终会触发 `canplaythrough` 事件。其他浏览器可能不会触发此事件。 |
| `stalled` | 当用户代理正尝试获取媒体数据，但数据意外地迟迟未到时发送。 |
| `waiting` | 当请求的操作（如播放）因等待另一操作（如跳转）完成而被延迟时发送。 |
| `emptied` | 媒体已变为空；例如，如果媒体已经被加载（或部分加载），并调用了 `load()` 方法重新加载，则会发送此事件。 |
| `cuechange` | 当 `TextTrack` 改变了当前显示的提示（cue）时发送。 |
| `error` | 当发生错误时发送。元素的 `error` 属性包含更多信息。 |

#### 仅 YouTube

| 事件类型 | 说明 |
| --- | --- |
| `statechange` | 播放器的状态已改变。代码可通过 `event.detail.code` 访问。可能的值：`-1`：未开始，`0`：已结束，`1`：播放中，`2`：已暂停，`3`：缓冲中，`5`：视频已就绪。更多信息见 [YouTube 文档](https://developers.google.com/youtube/iframe_api_reference#onStateChange)。 |

_注意：_ 这些事件也会沿 DOM 冒泡。事件目标将是容器元素。

部分事件细节借鉴自 [MDN](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Media_events)。

## 嵌入（Embeds）

目前支持 YouTube 和 Vimeo，其功能与 HTML5 视频非常相似。所有类型都提供相似的事件和 API 方法。但如果你想直接访问这些 API，可以通过播放器对象的 `embed` 属性来实现——例如 `player.embed`。然后你可以使用第三方 API 的相关方法。关于各自 API 的更多信息：

- [YouTube iframe API 参考](https://developers.google.com/youtube/iframe_api_reference)
- [Vimeo player.js 参考](https://github.com/vimeo/player.js)

_注意_：并非所有 API 方法都能 100% 生效。实际效果可能因情况而异。尽可能使用 Plyr 的 API 会更好。

## 快捷键

默认情况下，播放器在获得焦点时会绑定以下键盘快捷键。如果你将 `global` 选项设为 `true`，且文档中只有一个播放器，那么只要焦点不在需要输入的元素上，任何元素获得焦点时快捷键都会生效。

| 按键 | 动作 |
| --- | --- |
| `0` 到 `9` | 分别跳转到 0% 到 90% |
| `space`（空格） | 切换播放 |
| `K` | 切换播放 |
| &larr;（左箭头） | 按 `seekTime` 选项设置的时长后退 |
| &rarr;（右箭头） | 按 `seekTime` 选项设置的时长前进 |
| &uarr;（上箭头） | 增大音量 |
| &darr;（下箭头） | 减小音量 |
| `M` | 切换静音 |
| `F` | 切换全屏 |
| `C` | 切换字幕 |
| `L` | 切换循环 |

## 预览缩略图

正如演示中那样，当你将鼠标悬停在进度条上或在主视频区域拖动进度时，可以显示预览缩略图。这可用于所有视频类型，但当然以 HTML5 最为简单。你需要自行生成精灵图或图片。这可以通过诸如 AWS Transcoder 之类的工具生成帧，然后将它们合成为一张精灵图来实现。出于性能原因推荐使用精灵图——它们下载更快，也更容易压缩成小文件，从而加载更快。

你可以查看示例 VTT 文件（[这里](https://cdn.plyr.io/static/demo/thumbs/100p.vtt)和[这里](https://cdn.plyr.io/static/demo/thumbs/240p.vtt)），了解精灵图的实现方式。坐标在 URL 中以 `xywh` 形式设置，顺序为 X 偏移、Y 偏移、宽度、高度（例如 `240p-00001.jpg#xywh=1708,480,427,240` 表示距左偏移 `1708px`、距顶偏移 `480px`、尺寸 `427x240px`）。如果你想为每一帧使用单独的图片，这也是可行的，但会更慢，导致体验下降。

## 全屏

所有[当前支持全屏](http://caniuse.com/#feat=fullscreen)的浏览器都支持 Plyr 中的全屏功能。

## 浏览器支持

Plyr 支持大多数_现代_浏览器的最近 2 个版本。

| 浏览器 | 是否支持 |
| --- | --- |
| Safari | ✓ |
| Mobile Safari | ✓&sup1; |
| Firefox | ✓ |
| Chrome | ✓ |
| Opera | ✓ |
| Edge | ✓ |
| IE11 | ✓&sup3; |
| IE10 | ✓<sup>2,3</sup> |

1. iPhone 上的 Mobile Safari 会强制对 `<video>` 使用原生播放器，除非存在 `playsinline` 属性。音量控件也被禁用，因为它们是由设备全局控制的。
2. 使用原生播放器（不支持 `<progress>` 或 `<input type="range">`），但支持 API。无原生全屏支持，可使用回退方案（见[配置项](#配置项)）。
3. 需要 polyfill。见下文。

### Polyfill

Plyr 使用了 ES6，而并非所有浏览器都已完全支持它。这意味着某些功能需要通过 polyfill 才能使用，否则你会遇到问题。我们选择不把额外的 JS 强加给约 90% 已支持这些特性的用户，而是将 polyfill 的工作留给你根据自己的需求来处理。

### 检查支持情况

你可以使用这个静态方法来检查支持情况。例如：

```js
const supported = Plyr.supported('video', 'html5');
```

参数为：

- 媒体类型（`'audio' | 'video'`）
- 提供方（`'html5' | 'youtube' | 'vimeo'`）

### 以编程方式禁用支持

`enabled` 选项可用于禁用某些 User Agent。例如，如果你不想在智能手机上使用 Plyr，可以这样写：

```js
{
  enabled: !/Android|webOS|iPhone|iPad|iPod|BlackBerry/i.test(navigator.userAgent);
}
```

如果被禁用的 User Agent 原生支持 `<video>` 和 `<audio>`，则会使用原生播放器。

## 插件与组件

一些很棒的人为 CMS 制作了插件，并为 JavaScript 框架制作了组件：

| 类型 | 维护者 | 链接 |
| --- | --- | --- |
| WordPress | Brandon Lavigne（[@drrobotnik](https://github.com/drrobotnik)） | [https://wordpress.org/plugins/plyr/](https://wordpress.org/plugins/plyr/) |
| Angular | Simon Bobrov（[@smnbbrv](https://github.com/smnbbrv)） | [https://github.com/smnbbrv/ngx-plyr](https://github.com/smnbbrv/ngx-plyr) |
| React | Chintan Prajapati（[@chintan9](https://github.com/chintan9)） | [https://github.com/chintan9/plyr-react](https://github.com/chintan9/plyr-react) |
| Vue | Gabe Dunn（[@redxtech](https://github.com/redxtech)） | [https://github.com/redxtech/vue-plyr](https://github.com/redxtech/vue-plyr) |
| Neos | Jon Uhlmann（[@jonnitto](https://github.com/jonnitto)） | [https://packagist.org/packages/jonnitto/plyr](https://packagist.org/packages/jonnitto/plyr) |
| Kirby | Dominik Pschenitschni（[@dpschen](https://github.com/dpschen)） | [https://github.com/dpschen/kirby-plyrtag](https://github.com/dpschen/kirby-plyrtag) |
| REDAXO | FriendsOfRedaxo / skerbis（[@skerbis](https://friendsofredaxo.github.io)） | [https://github.com/FriendsOfREDAXO/plyr](https://github.com/FriendsOfREDAXO/plyr) |
| svelte-plyr | Ben Woodward / benwoodward（[@benwoodward](https://github.com/benwoodward)） | [https://github.com/benwoodward/svelte-plyr](https://github.com/benwoodward/svelte-plyr) |

## 问题反馈

如果你发现 Plyr 有任何异常，请通过 GitHub issue 追踪器告诉我们。

## 作者

Plyr 由 [@sam_potts](https://twitter.com/sam_potts) / [sampotts.dev](http://sampotts.dev) 在各位出色的[贡献者](https://github.com/sampotts/plyr/graphs/contributors)的帮助下开发。

## 媒体报道

- [ProductHunt](https://www.producthunt.com/tech/plyr)
- [The Changelog](http://thechangelog.com/plyr-simple-html5-media-player-custom-controls-webvtt-captions/)
- [HTML5 Weekly #177](http://html5weekly.com/issues/177)
- [Responsive Design #149](http://us4.campaign-archive2.com/?u=559bc631fe5294fc66f5f7f89&id=451a61490f)
- [Web Design Weekly #174](https://web-design-weekly.com/2015/02/24/web-design-weekly-174/)
- [Front End Focus #177](https://frontendfoc.us/issues/177)
- [Hacker News](https://news.ycombinator.com/item?id=9136774)
- [Web Platform Daily](http://webplatformdaily.org/releases/2015-03-04)
- [LayerVault Designer News](https://news.layervault.com/stories/45394-plyr--a-simple-html5-media-player)
- [The Treehouse Show #131](https://teamtreehouse.com/library/episode-131-origami-react-responsive-hero-images)
- [noupe.com](http://www.noupe.com/design/html5-plyr-is-a-responsive-and-accessible-video-player-94389.html)

## 使用案例

- [Selz.com](https://selz.com)
- [Peugeot.fr](http://www.peugeot.fr/marque-et-technologie/technologies/peugeot-i-cockpit.html)
- [Peugeot.de](http://www.peugeot.de/modelle/modellberater/208-3-turer/fotos-videos.html)
- [TomTom.com](http://prioritydriving.tomtom.com/)
- [DIGBMX](http://digbmx.com/)
- [Grime Archive](https://grimearchive.com/)
- [Koel - 好用的音乐流媒体方案](https://koel.dev/)
- [Oscar Radio](http://oscar-radio.xyz/)
- [Sparkk TV](https://www.sparkktv.com/)
- [@halfhalftravel](https://www.halfhalftravel.com/)
- [BitChute](https://www.bitchute.com)
- [Rutheneum-Bote](https://gymnasium-rutheneum.de/content/newspaper/kreativwettbewe)
- [pressakey.com | 电子游戏博客杂志](https://pressakey.com)
- [STROLLÿN: Work with a View](https://strollyn.com)
- [CFDA Runway360](https://runway360.cfda.com/)
- [NKLAV | 电影人](https://nklav.com)
- [GDI.JS.ORG - Google Drive Index](https://gitlab.com/GoogleDriveIndex/Google-Drive-Index)

如果你想被加入这个列表，请提交一个 pull request。很期待看到你是如何使用 Plyr 的 😎

## 有用链接与致谢

- [PayPal 的无障碍 HTML5 视频播放器（Plyr 最初移植自它）](https://github.com/paypal/accessible-html5-video-player)
- [一份很棒的日语版 Plyr 指南！](http://syncer.jp/how-to-use-plyr-io) 作者 [@arayutw](https://twitter.com/arayutw)

## 鸣谢

- 感谢 [Cloudflare](https://www.cloudflare.com/) 提供 CDN 和 DNS 服务。
- 感谢 [Sentry](https://sentry.io/) 为演示网站提供错误日志服务。
- 感谢 [Fastly](https://fastly.com/) 过去提供的 CDN 服务。

### 贡献者

#### 代码贡献者

本项目的存在归功于所有贡献的人。[[参与贡献](CONTRIBUTING.md)]。

##### 个人

##### 组织

## 版权与许可证

[MIT 许可证](LICENSE.md)
