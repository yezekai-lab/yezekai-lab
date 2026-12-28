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
  <img alt="HTML" src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" />
</p>

现在主要写 Python，也在学 C。用 React 做过个人网站，最近做了一个可以离线打开的高数与线代练习页。

个人网站：[yezekai-lab.github.io/personal-card](https://yezekai-lab.github.io/personal-card/)

下面四个仓库是我写的。除此之外的公开仓库，都是别人教程或资料的 fork，不是我的作品。

## 自己的项目

### [math-journey](https://github.com/yezekai-lab/math-journey)

**问题。** 高数和线代要反复练，题目、草稿和进度却容易散掉。我想做一个打开就能练、断网也能继续的页面。

**做了什么。** 公开页叫「数境奇旅」，已经放在 GitHub Pages 上，页面标着「数境 2.0」。高数和线代各有 8 章，每章 10 道速练，一共 160 道。速练可以先看提示再作答，答错会进错题本。另有 12 道公开研习题，可以不限时推导；大题可以写文字草稿，也可以在页面上手写，对照后再自评。还有「30 秒起手练习」：先想第一步，再展开完整推导并自评。

「每日远征」里有今天的「今日路线」。开始前可以切换科目，并选择「标准」或「轻量」。开始之后，今天的题单就固定了；各站可以单独进入。题单在当地零点刷新。

「复习日历」写明：答错当天再练，用提示后答对明天复习。独立完成后，复习间隔依次为 3、7、14、30 天。答题后可以选出这道题最让你卡住的地方；「错因分析」会统计错因，并把同类题排成一组供你复练。能力树上的技能从 Lv.0 到 Lv.4，依次叫未探索、初识、入门、熟练、精通。

进度、错题和草稿记在本机。页面会注册 Service Worker，把公开首页和公式字体等资源缓存在浏览器里；先联网打开一次后，可以再离线打开。公式用 KaTeX 排版。高数和线代还各有一张能力树，按知识点查看解题思路。

**技术。** 页面是 HTML、CSS 和 JavaScript。公式排版用 KaTeX。离线靠 Web App Manifest 和 Service Worker。

**打开。** [yezekai-lab.github.io/math-journey](https://yezekai-lab.github.io/math-journey/)

### [course-material-finder](https://github.com/yezekai-lab/course-material-finder)

**问题。** 查一门课时，课件、教材、视频和论文散在各处。有的页面能直接读，有的要登录或付费。希望搜一次就能分清：哪条已经拿到正文，哪条只是入口。

**做了什么。** 输入课名，默认同时查 18 个公开来源，包括国家高等教育智慧教育平台、B 站、MIT 开放课程、OpenStax、arXiv、OpenAlex、百度、必应和 GitHub。能打开的页面会抽出一段正文；中国大学 MOOC、知网、百度文库这类登录或付费站点只给带关键词的检索链接，并标明这是链接。结果可以导出 Markdown、JSON、CSV 和 HTML。除了命令行，还有一个本机网页：一个输入框、每个来源的进度，以及导出。Windows 上双击「一键启动」即可。

**技术。** Python，依赖是 requests。网页是原生 HTML、CSS 和 JavaScript，由本机的 Python 服务打开。

**运行。**

```bash
git clone https://github.com/yezekai-lab/course-material-finder.git
cd course-material-finder
python -m pip install -r requirements.txt
python find.py "高等数学 期末复习"
python serve.py
```

`python serve.py` 会在本机打开页面，默认地址是 `http://127.0.0.1:8765`。Windows 也可以双击 `一键启动.cmd`：它会寻找 Python，缺 `requests` 时自动安装，然后打开浏览器。

### [skyblitz_beta](https://github.com/yezekai-lab/skyblitz_beta)

**问题。** 教材《Python 编程：从入门到实践》里的外星人入侵，打完一波还是原来的难度。我想让一局自己变强：分数到了就停下来选升级，相关升级拿满后再出现进化。现在还是 beta。

**做了什么。** 用 pygame 写的射击游戏。外星人分三种，分值 50、100、200，看颜色就能分出先打谁。累计分到 400、1200、2400、4000 这样的节点会暂停，三张升级卡里选一张。升级能叠，有上限，越稀有越少见：多发、穿透、自动射击、加命、护盾、范围爆炸、舰队减速、移速、弹速、弹匣。两条相关升级都满级后，会多出一张进化卡，例如弹幕更密且更快、爆炸更大并送一层护盾，或者飞船更快、外星舰队更慢。键盘就能玩，也支持手柄。飞船和外星人都是代码画的，拿到多发、穿透或护盾时，飞船外观会跟着变。卡面文字是英文。最高分记在本机。

**技术。** Python 3.10 及以上，pygame 2.6。

**运行。**

```bash
git clone https://github.com/yezekai-lab/skyblitz_beta.git
cd skyblitz_beta
python -m pip install -r requirements.txt
python alien_invasion.py
```

Windows 上如果 `python` 打不开，用 `py alien_invasion.py`。想先看逻辑是否还在，可以跑 `python selftest.py`，全程不弹窗口。

### [personal-card](https://github.com/yezekai-lab/personal-card)

**问题。** 想有一个打开就能看的页面：我是谁、做过什么、怎么联系。这是我的第一个项目。

**做了什么。** 一个多页面的个人网站，有首页、博客、项目、关于和联系。可以切换明暗主题，滚动和导航带进场动效。站内可以改文案，草稿留在自己的浏览器里。已经放在 GitHub Pages 上。

**技术。** JavaScript，React，React Router，Vite，Framer Motion。

**打开。** [yezekai-lab.github.io/personal-card](https://yezekai-lab.github.io/personal-card/)

本地运行：

```bash
git clone https://github.com/yezekai-lab/personal-card.git
cd personal-card
npm ci
npm run dev
```

## 在学

- **Python**：写小工具，也写游戏
- **C**：从指针和内存这些基础学起
- **前端**：React、Vite，以及可离线打开的静态练习页，都放在 GitHub Pages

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

- 网站：[yezekai-lab.github.io/personal-card](https://yezekai-lab.github.io/personal-card/)
- 邮箱：[3995479885@qq.com](mailto:3995479885@qq.com)
- GitHub：[@yezekai-lab](https://github.com/yezekai-lab)
