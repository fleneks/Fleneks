<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fleneks</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0a0a12;color:#fff;font-family:Arial,sans-serif;padding:20px 20px 100px;overflow-x:hidden}
header{display:flex;justify-content:space-between;align-items:center}
h1{color:#b388ff;font-size:28px;margin:0;letter-spacing:2px;text-shadow:0 0 18px #9c70ff;animation:logoPulse 3s ease-in-out infinite}
@keyframes logoPulse{0%,100%{text-shadow:0 0 18px #9c70ff}50%{text-shadow:0 0 32px #b388ff,0 0 60px #6a3cff}}
.balances{display:flex;gap:10px;margin:18px 0}
.balance{flex:1;background:#16162a;padding:14px;border-radius:16px;border:1px solid #9c70ff33;transition:transform .2s}
.balance strong{display:block;font-size:24px;color:#b388ff;text-shadow:0 0 12px #9c70ff88;margin-top:4px}
.balance.stars strong{color:#ffd54f;text-shadow:0 0 12px #ffd54f88}
.balance.pulse{transform:scale(1.05)}
.panel{background:#16162a;padding:18px;border-radius:18px;margin:18px 0;border:1px solid #9c70ff33}
h2{font-size:20px;margin:0 0 12px}
h3{font-size:16px;margin:16px 0 8px;color:#b388ff}
.small{color:#888;font-size:13px}
.msg{color:#ffc107;font-size:14px;margin-top:10px;min-height:20px}
button{border:0;border-radius:12px;padding:12px;background:linear-gradient(135deg,#6a3cff,#9c70ff);color:#fff;font-size:15px;font-weight:bold;cursor:pointer;transition:transform .1s;box-shadow:0 0 14px #8054dc66}
button:active{transform:scale(.97)}
button:disabled{opacity:.5;cursor:not-allowed}
button.star-btn{background:linear-gradient(135deg,#b8860b,#ffd54f);color:#1a1a1a;box-shadow:0 0 14px #ffd54f66}
nav{display:flex;gap:4px;position:fixed;left:0;right:0;bottom:0;padding:10px 10px;background:#0a0a12;border-top:1px solid #9c70ff22;z-index:10}
nav button{flex:1;font-size:11px;padding:10px 2px}
.page{display:none}
.page.active{display:block;animation:fadeIn .25s ease}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
.games{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.game-card{position:relative;aspect-ratio:1;border-radius:20px;border:2px solid #ffffff22;cursor:pointer;overflow:hidden;transition:transform .15s,box-shadow .15s,border-color .15s;animation:pop .35s ease both;background:#08080f}
.game-card:hover{border-color:#b388ff;box-shadow:0 0 28px var(--glow,#9c70ff);transform:translateY(-2px)}
.game-card:active{transform:scale(.96)}
@keyframes pop{from{opacity:0;transform:translateY(12px) scale(.96)}to{opacity:1;transform:none}}
.game-card svg{width:100%;height:100%;display:block}
.game-badge{position:absolute;top:10px;left:10px;background:#000000cc;padding:4px 8px;border-radius:8px;font-size:11px;font-weight:bold;z-index:3;color:#fff;border:1px solid var(--glow,#9c70ff);text-shadow:0 0 8px var(--glow,#9c70ff)}
.game-title{position:absolute;left:0;right:0;bottom:0;padding:30px 10px 10px;font-weight:900;font-size:16px;text-align:center;color:#fff;text-shadow:0 0 12px var(--glow,#9c70ff),0 2px 4px #000;background:linear-gradient(transparent,#000000f0);z-index:3;letter-spacing:.5px}
.case-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px}
.case-card{background:#1d1d33;border-radius:14px;padding:12px;border:1px solid #9c70ff33;transition:transform .12s,border-color .12s}
.case-card:hover{border-color:#b388ff;transform:translateY(-2px)}
.case-emoji{font-size:34px;text-align:center;margin-bottom:6px}
.case-name{font-weight:bold;font-size:14px;text-align:center}
.case-price{font-size:13px;text-align:center;color:#ffd54f;margin:4px 0 8px}
.case-card button{width:100%;padding:9px;font-size:13px}
.case-roulette{position:relative;overflow:hidden;height:90px;border-radius:14px;background:#121220;border:1px solid #9c70ff33;margin:14px 0}
.case-strip{display:flex;gap:8px;height:100%;align-items:center;transition:transform 3s cubic-bezier(.2,.8,.2,1);padding-left:45%}
.case-item{min-width:70px;height:70px;border-radius:12px;background:#22223a;display:flex;align-items:center;justify-content:center;font-size:28px;flex-shrink:0}
.case-item.win{background:#1f6b3a;box-shadow:0 0 0 2px #4caf50,0 0 14px #4caf50}
.case-pointer{position:absolute;left:50%;top:0;bottom:0;width:2px;background:#b388ff;box-shadow:0 0 10px #b388ff;transform:translateX(-50%)}
.exchange-row{display:flex;gap:8px;align-items:center;margin:8px 0}
.exchange-row input{flex:1;padding:11px;border-radius:10px;border:0;background:#22223a;color:#fff;font-size:15px}
.exchange-row span{font-size:13px;color:#aaa;white-space:nowrap}
.mines-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin:14px 0}
.cell{aspect-ratio:1;border-radius:10px;background:#22223a;display:flex;align-items:center;justify-content:center;font-size:22px;cursor:pointer;user-select:none;border:1px solid #9c70ff33;transition:background .2s,transform .1s}
.cell:active{transform:scale(.94)}
.cell.safe{background:#1f6b3a;box-shadow:0 0 10px #4caf50}
.cell.mine{background:#a52e42;box-shadow:0 0 10px #ff5252}
.cell.disabled{cursor:default;opacity:.85}
.row{display:flex;gap:10px;align-items:center;margin:10px 0}
.row input,.row select{flex:1;padding:11px;border-radius:10px;border:0;background:#22223a;color:#fff;font-size:15px}
.confetti{position:fixed;inset:0;pointer-events:none;z-index:100;overflow:hidden}
.confetti-piece{position:absolute;width:8px;height:14px;opacity:.9;animation:fall 1.4s linear forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(720deg);opacity:0}}
.coming{text-align:center;padding:30px 10px}
.coming-emoji{font-size:70px;margin-bottom:10px}
.inv-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px}
.inv-card{background:#1d1d33;border-radius:14px;padding:12px;border:2px solid #9c70ff33;text-align:center;position:relative;transition:transform .12s}
.inv-card:hover{transform:translateY(-2px)}
.inv-card.common{border-color:#9e9e9e55}
.inv-card.uncommon{border-color:#4caf5088}
.inv-card.rare{border-color:#29b6f688}
.inv-card.epic{border-color:#b388ff}
.inv-card.legendary{border-color:#ffd54f;box-shadow:0 0 18px #ffd54f66}
.inv-emoji{font-size:40px}
.inv-name{font-weight:bold;font-size:13px;margin:4px 0}
.inv-rarity{font-size:10px;text-transform:uppercase;letter-spacing:1px;font-weight:bold}
.inv-card.common .inv-rarity{color:#9e9e9e}
.inv-card.uncommon .inv-rarity{color:#4caf50}
.inv-card.rare .inv-rarity{color:#29b6f6}
.inv-card.epic .inv-rarity{color:#b388ff}
.inv-card.legendary .inv-rarity{color:#ffd54f}
.inv-value{font-size:12px;color:#ffd54f;margin:4px 0}
.inv-card button{width:100%;padding:7px;font-size:12px;margin-top:4px}
.inv-card button.withdraw{background:linear-gradient(135deg,#b8860b,#ffd54f);color:#1a1a1a}
.inv-empty{text-align:center;padding:30px;color:#888}
.drop-toast{position:fixed;left:50%;top:20%;transform:translate(-50%,-20px);background:#16162a;border:2px solid #b388ff;border-radius:18px;padding:20px 28px;z-index:200;text-align:center;box-shadow:0 0 40px #9c70ff;opacity:0;animation:dropIn .5s ease forwards}
@keyframes dropIn{to{opacity:1;transform:translate(-50%,0)}}
.drop-toast .de{font-size:56px;margin-bottom:6px}
.drop-toast .dn{font-weight:bold;font-size:16px}
.drop-toast .dr{font-size:11px;text-transform:uppercase;letter-spacing:1px;margin-top:4px}
.withdraw-list{margin-top:10px}
.withdraw-item{background:#1d1d33;border-radius:12px;padding:10px;margin-bottom:8px;font-size:13px;border:1px solid #9c70ff22}
.withdraw-item.pending{border-color:#ffc10766}
.withdraw-item.done{border-color:#4caf5066}
.bg-fx{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none}
.bg-fx span{position:absolute;border-radius:50%;filter:blur(40px);opacity:.35;animation:float 18s ease-in-out infinite}
.bg-fx span:nth-child(1){width:260px;height:260px;background:#6a3cff;top:-60px;left:-60px}
.bg-fx span:nth-child(2){width:200px;height:200px;background:#29b6f6;bottom:-40px;right:-40px;animation-delay:-6s}
.bg-fx span:nth-child(3){width:180px;height:180px;background:#ff3b6b;top:40%;right:-60px;animation-delay:-12s}
@keyframes float{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(30px,-20px) scale(1.15)}}
.bear{position:fixed;right:14px;bottom:86px;width:70px;height:70px;z-index:9;cursor:pointer;filter:drop-shadow(0 0 14px #9c70ff);animation:bearBreath 3s ease-in-out infinite}
.bear svg{width:100%;height:100%}
.bear.happy{animation:bearJump .6s ease}
.bear.sad{animation:bearShake .5s ease;filter:drop-shadow(0 0 14px #ff3b5c)}
@keyframes bearBreath{0%,100%{transform:scale(1)}50%{transform:scale(1.06)}}
@keyframes bearJump{0%,100%{transform:translateY(0)}40%{transform:translateY(-18px) scale(1.1)}}
@keyframes bearShake{0%,100%{transform:translateX(0)}25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}
.bear-link{display:inline-flex;align-items:center;gap:6px;background:#16162a;border:1px solid #9c70ff55;border-radius:10px;padding:6px 10px;color:#b388ff;text-decoration:none;font-weight:bold;font-size:13px}
.bear-link:active{transform:scale(.96)}
.task-card{background:#1d1d33;border-radius:14px;padding:14px;margin-bottom:10px;border:1px solid #9c70ff33;display:flex;justify-content:space-between;align-items:center;gap:10px}
.task-card.done{border-color:#4caf5066;opacity:.75}
.task-info{flex:1}
.task-title{font-weight:bold;font-size:15px}
.task-desc{font-size:12px;color:#aaa;margin-top:4px}
.task-reward{color:#ffd54f;font-weight:bold;font-size:13px;white-space:nowrap;text-align:right;margin-bottom:6px}
.task-card button{padding:9px 12px;font-size:13px}
.task-card button.done{background:#4caf50;opacity:.7}
</style>
</head>
<body>
<div class="bg-fx"><span></span><span></span><span></span></div>
<header>
  <h1>FLENEKS</h1>
  <a class="bear-link" href="https://t.me/fleneksbear" target="_blank">🐻 FleneksBear</a>
</header>
<div class="balances">
  <div class="balance" id="fpBox"><div class="small">FP БАЛАНС</div><strong id="points">0 FP</strong></div>
  <div class="balance stars" id="starBox"><div class="small">ЗВЁЗДЫ</div><strong id="stars">0 ⭐</strong></div>
</div>
<section id="home" class="page active">
  <h2>Выбирай игру</h2>
  <div class="games" id="gamesGrid"></div>
</section>
<section id="cases" class="page">
  <h2>🎁 Кейсы</h2>
  <div class="panel">
    <h3>Бесплатные кейсы</h3>
    <p class="small">3 бесплатных кейса в день — от 1 до 5 FP или подарок!</p>
    <button onclick="openFreeCase()">Открыть бесплатный</button>
    <p class="small" id="freeCasesLeft"></p>
  </div>
  <div class="panel"><h3>Кейсы за FP</h3><div class="case-grid" id="fpCases"></div></div>
  <div class="panel"><h3>Кейсы за ⭐</h3><div class="case-grid" id="starCases"></div></div>
  <div class="panel" id="roulettePanel" style="display:none">
    <h3 id="rouletteTitle">Открытие...</h3>
    <div class="case-roulette" id="caseRoulette"><div class="case-pointer"></div><div class="case-strip" id="caseStrip"></div></div>
    <p id="caseMessage" class="msg"></p>
  </div>
</section>
<section id="tasks" class="page">
  <h2>🎯 Задания</h2>
  <div class="panel">
    <p class="small">Выполняй задания и получай награды.</p>
    <div id="tasksList"></div>
    <p class="msg" id="tasksMsg"></p>
  </div>
</section>
<section id="inventory" class="page">
  <h2>🎒 Инвентарь</h2>
  <div class="panel">
    <p class="small">Подарки и NFT, выпавшие из игр и кейсов. Можно продать за FP или вывести.</p>
    <div class="inv-grid" id="invGrid"></div>
    <p class="inv-empty" id="invEmpty" style="display:none">Пока пусто — играй, чтобы выбить подарок!</p>
  </div>
  <div class="panel">
    <h3>📤 Заявки на вывод</h3>
    <p class="small">Вывод стоит 25 ⭐. Заявка обрабатывается ботом/вручную.</p>
    <div class="withdraw-list" id="withdrawList"></div>
  </div>
</section>
<section id="profile" class="page">
  <h2>👤 Мой аккаунт</h2>
  <div class="panel">
    <p>Игрок: <strong id="playerName">Fleneks Player</strong></p>
    <p>FP: <strong id="profilePoints">0 FP</strong></p>
    <p>Звёзды: <strong id="profileStars">0 ⭐</strong></p>
  </div>
  <div class="panel">
    <h3>Обменять FP → ⭐</h3>
    <p class="small">Курс: 2 FP = 1 ⭐</p>
    <div class="exchange-row"><input id="fpToStar" type="number" min="2" step="2" value="2" placeholder="Сколько FP"><span>→ ⭐</span></div>
    <button onclick="exchangeFpToStars()">Обменять на звёзды</button>
  </div>
  <div class="panel">
    <h3>Обменять ⭐ → FP</h3>
    <p class="small">Курс: 1 ⭐ = 2 FP</p>
    <div class="exchange-row"><input id="starToFp" type="number" min="1" step="1" value="1" placeholder="Сколько ⭐"><span>→ FP</span></div>
    <button class="star-btn" onclick="exchangeStarsToFp()">Обменять на FP</button>
  </div>
  <div class="panel">
    <h3>Пополнить звёзды</h3>
    <p class="small">Оплата через Telegram Stars. Максимум — 10 000 ⭐.</p>
    <div class="case-grid" style="grid-template-columns:1fr 1fr 1fr">
      <button class="star-btn" onclick="buyStars('p5')">+5 ⭐</button>
      <button class="star-btn" onclick="buyStars('p25')">+25 ⭐</button>
      <button class="star-btn" onclick="buyStars('p100')">+100 ⭐</button>
      <button class="star-btn" onclick="buyStars('p500')">+500 ⭐</button>
      <button class="star-btn" onclick="buyStars('p1000')">+1000 ⭐</button>
      <button class="star-btn" onclick="buyStars('p5000')">+5000 ⭐</button>
      <button class="star-btn" onclick="buyStars('p10000')" style="grid-column:1 / -1">+10 000 ⭐</button>
    </div>
  </div>
  <p class="msg" id="walletMsg"></p>
</section>
<section id="gamePage" class="page">
  <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px">
    <button onclick="showPage('home')" style="padding:10px 14px">←</button>
    <h2 id="gameTitle" style="margin:0">Игра</h2>
  </div>
  <div class="panel" id="gameContent"></div>
</section>
<div class="bear" id="fleneksBear" onclick="bearClick()" title="FleneksBear">
  <svg viewBox="0 0 100 100">
    <defs><filter id="bearGlow"><feGaussianBlur stdDeviation="3" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter></defs>
    <g filter="url(#bearGlow)" fill="none" stroke="#b388ff" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="28" cy="24" r="10"/>
      <circle cx="72" cy="24" r="10"/>
      <path d="M50 20 Q78 20 80 52 Q82 82 50 84 Q18 82 20 52 Q22 20 50 20 Z"/>
      <circle cx="38" cy="52" r="3.5" fill="#b388ff"/>
      <circle cx="62" cy="52" r="3.5" fill="#b388ff"/>
      <path d="M44 66 Q50 72 56 66"/>
    </g>
  </svg>
</div>
<nav>
  <button onclick="showPage('home')">🏠 Игры</button>
  <button onclick="showPage('cases')">🎁 Кейсы</button>
  <button onclick="showPage('tasks')">🎯 Задания</button>
  <button onclick="showPage('inventory')">🎒 Инвентарь</button>
  <button onclick="showPage('profile')">👤 Аккаунт</button>
</nav>
<script>
function gameIcon(type, glow){
  const g = glow;
  const common = `
    <defs>
      <radialGradient id="bg_${type}" cx="50%" cy="50%" r="75%">
        <stop offset="0%" stop-color="${g}" stop-opacity=".22"/>
        <stop offset="60%" stop-color="#0b0b16"/>
        <stop offset="100%" stop-color="#05050c"/>
      </radialGradient>
      <filter id="neon_${type}">
        <feGaussianBlur stdDeviation="4" result="b"/>
        <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
      </filter>
    </defs>
    <rect width="200" height="200" fill="url(#bg_${type})"/>
    <rect x="8" y="8" width="184" height="184" rx="28" fill="none" stroke="${g}" stroke-opacity=".35" stroke-width="2"/>
    <g filter="url(#neon_${type})" stroke="${g}" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round">
  `;
  let art = '';
  if (type === 'upgrade') art = `<path d="M50 140 L90 100 L120 125 L160 70"/><path d="M160 70 L140 72 M160 70 L158 90"/><circle cx="90" cy="100" r="6" fill="${g}" stroke="none"/><circle cx="120" cy="125" r="6" fill="${g}" stroke="none"/>`;
  else if (type === 'rocket') art = `<path d="M100 40 Q140 80 130 140 L100 120 L70 140 Q60 80 100 40 Z"/><circle cx="100" cy="90" r="10"/><path d="M80 150 L70 175 M120 150 L130 175 M100 155 L100 180"/>`;
  else if (type === 'cow') art = `<path d="M60 90 Q60 70 80 70 Q100 60 120 70 Q140 70 140 90 L140 130 Q140 150 120 150 L80 150 Q60 150 60 130 Z"/><path d="M70 70 L60 50 M130 70 L140 50"/><circle cx="85" cy="100" r="5" fill="${g}" stroke="none"/><circle cx="115" cy="100" r="5" fill="${g}" stroke="none"/><path d="M90 125 Q100 135 110 125"/><ellipse cx="100" cy="115" rx="10" ry="7"/>`;
  else if (type === 'mines') art = `<circle cx="100" cy="115" r="40"/><path d="M100 75 L100 55 M85 60 L75 45 M115 60 L125 45"/><path d="M70 140 L60 155 M130 140 L140 155"/><circle cx="88" cy="108" r="7" fill="${g}" stroke="none"/><circle cx="112" cy="108" r="7" fill="${g}" stroke="none"/>`;
  else if (type === 'race') art = `<path d="M40 120 L150 90 L165 100 L80 135 Z"/><path d="M90 110 L75 80 L95 95"/><path d="M130 98 L145 75 L152 88"/><path d="M50 140 L90 150"/>`;
  else if (type === 'boss') art = `<path d="M60 130 L70 70 L90 95 L100 55 L110 95 L130 70 L140 130 Z"/><path d="M70 130 L130 130"/><circle cx="85" cy="145" r="5" fill="${g}" stroke="none"/><circle cx="115" cy="145" r="5" fill="${g}" stroke="none"/>`;
  else if (type === 'portal') art = `<circle cx="100" cy="100" r="50"/><circle cx="100" cy="100" r="32" stroke-dasharray="6 8"/><circle cx="100" cy="100" r="14" fill="${g}" stroke="none"/><path d="M100 50 L100 20 M150 100 L180 100 M100 150 L100 180 M50 100 L20 100"/>`;
  else if (type === 'tower') art = `<rect x="70" y="120" width="60" height="40" rx="6"/><rect x="80" y="85" width="40" height="35" rx="5"/><rect x="90" y="55" width="20" height="30" rx="4"/><path d="M100 55 L100 30"/><circle cx="100" cy="140" r="4" fill="${g}" stroke="none"/><circle cx="100" cy="102" r="3" fill="${g}" stroke="none"/>`;
  return `<svg viewBox="0 0 200 200" preserveAspectRatio="xMidYMid slice">${common}${art}</g></svg>`;
}
const games = [
  { name:'Апгрейдер', badge:'x10', emoji:'⬆️', glow:'#b388ff', svg: gameIcon('upgrade','#b388ff') },
  { name:'Ракета', badge:'🚀', emoji:'🚀', glow:'#29b6f6', svg: gameIcon('rocket','#29b6f6') },
  { name:'Коровка', badge:'🐄', emoji:'🐄', glow:'#a5ff5e', svg: gameIcon('cow','#a5ff5e') },
  { name:'Мины', badge:'💣', emoji:'💣', glow:'#ff3b5c', svg: gameIcon('mines','#ff3b5c') },
  { name:'Рейс', badge:'✈️', emoji:'✈️', glow:'#ff9d2e', svg: gameIcon('race','#ff9d2e') },
  { name:'Fleneks Boss', badge:'BOSS', emoji:'👑', glow:'#ff3b6b', svg: gameIcon('boss','#ff3b6b') },
  { name:'Fleneks Portal', badge:'✨', emoji:'🌀', glow:'#7a5cff', svg: gameIcon('portal','#7a5cff') },
  { name:'Fleneks Tower', badge:'🏗️', emoji:'🏗️', glow:'#29d3f5', svg: gameIcon('tower','#29d3f5') }
];
const grid = document.getElementById('gamesGrid');
games.forEach((g, i) => {
  const card = document.createElement('div');
  card.className = 'game-card';
  card.style.setProperty('--glow', g.glow);
  card.style.animationDelay = (i * 0.04) + 's';
  card.innerHTML = `${g.svg}<div class="game-badge">${g.badge}</div><div class="game-title">${g.name}</div>`;
  card.addEventListener('click', () => openGame(g.name, g.emoji));
  grid.appendChild(card);
});
const tg = window.Telegram?.WebApp;
if (tg) {
  tg.ready(); tg.expand();
  const user = tg.initDataUnsafe?.user;
  if (user) document.getElementById('playerName').textContent = user.first_name || 'Fleneks Player';
}
let audioCtx;
function beep(freq = 440, dur = 0.08, type = 'sine') {
  try {
    audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
    const o = audioCtx.createOscillator(), g = audioCtx.createGain();
    o.type = type; o.frequency.value = freq; g.gain.value = 0.05;
    o.connect(g); g.connect(audioCtx.destination); o.start();
    g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + dur);
    o.stop(audioCtx.currentTime + dur);
  } catch(e){}
}
function winSound(){ beep(660,0.1); setTimeout(()=>beep(880,0.12),90); setTimeout(()=>beep(1100,0.16),200); bearReact('happy'); }
function loseSound(){ beep(220,0.2,'sawtooth'); bearReact('sad'); }
function haptic(type='light'){ try{ tg?.HapticFeedback?.impactOccurred(type); }catch(e){} }
function confetti(count = 40) {
  const box = document.createElement('div'); box.className = 'confetti';
  const colors = ['#9c70ff','#4caf50','#ffc107','#ff5252','#29b6f6'];
  for (let i = 0; i < count; i++) {
    const p = document.createElement('div'); p.className = 'confetti-piece';
    p.style.left = Math.random()*100 + 'vw'; p.style.top = '-20px';
    p.style.background = colors[i % colors.length];
    p.style.animationDelay = (Math.random()*0.3) + 's';
    p.style.animationDuration = (1 + Math.random()*0.8) + 's';
    box.appendChild(p);
  }
  document.body.appendChild(box); setTimeout(()=>box.remove(), 2200);
}
let points = Number(localStorage.getItem('fleneksPoints') || 0);
let stars = Number(localStorage.getItem('fleneksStars') || 0);
function updateBalance(){
  document.getElementById('points').textContent = points + ' FP';
  document.getElementById('profilePoints').textContent = points + ' FP';
  document.getElementById('stars').textContent = stars + ' ⭐';
  document.getElementById('profileStars').textContent = stars + ' ⭐';
  localStorage.setItem('fleneksPoints', points);
  localStorage.setItem('fleneksStars', stars);
  const fpBox = document.getElementById('fpBox'), stBox = document.getElementById('starBox');
  fpBox.classList.add('pulse'); stBox.classList.add('pulse');
  setTimeout(()=>{ fpBox.classList.remove('pulse'); stBox.classList.remove('pulse'); }, 200);
}
function showPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  if (id === 'inventory') renderInventory();
  if (id === 'tasks') renderTasks();
  if (id === 'cases') renderFreeCasesLeft();
}
const bearEl = document.getElementById('fleneksBear');
function bearReact(state){
  if (!bearEl) return;
  bearEl.classList.remove('happy','sad');
  void bearEl.offsetWidth;
  bearEl.classList.add(state);
  setTimeout(()=>bearEl.classList.remove(state), 700);
}
function bearClick(){
  bearReact('happy'); beep(700,0.08); haptic('light');
  showDropToast({ emoji:'🐻', name:'FleneksBear приветствует тебя!', rarity:'epic' });
}
const FREE_CASE_POOL = [
  { t:'fp', v:1, w:30, emoji:'💠', label:'+1 FP' },
  { t:'fp', v:2, w:25, emoji:'💠', label:'+2 FP' },
  { t:'fp', v:3, w:18, emoji:'💠', label:'+3 FP' },
  { t:'fp', v:4, w:12, emoji:'💠', label:'+4 FP' },
  { t:'fp', v:5, w:8,  emoji:'💠', label:'+5 FP' },
  { t:'gift', name:'Сердечко', emoji:'❤️', rarity:'common', value:20, w:3, label:'❤️ Сердечко' },
  { t:'gift', name:'Тортик', emoji:'🎂', rarity:'uncommon', value:35, w:2, label:'🎂 Тортик' },
  { t:'gift', name:'Букет', emoji:'💐', rarity:'rare', value:60, w:1.5, label:'💐 Букет' },
  { t:'gift', name:'Мишка', emoji:'🐻', rarity:'epic', value:120, w:0.4, label:'🐻 Мишка' },
  { t:'gift', name:'Корона', emoji:'👑', rarity:'legendary', value:500, w:0.1, label:'👑 Корона' }
];
const FREE_CASES_PER_DAY = 3;
function getFreeCasesUsedToday(){
  const today = new Date().toDateString();
  const saved = JSON.parse(localStorage.getItem('fleneksFreeCases') || '{}');
  if (saved.date !== today) return 0;
  return saved.used || 0;
}
function setFreeCasesUsedToday(used){
  localStorage.setItem('fleneksFreeCases', JSON.stringify({
    date: new Date().toDateString(),
    used
  }));
}
function renderFreeCasesLeft(){
  const el = document.getElementById('freeCasesLeft');
  if (!el) return;
  const left = FREE_CASES_PER_DAY - getFreeCasesUsedToday();
  el.textContent = left > 0 ? `Осталось сегодня: ${left}/${FREE_CASES_PER_DAY}` : 'На сегодня всё, возвращайся завтра';
}
function openFreeCase(){
  const used = getFreeCasesUsedToday();
  if (used >= FREE_CASES_PER_DAY) {
    renderFreeCasesLeft();
    return setCaseMsg(`Бесплатные кейсы на сегодня закончились (${FREE_CASES_PER_DAY}/${FREE_CASES_PER_DAY}).`);
  }
  setFreeCasesUsedToday(used + 1);
  renderFreeCasesLeft();
  const prize = weightedPick(FREE_CASE_POOL);
  if (prize.t === 'fp'){
    points += prize.v; updateBalance();
    setCaseMsg(`🎉 Бесплатный кейс: +${prize.v} FP! (${used + 1}/${FREE_CASES_PER_DAY})`);
  } else {
    const item = { uid: Date.now() + Math.random().toString(36).slice(2,6), name: prize.name, emoji: prize.emoji, rarity: prize.rarity, value: prize.value };
    inventory.push(item); saveInventory(); renderInventory();
    setCaseMsg(`🎁 Бесплатный кейс: ${prize.emoji} ${prize.name} (${prize.rarity})! (${used + 1}/${FREE_CASES_PER_DAY})`);
    showDropToast(item);
  }
  winSound(); haptic('medium'); confetti(30);
}
const cases = [
  { id:'fp1', name:'Мини', emoji:'📦', currency:'fp', price:50, pool:[{t:'fp',v:20,w:40},{t:'fp',v:50,w:30},{t:'fp',v:100,w:20},{t:'star',v:1,w:8},{t:'fp',v:300,w:2}] },
  { id:'fp2', name:'Стандарт', emoji:'🎁', currency:'fp', price:150, pool:[{t:'fp',v:80,w:35},{t:'fp',v:200,w:30},{t:'fp',v:400,w:20},{t:'star',v:2,w:10},{t:'fp',v:1000,w:5}] },
  { id:'fp3', name:'Про', emoji:'🔥', currency:'fp', price:400, pool:[{t:'fp',v:250,w:30},{t:'fp',v:600,w:30},{t:'fp',v:1200,w:20},{t:'star',v:5,w:15},{t:'fp',v:3000,w:5}] },
  { id:'fp4', name:'Элит', emoji:'💎', currency:'fp', price:1000, pool:[{t:'fp',v:800,w:25},{t:'fp',v:2000,w:30},{t:'fp',v:4000,w:25},{t:'star',v:15,w:15},{t:'fp',v:10000,w:5}] },
  { id:'fp5', name:'Легенда', emoji:'🏆', currency:'fp', price:2500, pool:[{t:'fp',v:2500,w:20},{t:'fp',v:5000,w:30},{t:'fp',v:10000,w:25},{t:'star',v:40,w:20},{t:'fp',v:25000,w:5}] },
  { id:'st1', name:'Звёздный', emoji:'⭐', currency:'star', price:1, pool:[{t:'fp',v:150,w:40},{t:'fp',v:300,w:30},{t:'star',v:2,w:20},{t:'fp',v:800,w:10}] },
  { id:'st2', name:'Комета', emoji:'☄️', currency:'star', price:3, pool:[{t:'fp',v:500,w:30},{t:'fp',v:1000,w:30},{t:'star',v:5,w:25},{t:'fp',v:3000,w:15}] },
  { id:'st3', name:'Галактика', emoji:'🌌', currency:'star', price:7, pool:[{t:'fp',v:1500,w:25},{t:'fp',v:3000,w:30},{t:'star',v:12,w:25},{t:'fp',v:10000,w:20}] },
  { id:'st4', name:'Супернова', emoji:'💥', currency:'star', price:15, pool:[{t:'fp',v:3000,w:20},{t:'fp',v:7000,w:30},{t:'star',v:30,w:30},{t:'fp',v:25000,w:20}] },
  { id:'st5', name:'Джекпот', emoji:'👑', currency:'star', price:30, pool:[{t:'fp',v:8000,w:20},{t:'fp',v:15000,w:25},{t:'star',v:60,w:30},{t:'fp',v:60000,w:20},{t:'star',v:150,w:5}] }
];
const fpCasesBox = document.getElementById('fpCases'), starCasesBox = document.getElementById('starCases');
cases.forEach(c => {
  const card = document.createElement('div'); card.className = 'case-card';
  const priceText = c.currency === 'fp' ? `${c.price} FP` : `${c.price} ⭐`;
  card.innerHTML = `<div class="case-emoji">${c.emoji}</div><div class="case-name">${c.name}</div><div class="case-price">${priceText}</div><button onclick="openCase('${c.id}')">Открыть</button>`;
  (c.currency === 'fp' ? fpCasesBox : starCasesBox).appendChild(card);
});
function weightedPick(pool){
  const total = pool.reduce((s,p)=>s+p.w,0);
  let r = Math.random()*total;
  for (const p of pool){ r -= p.w; if (r <= 0) return p; }
  return pool[pool.length-1];
}
let caseBusy = false;
function openCase(id){
  if (caseBusy) return;
  const c = cases.find(x => x.id === id); if (!c) return;
  if (c.currency === 'fp') { if (points < c.price) return setCaseMsg('Недостаточно FP'); points -= c.price; }
  else { if (stars < c.price) return setCaseMsg('Недостаточно звёзд'); stars -= c.price; }
  updateBalance(); haptic('light'); caseBusy = true;
  const prize = weightedPick(c.pool);
  const prizeLabel = prize.t === 'fp' ? `+${prize.v} FP` : `+${prize.v} ⭐`;
  const prizeEmoji = prize.t === 'fp' ? '💠' : '⭐';
  const panel = document.getElementById('roulettePanel');
  const title = document.getElementById('rouletteTitle');
  const roulette = document.getElementById('caseRoulette');
  const strip = document.getElementById('caseStrip');
  const msg = document.getElementById('caseMessage');
  panel.style.display = 'block';
  panel.scrollIntoView({behavior:'smooth', block:'center'});
  title.textContent = `${c.emoji} ${c.name}`;
  msg.textContent = 'Крутим...';
  const filler = ['💠','⭐','🎁','🍀','🔥','💫','🎯','🏆'];
  strip.innerHTML = '';
  const winIndex = 22;
  for (let i = 0; i < 30; i++){
    const item = document.createElement('div'); item.className = 'case-item';
    item.textContent = i === winIndex ? prizeEmoji : filler[Math.floor(Math.random()*filler.length)];
    if (i === winIndex) item.classList.add('win');
    strip.appendChild(item);
  }
  strip.style.transition = 'none'; strip.style.transform = 'translateX(0)';
  requestAnimationFrame(() => {
    strip.style.transition = 'transform 3s cubic-bezier(.2,.8,.2,1)';
    const itemWidth = 78, offset = winIndex*itemWidth - (roulette.clientWidth/2 - 35);
    strip.style.transform = `translateX(-${offset}px)`;
  });
  beep(500,0.05); setTimeout(()=>beep(650,0.05),300); setTimeout(()=>beep(800,0.05),600);
  setTimeout(() => {
    if (prize.t === 'fp') points += prize.v; else stars += prize.v;
    updateBalance();
    msg.textContent = `🎉 Выпало: ${prizeLabel}`;
    winSound(); haptic('medium'); confetti(40);
    caseBusy = false;
    tryDrop();
  }, 3200);
}
function setCaseMsg(t){
  const panel = document.getElementById('roulettePanel');
  panel.style.display = 'block';
  panel.scrollIntoView({behavior:'smooth', block:'center'});
  document.getElementById('caseMessage').textContent = t;
}
async function buyStars(packId){
  try {
    const res = await fetch('/api/buy-stars', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'X-Init-Data': tg?.initData || '' },
      body: JSON.stringify({ packId })
    });
    const data = await res.json();
    if (!data.ok) return setWalletMsg(data.error || 'Ошибка');
    tg.openInvoice(data.invoiceLink, (status) => {
      if (status === 'paid'){ setWalletMsg('✅ Оплата прошла! Звёзды начислены.'); setTimeout(()=>location.reload(), 1200); }
    });
  } catch(e){ setWalletMsg('Сервер недоступен. Задеплой server.js на Render.'); }
}
function exchangeFpToStars(){
  const amount = Number(document.getElementById('fpToStar').value);
  if (!amount || amount < 2) return setWalletMsg('Минимум 2 FP');
  if (amount % 2 !== 0) return setWalletMsg('Сумма должна быть кратной 2 FP');
  if (points < amount) return setWalletMsg('Недостаточно FP');
  const starsGain = amount / 2;
  points -= amount; stars += starsGain;
  updateBalance();
  setWalletMsg(`✅ Обменяно: -${amount} FP → +${starsGain} ⭐`);
  beep(700,0.1); haptic('light');
}
function exchangeStarsToFp(){
  const amount = Number(document.getElementById('starToFp').value);
  if (!amount || amount < 1) return setWalletMsg('Минимум 1 ⭐');
  if (stars < amount) return setWalletMsg('Недостаточно звёзд');
  const fpGain = amount * 2;
  stars -= amount; points += fpGain;
  updateBalance();
  setWalletMsg(`✅ Обменяно: -${amount} ⭐ → +${fpGain} FP`);
  beep(700,0.1); haptic('light');
}
function setWalletMsg(t){ document.getElementById('walletMsg').textContent = t; }
function openGame(name, emoji){
  document.getElementById('gameTitle').textContent = name;
  const content = document.getElementById('gameContent');
  const map = {
    'Мины': minesHTML, 'Апгрейдер': upgradeHTML, 'Ракета': rocketHTML,
    'Коровка': cowHTML, 'Рейс': raceHTML, 'Fleneks Boss': bossHTML,
    'Fleneks Portal': portalHTML, 'Fleneks Tower': towerHTML
  };
  content.innerHTML = map[name] ? map[name]() : `<div class="coming"><div class="coming-emoji">${emoji}</div><p><strong>${name}</strong></p><p class="small">Скоро здесь появится игра.</p></div>`;
  showPage('gamePage');
}
let minesState = null;
function minesHTML(){
  return `
    <div class="row"><select id="minesCurrency"><option value="fp">Ставка в FP</option><option value="star">Ставка в ⭐</option></select></div>
    <div class="row"><input id="minesBet" type="number" min="1" value="10" placeholder="Ставка"></div>
    <div class="row"><input id="minesCount" type="number" min="1" max="20" value="3" placeholder="Мин (1–20)"></div>
    <button onclick="startMines()">Начать</button>
    <p class="small" id="minesStatus">Выбери валюту, ставку и количество мин.</p>
    <div class="mines-grid" id="minesGrid"></div>
    <button id="minesCashout" onclick="minesCashout()" disabled>Забрать выигрыш</button>
    <p class="msg" id="minesMsg"></p>`;
}
function comb(n, k){
  if (k < 0 || k > n) return 0;
  k = Math.min(k, n - k);
  let r = 1;
  for (let i = 1; i <= k; i++) r = r * (n - k + i) / i;
  return r;
}
function minesMultiplier(revealed, safeCount, minesCount){
  if (revealed === 0) return 1;
  const total = 25, RTP = 0.95;
  const fair = comb(total, revealed) / comb(total - minesCount, revealed);
  return Math.round(fair * RTP * 100) / 100;
}
function startMines(){
  const cur = document.getElementById('minesCurrency').value;
  const bet = Number(document.getElementById('minesBet').value);
  const minesCount = Number(document.getElementById('minesCount').value);
  if (!Number.isInteger(bet) || bet < 1) return minesMsg('Ставка целым числом > 0');
  if (minesCount < 1 || minesCount > 20) return minesMsg('Мин 1–20');
  if (cur === 'fp') { if (points < bet) return minesMsg('Недостаточно FP'); points -= bet; }
  else { if (stars < bet) return minesMsg('Недостаточно ⭐'); stars -= bet; }
  updateBalance();
  const total = 25, mineSet = new Set();
  while (mineSet.size < minesCount) mineSet.add(Math.floor(Math.random() * total));
  minesState = { cur, bet, minesCount, mineSet, revealed: 0, safeCount: total - minesCount, over: false, multiplier: 1 };
  const grid = document.getElementById('minesGrid'); grid.innerHTML = '';
  for (let i = 0; i < total; i++){
    const cell = document.createElement('div');
    cell.className = 'cell'; cell.dataset.i = i; cell.onclick = () => minesReveal(i);
    grid.appendChild(cell);
  }
  document.getElementById('minesCashout').disabled = true;
  document.getElementById('minesStatus').textContent = 'Кликай по клеткам.';
  beep(300,0.08); haptic('light');
}
function minesReveal(i){
  if (!minesState || minesState.over) return;
  const cell = document.querySelector(`.cell[data-i="${i}"]`);
  if (!cell || cell.classList.contains('safe') || cell.classList.contains('mine')) return;
  if (minesState.mineSet.has(i)){
    cell.classList.add('mine','disabled'); cell.textContent = '💣';
    minesState.over = true;
    document.getElementById('minesStatus').textContent = '💥 Попал на мину!';
    minesState.mineSet.forEach(idx => {
      const c = document.querySelector(`.cell[data-i="${idx}"]`);
      if (c && !c.classList.contains('mine')) { c.classList.add('mine','disabled'); c.textContent = '💣'; }
    });
    document.getElementById('minesCashout').disabled = true;
    document.getElementById('minesMsg').textContent = `💥 Ставка сгорела: −${minesState.bet} ${minesState.cur === 'fp' ? 'FP' : '⭐'}`;
    loseSound(); haptic('heavy'); return;
  }
  cell.classList.add('safe','disabled'); cell.textContent = '💎';
  minesState.revealed++;
  minesState.multiplier = minesMultiplier(minesState.revealed, minesState.safeCount, minesState.minesCount);
  const unit = minesState.cur === 'fp' ? 'FP' : '⭐';
  const win = Math.round(minesState.bet * minesState.multiplier);
  document.getElementById('minesStatus').textContent = `Открыто: ${minesState.revealed}. Множитель x${minesState.multiplier}. Выигрыш: ${win} ${unit}`;
  if (minesState.revealed >= minesState.safeCount){ minesCashout(); return; }
  document.getElementById('minesCashout').disabled = false;
  beep(600 + minesState.revealed * 40, 0.05); haptic('light');
}
function minesCashout(){
  if (!minesState || minesState.over || minesState.revealed === 0) return;
  const win = Math.round(minesState.bet * minesState.multiplier);
  if (minesState.cur === 'fp') points += win; else stars += win;
  updateBalance(); minesState.over = true;
  const unit = minesState.cur === 'fp' ? 'FP' : '⭐';
  document.getElementById('minesStatus').textContent = `✅ Ты забрал ${win} ${unit}!`;
  document.getElementById('minesCashout').disabled = true;
  winSound(); haptic('medium'); confetti(30); tryDrop();
}
function minesMsg(t){ document.getElementById('minesMsg').textContent = t; }
let upgradeState = null;
function upgradeHTML(){
  return `
    <div class="row"><select id="upCurrency"><option value="fp">Ставка в FP</option><option value="star">Ставка в ⭐</option></select></div>
    <div class="row"><input id="upBet" type="number" min="1" value="10" placeholder="Ставка"></div>
    <button onclick="startUpgrade()">Начать</button>
    <p class="small" id="upStatus">Выбери валюту и ставку.</p>
    <div style="text-align:center;margin:20px 0">
      <div id="upMultiplier" style="font-size:48px;font-weight:900;color:#b388ff;text-shadow:0 0 18px #9c70ff">x1.00</div>
      <div class="small" id="upWin">Выигрыш: 0</div>
    </div>
    <div class="row">
      <button id="upRisk" onclick="upgradeRisk()" disabled>Рискнуть</button>
      <button id="upCash" onclick="upgradeCashout()" disabled>Забрать</button>
    </div>
    <p class="msg" id="upMsg"></p>`;
}
function startUpgrade(){
  const cur = document.getElementById('upCurrency').value;
  const bet = Number(document.getElementById('upBet').value);
  if (!Number.isInteger(bet) || bet < 1) return upgradeMsg('Ставка целым числом > 0');
  if (cur === 'fp') { if (points < bet) return upgradeMsg('Недостаточно FP'); points -= bet; }
  else { if (stars < bet) return upgradeMsg('Недостаточно ⭐'); stars -= bet; }
  updateBalance();
  upgradeState = { cur, bet, multiplier: 1, over: false };
  document.getElementById('upMultiplier').textContent = 'x1.00';
  document.getElementById('upWin').textContent = `Выигрыш: ${bet}`;
  document.getElementById('upStatus').textContent = 'Жми «Рискнуть».';
  document.getElementById('upRisk').disabled = false;
  document.getElementById('upCash').disabled = true;
  beep(300,0.08); haptic('light');
}
function upgradeRisk(){
  if (!upgradeState || upgradeState.over) return;
  const nextMul = Math.round((upgradeState.multiplier + 0.5) * 100) / 100;
  const chance = Math.max(0.1, 1 / nextMul);
  if (Math.random() < chance){
    upgradeState.multiplier = nextMul;
    const unit = upgradeState.cur === 'fp' ? 'FP' : '⭐';
    document.getElementById('upMultiplier').textContent = `x${nextMul.toFixed(2)}`;
    document.getElementById('upWin').textContent = `Выигрыш: ${Math.round(upgradeState.bet * nextMul)} ${unit}`;
    document.getElementById('upCash').disabled = false;
    beep(600 + nextMul * 60, 0.06); haptic('light');
  } else {
    upgradeState.over = true;
    document.getElementById('upMultiplier').textContent = '💥';
    document.getElementById('upStatus').textContent = 'Взрыв!';
    document.getElementById('upRisk').disabled = true;
    document.getElementById('upCash').disabled = true;
    upgradeMsg(`💥 Ставка сгорела: −${upgradeState.bet} ${upgradeState.cur === 'fp' ? 'FP' : '⭐'}`);
    loseSound(); haptic('heavy');
  }
}
function upgradeCashout(){
  if (!upgradeState || upgradeState.over || upgradeState.multiplier <= 1) return;
  const win = Math.round(upgradeState.bet * upgradeState.multiplier);
  if (upgradeState.cur === 'fp') points += win; else stars += win;
  updateBalance(); upgradeState.over = true;
  document.getElementById('upStatus').textContent = `✅ Забрал ${win} ${upgradeState.cur === 'fp' ? 'FP' : '⭐'}`;
  document.getElementById('upRisk').disabled = true;
  document.getElementById('upCash').disabled = true;
  winSound(); haptic('medium'); confetti(30); tryDrop();
}
function upgradeMsg(t){ document.getElementById('upMsg').textContent = t; }
let rocketState = null, rocketTimer = null;
function rocketHTML(){
  return `
    <div class="row"><select id="rkCur"><option value="fp">FP</option><option value="star">⭐</option></select></div>
    <div class="row"><input id="rkBet" type="number" min="1" value="10" placeholder="Ставка"></div>
    <button id="rkStart" onclick="startRocket()">🚀 Запустить</button>
    <div style="text-align:center;margin:20px 0">
      <div id="rkMul" style="font-size:44px;font-weight:900;color:#29b6f6;text-shadow:0 0 18px #29b6f6">x1.00</div>
      <div class="small" id="rkWin">Выигрыш: 0</div>
    </div>
    <button id="rkCash" onclick="rocketCashout()" disabled>Забрать</button>
    <p class="msg" id="rkMsg"></p>`;
}
function startRocket(){
  const cur = document.getElementById('rkCur').value;
  const bet = Number(document.getElementById('rkBet').value);
  if (!Number.isInteger(bet) || bet < 1) return rocketMsg('Ставка целым числом > 0');
  if (cur === 'fp'){ if (points < bet) return rocketMsg('Недостаточно FP'); points -= bet; }
  else { if (stars < bet) return rocketMsg('Недостаточно ⭐'); stars -= bet; }
  updateBalance();
  rocketState = { cur, bet, mul: 1, over: false, crashAt: 1 + Math.random() * 9 };
  document.getElementById('rkStart').disabled = true;
  document.getElementById('rkCash').disabled = false;
  document.getElementById('rkMul').textContent = 'x1.00';
  document.getElementById('rkMsg').textContent = '';
  rocketTimer = setInterval(() => {
    if (!rocketState || rocketState.over) return;
    rocketState.mul = Math.round((rocketState.mul + 0.05) * 100) / 100;
    document.getElementById('rkMul').textContent = `x${rocketState.mul.toFixed(2)}`;
    document.getElementById('rkWin').textContent = `Выигрыш: ${Math.round(rocketState.bet * rocketState.mul)} ${rocketState.cur === 'fp' ? 'FP' : '⭐'}`;
    if (rocketState.mul >= rocketState.crashAt){
      rocketState.over = true; clearInterval(rocketTimer);
      document.getElementById('rkMul').textContent = '💥';
      document.getElementById('rkCash').disabled = true;
      document.getElementById('rkStart').disabled = false;
      rocketMsg(`💥 Взрыв на x${rocketState.crashAt.toFixed(2)}`);
      loseSound(); haptic('heavy');
    }
  }, 200);
  beep(300,0.08); haptic('light');
}
function rocketCashout(){
  if (!rocketState || rocketState.over) return;
  rocketState.over = true; clearInterval(rocketTimer);
  const win = Math.round(rocketState.bet * rocketState.mul);
  if (rocketState.cur === 'fp') points += win; else stars += win;
  updateBalance();
  document.getElementById('rkStart').disabled = false;
  document.getElementById('rkCash').disabled = true;
  rocketMsg(`✅ Забрал ${win} ${rocketState.cur === 'fp' ? 'FP' : '⭐'}`);
  winSound(); haptic('medium'); confetti(30); tryDrop();
}
function rocketMsg(t){ document.getElementById('rkMsg').textContent = t; }
let cowState = null;
function cowHTML(){
  return `
    <div class="row"><select id="cwCur"><option value="fp">FP</option><option value="star">⭐</option></select></div>
    <div class="row"><input id="cwBet" type="number" min="1" value="5" placeholder="Ставка"></div>
    <button onclick="startCow()">🐄 Начать</button>
    <p class="small" id="cwStatus">Кликай по коровке — каждые 5 кликов +10%.</p>
    <div style="text-align:center;margin:20px 0">
      <div id="cwCow" style="font-size:80px;cursor:pointer;user-select:none" onclick="cowClick()">🐄</div>
      <div class="small" id="cwInfo">Кликов: 0</div>
    </div>
    <button id="cwCash" onclick="cowCashout()" disabled>Забрать</button>
    <p class="msg" id="cwMsg"></p>`;
}
function startCow(){
  const cur = document.getElementById('cwCur').value;
  const bet = Number(document.getElementById('cwBet').value);
  if (!Number.isInteger(bet) || bet < 1) return cowMsg('Ставка целым числом > 0');
  if (cur === 'fp'){ if (points < bet) return cowMsg('Недостаточно FP'); points -= bet; }
  else { if (stars < bet) return cowMsg('Недостаточно ⭐'); stars -= bet; }
  updateBalance();
  cowState = { cur, bet, clicks: 0, mul: 1, over: false };
  document.getElementById('cwCash').disabled = true;
  document.getElementById('cwInfo').textContent = 'Кликов: 0';
  document.getElementById('cwMsg').textContent = '';
  beep(300,0.08);
}
function cowClick(){
  if (!cowState || cowState.over) return;
  cowState.clicks++;
  if (cowState.clicks % 5 === 0) cowState.mul = Math.round((cowState.mul + 0.1) * 100) / 100;
  document.getElementById('cwInfo').textContent = `Кликов: ${cowState.clicks} · x${cowState.mul.toFixed(2)}`;
  document.getElementById('cwCash').disabled = false;
  beep(500 + cowState.clicks * 10, 0.03); haptic('light');
  if (cowState.clicks >= 25) cowCashout();
}
function cowCashout(){
  if (!cowState || cowState.over || cowState.clicks === 0) return;
  const win = Math.round(cowState.bet * cowState.mul);
  if (cowState.cur === 'fp') points += win; else stars += win;
  updateBalance(); cowState.over = true;
  document.getElementById('cwStatus').textContent = `✅ Забрал ${win} ${cowState.cur === 'fp' ? 'FP' : '⭐'}`;
  document.getElementById('cwCash').disabled = true;
  winSound(); haptic('medium'); confetti(30); tryDrop();
}
function cowMsg(t){ document.getElementById('cwMsg').textContent = t; }
let raceState = null, raceTimer = null;
function raceHTML(){
  return `
    <div class="row"><select id="rcCur"><option value="fp">FP</option><option value="star">⭐</option></select></div>
    <div class="row"><input id="rcBet" type="number" min="1" value="10" placeholder="Ставка"></div>
    <button id="rcStart" onclick="startRace()">✈️ Взлёт</button>
    <div style="text-align:center;margin:20px 0">
      <div id="rcPlane" style="font-size:60px">✈️</div>
      <div id="rcMul" style="font-size:40px;font-weight:900;color:#ff9d2e">x1.00</div>
      <div class="small" id="rcWin">Выигрыш: 0</div>
    </div>
    <button id="rcCash" onclick="raceCashout()" disabled>Забрать</button>
    <p class="msg" id="rcMsg"></p>`;
}
function startRace(){
  const cur = document.getElementById('rcCur').value;
  const bet = Number(document.getElementById('rcBet').value);
  if (!Number.isInteger(bet) || bet < 1) return raceMsg('Ставка целым числом > 0');
  if (cur === 'fp'){ if (points < bet) return raceMsg('Недостаточно FP'); points -= bet; }
  else { if (stars < bet) return raceMsg('Недостаточно ⭐'); stars -= bet; }
  updateBalance();
  raceState = { cur, bet, mul: 1, over: false, crashAt: 1 + Math.random() * 5 };
  document.getElementById('rcStart').disabled = true;
  document.getElementById('rcCash').disabled = false;
  document.getElementById('rcMsg').textContent = '';
  raceTimer = setInterval(() => {
    if (!raceState || raceState.over) return;
    raceState.mul = Math.round((raceState.mul + 0.07) * 100) / 100;
    document.getElementById('rcMul').textContent = `x${raceState.mul.toFixed(2)}`;
    document.getElementById('rcPlane').style.transform = `translateY(-${Math.min(40, raceState.mul * 8)}px)`;
    document.getElementById('rcWin').textContent = `Выигрыш: ${Math.round(raceState.bet * raceState.mul)} ${raceState.cur === 'fp' ? 'FP' : '⭐'}`;
    if (raceState.mul >= raceState.crashAt){
      raceState.over = true; clearInterval(raceTimer);
      document.getElementById('rcMul').textContent = '💥';
      document.getElementById('rcCash').disabled = true;
      document.getElementById('rcStart').disabled = false;
      raceMsg(`💥 Сорван на x${raceState.crashAt.toFixed(2)}`);
      loseSound(); haptic('heavy');
    }
  }, 180);
  beep(300,0.08);
}
function raceCashout(){
  if (!raceState || raceState.over) return;
  raceState.over = true; clearInterval(raceTimer);
  const win = Math.round(raceState.bet * raceState.mul);
  if (raceState.cur === 'fp') points += win; else stars += win;
  updateBalance();
  document.getElementById('rcStart').disabled = false;
  document.getElementById('rcCash').disabled = true;
  raceMsg(`✅ Забрал ${win} ${raceState.cur === 'fp' ? 'FP' : '⭐'}`);
  winSound(); haptic('medium'); confetti(30); tryDrop();
}
function raceMsg(t){ document.getElementById('rcMsg').textContent = t; }
let bossState = null;
function bossHTML(){
  return `
    <div class="row"><select id="bsCur"><option value="fp">FP</option><option value="star">⭐</option></select></div>
    <div class="row"><input id="bsBet" type="number" min="1" value="20" placeholder="Ставка"></div>
    <button onclick="startBoss()">⚔️ Атаковать</button>
    <div style="text-align:center;margin:20px 0">
      <div id="bsHp" style="font-size:40px">👑</div>
      <div id="bsHpBar" style="height:10px;background:#22223a;border-radius:6px;overflow:hidden;margin:8px auto;max-width:220px">
        <div id="bsHpFill" style="height:100%;width:100%;background:linear-gradient(90deg,#ff3b6b,#ff9d2e);transition:width .25s"></div>
      </div>
      <div class="small" id="bsStatus">Босс ждёт...</div>
      <div id="bsMul" style="font-size:32px;font-weight:900;color:#ff3b6b">x1.00</div>
    </div>
    <button id="bsHit" onclick="bossHit()" disabled>Ударить</button>
    <button id="bsCash" onclick="bossCashout()" disabled>Забрать</button>
    <p class="msg" id="bsMsg"></p>`;
}
function startBoss(){
  const cur = document.getElementById('bsCur').value;
  const bet = Number(document.getElementById('bsBet').value);
  if (!Number.isInteger(bet) || bet < 1) return bossMsg('Ставка целым числом > 0');
  if (cur === 'fp'){ if (points < bet) return bossMsg('Недостаточно FP'); points -= bet; }
  else { if (stars < bet) return bossMsg('Недостаточно ⭐'); stars -= bet; }
  updateBalance();
  bossState = { cur, bet, hp: 100, maxHp: 100, mul: 1, over: false };
  document.getElementById('bsHp').textContent = '👑';
  document.getElementById('bsHpFill').style.width = '100%';
  document.getElementById('bsStatus').textContent = 'Босс ждёт...';
  document.getElementById('bsMul').textContent = 'x1.00';
  document.getElementById('bsHit').disabled = false;
  document.getElementById('bsCash').disabled = true;
  document.getElementById('bsMsg').textContent = '';
  beep(300,0.08);
}
function bossHit(){
  if (!bossState || bossState.over) return;
  const blocked = Math.random() < 0.25;
  if (blocked){
    document.getElementById('bsStatus').textContent = '🛡️ Босс блокировал удар!';
    beep(200,0.08,'sawtooth'); haptic('light');
    return;
  }
  let dmg = 5 + Math.floor(Math.random() * 20);
  if (Math.random() < 0.2){
    dmg = 0;
    document.getElementById('bsStatus').textContent = '💨 Босс уклонился!';
    beep(180,0.08,'sawtooth'); haptic('light');
  } else {
    bossState.hp = Math.max(0, bossState.hp - dmg);
    document.getElementById('bsStatus').textContent = `Удар на ${dmg} урона!`;
  }
  bossState.mul = Math.round((bossState.mul + 0.15) * 100) / 100;
  const pct = Math.round((bossState.hp / bossState.maxHp) * 100);
  document.getElementById('bsHpFill').style.width = pct + '%';
  document.getElementById('bsMul').textContent = `x${bossState.mul.toFixed(2)}`;
  document.getElementById('bsCash').disabled = false;
  beep(400 + bossState.mul * 40, 0.05); haptic('light');
  if (bossState.hp <= 0){
    bossState.over = true;
    document.getElementById('bsHp').textContent = '💀';
    document.getElementById('bsHit').disabled = true;
    const win = Math.round(bossState.bet * bossState.mul * 2);
    if (bossState.cur === 'fp') points += win; else stars += win;
    updateBalance();
    document.getElementById('bsCash').disabled = true;
    bossMsg(`🏆 Босс повержен! +${win} ${bossState.cur === 'fp' ? 'FP' : '⭐'}`);
    winSound(); haptic('medium'); confetti(40); tryDrop();
  }
}
function bossCashout(){
  if (!bossState || bossState.over || bossState.mul <= 1) return;
  const win = Math.round(bossState.bet * bossState.mul);
  if (bossState.cur === 'fp') points += win; else stars += win;
  updateBalance(); bossState.over = true;
  document.getElementById('bsHit').disabled = true;
  document.getElementById('bsCash').disabled = true;
  bossMsg(`✅ Забрал ${win} ${bossState.cur === 'fp' ? 'FP' : '⭐'}`);
  winSound(); haptic('medium'); confetti(30); tryDrop();
}
function bossMsg(t){ document.getElementById('bsMsg').textContent = t; }
function portalHTML(){
  return `
    <div class="row"><select id="ptCur"><option value="fp">FP</option><option value="star">⭐</option></select></div>
    <div class="row"><input id="ptBet" type="number" min="1" value="10" placeholder="Ставка"></div>
    <button onclick="startPortal()">🌀 Открыть портал</button>
    <div style="text-align:center;margin:20px 0">
      <div id="ptEmoji" style="font-size:70px">🌀</div>
      <div id="ptRes" style="font-size:24px;font-weight:900;color:#7a5cff">—</div>
    </div>
    <p class="msg" id="ptMsg"></p>`;
}
function startPortal(){
  const cur = document.getElementById('ptCur').value;
  const bet = Number(document.getElementById('ptBet').value);
  if (!Number.isInteger(bet) || bet < 1) return portalMsg('Ставка целым числом > 0');
  if (cur === 'fp'){ if (points < bet) return portalMsg('Недостаточно FP'); points -= bet; }
  else { if (stars < bet) return portalMsg('Недостаточно ⭐'); stars -= bet; }
  updateBalance();
  const rolls = [0, 0.5, 1, 1.5, 2, 3, 5];
  const weights = [40, 20, 15, 12, 8, 4, 1];
  let r = Math.random() * weights.reduce((a,b)=>a+b,0), mul = 0;
  for (let i = 0; i < rolls.length; i++){ r -= weights[i]; if (r <= 0){ mul = rolls[i]; break; } }
  const win = Math.round(bet * mul);
  if (win > 0){ if (cur === 'fp') points += win; else stars += win; updateBalance(); }
  document.getElementById('ptEmoji').textContent = mul > 0 ? '✨' : '🕳️';
  document.getElementById('ptRes').textContent = mul > 0 ? `x${mul} → +${win} ${cur === 'fp' ? 'FP' : '⭐'}` : 'x0 — ставка сгорела';
  portalMsg(mul > 0 ? 'Портал вернул выигрыш!' : 'Портал ничего не вернул...');
  if (mul > 0){ winSound(); confetti(30); if (mul >= 2) tryDrop(); }
  else loseSound();
}
function portalMsg(t){ document.getElementById('ptMsg').textContent = t; }
let towerState = null;
function towerHTML(){
  return `
    <div class="row"><select id="twCur"><option value="fp">FP</option><option value="star">⭐</option></select></div>
    <div class="row"><input id="twBet" type="number" min="1" value="10" placeholder="Ставка"></div>
    <button id="twStart" onclick="startTower()">🏗️ Начать</button>
    <div style="text-align:center;margin:20px 0">
      <div id="twFloor" style="font-size:40px">🏢</div>
      <div id="twMul" style="font-size:32px;font-weight:900;color:#29d3f5">x1.00</div>
      <div class="small" id="twFloorText">Этаж: 0</div>
    </div>
    <button id="twUp" onclick="towerUp()" disabled>⬆️ Подняться</button>
    <button id="twCash" onclick="towerCashout()" disabled>Забрать</button>
    <p class="msg" id="twMsg"></p>`;
}
function startTower(){
  const cur = document.getElementById('twCur').value;
  const bet = Number(document.getElementById('twBet').value);
  if (!Number.isInteger(bet) || bet < 1) return towerMsg('Ставка целым числом > 0');
  if (cur === 'fp'){ if (points < bet) return towerMsg('Недостаточно FP'); points -= bet; }
  else { if (stars < bet) return towerMsg('Недостаточно ⭐'); stars -= bet; }
  updateBalance();
  towerState = { cur, bet, floor: 0, mul: 1, over: false };
  document.getElementById('twStart').disabled = true;
  document.getElementById('twUp').disabled = false;
  document.getElementById('twCash').disabled = true;
  document.getElementById('twFloorText').textContent = 'Этаж: 0';
  document.getElementById('twMul').textContent = 'x1.00';
  document.getElementById('twMsg').textContent = '';
  beep(300,0.08);
}
function towerUp(){
  if (!towerState || towerState.over) return;
  const chance = Math.max(0.3, 0.8 - towerState.floor * 0.05);
  if (Math.random() < chance){
    towerState.floor++;
    towerState.mul = Math.round((towerState.mul + 0.3 + towerState.floor * 0.1) * 100) / 100;
    document.getElementById('twFloorText').textContent = `Этаж: ${towerState.floor}`;
    document.getElementById('twMul').textContent = `x${towerState.mul.toFixed(2)}`;
    document.getElementById('twCash').disabled = false;
    beep(500 + towerState.floor * 40, 0.05); haptic('light');
  } else {
    towerState.over = true;
    document.getElementById('twUp').disabled = true;
    document.getElementById('twCash').disabled = true;
    document.getElementById('twStart').disabled = false;
    towerMsg(`💥 Упал на этаже ${towerState.floor + 1}`);
    loseSound(); haptic('heavy');
  }
}
function towerCashout(){
  if (!towerState || towerState.over || towerState.floor === 0) return;
  const win = Math.round(towerState.bet * towerState.mul);
  if (towerState.cur === 'fp') points += win; else stars += win;
  updateBalance(); towerState.over = true;
  document.getElementById('twStart').disabled = false;
  document.getElementById('twUp').disabled = true;
  document.getElementById('twCash').disabled = true;
  towerMsg(`✅ Забрал ${win} ${towerState.cur === 'fp' ? 'FP' : '⭐'}`);
  winSound(); haptic('medium'); confetti(30); tryDrop();
}
function towerMsg(t){ document.getElementById('twMsg').textContent = t; }
const DROP_TABLE = [
  { rarity:'common',    chance:70,   emoji:'🔹', name:'Обычный значок',   value:5   },
  { rarity:'uncommon',  chance:20,   emoji:'🟢', name:'Зелёный кристалл', value:15  },
  { rarity:'rare',      chance:7,    emoji:'💎', name:'Алмаз',            value:40  },
  { rarity:'epic',      chance:2.5,  emoji:'🐻', name:'Медвежонок',       value:120 },
  { rarity:'legendary', chance:0.5,  emoji:'👑', name:'Золотая корона',   value:500 }
];
const DROP_CHANCE = 5, WITHDRAW_COST = 25;
let inventory = JSON.parse(localStorage.getItem('fleneksInventory') || '[]');
let withdrawRequests = JSON.parse(localStorage.getItem('fleneksWithdrawals') || '[]');
function saveInventory(){
  localStorage.setItem('fleneksInventory', JSON.stringify(inventory));
  localStorage.setItem('fleneksWithdrawals', JSON.stringify(withdrawRequests));
}
function getRarityColor(r){
  return { common:'#9e9e9e', uncommon:'#4caf50', rare:'#29b6f6', epic:'#b388ff', legendary:'#ffd54f' }[r] || '#b388ff';
}
function rollDrop(){
  if (Math.random() * 100 > DROP_CHANCE) return null;
  const total = DROP_TABLE.reduce((s,d)=>s+d.chance,0);
  let r = Math.random() * total;
  for (const d of DROP_TABLE){ r -= d.chance; if (r <= 0) return { ...d, uid: Date.now() + Math.random().toString(36).slice(2,6) }; }
  return null;
}
function showDropToast(drop){
  const el = document.createElement('div'); el.className = 'drop-toast';
  el.style.borderColor = getRarityColor(drop.rarity);
  el.innerHTML = `<div class="de">${drop.emoji}</div><div class="dn">${drop.name}</div><div class="dr" style="color:${getRarityColor(drop.rarity)}">${drop.rarity}</div>`;
  document.body.appendChild(el); setTimeout(()=>el.remove(), 2200);
}
function tryDrop(){
  const drop = rollDrop(); if (!drop) return;
  inventory.push(drop); saveInventory(); renderInventory();
  showDropToast(drop); winSound(); haptic('medium'); confetti(20);
}
function renderInventory(){
  const grid = document.getElementById('invGrid'), empty = document.getElementById('invEmpty');
  if (!grid) return; grid.innerHTML = '';
  if (!inventory.length){ empty.style.display = 'block'; return; }
  empty.style.display = 'none';
  inventory.forEach(item => {
    const card = document.createElement('div');
    card.className = `inv-card ${item.rarity}`;
    card.innerHTML = `
      <div class="inv-emoji">${item.emoji}</div>
      <div class="inv-name">${item.name}</div>
      <div class="inv-rarity">${item.rarity}</div>
      <div class="inv-value">≈ ${item.value} FP</div>
      <button onclick="sellItem('${item.uid}')">Продать за ${item.value} FP</button>
      <button class="withdraw" onclick="requestWithdraw('${item.uid}')">📤 Вывести (${WITHDRAW_COST} ⭐)</button>`;
    grid.appendChild(card);
  });
  renderWithdrawals();
}
function sellItem(uid){
  const idx = inventory.findIndex(i => i.uid === uid); if (idx < 0) return;
  const item = inventory[idx]; points += item.value; inventory.splice(idx, 1);
  saveInventory(); updateBalance(); renderInventory();
  beep(700,0.1); haptic('light');
}
async function requestWithdraw(uid){
  const idx = inventory.findIndex(i => i.uid === uid); if (idx < 0) return;
  if (withdrawRequests.some(r => r.uid === uid && r.status === 'pending')){
    showDropToast({ emoji:'⏳', name:'Заявка уже создана', rarity:'pending' }); return;
  }
  if (stars < WITHDRAW_COST){
    showDropToast({ emoji:'⭐', name:`Нужно ${WITHDRAW_COST} ⭐`, rarity:'pending' });
    beep(220,0.2,'sawtooth'); return;
  }
  stars -= WITHDRAW_COST; updateBalance();
  const item = inventory[idx];
  withdrawRequests.push({ uid: item.uid, name: item.name, emoji: item.emoji, rarity: item.rarity, status:'pending', createdAt: Date.now(), cost: WITHDRAW_COST });
  saveInventory(); renderWithdrawals();
  showDropToast({ emoji:'📤', name:`Заявка создана (−${WITHDRAW_COST} ⭐)`, rarity:'pending' });
  haptic('medium');
}
function renderWithdrawals(){
  const box = document.getElementById('withdrawList'); if (!box) return;
  if (!withdrawRequests.length){ box.innerHTML = '<p class="small">Заявок пока нет.</p>'; return; }
  box.innerHTML = '';
  withdrawRequests.slice().reverse().forEach(r => {
    const div = document.createElement('div'); div.className = `withdraw-item ${r.status}`;
    const label = r.status === 'pending' ? '⏳ Ожидает обработки' : '✅ Выведено';
    div.innerHTML = `${r.emoji} <strong>${r.name}</strong> — ${label}<br><span class="small">${new Date(r.createdAt).toLocaleString()} · −${r.cost || WITHDRAW_COST} ⭐</span>`;
    box.appendChild(div);
  });
}
const TASKS = [{ id:'subscribe_tg', title:'📢 Подписаться на FleneksBear', desc:'Зайди в Telegram-канал @fleneksbear и подпишись.', link:'https://t.me/fleneksbear', reward:5, rewardType:'star' }];
let taskStates = JSON.parse(localStorage.getItem('fleneksTasks') || '{}');
function saveTasks(){ localStorage.setItem('fleneksTasks', JSON.stringify(taskStates)); }
function renderTasks(){
  const box = document.getElementById('tasksList'); if (!box) return; box.innerHTML = '';
  TASKS.forEach(t => {
    const state = taskStates[t.id] || 'new';
    const card = document.createElement('div'); card.className = 'task-card' + (state === 'done' ? ' done' : '');
    let btnHtml = '';
    if (state === 'new') btnHtml = `<button onclick="openTask('${t.id}')">Открыть</button>`;
    else if (state === 'opened') btnHtml = `<button onclick="completeTask('${t.id}')">✅ Проверить</button>`;
    else btnHtml = `<button class="done" disabled>✅ Выполнено</button>`;
    card.innerHTML = `<div class="task-info"><div class="task-title">${t.title}</div><div class="task-desc">${t.desc}</div></div><div style="text-align:right"><div class="task-reward">+${t.reward} ${t.rewardType === 'star' ? '⭐' : 'FP'}</div>${btnHtml}</div>`;
    box.appendChild(card);
  });
}
function openTask(id){
  const t = TASKS.find(x => x.id === id); if (!t) return;
  if (!taskStates[id] || taskStates[id] === 'new'){ taskStates[id] = 'opened'; saveTasks(); }
  try { if (tg && tg.openTelegramLink) tg.openTelegramLink(t.link); else window.open(t.link, '_blank'); }
  catch(e){ window.open(t.link, '_blank'); }
  renderTasks(); showTasksMsg('Подпишись на канал, потом нажми «Проверить».');
}
async function completeTask(id){
  const t = TASKS.find(x => x.id === id); if (!t) return;
  if (taskStates[id] === 'done') return;
  try {
    const res = await fetch('/api/task/check', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'X-Init-Data': tg?.initData || '' },
      body: JSON.stringify({ taskId: id })
    });
    const data = await res.json();
    if (data.ok){
      taskStates[id] = 'done'; saveTasks();
      if (t.rewardType === 'star') stars += t.reward; else points += t.reward;
      updateBalance(); renderTasks();
      showTasksMsg(`🎉 Задание выполнено! +${t.reward} ${t.rewardType === 'star' ? '⭐' : 'FP'}`);
      winSound(); haptic('medium'); confetti(30);
    } else {
      showTasksMsg('Ты ещё не подписан на @fleneksbear. Подпишись и нажми «Проверить» снова.');
    }
  } catch(e){
    showTasksMsg('Сервер недоступен. Проверка подписки работает после деплоя server.js.');
  }
}
function showTasksMsg(text){ const el = document.getElementById('tasksMsg'); if (el) el.textContent = text; }
updateBalance(); renderInventory(); renderWithdrawals(); renderTasks(); renderFreeCasesLeft();
</script>
</body>
</html>
