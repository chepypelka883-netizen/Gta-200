<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>GTA 6 Badman Sandbox 3D</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;user-select:none;-webkit-user-select:none}
html,body{width:100%;height:100%;overflow:hidden;background:#090b12;font-family:system-ui,-apple-system,sans-serif;color:#fff}
#game{position:fixed;inset:0;width:100%;height:100%;display:block}
#hud{position:fixed;top:10px;left:10px;right:10px;display:flex;justify-content:space-between;align-items:flex-start;pointer-events:none;font-size:12px;text-shadow:0 1px 4px #000}
.pill{background:rgba(10,14,24,.68);border:1px solid rgba(255,255,255,.16);backdrop-filter:blur(6px);padding:6px 10px;border-radius:10px;line-height:1.35}
#topRight{display:flex;gap:6px;pointer-events:auto}
#topRight button{background:rgba(10,14,24,.75);color:#fff;border:1px solid rgba(255,255,255,.22);border-radius:8px;padding:6px 9px;font-size:12px}
#toast{position:fixed;top:64px;left:50%;transform:translateX(-50%);background:rgba(0,0,0,.78);border:1px solid #00f0ff;color:#00f0ff;padding:6px 14px;border-radius:999px;font-size:12px;opacity:0;transition:opacity .25s;pointer-events:none;white-space:nowrap}
#controls{position:fixed;left:0;right:0;bottom:0;padding:8px 10px 10px;display:flex;align-items:flex-end;justify-content:space-between;gap:8px;transition:opacity .35s;z-index:10;pointer-events:none}
#controls.hidden{opacity:.04}
#joyWrap{width:96px;height:96px;border-radius:50%;background:rgba(255,255,255,.08);border:1.5px solid rgba(255,255,255,.28);position:relative;flex-shrink:0;pointer-events:auto;touch-action:none}
#joyStick{width:38px;height:38px;border-radius:50%;background:rgba(0,240,255,.75);position:absolute;left:29px;top:29px;box-shadow:0 0 12px #00f0ff}
#btnRow{display:flex;flex-wrap:wrap;justify-content:flex-end;gap:5px;max-width:calc(100% - 106px);pointer-events:auto}
.btn{background:rgba(14,18,30,.78);color:#fff;border:1px solid rgba(255,255,255,.24);border-radius:9px;padding:8px 9px;font-size:11px;font-weight:600;touch-action:none}
.btn:active,.btn.on{background:#00f0ff;color:#051018;border-color:#00f0ff}
#tuneModal{position:fixed;left:50%;bottom:112px;transform:translateX(-50%);background:rgba(10,12,22,.94);border:1px solid #ff2bd6;border-radius:14px;padding:12px;width:min(340px,92vw);display:none;z-index:20;box-shadow:0 0 24px rgba(255,43,214,.35)}
#tuneModal h3{font-size:14px;margin-bottom:8px;color:#ff6be6;display:flex;justify-content:space-between}
.tgrid{display:grid;grid-template-columns:1fr 1fr;gap:6px}
.tgrid button{background:#1b2038;color:#fff;border:1px solid rgba(255,255,255,.2);border-radius:8px;padding:7px;font-size:11px}
</style>
</head>
<body>
<canvas id="game"></canvas>

<div id="hud">
  <div class="pill" id="stats">
    💵 $<span id="money">500</span> | ❤️ <span id="hp">100</span> | ⭐ <span id="stars">0</span><br>
    🥤 Кирики: <span id="snacks">0</span>/10 <span id="fatTag"></span> | 🏁 <span id="raceInfo">Гонка: нет</span>
  </div>
  <div id="topRight">
    <button id="btnDay">🌙 Ночь/День</button>
    <button id="btnFull">⛶</button>
  </div>
</div>

<div id="toast"></div>

<div id="tuneModal">
  <h3>🔧 Тюнинг-центр <button id="closeTune" style="background:none;border:none;color:#fff;font-size:15px">✕</button></h3>
  <div class="tgrid">
    <button data-up="motor">Мотор +1 ($100)</button>
    <button data-up="speed">Макс. скорость ($100)</button>
    <button data-up="susp">Подвеска ($80)</button>
    <button data-up="armor">Прочность ($80)</button>
    <button data-up="nitro">Нитро ($120)</button>
    <button data-up="hydro">Гидравлика ($120)</button>
    <button data-up="neon">Сменить неон ($50)</button>
    <button data-up="veh">Сменить ТС (Бесплатно)</button>
  </div>
</div>

<div id="controls">
  <div id="joyWrap"><div id="joyStick"></div></div>
  <div id="btnRow">
    <button class="btn" id="bGas">ГАЗ</button>
    <button class="btn" id="bAct">СЕСТЬ/ВЫЙТИ</button>
    <button class="btn" id="bNitro">НИТРО</button>
    <button class="btn" id="bJump">ПРЫЖОК/ГИДРО</button>
    <button class="btn" id="bFire">ТОРПЕДА</button>
    <button class="btn" id="bStunt">СТАНТ</button>
    <button class="btn" id="bBelly">НА ПУЗО</button>
    <button class="btn" id="bEat">КИРИКИ</button>
    <button class="btn" id="bTrade">ОБМЕН</button>
    <button class="btn" id="bHouse">ДОМ</button>
    <button class="btn" id="bTune">ТЮНИНГ</button>
    <button class="btn" id="bPhonk">ФОНК</button>
  </div>
</div>

<script src="https://unpkg.com"></script>
<script>
const toastEl = document.getElementById('toast');
let toastT = null;
function toast(msg){
  toastEl.textContent = msg;
  toastEl.style.opacity = 1;
  clearTimeout(toastT);
  toastT = setTimeout(()=> toastEl.style.opacity = 0, 2200);
}

// --- Web Audio API: Фонк (808 + ковбелл + ударные) ---
let audioCtx = null, phonkOn = false, phonkTimer = null, step = 0;
const cowbellNotes = [523.25, 523.25, 622.25, 523.25, 698.46, 622.25, 523.25, 466.16];
function ensureAudio(){
  if(!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  if(audioCtx.state === 'suspended') audioCtx.resume();
}
function playPhonkStep(){
  if(!audioCtx) return;
  const now = audioCtx.currentTime;
  if(step % 4 === 0 || step % 8 === 6){
    const o = audioCtx.createOscillator(), g = audioCtx.createGain();
    o.type = 'triangle';
    o.frequency.setValueAtTime(115, now);
    o.frequency.exponentialRampToValueAtTime(36, now + 0.22);
    g.gain.setValueAtTime(0.45, now);
    g.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
    o.connect(g).connect(audioCtx.destination);
    o.start(now); o.stop(now + 0.27);
  }
  if(step % 4 === 2){
    const buf = audioCtx.createBuffer(1, audioCtx.sampleRate * 0.09, audioCtx.sampleRate);
    const d = buf.getChannelData(0);
    for(let i=0;i<d.length;i++) d[i] = (Math.random()*2-1)*(1-i/d.length);
    const n = audioCtx.createBufferSource(), g = audioCtx.createGain();
    n.buffer = buf; g.gain.value = 0.2;
    n.connect(g).connect(audioCtx.destination); n.start(now);
  }
  const f = cowbellNotes[step % cowbellNotes.length];
  [f, f * 1.49].forEach(freq=>{
    const o = audioCtx.createOscillator(), g = audioCtx.createGain();
    o.type = 'square'; o.frequency.setValueAtTime(freq, now);
    g.gain.setValueAtTime(0.045, now);
    g.gain.exponentialRampToValueAtTime(0.001, now + 0.14);
    o.connect(g).connect(audioCtx.destination);
    o.start(now); o.stop(now + 0.15);
  });
  step++;
}
function togglePhonk(force){
  ensureAudio();
  phonkOn = force !== undefined ? force : !phonkOn;
  document.getElementById('bPhonk').classList.toggle('on', phonkOn);
  clearInterval(phonkTimer);
  if(phonkOn){ phonkTimer = setInterval(playPhonkStep, 175); toast('Фонк включён'); }
  else toast('Фонк выключен');
}

// --- Сцена Three.js ---
const renderer = new THREE.WebGLRenderer({canvas:document.getElementById('game'), antialias:true});
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.shadowMap.enabled = true;

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x0b1022);
scene.fog = new THREE.FogExp2(0x0b1022, 0.0036);

const camera = new THREE.PerspectiveCamera(62, innerWidth/innerHeight, 0.2, 600);
const hemi = new THREE.HemisphereLight(0x88b4ff, 0x1a1428, 0.75);
scene.add(hemi);
const sun = new THREE.DirectionalLight(0xfff1d6, 0.9);
sun.position.set(80, 120, 60);
sun.castShadow = true;
scene.add(sun);

// Земля города (y = 0) и огромная пещера подо всей картой (y = -18)
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(420, 420),
  new THREE.MeshStandardMaterial({color:0x1f2433, roughness:0.9})
);
ground.rotation.x = -Math.PI/2;
ground.receiveShadow = true;
scene.add(ground);

const caveFloor = new THREE.Mesh(
  new THREE.PlaneGeometry(400, 400),
  new THREE.MeshStandardMaterial({color:0x120d22, roughness:0.8})
);
caveFloor.rotation.x = -Math.PI/2;
caveFloor.position.y = -18;
scene.add(caveFloor);

// Неоновые колонны в пещере + 3 выезда (пандусы)
const neonColors = [0x00f0ff, 0xff2bd6, 0x39ff14, 0xffaa00];
for(let i=0;i<16;i++){
  const ang = (i/16)*Math.PI*2;
  const col = neonColors[i % neonColors.length];
  const pillar = new THREE.Mesh(
    new THREE.BoxGeometry(2.2, 17, 2.2),
    new THREE.MeshStandardMaterial({color:0x1b1630, emissive:col, emissiveIntensity:0.65})
  );
  pillar.position.set(Math.cos(ang)*65, -9.5, Math.sin(ang)*65);
  scene.add(pillar);
}
[[40,0],[ -70,50],[0,-85]].forEach(([rx,rz])=>{
  const ramp = new THREE.Mesh(
    new THREE.BoxGeometry(10, 1.2, 46),
    new THREE.MeshStandardMaterial({color:0x2c334a, emissive:0x00f0ff, emissiveIntensity:0.2})
  );
  ramp.position.set(rx, -9, rz);
  ramp.rotation.x = 0.4;
  scene.add(ramp);
});

// Здания города
for(let i=0;i<36;i++){
  const x = (Math.random()-0.5)*300, z = (Math.random()-0.5)*300;
  if(Math.hypot(x,z) < 34) continue;
  const h = 10 + Math.random()*32;
  const b = new THREE.Mesh(
    new THREE.BoxGeometry(10+Math.random()*8, h, 10+Math.random()*8),
    new THREE.MeshStandardMaterial({color:0x232942, roughness:0.7})
  );
  b.position.set(x, h/2, z);
  b.castShadow = true;
  scene.add(b);
}

// Подъёмный дом (Бэтмобиль стоит внутри и НЕ выпрыгивает сам)
const house = new THREE.Mesh(
  new THREE.BoxGeometry(16, 9, 14),
  new THREE.MeshStandardMaterial({color:0x3c435c, emissive:0x15192b})
);
house.position.set(-18, 4.5, -14);
scene.add(house);
let houseRaised = false;

// Автомастерская рядом со спавном с опускающимися воротами под фонк
const garageGate = new THREE.Mesh(
  new THREE.BoxGeometry(10, 6, 0.8),
  new THREE.MeshStandardMaterial({color:0x161925, emissive:0xff2bd6, emissiveIntensity:0.45})
);
garageGate.position.set(16, 3, -12);
scene.add(garageGate);
let gateOpen = false;

// Воздушные кольца
const rings = [];
for(let i=0;i<6;i++){
