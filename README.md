<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Космический рудник 2.0</title>
<style>
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  body {
    margin: 0; padding: 0;
    background: radial-gradient(circle at 50% 20%, #1b2735, #090a0f);
    color: #fff;
    font-family: -apple-system, 'Segoe UI', Roboto, sans-serif;
    display: flex; flex-direction: column;
    align-items: center;
    min-height: 100vh;
    user-select: none;
    overflow-x: hidden;
    padding-bottom: 70px;
  }
  h1 { font-size: 1.1rem; margin: 10px 0 2px; color: #8ecae6; font-weight: 600; }
  #score {
    font-size: 1.9rem; font-weight: 800;
    color: #ffd166;
    text-shadow: 0 0 20px rgba(255,209,102,.6);
    margin-bottom: 2px;
  }
  #perSec { font-size: .8rem; color: #8ecae6; margin-bottom: 6px; }
  #tokensBar {
    font-size: .85rem; color: #c77dff; margin-bottom: 8px;
    font-weight: 600;
  }
  #ore {
    width: 150px; height: 150px;
    border-radius: 50%;
    background: radial-gradient(circle at 35% 30%, #6fc3ff, #1e6fa8 60%, #0d3b5c);
    box-shadow: 0 0 40px rgba(111,195,255,.6), inset 0 -10px 25px rgba(0,0,0,.5);
    display: flex; align-items: center; justify-content: center;
    font-size: 3.5rem;
    cursor: pointer;
    transition: transform .08s ease;
    margin: 4px 0 12px;
    touch-action: manipulation;
  }
  #ore:active { transform: scale(0.92); }
  .float {
    position: absolute; pointer-events: none;
    font-weight: 700; color: #ffd166;
    animation: floatUp 0.8s ease-out forwards;
    font-size: 1.3rem;
    z-index: 100;
  }
  @keyframes floatUp {
    from { opacity: 1; transform: translateY(0); }
    to { opacity: 0; transform: translateY(-70px) scale(1.2); }
  }
  .panel {
    width: 100%; max-width: 480px;
    padding: 0 12px 12px;
    display: flex; flex-direction: column; gap: 8px;
  }
  .item {
    display: flex; align-items: center; justify-content: space-between;
    background: rgba(255,255,255,.07);
    border: 1px solid rgba(142,202,230,.25);
    border-radius: 12px;
    padding: 10px 14px;
    cursor: pointer;
    transition: background .15s;
  }
  .item:active { background: rgba(255,255,255,.15); }
  .item.disabled { opacity: .4; cursor: not-allowed; }
  .item .info { text-align: left; }
  .item .name { font-weight: 600; font-size: .9rem; }
  .item .desc { font-size: .72rem; color: #8ecae6; }
  .item .cost { font-weight: 700; color: #ffd166; font-size: .9rem; white-space: nowrap; }
  .item .count {
    background: #ffd166; color: #111;
    border-radius: 50%;
    min-width: 24px; height: 24px;
    display: flex; align-items: center; justify-content: center;
    font-weight: 800; font-size: .8rem;
    margin-right: 10px;
  }
  .item.token .cost { color: #c77dff; }
  .item.token .count { background: #c77dff; }
  .item.maxed { opacity: .55; }
  .item.maxed .cost { color: #6c757d; }

  /* нижняя навигация */
  #nav {
    position: fixed; bottom: 0; left: 0; right: 0;
    display: flex;
    background: #0d1117;
    border-top: 1px solid rgba(142,202,230,.25);
    z-index: 50;
  }
  #nav button {
    flex: 1;
    background: transparent;
    border: none;
    color: #8ecae6;
    padding: 10px 4px;
    font-size: .75rem;
    font-weight: 600;
    cursor: pointer;
  }
  #nav button.active { color: #ffd166; background: rgba(255,209,102,.1); }
  #nav button span { display:block; font-size: 1.2rem; margin-bottom:2px; }

  /* престиж */
  #prestigeInfo { font-size: .85rem; color: #c77dff; margin-bottom: 8px; text-align:center; }
  #prestigeBtn {
    background: linear-gradient(135deg, #7b2cbf, #c77dff);
    color: #fff;
    border: none;
    border-radius: 12px;
    padding: 12px 20px;
    font-size: .95rem;
    font-weight: 700;
    cursor: pointer;
    margin: 10px 0;
    width: 100%;
  }
  #prestigeBtn:disabled { opacity: .4; cursor: not-allowed; }

  /* достижения */
  .ach {
    display: flex; align-items: center; gap: 10px;
    background: rgba(255,255,255,.05);
    border: 1px solid rgba(142,202,230,.2);
    border-radius: 10px;
    padding: 8px 12px;
    font-size: .8rem;
  }
  .ach.unlocked {
    background: rgba(255,209,102,.12);
    border-color: rgba(255,209,102,.5);
  }
  .ach .icon { font-size: 1.4rem; }
  .ach .text { flex: 1; }
  .ach .text .title { font-weight: 600; }
  .ach .text .desc { font-size: .7rem; color: #8ecae6; }
  .ach .check { color: #ffd166; font-weight: 800; }

  /* уведомление */
  #toast {
    position: fixed; top: 12px; left: 50%; transform: translateX(-50%) translateY(-100px);
    background: rgba(255,209,102,.95); color: #111;
    padding: 10px 18px; border-radius: 10px;
    font-weight: 700; font-size: .85rem;
    transition: transform .3s ease;
    z-index: 200;
    max-width: 90%;
    text-align: center;
  }
  #toast.show { transform: translateX(-50%) translateY(0); }

  .hidden { display: none !important; }
  .section-title { font-size: .85rem; color: #8ecae6; margin: 8px 0 4px; font-weight: 600; text-align:left; }
</style>
</head>
<body>
  <h1>🚀 Космический рудник 2.0</h1>
  <div id="score">0</div>
  <div id="perSec">0 руды/сек</div>
  <div id="tokensBar">✨ Токены престижа: 0</div>
  <div id="ore">💎</div>

  <!-- Основная вкладка -->
  <div id="tabMain" class="panel">
    <div id="shop"></div>
    <button id="prestigeBtn">🔄 Престиж</button>
    <div id="prestigeInfo"></div>
  </div>

  <!-- Вкладка веток прокачки -->
  <div id="tabTree" class="panel hidden">
    <div class="section-title">Ветки прокачки (за токены)</div>
    <div id="tree"></div>
  </div>

  <!-- Вкладка достижений -->
  <div id="tabAch" class="panel hidden">
    <div class="section-title">Достижения</div>
    <div id="achList"></div>
  </div>

  <!-- Нижняя навигация -->
  <div id="nav">
    <button data-tab="tabMain" class="active"><span>⛏️</span>Рудник</button>
    <button data-tab="tabTree"><span>🌳</span>Ветки</button>
    <button data-tab="tabAch"><span>🏆</span>Награды</button>
  </div>

  <div id="toast"></div>

<script>
/* ============ ЗВУКИ (Web Audio API) ============ */
let audioCtx = null;
function initAudio(){
  if (!audioCtx) {
    try { audioCtx = new (window.AudioContext || window.webkitAudioContext)(); } catch(e){}
  }
  if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
}
function playTone(freq, dur=0.08, type='sine', vol=0.15){
  if (!audioCtx) return;
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type = type;
  o.frequency.value = freq;
  g.gain.setValueAtTime(vol, audioCtx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
  o.connect(g); g.connect(audioCtx.destination);
  o.start(); o.stop(audioCtx.currentTime + dur);
}
const sfx = {
  click(){ playTone(600, 0.06, 'triangle', 0.12); },
  buy(){ playTone(880, 0.1, 'square', 0.1); setTimeout(()=>playTone(1100,0.1,'square',0.1), 70); },
  prestige(){ playTone(300,0.15,'sawtooth',0.12); setTimeout(()=>playTone(450,0.15,'sawtooth',0.12),100); setTimeout(()=>playTone(600,0.2,'sawtooth',0.12),200); },
  achievement(){ playTone(700,0.1,'sine',0.15); setTimeout(()=>playTone(900,0.1,'sine',0.15),90); setTimeout(()=>playTone(1200,0.18,'sine',0.15),180); },
  error(){ playTone(180,0.12,'sawtooth',0.1); }
};
// инициализация звука по первому касанию
document.addEventListener('pointerdown', initAudio, { once:true });

/* ============ ДАННЫЕ ============ */
const ORE_ICON = '💎';

const items = [
  { id:'pick',  name:'Кирка',              desc:'+1 руды за клик',        baseCost:15,    gain:1,   type:'click' },
  { id:'drone', name:'Дрон',               desc:'+1 руды/сек',            baseCost:50,    gain:1,   type:'auto'  },
  { id:'drill', name:'Бур',                desc:'+5 руды/сек',            baseCost:300,   gain:5,   type:'auto'  },
  { id:'ship',  name:'Корабль',            desc:'+25 руды/сек',           baseCost:1500,  gain:25,  type:'auto'  },
  { id:'mine',  name:'Орбитальная шахта',  desc:'+150 руды/сек',          baseCost:8000,  gain:150, type:'auto'  },
  { id:'core',  name:'Ядро планеты',       desc:'+1000 руды/сек',         baseCost:50000, gain:1000,type:'auto'  },
];

// Ветки прокачки (за токены)
const tree = [
  { id:'powerClick', name:'Сила клика',    desc:'+50% к силе клика за уровень', max:20, baseCost:1, costMult:1.6 },
  { id:'autoBoost',  name:'Автоматизация', desc:'+25% к доходу в секунду за уровень', max:20, baseCost:1, costMult:1.6 },
  { id:'offline',    name:'Оффлайн-доход', desc:'+10% к оффлайн-доходу за уровень', max:10, baseCost:2, costMult:2 },
  { id:'lucky',      name:'Удача',         desc:'Шанс +5% на критический клик (×5) за уровень', max:10, baseCost:2, costMult:2 },
  { id:'discount',   name:'Скидки',        desc:'-3% к цене апгрейдов за уровень', max:10, baseCost:3, costMult:2.2 },
];

// Достижения
const achievements = [
  { id:'firstClick',  name:'Первый клик',        desc:'Сделать первый клик',              icon:'👆', reward:'+10 руды',           check:s=>s.stats.clicks>=1,           rewardFn:s=>{s.score+=10;} },
  { id:'click100',    name:'Сто кликов',         desc:'Сделать 100 кликов',               icon:'💪', reward:'+100 руды',          check:s=>s.stats.clicks>=100,         rewardFn:s=>{s.score+=100;} },
  { id:'click1000',   name:'Тысяча кликов',      desc:'Сделать 1000 кликов',              icon:'🔥', reward:'+1000 руды',         check:s=>s.stats.clicks>=1000,        rewardFn:s=>{s.score+=1000;} },
  { id:'score1k',     name:'Первая тысяча',      desc:'Накопить 1000 руды',               icon:'💰', reward:'+1 токен',           check:s=>s.stats.maxScore>=1000,      rewardFn:s=>{s.tokens+=1;} },
  { id:'score100k',   name:'Богач',              desc:'Накопить 100 000 руды',            icon:'💎', reward:'+2 токена',          check:s=>s.stats.maxScore>=100000,    rewardFn:s=>{s.tokens+=2;} },
  { id:'score10m',    name:'Магнат',             desc:'Накопить 10 000 000 руды',         icon:'👑', reward:'+5 токенов',         check:s=>s.stats.maxScore>=10000000,  rewardFn:s=>{s.tokens+=5;} },
  { id:'firstBuy',    name:'Первая покупка',     desc:'Купить любой апгрейд',             icon:'🛒', reward:'+50 руды',           check:s=>s.stats.buys>=1,             rewardFn:s=>{s.score+=50;} },
  { id:'buy10',       name:'Шопоголик',          desc:'Купить 10 апгрейдов',              icon:'🛍️', reward:'+500 руды',          check:s=>s.stats.buys>=10,            rewardFn:s=>{s.score+=500;} },
  { id:'firstPrestige',name:'Первый престиж',    desc:'Совершить первый престиж',         icon:'🔄', reward:'+3 токена',          check:s=>s.stats.prestiges>=1,        rewardFn:s=>{s.tokens+=3;} },
  { id:'prestige5',   name:'Мастер перерождений',desc:'Совершить 5 престижей',            icon:'♻️', reward:'+10 токенов',        check:s=>s.stats.prestiges>=5,        rewardFn:s=>{s.tokens+=10;} },
  { id:'drone10',     name:'Рой дронов',         desc:'Купить 10 дронов',                 icon:'🤖', reward:'+200 руды',          check:s=>(s.counts.drone||0)>=10,     rewardFn:s=>{s.score+=200;} },
  { id:'allItems',    name:'Коллекционер',       desc:'Купить хотя бы по 1 каждого апгрейда', icon:'🏆', reward:'+5 токенов',      check:s=>items.every(it=>(s.counts[it.id]||0)>=1), rewardFn:s=>{s.tokens+=5;} },
];

/* ============ СОСТОЯНИЕ ============ */
let state = {
  score: 0,
  tokens: 0,
  counts: {},
  treeLevels: {},
  achievements: {},
  stats: { clicks:0, buys:0, prestiges:0, maxScore:0, totalEarned:0, playTime:0 },
  lastSeen: Date.now(),
};

function load(){
  try {
    const saved = JSON.parse(localStorage.getItem('clickerSave2') || '{}');
    if (saved && typeof saved === 'object') {
      state = Object.assign(state, saved);
      state.stats = Object.assign({ clicks:0, buys:0, prestiges:0, maxScore:0, totalEarned:0, playTime:0 }, saved.stats || {});
      state.counts = saved.counts || {};
      state.treeLevels = saved.treeLevels || {};
      state.achievements = saved.achievements || {};
    }
  } catch(e){}
}
function save(){
  state.lastSeen = Date.now();
  localStorage.setItem('clickerSave2', JSON.stringify(state));
}
load();

/* ============ ХЕЛПЕРЫ ============ */
function itemCount(id){ return state.counts[id] || 0; }
function treeLevel(id){ return state.treeLevels[id] || 0; }
function itemCost(item){
  const disc = 1 - 0.03 * treeLevel('discount');
  return Math.floor(item.baseCost * Math.pow(1.15, itemCount(item.id)) * Math.max(0.1, disc));
}
function treeCost(node){
  return Math.floor(node.baseCost * Math.pow(node.costMult, treeLevel(node.id)));
}
function perSec(){
  let total = 0;
  items.forEach(it => {
    if (it.type === 'auto') total += it.gain * itemCount(it.id);
  });
  return total * (1 + 0.25 * treeLevel('autoBoost'));
}
function clickValue(){
  let base = 1 + items.find(i=>i.id==='pick').gain * itemCount('pick');
  return base * (1 + 0.5 * treeLevel('powerClick'));
}
function critChance(){ return 0.05 * treeLevel('lucky'); }
function format(n){
  if (n >= 1e12) return (n/1e12).toFixed(2)+' трлн';
  if (n >= 1e9)  return (n/1e9).toFixed(2)+' млрд';
  if (n >= 1e6)  return (n/1e6).toFixed(2)+' млн';
  if (n >= 1e3)  return (n/1e3).toFixed(2)+' тыс.';
  return Math.floor(n).toString();
}

/* ============ ПРЕСТИЖ ============ */
function prestigeGain(){
  // 1 токен за каждые 1 млн заработанной руды (суммарно за текущий забег)
  // используем maxScore как приближение прогресса
  return Math.floor(Math.pow(state.stats.maxScore / 1e6, 0.5));
}
function canPrestige(){ return prestigeGain() >= 1; }
function doPrestige(){
  const gain = prestigeGain();
  if (gain < 1) { sfx.error(); return; }
  if (!confirm(`Совершить престиж? Получишь ${gain} ✨ токенов.\nРуда, апгрейды и прогресс сбросятся (кроме токенов, веток и достижений).`)) return;
  state.tokens += gain;
  state.stats.prestiges += 1;
  state.score = 0;
  state.counts = {};
  state.stats.maxScore = 0;
  sfx.prestige();
  toast(`✨ Престиж! +${gain} токенов`);
  save();
  update();
}

/* ============ ПОКУПКА ============ */
function buy(it){
  const cost = itemCost(it);
  if (state.score < cost) { sfx.error(); return; }
  state.score -= cost;
  state.counts[it.id] = (state.counts[it.id] || 0) + 1;
  state.stats.buys += 1;
  sfx.buy();
  save();
  update();
}
function buyTree(node){
  const lvl = treeLevel(node.id);
  if (lvl >= node.max) { sfx.error(); return; }
  const cost = treeCost(node);
  if (state.tokens < cost) { sfx.error(); return; }
  state.tokens -= cost;
  state.treeLevels[node.id] = lvl + 1;
  sfx.buy();
  save();
  update();
}

/* ============ КЛИК ============ */
const oreEl = document.getElementById('ore');
function doClick(e){
  let val = clickValue();
  let crit = false;
  if (Math.random() < critChance()) { val *= 5; crit = true; }
  state.score += val;
  state.stats.clicks += 1;
  state.stats.maxScore = Math.max(state.stats.maxScore, state.score);
  showFloat((crit?'КРИТ! +':'+') + format(val), e.clientX, e.clientY, crit);
  sfx.click();
  if (crit) sfx.achievement();
  save();
  update();
  checkAchievements();
}
oreEl.addEventListener('click', doClick);

function showFloat(text, x, y, crit){
  const el = document.createElement('div');
  el.className = 'float';
  el.textContent = text;
  el.style.left = (x - 20) + 'px';
  el.style.top = (y - 30) + 'px';
  if (crit) { el.style.color = '#ff5d8f'; el.style.fontSize = '1.6rem'; }
  document.body.appendChild(el);
  setTimeout(()=>el.remove(), 800);
}

/* ============ ДОСТИЖЕНИЯ ============ */
function checkAchievements(){
  achievements.forEach(a => {
    if (state.achievements[a.id]) return;
    if (a.check(state)) {
      state.achievements[a.id] = true;
      a.rewardFn(state);
      sfx.achievement();
      toast(`🏆 Достижение: ${a.name} — ${a.reward}`);
      save();
    }
  });
}
function renderAchievements(){
  const el = document.getElementById('achList');
  el.innerHTML = '';
  achievements.forEach(a => {
    const unlocked = !!state.achievements[a.id];
    const div = document.createElement('div');
    div.className = 'ach' + (unlocked ? ' unlocked' : '');
    div.innerHTML = `
      <div class="icon">${unlocked ? a.icon : '🔒'}</div>
      <div class="text">
        <div class="title">${a.name}</div>
        <div class="desc">${a.desc} · <span style="color:#ffd166">${a.reward}</span></div>
      </div>
      ${unlocked ? '<div class="check">✓</div>' : ''}
    `;
    el.appendChild(div);
  });
}

/* ============ РЕНДЕР ============ */
function renderShop(){
  const shopEl = document.getElementById('shop');
  shopEl.innerHTML = '';
  items.forEach(it => {
    const cost = itemCost(it);
    const can = state.score >= cost;
    const div = document.createElement('div');
    div.className = 'item' + (can ? '' : ' disabled');
    div.innerHTML = `
      <div style="display:flex;align-items:center;">
        <div class="count">${itemCount(it.id)}</div>
        <div class="info">
          <div class="name">${it.name}</div>
          <div class="desc">${it.desc}</div>
        </div>
      </div>
      <div class="cost">${format(cost)} ${ORE_ICON}</div>
    `;
    div.onclick = () => buy(it);
    shopEl.appendChild(div);
  });
}

function renderTree(){
  const el = document.getElementById('tree');
  el.innerHTML = '';
  tree.forEach(node => {
    const lvl = treeLevel(node.id);
    const maxed = lvl >= node.max;
    const cost = treeCost(node);
    const can = state.tokens >= cost && !maxed;
    const div = document.createElement('div');
    div.className = 'item token' + (can ? '' : ' disabled') + (maxed ? ' maxed' : '');
    div.innerHTML = `
      <div style="display:flex;align-items:center;">
        <div class="count">${lvl}/${node.max}</div>
        <div class="info">
          <div class="name">${node.name}</div>
          <div class="desc">${node.desc}</div>
        </div>
      </div>
      <div class="cost">${maxed ? 'МАКС' : cost + ' ✨'}</div>
    `;
    if (!maxed) div.onclick = () => buyTree(node);
    el.appendChild(div);
  });
}

function renderPrestige(){
  const btn = document.getElementById('prestigeBtn');
  const info = document.getElementById('prestigeInfo');
  const gain = prestigeGain();
  btn.disabled = gain < 1;
  if (gain < 1) {
    info.textContent = `Нужно накопить больше руды. Доступно: 0 ✨`;
  } else {
    info.textContent = `Доступно: ${gain} ✨ токенов`;
  }
}

let lastShopRender = 0;
function update(){
  document.getElementById('score').textContent = format(state.score) + ' ' + ORE_ICON;
  document.getElementById('perSec').textContent = format(perSec()) + ' руды/сек';
  document.getElementById('tokensBar').textContent = `✨ Токены престижа: ${state.tokens}`;
  renderShop();
  renderPrestige();
  renderAchievements();
  renderTree();
}

/* ============ ТОСТ ============ */
let toastTimer = null;
function toast(text){
  const el = document.getElementById('toast');
  el.textContent = text;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(()=>el.classList.remove('show'), 2200);
}

/* ============ ВКЛАДКИ ============ */
document.getElementById('nav').addEventListener('click', e => {
  const btn = e.target.closest('button');
  if (!btn) return;
  const tab = btn.dataset.tab;
  document.querySelectorAll('#nav button').forEach(b=>b.classList.toggle('active', b===btn));
  ['tabMain','tabTree','tabAch'].forEach(id => {
    document.getElementById(id).classList.toggle('hidden', id !== tab);
  });
  initAudio();
});

/* ============ АВТОДОХОД И ОФФЛАЙН ============ */
setInterval(() => {
  const ps = perSec();
  if (ps > 0) {
    const gain = ps / 10;
    state.score += gain;
    state.stats.totalEarned += gain;
    state.stats.maxScore = Math.max(state.stats.maxScore, state.score);
    document.getElementById('score').textContent = format(state.score) + ' ' + ORE_ICON;
    document.getElementById('perSec').textContent = format(ps) + ' руды/сек';
    document.getElementById('tokensBar').textContent = `✨ Токены престижа: ${state.tokens}`;
  }
  state.stats.playTime += 0.1;
}, 100);

// оффлайн-доход при загрузке
(function offline(){
  const now = Date.now();
  const elapsed = Math.min((now - (state.lastSeen || now)) / 1000, 8 * 3600); // макс 8 часов
  if (elapsed > 60 && perSec() > 0) {
    const offlineMult = 0.5 + 0.1 * treeLevel('offline'); // 50% базово + 10% за уровень
    const gain = perSec() * elapsed * offlineMult;
    if (gain > 0) {
      state.score += gain;
      state.stats.totalEarned += gain;
      state.stats.maxScore = Math.max(state.stats.maxScore, state.score);
      setTimeout(()=>toast(`🌙 Оффлайн-доход: +${format(gain)} руды`), 500);
    }
  }
})();

setInterval(save, 5000);
setInterval(renderAchievements, 2000);
setInterval(renderTree, 1500);

document.getElementById('prestigeBtn').onclick = doPrestige;

update();
checkAchievements();
</script>
</body>
</html># cliker-game
