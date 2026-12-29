[English](README.md) · [简体中文](README.zh-CN.md)

# 梁正涛 — 作品集与简历

从排名反转、智能体费用到传言传播，三个实验都能在浏览器里直接体验。

[在线作品集](https://serennity007.github.io/Serennity007-portfolio/) · [中文简历](https://serennity007.github.io/Serennity007-portfolio/resume.html) · [English Resume](https://serennity007.github.io/Serennity007-portfolio/resume-en.html)

## 直接体验

- [排名实验](https://serennity007.github.io/Serennity007-portfolio/rank-lab.html?lang=zh#3) · 保持原来的分数不变，看看新样本如何改变排名。尝试只调第五行，让三个样本并列第一。可导出当前 CSV 并用 Python 复算。
- [Agent Trace](https://serennity007.github.io/Serennity007-portfolio/agent-trace.html) · 用六个合成会话比较四种工具的 Token 用量和估算费用。切换到 OpenCode，核对三次工具调用中有几次失败。支持中英文与离线下载。
- [MurmurBay](https://serennity007.github.io/murmurbay/) · 让 12 位居民回应同一条消息。固定种子，改变一个干预条件，再对比结果。

## 本地运行

在项目根目录执行 `python -m http.server 8080`。纯 HTML/CSS/JavaScript，无需构建。推送 main 后通过 `.github/workflows/deploy.yml` 部署至 GitHub Pages。

主页与交互简历共用流动光场、旋转线框、鼠标跟随、阻尼光标、卡片倾斜和动效开关；窄桌面窗口也支持鼠标跟随，触屏隐藏鼠标光标，系统减少动画设置使用静态排版。详见[动效说明与检查方法](docs/motion.md)，运行 `node --test tests/motion.test.cjs` 可检查控制器逻辑。

首页的[交互作品台](docs/workbench.md)拆解量化研究、期货研究、IP/域名查询与源码静态扫描的实现，链接到固定版本的源码；合成共识排序可在浏览器内试算。动态简历提供返回作品台的入口，无需密钥或行情服务。

简历版本：`resume.html`、`resume-en.html`、`resume-dark.html`、`resume-dynamic.html`。论文表述与代表项目在四个页面保持一致。

每个简历版本都提供固定的返回主页、版本切换、联系与打印/PDF 入口，页尾也有返回链接。`index.html#resumes` 汇总四个版本。共用导航样式与交互在 `assets/navigation.css`、`assets/navigation.js`；打印时隐藏导航，深色版本使用浅底打印。

论文按本人要求仅写会议名称与篇数，不写题目、年份、作者顺序或录用/发表状态。

语言范围：本仓库提供中英文指南及独立的中英文简历页面，采用静态网站交付，不包装为桌面 Release；部分主页品牌和项目内容仍为中文。

[六个重点项目](https://serennity007.github.io/Serennity007-portfolio/#featured-projects)与个人主页、导航共用公开项目清单，详见[同步方法与验证范围](docs/featured-projects.md)。现有 PDF 简历保留为历史存档，HTML 项目数量已按源码与带日期的验证记录更新。
