<div align="center">

# 🍀 Fu Jiarui

**计科2026级 · 2026 秋季 Geek 组考核成员**

> 好奇之心，改变之力 —— 从第一行 Markdown 到第一个网页

[![GitHub](https://img.shields.io/badge/GitHub-741Ray-black?logo=github)](https://github.com/741Ray)

</div>

---

## 🎯 阶段成果

### 阶段一 · GitHub 入门与 Markdown
> 初次接触GitHub，学会用 Markdown 写文档

| 成果 | 说明 | 链接 |
|---|---|---|
| GitHub 学习笔记 | 理解 Geek 精神、GitHub/Fork/PR 机制 | [查看](https://github.com/741Ray/Tasks/blob/main/%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0.md) |
| Markdown 练习 | 用分级标题、列表、引用块组织一份整洁文档 | [查看](https://github.com/741Ray/Tasks/blob/main/markdown%E7%BB%83%E4%B9%A0.md) |
| Profile README 主页 | 建成本仓库，美化个人主页 | [就是这里](https://github.com/741Ray/741Ray) |

### 阶段二 · GitHub 进阶与 Git
> 从网页操作走向命令行，第一次向组织仓库提 PR

| 成果 | 说明 | 链接 |
|---|---|---|
| Git 学习笔记 | clone / add / commit / push 完整流程 | [查看](https://github.com/741Ray/Tasks/blob/main/Git%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0.md) |
| Git 学习感想 | 向组织仓库提交 PR，已合并入 main | [查看](https://github.com/ntgeek-team/2026-Geek-Autumn/blob/main/tech-assessment/stage1/git-idea/git-by%20%E4%BB%98%E5%AE%B6%E7%91%9E.md) |
| Tasks 仓库索引 | 用 README 建立各阶段文档的跳转入口 | [查看](https://github.com/741Ray/Tasks) |

### 阶段三 · Web 基础与 GitHub Pages
> 从零基础开始，把HTML、CSS和Javascript一点点串起来

| 成果 | 说明 | 链接 |
|---|---|---|
| 🍂 校园秋景展示 | 六张秋景图 + 点击显示地点的交互 | [点开看看](https://741Ray.github.io/Tasks/) |
| 三份学习笔记 | HTML / CSS / JavaScript 基础整理 | [HTML](https://github.com/741Ray/Tasks/blob/main/HTML%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0.md) · [CSS](https://github.com/741Ray/Tasks/blob/main/CSS%20%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0.md) · [JS](https://github.com/741Ray/Tasks/blob/main/JavaScript%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0.md) |
| 编后感 | 记录从构想到实现的完整过程 | [查看](https://github.com/741Ray/Tasks/blob/main/%E7%BD%91%E9%A1%B5%E5%88%B6%E4%BD%9C%E7%BC%96%E5%90%8E%E6%84%9F.md) |

### 阶段四 · 复刻招新网站
> 照着需求点逐个还原，也是复盘自己真正掌握了多少

| 成果 | 说明 | 链接 |
|---|---|---|
| 🎮 Geek 招新网站复刻 | 固定导航、页内跳转、卡片布局、问答交互 | [点开看看](https://741Ray.github.io/Tasks/recruit/) |
| 复刻编后感 | 分清"我掌握的"和"AI 写的" | [查看](https://github.com/741Ray/Tasks/blob/main/%E7%BD%91%E9%A1%B5%E5%A4%8D%E5%88%BB%E7%BC%96%E5%90%8E%E6%84%9F.md) |

---

## 📚 学习收获

- **工具**：GitHub、Git Bash、Markdown、VS Code、GitHub Pages、Watt Toolkit
- **技能**：`clone → add → commit → push` 提交流程；提 PR 协作；HTML 搭骨架、CSS 做样式、JS 加交互（DOM、事件、`@keyframes` 动画）
- **新的理解**：
  - **Geek 精神**是"好奇之心，改变之力"。一届届学长学姐把学习经过写成任务书，像和前辈隔空对话——这种传承本身就让人兴奋。
  - **Markdown 使用**：它只能告诉你"是什么"（标题、列表），不能告诉你"长什么样"（颜色、字体、居中）。"没有完美的技术，只有合适的场景。"
  - **开源协作** 通过提pr,我理解了开源协作的意义，也更加能体会思维碰撞的价值
---

## 🤔 问题与思考

> 真正学到的东西，往往来自卡住的时候。

**① "打开 GitHub 就花了半天"**

- 现象：连接超时，`ERR_CONNECTION_TIMED_OUT`
- 排查：先搞懂访问网页 = 查号码(DNS) → 拨号(TCP) → 通话(HTTP)；再逐一排除 DNS 污染、hosts 文件把 `github.com` 指向 `127.0.0.1`、手机热点连不到境外 IP
- 收获：改 DNS 没用，因为 hosts 优先级更高；最后靠 Watt Toolkit 建本地代理解决。**遇到问题不能只试表面操作，得一层层往下查。**

**② 一个中文分号，让整个网页的点击全部失效**

- 复刻网站时把英文分号 `;` 打成了中文 `；`，脚本直接报错，所有点击都没反应
- 收获：代码的细节没有"差不多"，报错时先怀疑最不起眼的字符

**③ 分清"我掌握的"和"AI 写的"**

- 秋景网页曾让 AI 优化后提交，效果更好，但有些代码自己也讲不清
- 复刻时我主动砍掉超出能力范围的部分，只留下能一行行讲出道理的版本
- 收获：**会用 AI 不难，难的是知道自己的能力边界在哪。** 这也是我这次最大的进步。

**④ 图片打不开，改用图床**

- 现象：图片在本地能正常显示，部署到 GitHub Pages 后却加载不出来（裂图）
- 原因：仓库里的相对路径在网页上线后解析不到目标文件；中文文件名还涉及 URL 编码，容易出错
- 解决：把图片传到图床，改用绝对外链地址引用，网页就能稳定显示
- 收获：外链图片不依赖仓库路径，更稳；但也提醒我——路径和编码这些"小地方"最容易埋坑

---

## 🔮 后续计划

- 给复刻网站补上问答展开动画、移动端适配，把 logo 换成真正的视频效果
- 把秋景网页做成一个图片库，结合地图显示路线
- 强化写 commit 和注释的习惯，让每次提交、每段代码都能讲清楚"为什么"
- 继续熟悉 Git 分支管理与协作流程，把没做好、没敢做的部分一点点补回来

---

## 🔗 快速导航

- [📼 全部学习记录 · Tasks 仓库](https://github.com/741Ray/Tasks)
- [🍂 校园秋景网页](https://741Ray.github.io/Tasks/) · [🎮 招新网站复刻](https://741Ray.github.io/Tasks/recruit/)
- [📖 Geek考核任务书](https://github.com/ntgeek-team/2026-Geek-Autumn/blob/main/tech-assessment/stage1/README.md)

---

<div align="center">

⭐ 感谢观看，欢迎交流 · fjr274104@qq.com

</div>
