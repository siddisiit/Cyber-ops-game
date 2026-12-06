<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CYBER-OPS: NIGHTFALL // TACTICAL FPS</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; user-select: none; }
  html, body { width: 100%; height: 100%; overflow: hidden; background: #05070a; font-family: 'Segoe UI', 'Roboto', 'Helvetica Neue', monospace; color: #e2e8f0; }
  canvas { display: block; width: 100%; height: 100%; }

  /* HUD & OVERLAYS */
  #hud { position: fixed; inset: 0; pointer-events: none; z-index: 10; }

  /* Blood Vignette */
  #damage-vignette {
    position: fixed; inset: 0; pointer-events: none; opacity: 0;
    background: radial-gradient(circle at center, transparent 48%, rgba(145, 10, 18, 0.72) 85%, rgba(90, 0, 5, 0.95) 100%);
    transition: opacity 0.12s ease-out;
  }

  /* Dynamic Crosshair */
  #crosshair {
    position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
    width: 40px; height: 40px; transition: opacity 0.12s ease;
  }
  .ch-line {
    position: absolute; background: rgba(245, 248, 255, 0.88);
    box-shadow: 0 0 3px rgba(0, 0, 0, 0.9);
  }
  #ch-top { width: 2px; height: 8px; left: 19px; top: 4px; }
  #ch-bottom { width: 2px; height: 8px; left: 19px; bottom: 4px; }
  #ch-left { height: 2px; width: 8px; top: 19px; left: 4px; }
  #ch-right { height: 2px; width: 8px; top: 19px; right: 4px; }
  #ch-dot {
    position: absolute; width: 2px; height: 2px; left: 19px; top: 19px;
    background: rgba(255, 255, 255, 0.95);
  }

  /* Hitmarker */
  #hitmarker {
    position: fixed; top: 50%; left: 50%; width: 28px; height: 28px;
    transform: translate(-50%, -50%) scale(0.8); opacity: 0;
    transition: opacity 0.06s ease-out, transform 0.08s ease-out;
  }
  #hitmarker.active { opacity: 1; transform: translate(-50%, -50%) scale(1.05); }
  #hitmarker.headshot .hm-tick { background: #ff2a3c; box-shadow: 0 0 6px #ff2a3c; }
  .hm-tick {
    position: absolute; width: 9px; height: 2px; background: #ffffff;
    box-shadow: 0 0 3px #000; top: 13px; left: 9.5px;
  }
  .hm-1 { transform: rotate(45deg) translateX(-7px); }
  .hm-2 { transform: rotate(-45deg) translateX(-7px); }
  .hm-3 { transform: rotate(45deg) translateX(7px); }
  .hm-4 { transform: rotate(-45deg) translateX(7px); }

  /* Top Tactical Compass / Wave Info */
  #top-bar {
    position: fixed; top: 18px; left: 50%; transform: translateX(-50%);
    display: flex; align-items: center; gap: 24px;
    background: linear-gradient(180deg, rgba(10, 14, 20, 0.72), rgba(10, 14, 20, 0.25));
    border-top: 1px solid rgba(148, 163, 184, 0.25);
    padding: 6px 22px; backdrop-filter: blur(4px);
    font-size: 12px; letter-spacing: 2px; text-transform: uppercase;
  }
  .stat-pill span { color: #38bdf8; font-weight: 700; margin-left: 6px; }
  .stat-pill.danger span { color: #f43f5e; }

  /* Bottom-Left Health & Stance */
  #bottom-left {
    position: fixed; bottom: 26px; left: 32px;
    display: flex; flex-direction: column; gap: 6px;
  }
  #stance-indicator {
    font-size: 11px; letter-spacing: 2.5px; color: #94a3b8; font-weight: 600;
  }
  #health-bar-wrap {
    width: 190px; height: 5px; background: rgba(15, 23, 42, 0.75);
    border: 1px solid rgba(148, 163, 184, 0.25); overflow: hidden;
  }
  #health-bar-fill {
    width: 100%; height: 100%; background: #e2e8f0;
    transition: width 0.15s ease, background-color 0.2s ease;
  }
  #health-label {
    font-size: 11px; letter-spacing: 1.5px; color: #cbd5e1; opacity: 0.85;
  }

  /* Bottom-Right CoD Tactical Weapon & Ammo HUD */
  #bottom-right {
    position: fixed; bottom: 24px; right: 34px; text-align: right;
    display: flex; flex-direction: column; align-items: flex-end; gap: 4px;
    text-shadow: 0 2px 6px rgba(0, 0, 0, 0.85);
  }
  #weapon-meta {
    display: flex; align-items: center; gap: 10px;
    font-size: 11px; letter-spacing: 2px; color: #94a3b8; font-weight: 600;
  }
  #fire-mode {
    padding: 2px 6px; border: 1px solid rgba(56, 189, 248, 0.45);
    color: #38bdf8; font-size: 10px; background: rgba(56, 189, 248, 0.08);
  }
  #ammo-display {
    display: flex; align-items: baseline; gap: 8px;
    font-variant-numeric: tabular-nums;
  }
  #ammo-mag { font-size: 40px; font-weight: 700; line-height: 1; color: #f8fafc; letter-spacing: -1px; }
  #ammo-mag.low { color: #f43f5e; }
  #ammo-sep { font-size: 20px; color: #64748b; font-weight: 300; }
  #ammo-reserve { font-size: 20px; font-weight: 500; color: #94a3b8; }
  #reload-prompt {
    font-size: 11px; letter-spacing: 2.5px; color: #fbbf24;
    opacity: 0; transition: opacity 0.15s; font-weight: 700;
  }

  /* Killfeed */
  #killfeed {
    position: fixed; top: 68px; right: 28px;
    display: flex; flex-direction: column; align-items: flex-end; gap: 5px;
    font-size: 11px; letter-spacing: 1.5px;
  }
  .kf-entry {
    background: linear-gradient(90deg, transparent, rgba(15, 23, 42, 0.78));
    border-right: 2px solid #38bdf8; padding: 4px 10px; color: #e2e8f0;
    animation: kfFade 3.2s forwards;
  }
  .kf-entry.hs { border-right-color: #f43f5e; color: #fecdd3; }
  @keyframes kfFade {
    0% { opacity: 0; transform: translateX(14px); }
    10% { opacity: 1; transform: translateX(0); }
    80% { opacity: 1; }
    100% { opacity: 0; }
  }

  /* Start / Pause / Game Over Overlay */
  #menu-overlay {
    position: fixed; inset: 0; z-index: 30;
    background: radial-gradient(circle at 50% 45%, rgba(12, 18, 28, 0.78), rgba(4, 6, 10, 0.94));
    backdrop-filter: blur(8px);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    pointer-events: auto; text-align: center; padding: 24px;
  }
  #menu-overlay.hidden { display: none; }
  .ops-tag {
    font-size: 11px; letter-spacing: 5px; color: #38bdf8; text-transform: uppercase;
    margin-bottom: 10px; font-weight: 700;
  }
  #menu-title {
    font-size: clamp(32px, 5vw, 56px); font-weight: 800; letter-spacing: 6px;
    color: #f8fafc; text-transform: uppercase; margin-bottom: 10px;
    text-shadow: 0 4px 24px rgba(56, 189, 248, 0.25);
  }
  #menu-subtitle {
    max-width: 560px; font-size: 13px; line-height: 1.6; color: #94a3b8;
    margin-bottom: 28px; letter-spacing: 0.5px;
  }
  #deploy-btn {
    padding: 14px 44px; font-size: 14px; font-weight: 700; letter-spacing: 4px;
    text-transform: uppercase; color: #05070a; background: #f8fafc;
    border: none; cursor: pointer; transition: all 0.18s ease;
    box-shadow: 0 0 25px rgba(248, 250, 252, 0.25);
  }
  #deploy-btn:hover { background: #38bdf8; color: #04070d; box-shadow: 0 0 30px rgba(56, 189, 248, 0.55); transform: translateY(-1px); }
  .controls-grid {
    margin-top: 34px; display: grid; grid-template-columns: repeat(4, auto); gap: 14px 26px;
    font-size: 11px; letter-spacing: 1.5px; color: #94a3b8; text-align: left;
    border-top: 1px solid rgba(148, 163, 184, 0.18); padding-top: 20px;
  }
  .key-cap {
    display: inline-block; padding: 2px 7px; background: rgba(30, 41, 59, 0.9);
    border: 1px solid rgba(148, 163, 184, 0.35); color: #f8fafc; font-weight: 700;
    margin-right: 6px; font-size: 10px;
  }
</style>
</head>
<body>

<div id="hud">
  <div id="damage-vignette"></div>

  <div id="top-bar">
    <div class="stat-pill">SECTOR <span>09 // INDUSTRIAL</span></div>
    <div class="stat-pill danger">HOSTILES <span id="hud-enemies">0</span></div>
    <div class="stat-pill">WAVE <span id="hud-wave">1</span></div>
    <div class="stat-pill">ELIMINATIONS <span id="hud-kills">0</span></div>
  </div>

  <div id="crosshair">
    <div id="ch-top" class="ch-line"></div>
    <div id="ch-bottom" class="ch-line"></div>
    <div id="ch-left" class="ch-line"></div>
    <div id="ch-right" class="ch-line"></div>
    <div id="ch-dot"></div>
  </div>

  <div id="hitmarker">
    <div class="hm-tick hm-1"></div>
    <div class="hm-tick hm-2"></div>
    <div class="hm-tick hm-3"></div>
    <div class="hm-tick hm-4"></div>
  </div>

  <div id="killfeed"></div>

  <div id="bottom-left">
    <div id="stance-indicator">STANCE // UPRIGHT</div>
    <div id="health-bar-wrap"><div id="health-bar-fill"></div></div>
    <div id="health-label">ARMOR INTEGRITY 100%</div>
  </div>

  <div id="bottom-right">
    <div id="reload-prompt">[R] RELOAD MAG</div>
    <div id="weapon-meta">
      <span>MK18 MOD-C // 5.56 SUPPRESSED</span>
      <span id="fire-mode">AUTO</span>
    </div>
    <div id="ammo-display">
      <span id="ammo-mag">30</span>
      <span id="ammo-sep">/</span>
      <span id="ammo-reserve">150</span>
    </div>
  </div>
</div>

<div id="menu-overlay">
  <div class="ops-tag">TASK FORCE SPECTRE // DIRECT ACTION</div>
  <h1 id="menu-title">NIGHTFALL OPS</h1>
  <p id="menu-subtitle">Rain-slicked Sector 09 is occupied by augmented mercenary squads. Engage with suppressed precision, utilize cover, and eliminate all hostiles.</p>
  <button id="deploy-btn">DEPLOY INTO SECTOR</button>
  <div class="controls-grid">
    <div><span class="key-cap">WASD</span> MOVE</div>
    <div><span class="key-cap">SHIFT</span> TAC-SPRINT</div>
    <div><span class="key-cap">C</span> CROUCH</div>
    <div><span class="key-cap">SPACE</span> VAULT / JUMP</div>
    <div><span class="key-cap">LMB</span> FIRE</div>
    <div><span class="key-cap">RMB</span> AIM (HOLO)</div>
    <div><span class="key-cap">R</span> RELOAD</div>
    <div><span class="key-cap">B</span> FIRE MODE</div>
  </div>
</div>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.163.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.163.0/examples/jsm/"
  }
}
</script>

<script type="module">
import * as THREE from 'three';
import { PointerLockControls } from 'three/addons/controls/PointerLockControls.js';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';

// ============================================================================
// 1. PROCEDURAL NOISE & PBR TEXTURE ENGINE
// ============================================================================
class ProceduralTextures {
  static hash(x, y) {
    const n = Math.sin(x * 127.1 + y * 311.7) * 43758.5453123;
    return n - Math.floor(n);
  }

  static valueNoise(x, y) {
    const ix = Math.floor(x);
    const iy = Math.floor(y);
    const fx = x - ix;
    const fy = y - iy;
    const ux = fx * fx * (3.0 - 2.0 * fx);
    const uy = fy * fy * (3.0 - 2.0 * fy);
    const a = this.hash(ix, iy);
    const b = this.hash(ix + 1, iy);
    const c = this.hash(ix, iy + 1);
    const d = this.hash(ix + 1, iy + 1);
    return a + (b - a) * ux + (c - a) * uy + (a - b - c + d) * ux * uy;
  }

  static fbm(x, y, octaves = 4) {
    let v = 0;
    let amp = 0.5;
    let freq = 1;
    for (let i = 0; i < octaves; i++) {
      v += amp * this.valueNoise(x * freq, y * freq);
      freq *= 2.02;
      amp *= 0.5;
    }
    return v;
  }

  static createAsphaltPBR(repeatX = 12, repeatY = 12) {
    const size = 512;
    const albedoCanvas = document.createElement('canvas');
    const roughCanvas = document.createElement('canvas');
    const bumpCanvas = document.createElement('canvas');
    albedoCanvas.width = roughCanvas.width = bumpCanvas.width = size;
    albedoCanvas.height = roughCanvas.height = bumpCanvas.height = size;

    const aCtx = albedoCanvas.getContext('2d');
    const rCtx = roughCanvas.getContext('2d');
    const bCtx = bumpCanvas.getContext('2d');

    const aImg = aCtx.createImageData(size, size);
    const rImg = rCtx.createImageData(size, size);
    const bImg = bCtx.createImageData(size, size);

    for (let y = 0; y < size; y++) {
      for (let x = 0; x < size; x++) {
        const idx = (y * size + x) * 4;
        const nx = (x / size) * 8;
        const ny = (y / size) * 8;

        const baseNoise = this.fbm(nx * 2.5, ny * 2.5, 4);
        const microGrain = this.hash(x * 0.7, y * 0.7);
        const puddleField = this.fbm(nx * 0.65 + 4.2, ny * 0.65 + 1.7, 3);

        // Puddle mask: low values become mirror-like wet puddles
        const isPuddle = puddleField < 0.43;
        const puddleEdge = Math.max(0, Math.min(1, (0.46 - puddleField) / 0.05));

        let lum = 26 + baseNoise * 22 + microGrain * 12;
        if (isPuddle) lum *= 0.62;

        aImg.data[idx] = lum * 0.96;
        aImg.data[idx + 1] = lum * 1.0;
        aImg.data[idx + 2] = lum * 1.08;
        aImg.data[idx + 3] = 255;

        // Roughness: puddles ~ 0.08 (20/255), damp asphalt ~ 0.45-0.82
        const dampRough = 125 + baseNoise * 85 + microGrain * 30;
        const roughVal = Math.round(dampRough * (1 - puddleEdge) + 18 * puddleEdge);
        rImg.data[idx] = rImg.data[idx + 1] = rImg.data[idx + 2] = roughVal;
        rImg.data[idx + 3] = 255;

        // Bump: smooth in puddles, gritty outside
        const bumpVal = Math.round((baseNoise * 140 + microGrain * 115) * (1 - puddleEdge * 0.88));
        bImg.data[idx] = bImg.data[idx + 1] = bImg.data[idx + 2] = bumpVal;
        bImg.data[idx + 3] = 255;
      }
    }

    aCtx.putImageData(aImg, 0, 0);
    rCtx.putImageData(rImg, 0, 0);
    bCtx.putImageData(bImg, 0, 0);

    // Paint subtle asphalt cracks & damp road markings
    bCtx.strokeStyle = 'rgba(0,0,0,0.85)';
    aCtx.strokeStyle = 'rgba(10,12,15,0.75)';
    for (let c = 0; c < 7; c++) {
      let cx = this.hash(c, 1) * size;
      let cy = this.hash(c, 2) * size;
      bCtx.lineWidth = 1.5;
      aCtx.lineWidth = 1.2;
      bCtx.beginPath();
      aCtx.beginPath();
      bCtx.moveTo(cx, cy);
      aCtx.moveTo(cx, cy);
      for (let s = 0; s < 14; s++) {
        cx += (this.hash(c * 10 + s, 3) - 0.5) * 34;
        cy += (this.hash(c * 10 + s, 4) - 0.5) * 34;
        bCtx.lineTo(cx, cy);
        aCtx.lineTo(cx, cy);
      }
      bCtx.stroke();
      aCtx.stroke();
    }

    const wrap = (tex) => {
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(repeatX, repeatY);
      tex.anisotropy = 8;
      return tex;
    };

    const map = wrap(new THREE.CanvasTexture(albedoCanvas));
    map.colorSpace = THREE.SRGBColorSpace;
    const roughnessMap = wrap(new THREE.CanvasTexture(roughCanvas));
    const bumpMap = wrap(new THREE.CanvasTexture(bumpCanvas));
    return { map, roughnessMap, bumpMap };
  }

  static createConcretePBR(repeatX = 2, repeatY = 2) {
    const size = 512;
    const aCanvas = document.createElement('canvas');
    const rCanvas = document.createElement('canvas');
    const bCanvas = document.createElement('canvas');
    aCanvas.width = rCanvas.width = bCanvas.width = size;
    aCanvas.height = rCanvas.height = bCanvas.height = size;

    const aCtx = aCanvas.getContext('2d');
    const rCtx = rCanvas.getContext('2d');
    const bCtx = bCanvas.getContext('2d');

    const aImg = aCtx.createImageData(size, size);
    const rImg = rCtx.createImageData(size, size);
    const bImg = bCtx.createImageData(size, size);

    for (let y = 0; y < size; y++) {
      for (let x = 0; x < size; x++) {
        const idx = (y * size + x) * 4;
        const nx = (x / size) * 6;
        const ny = (y / size) * 6;
        const n = this.fbm(nx * 2, ny * 2, 4);
        const streak = this.fbm(nx * 5, ny * 0.6, 3); // vertical rain grime streaks
        const pit = this.hash(x, y) > 0.985 ? -35 : 0;

        const base = 68 + n * 38 - streak * 24 + pit;
        aImg.data[idx] = Math.max(15, base * 0.97);
        aImg.data[idx + 1] = Math.max(15, base * 0.99);
        aImg.data[idx + 2] = Math.max(18, base * 1.03);
        aImg.data[idx + 3] = 255;

        const rough = Math.min(255, Math.max(75, 165 + (1 - streak) * 60 + n * 30));
        rImg.data[idx] = rImg.data[idx + 1] = rImg.data[idx + 2] = rough;
        rImg.data[idx + 3] = 255;

        const bump = Math.min(255, Math.max(0, 128 + (n - 0.5) * 110 + pit * 2));
        bImg.data[idx] = bImg.data[idx + 1] = bImg.data[idx + 2] = bump;
        bImg.data[idx + 3] = 255;
      }
    }
    aCtx.putImageData(aImg, 0, 0);
    rCtx.putImageData(rImg, 0, 0);
    bCtx.putImageData(bImg, 0, 0);

    // Brutalist formwork seams & tie-rod holes
    aCtx.strokeStyle = 'rgba(20,24,28,0.45)';
    bCtx.strokeStyle = 'rgba(20,20,20,0.75)';
    aCtx.lineWidth = 2;
    bCtx.lineWidth = 2;
    for (let y = 128; y < size; y += 128) {
      aCtx.beginPath(); aCtx.moveTo(0, y); aCtx.lineTo(size, y); aCtx.stroke();
      bCtx.beginPath(); bCtx.moveTo(0, y); bCtx.lineTo(size, y); bCtx.stroke();
    }

    const wrap = (t) => {
      t.wrapS = t.wrapT = THREE.RepeatWrapping;
      t.repeat.set(repeatX, repeatY);
      t.anisotropy = 4;
      return t;
    };
    const map = wrap(new THREE.CanvasTexture(aCanvas));
    map.colorSpace = THREE.SRGBColorSpace;
    return {
      map,
      roughnessMap: wrap(new THREE.CanvasTexture(rCanvas)),
      bumpMap: wrap(new THREE.CanvasTexture(bCanvas))
    };
  }

  static createCorrugatedMetalPBR(tintHex = '#233142') {
    const size = 512;
    const aCanvas = document.createElement('canvas');
    const bCanvas = document.createElement('canvas');
    const rCanvas = document.createElement('canvas');
    aCanvas.width = bCanvas.width = rCanvas.width = size;
    aCanvas.height = bCanvas.height = rCanvas.height = size;

    const aCtx = aCanvas.getContext('2d');
    const bCtx = bCanvas.getContext('2d');
    const rCtx = rCanvas.getContext('2d');

    const baseColor = new THREE.Color(tintHex);
    const aImg = aCtx.createImageData(size, size);
    const bImg = bCtx.createImageData(size, size);
    const rImg = rCtx.createImageData(size, size);

    for (let y = 0; y < size; y++) {
      for (let x = 0; x < size; x++) {
        const idx = (y * size + x) * 4;
        const wave = Math.sin((x / size) * Math.PI * 36) * 0.5 + 0.5;
        const grime = this.fbm((x / size) * 5, (y / size) * 5, 4);
        const rust = grime > 0.64 ? (grime - 0.64) * 2.5 : 0;

        const shade = 0.65 + wave * 0.35 - grime * 0.22;
        const r = Math.min(255, (baseColor.r * 255 * shade) * (1 - rust) + 92 * rust);
        const g = Math.min(255, (baseColor.g * 255 * shade) * (1 - rust) + 46 * rust);
        const b = Math.min(255, (baseColor.b * 255 * shade) * (1 - rust) + 28 * rust);

        aImg.data[idx] = r;
        aImg.data[idx + 1] = g;
        aImg.data[idx + 2] = b;
        aImg.data[idx + 3] = 255;

        const bumpVal = Math.round(wave * 210 + grime * 45);
        bImg.data[idx] = bImg.data[idx + 1] = bImg.data[idx + 2] = bumpVal;
        bImg.data[idx + 3] = 255;

        const roughVal = Math.round(85 + grime * 90 + rust * 80);
        rImg.data[idx] = rImg.data[idx + 1] = rImg.data[idx + 2] = roughVal;
        rImg.data[idx + 3] = 255;
      }
    }
    aCtx.putImageData(aImg, 0, 0);
    bCtx.putImageData(bImg, 0, 0);
    rCtx.putImageData(rImg, 0, 0);

    // Industrial stencil markings
    aCtx.fillStyle = 'rgba(225, 232, 240, 0.45)';
    aCtx.font = 'bold 26px monospace';
    aCtx.fillText('SEC-09 // ARASAKA LOGISTICS', 36, 72);
    aCtx.font = '18px monospace';
    aCtx.fillText('UNIT 408-K  [HAZMAT]', 36, 102);

    const map = new THREE.CanvasTexture(aCanvas);
    map.colorSpace = THREE.SRGBColorSpace;
    return {
      map,
      bumpMap: new THREE.CanvasTexture(bCanvas),
      roughnessMap: new THREE.CanvasTexture(rCanvas)
    };
  }

  static createGunmetalPBR() {
    const size = 256;
    const aCanvas = document.createElement('canvas');
    const rCanvas = document.createElement('canvas');
    const bCanvas = document.createElement('canvas');
    aCanvas.width = rCanvas.width = bCanvas.width = size;
    aCanvas.height = rCanvas.height = bCanvas.height = size;

    const aCtx = aCanvas.getContext('2d');
    const rCtx = rCanvas.getContext('2d');
    const bCtx = bCanvas.getContext('2d');

    const aImg = aCtx.createImageData(size, size);
    const rImg = rCtx.createImageData(size, size);
    const bImg = bCtx.createImageData(size, size);

    for (let y = 0; y < size; y++) {
      const brushLine = this.hash(0, y) * 14;
      for (let x = 0; x < size; x++) {
        const idx = (y * size + x) * 4;
        const micro = this.hash(x * 0.2, y) * 10 + brushLine;
        const wear = this.fbm(x / 32, y / 32, 3);

        const base = 36 + micro * 0.65 + wear * 16;
        aImg.data[idx] = base * 0.96;
        aImg.data[idx + 1] = base * 1.0;
        aImg.data[idx + 2] = base * 1.06;
        aImg.data[idx + 3] = 255;

        const rough = Math.round(45 + wear * 55 + (micro % 18));
        rImg.data[idx] = rImg.data[idx + 1] = rImg.data[idx + 2] = rough;
        rImg.data[idx + 3] = 255;

        const bump = Math.round(115 + micro * 2);
        bImg.data[idx] = bImg.data[idx + 1] = bImg.data[idx + 2] = bump;
        bImg.data[idx + 3] = 255;
      }
    }
    aCtx.putImageData(aImg, 0, 0);
    rCtx.putImageData(rImg, 0, 0);
    bCtx.putImageData(bImg, 0, 0);

    const wrap = (t) => { t.wrapS = t.wrapT = THREE.RepeatWrapping; return t; };
    const map = wrap(new THREE.CanvasTexture(aCanvas));
    map.colorSpace = THREE.SRGBColorSpace;
    return {
      map,
      roughnessMap: wrap(new THREE.CanvasTexture(rCanvas)),
      bumpMap: wrap(new THREE.CanvasTexture(bCanvas))
    };
  }

  static createCarbonFiberPBR() {
    const size = 128;
    const aCanvas = document.createElement('canvas');
    const rCanvas = document.createElement('canvas');
    aCanvas.width = rCanvas.width = size;
    aCanvas.height = rCanvas.height = size;
    const aCtx = aCanvas.getContext('2d');
    const rCtx = rCanvas.getContext('2d');

    for (let y = 0; y < size; y += 4) {
      for (let x = 0; x < size; x += 4) {
        const checker = ((x + y) / 4) % 2 === 0;
        aCtx.fillStyle = checker ? '#1b1f26' : '#2a303b';
        aCtx.fillRect(x, y, 4, 4);
        rCtx.fillStyle = checker ? '#282828' : '#555555';
        rCtx.fillRect(x, y, 4, 4);
      }
    }
    const wrap = (t) => {
      t.wrapS = t.wrapT = THREE.RepeatWrapping;
      t.repeat.set(6, 6);
      return t;
    };
    const map = wrap(new THREE.CanvasTexture(aCanvas));
    map.colorSpace = THREE.SRGBColorSpace;
    return { map, roughnessMap: wrap(new THREE.CanvasTexture(rCanvas)) };
  }

  static createHoloReticleTexture() {
    const size = 256;
    const canvas = document.createElement('canvas');
    canvas.width = canvas.height = size;
    const ctx = canvas.getContext('2d');
    const cx = size / 2;
    const cy = size / 2;

    ctx.clearRect(0, 0, size, size);
    ctx.strokeStyle = '#ff2a3c';
    ctx.fillStyle = '#ff2a3c';
    ctx.shadowColor = '#ff1e32';
    ctx.shadowBlur = 12;

    // Outer EOTech-style segmented ring
    ctx.lineWidth = 4;
    const segments = [
      [-0.38, 0.38],
      [Math.PI * 0.5 - 0.38, Math.PI * 0.5 + 0.38],
      [Math.PI - 0.38, Math.PI + 0.38],
      [Math.PI * 1.5 - 0.38, Math.PI * 1.5 + 0.38]
    ];
    for (const [start, end] of segments) {
      ctx.beginPath();
      ctx.arc(cx, cy, 62, start, end);
      ctx.stroke();
    }

    // Cardinal hash ticks
    ctx.lineWidth = 3;
    const ticks = [[cx, cy - 74, cx, cy - 52], [cx, cy + 52, cx, cy + 74], [cx - 74, cy, cx - 52, cy], [cx + 52, cy, cx + 74, cy]];
    for (const [x1, y1, x2, y2] of ticks) {
      ctx.beginPath(); ctx.moveTo(x1, y1); ctx.lineTo(x2, y2); ctx.stroke();
    }

    // Crisp 1-MOA center dot
    ctx.beginPath();
    ctx.arc(cx, cy, 3.2, 0, Math.PI * 2);
    ctx.fill();

    const tex = new THREE.CanvasTexture(canvas);
    tex.colorSpace = THREE.SRGBColorSpace;
    return tex;
  }

  static createSkyEnvironment(renderer) {
    const canvas = document.createElement('canvas');
    canvas.width = 1024;
    canvas.height = 512;
    const ctx = canvas.getContext('2d');

    const grad = ctx.createLinearGradient(0, 0, 0, 512);
    grad.addColorStop(0.0, '#060911');
    grad.addColorStop(0.38, '#0f1726');
    grad.addColorStop(0.52, '#1b293d');
    grad.addColorStop(0.58, '#141c28');
    grad.addColorStop(1.0, '#070a10');
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, 1024, 512);

    // Overcast storm clouds & distant megacity glow
    for (let i = 0; i < 65; i++) {
      const x = this.hash(i, 10) * 1024;
      const y = 70 + this.hash(i, 11) * 185;
      const r = 45 + this.hash(i, 12) * 110;
      const cGrad = ctx.createRadialGradient(x, y, 4, x, y, r);
      cGrad.addColorStop(0, 'rgba(38, 56, 82, 0.22)');
      cGrad.addColorStop(1, 'rgba(10, 15, 24, 0)');
      ctx.fillStyle = cGrad;
      ctx.fillRect(x - r, y - r, r * 2, r * 2);
    }

    // Distant skyline silhouettes with tiny lit windows
    for (let b = 0; b < 46; b++) {
      const bx = b * 23;
      const bw = 16 + this.hash(b, 20) * 18;
      const bh = 35 + this.hash(b, 21) * 95;
      const by = 268 - bh;
      ctx.fillStyle = '#070b12';
      ctx.fillRect(bx, by, bw, bh);

      ctx.fillStyle = b % 3 === 0 ? 'rgba(56, 189, 248, 0.45)' : 'rgba(251, 146, 60, 0.4)';
      for (let wy = by + 6; wy < 260; wy += 8) {
        if (this.hash(b, wy) > 0.55) {
          ctx.fillRect(bx + 3, wy, bw - 6, 2);
        }
      }
    }

    const eqTex = new THREE.CanvasTexture(canvas);
    eqTex.mapping = THREE.EquirectangularReflectionMapping;
    eqTex.colorSpace = THREE.SRGBColorSpace;

    const pmrem = new THREE.PMREMGenerator(renderer);
    pmrem.compileEquirectangularShader();
    const envRT = pmrem.fromEquirectangular(eqTex);
    pmrem.dispose();
    return { background: eqTex, envMap: envRT.texture };
  }
}

// ============================================================================
// 2. PROCEDURAL WEB AUDIO FOLEY & COMBAT SYNTHESIZER
// ============================================================================
class TacticalAudio {
  constructor() {
    this.ctx = null;
    this.master = null;
    this.noiseBuffer = null;
    this.lastBreathTime = 0;
  }

  init() {
    if (this.ctx) {
      if (this.ctx.state === 'suspended') this.ctx.resume();
      return;
    }
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    this.ctx = new AudioCtx();
    this.master = this.ctx.createGain();
    this.master.gain.value = 0.72;
    this.master.connect(this.ctx.destination);

    // Pre-generate 2 seconds of white noise buffer
    const sr = this.ctx.sampleRate;
    this.noiseBuffer = this.ctx.createBuffer(1, sr * 2, sr);
    const data = this.noiseBuffer.getChannelData(0);
    for (let i = 0; i < data.length; i++) {
      data[i] = Math.random() * 2 - 1;
    }

    this.startAmbientRain();
  }

  startAmbientRain() {
    if (!this.ctx) return;
    // Filtered rain hiss
    const rainSrc = this.ctx.createBufferSource();
    rainSrc.buffer = this.noiseBuffer;
    rainSrc.loop = true;

    const bandpass = this.ctx.createBiquadFilter();
    bandpass.type = 'bandpass';
    bandpass.frequency.value = 1800;
    bandpass.Q.value = 0.6;

    const rainGain = this.ctx.createGain();
    rainGain.gain.value = 0.055;

    rainSrc.connect(bandpass);
    bandpass.connect(rainGain);
    rainGain.connect(this.master);
    rainSrc.start();

    // Sub-bass industrial city rumble
    const drone = this.ctx.createOscillator();
    drone.type = 'sawtooth';
    drone.frequency.value = 44;
    const lp = this.ctx.createBiquadFilter();
    lp.type = 'lowpass';
    lp.frequency.value = 95;
    const droneGain = this.ctx.createGain();
    droneGain.gain.value = 0.08;

    drone.connect(lp);
    lp.connect(droneGain);
    droneGain.connect(this.master);
    drone.start();
  }

  playSuppressedShot() {
    if (!this.ctx) return;
    const now = this.ctx.currentTime;

    // 1. Sub-bass punch thump
    const subOsc = this.ctx.createOscillator();
    const subGain = this.ctx.createGain();
    subOsc.type = 'sine';
    subOsc.frequency.setValueAtTime(145, now);
    subOsc.frequency.exponentialRampToValueAtTime(34, now + 0.095);
    subGain.gain.setValueAtTime(0.68, now);
    subGain.gain.exponentialRampToValueAtTime(0.001, now + 0.11);
    subOsc.connect(subGain);
    subGain.connect(this.master);
    subOsc.start(now);
    subOsc.stop(now + 0.12);

    // 2. Suppressed gas expansion crack
    const crack = this.ctx.createBufferSource();
    crack.buffer = this.noiseBuffer;
    const filter = this.ctx.createBiquadFilter();
    filter.type = 'bandpass';
    filter.frequency.setValueAtTime(2400, now);
    filter.frequency.exponentialRampToValueAtTime(680, now + 0.08);
    filter.Q.value = 1.4;

    const crackGain = this.ctx.createGain();
    crackGain.gain.setValueAtTime(0.55, now);
    crackGain.gain.exponentialRampToValueAtTime(0.001, now + 0.085);

    crack.connect(filter);
    filter.connect(crackGain);
    crackGain.connect(this.master);
    crack.start(now);
    crack.stop(now + 0.09);

    // 3. Mechanical BCG (bolt carrier group) metallic clack
    const bolt = this.ctx.createOscillator();
    const boltGain = this.ctx.createGain();
    bolt.type = 'triangle';
    bolt.frequency.setValueAtTime(2950, now + 0.015);
    bolt.frequency.exponentialRampToValueAtTime(1100, now + 0.045);
    boltGain.gain.setValueAtTime(0.18, now + 0.015);
    boltGain.gain.exponentialRampToValueAtTime(0.001, now + 0.05);
    bolt.connect(boltGain);
    boltGain.connect(this.master);
    bolt.start(now + 0.015);
    bolt.stop(now + 0.055);
  }

  playEnemyShot(distance = 15) {
    if (!this.ctx) return;
    const now = this.ctx.currentTime;
    const atten = Math.max(0.08, Math.min(0.65, 12 / (distance + 4)));

    const noise = this.ctx.createBufferSource();
    noise.buffer = this.noiseBuffer;
    const bp = this.ctx.createBiquadFilter();
    bp.type = 'bandpass';
    bp.frequency.setValueAtTime(1500, now);
    bp.frequency.exponentialRampToValueAtTime(360, now + 0.14);
    bp.Q.value = 0.9;

    const gain = this.ctx.createGain();
    gain.gain.setValueAtTime(atten, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);

    noise.connect(bp);
    bp.connect(gain);
    gain.connect(this.master);
    noise.start(now);
    noise.stop(now + 0.16);
  }

  playShellClink() {
    if (!this.ctx) return;
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();
    osc.type = 'sine';
    const baseFreq = 5200 + Math.random() * 1400;
    osc.frequency.setValueAtTime(baseFreq, now);
    osc.frequency.exponentialRampToValueAtTime(baseFreq * 0.78, now + 0.045);

    gain.gain.setValueAtTime(0.055, now);
    gain.gain.exponentialRampToValueAtTime(0.0008, now + 0.05);

    osc.connect(gain);
    gain.connect(this.master);
    osc.start(now);
    osc.stop(now + 0.055);
  }

  playHitmarker(isHeadshot = false) {
    if (!this.ctx) return;
    const now = this.ctx.currentTime;

    // Crisp CoD hitmarker tick
    const tick = this.ctx.createOscillator();
    const tickGain = this.ctx.createGain();
    tick.type = 'sine';
    tick.frequency.setValueAtTime(isHeadshot ? 1950 : 1350, now);
    tick.frequency.exponentialRampToValueAtTime(600, now + 0.035);
    tickGain.gain.setValueAtTime(0.32, now);
    tickGain.gain.exponentialRampToValueAtTime(0.001, now + 0.04);
    tick.connect(tickGain);
    tickGain.connect(this.master);
    tick.start(now);
    tick.stop(now + 0.045);

    if (isHeadshot) {
      // Metallic Kevlar/titanium helmet ping
      const ping = this.ctx.createOscillator();
      const pingGain = this.ctx.createGain();
      ping.type = 'sine';
      ping.frequency.setValueAtTime(3480, now);
      ping.frequency.exponentialRampToValueAtTime(3290, now + 0.24);
      pingGain.gain.setValueAtTime(0.28, now);
      pingGain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
      ping.connect(pingGain);
      pingGain.connect(this.master);
      ping.start(now);
      ping.stop(now + 0.27);
    }
  }

  playReload() {
    if (!this.ctx) return;
    const now = this.ctx.currentTime;
    const stages = [
      { t: 0.05, f1: 900, f2: 420, d: 0.06, g: 0.22 },   // Mag release
      { t: 0.58, f1: 1450, f2: 750, d: 0.07, g: 0.28 },  // New mag slap
      { t: 1.05, f1: 2400, f2: 1200, d: 0.06, g: 0.26 }  // Bolt catch release
    ];
    for (const s of stages) {
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.type = 'square';
      osc.frequency.setValueAtTime(s.f1, now + s.t);
      osc.frequency.exponentialRampToValueAtTime(s.f2, now + s.t + s.d);
      gain.gain.setValueAtTime(s.g, now + s.t);
      gain.gain.exponentialRampToValueAtTime(0.001, now + s.t + s.d + 0.01);
      osc.connect(gain);
      gain.connect(this.master);
      osc.start(now + s.t);
      osc.stop(now + s.t + s.d + 0.02);
    }
  }

  playDryFire() {
    if (!this.ctx) return;
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();
    osc.type = 'triangle';
    osc.frequency.setValueAtTime(2200, now);
    osc.frequency.exponentialRampToValueAtTime(900, now + 0.025);
    gain.gain.setValueAtTime(0.2, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.03);
    osc.connect(gain);
    gain.connect(this.master);
    osc.start(now);
    osc.stop(now + 0.035);
  }

  playPlayerHurt() {
    if (!this.ctx) return;
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();
    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(110, now);
    osc.frequency.exponentialRampToValueAtTime(42, now + 0.16);
    gain.gain.setValueAtTime(0.35, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.18);
    osc.connect(gain);
    gain.connect(this.master);
    osc.start(now);
    osc.stop(now + 0.19);
  }

  updateLowHealthBreathing(hp) {
    if (!this.ctx || hp >= 38 || hp <= 0) return;
    const now = this.ctx.currentTime;
    if (now - this.lastBreathTime < 1.35) return;
    this.lastBreathTime = now;

    const src = this.ctx.createBufferSource();
    src.buffer = this.noiseBuffer;
    const bp = this.ctx.createBiquadFilter();
    bp.type = 'bandpass';
    bp.frequency.setValueAtTime(420, now);
    bp.frequency.linearRampToValueAtTime(640, now + 0.45);
    bp.frequency.linearRampToValueAtTime(320, now + 0.95);
    bp.Q.value = 2.2;

    const gain = this.ctx.createGain();
    gain.gain.setValueAtTime(0.001, now);
    gain.gain.linearRampToValueAtTime(0.18, now + 0.35);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.98);

    src.connect(bp);
    bp.connect(gain);
    gain.connect(this.master);
    src.start(now);
    src.stop(now + 1.0);
  }
}

// ============================================================================
// 3. DETAILED FIRST-PERSON TACTICAL RIFLE VIEWMODEL (MK18 MOD-C)
// ============================================================================
class TacticalWeaponViewmodel {
  constructor(camera, gunmetalPBR, carbonPBR) {
    this.camera = camera;
    this.root = new THREE.Group();
    this.swayGroup = new THREE.Group();
    this.recoilGroup = new THREE.Group();
    this.root.add(this.swayGroup);
    this.swayGroup.add(this.recoilGroup);
    camera.add(this.root);

    this.gunmetalMat = new THREE.MeshStandardMaterial({
      map: gunmetalPBR.map,
      roughnessMap: gunmetalPBR.roughnessMap,
      bumpMap: gunmetalPBR.bumpMap,
      bumpScale: 0.004,
      metalness: 0.86,
      roughness: 0.24
    });

    this.polymerMat = new THREE.MeshStandardMaterial({
      map: carbonPBR.map,
      roughnessMap: carbonPBR.roughnessMap,
      metalness: 0.2,
      roughness: 0.48
    });

    this.chromeMat = new THREE.MeshStandardMaterial({
      color: 0xb8c4d0,
      metalness: 0.95,
      roughness: 0.14
    });

    this.buildRifle();

    // Viewmodel state
    this.hipPos = new THREE.Vector3(0.21, -0.21, -0.38);
    // Exact eye alignment so holographic reticle centers at (0, 0) in camera space
    this.adsPos = new THREE.Vector3(0.0, -0.135, -0.26);
    this.sprintPos = new THREE.Vector3(0.11, -0.25, -0.34);
    this.reloadPos = new THREE.Vector3(0.16, -0.32, -0.35);

    this.currentPos = this.hipPos.clone();
    this.currentRot = new THREE.Euler(0, 0, 0);

    this.recoilZ = 0;
    this.recoilPitch = 0;
    this.recoilRoll = 0;
    this.bobPhase = 0;
    this.swayX = 0;
    this.swayY = 0;
  }

  buildRifle() {
    const g = this.recoilGroup;

    // Upper & Lower Receiver
    const upper = new THREE.Mesh(new THREE.BoxGeometry(0.052, 0.058, 0.28), this.gunmetalMat);
    upper.position.set(0, 0.015, 0.02);
    g.add(upper);

    const lower = new THREE.Mesh(new THREE.BoxGeometry(0.048, 0.052, 0.21), this.gunmetalMat);
    lower.position.set(0, -0.028, 0.04);
    g.add(lower);

    // M-LOK Handguard / Shroud
    const handguard = new THREE.Mesh(new THREE.BoxGeometry(0.054, 0.056, 0.27), this.gunmetalMat);
    handguard.position.set(0, 0.014, -0.255);
    g.add(handguard);

    // Top Picatinny Rail teeth
    const railBase = new THREE.Mesh(new THREE.BoxGeometry(0.026, 0.01, 0.54), this.gunmetalMat);
    railBase.position.set(0, 0.048, -0.11);
    g.add(railBase);

    for (let z = -0.36; z <= 0.14; z += 0.018) {
      const tooth = new THREE.Mesh(new THREE.BoxGeometry(0.028, 0.006, 0.009), this.gunmetalMat);
      tooth.position.set(0, 0.055, z);
      g.add(tooth);
    }

    // Inner Barrel & Suppressor
    const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.011, 0.011, 0.14, 14), this.chromeMat);
    barrel.rotation.x = Math.PI / 2;
    barrel.position.set(0, 0.016, -0.42);
    g.add(barrel);

    const suppressor = new THREE.Mesh(new THREE.CylinderGeometry(0.022, 0.022, 0.19, 18), this.polymerMat);
    suppressor.rotation.x = Math.PI / 2;
    suppressor.position.set(0, 0.016, -0.54);
    g.add(suppressor);

    // Suppressor heat ribs
    for (let z = -0.47; z >= -0.61; z -= 0.028) {
      const ring = new THREE.Mesh(new THREE.TorusGeometry(0.0225, 0.002, 8, 18), this.gunmetalMat);
      ring.position.set(0, 0.016, z);
      g.add(ring);
    }

    // Holographic Reflex Sight (EOTech EXPS3 style)
    const holoGroup = new THREE.Group();
    holoGroup.position.set(0, 0.088, -0.02); // Reticle center at y = 0.135 above root origin

    const holoBase = new THREE.Mesh(new THREE.BoxGeometry(0.046, 0.022, 0.095), this.gunmetalMat);
    holoBase.position.set(0, -0.022, 0);
    holoGroup.add(holoBase);

    // Protective Aluminum Hood (left, right, top)
    const hoodLeft = new THREE.Mesh(new THREE.BoxGeometry(0.005, 0.056, 0.086), this.gunmetalMat);
    hoodLeft.position.set(-0.024, 0.014, 0);
    holoGroup.add(hoodLeft);

    const hoodRight = new THREE.Mesh(new THREE.BoxGeometry(0.005, 0.056, 0.086), this.gunmetalMat);
    hoodRight.position.set(0.024, 0.014, 0);
    holoGroup.add(hoodRight);

    const hoodTop = new THREE.Mesh(new THREE.BoxGeometry(0.053, 0.005, 0.086), this.gunmetalMat);
    hoodTop.position.set(0, 0.042, 0);
    holoGroup.add(hoodTop);

    // Tinted Reflex Glass Lens
    const lensMat = new THREE.MeshPhysicalMaterial({
      color: 0x67e8f9,
      transparent: true,
      opacity: 0.16,
      roughness: 0.05,
      metalness: 0.1,
      depthWrite: false
    });
    const lens = new THREE.Mesh(new THREE.PlaneGeometry(0.043, 0.046), lensMat);
    lens.position.set(0, 0.015, 0.005);
    holoGroup.add(lens);

    // Glowing Red Holographic Reticle Plane (centered at y = 0.135 in weapon space)
    const reticleTex = ProceduralTextures.createHoloReticleTexture();
    const reticleMat = new THREE.MeshBasicMaterial({
      map: reticleTex,
      transparent: true,
      blending: THREE.AdditiveBlending,
      depthWrite: false,
      side: THREE.DoubleSide
    });
    const reticlePlane = new THREE.Mesh(new THREE.PlaneGeometry(0.036, 0.036), reticleMat);
    reticlePlane.position.set(0, 0.047, 0.004); // 0.088 + 0.047 = 0.135
    holoGroup.add(reticlePlane);
    g.add(holoGroup);

    // Tactical PEQ-15 Laser Module on right rail
    const peq = new THREE.Mesh(new THREE.BoxGeometry(0.024, 0.022, 0.085), this.polymerMat);
    peq.position.set(0.036, 0.022, -0.31);
    g.add(peq);

    const laserEmitter = new THREE.Mesh(
      new THREE.CylinderGeometry(0.004, 0.004, 0.01, 10),
      new THREE.MeshBasicMaterial({ color: 0xff2233 })
    );
    laserEmitter.rotation.x = Math.PI / 2;
    laserEmitter.position.set(0.036, 0.022, -0.355);
    g.add(laserEmitter);

    // Angled Foregrip
    const foregrip = new THREE.Mesh(new THREE.BoxGeometry(0.032, 0.068, 0.042), this.polymerMat);
    foregrip.position.set(0, -0.045, -0.25);
    foregrip.rotation.x = -0.32;
    g.add(foregrip);

    // Curved 30-Round Polymer Magazine
    this.magGroup = new THREE.Group();
    this.magGroup.position.set(0, -0.055, -0.02);
    const magUpper = new THREE.Mesh(new THREE.BoxGeometry(0.034, 0.09, 0.066), this.polymerMat);
    magUpper.position.set(0, -0.035, 0);
    magUpper.rotation.x = 0.12;
    this.magGroup.add(magUpper);

    const magLower = new THREE.Mesh(new THREE.BoxGeometry(0.034, 0.09, 0.066), this.polymerMat);
    magLower.position.set(0, -0.115, -0.018);
    magLower.rotation.x = 0.28;
    this.magGroup.add(magLower);
    g.add(this.magGroup);

    // Pistol Grip
    const grip = new THREE.Mesh(new THREE.BoxGeometry(0.036, 0.11, 0.048), this.polymerMat);
    grip.position.set(0, -0.085, 0.115);
    grip.rotation.x = 0.28;
    g.add(grip);

    // Ejection Port & Bolt Carrier (Right Side)
    const ejectionPort = new THREE.Mesh(
      new THREE.BoxGeometry(0.006, 0.022, 0.068),
      new THREE.MeshStandardMaterial({ color: 0x090b0e, roughness: 0.7 })
    );
    ejectionPort.position.set(0.026, 0.018, -0.01);
    g.add(ejectionPort);

    this.boltCarrier = new THREE.Mesh(new THREE.BoxGeometry(0.005, 0.018, 0.062), this.chromeMat);
    this.boltCarrier.position.set(0.025, 0.018, -0.01);
    g.add(this.boltCarrier);

    // Muzzle Flash Sprite & PointLight at suppressor tip
    const flashCanvas = document.createElement('canvas');
    flashCanvas.width = flashCanvas.height = 128;
    const fCtx = flashCanvas.getContext('2d');
    const fGrad = fCtx.createRadialGradient(64, 64, 2, 64, 64, 60);
    fGrad.addColorStop(0, 'rgba(255, 250, 220, 1)');
    fGrad.addColorStop(0.28, 'rgba(255, 175, 65, 0.85)');
    fGrad.addColorStop(0.65, 'rgba(255, 95, 20, 0.25)');
    fGrad.addColorStop(1, 'rgba(255, 60, 0, 0)');
    fCtx.fillStyle = fGrad;
    fCtx.fillRect(0, 0, 128, 128);
    const flashTex = new THREE.CanvasTexture(flashCanvas);

    const flashMat = new THREE.SpriteMaterial({
      map: flashTex,
      blending: THREE.AdditiveBlending,
      transparent: true,
      opacity: 0,
      depthWrite: false
    });
    this.muzzleFlashSprite = new THREE.Sprite(flashMat);
    this.muzzleFlashSprite.scale.set(0.28, 0.28, 0.28);
    this.muzzleFlashSprite.position.set(0, 0.016, -0.66);
    g.add(this.muzzleFlashSprite);

    this.muzzleLight = new THREE.PointLight(0xff9b3d, 0, 10, 2);
    this.muzzleLight.position.set(0, 0.04, -0.7);
    g.add(this.muzzleLight);
  }

  triggerFire() {
    this.recoilZ = Math.min(0.065, this.recoilZ + 0.036);
    this.recoilPitch = Math.min(0.11, this.recoilPitch + 0.048);
    this.recoilRoll += (Math.random() - 0.5) * 0.04;

    this.boltCarrier.position.z = 0.045;
    this.muzzleFlashSprite.material.opacity = 0.95;
    this.muzzleFlashSprite.material.rotation = Math.random() * Math.PI * 2;
    this.muzzleFlashSprite.scale.setScalar(0.22 + Math.random() * 0.12);
    this.muzzleLight.intensity = 6.5;
  }

  getMuzzleWorldPosition(targetVec) {
    return this.muzzleFlashSprite.getWorldPosition(targetVec);
  }

  getEjectionWorldPosition(targetVec) {
    return this.boltCarrier.getWorldPosition(targetVec);
  }

  update(dt, { isADS, isSprinting, isReloading, reloadProgress, moveSpeed, mouseDeltaX, mouseDeltaY }) {
    // 1. Target Pose Selection
    let targetPos = this.hipPos;
    let targetRotX = 0;
    let targetRotY = 0;
    let targetRotZ = 0;

    if (isReloading) {
      targetPos = this.reloadPos;
      targetRotX = 0.34;
      targetRotY = 0.42;
      targetRotZ = -0.38;
      // Drop and re-insert magazine animation
      const magDrop = Math.sin(reloadProgress * Math.PI);
      this.magGroup.position.y = -0.055 - magDrop * 0.24;
    } else {
      this.magGroup.position.y = THREE.MathUtils.lerp(this.magGroup.position.y, -0.055, dt * 15);
      if (isADS) {
        targetPos = this.adsPos;
      } else if (isSprinting && moveSpeed > 0.2) {
        // CoD Tactical Sprint: weapon canted up and across chest
        targetPos = this.sprintPos;
        targetRotX = 0.62;
        targetRotY = 0.68;
        targetRotZ = -0.25;
      }
    }

    const poseLerp = isADS ? 16 : 11;
    this.currentPos.lerp(targetPos, Math.min(1, dt * poseLerp));
    this.currentRot.x = THREE.MathUtils.lerp(this.currentRot.x, targetRotX, Math.min(1, dt * poseLerp));
    this.currentRot.y = THREE.MathUtils.lerp(this.currentRot.y, targetRotY, Math.min(1, dt * poseLerp));
    this.currentRot.z = THREE.MathUtils.lerp(this.currentRot.z, targetRotZ, Math.min(1, dt * poseLerp));

    this.root.position.copy(this.currentPos);
    this.root.rotation.copy(this.currentRot);

    // 2. Walk / Tactical Sprint Bobbing & Mouse Inertia Sway
    const adsScale = isADS ? 0.16 : 1.0;
    if (moveSpeed > 0.05) {
      const freq = isSprinting ? 14.5 : 9.5;
      this.bobPhase += dt * freq * Math.min(1.4, moveSpeed);
    } else {
      this.bobPhase += dt * 1.6; // subtle breathing idle
    }

    const bobAmp = (moveSpeed > 0.05 ? (isSprinting ? 0.016 : 0.008) : 0.0015) * adsScale;
    const bobX = Math.cos(this.bobPhase * 0.5) * bobAmp;
    const bobY = Math.abs(Math.sin(this.bobPhase)) * bobAmp;

    this.swayX = THREE.MathUtils.lerp(this.swayX, -mouseDeltaX * 0.00018 * adsScale, dt * 12);
    this.swayY = THREE.MathUtils.lerp(this.swayY, mouseDeltaY * 0.00018 * adsScale, dt * 12);

    this.swayGroup.position.set(bobX + this.swayX, -bobY + this.swayY, 0);
    this.swayGroup.rotation.set(this.swayY * 2.2, this.swayX * 2.2, -this.swayX * 3.0);

    // 3. Recoil & Bolt Recovery
    this.recoilZ = THREE.MathUtils.lerp(this.recoilZ, 0, dt * 18);
    this.recoilPitch = THREE.MathUtils.lerp(this.recoilPitch, 0, dt * 15);
    this.recoilRoll = THREE.MathUtils.lerp(this.recoilRoll, 0, dt * 14);
    this.boltCarrier.position.z = THREE.MathUtils.lerp(this.boltCarrier.position.z, -0.01, dt * 28);

    this.recoilGroup.position.set(0, 0, this.recoilZ);
    this.recoilGroup.rotation.set(this.recoilPitch, 0, this.recoilRoll);

    // 4. Muzzle Flash Decay
    if (this.muzzleFlashSprite.material.opacity > 0) {
      this.muzzleFlashSprite.material.opacity = Math.max(0, this.muzzleFlashSprite.material.opacity - dt * 26);
    }
    if (this.muzzleLight.intensity > 0) {
      this.muzzleLight.intensity = Math.max(0, this.muzzleLight.intensity - dt * 85);
    }
  }
}

// ============================================================================
// 4. ARTICULATED HUMANOID CYBER-SOLDIER AI
// ============================================================================
class CyberSoldier {
  constructor(scene, spawnPos, materials, difficultyMult = 1.0) {
    this.scene = scene;
    this.root = new THREE.Group();
    this.root.position.copy(spawnPos);
    this.scene.add(this.root);

    this.hp = 100 * difficultyMult;
    this.maxHp = this.hp;
    this.dead = false;
    this.deathTimer = 0;
    this.fallDirection = new THREE.Vector3((Math.random() - 0.5), 0, -1).normalize();

    // AI Tactical State Machine
    this.state = 'ADVANCE'; // ADVANCE, STRAFE, AIM_BURST, REPOSITION
    this.stateTimer = 1.0 + Math.random() * 1.5;
    this.strafeDir = Math.random() < 0.5 ? 1 : -1;
    this.burstRemaining = 0;
    this.fireCooldown = 0;
    this.walkCycle = Math.random() * Math.PI * 2;
    this.hitboxes = [];

    this.buildArticulatedBody(materials);
  }

  buildArticulatedBody(mats) {
    // Pelvis / Hips (root pivot at y = 0.96)
    this.hips = new THREE.Group();
    this.hips.position.y = 0.96;
    this.root.add(this.hips);

    const pelvisMesh = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.16, 0.24), mats.kevlar);
    pelvisMesh.castShadow = true;
    this.hips.add(pelvisMesh);

    // Armored Torso & Tactical Plate Carrier
    this.torso = new THREE.Group();
    this.torso.position.y = 0.12;
    this.hips.add(this.torso);

    const chest = new THREE.Mesh(new THREE.BoxGeometry(0.44, 0.48, 0.28), mats.kevlar);
    chest.position.y = 0.24;
    chest.castShadow = true;
    chest.receiveShadow = true;
    this.torso.add(chest);

    const frontPlate = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.34, 0.05), mats.armor);
    frontPlate.position.set(0, 0.26, 0.15);
    frontPlate.castShadow = true;
    this.torso.add(frontPlate);

    const backpack = new THREE.Mesh(new THREE.BoxGeometry(0.30, 0.36, 0.14), mats.kevlar);
    backpack.position.set(0, 0.25, -0.18);
    backpack.castShadow = true;
    this.torso.add(backpack);

    // Register Torso Hitbox
    chest.userData = { soldier: this, zone: 'TORSO' };
    frontPlate.userData = { soldier: this, zone: 'TORSO' };
    this.hitboxes.push(chest, frontPlate);

    // Articulated Head & Tactical Cyber Helmet
    this.headGroup = new THREE.Group();
    this.headGroup.position.set(0, 0.55, 0);
    this.torso.add(this.headGroup);

    const helmet = new THREE.Mesh(new THREE.SphereGeometry(0.145, 16, 14), mats.armor);
    helmet.scale.set(0.95, 1.08, 1.05);
    helmet.position.y = 0.11;
    helmet.castShadow = true;
    this.headGroup.add(helmet);

    // Glowing Crimson Tactical Visor
    const visor = new THREE.Mesh(
      new THREE.BoxGeometry(0.21, 0.068, 0.11),
      mats.visor
    );
    visor.position.set(0, 0.10, 0.105);
    this.headGroup.add(visor);

    helmet.userData = { soldier: this, zone: 'HEAD' };
    visor.userData = { soldier: this, zone: 'HEAD' };
    this.hitboxes.push(helmet, visor);

    // Articulated Legs (Left & Right)
    this.leftLeg = this.createLimb(-0.12, 0, mats.kevlar, mats.armor, true);
    this.rightLeg = this.createLimb(0.12, 0, mats.kevlar, mats.armor, true);
    this.hips.add(this.leftLeg.hip, this.rightLeg.hip);

    // Articulated Arms & Enemy Carbine
    this.leftArm = this.createLimb(-0.28, 0.43, mats.kevlar, mats.armor, false);
    this.rightArm = this.createLimb(0.28, 0.43, mats.kevlar, mats.armor, false);
    this.torso.add(this.leftArm.hip, this.rightArm.hip);

    // Enemy Tactical Rifle attached to Right Arm
    const rifleGroup = new THREE.Group();
    rifleGroup.position.set(-0.04, -0.44, 0.22);
    const body = new THREE.Mesh(new THREE.BoxGeometry(0.05, 0.07, 0.58), mats.armor);
    rifleGroup.add(body);

    // Telegraphed Red Targeting Laser Beam
    const laserGeo = new THREE.CylinderGeometry(0.004, 0.004, 24, 6);
    laserGeo.rotateX(Math.PI / 2);
    laserGeo.translate(0, 0, 12.2);
    this.laserMat = new THREE.MeshBasicMaterial({
      color: 0xff1e38,
      transparent: true,
      opacity: 0.0,
      blending: THREE.AdditiveBlending,
      depthWrite: false
    });
    this.laserBeam = new THREE.Mesh(laserGeo, this.laserMat);
    this.laserBeam.position.set(0, 0.02, 0.25);
    rifleGroup.add(this.laserBeam);

    this.muzzleLight = new THREE.PointLight(0xff7722, 0, 7);
    this.muzzleLight.position.set(0, 0.02, 0.35);
    rifleGroup.add(this.muzzleLight);

    this.rightArm.hip.add(rifleGroup);
    this.rifleGroup = rifleGroup;

    // Default aiming arm posture
    this.rightArm.hip.rotation.x = -1.25;
    this.rightArm.hip.rotation.y = 0.18;
    this.rightArm.knee.rotation.x = -0.35;

    this.leftArm.hip.rotation.x = -1.15;
    this.leftArm.hip.rotation.y = -0.45;
    this.leftArm.knee.rotation.x = -0.55;
  }

  createLimb(x, y, upperMat, lowerMat, isLeg) {
    const hip = new THREE.Group();
    hip.position.set(x, y, 0);

    const upperLen = isLeg ? 0.46 : 0.30;
    const lowerLen = isLeg ? 0.46 : 0.28;
    const radius = isLeg ? 0.078 : 0.058;

    const upper = new THREE.Mesh(new THREE.BoxGeometry(radius * 2, upperLen, radius * 2), upperMat);
    upper.position.y = -upperLen * 0.5;
    upper.castShadow = true;
    upper.userData = { soldier: this, zone: 'LIMB' };
    this.hitboxes.push(upper);
    hip.add(upper);

    const knee = new THREE.Group();
    knee.position.y = -upperLen;
    hip.add(knee);

    const lower = new THREE.Mesh(new THREE.BoxGeometry(radius * 1.8, lowerLen, radius * 1.8), lowerMat);
    lower.position.y = -lowerLen * 0.5;
    lower.castShadow = true;
    lower.userData = { soldier: this, zone: 'LIMB' };
    this.hitboxes.push(lower);
    knee.add(lower);

    return { hip, knee };
  }

  takeDamage(amount, hitZone, impactDir) {
    if (this.dead) return false;
    this.hp -= amount;
    if (this.hp <= 0) {
      this.hp = 0;
      this.dead = true;
      this.laserMat.opacity = 0;
      this.muzzleLight.intensity = 0;
      this.fallDirection.copy(impactDir).setY(0).normalize();
      return true; // killed
    }
    // Flinch reaction
    this.torso.rotation.x = -0.18;
    if (this.state === 'ADVANCE') {
      this.state = 'STRAFE';
      this.stateTimer = 1.2;
    }
    return false;
  }

  update(dt, playerPos, colliders, onEnemyShoot) {
    if (this.dead) {
      this.deathTimer += dt;
      // Ragdoll-like collapse onto wet asphalt
      const fallProgress = Math.min(1, this.deathTimer * 3.2);
      const ease = 1 - Math.pow(1 - fallProgress, 3);
      this.root.rotation.x = -ease * (Math.PI * 0.48);
      this.root.position.y = THREE.MathUtils.lerp(0, 0.16, ease);
      this.leftLeg.knee.rotation.x = ease * 0.65;
      this.rightArm.hip.rotation.x = THREE.MathUtils.lerp(-1.25, 0.2, ease);
      return;
    }

    // Recover flinch
    this.torso.rotation.x = THREE.MathUtils.lerp(this.torso.rotation.x, 0, dt * 10);
    this.muzzleLight.intensity = Math.max(0, this.muzzleLight.intensity - dt * 60);

    const pos = this.root.position;
    const toPlayer = new THREE.Vector3().subVectors(playerPos, pos);
    toPlayer.y = 0;
    const dist = toPlayer.length();
    const dirToPlayer = toPlayer.clone().normalize();

    // Smoothly face player
    const targetYaw = Math.atan2(dirToPlayer.x, dirToPlayer.z);
    let diff = targetYaw - this.root.rotation.y;
    while (diff > Math.PI) diff -= Math.PI * 2;
    while (diff < -Math.PI) diff += Math.PI * 2;
    this.root.rotation.y += diff * Math.min(1, dt * 8);

    // Line-of-sight raycast check against cover
    const eyeOrigin = new THREE.Vector3(pos.x, 1.55, pos.z);
    const targetEye = new THREE.Vector3(playerPos.x, playerPos.y - 0.15, playerPos.z);
    const losDir = new THREE.Vector3().subVectors(targetEye, eyeOrigin).normalize();
    const losRay = new THREE.Raycaster(eyeOrigin, losDir, 0.5, dist);
    const hits = losRay.intersectObjects(colliders, false);
    const hasLOS = hits.length === 0;

    // Tactical State Transitions
    this.stateTimer -= dt;
    if (this.stateTimer <= 0) {
      if (!hasLOS || dist > 26) {
        this.state = 'ADVANCE';
        this.stateTimer = 1.4 + Math.random() * 1.2;
      } else if (this.state === 'AIM_BURST') {
        this.state = 'STRAFE';
        this.strafeDir = Math.random() < 0.5 ? 1 : -1;
        this.stateTimer = 1.2 + Math.random() * 1.4;
      } else {
        this.state = 'AIM_BURST';
        this.burstRemaining = 3 + Math.floor(Math.random() * 3);
        this.fireCooldown = 0.55; // Telegraph laser before shooting
        this.stateTimer = 2.0;
      }
    }

    // Movement Execution
    let moveVec = new THREE.Vector3();
    const rightVec = new THREE.Vector3(-dirToPlayer.z, 0, dirToPlayer.x);

    if (this.state === 'ADVANCE') {
      moveVec.copy(dirToPlayer).multiplyScalar(3.3);
      moveVec.addScaledVector(rightVec, this.strafeDir * 0.9);
      this.laserMat.opacity = THREE.MathUtils.lerp(this.laserMat.opacity, 0.0, dt * 10);
    } else if (this.state === 'STRAFE') {
      moveVec.copy(rightVec).multiplyScalar(this.strafeDir * 2.8);
      if (dist < 9) moveVec.addScaledVector(dirToPlayer, -1.5);
      this.laserMat.opacity = THREE.MathUtils.lerp(this.laserMat.opacity, 0.18, dt * 8);
    } else if (this.state === 'AIM_BURST') {
      // Plant feet, project bright laser sight, fire burst
      this.laserMat.opacity = THREE.MathUtils.lerp(this.laserMat.opacity, 0.85, dt * 12);
      if (hasLOS && this.burstRemaining > 0) {
        this.fireCooldown -= dt;
        if (this.fireCooldown <= 0) {
          this.burstRemaining--;
          this.fireCooldown = 0.16;
          this.muzzleLight.intensity = 5.0;
          const muzzleWorld = new THREE.Vector3();
          this.muzzleLight.getWorldPosition(muzzleWorld);
          onEnemyShoot(muzzleWorld, dist, hasLOS);
        }
      }
    }

    // Apply Movement with Obstacle Sliding
    const speed = moveVec.length();
    if (speed > 0.05) {
      const nextX = pos.x + moveVec.x * dt;
      const nextZ = pos.z + moveVec.z * dt;
      if (!this.checkObstacleCollision(nextX, pos.z, colliders)) pos.x = nextX;
      else this.strafeDir *= -1;

      if (!this.checkObstacleCollision(pos.x, nextZ, colliders)) pos.z = nextZ;
      else this.strafeDir *= -1;

      // Clamp to arena bounds
      pos.x = THREE.MathUtils.clamp(pos.x, -34, 34);
      pos.z = THREE.MathUtils.clamp(pos.z, -34, 34);

      // Articulated Stride Animation
      this.walkCycle += dt * speed * 3.1;
      const swing = Math.sin(this.walkCycle) * 0.58;
      this.leftLeg.hip.rotation.x = swing;
      this.rightLeg.hip.rotation.x = -swing;
      this.leftLeg.knee.rotation.x = Math.max(0, -swing * 0.7);
      this.rightLeg.knee.rotation.x = Math.max(0, swing * 0.7);
      this.hips.position.y = 0.96 + Math.abs(Math.cos(this.walkCycle)) * 0.035;
    } else {
      // Combat crouch-ready stance
      this.leftLeg.hip.rotation.x = THREE.MathUtils.lerp(this.leftLeg.hip.rotation.x, -0.15, dt * 8);
      this.rightLeg.hip.rotation.x = THREE.MathUtils.lerp(this.rightLeg.hip.rotation.x, 0.15, dt * 8);
      this.leftLeg.knee.rotation.x = THREE.MathUtils.lerp(this.leftLeg.knee.rotation.x, 0.2, dt * 8);
      this.rightLeg.knee.rotation.x = THREE.MathUtils.lerp(this.rightLeg.knee.rotation.x, 0.2, dt * 8);
      this.hips.position.y = THREE.MathUtils.lerp(this.hips.position.y, 0.93, dt * 8);
    }
  }

  checkObstacleCollision(x, z, colliders) {
    const r = 0.55;
    for (const boxMesh of colliders) {
      const b = boxMesh.userData.bounds;
      if (!b) continue;
      if (x + r > b.min.x && x - r < b.max.x && z + r > b.min.z && z - r < b.max.z) {
        return true;
      }
    }
    return false;
  }

  dispose() {
    this.scene.remove(this.root);
  }
}

// ============================================================================
// 5. MAIN GAME ENGINE & CYBER-URBAN ENVIRONMENT
// ============================================================================
class NightfallEngine {
  constructor() {
    this.renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    this.renderer.setSize(window.innerWidth, window.innerHeight);
    this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    this.renderer.toneMapping = THREE.ACESFilmicToneMapping;
    this.renderer.toneMappingExposure = 1.1;
    this.renderer.shadowMap.enabled = true;
    this.renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    document.body.appendChild(this.renderer.domElement);

    this.scene = new THREE.Scene();
    this.scene.fog = new THREE.FogExp2(0x0b111b, 0.022);

    const skyEnv = ProceduralTextures.createSkyEnvironment(this.renderer);
    this.scene.background = skyEnv.background;
    this.scene.environment = skyEnv.envMap;

    this.camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.06, 160);
    this.camera.rotation.order = 'YXZ';
    this.scene.add(this.camera);

    // Post-Processing: RenderPass + UnrealBloomPass
    this.composer = new EffectComposer(this.renderer);
    this.composer.addPass(new RenderPass(this.scene, this.camera));
    this.bloomPass = new UnrealBloomPass(
      new THREE.Vector2(window.innerWidth, window.innerHeight),
      0.52,  // strength
      0.45,  // radius
      0.84   // threshold
    );
    this.composer.addPass(this.bloomPass);

    this.controls = new PointerLockControls(this.camera, document.body);
    this.audio = new TacticalAudio();

    // Shared PBR Materials
    const gunmetalPBR = ProceduralTextures.createGunmetalPBR();
    const carbonPBR = ProceduralTextures.createCarbonFiberPBR();
    this.weapon = new TacticalWeaponViewmodel(this.camera, gunmetalPBR, carbonPBR);

    this.soldierMaterials = {
      kevlar: new THREE.MeshStandardMaterial({
        map: carbonPBR.map,
        roughnessMap: carbonPBR.roughnessMap,
        color: 0x1e2530,
        metalness: 0.25,
        roughness: 0.65
      }),
      armor: new THREE.MeshStandardMaterial({
        map: gunmetalPBR.map,
        roughnessMap: gunmetalPBR.roughnessMap,
        color: 0x2b3440,
        metalness: 0.85,
        roughness: 0.26
      }),
      visor: new THREE.MeshStandardMaterial({
        color: 0xff1e38,
        emissive: 0xff1e38,
        emissiveIntensity: 3.2,
        roughness: 0.1
      })
    };

    // World & Dynamic Entity Lists
    this.colliders = [];
    this.flickerLights = [];
    this.soldiers = [];
    this.tracers = [];
    this.casings = [];
    this.impacts = [];

    // Player Physics & Combat State
    this.playerPos = new THREE.Vector3(0, 1.72, 26);
    this.playerVel = new THREE.Vector3();
    this.playerHeight = 1.72;
    this.isGrounded = true;
    this.isCrouching = false;
    this.isSprinting = false;
    this.isADS = false;
    this.isFiring = false;
    this.isReloading = false;
    this.reloadTimer = 0;
    this.reloadDuration = 1.35;

    this.hp = 100;
    this.maxHp = 100;
    this.lastDamageTime = 0;

    this.magAmmo = 30;
    this.magSize = 30;
    this.reserveAmmo = 150;
    this.fireMode = 'AUTO'; // AUTO or SEMI
    this.fireTimer = 0;
    this.fireRate = 0.092; // ~650 RPM

    this.camRecoilPitch = 0;
    this.camRecoilYaw = 0;
    this.mouseDeltaX = 0;
    this.mouseDeltaY = 0;

    this.wave = 1;
    this.kills = 0;
    this.waveClearDelay = 0;
    this.gameOver = false;

    this.keys = {};
    this.clock = new THREE.Clock();

    this.buildCyberpunkCourtyard();
    this.buildRainSystem();
    this.bindEvents();
    this.spawnWave(this.wave);
    this.updateHUD();
  }

  buildCyberpunkCourtyard() {
    // 1. Wet Cracked Asphalt Floor
    const asphaltPBR = ProceduralTextures.createAsphaltPBR(16, 16);
    const groundMat = new THREE.MeshStandardMaterial({
      map: asphaltPBR.map,
      roughnessMap: asphaltPBR.roughnessMap,
      bumpMap: asphaltPBR.bumpMap,
      bumpScale: 0.025,
      metalness: 0.18,
      roughness: 0.35
    });
    const ground = new THREE.Mesh(new THREE.PlaneGeometry(80, 80), groundMat);
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    this.scene.add(ground);

    // 2. Concrete Brutalist Perimeter Walls & Buildings
    const concretePBR = ProceduralTextures.createConcretePBR(6, 3);
    const wallMat = new THREE.MeshStandardMaterial({
      map: concretePBR.map,
      roughnessMap: concretePBR.roughnessMap,
      bumpMap: concretePBR.bumpMap,
      bumpScale: 0.03,
      roughness: 0.72,
      metalness: 0.1
    });

    const perimeter = [
      { x: 0, y: 7, z: -38, w: 78, h: 14, d: 2 },
      { x: 0, y: 7, z: 38, w: 78, h: 14, d: 2 },
      { x: -38, y: 7, z: 0, w: 2, h: 14, d: 78 },
      { x: 38, y: 7, z: 0, w: 2, h: 14, d: 78 }
    ];
    for (const p of perimeter) {
      const m = new THREE.Mesh(new THREE.BoxGeometry(p.w, p.h, p.d), wallMat);
      m.position.set(p.x, p.y, p.z);
      m.receiveShadow = true;
      this.scene.add(m);
    }

    // 3. Corrugated Shipping Containers
    const containerBlue = ProceduralTextures.createCorrugatedMetalPBR('#1d354d');
    const containerRust = ProceduralTextures.createCorrugatedMetalPBR('#4a251d');
    const containerSlate = ProceduralTextures.createCorrugatedMetalPBR('#262e38');

    const containerConfigs = [
      { x: -14, y: 1.45, z: -10, w: 2.6, h: 2.9, d: 6.4, ry: 0.12, pbr: containerBlue },
      { x: -14, y: 4.35, z: -10, w: 2.6, h: 2.9, d: 6.4, ry: 0.08, pbr: containerRust },
      { x: 15, y: 1.45, z: -4, w: 2.6, h: 2.9, d: 6.4, ry: -0.22, pbr: containerSlate },
      { x: 12, y: 1.45, z: 13, w: 6.4, h: 2.9, d: 2.6, ry: 0.05, pbr: containerRust },
      { x: -16, y: 1.45, z: 12, w: 6.4, h: 2.9, d: 2.6, ry: -0.15, pbr: containerBlue },
      { x: 0, y: 1.45, z: -22, w: 6.8, h: 2.9, d: 2.6, ry: 0.0, pbr: containerSlate }
    ];

    for (const c of containerConfigs) {
      const mat = new THREE.MeshStandardMaterial({
        map: c.pbr.map,
        bumpMap: c.pbr.bumpMap,
        bumpScale: 0.04,
        roughnessMap: c.pbr.roughnessMap,
        metalness: 0.65,
        roughness: 0.42
      });
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(c.w, c.h, c.d), mat);
      mesh.position.set(c.x, c.y, c.z);
      mesh.rotation.y = c.ry;
      mesh.castShadow = true;
      mesh.receiveShadow = true;
      mesh.updateMatrixWorld();
      mesh.userData.bounds = new THREE.Box3().setFromObject(mesh);
      this.scene.add(mesh);
      this.colliders.push(mesh);
    }

    // 4. Concrete Jersey Barriers (Tactical Waist-High Cover)
    const barrierPBR = ProceduralTextures.createConcretePBR(2, 1);
    const barrierMat = new THREE.MeshStandardMaterial({
      map: barrierPBR.map,
      roughnessMap: barrierPBR.roughnessMap,
      bumpMap: barrierPBR.bumpMap,
      bumpScale: 0.025,
      roughness: 0.78
    });

    const barriers = [
      { x: -5.5, z: 16, ry: 0.15 },
      { x: 5.5, z: 15, ry: -0.18 },
      { x: -6.5, z: 2, ry: -0.1 },
      { x: 6.0, z: -12, ry: 0.22 },
      { x: -4.5, z: -14, ry: -0.12 },
      { x: 0, z: 6, ry: 0.0 }
    ];

    for (const b of barriers) {
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(3.4, 1.12, 0.72), barrierMat);
      mesh.position.set(b.x, 0.56, b.z);
      mesh.rotation.y = b.ry;
      mesh.castShadow = true;
      mesh.receiveShadow = true;
      mesh.updateMatrixWorld();
      mesh.userData.bounds = new THREE.Box3().setFromObject(mesh);
      this.scene.add(mesh);
      this.colliders.push(mesh);

      // Hazard reflective strip on barrier
      const strip = new THREE.Mesh(
        new THREE.BoxGeometry(3.2, 0.08, 0.75),
        new THREE.MeshStandardMaterial({ color: 0xf59e0b, emissive: 0xd97706, emissiveIntensity: 0.6 })
      );
      strip.position.set(b.x, 0.92, b.z);
      strip.rotation.y = b.ry;
      this.scene.add(strip);
    }

    // 5. Overhead Lighting, Sodium-Vapor Streetlamps & Cyberpunk Neon Signage
    const hemiLight = new THREE.HemisphereLight(0x3b5984, 0x0b0f17, 0.75);
    this.scene.add(hemiLight);

    const moonDirLight = new THREE.DirectionalLight(0x6488b8, 1.35);
    moonDirLight.position.set(22, 36, 18);
    moonDirLight.castShadow = true;
    moonDirLight.shadow.mapSize.set(2048, 2048);
    moonDirLight.shadow.camera.near = 5;
    moonDirLight.shadow.camera.far = 95;
    const d = 38;
    moonDirLight.shadow.camera.left = -d;
    moonDirLight.shadow.camera.right = d;
    moonDirLight.shadow.camera.top = d;
    moonDirLight.shadow.camera.bottom = -d;
    moonDirLight.shadow.bias = -0.0005;
    this.scene.add(moonDirLight);

    // Sodium-vapor industrial lamps (warm amber) + Cyber neon accents (cyan/magenta)
    const streetLamps = [
      { x: -10, y: 6.5, z: 8, color: 0xff9d3b, intensity: 28, flicker: true },
      { x: 10, y: 6.5, z: -8, color: 0xff9d3b, intensity: 28, flicker: false },
      { x: -11, y: 6.5, z: -20, color: 0x38bdf8, intensity: 32, flicker: true },
      { x: 12, y: 6.5, z: 18, color: 0xf43f5e, intensity: 26, flicker: false }
    ];

    for (const lamp of streetLamps) {
      const pole = new THREE.Mesh(
        new THREE.CylinderGeometry(0.08, 0.11, lamp.y, 8),
        new THREE.MeshStandardMaterial({ color: 0x1e293b, metalness: 0.8, roughness: 0.3 })
      );
      pole.position.set(lamp.x, lamp.y * 0.5, lamp.z);
      this.scene.add(pole);

      const bulb = new THREE.Mesh(
        new THREE.BoxGeometry(0.65, 0.14, 0.28),
        new THREE.MeshBasicMaterial({ color: lamp.color })
      );
      bulb.position.set(lamp.x, lamp.y, lamp.z);
      this.scene.add(bulb);

      const ptLight = new THREE.PointLight(lamp.color, lamp.intensity, 28, 1.7);
      ptLight.position.set(lamp.x, lamp.y - 0.35, lamp.z);
      ptLight.castShadow = true;
      ptLight.shadow.mapSize.set(512, 512);
      this.scene.add(ptLight);

      if (lamp.flicker) {
        this.flickerLights.push({ light: ptLight, bulb, baseIntensity: lamp.intensity, phase: Math.random() * 10 });
      }
    }

    // Glowing Cyberpunk Neon Billboards on Perimeter Walls (Reflects in wet asphalt!)
    const neonSigns = [
      { x: -16, y: 5.5, z: -36.8, w: 9, h: 1.6, ry: 0, color: 0x00f0ff },
      { x: 16, y: 6.2, z: -36.8, w: 7, h: 2.2, ry: 0, color: 0xff1e56 },
      { x: -36.8, y: 5.8, z: -6, w: 8, h: 1.8, ry: Math.PI / 2, color: 0x38bdf8 },
      { x: 36.8, y: 5.4, z: 4, w: 8, h: 1.8, ry: -Math.PI / 2, color: 0xf59e0b }
    ];
    for (const s of neonSigns) {
      const signMesh = new THREE.Mesh(
        new THREE.PlaneGeometry(s.w, s.h),
        new THREE.MeshBasicMaterial({ color: s.color, side: THREE.DoubleSide })
      );
      signMesh.position.set(s.x, s.y, s.z);
      signMesh.rotation.y = s.ry;
      this.scene.add(signMesh);
    }
  }

  buildRainSystem() {
    const count = 2400;
    const positions = new Float32Array(count * 3);
    for (let i = 0; i < count; i++) {
      positions[i * 3] = (Math.random() - 0.5) * 72;
      positions[i * 3 + 1] = Math.random() * 22;
      positions[i * 3 + 2] = (Math.random() - 0.5) * 72;
    }
    const geo = new THREE.BufferGeometry();
    geo.setAttribute('position', new THREE.BufferAttribute(positions, 3));
    const mat = new THREE.PointsMaterial({
      color: 0x94a3b8,
      size: 0.085,
      transparent: true,
      opacity: 0.45,
      depthWrite: false
    });
    this.rainPoints = new THREE.Points(geo, mat);
    this.scene.add(this.rainPoints);
  }

  spawnWave(waveNum) {
    const count = Math.min(9, 3 + waveNum);
    const spawnZones = [
      new THREE.Vector3(-22, 0, -28),
      new THREE.Vector3(0, 0, -30),
      new THREE.Vector3(22, 0, -28),
      new THREE.Vector3(-26, 0, -14),
      new THREE.Vector3(26, 0, -14),
      new THREE.Vector3(-24, 0, 2),
      new THREE.Vector3(24, 0, 4)
    ];

    for (let i = 0; i < count; i++) {
      const base = spawnZones[i % spawnZones.length];
      const pos = base.clone().add(new THREE.Vector3((Math.random() - 0.5) * 4, 0, (Math.random() - 0.5) * 4));
      const soldier = new CyberSoldier(this.scene, pos, this.soldierMaterials, 1 + (waveNum - 1) * 0.12);
      this.soldiers.push(soldier);
    }
    this.updateHUD();
  }

  bindEvents() {
    const deployBtn = document.getElementById('deploy-btn');
    const overlay = document.getElementById('menu-overlay');

    deployBtn.addEventListener('click', () => {
      this.audio.init();
      if (this.gameOver) this.resetGame();
      this.controls.lock();
    });

    this.controls.addEventListener('lock', () => {
      overlay.classList.add('hidden');
    });

    this.controls.addEventListener('unlock', () => {
      if (!this.gameOver) {
        document.getElementById('menu-title').textContent = 'TACTICAL PAUSE';
        document.getElementById('deploy-btn').textContent = 'RESUME OPERATION';
        overlay.classList.remove('hidden');
      }
    });

    window.addEventListener('keydown', (e) => {
      this.keys[e.code] = true;
      if (!this.controls.isLocked) return;

      if (e.code === 'KeyC') {
        this.isCrouching = !this.isCrouching;
        document.getElementById('stance-indicator').textContent =
          this.isCrouching ? 'STANCE // CROUCHED' : 'STANCE // UPRIGHT';
      }
      if (e.code === 'Space' && this.isGrounded) {
        this.playerVel.y = 6.2;
        this.isGrounded = false;
        this.isCrouching = false;
      }
      if (e.code === 'KeyR') {
        this.startReload();
      }
      if (e.code === 'KeyB') {
        this.fireMode = this.fireMode === 'AUTO' ? 'SEMI' : 'AUTO';
        document.getElementById('fire-mode').textContent = this.fireMode;
        this.audio.playDryFire();
      }
    });

    window.addEventListener('keyup', (e) => {
      this.keys[e.code] = false;
    });

    window.addEventListener('mousemove', (e) => {
      if (!this.controls.isLocked) return;
      this.mouseDeltaX += e.movementX;
      this.mouseDeltaY += e.movementY;
    });

    window.addEventListener('mousedown', (e) => {
      if (!this.controls.isLocked) return;
      if (e.button === 0) {
        this.isFiring = true;
        if (this.fireMode === 'SEMI') this.fireWeapon();
      } else if (e.button === 2) {
        this.isADS = true;
        this.isSprinting = false;
      }
    });

    window.addEventListener('mouseup', (e) => {
      if (e.button === 0) this.isFiring = false;
      if (e.button === 2) this.isADS = false;
    });

    window.addEventListener('contextmenu', (e) => e.preventDefault());

    window.addEventListener('resize', () => {
      this.camera.aspect = window.innerWidth / window.innerHeight;
      this.camera.updateProjectionMatrix();
      this.renderer.setSize(window.innerWidth, window.innerHeight);
      this.composer.setSize(window.innerWidth, window.innerHeight);
    });
  }

  startReload() {
    if (this.isReloading || this.magAmmo === this.magSize || this.reserveAmmo <= 0) return;
    this.isReloading = true;
    this.isADS = false;
    this.reloadTimer = 0;
    this.audio.playReload();
  }

  fireWeapon() {
    if (this.isReloading) return;
    if (this.magAmmo <= 0) {
      this.audio.playDryFire();
      this.startReload();
      return;
    }

    this.magAmmo--;
    this.fireTimer = this.fireRate;
    this.isSprinting = false;

    this.audio.playSuppressedShot();
    this.weapon.triggerFire();

    // Procedural Camera Kick & Recoil
    const kickScale = this.isADS ? 0.58 : 1.0;
    this.camRecoilPitch += (0.014 + Math.random() * 0.006) * kickScale;
    this.camRecoilYaw += (Math.random() - 0.5) * 0.012 * kickScale;

    // Eject Spinning Brass Shell Casing
    this.spawnShellCasing();

    // Hitscan Raycast from Exact Screen Center
    const raycaster = new THREE.Raycaster();
    raycaster.setFromCamera(new THREE.Vector2(0, 0), this.camera);

    // Gather all enemy hitboxes + environment colliders
    const enemyMeshes = [];
    for (const s of this.soldiers) {
      if (!s.dead) enemyMeshes.push(...s.hitboxes);
    }

    const targets = [...enemyMeshes, ...this.colliders];
    const hits = raycaster.intersectObjects(targets, false);

    const muzzlePos = new THREE.Vector3();
    this.weapon.getMuzzleWorldPosition(muzzlePos);
    let endPoint = raycaster.ray.origin.clone().addScaledVector(raycaster.ray.direction, 85);

    if (hits.length > 0) {
      const hit = hits[0];
      endPoint.copy(hit.point);

      if (hit.object.userData && hit.object.userData.soldier) {
        const soldier = hit.object.userData.soldier;
        const zone = hit.object.userData.zone;
        const isHeadshot = zone === 'HEAD';
        const dmg = isHeadshot ? 76 : (zone === 'TORSO' ? 36 : 24);

        this.triggerHitmarker(isHeadshot);
        this.audio.playHitmarker(isHeadshot);
        this.spawnImpactSpark(hit.point, hit.face ? hit.face.normal : new THREE.Vector3(0, 1, 0), isHeadshot ? 0xff2a3c : 0xffaa44);

        const killed = soldier.takeDamage(dmg, zone, raycaster.ray.direction);
        if (killed) {
          this.kills++;
          this.addKillfeedEntry(isHeadshot);
        }
      } else {
        // Wall / Cover bullet impact spark & decal
        const normal = hit.face ? hit.face.normal.clone().transformDirection(hit.object.matrixWorld) : new THREE.Vector3(0, 1, 0);
        this.spawnImpactSpark(hit.point, normal, 0xffb84d);
      }
    }

    // Supersonic Tracer Streak
    this.spawnTracer(muzzlePos, endPoint);
    this.updateHUD();
  }

  spawnShellCasing() {
    const geo = new THREE.CylinderGeometry(0.0045, 0.0045, 0.024, 8);
    const mat = new THREE.MeshStandardMaterial({
      color: 0xd4a438,
      metalness: 0.92,
      roughness: 0.22
    });
    const mesh = new THREE.Mesh(geo, mat);

    const ejectPos = new THREE.Vector3();
    this.weapon.getEjectionWorldPosition(ejectPos);
    mesh.position.copy(ejectPos);

    // Eject right and slightly up/back relative to camera
    const right = new THREE.Vector3(1, 0, 0).applyQuaternion(this.camera.quaternion);
    const up = new THREE.Vector3(0, 1, 0).applyQuaternion(this.camera.quaternion);
    const vel = right.multiplyScalar(2.4 + Math.random() * 0.9)
      .addScaledVector(up, 1.6 + Math.random() * 0.6);

    this.scene.add(mesh);
    this.casings.push({
      mesh,
      vel,
      angVel: new THREE.Vector3(18 + Math.random() * 12, 14 + Math.random() * 12, 22),
      bounces: 0,
      life: 3.2
    });
  }

  spawnTracer(start, end) {
    const dir = new THREE.Vector3().subVectors(end, start);
    const len = dir.length();
    if (len < 0.2) return;

    const geo = new THREE.CylinderGeometry(0.006, 0.006, Math.min(len, 6.5), 6);
    geo.rotateX(Math.PI / 2);
    const mat = new THREE.MeshBasicMaterial({
      color: 0xffe6a3,
      transparent: true,
      opacity: 0.85,
      blending: THREE.AdditiveBlending,
      depthWrite: false
    });
    const mesh = new THREE.Mesh(geo, mat);
    const mid = start.clone().lerp(end, 0.35);
    mesh.position.copy(mid);
    mesh.lookAt(end);
    this.scene.add(mesh);
    this.tracers.push({ mesh, life: 0.065, maxLife: 0.065 });
  }

  spawnImpactSpark(point, normal, colorHex) {
    const light = new THREE.PointLight(colorHex, 4.5, 4.5);
    light.position.copy(point).addScaledVector(normal, 0.12);
    this.scene.add(light);

    // Scorch decal mark
    const decal = new THREE.Mesh(
      new THREE.CircleGeometry(0.055, 8),
      new THREE.MeshBasicMaterial({ color: 0x090b0e, transparent: true, opacity: 0.85, depthWrite: false })
    );
    decal.position.copy(point).addScaledVector(normal, 0.008);
    decal.lookAt(point.clone().add(normal));
    this.scene.add(decal);

    this.impacts.push({ light, decal, life: 0.08, decalLife: 12.0 });
  }

  triggerHitmarker(isHeadshot) {
    const hm = document.getElementById('hitmarker');
    hm.classList.remove('active', 'headshot');
    void hm.offsetWidth;
    hm.classList.add('active');
    if (isHeadshot) hm.classList.add('headshot');
    clearTimeout(this.hmTimeout);
    this.hmTimeout = setTimeout(() => hm.classList.remove('active', 'headshot'), 110);
  }

  addKillfeedEntry(isHeadshot) {
    const kf = document.getElementById('killfeed');
    const div = document.createElement('div');
    div.className = isHeadshot ? 'kf-entry hs' : 'kf-entry';
    div.textContent = isHeadshot ? 'SPECTRE-1  [HEADSHOT]  CYBER-MERC' : 'SPECTRE-1  [MK18]  CYBER-MERC';
    kf.appendChild(div);
    setTimeout(() => div.remove(), 3200);
  }

  onEnemyShoot(muzzleWorld, dist, hasLOS) {
    this.audio.playEnemyShot(dist);

    // Tracer from enemy to player area
    const spread = Math.min(2.2, dist * 0.065);
    const aimPoint = this.playerPos.clone().add(new THREE.Vector3(
      (Math.random() - 0.5) * spread,
      -0.2 + (Math.random() - 0.5) * spread * 0.6,
      (Math.random() - 0.5) * spread
    ));
    this.spawnTracer(muzzleWorld, aimPoint);

    // Hit chance calculation
    const hitChance = hasLOS ? Math.max(0.14, 0.44 - dist * 0.01) : 0;
    if (Math.random() < hitChance && !this.gameOver) {
      this.hp = Math.max(0, this.hp - 12);
      this.lastDamageTime = performance.now();
      this.audio.playPlayerHurt();
      this.camRecoilPitch += 0.018;
      this.camRecoilYaw += (Math.random() - 0.5) * 0.025;
      this.updateHUD();

      if (this.hp <= 0) {
        this.triggerGameOver();
      }
    }
  }

  triggerGameOver() {
    this.gameOver = true;
    this.controls.unlock();
    const overlay = document.getElementById('menu-overlay');
    document.getElementById('menu-title').textContent = 'OPERATOR KIA';
    document.getElementById('menu-subtitle').textContent =
      `Eliminations: ${this.kills} // Waves Survived: ${this.wave}. Sector 09 remains under hostile control.`;
    document.getElementById('deploy-btn').textContent = 'REDEPLOY';
    overlay.classList.remove('hidden');
  }

  resetGame() {
    for (const s of this.soldiers) s.dispose();
    this.soldiers = [];
    this.hp = 100;
    this.magAmmo = 30;
    this.reserveAmmo = 150;
    this.wave = 1;
    this.kills = 0;
    this.gameOver = false;
    this.isReloading = false;
    this.isCrouching = false;
    this.playerPos.set(0, 1.72, 26);
    this.playerVel.set(0, 0, 0);
    this.spawnWave(1);
    this.updateHUD();
  }

  updateHUD() {
    const aliveCount = this.soldiers.filter(s => !s.dead).length;
    document.getElementById('hud-enemies').textContent = aliveCount;
    document.getElementById('hud-wave').textContent = this.wave;
    document.getElementById('hud-kills').textContent = this.kills;

    const magEl = document.getElementById('ammo-mag');
    magEl.textContent = this.magAmmo;
    magEl.classList.toggle('low', this.magAmmo <= 7);
    document.getElementById('ammo-reserve').textContent = this.reserveAmmo;
    document.getElementById('reload-prompt').style.opacity =
      (this.magAmmo <= 7 && !this.isReloading) ? '1' : '0';

    const hpPct = Math.round((this.hp / this.maxHp) * 100);
    const fill = document.getElementById('health-bar-fill');
    fill.style.width = `${hpPct}%`;
    fill.style.backgroundColor = hpPct < 35 ? '#f43f5e' : '#e2e8f0';
    document.getElementById('health-label').textContent = `ARMOR INTEGRITY ${hpPct}%`;

    const vig = document.getElementById('damage-vignette');
    vig.style.opacity = hpPct < 100 ? ((100 - hpPct) / 100) * 0.92 : 0;
  }

  updatePlayer(dt) {
    // Health Regeneration after 4 seconds out of combat
    if (this.hp < this.maxHp && this.hp > 0 && (performance.now() - this.lastDamageTime) > 4000) {
      this.hp = Math.min(this.maxHp, this.hp + dt * 18);
      this.updateHUD();
    }
    this.audio.updateLowHealthBreathing(this.hp);

    // Smooth ADS FOV Interpolation (75 -> 50) & Crosshair Fade
    const targetFOV = this.isADS ? 50 : 75;
    this.camera.fov = THREE.MathUtils.lerp(this.camera.fov, targetFOV, Math.min(1, dt * 14));
    this.camera.updateProjectionMatrix();

    const ch = document.getElementById('crosshair');
    ch.style.opacity = this.isADS ? '0' : '1';

    // Movement Input
    const forward = new THREE.Vector3();
    this.camera.getWorldDirection(forward);
    forward.y = 0;
    forward.normalize();

    const right = new THREE.Vector3(-forward.z, 0, forward.x);
    const wishDir = new THREE.Vector3();
    if (this.keys['KeyW']) wishDir.add(forward);
    if (this.keys['KeyS']) wishDir.sub(forward);
    if (this.keys['KeyD']) wishDir.add(right);
    if (this.keys['KeyA']) wishDir.sub(right);
    if (wishDir.lengthSq() > 0) wishDir.normalize();

    this.isSprinting = Boolean(this.keys['ShiftLeft'] && this.keys['KeyW'] && !this.isADS && !this.isCrouching && !this.isReloading);

    let targetSpeed = 5.4;
    if (this.isCrouching) targetSpeed = 2.8;
    else if (this.isADS) targetSpeed = 3.1;
    else if (this.isSprinting) targetSpeed = 8.4;

    this.playerVel.x = THREE.MathUtils.lerp(this.playerVel.x, wishDir.x * targetSpeed, Math.min(1, dt * 12));
    this.playerVel.z = THREE.MathUtils.lerp(this.playerVel.z, wishDir.z * targetSpeed, Math.min(1, dt * 12));

    // Gravity & Jump
    this.playerVel.y -= 16.5 * dt;

    // Horizontal Collision Sliding
    const radius = 0.45;
    const nextX = this.playerPos.x + this.playerVel.x * dt;
    if (!this.checkPlayerCollision(nextX, this.playerPos.z, radius)) {
      this.playerPos.x = THREE.MathUtils.clamp(nextX, -36, 36);
    }
    const nextZ = this.playerPos.z + this.playerVel.z * dt;
    if (!this.checkPlayerCollision(this.playerPos.x, nextZ, radius)) {
      this.playerPos.z = THREE.MathUtils.clamp(nextZ, -36, 36);
    }

    // Crouch Height & Vertical Grounding
    const desiredEyeH = this.isCrouching ? 1.12 : 1.72;
    this.playerHeight = THREE.MathUtils.lerp(this.playerHeight, desiredEyeH, Math.min(1, dt * 12));

    this.playerPos.y += this.playerVel.y * dt;
    if (this.playerPos.y <= this.playerHeight) {
      this.playerPos.y = this.playerHeight;
      this.playerVel.y = 0;
      this.isGrounded = true;
    }

    // Head-bob + Camera Recoil Application
    const horizSpeed = Math.hypot(this.playerVel.x, this.playerVel.z);
    const headBob = horizSpeed > 0.3 && this.isGrounded
      ? Math.sin(performance.now() * (this.isSprinting ? 0.015 : 0.01)) * (this.isADS ? 0.008 : 0.028)
      : 0;

    this.camera.position.set(this.playerPos.x, this.playerPos.y + headBob, this.playerPos.z);

    // Apply & recover camera recoil
    this.camera.rotation.x += this.camRecoilPitch * dt * 18;
    this.camera.rotation.y += this.camRecoilYaw * dt * 18;
    this.camRecoilPitch = THREE.MathUtils.lerp(this.camRecoilPitch, 0, dt * 14);
    this.camRecoilYaw = THREE.MathUtils.lerp(this.camRecoilYaw, 0, dt * 14);

    // Dynamic Crosshair Spread
    const spread = 10 + horizSpeed * 1.6 + this.camRecoilPitch * 180;
    document.getElementById('ch-top').style.top = `${14 - spread * 0.5}px`;
    document.getElementById('ch-bottom').style.bottom = `${14 - spread * 0.5}px`;
    document.getElementById('ch-left').style.left = `${14 - spread * 0.5}px`;
    document.getElementById('ch-right').style.right = `${14 - spread * 0.5}px`;

    // Reload Progression
    if (this.isReloading) {
      this.reloadTimer += dt;
      if (this.reloadTimer >= this.reloadDuration) {
        const needed = this.magSize - this.magAmmo;
        const load = Math.min(needed, this.reserveAmmo);
        this.magAmmo += load;
        this.reserveAmmo -= load;
        this.isReloading = false;
        this.updateHUD();
      }
    }

    // Automatic Fire Timer
    if (this.fireTimer > 0) this.fireTimer -= dt;
    if (this.isFiring && this.fireMode === 'AUTO' && this.fireTimer <= 0) {
      this.fireWeapon();
    }

    // Update Viewmodel
    this.weapon.update(dt, {
      isADS: this.isADS,
      isSprinting: this.isSprinting,
      isReloading: this.isReloading,
      reloadProgress: this.reloadTimer / this.reloadDuration,
      moveSpeed: horizSpeed / 5.4,
      mouseDeltaX: this.mouseDeltaX,
      mouseDeltaY: this.mouseDeltaY
    });
    this.mouseDeltaX = 0;
    this.mouseDeltaY = 0;
  }

  checkPlayerCollision(x, z, r) {
    for (const c of this.colliders) {
      const b = c.userData.bounds;
      if (!b) continue;
      if (x + r > b.min.x && x - r < b.max.x && z + r > b.min.z && z - r < b.max.z) {
        return true;
      }
    }
    return false;
  }

  updateWorldEffects(dt) {
    // 1. Flickering Sodium-Vapor & Cyber Lights
    const t = performance.now() * 0.001;
    for (const fl of this.flickerLights) {
      const n = Math.sin(t * 23 + fl.phase) * Math.sin(t * 47 + fl.phase);
      const mult = n > 0.78 ? 0.15 : 1.0;
      fl.light.intensity = fl.baseIntensity * mult;
      fl.bulb.material.color.setHex(mult < 0.5 ? 0x111827 : fl.light.color.getHex());
    }

    // 2. Drifting Rain Particles
    const posAttr = this.rainPoints.geometry.attributes.position;
    for (let i = 0; i < posAttr.count; i++) {
      let y = posAttr.getY(i) - 19 * dt;
      let x = posAttr.getX(i) + 1.4 * dt;
      if (y < 0) y = 22;
      if (x > 36) x = -36;
      posAttr.setY(i, y);
      posAttr.setX(i, x);
    }
    posAttr.needsUpdate = true;

    // 3. Physical Spinning Brass Shell Casings
    for (let i = this.casings.length - 1; i >= 0; i--) {
      const c = this.casings[i];
      c.life -= dt;
      if (c.life <= 0) {
        this.scene.remove(c.mesh);
        c.mesh.geometry.dispose();
        c.mesh.material.dispose();
        this.casings.splice(i, 1);
        continue;
      }
      c.vel.y -= 14.5 * dt;
      c.mesh.position.addScaledVector(c.vel, dt);
      c.mesh.rotation.x += c.angVel.x * dt;
      c.mesh.rotation.y += c.angVel.y * dt;
      c.mesh.rotation.z += c.angVel.z * dt;

      if (c.mesh.position.y <= 0.012) {
        c.mesh.position.y = 0.012;
        if (Math.abs(c.vel.y) > 0.45) {
          c.vel.y = -c.vel.y * 0.45;
          c.vel.x *= 0.65;
          c.vel.z *= 0.65;
          c.angVel.multiplyScalar(0.6);
          if (c.bounces < 2) {
            this.audio.playShellClink();
            c.bounces++;
          }
        } else {
          c.vel.set(0, 0, 0);
          c.angVel.set(0, 0, 0);
        }
      }
    }

    // 4. Supersonic Tracer Streaks
    for (let i = this.tracers.length - 1; i >= 0; i--) {
      const tr = this.tracers[i];
      tr.life -= dt;
      if (tr.life <= 0) {
        this.scene.remove(tr.mesh);
        tr.mesh.geometry.dispose();
        tr.mesh.material.dispose();
        this.tracers.splice(i, 1);
      } else {
        tr.mesh.material.opacity = tr.life / tr.maxLife;
      }
    }

    // 5. Impact Sparks & Decals
    for (let i = this.impacts.length - 1; i >= 0; i--) {
      const imp = this.impacts[i];
      imp.life -= dt;
      imp.decalLife -= dt;
      if (imp.life <= 0 && imp.light) {
        this.scene.remove(imp.light);
        imp.light = null;
      }
      if (imp.decalLife <= 0) {
        this.scene.remove(imp.decal);
        imp.decal.geometry.dispose();
        imp.decal.material.dispose();
        this.impacts.splice(i, 1);
      }
    }

    // 6. AI Soldiers & Wave Progression
    let aliveCount = 0;
    for (let i = this.soldiers.length - 1; i >= 0; i--) {
      const s = this.soldiers[i];
      s.update(dt, this.playerPos, this.colliders, (muzzle, dist, los) => this.onEnemyShoot(muzzle, dist, los));
      if (!s.dead) {
        aliveCount++;
      } else if (s.deathTimer > 6.5) {
        s.dispose();
        this.soldiers.splice(i, 1);
      }
    }

    if (aliveCount === 0 && !this.gameOver) {
      this.waveClearDelay += dt;
      if (this.waveClearDelay > 2.5) {
        this.waveClearDelay = 0;
        this.wave++;
        this.reserveAmmo = Math.min(180, this.reserveAmmo + 60);
        this.spawnWave(this.wave);
      }
    }
  }

  animate() {
    requestAnimationFrame(() => this.animate());
    const dt = Math.min(0.05, this.clock.getDelta());

    if (this.controls.isLocked && !this.gameOver) {
      this.updatePlayer(dt);
      this.updateWorldEffects(dt);
    }

    this.composer.render();
  }
}

const game = new NightfallEngine();
game.animate();
</script>
</body>
</html>
