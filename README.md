# Website.fun
Trool capcha
html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Website.Fun — Проверка на человека (Beta)</title>
<style>
  :root {
    --bg: #f4f3ef;
    --card: #ffffff;
    --ink: #1e1e1e;
    --muted: #666666;
    --border: #222222;
    --accent: #2563eb;
    --ok: #16a34a;
    --warn: #f59e0b;
    --bad: #dc2626;
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0;
    padding: 0;
    background: var(--bg);
    color: var(--ink);
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    overflow: auto;
    min-height: 100vh;
  }
  /* Свободная прокрутка во всех направлениях */
  .scroll-world {
    min-width: 105vw;
    min-height: 105vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }
  .beta-bar {
    background: #fef3c7;
    border: 2px dashed #b45309;
    color: #78350f;
    padding: 6px 12px;
    border-radius: 6px;
    font-size: 12px;
    max-width: 440px;
    width: 100%;
    margin-bottom: 12px;
    text-align: center;
    transform: rotate(-0.4deg);
  }
  .app-box {
    background: var(--card);
    border: 2px solid var(--border);
    box-shadow: 4px 4px 0px var(--border);
    border-radius: 8px;
    width: 100%;
    max-width: 440px;
    padding: 16px;
    position: relative;
  }
  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 2px solid #eee;
    padding-bottom: 10px;
    margin-bottom: 14px;
  }
  .logo {
    font-weight: 900;
    font-size: 20px;
    letter-spacing: -0.5px;
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .logo span {
    background: var(--ink);
    color: #fff;
    padding: 1px 6px;
    border-radius: 4px;
    font-size: 13px;
  }
  .icon-btn {
    background: #f3f4f6;
    border: 1.5px solid var(--border);
    border-radius: 6px;
    padding: 5px 9px;
    cursor: pointer;
    font-size: 13px;
    font-weight: 600;
  }
  .icon-btn:hover { background: #e5e7eb; }

  /* Меню */
  .menu-card {
    border: 2px solid var(--border);
    border-radius: 8px;
    padding: 14px;
    text-align: center;
    background: #fafafa;
  }
  .menu-preview {
    width: 100%;
    height: 110px;
    background: #eef2ff;
    border: 1.5px dashed #6366f1;
    border-radius: 6px;
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
  }
  .fake-checkbox {
    width: 24px;
    height: 24px;
    border: 2.5px solid #4b5563;
    background: #fff;
    border-radius: 3px;
    margin-right: 10px;
  }
  .btn-main {
    background: var(--accent);
    color: #fff;
    border: 2px solid var(--border);
    box-shadow: 2px 2px 0 var(--border);
    padding: 10px 18px;
    font-size: 15px;
    font-weight: 700;
    border-radius: 6px;
    cursor: pointer;
    width: 100%;
    margin-top: 10px;
  }
  .btn-main:active { transform: translate(1px, 1px); box-shadow: 1px 1px 0 var(--border); }

  /* Настройки */
  .settings-panel {
    background: #f9fafb;
    border: 1.5px solid var(--border);
    border-radius: 6px;
    padding: 12px;
    margin-bottom: 12px;
    font-size: 13px;
  }
  .settings-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
  }
  .settings-row:last-child { margin-bottom: 0; }

  /* Игровая зона */
  .level-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 12px;
    color: var(--muted);
    margin-bottom: 8px;
    font-weight: 700;
  }
  .task-title {
    font-size: 15px;
    font-weight: 700;
    margin-bottom: 10px;
    line-height: 1.3;
  }
  .arena {
    border: 1.5px solid #cbd5e1;
    background: #f8fafc;
    border-radius: 6px;
    min-height: 220px;
    padding: 12px;
    position: relative;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }

  /* Капча галочка */
  .recaptcha-box {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: #f9f9f9;
    border: 1px solid #d3d3d3;
    border-radius: 4px;
    padding: 12px 14px;
    width: 260px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
    user-select: none;
  }
  .rc-left { display: flex; align-items: center; gap: 10px; }
  .rc-check {
    width: 26px; height: 26px;
    border: 2px solid #c1c1c1;
    background: #fff;
    border-radius: 2px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 18px; color: var(--ok); font-weight: bold;
  }
  .rc-check:hover { border-color: #888; }
  .rc-brand { font-size: 9px; color: #777; text-align: center; line-height: 1.2; }

  /* Сетка картинок */
  .grid-3x3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 5px;
    width: 100%;
    max-width: 270px;
  }
  .tile {
    aspect-ratio: 1;
    background: #fff;
    border: 2px solid #cbd5e1;
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 32px;
    cursor: pointer;
    user-select: none;
    transition: transform 0.1s;
    position: relative;
  }
  .tile.selected {
    border-color: var(--accent);
    background: #dbeafe;
    transform: scale(0.93);
  }
  .tile.selected::after {
    content: '✓';
    position: absolute;
    top: 2px; left: 4px;
    background: var(--accent);
    color: #fff;
    font-size: 11px;
    width: 16px; height: 16px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
  }

  /* Ввод текста и анимации */
  .captcha-canvas-box {
    width: 100%;
    height: 90px;
    background: #fff;
    border: 1.5px solid #94a3b8;
    border-radius: 4px;
    margin-bottom: 10px;
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
  }
  .anim-char {
    font-family: 'Courier New', monospace;
    font-size: 28px;
    font-weight: 900;
    display: inline-block;
    user-select: none;
  }
  @keyframes spinChar {
    0% { transform: rotate(0deg) translateY(0px); }
    50% { transform: rotate(180deg) translateY(-8px); }
    100% { transform: rotate(360deg) translateY(0px); }
  }
  @keyframes wobbleChar {
    0%, 100% { transform: translateX(-6px) skewX(-12deg); }
    50% { transform: translateX(6px) skewX(12deg); }
  }
  .text-input {
    width: 100%;
    padding: 8px 10px;
    border: 2px solid var(--border);
    border-radius: 4px;
    font-size: 16px;
    text-align: center;
    font-weight: 700;
  }

  /* Много кнопок */
  .many-btns-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
    width: 100%;
  }
  .decoy-btn {
    padding: 8px 4px;
    font-size: 11px;
    font-weight: 700;
    border: 1.5px solid #475569;
    background: #fff;
    border-radius: 4px;
    cursor: pointer;
  }
  .decoy-btn:hover { background: #f1f5f9; }

  /* Перетаскивание на тень */
  .shadow-arena {
    width: 100%;
    height: 210px;
    position: relative;
  }
  .drag-letter {
    width: 54px; height: 54px;
    background: var(--accent);
    color: #fff;
    font-size: 32px;
    font-weight: 900;
    border: 2px solid var(--border);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    cursor: grab;
    position: absolute;
    top: 12px; left: calc(50% - 27px);
    z-index: 10;
    user-select: none;
    touch-action: none;
  }
  .shadows-row {
    position: absolute;
    bottom: 14px;
    left: 0; right: 0;
    display: flex;
    justify-content: space-around;
  }
  .shadow-slot {
    width: 60px; height: 60px;
    border: 2px dashed #94a3b8;
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-size: 32px;
    font-weight: 900;
    color: rgba(30, 41, 59, 0.22);
    background: #e2e8f0;
    user-select: none;
  }

  /* Босс 30 уровень - Круг */
  #bossCanvas {
    background: #0f172a;
    border: 2px solid var(--border);
    border-radius: 6px;
    cursor: crosshair;
    touch-action: none;
    display: block;
    margin: 0 auto;
  }
  .ai-meter {
    margin-top: 8px;
    background: #1e293b;
    color: #38bdf8;
    font-family: monospace;
    padding: 8px 10px;
    border-radius: 5px;
    font-size: 13px;
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .status-msg {
    margin-top: 8px;
    font-size: 13px;
    font-weight: 700;
    min-height: 18px;
    text-align: center;
  }

  /* Экран победы */
  .win-box {
    text-align: center;
    padding: 10px 4px;
  }
  .win-title {
    font-size: 22px;
    font-weight: 900;
    color: var(--ok);
    margin-bottom: 8px;
  }
  .qr-wrap {
    margin: 14px auto;
    padding: 10px;
    background: #fff;
    border: 2px solid var(--border);
    display: inline-block;
    border-radius: 8px;
  }
  .hidden { display: none !important; }
</style>
</head>
<body>

<div class="scroll-world">
  <div class="beta-bar" id="betaText">
    ⚠️ <b>BETA v0.4 (сырая версия):</b> автор делал сайт ночью на коленке и вообще не проверял его на баги. Удачи!
  </div>

  <div class="app-box">
    <div class="header">
      <div class="logo">Website<span>.Fun</span></div>
      <div style="display:flex; gap:6px;">
        <button class="icon-btn" id="btnHome" title="В меню">🏠</button>
        <button class="icon-btn" id="btnSettings">⚙️ <span data-i18n="settings">Настройки</span></button>
      </div>
    </div>

    <!-- Настройки -->
    <div class="settings-panel hidden" id="settingsPanel">
      <div class="settings-row">
        <span data-i18n="langLabel">Язык интерфейса:</span>
        <select id="langSelect">
          <option value="ru">Русский</option>
          <option value="en">English</option>
        </select>
      </div>
Используйте код с осторожностью.
Звуковые эффекты:



Громкость:


I am not a robot
30 испытаний + ИИ Босс



Единый тест на человечность

30 случайных и странных проверок подряд. Дойди до 30-го уровня и докажи ИИ, что ты не нейросеть.

Начать проверку (30 уровней)
Уровень 1 / 30
CAPTCHA

Подтвердите, что вы не робот


Подтвердить
Поздравляю, вы 100% человек!

Вы прошли все 30 кругов капчи и победили ИИ-анализатор кругов. Ваш секретный сертификат по ссылке в QR-коде ниже:





youtu.be



Наведи камеру телефона, чтобы забрать награду
Пройти заново


(function() {
// Локализация
const i18n = {
ru: {
settings: "Настройки",
langLabel: "Язык интерфейса:",
soundLabel: "Звуковые эффекты:",
volLabel: "Громкость:",
menuTitle: "Единый тест на человечность",
menuDesc: "30 случайных и странных проверок подряд. Дойди до 30-го уровня и докажи ИИ, что ты не нейросеть.",
startBtn: "Начать проверку (30 уровней)",
verifyBtn: "Подтвердить",
winTitle: "Поздравляю, вы 100% человек!",
winSub: "Вы прошли все 30 кругов капчи и победили ИИ-анализатор кругов. Ваш секретный приз в QR-коде:",
restartBtn: "Пройти заново",
lvl: "Уровень"
},
en: {
settings: "Settings",
langLabel: "Language:",
soundLabel: "Sound effects:",
volLabel: "Volume:",
menuTitle: "Unified Humanity Test",
menuDesc: "30 random & weird checks in a row. Reach level 30 and prove to the AI that you are human.",
startBtn: "Start Verification (30 Levels)",
verifyBtn: "Verify",
winTitle: "Congratulations, you are 100% human!",
winSub: "You beat all 30 captchas and the AI Circle Boss. Scan the QR code for your secret certificate:",
restartBtn: "Play Again",
lvl: "Level"
}
};
let lang = 'ru';
let soundOn = true;
let volume = 0.5;
let currentLevel = 1;
const maxLevels = 30;
// Звуковой синтезатор Web Audio API
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
function playBeep(freq, type = 'sine', dur = 0.12) {
if (!soundOn) return;
if (audioCtx.state === 'suspended') audioCtx.resume();
const osc = audioCtx.createOscillator();
const gain = audioCtx.createGain();
osc.type = type;
osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
gain.gain.setValueAtTime(volume * 0.25, audioCtx.currentTime);
gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
osc.connect(gain);
gain.connect(audioCtx.destination);
osc.start();
osc.stop(audioCtx.currentTime + dur);
}
// Элементы UI
const menuView = document.getElementById('menuView');
const gameView = document.getElementById('gameView');
const winView = document.getElementById('winView');
const settingsPanel = document.getElementById('settingsPanel');
const arena = document.getElementById('arena');
const taskTitle = document.getElementById('taskTitle');
const levelCounter = document.getElementById('levelCounter');
const levelTag = document.getElementById('levelTag');
const statusMsg = document.getElementById('statusMsg');
const btnVerify = document.getElementById('btnVerify');
document.getElementById('btnSettings').onclick = () => {
playBeep(520, 'triangle', 0.08);
settingsPanel.classList.toggle('hidden');
};
document.getElementById('langSelect').onchange = (e) => {
lang = e.target.value;
applyLang();
};
document.getElementById('soundToggle').onchange = (e) => soundOn = e.target.checked;
document.getElementById('volRange').oninput = (e) => volume = parseFloat(e.target.value);
document.getElementById('btnHome').onclick = () => {
playBeep(400, 'sine', 0.08);
gameView.classList.add('hidden');
winView.classList.add('hidden');
menuView.classList.remove('hidden');
};
document.getElementById('btnStart').onclick = () => {
playBeep(660, 'sine', 0.15);
currentLevel = 1;
menuView.classList.add('hidden');
winView.classList.add('hidden');
gameView.classList.remove('hidden');
loadLevel(currentLevel);
};
document.getElementById('btnRestart').onclick = () => {
currentLevel = 1;
winView.classList.add('hidden');
gameView.classList.remove('hidden');
loadLevel(currentLevel);
};
function applyLang() {
document.querySelectorAll('[data-i18n]').forEach(el => {
const key = el.getAttribute('data-i18n');
if (i18n[lang][key]) el.textContent = i18n[lang][key];
});
if (!gameView.classList.contains('hidden')) {
levelCounter.textContent = ${i18n[lang].lvl} ${currentLevel} / ${maxLevels};
}
}
function nextLevel() {
playBeep(880, 'sine', 0.15);
statusMsg.style.color = 'var(--ok)';
statusMsg.textContent = lang === 'ru' ? '✔ Проверка пройдена!' : '✔ Passed!';
btnVerify.classList.add('hidden');
setTimeout(() => {
currentLevel++;
if (currentLevel > maxLevels) {
gameView.classList.add('hidden');
winView.classList.remove('hidden');
playBeep(1046, 'triangle', 0.3);
} else {
loadLevel(currentLevel);
}
}, 550);
}
function failLevel(msg) {
playBeep(180, 'sawtooth', 0.2);
statusMsg.style.color = 'var(--bad)';
statusMsg.textContent = msg || (lang === 'ru' ? '✖ Неверно, попробуй ещё раз' : '✖ Wrong, try again');
}
// Генератор уровней 1..30
function loadLevel(lvl) {
arena.innerHTML = '';
statusMsg.textContent = '';
btnVerify.classList.add('hidden');
btnVerify.onclick = null;
levelCounter.textContent = ${i18n[lang].lvl} ${lvl} / ${maxLevels};
// Уровень 30 — ФИНАЛЬНЫЙ БОСС (Круг 90%+)
if (lvl === 30) {
renderBossCircle();
return;
}
// Распределение типов капч по уровням
const modes = ['checkbox', 'escapeCheckbox', 'grid', 'movingText', 'manyButtons', 'shadowDrag', 'illusion'];
let mode;
if (lvl === 1) mode = 'checkbox';
else if (lvl === 5 || lvl === 14 || lvl === 23) mode = 'escapeCheckbox';
else if (lvl === 6 || lvl === 15 || lvl === 24) mode = 'movingText';
else if (lvl === 7 || lvl === 16 || lvl === 25) mode = 'manyButtons';
else if (lvl === 8 || lvl === 17 || lvl === 26) mode = 'shadowDrag';
else if (lvl === 9 || lvl === 19 || lvl === 28) mode = 'illusion';
else mode = modes[(lvl * 3) % (modes.length - 1)];
if (mode === 'checkbox') renderSimpleCheckbox();
else if (mode === 'escapeCheckbox') renderEscapeCheckbox(lvl);
else if (mode === 'grid') renderGridCaptcha(lvl);
else if (mode === 'movingText') renderMovingText(lvl);
else if (mode === 'manyButtons') renderManyButtons();
else if (mode === 'shadowDrag') renderShadowDrag();
else if (mode === 'illusion') renderIllusionCaptcha(lvl);
}
// 1. Обычная галочка
function renderSimpleCheckbox() {
levelTag.textContent = 'reCAPTCHA';
taskTitle.textContent = lang === 'ru' ? 'Поставьте галочку, что вы не робот' : 'Check the box to prove you are not a robot';
const box = document.createElement('div');
box.className = 'recaptcha-box';
box.innerHTML = <div class="rc-left"> <div class="rc-check" id="chk"></div> <span style="font-size:14px;">I'm not a robot</span> </div> <div class="rc-brand">🛡️<br>FunCAPTCHA</div>;
arena.appendChild(box);
box.querySelector('#chk').onclick = function() {
this.textContent = '✓';
nextLevel();
};
}
// 2. Убегающая галочка (строго в границах контейнера arena)
function renderEscapeCheckbox(lvl) {
levelTag.textContent = 'TROLL-CAPTCHA';
taskTitle.textContent = lang === 'ru' ? 'Поймайте и нажмите кнопку «Я не робот»' : 'Catch and click "I am not a robot"';
let dodges = 0;
const maxDodges = 3 + (lvl % 3);
const btn = document.createElement('button');
btn.className = 'icon-btn';
btn.style.position = 'absolute';
btn.style.padding = '10px 14px';
btn.style.background = '#fff';
btn.style.transition = 'left 0.14s ease, top 0.14s ease';
btn.textContent = '⬜ Я не робот';
arena.appendChild(btn);
function moveInsideBounds() {
const pad = 10;
const maxX = Math.max(pad, arena.clientWidth - btn.offsetWidth - pad);
const maxY = Math.max(pad, arena.clientHeight - btn.offsetHeight - pad);
const rx = pad + Math.random() * (maxX - pad);
const ry = pad + Math.random() * (maxY - pad);
btn.style.left = rx + 'px';
btn.style.top = ry + 'px';
}
// Начальная позиция по центру
setTimeout(() => {
btn.style.left = ((arena.clientWidth - btn.offsetWidth) / 2) + 'px';
btn.style.top = ((arena.clientHeight - btn.offsetHeight) / 2) + 'px';
}, 10);
btn.onmouseenter = () => {
if (dodges < maxDodges) {
dodges++;
playBeep(350 + dodges * 50, 'sine', 0.06);
moveInsideBounds();
}
};
btn.onclick = () => {
if (dodges < maxDodges) {
dodges++;
moveInsideBounds();
} else {
btn.textContent = '✅ Я не робот';
nextLevel();
}
};
}
// 3. Сетка 3x3 (выбор картинок)
function renderGridCaptcha(lvl) {
levelTag.textContent = 'IMAGE-GRID';
const sets = [
{ nameRu: 'светофоры', nameEn: 'traffic lights', target: '🚦', decoys: ['🚗', '🌳', '🏠', '🚲', '🛑', '🚌'] },
{ nameRu: 'котов', nameEn: 'cats', target: '🐱', decoys: ['🐶', '🦊', '🐻', '🐼', '🐸', '🐵'] },
{ nameRu: 'призраков', nameEn: 'ghosts', target: '👻', decoys: ['💀', '🎃', '🤖', '👽', '🤡', '👾'] },
{ nameRu: 'пиццу', nameEn: 'pizza slices', target: '🍕', decoys: ['🍔', '🌭', '🍟', '🌮', '🍩', '🍎'] }
];
const pack = sets[lvl % sets.length];
taskTitle.textContent = lang === 'ru'
? Выберите все квадраты, где есть: ${pack.nameRu}
: Select all squares containing: ${pack.nameEn};
const grid = document.createElement('div');
grid.className = 'grid-3x3';
const items = [];
const targetCount = 3 + (lvl % 2);
for (let i = 0; i < 9; i++) {
if (i < targetCount) items.push({ icon: pack.target, isTarget: true });
else items.push({ icon: pack.decoys[Math.floor(Math.random() * pack.decoys.length)], isTarget: false });
}
items.sort(() => Math.random() - 0.5);
const selected = new Set();
items.forEach((item, idx) => {
const tile = document.createElement('div');
tile.className = 'tile';
tile.textContent = item.icon;
tile.onclick = () => {
playBeep(600, 'sine', 0.05);
if (selected.has(idx)) {
selected.delete(idx);
tile.classList.remove('selected');
} else {
selected.add(idx);
tile.classList.add('selected');
}
};
grid.appendChild(tile);
});
arena.appendChild(grid);
btnVerify.classList.remove('hidden');
btnVerify.onclick = () => {
let ok = true;
items.forEach((item, idx) => {
if (item.isTarget !== selected.has(idx)) ok = false;
});
if (ok) nextLevel();
else failLevel();
};
}
// 4. Двигающиеся и крутящиеся буквы/цифры
function renderMovingText(lvl) {
levelTag.textContent = 'DYNAMIC-TEXT';
taskTitle.textContent = lang === 'ru'
? 'Введите крутящиеся и прыгающие символы (регистр не важен)'
: 'Type the spinning & moving characters';
const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
let code = '';
for (let i = 0; i < 5; i++) code += chars[Math.floor(Math.random() * chars.length)];
const box = document.createElement('div');
box.className = 'captcha-canvas-box';
code.split('').forEach((ch, idx) => {
const span = document.createElement('span');
span.className = 'anim-char';
span.textContent = ch;
span.style.color = ['#1d4ed8', '#b91c1c', '#047857', '#7e22ce', '#b45309'][idx % 5];
const animName = idx % 2 === 0 ? 'spinChar' : 'wobbleChar';
const speed = (1.6 + (idx % 3) * 0.4).toFixed(1);
span.style.animation = ${animName} ${speed}s infinite ease-in-out;
box.appendChild(span);
});
arena.appendChild(box);
const input = document.createElement('input');
input.className = 'text-input';
input.placeholder = lang === 'ru' ? 'Введите 5 символов...' : 'Enter 5 characters...';
input.maxLength = 6;
arena.appendChild(input);
btnVerify.classList.remove('hidden');
btnVerify.onclick = () => {
if (input.value.trim().toUpperCase() === code) nextLevel();
else failLevel();
};
}
// 5. Много кнопок «Я робот», найти одну «Я не робот»
function renderManyButtons() {
levelTag.textContent = 'DECOY-BUTTONS';
taskTitle.textContent = lang === 'ru'
? 'Найдите среди обманок настоящую кнопку «Я не робот»'
: 'Find the real "I am not a robot" button among decoys';
const decoys = [
'Я робот', 'Я не бобр', 'Я не робат', 'Я киборг',
'Я человек?', 'Не нажимай', 'Я робoт (eng)', 'Я не рот',
'Я бот 100%', 'Почти не робот', 'Я точно бот'
];
const list = [];
for (let i = 0; i < 11; i++) list.push({ text: decoys[i], real: false });
list.push({ text: 'Я не робот', real: true });
list.sort(() => Math.random() - 0.5);
const grid = document.createElement('div');
grid.className = 'many-btns-grid';
list.forEach(item => {
const b = document.createElement('button');
b.className = 'decoy-btn';
b.textContent = item.text;
b.onclick = () => {
if (item.real) nextLevel();
else failLevel(lang === 'ru' ? Попался! Ты нажал «${item.text}» : Trapped! You clicked "${item.text}");
};
grid.appendChild(b);
});
arena.appendChild(grid);
}
// 6. Перетащи букву на её настоящую тень (1 верная + 2 ложные)
function renderShadowDrag() {
levelTag.textContent = 'SHADOW-MATCH';
taskTitle.textContent = lang === 'ru'
? 'Перетащите букву на её точную тень (осторожно, две тени ложные!)'
: 'Drag the letter onto its exact matching shadow';
const pairs = [
{ letter: 'R', good: { ch: 'R', rot: 0, scaleX: 1 }, bad1: { ch: 'R', rot: 0, scaleX: -1 }, bad2: { ch: 'P', rot: 0, scaleX: 1 } },
{ letter: 'E', good: { ch: 'E', rot: 0, scaleX: 1 }, bad1: { ch: 'E', rot: 180, scaleX: 1 }, bad2: { ch: 'F', rot: 0, scaleX: 1 } },
{ letter: 'G', good: { ch: 'G', rot: 0, scaleX: 1 }, bad1: { ch: 'C', rot: 0, scaleX: 1 }, bad2: { ch: 'G', rot: 0, scaleX: -1 } },
{ letter: 'N', good: { ch: 'N', rot: 0, scaleX: 1 }, bad1: { ch: 'И', rot: 0, scaleX: 1 }, bad2: { ch: 'Z', rot: 0, scaleX: 1 } }
];
const p = pairs[Math.floor(Math.random() * pairs.length)];
const slotsData = [
{ ...p.good, isCorrect: true },
{ ...p.bad1, isCorrect: false },
{ ...p.bad2, isCorrect: false }
].sort(() => Math.random() - 0.5);
const wrap = document.createElement('div');
wrap.className = 'shadow-arena';
const dragEl = document.createElement('div');
dragEl.className = 'drag-letter';
dragEl.textContent = p.letter;
wrap.appendChild(dragEl);
const row = document.createElement('div');
row.className = 'shadows-row';
const slotEls = [];
slotsData.forEach(s => {
const slot = document.createElement('div');
slot.className = 'shadow-slot';
const inner = document.createElement('span');
inner.textContent = s.ch;
inner.style.transform = rotate(${s.rot}deg) scaleX(${s.scaleX});
slot.appendChild(inner);
row.appendChild(slot);
slotEls.push({ el: slot, isCorrect: s.isCorrect });
});
wrap.appendChild(row);
arena.appendChild(wrap);
// Drag логика (мышь + тач)
let dragging = false, offsetX = 0, offsetY = 0;
const startX = (arena.clientWidth - 54) / 2;
const startY = 12;
dragEl.style.left = startX + 'px';
dragEl.style.top = startY + 'px';
dragEl.onpointerdown = (e) => {
dragging = true;
dragEl.setPointerCapture(e.pointerId);
const rect = dragEl.getBoundingClientRect();
offsetX = e.clientX - rect.left;
offsetY = e.clientY - rect.top;
};
dragEl.onpointermove = (e) => {
if (!dragging) return;
const parentRect = wrap.getBoundingClientRect();
let nx = e.clientX - parentRect.left - offsetX;
let ny = e.clientY - parentRect.top - offsetY;
nx = Math.max(0, Math.min(wrap.clientWidth - 54, nx));
ny = Math.max(0, Math.min(wrap.clientHeight - 54, ny));
dragEl.style.left = nx + 'px';
dragEl.style.top = ny + 'px';
};
dragEl.onpointerup = () => {
if (!dragging) return;
dragging = false;
const dRect = dragEl.getBoundingClientRect();
const dCenter = { x: dRect.left + dRect.width / 2, y: dRect.top + dRect.height / 2 };
let hit = null;
slotEls.forEach(s => {
const sRect = s.el.getBoundingClientRect();
if (dCenter.x >= sRect.left && dCenter.x <= sRect.right && dCenter.y >= sRect.top && dCenter.y <= sRect.bottom) {
hit = s;
}
});
if (hit) {
if (hit.isCorrect) nextLevel();
else {
failLevel(lang === 'ru' ? 'Это кривая тень-обманка!' : 'Wrong shadow decoy!');
dragEl.style.left = startX + 'px';
dragEl.style.top = startY + 'px';
}
}
};
}
// 7. Оптическая иллюзия
function renderIllusionCaptcha(lvl) {
levelTag.textContent = 'OPTICAL-ILLUSION';
taskTitle.textContent = lang === 'ru'
? 'Оптическая иллюзия: какой центральный круг больше?'
: 'Optical illusion: which center circle is larger?';
const wrap = document.createElement('div');
wrap.style.display = 'flex';
wrap.style.gap = '20px';
wrap.style.alignItems = 'center';
wrap.style.marginBottom = '10px';
// Иллюзия Эббингауза (оба центральных круга одинакового размера!)
wrap.innerHTML = <svg width="120" height="120" viewBox="0 0 120 120"> <circle cx="60" cy="60" r="14" fill="#f97316"/> <circle cx="60" cy="22" r="16" fill="#64748b"/> <circle cx="60" cy="98" r="16" fill="#64748b"/> <circle cx="22" cy="60" r="16" fill="#64748b"/> <circle cx="98" cy="60" r="16" fill="#64748b"/> </svg> <svg width="120" height="120" viewBox="0 0 120 120"> <circle cx="60" cy="60" r="14" fill="#f97316"/> <circle cx="60" cy="36" r="5" fill="#64748b"/> <circle cx="60" cy="84" r="5" fill="#64748b"/> <circle cx="36" cy="60" r="5" fill="#64748b"/> <circle cx="84" cy="60" r="5" fill="#64748b"/> <circle cx="43" cy="43" r="5" fill="#64748b"/> <circle cx="77" cy="77" r="5" fill="#64748b"/> <circle cx="77" cy="43" r="5" fill="#64748b"/> <circle cx="43" cy="77" r="5" fill="#64748b"/> </svg>;
arena.appendChild(wrap);
const btnRow = document.createElement('div');
btnRow.style.display = 'flex';
btnRow.style.gap = '6px';
const opts = [
{ label: lang === 'ru' ? 'Левый' : 'Left', ok: false },
{ label: lang === 'ru' ? 'Они одинаковые' : 'Equal', ok: true },
{ label: lang === 'ru' ? 'Правый' : 'Right', ok: false }
];
opts.forEach(o => {
const b = document.createElement('button');
b.className = 'icon-btn';
b.textContent = o.label;
b.onclick = () => o.ok ? nextLevel() : failLevel(lang === 'ru' ? 'Глаза тебя обманули!' : 'Your eyes tricked you!');
btnRow.appendChild(b);
});
arena.appendChild(btnRow);
}
// 8. ФИНАЛЬНЫЙ БОСС (Уровень 30) — ИИ-анализатор круга >= 90%
function renderBossCircle() {
levelTag.textContent = '👑 BOSS LEVEL 30';
taskTitle.textContent = lang === 'ru'
? 'БОСС: Нарисуйте круг одним движением. ИИ требует точность минимум 90%!'
: 'BOSS: Draw a circle in one stroke. AI requires at least 90% accuracy!';
const canvas = document.createElement('canvas');
canvas.id = 'bossCanvas';
canvas.width = 260;
canvas.height = 220;
arena.appendChild(canvas);
const meter = document.createElement('div');
meter.className = 'ai-meter';
meter.innerHTML = <span>🤖 AI VISION: <b id="aiState">Ожидание контура...</b></span> <span id="aiScore" style="font-size:16px; font-weight:900; color:#fbbf24;">0.0%</span>;
arena.appendChild(meter);
const ctx = canvas.getContext('2d');
const aiState = meter.querySelector('#aiState');
const aiScore = meter.querySelector('#aiScore');
let drawing = false;
let points = [];
function evaluateCircle(pts) {
if (pts.length < 25) return 0;
// Центр масс
let sumX = 0, sumY = 0;
pts.forEach(p => { sumX += p.x; sumY += p.y; });
const cx = sumX / pts.length;
const cy = sumY / pts.length;
// Радиусы
const radii = pts.map(p => Math.hypot(p.x - cx, p.y - cy));
const meanR = radii.reduce((a, b) => a + b, 0) / radii.length;
if (meanR < 28) return 15; // Слишком маленький кружок
// Отклонение от среднего радиуса
const variance = radii.reduce((acc, r) => acc + Math.abs(r - meanR), 0) / radii.length;
const roundness = Math.max(0, 1 - (variance / meanR) * 1.65);
// Замкнутость начала и конца
const gap = Math.hypot(pts[0].x - pts[pts.length - 1].x, pts[0].y - pts[pts.length - 1].y);
const closure = Math.max(0, 1 - (gap / (meanR * 1.5)));
// Проверка угла охвата (чтобы не засчитало просто дугу)
let totalAngle = 0;
for (let i = 1; i < pts.length; i++) {
const a1 = Math.atan2(pts[i - 1].y - cy, pts[i - 1].x - cx);
const a2 = Math.atan2(pts[i].y - cy, pts[i].x - cx);
let diff = a2 - a1;
while (diff > Math.PI) diff -= 2 * Math.PI;
while (diff < -Math.PI) diff += 2 * Math.PI;
totalAngle += diff;
}
const coverage = Math.min(1, Math.abs(totalAngle) / (2 * Math.PI * 0.92));
const score = (roundness * 0.65 + closure * 0.2 + coverage * 0.15) * 100;
return Math.min(99.9, Math.max(0, score));
}
function drawGuide(cx, cy, r) {
ctx.save();
ctx.strokeStyle = 'rgba(56, 189, 248, 0.35)';
ctx.setLineDash([5, 5]);
ctx.lineWidth = 2;
ctx.beginPath();
ctx.arc(cx, cy, r, 0, Math.PI * 2);
ctx.stroke();
ctx.restore();
}
canvas.onpointerdown = (e) => {
drawing = true;
points = [];
statusMsg.textContent = '';
ctx.clearRect(0, 0, canvas.width, canvas.height);
const rect = canvas.getBoundingClientRect();
points.push({ x: e.clientX - rect.left, y: e.clientY - rect.top });
aiState.textContent = lang === 'ru' ? 'Сканирование...' : 'Scanning...';
};
canvas.onpointermove = (e) => {
if (!drawing) return;
const rect = canvas.getBoundingClientRect();
const p = { x: e.clientX - rect.left, y: e.clientY - rect.top };
const prev = points[points.length - 1];
points.push(p);
ctx.strokeStyle = '#38bdf8';
ctx.lineWidth = 4;
ctx.lineCap = 'round';
ctx.beginPath();
ctx.moveTo(prev.x, prev.y);
ctx.lineTo(p.x, p.y);
ctx.stroke();
const liveScore = evaluateCircle(points);
aiScore.textContent = liveScore.toFixed(1) + '%';
};
canvas.onpointerup = () => {
if (!drawing) return;
drawing = false;
const finalScore = evaluateCircle(points);
aiScore.textContent = finalScore.toFixed(1) + '%';
if (points.length > 10) {
const cx = points.reduce((s, p) => s + p.x, 0) / points.length;
const cy = points.reduce((s, p) => s + p.y, 0) / points.length;
const r = points.reduce((s, p) => s + Math.hypot(p.x - cx, p.y - cy), 0) / points.length;
drawGuide(cx, cy, r);
}
if (finalScore >= 90) {
aiState.textContent = 'ЧЕЛОВЕК ПОДТВЕРЖДЁН';
aiScore.style.color = '#4ade80';
nextLevel();
} else {
aiState.textContent = 'ОТКЛОНЕНО (<90%)';
aiScore.style.color = '#f87171';
failLevel(
lang === 'ru'
? Точность ${finalScore.toFixed(1)}%. Нужно минимум 90.0%! Попробуй ещё раз.
: Accuracy ${finalScore.toFixed(1)}%. Need at least 90.0%! Try again.
);
}
};
}
})();
