<p align="center">
  <img src="./assets/readme/hero.png" width="100%" alt="The Little Dict · Refreshed，Windows 版欧路的 beauty 词条和 Android 版的默认展开词频设置">
</p>

<p align="center">
  <strong>v0.4.1 · The Little Dict · Refreshed</strong><br>
  适用于 Android、iOS（iPhone）、macOS 和 Windows 版欧路词典
</p>

The Little Dict · Refreshed 将单词和短语的词频、释义占比与中文释义分区显示，保留原词典的释义和词频数据。

<p align="center">
  <a href="https://github.com/M3tar/The_Little_Dict_Refreshed/releases/download/v0.4.1/TLD_Refreshed_v0.4.1.zip"><strong>下载 v0.4.1 完整词典包</strong></a> · <a href="#安装">安装说明</a>
</p>

## 实机效果

### Android · 改造前后

<p align="center">
  <a href="./assets/readme/screenshots/v0.4.0/mobile-before-after.webp"><img src="./assets/readme/screenshots/v0.4.0/mobile-before-after.webp" width="100%" align="top" alt="左侧为原版 arise，中间为 v0.4.0 的 hamburger 词频卡片，右侧为同一词条的显示设置"></a>
</p>

<p align="center"><sub>从左到右依次为原版词条、新版词频卡片和显示设置。点击图片可查看原图。</sub></p>

### Windows · 查词与设置

<p align="center">
  <a href="./assets/readme/screenshots/v0.4.0/windows-beauty.webp"><img src="./assets/readme/previews/windows-beauty.webp" width="48%" align="top" alt="Windows 欧路中的 beauty 词条，展示三来源词频和释义占比"></a>
  <a href="./assets/readme/screenshots/v0.4.0/windows-wake.webp"><img src="./assets/readme/previews/windows-wake.webp" width="48%" align="top" alt="Windows 欧路中的 wake 词条，红色箭头指向设置按钮，浮层中已开启默认展开词频"></a>
</p>

左图展示 `beauty` 的三种词频来源。右图的 `wake` 只有 iWeb 和 COCA 数据，因此设置中省略了 Spoken。

### macOS · 浅色与深色

<p align="center">
  <a href="./assets/readme/screenshots/v0.4.0/macos-tough.webp"><img src="./assets/readme/previews/macos-tough-settings.webp" width="48%" align="top" alt="macOS 浅色模式下 tough 的多词性词频和设置浮层"></a>
  <a href="./assets/readme/screenshots/v0.4.0/macos-ambitious-dark.webp"><img src="./assets/readme/previews/macos-ambitious-settings.webp" width="48%" align="top" alt="macOS 深色模式下 ambitious 的设置浮层，已开启默认展开词频"></a>
</p>

红色箭头指向设置按钮。点击词典标题可以单独收起或展开整本词典。

<p align="center">
  <a href="./assets/readme/screenshots/v0.3.0/macos-tough.png"><img src="./assets/readme/previews/macos-tough.webp" width="48%" align="top" alt="macOS 浅色模式下 tough 的三来源词频与多词性数据"></a>
  <a href="./assets/readme/screenshots/v0.3.0/macos-ambitious-dark.png"><img src="./assets/readme/previews/macos-ambitious.webp" width="48%" align="top" alt="macOS 深色模式下 ambitious 的三来源词频卡片"></a>
</p>

<p align="center"><sub>左：tough 多词性词频　·　右：ambitious 深色词频卡片（点击图片查看大图）</sub></p>

### 移动端单词查询

<p align="center">
  <a href="./assets/readme/screenshots/v0.3.0/listen-light.jpg"><img src="./assets/readme/screenshots/v0.3.0/listen-light.jpg" width="48%" align="top" alt="浅色模式下 listen 的三来源词频、释义占比与中文释义"></a>
  <a href="./assets/readme/screenshots/v0.3.0/listen-dark.jpg"><img src="./assets/readme/screenshots/v0.3.0/listen-dark.jpg" width="48%" align="top" alt="深色模式下 listen 的三来源词频、释义占比与中文释义"></a>
</p>

<p align="center"><sub>左：浅色模式　·　右：深色模式（点击图片查看大图）</sub></p>

`secure` 的星级圆点整组移到考试标签下方。

<p align="center">
  <img src="./assets/readme/screenshots/v0.3.0/secure-light.jpg" width="420" alt="欧路词典中的 secure 词条，五个柯林斯星级圆点在考试标签下方同一行显示">
</p>

### 移动端短语与相邻同形词查询

<p align="center">
  <a href="./assets/readme/screenshots/go-on-light.png"><img src="./assets/readme/screenshots/go-on-light.png" width="48%" align="top" alt="浅色模式下 go on 和 goon 的查询结果"></a>
  <a href="./assets/readme/screenshots/go-on-dark.png"><img src="./assets/readme/previews/go-on-dark.webp" width="48%" align="top" alt="深色模式下 go on 和 goon 的查询结果"></a>
</p>

<p align="center"><sub>左：浅色模式　·　右：深色模式（点击图片查看原尺寸）</sub></p>

## 安装

1. **下载完整词典包**。在 [v0.4.1 发布页](https://github.com/M3tar/The_Little_Dict_Refreshed/releases/tag/v0.4.1) 的 Assets 中选择 `TLD_Refreshed_v0.4.1.zip`（约 181 MB）。GitHub 自动生成的 `Source code (zip)` 不含词典正文，无法直接安装。
2. **完整解压**。确认 `TLD.mdx`、`TLD.png`、`config.ini`、`fy.js` 和 `p.css` 五个文件在同一文件夹中。升级时请使用新版的整套文件。
3. **导入欧路词典**。按[欧路扩充词库说明](https://docs.eudic.net/1/shi-yong-zhi-yin/tian-jia-kuo-chong-ci-ku)操作。如果使用「外部引用词库路径」，请选择上一步的文件夹。
4. **确认版本**。清理欧路词典缓存，重新打开应用，查询 `beauty`。点击「The Little Dict · Refreshed」右侧的三滑杆按钮，查看设置面板右下角是否显示 `M3tar　v0.4.1`。

## 词条与词频

- **单词词频（Word Frequency）** 依次列出 iWeb、COCA 和 Spoken 的排名（RANK）与频次（FREQ）。iWeb 和 COCA 按词性分行，Spoken 单独显示。
- **短语词频（Phrase Frequency）** 单独显示 RANK、freq.、dict.、cmpt. 和 spoken。例如，查 `go on` 时，短语和相邻的单词 `goon` 各有一张词频卡片。
- **释义与标签** 中文释义上方显示各义项的占比。考试标签和柯林斯星级可以分别开关，空间不足时星级圆点会整组换行。

点击词典标题右侧的**三滑杆按钮**即可调整显示。面板只列出当前查询中有数据的选项。设置即时生效，自动保存。如果底部提示「本次会话生效」，重新打开欧路后可能需要再次设置。

- **偶尔看词频**　卡片默认折叠，点击卡片标题即可展开或收起，只影响本次查询。
- **每次都看词频**　打开「默认展开词频」，单词和短语共用这一偏好。
- **只看部分来源**　可分别开关 iWeb、COCA 和 Spoken，短语由 Phrase Frequency 单独控制。重新开启某一项时，对应卡片会展开一次，不改变后续查词的展开偏好。

关闭全部单词词频来源后，单词词频卡片会隐藏。当前没有可显示的词频卡片时，「默认展开词频」也会暂时隐藏，已保存的偏好仍然有效。

## 显示配置

日常调整用词条里的设置面板即可。要修改首次导入时的默认值，请编辑 [`config.ini`](./config.ini) 后重新导入词典。已在面板中保存的偏好优先。

单词和短语最初分别按 `freq_expand` 和 `phrase_freq_expand` 决定是否展开。如果同一页的两类卡片一类默认展开、另一类默认折叠，开关会显示在中间。手动切换「默认展开词频」后，两类卡片共用这一设置。`freq_expand = 2` 始终隐藏单词词频。

升级时，考试标签和柯林斯星级先继承旧版合并开关的已保存状态，之后分别保存。旧版 `config.ini` 缺少 `collins_stars` 时，星级的首次使用默认值沿用 `exam`。

| 配置项 | 默认值 | 作用 |
| --- | ---: | --- |
| `freq_expand` | `0` | Word Frequency 初始折叠，`1` 展开，`2` 始终隐藏 |
| `phrase_freq_expand` | `0` | Phrase Frequency 初始折叠，`1` 展开 |
| `iweb` | `1` | 显示 iWeb 来源 |
| `coca` | `1` | 显示 COCA 来源 |
| `spoken` | `1` | 显示 Spoken 来源 |
| `EPFD` | `1` | 显示 Phrase Frequency |
| `exam` | `1` | 显示考试标签 |
| `collins_stars` | `1` | 显示柯林斯星级 |
| `ex_ratio` | `1` | 显示卡片下方的释义占比胶囊 |
| `definition` | `1` | 显示按词性分组的中文释义 |
| `dark_mode` | `0` | 跟随欧路词典，`1` 浅色，`2` 深色 |

## 常见问题

### 为什么查个别词组时，看不到新版卡片和设置按钮？

比如查 `burglar alarm pad` 时，能看到词组和释义，却看不到新版卡片和设置按钮。**如果其他词条都显示正常，就不用重新安装。**

原词库里的个别词条缺少打开新版界面所需的代码，所以欧路会按原来的样式显示。

这个问题是在 v0.4.0 中发现的。修复需要修改原词库，重新打包并测试，工作量较大。考虑到这种情况很少见，也不影响查看释义，我们决定暂不修复。

**如果能看到设置按钮，只是没有短语词频卡片**，可以先检查「Phrase Frequency」是否开启。如果原词库没有收录这个短语的词频，即使打开开关也不会显示卡片。

## 项目文件

```text
TLD.mdx       完整发布包中的词典正文（不纳入 Git 仓库）
TLD.png       词典图标
config.ini    默认显示配置
fy.js         DOM 解析、重组与交互
p.css         布局、主题与响应式样式
```

由于 `TLD.mdx` 体积较大，仓库只保存配套代码、配置和图片。包含词典正文的完整安装包在 [GitHub Releases](https://github.com/M3tar/The_Little_Dict_Refreshed/releases) 中提供。

## 验证状态

Android、iOS（iPhone）、macOS 和 Windows 版欧路词典均已**通过 v0.4.1 实机测试**。Chromium 的 50 组常规回归测试和 24 组多词典样式隔离与词头稳定性测试均通过。

测试覆盖 320、360、375、390、430、720 CSS px 和浅深色模式。词频展开、混合缓存、设置浮层和按钮专项均通过。

## 路线图

**v0.4.1 · 修复同页其他词典的字体显示问题**

修复了在欧路中展开 The Little Dict 后，其他词典的字号可能变小、行距可能改变的问题。保留原有词条排版和防止词头跳动的处理，词典正文和词频数据均未改动。

**v0.4.0 · 默认展开词频与手机端设置优化**

新增单词与短语共用的「默认展开词频」。手机端拉开设置按钮与折叠箭头的距离，打开设置时用圆形底色标示按钮。浮层底部增加署名与版本号。

**v0.3.0 · 标签和星级拆分与查词修复**

考试标签和柯林斯星级可独立开关，空间不足时星级整组换行，并修复点击词典标题或音标误跳词、查词时词头跳动的问题。

**v0.2.1 · 桌面兼容更新**

兼容 macOS 欧路桌面端的标题结构，使页面显示设置在移动端与桌面端均可正常使用。

**v0.2.0 · 可配置查询版**

在 v0.1.0 的稳定查询基础上，加入五项独立显示开关、内容感知设置项、自动保存与浮层交互。

**v0.1.0 · 稳定查询版**

完成单词、短语、三来源词频、相邻同形词、释义占比胶囊及响应式深色模式的稳定显示。

**下一阶段**

尚未定义。后续功能会继续以不修改词典正文和原始词频数据为前提，并在开发前单独确认范围。

## 开发约束

项目不修改词典释义、词频原始数值或语料统计口径。`fy.js` 负责稳定渲染与交互，`p.css` 负责布局和主题，`config.ini` 只提供默认开关值。
