# College-Racer · 竞赛日历

**让闲不住的人找点事情做——还是正经事的那种**

线上直接打开 → **https://rec0o.github.io/College-Racer/**

[![License](https://img.shields.io/github/license/Rec0o/College-Racer?color=2152e7)](LICENSE)
[![No dependencies](https://img.shields.io/badge/dependencies-none-2152e7)](#%E6%8A%80%E6%9C%AF)
[![Single file](https://img.shields.io/badge/build-none%20%C2%B7%20single%20file-2152e7)](#%E6%8A%80%E6%9C%AF)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-e8a33d)](https://github.com/Rec0o/College-Racer/issues)

![首页](docs/preview-home.jpg)

---

## 这是什么

大学里最容易被耽误的事，是错过报名。学校发通知时你在上课，群里刷过去时你在写作业，等到想起来，省赛已经开始两周了。

而且作为一个不喜欢纯应试的人，我觉得在实践中的学习远远比单纯会做题更宝贵。

所有机会都不是等来的，一个个搜集比赛又太过于繁琐，而且未必全面。

这个页面把国内公开可报名的大学生竞赛与活动整理成一张表，每条都拆成「报名 / 校内选拔 / 省赛 / 国赛」这样的阶段节点，写清日期与起止，并把官方链接放在旁边。你只需要做一件事：展开卡片，找到你要打的那场，点「加入我的」。

之后它会变成一个倒计时器：

![子页：展开一条就是一张完整的赛程卡](docs/preview-list.jpg)

## 功能

**首页**
- 三张分区卡片：**比赛** / **展会** / **活动**
- 卡片上的标志不是图片，是按该分区数据现场重绘的线场（见「视觉」）
- 翻页时钟（精确到秒）+ 日期
- 「我参与的」：已加入的比赛按倒计时从近到远排，日、时分开显示；过期不会消失，变成「已过 N 日」留在原位
- 条目支持**横向拖拽甩出**删除（手机上是滑动），松手前会显示「松手删除」

**子页（比赛 / 展会 / 活动）**
- 一条一行，默认只显示名字，点击就地展开
- 展开内容：时间、起止、领域、类型、周期、目录序号、**完整阶段时间轴**、官方页面跳转、加入我的
- 「即将到来」与「已过期或未定档」自动分组，日期按当天实时计算，不会因为页面打包时间而过期

**通用**
- 搜索、T 级筛选（T0–T4）、品类筛选
- 全部数据存成本地静态文件，**没有后端、没有账号、没有埋点**
- 你的参与标记存在浏览器 `localStorage`（键名 `cr-joined-v1`），换设备不会同步，但也从不上传

## 数据

| 分区 | 包含 |
|---|---|
| 比赛 | 赛事、AI 赛、AI 榜赛、创业赛、黑客松 |
| 展会 | 行业展会、博览会 |
| 活动 | 会议、社群、校内活动、招聘 |

数据来自两份人工维护的清单（中国高等教育学会竞赛目录 + 本校通知 + 逐条核对的官网），只收录**面向全国大学生、社会可报名**的项目，学校内部小范围活动不收。

**关于日期的诚实说明**：其中约三成是逐条对着官网通知核过的确定日期；其余是按往年赛季规律推定的月份，标为「（月份精度）」并在时间轴上注明「具体待通知」。页面上所有地方都写了「以官网通知为准」——这不是免责套话，是真的还没核到。

## 技术

刻意保持极简：

- **一个 121 KB 的 HTML 文件**，CSS/JS/数据全部内联，双击就能开
- **零依赖、零构建、零请求**：没有 npm、没有框架、没有外链字体、没有图片
- 视觉只用 **Canvas 2D**：每个分区的标志先被压成一张 60×60 的亮度表（300×300 离屏采样、Rec.709 加权、每分区只采样一次），再重绘成 60 列 × 30 段的竖线，线宽严格分四档 `0.38 / 1.12 / 2.28 / 3.80`，透明度四档 `0.15 / 0.64 / 0.93 / 1`
- 背景是同一套点的网格：亮度随时间缓慢流动，鼠标靠近时局部提亮并拉出 1px 牵引线
- 指针交互用弹簧积分（k=145, c=19），检测框用积分图做 7×7 均值 + 非极大值抑制，最多同时跟踪 3 个目标
- 全部动效受 `prefers-reduced-motion` 与右上角开关控制

想换掉数据只改一个地方：文件里的 `var RACE = [...]`，每行 15 个字段，`stages` 是阶段数组。

## 本地打开

```bash
git clone https://github.com/Rec0o/College-Racer.git
cd College-Racer
# 直接双击 index.html 也行；起个静态服务更接近线上
python -m http.server 8000
```

## 部署

仓库本身就是一个 GitHub Pages 站点（`main` 分支根目录），推上去即生效。换到自己的仓库：

1. Fork 或复制 `index.html`
2. Settings → Pages → Source 选 `main` / `/ (root)`
3. 等一分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`

## 目录

```
index.html            # 整个应用（数据、样式、脚本全在里面）
docs/preview-*.jpg    # README 用的截图
LICENSE               # MIT
```

## Roadmap

- [ ] 把「月份精度」的条目逐条核实成确定日期
- [ ] 导出 `.ics`，导入手机系统日历
- [ ] 参与标记跨设备同步（会引入后端，目前刻意不做）
- [ ] 按「这学期还剩几场能打」做推荐，而不是只按日期排

## 已知限制

- 只在桌面 Chromium 与移动端 Safari 手动测过，没做全浏览器矩阵
- 「我参与的」只按日期估倒计时，不解析时刻（除少数带 `HH:mm` 的截止时间）
- 数据靠人工维护，会有滞后；发现错误请开 issue

## 贡献

发现错误的日期、失效的链接、漏掉的赛事，都欢迎开 issue 或直接 PR 改 `var RACE` 里对应那行。一条一行，改动很小。

## License

[MIT](LICENSE) © 2026 Rec0

---

## English

**College-Racer** is a single-file, dependency-free static page that turns 232 Chinese college competitions, expos and meetups into a stage-by-stage timeline. Each entry is broken into registration / campus / provincial / national rounds with dates, an official link, and a one-click "add to mine" that turns into a live countdown stored in `localStorage` only.

No build step, no backend, no tracking. All visuals — including the logos — are drawn with Canvas 2D from a 60×60 luminance table. Deployed on GitHub Pages.
