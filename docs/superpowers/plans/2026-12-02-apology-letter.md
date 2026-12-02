# 给陈老师的道歉信 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers-subagent-driven-development (recommended) or superpowers-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 一个微信里点开即可阅读的手机竖屏 H5 道歉页——第一幕真诚道歉信、第二幕认错试卷+原谅按钮、第三幕原谅证书，发给陈老师哄她开心。

**Architecture:** 单个自包含 `index.html`（无构建、无外链、零依赖），三幕纵向滚动结构，滚动浮现用 IntersectionObserver，按钮状态机用原生 JS，托�管 GitHub Pages。

**Tech Stack:** 原生 HTML/CSS/JS（ES2017，微信 WKWebView/X5 兼容），CSS 动画，IntersectionObserver。

**内容红线（实现时必须遵守）：**
1. 页面渲染文案中**不出现"凶"字**
2. 全程第一人称"我"→第二人称"你"，叙述中不出现"付裕"（仅落款）和"她"
3. 所有错都在"我"，试卷没有一道题指向陈老师

**验证方式说明：** 纯静态单页、无逻辑模块可单测，每个任务用「本地起服务 + 浏览器验证」代替自动化测试：`python3 -m http.server 4173` 后在浏览器访问 `http://localhost:4173/`，用开发者工具 iPhone 尺寸视口验证。每个任务结束跑一遍完整三幕流程确认无回归。

---

### Task 1: 页面骨架 + CONFIG + 奶油风基础样式

**Files:**
- Create: `index.html`

- [ ] **Step 1: 写页面骨架**

创建 `index.html`，完整内容如下（本任务是后面所有任务的地基，`<!-- ACT-N -->` 注释处是后续任务的插入点，必须保留）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#fff7f0">
<title>给陈老师的一封信</title>
<style>
/* ===== CONFIG 对应的 CSS 变量（内容改 CONFIG，不改这里）===== */
:root {
  --bg1: #fff7f0;
  --bg2: #ffe9ec;
  --ink: #6b4a52;
  --ink-soft: #c4a3ad;
  --accent: #e8798f;
  --paper: #ffffff;
}
* { margin: 0; padding: 0; box-sizing: border-box; }
html { -webkit-text-size-adjust: 100%; }
body {
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
  background: linear-gradient(180deg, var(--bg1), var(--bg2) 60%, #ffdfe6);
  color: var(--ink);
  line-height: 1.9;
  min-height: 100vh;
  padding: 0 20px calc(40px + env(safe-area-inset-bottom));
  overflow-x: hidden;
  -webkit-tap-highlight-color: transparent;
}

/* ===== 信纸卡片 ===== */
.paper {
  background: var(--paper);
  border-radius: 16px;
  box-shadow: 0 8px 30px rgba(232, 121, 143, .12);
  padding: 28px 24px;
  margin: 24px auto;
  max-width: 560px;
}

/* ===== 滚动浮现动画 ===== */
.reveal {
  opacity: 0;
  transform: translateY(18px);
  transition: opacity .8s ease, transform .8s ease;
}
.reveal.on { opacity: 1; transform: none; }

/* ===== 通用按钮 ===== */
.btn {
  display: block;
  width: 100%;
  max-width: 320px;
  margin: 14px auto;
  padding: 14px 20px;
  border: none;
  border-radius: 999px;
  font-size: 17px;
  font-family: inherit;
  cursor: pointer;
  transition: transform .15s ease;
  -webkit-user-select: none; user-select: none;
}
.btn:active { transform: scale(.96); }
.btn-pink { background: linear-gradient(135deg, #f9a8bd, var(--accent)); color: #fff; box-shadow: 0 6px 18px rgba(232,121,143,.35); }
.btn-ghost { background: #fff; color: var(--accent); border: 1.5px solid #f4c3cd; }

/* ===== 隐藏/显示幕 ===== */
.act { transition: opacity .6s ease; }
.act.hidden { display: none; }
</style>
</head>
<body>
<!-- ACT-1：道歉信（Task 2 插入）-->
<!-- ACT-2：试卷 + 原谅按钮（Task 3 插入）-->
<!-- ACT-3：原谅证书（Task 4 插入）-->

<script>
/* ============================================================
 * CONFIG：只改这里，不用碰其他代码
 * ============================================================ */
const CONFIG = {
  title: "陈老师",                                  // 抬头称谓
  signature: "付裕",                                // 落款
  whisper: "以后的每一个「啊」，我都当成最温柔的来听。", // 证书下的悄悄话
  incidentDate: "那天晚上",                          // 信里提到事件的日期文案
};
document.title = "给" + CONFIG.title + "的一封信";

/* 滚动浮现：给所有 .reveal 元素挂 IntersectionObserver */
function bindReveal(root) {
  var els = (root || document).querySelectorAll(".reveal:not(.on)");
  if (!("IntersectionObserver" in window)) {
    els.forEach(function (e) { e.classList.add("on"); });
    return;
  }
  var io = new IntersectionObserver(function (entries) {
    entries.forEach(function (en) {
      if (en.isIntersecting) { en.target.classList.add("on"); io.unobserve(en.target); }
    });
  }, { threshold: 0.25 });
  els.forEach(function (e) { io.observe(e); });
}
bindReveal();
</script>
</body>
</html>
```

- [ ] **Step 2: 起服务验证**

Run: `python3 -m http.server 4173`（后台运行）
浏览器开 `http://localhost:4173/`，开发者工具切 iPhone 视口。
Expected: 奶油渐变背景，无 console 报错，空白正文（三幕未填）。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 页面骨架、CONFIG 与基础样式"
```

---

### Task 2: 第一幕 · 道歉信

**Files:**
- Modify: `index.html`（替换 `<!-- ACT-1 -->` 注释）

- [ ] **Step 1: 插入第一幕 HTML**

将 `index.html` 中的注释行 `<!-- ACT-1：道歉信（Task 2 插入）-->` 整行替换为：

```html
<section id="act1" class="act">
  <div class="paper reveal">
    <p style="text-align:center; font-size:15px; color:var(--ink-soft); letter-spacing:2px;">— 封面 —</p>
    <h1 style="text-align:center; font-size:24px; margin:16px 0; color:var(--accent);">
      致 <span data-cfg="title"></span>
    </h1>
    <p style="text-align:center; color:var(--ink-soft); font-size:14px;">一封需要你慢慢往下看的信 🎀</p>
  </div>

  <div class="paper reveal">
    <p><span data-cfg="title"></span>：</p>
    <p>见字如面。</p>
    <p><span data-cfg="incidentDate"></span>，我发微信问你几点睡。你回我三个字：</p>
    <p style="text-align:center; font-size:18px; margin:10px 0; color:var(--accent);">“12点啊~”</p>
    <p>就这一个“啊”，我在心里给你加了一整场戏——我以为你在嫌我烦，以为你不想理我，于是先委屈，后生气，还给你扣了一顶根本不存在的帽子。</p>
  </div>

  <div class="paper reveal">
    <p>后来我把那条消息翻来覆去看了很多遍。越看越明白：</p>
    <p>那个“啊”分明是温柔的，带着你平时说话软软的尾音。</p>
    <p>是我自己戴上了找茬滤镜，把最温柔的一句话，看成了最难懂的谜语。</p>
  </div>

  <div class="paper reveal">
    <p style="font-size:19px; color:var(--accent); font-weight:bold;">对不起。</p>
    <p>你说话的样子没有一点问题，有问题的，是我自导自演的那场内心戏。</p>
    <p>我不该拿自己脑补出来的语气，给你真心的回复定罪。</p>
  </div>

  <div class="paper reveal">
    <p>以后你再发“啊”——不管是“12点啊”还是“好的啊”——我都先当你是在温柔地跟我说话。</p>
    <p>因为你本来就是。</p>
    <p>这封信没有语音，但每一句，我都按最温柔的语气，念给你听。</p>
    <p style="text-align:right; margin-top:20px;">——<span data-cfg="signature"></span></p>
  </div>

  <p class="reveal" style="text-align:center; color:var(--ink-soft); font-size:14px;">信写完了。但我还准备了一份东西 👇</p>
</section>
```

- [ ] **Step 2: 插入 CONFIG 绑定 JS**

在 `index.html` 的 `bindReveal();` 调用行**之前**插入：

```js
/* 把 CONFIG 填进 data-cfg 占位 */
document.querySelectorAll("[data-cfg]").forEach(function (el) {
  el.textContent = CONFIG[el.getAttribute("data-cfg")] || "";
});
```

- [ ] **Step 3: 浏览器验证**

刷新 `http://localhost:4173/`。
Expected:
- 五张信纸卡片依次浮现（滚动到哪亮到哪）
- 抬头"致 陈老师"、落款"——付裕"、正文"那天晚上"均来自 CONFIG
- 通篇找不到"凶"字，没有第三人称"她"或"付裕"出现在叙述里（落款除外）
- 修改 CONFIG.title 为别的词，刷新后抬头跟着变

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: 第一幕道歉信（第一人称全文）"
```

---

### Task 3: 第二幕 · 认错试卷 + 原谅按钮状态机

**Files:**
- Modify: `index.html`（替换 `<!-- ACT-2 -->` 注释；追加 JS）

- [ ] **Step 1: 插入试卷 HTML**

将 `<!-- ACT-2：试卷 + 原谅按钮（Task 3 插入）-->` 整行替换为：

```html
<section id="act2" class="act hidden">
  <div class="paper reveal">
    <p style="text-align:center; font-size:13px; color:var(--ink-soft); letter-spacing:2px;">绝密★启用前</p>
    <h2 style="text-align:center; font-size:20px; margin:12px 0; color:var(--accent);">《认错态度检测试卷》</h2>
    <p style="text-align:center; font-size:13px; color:var(--ink-soft);">命题人：<span data-cfg="signature"></span>　监考老师：<span data-cfg="title"></span></p>

    <div id="quiz" style="margin-top:22px;"></div>

    <button id="submitQuiz" class="btn btn-pink" style="margin-top:24px;">交卷 ✔</button>
    <p id="quizHint" style="text-align:center; font-size:13px; color:var(--ink-soft); min-height:20px;"></p>
  </div>

  <div id="forgiveWrap" class="paper reveal hidden" style="text-align:center;">
    <p style="font-size:18px;">批卷结果：<b style="color:var(--accent);">满分，认错态度端正。</b></p>
    <p style="margin:10px 0 18px; font-size:18px;">那么，<span data-cfg="title"></span>，可以原谅我吗？</p>
    <button id="btnForgive" class="btn btn-pink">原谅 🤍</button>
    <button id="btnThink" class="btn btn-ghost">再想想</button>
  </div>
</section>
```

- [ ] **Step 2: 追加试卷与按钮状态机 JS**

在 `index.html` 的 `bindReveal();` 之后追加：

```js
/* ============================================================
 * 第二幕：试卷 + 原谅按钮状态机
 * ============================================================ */
var QUIZ = [
  { q: "1. 这次的错在谁？", opts: ["A. 我", "B. 我", "C. 还是我"] },
  { q: "2. 你那句“12点啊~”的语气是？", opts: ["A. 温柔", "B. 特别温柔", "C. 温柔到发光"] },
  { q: "3. 我以后遇到看不懂的话，怎么办？", opts: ["A. 先想最温柔的意思", "B. 直接问你", "C. A 和 B 都做"] },
];

(function initQuiz() {
  var box = document.getElementById("quiz");
  QUIZ.forEach(function (item, qi) {
    var p = document.createElement("p");
    p.style.cssText = "margin:18px 0 8px; font-weight:bold;";
    p.textContent = item.q;
    box.appendChild(p);
    item.opts.forEach(function (opt, oi) {
      var label = document.createElement("label");
      label.style.cssText = "display:block; padding:9px 12px; margin:6px 0; border-radius:10px; background:#fff5f6; font-size:15px;";
      var radio = document.createElement("input");
      radio.type = "radio";
      radio.name = "q" + qi;
      radio.value = oi;
      radio.style.cssText = "margin-right:10px; accent-color:#e8798f;";
      label.appendChild(radio);
      label.appendChild(document.createTextNode(opt));
      label.addEventListener("change", function () {
        label.style.background = "#ffe1e7";
      });
      box.appendChild(label);
    });
  });
})();

document.getElementById("submitQuiz").addEventListener("click", function () {
  var answered = QUIZ.every(function (_, qi) {
    return document.querySelector('input[name="q' + qi + '"]:checked');
  });
  var hint = document.getElementById("quizHint");
  if (!answered) {
    hint.textContent = "🥺 还有题没答……都是送分题呀。";
    return;
  }
  hint.textContent = "批卷中……";
  var me = this;
  setTimeout(function () {
    me.closest(".paper").style.transition = "opacity .5s ease";
    me.closest(".paper").style.opacity = "0";
    setTimeout(function () {
      me.closest(".paper").classList.add("hidden");
      var fw = document.getElementById("forgiveWrap");
      fw.classList.remove("hidden");
      bindReveal(fw);
      fw.scrollIntoView({ behavior: "smooth", block: "center" });
    }, 500);
  }, 600);
});

/* “再想想”按钮：点 3 次软化，最后自己变成原谅 */
var THINK_LINES = [
  "再想想 🤔",
  "好嘛，我再检讨一会儿 🥺",
  "我错啦，奶茶已经在路上 🧋",
  "好吧……那就原谅一下下 🤍",
];
var thinkCount = 0;
document.getElementById("btnThink").addEventListener("click", function () {
  thinkCount++;
  if (thinkCount < THINK_LINES.length - 1) {
    /* 第 1、2 下：换求饶话 */
    this.textContent = THINK_LINES[thinkCount];
  } else {
    /* 第 3 下：自己变成原谅按钮 */
    var me = this;
    me.textContent = THINK_LINES[THINK_LINES.length - 1];
    me.style.background = "linear-gradient(135deg,#f9a8bd,#e8798f)";
    me.style.color = "#fff";
    me.onclick = function () { document.getElementById("btnForgive").click(); };
  }
});
```

- [ ] **Step 3: 浏览器验证（状态机重点）**

刷新页面，滚到底部看不到第二幕（`hidden` 生效）。
临时验证法：console 里执行 `document.getElementById('act2').classList.remove('hidden'); bindReveal();` 让第二幕提前可见，然后：
1. 3 道题都不选 → 点交卷 → 出现"还有题没答"提示
2. 每题任选一项 → 交卷 → "批卷中…" → 试卷淡出 → 原谅环节浮现
3. "再想想"：点一下变"好嘛，我再检讨一会儿"，第二下变"我错啦，奶茶已经在路上"，第三下变成粉色"好吧……那就原谅一下下"，再点触发原谅
Expected: 以上每步文案与设计一致，无 console 报错。

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: 第二幕认错试卷与原谅按钮状态机"
```

---

### Task 4: 第一、二幕衔接 + 第三幕 · 原谅证书

**Files:**
- Modify: `index.html`（替换 `<!-- ACT-3 -->` 注释；修改第一幕结尾；追加 JS）

- [ ] **Step 1: 第一幕结尾加"进入试卷"按钮**

将第一幕结尾的 `<p class="reveal" style="text-align:center; color:var(--ink-soft); font-size:14px;">信写完了。但我还准备了一份东西 👇</p>` 替换为：

```html
<p class="reveal" style="text-align:center; color:var(--ink-soft); font-size:14px;">信写完了。我还准备了一份东西 👇</p>
<button id="openQuiz" class="btn btn-pink reveal">拆开看看 🎁</button>
```

- [ ] **Step 2: 插入证书 HTML**

将 `<!-- ACT-3：原谅证书（Task 4 插入）-->` 整行替换为：

```html
<section id="act3" class="act hidden">
  <div id="certPaper" class="paper" style="text-align:center; position:relative; overflow:hidden;">
    <p style="font-size:13px; color:var(--ink-soft); letter-spacing:3px;">CERTIFICATE OF FORGIVENESS</p>
    <h2 style="font-size:26px; color:var(--accent); margin:14px 0;">原 谅 证 书</h2>
    <p style="margin:16px 0;">兹证明</p>
    <p style="font-size:22px; font-weight:bold; color:var(--ink);"><span data-cfg="title"></span></p>
    <p style="margin:16px 0;">已于 <span id="certDate"></span> 原谅了</p>
    <p style="font-size:22px; font-weight:bold; color:var(--ink);"><span data-cfg="signature"></span></p>
    <p style="margin:18px 0 8px; color:var(--ink-soft); font-size:14px;">特发此证，以资珍惜。</p>
    <p style="text-align:right; margin-top:18px; font-size:14px;">已被原谅的人 敬上</p>

    <div id="seal" style="position:absolute; right:22px; bottom:64px; width:86px; height:86px; border:4px solid #d33; border-radius:50%; display:flex; align-items:center; justify-content:center; color:#d33; font-size:22px; font-weight:bold; letter-spacing:4px; transform:scale(0) rotate(-25deg); opacity:0; transform-origin:center;">已原谅</div>
  </div>

  <p id="whisper" class="reveal" style="text-align:center; color:var(--ink-soft); font-size:15px; max-width:420px; margin:8px auto 0;"></p>
  <p class="reveal" style="text-align:center; margin-top:26px; font-size:15px;">把手机还给陈老师，让我亲口说剩下的话 🤍</p>
</section>
```

- [ ] **Step 3: 追加衔接与证书 JS**

在 Task 3 的 JS 之后追加：

```js
/* ============================================================
 * 幕间衔接 + 第三幕：证书
 * ============================================================ */
document.getElementById("openQuiz").addEventListener("click", function () {
  var act1 = document.getElementById("act1");
  act1.style.transition = "opacity .5s ease";
  act1.style.opacity = "0";
  setTimeout(function () {
    act1.classList.add("hidden");
    var act2 = document.getElementById("act2");
    act2.classList.remove("hidden");
    bindReveal(act2);
    act2.scrollIntoView({ behavior: "smooth", block: "start" });
  }, 500);
});

document.getElementById("btnForgive").addEventListener("click", function () {
  var act2 = document.getElementById("act2");
  act2.style.transition = "opacity .5s ease";
  act2.style.opacity = "0";
  setTimeout(function () {
    act2.classList.add("hidden");
    var act3 = document.getElementById("act3");
    act3.classList.remove("hidden");
    bindReveal(act3);

    /* 证书日期 = 打开当天 */
    var d = new Date();
    document.getElementById("certDate").textContent =
      d.getFullYear() + " 年 " + (d.getMonth() + 1) + " 月 " + d.getDate() + " 日";
    document.getElementById("whisper").textContent = CONFIG.whisper;

    confetti();
    act3.scrollIntoView({ behavior: "smooth", block: "start" });

    /* 印章延迟盖上 */
    setTimeout(function () {
      var seal = document.getElementById("seal");
      seal.style.transition = "transform .45s cubic-bezier(.2,2.2,.6,.9), opacity .2s ease";
      seal.style.transform = "scale(1) rotate(-14deg)";
      seal.style.opacity = "1";
    }, 900);
  }, 500);
});

/* 撒花：一次性生成 40 个彩色小纸屑，2 秒后自清理 */
function confetti() {
  if (!Element.prototype.animate) return; /* 老内核直接跳过撒花，不影响主流程 */
  var colors = ["#f9a8bd", "#e8798f", "#ffd98a", "#a8d8f9", "#c7b9ff"];
  for (var i = 0; i < 40; i++) {
    (function (i) {
      var c = document.createElement("div");
      var size = 6 + Math.random() * 6;
      c.style.cssText = "position:fixed; top:-12px; left:" + Math.random() * 100 + "vw; width:" + size + "px; height:" + size * 0.6 + "px; background:" + colors[i % colors.length] + "; z-index:99; pointer-events:none; border-radius:2px;";
      document.body.appendChild(c);
      var fall = c.animate(
        [
          { transform: "translateY(0) rotate(0)", opacity: 1 },
          { transform: "translateY(" + (window.innerHeight + 30) + "px) rotate(" + (360 + Math.random() * 540) + "deg)", opacity: .7 },
        ],
        { duration: 1400 + Math.random() * 1200, easing: "cubic-bezier(.3,.4,.6,1)" }
      );
      fall.onfinish = function () { c.remove(); };
    })(i);
  }
}
```

- [ ] **Step 4: 全流程浏览器验证**

刷新 `http://localhost:4173/`，完整走一遍：
1. 信逐张浮现 → 点"拆开看看 🎁" → 第一幕淡出、试卷浮现
2. 答题交卷 → 原谅环节
3. 点"原谅 🤍" → 撒花 → 证书浮现 → 印章延迟 0.9 秒"啪"地转着盖下
4. 证书日期是今天；悄悄话是 CONFIG.whisper
Expected: 全程无 console 报错，动画流畅，`hidden` 切换无布局跳闪。

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: 第三幕原谅证书与幕间衔接"
```

---

### Task 5: 氛围装饰（飘落爱心）+ 移动端体检

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 加飘落爱心**

在 `<body>` 开头（第一个 `<!-- ACT -->` 注释之前）插入：

```html
<div id="hearts" aria-hidden="true"></div>
```

在 `<style>` 块末尾（`</style>` 前）追加：

```css
/* ===== 飘落爱心 ===== */
#hearts { position: fixed; inset: 0; pointer-events: none; overflow: hidden; z-index: 1; }
#hearts span {
  position: absolute; top: -24px; opacity: 0;
  animation: heartFall linear infinite;
}
@keyframes heartFall {
  0%   { transform: translateY(-24px) rotate(0deg); opacity: 0; }
  10%  { opacity: .55; }
  90%  { opacity: .35; }
  100% { transform: translateY(105vh) rotate(160deg); opacity: 0; }
}
.act { position: relative; z-index: 2; }
```

在 `</script>` 前追加：

```js
/* ===== 飘落爱心：8 个固定元素，CSS transform 动画，低性能开销 ===== */
(function hearts() {
  var box = document.getElementById("hearts");
  var glyphs = ["💗", "🩷", "✨", "🌸"];
  for (var i = 0; i < 8; i++) {
    var s = document.createElement("span");
    s.textContent = glyphs[i % glyphs.length];
    s.style.left = (5 + Math.random() * 90) + "%";
    s.style.fontSize = (12 + Math.random() * 12) + "px";
    s.style.animationDuration = (7 + Math.random() * 8) + "s";
    s.style.animationDelay = (Math.random() * 9) + "s";
    box.appendChild(s);
  }
})();
```

- [ ] **Step 2: 移动端体检清单**

iPhone 视口（375px 宽）逐项检查：
- 无横向滚动条（`overflow-x: hidden` 生效）
- 按钮可点区域足够大（≥44px 高），点击无 300ms 延迟
- 爱心不遮挡文字交互（`pointer-events: none`）
- 底部安全区（Liu 海屏）无按钮被遮挡
- 微信内置浏览器判断点：无 `position: fixed` 与软键盘冲突问题、`100vh` 无异常跳动（本页未依赖 100vh 定位）
Expected: 全部通过。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 飘落爱心氛围装饰与移动端适配"
```

---

### Task 6: 部署 GitHub Pages

**Files:**
- Create: `README.md`（可选说明）

- [ ] **Step 1: 建 GitHub 仓库并推送（需要付裕的 GitHub 账号）**

先检查 `gh` CLI：`gh auth status`
- 已登录：`gh repo create apology-to-teacher-chen --public --source=. --push`
- 未登录：让用户手动在 github.com 建空仓 `apology-to-teacher-chen`，然后 `git remote add origin git@github.com:<用户名>/apology-to-teacher-chen.git && git push -u origin main`

- [ ] **Step 2: 开启 Pages**

`gh api repos/<用户名>/apology-to-teacher-chen/pages -X POST -f "source[branch]=main" -f "source[path]=/"`（若报 409 已存在则忽略）

- [ ] **Step 3: 验证线上地址**

等 1-2 分钟后访问 `https://<用户名>.github.io/apology-to-teacher-chen/`
Expected: 页面正常打开，完整三幕流程走通。

- [ ] **Step 4: 微信实测**

用户手机微信打开该链接，完整走一遍，确认：
- 打开速度正常（单文件无外链）
- 动画流畅
- 发给陈老师 🎀

- [ ] **Step 5: Commit（README）**

```markdown
# 给陈老师的道歉信

微信点开即看的道歉页。改个人信息只动 `index.html` 顶部的 `CONFIG`。
```

```bash
git add README.md
git commit -m "docs: README"
git push
```

---

## 完成标准

- `index.html` 单文件自包含，线上微信可开
- 三幕全流程无报错；"再想想"状态机正确
- 通篇文案：无"凶"字、无第三人称叙述、署名"付裕"
- CONFIG 四项可改且生效
