# Cube_game
Lighting cube_game with animation 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Rubik’s Cube • Full Body + Lighting</title>
<style>
  :root{ --neo:#00ffff; --fg:#eaffff; --glass:rgba(0,18,22,.35); }
  *{ box-sizing:border-box }
  html,body{ height:100% }
  body{
    margin:0; font-family:Inter,system-ui,Segoe UI,Arial;
    color:var(--fg);
    background: radial-gradient(1200px 600px at 50% 15%, #0a1a1d 0%, #05090b 38%, #000 100%);
    overflow:hidden;
  }

  /* ===== Start Screen ===== */
  #startScreen{
    position:fixed; inset:0; display:flex; flex-direction:column;
    align-items:center; justify-content:center; gap:18px; text-align:center; padding:24px;
    background:
      radial-gradient(900px 420px at 50% 20%, rgba(0,255,255,.09), transparent 60%),
      radial-gradient(700px 320px at 50% 80%, rgba(0,255,255,.06), transparent 60%);
  }
  .brand{ font-weight:800; letter-spacing:.4px; color:var(--neo);
          text-shadow:0 0 18px rgba(0,255,255,.55);
          font-size:clamp(28px,5.5vw,46px); }
  .tag{ opacity:.85 }
  .btn{
    padding:12px 20px; border:2px solid var(--neo); color:var(--neo); background:transparent;
    border-radius:14px; font-weight:700; letter-spacing:.2px; cursor:pointer;
    transition:transform .18s ease, box-shadow .18s ease, background .18s ease, color .18s ease;
    box-shadow:0 0 10px rgba(0,255,255,.28);
  }
  .btn:hover{ background:var(--neo); color:#012; transform:translateY(-1px) scale(1.02);
              box-shadow:0 0 26px rgba(0,255,255,.55); }
  .btn:active{ transform:translateY(1px) scale(.98) }
  .pulse{ animation:pulse 1.6s infinite ease-in-out }
  @keyframes pulse{
    0%{ box-shadow:0 0 8px rgba(0,255,255,.25) }
    100%{ box-shadow:0 0 24px rgba(0,255,255,.55) }
  }

  /* ===== Game Screen ===== */
  #gameScreen{ position:fixed; inset:0; display:none; }
  #hud{
    position:fixed; top:12px; left:50%; transform:translateX(-50%);
    display:flex; flex-wrap:wrap; gap:8px; padding:10px;
    background:var(--glass); border:1px solid rgba(0,255,255,.22);
    backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px);
    border-radius:16px; box-shadow:0 8px 30px rgba(0,0,0,.35), 0 0 22px rgba(0,255,255,.08) inset;
  }
  .row{ display:flex; gap:8px; flex-wrap:wrap; align-items:center; justify-content:center }
  .btn.small{ padding:8px 12px; border-radius:12px; font-weight:700 }
  .btn.ghost{ color:#bff; border-color:rgba(0,255,255,.35) }
  .btn.ghost:hover{ color:#012 }
  .chip{ padding:8px 12px; border-radius:12px; border:1px solid rgba(0,255,255,.25);
         background:rgba(0,20,22,.35); font-size:.95rem; }
  #footer{ position:fixed; bottom:10px; left:50%; transform:translateX(-50%); opacity:.7; font-size:.82rem }
  canvas{ display:block }
  @media (max-width:520px){ .btn.small{ padding:10px 14px; font-size:1rem } }
</style>
</head>
<body>

<!-- ===== Start Page ===== -->
<section id="startScreen" aria-label="Start">
  <div class="brand">Lighting Rubik’s Cube</div>
  <div class="tag">Full body • Glow stickers • Shuffle & Solve • Mobile ready</div>
  <button id="startBtn" class="btn pulse" aria-label="Start Game">Start Game</button>
</section>

<!-- ===== Game Page ===== -->
<section id="gameScreen" aria-label="Game">
  <div id="hud">
    <div class="row">
      <button class="btn small" id="btnShuffle">Shuffle</button>
      <button class="btn small" id="btnSolve">Solve</button>
      <button class="btn small ghost" id="btnReset">Reset</button>
      <button class="btn small ghost" id="btnSpin">Auto-Rotate</button>
      <button class="btn small ghost" id="btnLight">Lighting+</button>
    </div>
    <div class="row">
      <span class="chip">Moves: <b id="moveCount">0</b></span>
      <div class="row">
        <button class="btn small ghost" data-move="U">U</button>
        <button class="btn small ghost" data-move="U'">U'</button>
        <button class="btn small ghost" data-move="D">D</button>
        <button class="btn small ghost" data-move="D'">D'</button>
        <button class="btn small ghost" data-move="L">L</button>
        <button class="btn small ghost" data-move="L'">L'</button>
        <button class="btn small ghost" data-move="R">R</button>
        <button class="btn small ghost" data-move="R'">R'</button>
        <button class="btn small ghost" data-move="F">F</button>
        <button class="btn small ghost" data-move="F'">F'</button>
        <button class="btn small ghost" data-move="B">B</button>
        <button class="btn small ghost" data-move="B'">B'</button>
      </div>
    </div>
  </div>
  <div id="footer">Drag to orbit • pinch/scroll to zoom</div>
</section>

<!-- Three.js -->
<script src="https://cdn.jsdelivr.net/npm/three@0.154.0/build/three.min.js"></script>
<script>
/* ===========================================================
   FULL-BODY 3D RUBIK’S CUBE with glowing stickers
   - Real sticker planes on a black plastic body (tight seams)
   - Multiple lights + emissive stickers for a lit look
   - Start / Shuffle / Solve (inverse of scramble) / Reset / Auto-rotate
   =========================================================== */

let scene, camera, renderer, root, cubelets=[];
let logical = new Map();   // mesh -> {x,y,z} in {-1,0,1}
let moveQueue=[], animating=false, shuffleHistory=[], moveCounter=0;
let autoSpin = false, extraLightOn = false, clock = new THREE.Clock();

const S = 1;                 // grid coordinates
const SIZE = 0.98;           // cubelet size (slightly large to feel “full”)
const GAP  = 0.005;          // tiny seam to see layers
const EDGE = SIZE/2;
const STICK = SIZE*0.96;     // sticker square size
const STICK_OFFSET = 0.012;  // distance above plastic

// Colors (classic scheme)
const FACE_COLORS = {
  U: 0xffff00, // Up (y=+1)  Yellow
  D: 0xffffff, // Down       White
  L: 0xff8000, // Left       Orange
  R: 0xff0000, // Right      Red
  F: 0x00ff00, // Front      Green
  B: 0x0000ff  // Back       Blue
};
const BODY_BLACK = 0x0e0e0f;

/* ---------- Three.js setup ---------- */
function initThree(){
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x000000);

  camera = new THREE.PerspectiveCamera(45, innerWidth/innerHeight, 0.1, 1000);
  camera.position.set(5.4, 4.9, 6.6);
  camera.lookAt(0,0,0);

  renderer = new THREE.WebGLRenderer({ antialias:true });
  renderer.setPixelRatio(Math.min(devicePixelRatio,2));
  renderer.setSize(innerWidth, innerHeight);
  document.body.appendChild(renderer.domElement);

  // Lights: ambient + hemisphere + two cyan points + gentle moving light
  scene.add(new THREE.AmbientLight(0xffffff, 0.28));
  const hemi = new THREE.HemisphereLight(0x9abaff, 0x001015, 0.35);
  scene.add(hemi);

  const p1 = new THREE.PointLight(0x00ffff, 1.2, 60, 2); p1.position.set(6,6,6); scene.add(p1);
  const p2 = new THREE.PointLight(0x00ffff, 0.9, 50, 2); p2.position.set(-6,-3,4); scene.add(p2);

  const mover = new THREE.PointLight(0xffffff, 0.6, 80, 2);
  mover.position.set(0, 6, 0); scene.add(mover);

  // Toggleable extra rim light
  const rim = new THREE.DirectionalLight(0x66e7ff, 0.7);
  rim.position.set(-2, 3, -4); rim.visible = false; scene.add(rim);
  scene.userData.rim = rim;

  // Animate moving light for “alive” lighting
  (function animateLight(){
    requestAnimationFrame(animateLight);
    const t = clock.getElapsedTime();
    mover.position.x = Math.sin(t*0.6)*6;
    mover.position.y = 5 + Math.cos(t*0.7)*1.2;
    mover.position.z = Math.cos(t*0.55)*6;
  })();

  // Root group + cubelets
  root = new THREE.Group(); scene.add(root);
  buildCube();

  // Orbit (no external controls)
  enableOrbit();
  addResize();

  // Auto spin
  (function render(){
    requestAnimationFrame(render);
    if(autoSpin && !animating){
      root.rotation.y += 0.0035;
      root.rotation.x += 0.0018;
    }
    renderer.render(scene, camera);
  })();
}

/* ---------- Build full-looking cube with stickers ---------- */
function buildCube(){
  cubelets.length = 0; logical = new Map();

  const bodyMat = new THREE.MeshStandardMaterial({
    color: BODY_BLACK, roughness: 0.5, metalness: 0.25
  });

  // sticker material factory (emissive glow)
  const stickerMat = (hex)=> new THREE.MeshStandardMaterial({
    color: hex, emissive: hex, emissiveIntensity: 0.16, roughness: 0.35, metalness: 0.05
  });

  const bodyGeo = new THREE.BoxGeometry(SIZE, SIZE, SIZE);
  const stickerGeo = new THREE.PlaneGeometry(STICK, STICK);

  const coords = [-S,0,S];
  for (let x of coords){
    for (let y of coords){
      for (let z of coords){
        // Cubelet parent (group)
        const g = new THREE.Group();
        g.position.set(
          x*(SIZE+GAP), y*(SIZE+GAP), z*(SIZE+GAP)
        );
        root.add(g);

        // Black plastic body
        const core = new THREE.Mesh(bodyGeo, bodyMat);
        core.castShadow = core.receiveShadow = false;
        g.add(core);

        // Stickers only on outer faces
        // +X (R), -X (L), +Y (U), -Y (D), +Z (F), -Z (B)
        if (x=== S) g.add(makeSticker(stickerGeo, stickerMat(FACE_COLORS.R),  EDGE+STICK_OFFSET, 0, 0, 0, Math.PI/2, 0));
        if (x===-S) g.add(makeSticker(stickerGeo, stickerMat(FACE_COLORS.L), -EDGE-STICK_OFFSET, 0, 0, 0,-Math.PI/2, 0));
        if (y=== S) g.add(makeSticker(stickerGeo, stickerMat(FACE_COLORS.U),  0,  EDGE+STICK_OFFSET, 0, -Math.PI/2, 0, 0));
        if (y===-S) g.add(makeSticker(stickerGeo, stickerMat(FACE_COLORS.D),  0, -EDGE-STICK_OFFSET, 0,  Math.PI/2, 0, 0));
        if (z=== S) g.add(makeSticker(stickerGeo, stickerMat(FACE_COLORS.F),  0, 0,  EDGE+STICK_OFFSET, 0, 0, 0));
        if (z===-S) g.add(makeSticker(stickerGeo, stickerMat(FACE_COLORS.B),  0, 0, -EDGE-STICK_OFFSET, 0, Math.PI, 0));

        cubelets.push(g);
        logical.set(g, {x,y,z});
        // save reset snapshot
        g.userData._init = {
          gx:x, gy:y, gz:z, pos: g.position.clone(), rot: new THREE.Euler(0,0,0)
        };
      }
    }
  }
}
function makeSticker(geo, mat, px,py,pz, rx,ry,rz){
  const m = new THREE.Mesh(geo, mat);
  m.position.set(px,py,pz);
  m.rotation.set(rx,ry,rz);
  return m;
}

/* ---------- Orbit drag ---------- */
let dragging=false, lastX=0,lastY=0;
function enableOrbit(){
  const el = renderer.domElement;
  const onDown=(e)=>{ dragging=true;
    lastX = (e.touches? e.touches[0].clientX : e.clientX);
    lastY = (e.touches? e.touches[0].clientY : e.clientY);
  };
  const onMove=(e)=>{
    if(!dragging) return;
    const cx = (e.touches? e.touches[0].clientX : e.clientX);
    const cy = (e.touches? e.touches[0].clientY : e.clientY);
    const dx = (cx-lastX)*0.005, dy=(cy-lastY)*0.005;
    lastX=cx; lastY=cy;

    const off = new THREE.Vector3().subVectors(camera.position, new THREE.Vector3(0,0,0));
    const sph = new THREE.Spherical().setFromVector3(off);
    sph.theta -= dx; sph.phi = Math.min(Math.PI-0.1, Math.max(0.1, sph.phi - dy));
    off.setFromSpherical(sph); camera.position.copy(off); camera.lookAt(0,0,0);
  };
  const onUp=()=> dragging=false;
  const onWheel=(e)=>{ e.preventDefault();
    const d = Math.sign(e.deltaY);
    const dir = new THREE.Vector3().subVectors(camera.position, new THREE.Vector3(0,0,0)).normalize();
    camera.position.addScaledVector(dir, d*0.6);
  };

  el.addEventListener('mousedown', onDown); addEventListener('mousemove', onMove); addEventListener('mouseup', onUp);
  el.addEventListener('touchstart', onDown,{passive:true}); addEventListener('touchmove', onMove,{passive:true}); addEventListener('touchend', onUp);
  el.addEventListener('wheel', onWheel,{passive:false});
}

/* ---------- Resize ---------- */
function addResize(){
  addEventListener('resize', ()=>{
    camera.aspect = innerWidth/innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(innerWidth, innerHeight);
  });
}

/* ---------- Moves ---------- */
const MOVE_DEFS = {
  "U":  {axis:'y', value:+S, dir:+1},  "U'": {axis:'y', value:+S, dir:-1},
  "D":  {axis:'y', value:-S, dir:-1},  "D'": {axis:'y', value:-S, dir:+1},
  "L":  {axis:'x', value:-S, dir:+1},  "L'": {axis:'x', value:-S, dir:-1},
  "R":  {axis:'x', value:+S, dir:-1},  "R'": {axis:'x', value:+S, dir:+1},
  "F":  {axis:'z', value:+S, dir:+1},  "F'": {axis:'z', value:+S, dir:-1},
  "B":  {axis:'z', value:-S, dir:-1},  "B'": {axis:'z', value:-S, dir:+1},
};
const MOVES = Object.keys(MOVE_DEFS);
const deg2rad = d=> d*Math.PI/180;
const inverseMove = m => m.endsWith("'") ? m.slice(0,-1) : m+"'";

function selectLayer(axis,value){ const arr=[];
  for(const g of cubelets){ const p = logical.get(g);
    if(axis==='x' && p.x===value) arr.push(g);
    if(axis==='y' && p.y===value) arr.push(g);
    if(axis==='z' && p.z===value) arr.push(g);
  } return arr;
}
function rotateLogical(p,axis,dir){
  let {x,y,z}=p;
  if(axis==='x'){ return {x, y: dir*-z, z: dir*y}; }
  if(axis==='y'){ return {x: dir*z, y, z: dir*-x}; }
  if(axis==='z'){ return {x: dir*-y, y: dir*x, z}; }
  return p;
}

function queueMove(m, record=true){
  moveQueue.push({m, record});
  runQueue();
}
function runQueue(){
  if(animating) return;
  const job = moveQueue.shift(); if(!job) return;
  const def = MOVE_DEFS[job.m];
  const layer = selectLayer(def.axis, def.value);
  animateTurn(layer, def.axis, def.dir, ()=>{
    if(job.record){ shuffleHistory.push(job.m); setMoveCount(shuffleHistory.length); }
    runQueue();
  });
}
const TURN_MS = 210;
function animateTurn(layer, axis, dir, done){
  animating = true;
  const group = new THREE.Group(); root.add(group);
  for(const g of layer){ group.attach(g); } // keep transforms

  const start = performance.now(), target = deg2rad(90*dir);
  function step(now){
    const t = Math.min(1, (now-start)/TURN_MS);
    const ease = t<.5 ? 2*t*t : -1+(4-2*t)*t; // easeInOutQuad
    group.rotation[axis] = target*ease;
    if(t<1){ requestAnimationFrame(step); return; }

    // Finish, detach back and snap
    for(const g of [...group.children]){
      g.applyMatrix4(group.matrix); g.updateMatrixWorld(true); root.attach(g);
    }
    group.removeFromParent(); group.clear();

    // logical positions + physical snapping
    for(const g of layer){
      const p = logical.get(g), np = rotateLogical(p, axis, dir);
      logical.set(g, np);
      g.position.set(np.x*(SIZE+GAP), np.y*(SIZE+GAP), np.z*(SIZE+GAP));
      g.rotation.x = Math.round(g.rotation.x/(Math.PI/2))*(Math.PI/2);
      g.rotation.y = Math.round(g.rotation.y/(Math.PI/2))*(Math.PI/2);
      g.rotation.z = Math.round(g.rotation.z/(Math.PI/2))*(Math.PI/2);
    }
    animating=false; done&&done();
  }
  requestAnimationFrame(step);
}

/* ---------- Shuffle / Solve / Reset ---------- */
function randomPick(a){ return a[(Math.random()*a.length)|0]; }
function shuffle(n=20){
  if(animating) return;
  shuffleHistory.length=0; setMoveCount(0);
  const seq=[];
  for(let i=0;i<n;i++){
    let m; do{ m = randomPick(MOVES); } while(i>0 && (m===seq[i-1] || inverseMove(m)===seq[i-1]));
    seq.push(m);
  }
  for(const m of seq) queueMove(m, true);
}
function solveFromHistory(){
  if(animating || moveQueue.length) return;
  if(!shuffleHistory.length) return;
  const inv=[];
  for(let i=shuffleHistory.length-1;i>=0;i--) inv.push(inverseMove(shuffleHistory[i]));
  for(const m of inv) queueMove(m, false);
  shuffleHistory.length=0; setMoveCount(0);
}
function resetCube(){
  if(animating) return;
  moveQueue.length=0; shuffleHistory.length=0; setMoveCount(0);
  for(const g of cubelets){
    const s = g.userData._init;
    g.position.copy(s.pos); g.rotation.copy(s.rot);
    logical.set(g, {x:s.gx, y:s.gy, z:s.gz});
  }
  root.rotation.set(0,0,0);
}
function setMoveCount(n){ document.getElementById('moveCount').textContent = n; }

/* ---------- UI / Pages ---------- */
const startScreen = document.getElementById('startScreen');
const gameScreen  = document.getElementById('gameScreen');
document.getElementById('startBtn').addEventListener('click', ()=>{
  startScreen.style.display='none';
  gameScreen.style.display='block';
  initThree();
  bindUI();
});
function bindUI(){
  document.getElementById('btnShuffle').addEventListener('click', ()=>shuffle(20));
  document.getElementById('btnSolve').addEventListener('click', solveFromHistory);
  document.getElementById('btnReset').addEventListener('click', resetCube);
  document.getElementById('btnSpin').addEventListener('click', ()=>{
    autoSpin = !autoSpin;
    toggleActive(document.getElementById('btnSpin'), autoSpin);
  });
  document.getElementById('btnLight').addEventListener('click', ()=>{
    extraLightOn = !extraLightOn;
    scene.userData.rim.visible = extraLightOn;
    toggleActive(document.getElementById('btnLight'), extraLightOn);
  });
  document.querySelectorAll('[data-move]').forEach(b=>{
    b.addEventListener('click', ()=> queueMove(b.getAttribute('data-move'), true));
  });
}
function toggleActive(btn, on){
  if(on){ btn.style.background = 'var(--neo)'; btn.style.color='#012'; }
  else{ btn.style.background='transparent'; btn.style.color=''; }
}
</script>
</body>
</html>

