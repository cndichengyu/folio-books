<p align="center">
  <img src="docs/images/icon.svg" width="96" height="96" alt="图书 Folio Books 图标" />
</p>

<h1 align="center">图书 · Folio Books</h1>

<p align="center">
  <strong>一款 1:1 复刻 Apple Books iOS 26 体验的 Android 原生离线电子书阅读器</strong><br/>
  硬件级 Liquid Glass 液态玻璃 · 丝滑弹簧微动效 · EPUB / PDF / TXT 全格式 · 纯本地零联网权限
</p>

<p align="center">
  <a href="https://cndichengyu.github.io/folio-books/"><strong>🌐 访问官方网站</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/cndichengyu/folio-books/releases/download/v1.0.0/folio-books-v1.0.0.apk"><strong>⬇️ 立即下载 APK (v1.0.0)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/cndichengyu/folio-books/releases"><strong>📦 全部发布版本</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.0.0-ff6b00?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3ddc84?style=flat-square" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Liquid%20Glass-Android%2013%2B-1d1d1f?style=flat-square" alt="Liquid Glass" />
  <img src="https://img.shields.io/badge/Permissions-0%20Network-007aff?style=flat-square" alt="Zero Network" />
  <img src="https://img.shields.io/badge/Distribution-Binary%20Only-6e6e73?style=flat-square" alt="Closed Source Release" />
</p>

---

> **分发说明**：本仓库为 **闭源发行仓库**，仅公开项目介绍文档、官方网站与已打包签名的 Android Release 安装包，不开放源代码。欢迎自由下载体验与提出改进建议（Issues）。

## 画面一览

<p align="center">
  <img src="docs/images/home.png" width="185" alt="主页阅读目标" />
  <img src="docs/images/library.png" width="185" alt="双列精装书库" />
  <img src="docs/images/glass_menu.png" width="185" alt="液态玻璃折射菜单" />
  <img src="docs/images/collections.png" width="185" alt="藏书弹窗" />
</p>

<p align="center">
  <img src="docs/images/reader.png" width="185" alt="沉浸式阅读器" />
  <img src="docs/images/corner_menu.png" width="185" alt="阅读器快捷菜单" />
  <img src="docs/images/themes.png" width="185" alt="主题与设置" />
  <img src="docs/images/customize.png" width="185" alt="自定义主题" />
</p>

## 核心亮点

- **iOS 26 级 Liquid Glass 液态玻璃光学与微动效**
  - Android 13+ 启用硬件 `RenderEffect` 高斯模糊 + 自研 AGSL 实时曲面折射、棱边高光与果冻物理；Android 8–12 自动回退至精致高光玻璃并完整保留弹簧动效。
  - **书封原地缩放转场**：点按任意封面从原位置平滑缩放展开为阅读页，退出或预测性返回手势顺滑折回书架。
  - **窗口内折射绽放菜单**：书库 `•••` 菜单以果冻弹簧 + 光学清晰化动效绽放，实时折射底层多彩精装书封。
  - **阅读器四阶段单容器连续形变**：右下角 `•••` → 快捷浮层 → 悬浮「主题与设置」大卡 → 全高「自定义主题」页全程同一容器无缝变形。
  - **可拖拽果冻透镜标签栏**：支持按住底部悬浮三标签胶囊横向拖拽切换，带弹性拉伸与触觉反馈。
- **全格式本地阅读引擎**
  - **EPUB 2 / 3**：完整解析目录树、内嵌封面、插图、标题/引用/强调富文本样式。
  - **PDF 原生渲染**：高清渲染、双指缩放、双击还原、底部缩略图快选带与夜间护眼反色。
  - **TXT 智能分章**：自动识别 UTF-8 / UTF-16 / GB18030 编码，中文大长篇无乱码秒开。
- **出版级排版与阅读体验**
  - 六大中文主题（**原始 / 安静 / 纸张 / 粗体 / 平静 / 专注**）与浅深外观一键切换（`◐`）。
  - 支持字号、字体、粗体、行距、字距、左右边距、两端对齐自定义与实时预览。
  - 仿真 3D 卷页 / 平移 / 淡入淡出 / 滚屏四种翻页模式，支持可拖拽 **「导读线」** 聚光阅读。
  - 长按五色荧光笔高亮、读书批注、书内全文搜索、红丝带书签与精美书摘长图分享。
  - **主页阅读目标**：180° 拱形「今日阅读进度」实时计时与「今年读过的图书」年度书位墙。
- **纯粹本地离线 · 隐私零妥协**
  - 零 `INTERNET` 权限、零广告、零埋点、零账号绑定；全部书库、进度、书签与批注均仅保存在设备本地。

## 下载与校验

| 项目 | 信息 |
| --- | --- |
| **最新版本** | `v1.0.0` |
| **直接下载** | [folio-books-v1.0.0.apk](https://github.com/cndichengyu/folio-books/releases/download/v1.0.0/folio-books-v1.0.0.apk)（27.7 MB） |
| **系统要求** | Android 8.0+（API 26+），推荐 Android 13+ 体验完整硬件液态玻璃 |
| **SHA-256** | `74a5f84b04c1998869b5b61e8021af9b2a6e82c0fbadb66c208d5ee3ab816c56` |

## 请开发者喝杯咖啡 ☕

本应用完全免费、纯本地离线、无任何广告。如果它让你更享受阅读，欢迎随心请开发者喝杯咖啡：

<p align="center">
  <table>
    <tr>
      <td align="center" width="220">
        <img src="docs/images/qr_wechat.png" width="180" alt="微信支付" /><br/>
        <strong>微信支付</strong>
      </td>
      <td align="center" width="220">
        <img src="docs/images/qr_alipay.png" width="180" alt="支付宝" /><br/>
        <strong>支付宝</strong>
      </td>
    </tr>
  </table>
</p>

---

同系列作品：[备忘录 · Memo Notes](https://cndichengyu.github.io/memo-notes/)
