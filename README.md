<h1 align="center">叶泽楷</h1>

<p align="center">
  <a href="https://github.com/yezekai-lab"><code>@yezekai-lab</code></a> · 温州
  <br>
  大学新生。靠把一个具体问题做成能打开、能运行的程序来学。
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="pygame" src="https://img.shields.io/badge/pygame-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" />
</p>

个人网站：[yezekai-lab.github.io/personal-card](https://yezekai-lab.github.io/personal-card/)

公开的原创仓库是下面三个，都建于 2026 年。本仓库只放这份主页。除此之外的 9 个公开仓库，都是别人教程或资料的 fork，不是我的作品；上游列在文末。

## 自己的项目

### [personal-card](https://github.com/yezekai-lab/personal-card)

**问题。** 把简介、作品和联系方式放在一个网页上，打开就能看。仓库自己的 README 写着这是第一个项目。`index.html` 的描述是：个人简介、项目作品、关于我与联系方式。仓库创建于 2026-07。

**做了什么。**

- 多页面：首页、博客、项目、关于、联系，路由写在 `src/App.jsx`，导航在 `src/components/Navbar.jsx`。另有 `/edit` 编辑页，不在导航里。
- 公开文案在 `public/content.json`，博客在 `public/blog.json`。编辑页把草稿写进浏览器 `localStorage`（`src/context/ContentContext.jsx`）。
- 明暗主题记在 `localStorage`（`src/App.jsx`）。进场、导航和几处交互用了 Framer Motion（`Reveal.jsx`、`Navbar.jsx`、`IdeaOrb.jsx` 等）。
- 推到 `main` 后，`.github/workflows/deploy.yml` 用 Node 20 执行 `npm ci` 和 `npm run build`，再部署到 GitHub Pages。`package.json` 里的 build 带上 `--base=/personal-card/`。

**技术。** JavaScript。`package.json` 的依赖范围是 React ^18.3.1、react-router-dom ^6.28.0、framer-motion ^11.15.0、Vite ^6.0.0。

**打开。** 从首页进入：[https://yezekai-lab.github.io/personal-card/](https://yezekai-lab.github.io/personal-card/)。直接访问 `/projects`、`/about`、`/contact`、`/edit` 会 404；`/blog` 会先撞上仓库里的静态目录 `public/blog/`，目录本身也没有索引页。这些页面要从首页加载之后，用站内导航进去。

线上「项目」页读的是 `public/content.json`。里面现在是个人名片本身，加上两条没有仓库地址的占位：「Python 小工具」「C 语言练习」。`skyblitz_beta` 和 `course-material-finder` 写在这份主页里，那份 JSON 还没有它们。

**本地运行。**

```bash
git clone https://github.com/yezekai-lab/personal-card.git
cd personal-card
npm ci
npm run dev
```

`npm run build` 按 `/personal-card/` 作为 base 构建，和线上路径一致。`npm run preview` 用来看构建结果。

### [skyblitz_beta](https://github.com/yezekai-lab/skyblitz_beta)

**问题。** 《Python 编程：从入门到实践》第 12–14 章的外星人入侵，主循环是固定难度的射击。这个仓库在同一套循环上加了局内三选一和进化：清完一波不再自动加速，强度交给选到的升级。仓库创建于 2026-10，README 标明仍是 beta。

**做了什么。**

- 入口是 `alien_invasion.py`。阶段是枚举（`game_state.py`）：`READY`、`PLAYING`、`PAUSED`、`UPGRADING`、`GAME_OVER`、`QUIT_CONFIRM`。只有 `PLAYING` 时世界会动。
- 仓库 README 写明：升级、进化、状态机和手柄是教材主线之外后加的。
- 外星人三种，分值 50 / 100 / 200（`alien.py`）。`settings.py` 写明清完一波不再加速。第 n 次三选一需要的累计分是 `400 × n × (n + 1) / 2`（`upgrade_threshold`），依次是 400、1200、2400、4000。
- `upgrades.py` 有 10 条带等级上限的升级，和 3 条必须前置满级才出现的进化。卡面标题是英文。

| 进化 | 前置（都要满级） | 代码里的效果 |
| --- | --- | --- |
| STARFALL CANNON | MULTI SHOT ×2，CANNON ×3 | 再多一发，弹速 ×1.5 |
| VOID LANCE | PHASE PIERCE ×1，PSIONIC STORM ×2 | 爆炸半径 +70，并加一层护盾 |
| CHRONO DRIVE | ENGINE ×3，TIME WARP ×2 | 飞船移速 ×1.3，外星舰队速度 ×0.85 |

普通升级是：PSIONIC STORM（击落时伤到周围）、MULTI SHOT、PHASE PIERCE、TIME WARP、PLASMA SHIELD、AUTO FIRE、EXTRA LIFE、ENGINE、CANNON、MAGAZINE。稀有度从 COMMON 到 LEGENDARY，进化卡是 ASCENDED。

- 键盘和第一只手柄收成同一套意图（`input_manager.py`）。没有手柄时用键盘；手柄被拔掉时会丢掉引用。
- 飞船和外星人由 `art.py` 绘制。飞船外观会随多发、穿透、护盾变化（`ship.py`）。窗口 1200×800，60 帧（`settings.py`）。
- 最高分写在运行目录的 `high_score.txt`（`game_stats.py`），这个文件不进仓库。
- 自测入口是 `python selftest.py`。它设置 `SDL_VIDEODRIVER=dummy`，依次跑 `selftest_core.py`、`selftest_input.py`、`selftest_e2e.py`、`selftest_upgrades.py`、`selftest_ui.py`，不弹游戏窗口。

**技术。** Python，pygame。`requirements.txt` 是 `pygame>=2.6,<3`。仓库 README 写的是 Python 3.10+，并注明开发环境是 3.12.10。

**运行。**

```bash
git clone https://github.com/yezekai-lab/skyblitz_beta.git
cd skyblitz_beta
python -m pip install -r requirements.txt
python alien_invasion.py
```

Windows 上如果 `python` 打不开，仓库 README 写的是改用 `py alien_invasion.py`。

### [course-material-finder](https://github.com/yezekai-lab/course-material-finder)

**问题。** 查一门课时，资料散在课程库、开放教材、论文、视频和搜索引擎里。有的页面能抽出正文，有的停在登录或付费页。每条结果要标明自己是哪一种。仓库创建于 2026-11。

**做了什么。**

- 命令行入口 `find.py`。例如 `python find.py "高等数学 期末复习"`。默认把 Markdown 和 JSON 写到 `out/`；`--format` 还可以指定 `csv`、`html`。
- 本机网页 `serve.py` 用标准库 `ThreadingHTTPServer`，默认监听 `127.0.0.1:8765`。前端在 `web/`，是不依赖框架的 HTML、CSS、JavaScript。页面上是一个输入框、每个源的状态，以及导出。
- Windows 双击 `一键启动.cmd`。它调用 `start.cmd`：先找 `python`，没有再找 `py -3`；缺少 `requests` 就安装；然后执行 `serve.py --port auto`。不带参数时会打开浏览器。
- `cmf/sources/__init__.py` 登记了 20 个数据源类。默认关闭 2 个：`gutendex`（Project Gutenberg）、`sogou`（搜狗）。默认会查其余 18 个：`chinaooc`（国家高等教育智慧教育平台）、`bilibili`、`openstax`、`otl`、`ocw`（MIT OpenCourseWare）、`wikibooks`、`openalex`、`crossref`、`doaj`、`zenodo`、`arxiv`、`europepmc`、`bing`、`baidu`、`wikipedia`、`stackexchange`、`github`、`portals`。
- `portals` 不抓页面。`cmf/sources/links.py` 为 15 个平台生成带关键词的检索链接：中国大学 MOOC、学堂在线、智慧树、超星/学习通、国家高等教育智慧教育平台、百度文库、道客巴巴、豆丁网、知网、万方、CSDN、知乎、Google Scholar、YouTube、中国慕课·爱课程。同一文件写明不登录、不绕过付费墙和反爬。
- 报告里的访问状态在 `cmf/report.py`，包括：已抓正文、PDF 直链、被反爬/需登录、未抓取、已下载 PDF。检索编排在 `cmf/engine.py`，排序在 `cmf/rank.py`，抽正文在 `cmf/enrich.py`。
- `tests/` 下四个文件共 64 个 `test_` 用例，夹具在 `tests/fixtures/`，用例本身不访问外网。运行方式写在仓库 README：`python -m unittest discover -s tests -p "test_*.py" -v`。

**技术。** Python。`requirements.txt` 里必需依赖是 `requests>=2.28`，注释写着在 Python 3.14 上用过。`start.cmd` 在找不到 Python 时提示安装 Python 3.10+。

**运行。** 网页默认只监听本机。

```bash
git clone https://github.com/yezekai-lab/course-material-finder.git
cd course-material-finder
python -m pip install -r requirements.txt
python find.py --list-sources
python find.py "数据结构 实验"
python serve.py
```

## 在学

- **Python**：`skyblitz_beta` 和 `course-material-finder`。
- **JavaScript / React / Vite**：`personal-card`，页面放在 GitHub Pages。
- **C / C++**：个人网站文案（`personal-card` 的 `src/data/content.js`）把 C/C++ 列在技能里，时间线写着从指针和内存学起。原创仓库里的源码是 Python 和 JavaScript。

## 其余公开仓库

下面 9 个是 fork。点进去看到的主体是上游的教程或资料，不是这里的原创项目。

| 仓库 | 上游 |
| --- | --- |
| [advanced-java](https://github.com/yezekai-lab/advanced-java) | [doocs/advanced-java](https://github.com/doocs/advanced-java) |
| [awesome-python-for-my-own](https://github.com/yezekai-lab/awesome-python-for-my-own) | [vinta/awesome-python](https://github.com/vinta/awesome-python) |
| [coding-interview-university](https://github.com/yezekai-lab/coding-interview-university) | [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) |
| [cs-self-learning](https://github.com/yezekai-lab/cs-self-learning) | [PKUFlyingPig/cs-self-learning](https://github.com/PKUFlyingPig/cs-self-learning) |
| [free-programming-books](https://github.com/yezekai-lab/free-programming-books) | [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) |
| [hello-algo](https://github.com/yezekai-lab/hello-algo) | [krahets/hello-algo](https://github.com/krahets/hello-algo) |
| [HowToCook](https://github.com/yezekai-lab/HowToCook) | [Anduin2017/HowToCook](https://github.com/Anduin2017/HowToCook) |
| [JavaGuide](https://github.com/yezekai-lab/JavaGuide) | [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) |
| [linux-command](https://github.com/yezekai-lab/linux-command) | [jaywcjlove/linux-command](https://github.com/jaywcjlove/linux-command) |

## GitHub

<p>
  <a href="https://github.com/yezekai-lab">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=yezekai-lab&show_icons=true&hide_border=true&locale=cn&theme=github_dark" />
      <img alt="yezekai-lab 的 GitHub 统计" height="195" src="https://github-readme-stats.vercel.app/api?username=yezekai-lab&show_icons=true&hide_border=true&locale=cn" />
    </picture>
  </a>
  <a href="https://github.com/yezekai-lab">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=yezekai-lab&layout=compact&hide_border=true&locale=cn&langs_count=5&theme=github_dark" />
      <img alt="yezekai-lab 最常用的语言" height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=yezekai-lab&layout=compact&hide_border=true&locale=cn&langs_count=5" />
    </picture>
  </a>
</p>

统计图按公开账号 [yezekai-lab](https://github.com/yezekai-lab) 实时生成，来自 [github-readme-stats](https://github.com/anuraghazra/github-readme-stats)。

## 联系

这些和线上个人网站 `content.json` 里公开的一致。

- 网站：[yezekai-lab.github.io/personal-card](https://yezekai-lab.github.io/personal-card/)
- 邮箱：[3995479885@qq.com](mailto:3995479885@qq.com)
- GitHub：[@yezekai-lab](https://github.com/yezekai-lab)
