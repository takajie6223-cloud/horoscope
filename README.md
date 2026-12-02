<div align="center">

# 星座小站 horoscope

**查星座、看配对、测今日运势 —— 一个打开就能玩的纯前端星座小站**

[![License: MIT](https://img.shields.io/github/license/takajie6223-cloud/horoscope)](LICENSE)
[![Language](https://img.shields.io/github/languages/top/takajie6223-cloud/horoscope)](https://github.com/takajie6223-cloud/horoscope)
[![GitHub Stars](https://img.shields.io/github/stars/takajie6223-cloud/horoscope?style=social)](https://github.com/takajie6223-cloud/horoscope/stargazers)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://takajie6223-cloud.github.io/horoscope/)

**简体中文** | [English](README.en.md)

</div>

> 纯前端、零依赖、离线可用。无需后端、无需接口、无需注册，克隆下来双击就能用。

<!-- 截图待补：欢迎通过 Pull Request 贡献界面截图 -->

## 一分钟上手

1. 点击仓库右上角 **Fork**，或直接下载 ZIP 到本地；
2. 双击打开 `index.html`，即可开始查星座、测配对；
3. 想发布成自己的网站？打开仓库 **Settings → Pages**，分支选 `main / (root)` 保存即可。

## 功能亮点

- **星座查询**：12 星座完整档案 —— 日期范围、所属元素、守护星、性格特点、优点与缺点、幸运档案（幸运色、幸运数字、幸运宝石），点击卡片查看详情
- **按生日查星座**：选择出生日期，自动识别所属星座
- **星座配对**：任选两个星座即可测算匹配度。78 组组合（含同星座配对）均为手写文案，给出百分制匹配指数、配对等级与相处建议，支持一键复制分享
- **今日运势**：爱情、事业、财运、健康四项指数 + 综合指数、幸运色、幸运数字与每日建议。采用确定性算法：以「日期 + 星座」哈希为种子经 mulberry32 生成结果，同一天所有人看到相同运势，次日自动更新
- **配对排行**：查看你的星座与全部 12 星座的匹配度排行榜，按指数从高到低排列
- **星座百科**：四元素（火 / 土 / 风 / 水）、阴阳极性、三方宫（基本 / 固定 / 变动）入门讲解，看懂配对背后的逻辑
- **深浅双主题**：深色 / 浅色一键切换并自动记忆偏好，移动端自适应布局
- **零依赖离线运行**：所有数据与文案内置在本地文件中，不调用任何外部接口

## 在线体验

👉 **https://takajie6223-cloud.github.io/horoscope/**

无需安装，打开链接即可体验全部功能。

## 部署安装

适合零基础用户，全程无需安装开发工具。

### 方式一：本地直接使用

1. 在本仓库页面点击 **Code → Download ZIP** 下载并解压（或使用 `git clone`）；
2. 双击 `index.html` 用浏览器打开即可；
3. 如遇浏览器对本地文件的限制，可在项目目录启动静态服务：

   ```bash
   python -m http.server 8080
   # 浏览器访问 http://localhost:8080
   ```

### 方式二：发布到 GitHub Pages

1. 点击仓库右上角 **Fork**，将仓库复制到你的账号；
2. 打开你仓库的 **Settings → Pages**，在 Build and deployment 中将 Source 设为 **Deploy from a branch**，Branch 选择 `main`、目录选择 `/ (root)`，点击 Save；
3. 约 1 分钟后访问 `https://你的用户名.github.io/horoscope/`，之后每次推送 `main` 分支都会自动更新。

## 技术栈

| 类别 | 技术 |
| --- | --- |
| 前端 | 原生 HTML / CSS / JavaScript（无框架、无构建工具） |
| 数据 | 本地内置：12 星座档案、78 组配对文案、运势文案库 |
| 运势算法 | FNV-1a 哈希种子 + mulberry32 伪随机（确定性生成） |
| 托管 | GitHub Pages |

## 目录结构

```
horoscope/
├── index.html            # 单页应用主页面（五大功能标签页）
├── css/
│   └── style.css         # 样式（深色 / 浅色双主题）
├── js/
│   ├── data.js           # 12 星座数据 + 78 组配对 + 运势文案库
│   ├── fortune.js        # 每日运势算法（哈希种子 + mulberry32）
│   └── main.js           # 页面交互逻辑（查询、配对、排行、百科、主题切换）
├── LICENSE               # MIT 许可证
└── README.md             # 本文档
```

## 实现说明

- **配对数据**：按占星通行规则构建 —— 同象星座（火配火、土配土等）与互补元素（火配风、土配水）评分较高，对宫星座兼具强烈吸引与张力，共享守护星的组合另有特殊描述；78 组文案均为手写，并非纯随机生成。配对等级：≥90 天作之合 · 80–89 心有灵犀 · 70–79 值得经营 · 60–69 需要磨合 · <60 挑战满满。
- **每日运势**：以「日期 + 星座」字符串经 FNV-1a 哈希得到种子，再由 mulberry32 生成爱情 / 事业 / 财运 / 健康四项指数（45–99）及幸运色、幸运数字与建议文案。结果完全确定：同一天任何人打开都是相同结果，第二天自动变化。

## 免责声明

本项目所有星座、配对与运势内容仅供娱乐，请勿作为任何现实决策依据。

## 许可证

本项目采用 [MIT](LICENSE) 许可证开源。

## 支持一下

如果这个项目对你有帮助，欢迎点个 Star ⭐，也欢迎 Fork 一份部署成你自己的星座小站。

遇到问题或有改进建议，请通过 [GitHub Issues](https://github.com/takajie6223-cloud/horoscope/issues) 反馈。

---

作者：Jason（[@takajie6223-cloud](https://github.com/takajie6223-cloud)）
