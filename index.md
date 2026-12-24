# [**GreasyFork Scripts**](https://f9y4ng.github.io/GreasyFork-Scripts/) (F9y4ng) [![WIKI](https://img.shields.io/badge/WIKI-GREASYFORK%20SCRIPTS-brightgreen.svg?logo=github "wiki")](https://github.com/F9y4ng/GreasyFork-Scripts/wiki)

**页面语言** (**Language**) | 中文 (Chinese) | [英语 (English)](index_en.md)

[![LICENSE](https://img.shields.io/badge/License-GPL--3.0--only-blue.svg?style=for-the-badge&logo=github "LICENSE")](https://github.com/F9y4ng/GreasyFork-Scripts/blob/master/LICENSE)
[![LAST COMMIT](https://img.shields.io/github/last-commit/F9y4ng/GreasyFork-Scripts?color=blue&logo=github&style=for-the-badge "LAST COMMIT")](https://github.com/F9y4ng/GreasyFork-Scripts/commits/master)
[![ISSUES](https://img.shields.io/github/issues/F9y4ng/GreasyFork-Scripts?logo=github&style=for-the-badge "ISSUES")](https://github.com/F9y4ng/GreasyFork-Scripts/issues)
[![STARS](https://img.shields.io/github/stars/F9y4ng/GreasyFork-Scripts?color=brightgreen&logo=github&style=for-the-badge "STARS")](https://github.com/F9y4ng/GreasyFork-Scripts/stargazers)

- 请先安装**脚本管理器**扩展(如：Tampermonkey, Violentmonkey, Greasemonkey 等)，再**安装脚本**。
- **Chrome** 推荐安装 **Tampermonkey**，**Firefox** 推荐安装 **Violentmonkey**，**Safari** 推荐安装 **Tampermonkey/Userscripts**。
- 使用 **Adguard桌面版** 或 **Userscripts** 等脚本管理器，可通过 [键盘快捷键](https://github.com/F9y4ng/GreasyFork-Scripts/wiki/%E5%AD%97%E4%BD%93%E6%B8%B2%E6%9F%93%EF%BC%88%E8%87%AA%E7%94%A8%E8%84%9A%E6%9C%AC%EF%BC%89#user-content-hotkey) 呼出脚本管理菜单。

***

### 加入 Telegram 频道（频道名称：GreasyFork-Scripts）
* 频道地址：[https://t.me/+1e8Ebdy-mtdhY2Rl](https://t.me/+1e8Ebdy-mtdhY2Rl)
* 如果您喜欢本项目，请在Github主页的右上角 ⭐Start 它，感谢您的支持。
* 此频道用于讨论桌面浏览器的用户脚本的问题反馈和功能建议。

***

# 字体渲染（自用脚本） `Font Rendering.user.js`
 　[[查看源代码](https://github.com/F9y4ng/GreasyFork-Scripts/blob/master/Font%20Rendering.user.js)] 　[[安装此脚本](https://github.com/F9y4ng/GreasyFork-Scripts/raw/master/Font%20Rendering.user.js)] 　[[访问 GreasyFork](https://greasyfork.org/scripts/416688)] _（GreasyFork不再处理Issues反馈）_

简介：无需安装 MacType，即可享受细腻、高质感的网页字体渲染体验。脚本默认采用“微软雅黑”，并支持自由替换为任意本地字体。针对进阶排版需求，集成了字体重写、抗锯齿平滑、动态缩放、描边阴影、白名单样式过滤及自定义等宽字体等深度定制功能。完美支持“全局渲染”与“站点独立配置”双模式，点击图标或使用快捷键即可随时唤出设置面板，全面兼容主流浏览器、脚本管理器及各类常用扩展。

* [新手上路，请使用前仔细阅读脚本使用说明，以及当前页面内相关注意事项。](https://github.com/F9y4ng/GreasyFork-Scripts/wiki/%E5%AD%97%E4%BD%93%E6%B8%B2%E6%9F%93%EF%BC%88%E8%87%AA%E7%94%A8%E8%84%9A%E6%9C%AC%EF%BC%89)
* 脚本错误、异常请反馈至[[Issues](https://github.com/F9y4ng/GreasyFork-Scripts/issues)], 字体、渲染样式、乱码问题请反馈至[[Discussions](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/categories/%E9%97%AE%E7%AD%94%E4%B8%93%E5%8C%BA-question-answer)]。
* 为保证您的数据安全，请及时备份您的本地数据！请勿使用来源未知的备份文件。

### version 2026.12.05.1 - 更新日志： 【🔥[安装此脚本](https://github.com/F9y4ng/GreasyFork-Scripts/raw/master/Font%20Rendering.user.js)】

```log
@ 优化网站内联 Style CSP 策略的检测机制。
@ 优化粗体样式描边修正函数的性能和内存处理。
@ 修复一些已知问题，优化代码，优化样式。
```

## 字体渲染新版本，使用前请注意以下事项：

- 新版脚本中**内置了默认的字体渲染样式，该样式为我的本地配置，并不能完美适配于你的计算机**。所以，首次使用时，如果出现渲染效果没有达到理想状态，属于**正常情况**。请根据**自有显示器的配置及设置**，通过**脚本配置界面**修正相关参数来达到最佳显示效果。
- 老用户从旧版本升级至最新版时，如遇到样式异常，可通过重置功能重置数据来使用最新规则来尝试纠正问题。大版本（数据重建）更新不建议您使用备份还原，请重新配置参数并保存，并重新备份新数据。
- **注意**：在Win10/Win11下，不论高分屏或低分屏，只要系统或浏览器应用150%以上缩放率即可获得最佳渲染效果，这是Windows默认渲染机制所决定的。

### 脚本加载延迟的处理办法
* [脚本延迟加载造成页面二次渲染问题的解决办法](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/368)

### 其他有用的链接
- [如何针对不同显示器与浏览器设定最佳渲染参数？](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/160)
- [个别网站样式错误修正配置分享。（不定期更新）](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/42)
- [分享：关于分别设置英文字体和中文字体的方法。](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/83)

## 问题反馈

**注意**：使用浏览器、脚本管理器的`Beta、Dev、Canary、Nightly`等测试分支可能出现未知的兼容错误，通常情况下我们不会修正测试版本引发的错误。因有极小概率发生数据被异常初始化，**请及时备份您的本地数据！！！**

**反馈问题**：反馈脚本错误或样式问题，请把**仅使用本脚本**情况下发生问题的**访问网址**、使用的**浏览器版本**、**脚本管理器版本**、**错误截图**、以及**操作流程**或**错误提示**（如果有的话）发出来，你遇到的问题不一定能在我本地复现。
> ### 如何提供脚本错误日志？ _`New`_
> 
> 1. 先打开脚本调试开关：向URL添加`?whoami=F9y4ng`或`&whoami=F9y4ng`，开启调试模式。
> 2. 在浏览器中按**F12**打开控制台，刷新，操作直至复现问题，在控制台空白处右键选择**另存为...**。
> 3. 进行 **错误报告（Bug report）**，并将保存好的日志文件打包上传至 [Github ISSUES](https://github.com/F9y4ng/GreasyFork-Scripts/issues)。
> 4. 日常使用时，请勿开启脚本调试开关，以免造成脚本执行缓慢或页面卡顿等情况。

## 字体的添加
如果您需要向字体表添加自定义字体，请按[帮助说明](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/64)进行操作。（内置字体表中文字体：[下载](https://github.com/F9y4ng/GreasyFork-Scripts/discussions/46)）

如果需增加新字体，请将**完整且准确**的字体**中英文名称**及**PostScript名称**按**预设格式**添加进自定义字体表。

格式如右：```{"ch":"鸿蒙黑体", "en":"HarmonyOS Sans SC", "ps":"HarmonyOS_Sans_SC"}```

* 新增字体，一般接受字重为**标准体/Regular**的字体，调整字重粗体请使用字体描边设置。
* "ps:"表示PostScript名称，此为可选属性。为实现字体全局生效，请尽可能填写"ps:"属性。
* 如果字体没有中文字体名称，请使用英文字体名或其他语言字体名称替代，注意名称的唯一性。

当安装了新字体，要使其**立即生效**，请务必**重启浏览器**，并在**高级核心功能设置**中重建字体列表缓存。
- 注 1：自定义字体表的**编辑保存操作**会自动触发字体列表全局缓存的重建，无需额外手动处理。
- 注 2：📣 若仅安装**内置字体表**定义的字体，重启浏览器后，需要**手动**重建字体列表全局缓存。

## 字体比例缩放（实验性功能）
字体比例缩放功能，默认关闭，请在 **高级核心功能设置** 中打开字体缩放功能。

- **已知问题一：** 由于 Firefox(Gecko Version < 126) 及 Greasemonkey、Userscripts 扩展的兼容性原因，仅修正了脚本内部坐标偏移问题，但会对部分网站样式、功能兼容不足，请根据需求酌情使用。**强烈建议您**：使用 Firefox 自身缩放功能替代(`Ctrl++`, `Ctrl+-`)。
- **已知问题二：** 针对视口单位 `vw, vh, vmin, vmax` 的修正已完成，解决了在字体缩放后视口单位长度不准确的问题。该功能默认关闭，可在**高级核心功能设置**中开启。
- **未知情况：** 如遇到其他状况下的样式异常、坐标偏移，或其他相关问题，请及时向我[反馈](https://github.com/F9y4ng/GreasyFork-Scripts/issues)。

---

# 优雅的搜索引擎助手 `Google & Baidu Switcher.user.js`
 　[[查看源代码](https://github.com/F9y4ng/GreasyFork-Scripts/blob/master/Google%20%26%20Baidu%20Switcher.user.js)] 　[[安装此脚本](https://github.com/F9y4ng/GreasyFork-Scripts/raw/master/Google%20%26%20Baidu%20Switcher.user.js)] 　[[访问 GreasyFork](https://greasyfork.org/scripts/12909)] _（GreasyFork不再处理Issues反馈）_

简介：优雅的搜索引擎助手致力于为您打造高效、纯净的多引擎搜索体验。它支持在多个主流搜索引擎之间一键无缝切换，并提供自定义引擎、搜索关键词高亮渲染等功能。此外，助手内置了多项实用增强特性，包括自动去除链接重定向、强力屏蔽搜索广告、基于关键词过滤干扰结果以及自动更新检测。全面兼容 Google、Bing、Baidu、DuckDuckGo、Kagi、Brave、Yandex、Startpage、SearXNG 等 19 款常用及小众搜索引擎，让每一次搜索都更加顺滑高效。

* [新手上路，请使用前仔细阅读脚本使用说明，以及当前页面内相关注意事项。](https://github.com/F9y4ng/GreasyFork-Scripts/wiki/%E4%BC%98%E9%9B%85%E7%9A%84%E6%90%9C%E7%B4%A2%E5%BC%95%E6%93%8E%E5%8A%A9%E6%89%8B)
* 自动更新检测默认开启，如无更新提示需求，可在“功能设置开关”中关闭它。

### version 2026.12.05.1 - 更新日志： 【🔥 [安装此脚本](https://github.com/F9y4ng/GreasyFork-Scripts/raw/master/Google%20%26%20Baidu%20Switcher.user.js)】

```log
+ 新增元宝搜索引擎(so.qq.com)。
@ 修复搜狗搜索引擎部分频道跳转按钮问题。
@ 修复一些已知问题，优化代码，优化样式。
```

## 最新功能介绍
- 新增搜索结果关键词高效过滤功能，杜绝内容农场与垃圾信息。`New!`
- 新增去除搜索结果及侧栏广告功能，优化广告屏蔽效率。
- 新增自定义搜索引擎选取功能（包含：百度、Google、Bing、Duckduckgo、搜狗、Qwant、Yandex、360 搜索、头条搜索、百度开发者、Ecosia、Yahoo、Startpage、Brave、Kagi、Yep、Mojeek、searXNG、元宝搜索 搜索等常见的搜索引擎）
- 新增搜索结果链接去重定向功能，优化隐私参数屏蔽功能。
- 更智能的更新检测功能。

## 图标缓存的更新
访问[任意搜索引擎](https://www.baidu.com/s?wd=greasyfork&whoami=F9y4ng)，在地址栏内向 URL 添加 `?whoami=F9y4ng` 或 `&whoami=F9y4ng`，开启临时调试模式，即可自动更新搜索引擎站点的icons；或等待图标缓存过期（十五天）后自动更新图标缓存。

## 重要说明
新版本“**自动更新**”功能默认开启，如不需要，请在脚本菜单“**功能设置开关**”中，关闭**更新检测**即可。

- **反馈问题**：反馈脚本错误或样式问题，请把**仅使用本脚本**时发生问题的**访问网址**、使用的**浏览器版本**、**脚本管理器版本**、**错误截图**、以及**操作流程**、**错误提示**发出来，你遇到的问题不一定能在我本地复现。

- 一般来说，新版本发布将在**Github**进行，**GreasyFork**、**OpenUserJs**会自动同步。已开启自动更新检测功能的用户，脚本在访问搜索引擎时会进行自动更新。

---

# 自动关闭知乎登录提示 `Autoclose Zhihu Login.user.js`
 　[[查看源代码](https://github.com/F9y4ng/GreasyFork-Scripts/blob/master/Autoclose%20Zhihu%20Login.user.js)] 　[[安装此脚本](https://github.com/F9y4ng/GreasyFork-Scripts/raw/master/Autoclose%20Zhihu%20Login.user.js)] 　[[访问 GreasyFork](https://greasyfork.org/scripts/463539)] _（GreasyFork不再处理Issues反馈）_

简介：自动关闭知乎登录提示，仅仅用于关闭自动弹出的登录提示，不干别的，未来也不会去干别的。

## version 2026.01.01.1 - 更新日志： 【🔥 [安装此脚本](https://github.com/F9y4ng/GreasyFork-Scripts/raw/master/Autoclose%20Zhihu%20Login.user.js)】

```log
+ 更新 2026 年度脚本版权信息。
```

## 重要说明
### 浏览器版本要求：
```
Chrome >= 105; Edge >= 105; Safari >= 15.4; Firefox >= 103; Opera >= 91
```

### 注意：
* Firefox 使用时需在 `about:config` 中，将 `layout.css.has-selector.enabled` 改为 `true`.
* Blink 内核浏览器 `105 > Version >= 101`，可进入 `chrome://flags/#enable-experimental-web-platform-features` 改为 `Enabled` 后跨版本使用.
