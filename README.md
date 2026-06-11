<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI Face Analyzer — Real-Time Detection</title>

  <!--
    ╔══════════════════════════════════════════════════════════╗
    ║  LIBRARY: @vladmandic/face-api (modern fork of           ║
    ║  justadudewhohacks/face-api.js) — IIFE build from CDN.   ║
    ║  This single script bundles TensorFlow/JS + FaceAPI and  ║
    ║  registers a global `faceapi` object on window.          ║
    ╚══════════════════════════════════════════════════════════╝
  -->
  <script src="https://cdn.jsdelivr.net/npm/@vladmandic/face-api/dist/face-api.js"></script>

  <style>
    /* ─────────────────────────────────────────────
       RESET & BASE
    ───────────────────────────────────────────── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg-dark:        #0b0f1a;
      --bg-card:        #111827;
      --accent:         #6366f1;       /* indigo-500  */
      --accent-glow:    #818cf8;       /* indigo-400  */
      --accent-dark:    #4338ca;       /* indigo-700  */
      --cyan:           #22d3ee;
      --green:          #4ade80;
      --yellow:         #facc15;
      --red:            #f87171;
      --text-primary:   #f1f5f9;
      --text-muted:     #94a3b8;
      --border:         rgba(99,102,241,.35);
      --shadow-glow:    0 0 40px rgba(99,102,241,.45),
                        0 0 80px rgba(99,102,241,.15);
    }

    html, body {
      height: 100%;
      background: var(--bg-dark);
      color: var(--text-primary);
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      overflow-x: hidden;
    }

    /* Animated grid background */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(99,102,241,.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(99,102,241,.04) 1px, transparent 1px);
      background-size: 40px 40px;
      pointer-events: none;
      z-index: 0;
    }

    /* ─────────────────────────────────────────────
       LAYOUT WRAPPER
    ───────────────────────────────────────────── */
    .page-wrapper {
      position: relative;
      z-index: 1;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 2rem 1rem 3rem;
      gap: 1.5rem;
    }

    /* ─────────────────────────────────────────────
       HEADER
    ───────────────────────────────────────────── */
    header {
      text-align: center;
    }

    .logo-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: .6rem;
      margin-bottom: .4rem;
    }

    .logo-icon {
      width: 36px;
      height: 36px;
      background: linear-gradient(135deg, var(--accent), var(--cyan));
      border-radius: 10px;
      display: grid;
      place-items: center;
      font-size: 1.2rem;
      box-shadow: 0 0 16px rgba(99,102,241,.6);
    }

    h1 {
      font-size: clamp(1.5rem, 4vw, 2.4rem);
      font-weight: 800;
      letter-spacing: -.02em;
      background: linear-gradient(90deg, var(--accent-glow), var(--cyan));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .subtitle {
      font-size: .88rem;
      color: var(--text-muted);
      letter-spacing: .04em;
    }

    /* ─────────────────────────────────────────────
       STATUS BADGE
    ───────────────────────────────────────────── */
    #status-bar {
      display: flex;
      align-items: center;
      gap: .6rem;
      padding: .55rem 1.2rem;
      border-radius: 999px;
      background: rgba(17,24,39,.85);
      border: 1px solid var(--border);
      font-size: .82rem;
      font-weight: 600;
      letter-spacing: .03em;
      backdrop-filter: blur(8px);
      transition: all .4s ease;
    }

    #status-bar .dot {
      width: 8px; height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
      background: var(--yellow);
      box-shadow: 0 0 8px var(--yellow);
      animation: pulse-dot 1.4s ease-in-out infinite;
    }

    #status-bar.ready .dot   { background: var(--green); box-shadow: 0 0 8px var(--green); }
    #status-bar.error .dot   { background: var(--red);   box-shadow: 0 0 8px var(--red);   animation: none; }
    #status-bar.loading .dot { background: var(--accent); box-shadow: 0 0 8px var(--accent); }

    @keyframes pulse-dot {
      0%, 100% { opacity: 1; transform: scale(1); }
      50%       { opacity: .5; transform: scale(.75); }
    }

    /* ─────────────────────────────────────────────
       PROGRESS BAR (model loading)
    ───────────────────────────────────────────── */
    #progress-wrap {
      width: min(480px, 90vw);
      display: flex;
      flex-direction: column;
      gap: .4rem;
    }

    #progress-wrap.hidden { display: none; }

    #progress-label {
      font-size: .78rem;
      color: var(--text-muted);
      text-align: center;
      min-height: 1.1em;
    }

    #progress-track {
      width: 100%;
      height: 4px;
      border-radius: 99px;
      background: rgba(255,255,255,.08);
      overflow: hidden;
    }

    #progress-fill {
      height: 100%;
      width: 0%;
      border-radius: 99px;
      background: linear-gradient(90deg, var(--accent), var(--cyan));
      transition: width .4s ease;
      box-shadow: 0 0 8px rgba(99,102,241,.7);
    }

    /* ─────────────────────────────────────────────
       VIDEO + CANVAS STACK
    ───────────────────────────────────────────── */
    #viewport {
      position: relative;
      border-radius: 18px;
      overflow: hidden;
      box-shadow: var(--shadow-glow);
      border: 1px solid var(--border);
      /* natural size; JS will set exact px */
      width: min(640px, 94vw);
      aspect-ratio: 4/3;
      background: #050810;
      flex-shrink: 0;
    }

    /* Scanner sweep animation shown while models load */
    #viewport::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(
        180deg,
        transparent 0%,
        rgba(99,102,241,.08) 50%,
        transparent 100%
      );
      background-size: 100% 200%;
      animation: scanner 2s linear infinite;
      pointer-events: none;
      z-index: 5;
      opacity: 1;
      transition: opacity .6s ease;
    }

    #viewport.active::after { opacity: 0; }

    @keyframes scanner {
      0%   { background-position: 0 -100%; }
      100% { background-position: 0 200%; }
    }

    #webcam {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      transform: scaleX(-1);   /* mirror for natural selfie feel */
      border-radius: inherit;
    }

    /*
      The canvas overlay sits EXACTLY on top of the video.
      It is positioned absolutely so both share the same origin.
      NOTE: The canvas is NOT mirrored — instead, we mirror the
      coordinate drawing logic in JS to match the mirrored video.
    */
    #overlay {
      position: absolute;
      top: 0; left: 0;
      width: 100%;
      height: 100%;
      border-radius: inherit;
      pointer-events: none;
      transform: scaleX(-1);  /* mirror to match video */
    }

    /* ─────────────────────────────────────────────
       STATS GRID (below video)
    ───────────────────────────────────────────── */
    #stats-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: .8rem;
      width: min(640px, 94vw);
      opacity: 0;
      transform: translateY(12px);
      transition: opacity .5s ease, transform .5s ease;
    }

    #stats-grid.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .stat-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: .9rem 1rem;
      display: flex;
      flex-direction: column;
      gap: .25rem;
      backdrop-filter: blur(6px);
    }

    .stat-card .label {
      font-size: .7rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: .08em;
      color: var(--text-muted);
    }

    .stat-card .value {
      font-size: 1.3rem;
      font-weight: 800;
      color: var(--text-primary);
      line-height: 1;
      min-height: 1.3em;
    }

    .stat-card .sub {
      font-size: .72rem;
      color: var(--text-muted);
      min-height: 1em;
    }

    /* accent colour per card */
    .stat-card:nth-child(1) .value { color: var(--cyan);   }
    .stat-card:nth-child(2) .value { color: var(--accent-glow); }
    .stat-card:nth-child(3) .value { color: var(--green);  }

    /* ─────────────────────────────────────────────
       EMOTION BAR CHART
    ───────────────────────────────────────────── */
    #emotion-panel {
      width: min(640px, 94vw);
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 1.1rem 1.2rem;
      opacity: 0;
      transform: translateY(12px);
      transition: opacity .5s ease .1s, transform .5s ease .1s;
    }

    #emotion-panel.visible {
      opacity: 1;
      transform: translateY(0);
    }

    #emotion-panel h2 {
      font-size: .78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: .08em;
      color: var(--text-muted);
      margin-bottom: .85rem;
    }

    .emo-row {
      display: flex;
      align-items: center;
      gap: .7rem;
      margin-bottom: .5rem;
    }

    .emo-row:last-child { margin-bottom: 0; }

    .emo-name {
      width: 80px;
      font-size: .78rem;
      color: var(--text-muted);
      text-transform: capitalize;
      flex-shrink: 0;
    }

    .emo-track {
      flex: 1;
      height: 6px;
      background: rgba(255,255,255,.07);
      border-radius: 99px;
      overflow: hidden;
    }

    .emo-fill {
      height: 100%;
      border-radius: 99px;
      width: 0%;
      transition: width .35s ease;
    }

    .emo-pct {
      font-size: .75rem;
      color: var(--text-muted);
      width: 38px;
      text-align: right;
      flex-shrink: 0;
    }

    /* emotion colours */
    .emo-fill.happy    { background: linear-gradient(90deg,#4ade80,#22d3ee); }
    .emo-fill.sad      { background: linear-gradient(90deg,#818cf8,#6366f1); }
    .emo-fill.angry    { background: linear-gradient(90deg,#f87171,#ef4444); }
    .emo-fill.fearful  { background: linear-gradient(90deg,#fb923c,#f97316); }
    .emo-fill.disgusted{ background: linear-gradient(90deg,#a3e635,#84cc16); }
    .emo-fill.surprised{ background: linear-gradient(90deg,#facc15,#fbbf24); }
    .emo-fill.neutral  { background: linear-gradient(90deg,#94a3b8,#64748b); }

    /* ─────────────────────────────────────────────
       ERROR PANEL
    ───────────────────────────────────────────── */
    #error-panel {
      display: none;
      flex-direction: column;
      align-items: center;
      gap: .8rem;
      padding: 1.8rem 2rem;
      background: rgba(248,113,113,.07);
      border: 1px solid rgba(248,113,113,.3);
      border-radius: 16px;
      text-align: center;
      width: min(480px, 90vw);
    }

    #error-panel.visible { display: flex; }

    .error-icon { font-size: 2.2rem; }

    #error-msg {
      font-size: .9rem;
      color: var(--red);
      line-height: 1.6;
    }

    #retry-btn {
      margin-top: .4rem;
      padding: .55rem 1.4rem;
      background: linear-gradient(135deg, var(--accent), var(--accent-dark));
      color: #fff;
      border: none;
      border-radius: 8px;
      font-size: .85rem;
      font-weight: 700;
      cursor: pointer;
      transition: opacity .2s;
    }

    #retry-btn:hover { opacity: .85; }

    /* ─────────────────────────────────────────────
       INFO CHIPS (bottom)
    ───────────────────────────────────────────── */
    .info-chips {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: .5rem;
    }

    .chip {
      display: flex;
      align-items: center;
      gap: .35rem;
      padding: .3rem .8rem;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(17,24,39,.6);
      font-size: .72rem;
      color: var(--text-muted);
    }

    .chip-dot {
      width: 6px; height: 6px;
      border-radius: 50%;
      background: var(--accent);
    }

    /* FPS badge */
    #fps-badge {
      position: absolute;
      top: 10px;
      right: 10px;
      background: rgba(0,0,0,.65);
      backdrop-filter: blur(6px);
      border: 1px solid rgba(99,102,241,.4);
      border-radius: 6px;
      padding: .2rem .55rem;
      font-size: .7rem;
      font-weight: 700;
      color: var(--accent-glow);
      letter-spacing: .05em;
      z-index: 10;
      font-variant-numeric: tabular-nums;
    }

    /* Face-count badge */
    #face-badge {
      position: absolute;
      top: 10px;
      left: 10px;
      background: rgba(0,0,0,.65);
      backdrop-filter: blur(6px);
      border: 1px solid rgba(34,211,238,.4);
      border-radius: 6px;
      padding: .2rem .55rem;
      font-size: .7rem;
      font-weight: 700;
      color: var(--cyan);
      letter-spacing: .05em;
      z-index: 10;
    }

    /* ─────────────────────────────────────────────
       RESPONSIVE TWEAKS
    ───────────────────────────────────────────── */
    @media (max-width: 440px) {
      .stat-card .value { font-size: 1rem; }
      #stats-grid { gap: .5rem; }
      .emo-name { width: 68px; font-size: .72rem; }
    }
  </style>
</head>

<body>
<div class="page-wrapper">

  <!-- ── HEADER ────────────────────────────────── -->
  <header>
    <div class="logo-row">
      <div class="logo-icon">🧠</div>
      <h1>AI Face Analyzer</h1>
    </div>
    <p class="subtitle">Real-time face tracking · emotion · age · gender</p>
  </header>

  <!-- ── STATUS BADGE ──────────────────────────── -->
  <div id="status-bar" class="loading">
    <span class="dot"></span>
    <span id="status-text">Initializing…</span>
  </div>

  <!-- ── PROGRESS BAR (model loading) ─────────── -->
  <div id="progress-wrap">
    <div id="progress-label">Preparing AI models…</div>
    <div id="progress-track">
      <div id="progress-fill"></div>
    </div>
  </div>

  <!-- ── ERROR PANEL ───────────────────────────── -->
  <div id="error-panel">
    <span class="error-icon">⚠️</span>
    <p id="error-msg">An unknown error occurred.</p>
    <button id="retry-btn" onclick="location.reload()">Retry</button>
  </div>

  <!-- ── VIDEO VIEWPORT ────────────────────────── -->
  <div id="viewport">
    <!--
      The <video> element receives the live webcam MediaStream.
      It is mirrored with CSS transform:scaleX(-1) so it looks
      like a normal selfie camera to the user.
    -->
    <video id="webcam" autoplay muted playsinline></video>

    <!--
      The <canvas> overlay is placed exactly over the video via
      absolute positioning. It is also CSS-mirrored so its
      coordinate system matches the mirrored video.
      All detection drawings happen here.
    -->
    <canvas id="overlay"></canvas>

    <!-- HUD badges -->
    <div id="face-badge">👤 0 face</div>
    <div id="fps-badge">– FPS</div>
  </div>

  <!-- ── LIVE STATS CARDS ──────────────────────── -->
  <div id="stats-grid">
    <div class="stat-card">
      <span class="label">Age</span>
      <span class="value" id="stat-age">–</span>
      <span class="sub" id="stat-age-sub">estimated years</span>
    </div>
    <div class="stat-card">
      <span class="label">Gender</span>
      <span class="value" id="stat-gender">–</span>
      <span class="sub" id="stat-gender-sub">confidence</span>
    </div>
    <div class="stat-card">
      <span class="label">Expression</span>
      <span class="value" id="stat-expr">–</span>
      <span class="sub" id="stat-expr-sub">probability</span>
    </div>
  </div>

  <!-- ── EMOTION BAR CHART ─────────────────────── -->
  <div id="emotion-panel">
    <h2>Emotion Spectrum</h2>
    <!-- Rows are created dynamically by JS -->
    <div id="emo-bars"></div>
  </div>

  <!-- ── INFO CHIPS ────────────────────────────── -->
  <div class="info-chips">
    <div class="chip"><div class="chip-dot"></div>TinyFaceDetector</div>
    <div class="chip"><div class="chip-dot"></div>FaceLandmark68Net</div>
    <div class="chip"><div class="chip-dot"></div>AgeGenderNet</div>
    <div class="chip"><div class="chip-dot"></div>FaceExpressionNet</div>
  </div>

</div><!-- /page-wrapper -->

<!-- ─────────────────────────────────────────────────────────────────
     JAVASCRIPT
     ─────────────────────────────────────────────────────────────── -->
<script>
'use strict';

/* ══════════════════════════════════════════════════════════════════
   CONSTANTS & CONFIG
══════════════════════════════════════════════════════════════════ */

/**
 * MODEL_URL: The base URL from which face-api.js will fetch
 * the manifest JSON and binary weight shards for each network.
 * We use the @vladmandic/face-api npm package on jsDelivr CDN.
 * The "model" folder contains all four required models.
 */
const MODEL_URL = 'https://cdn.jsdelivr.net/npm/@vladmandic/face-api/model';

/**
 * EMOTION_LABELS: canonical list used to build the bar chart.
 * face-api returns an expressions object keyed by these names.
 */
const EMOTION_LABELS = ['happy','sad','angry','fearful','disgusted','surprised','neutral'];

/**
 * EMOTION_EMOJI: maps each emotion to a corresponding emoji
 * displayed in the canvas overlay.
 */
const EMOTION_EMOJI = {
  happy: '😄', sad: '😢', angry: '😠', fearful: '😨',
  disgusted: '🤢', surprised: '😮', neutral: '😐'
};

/* COLOUR palette used when drawing on the canvas */
const BOX_COLOUR     = '#6366f1';   /* indigo bounding box  */
const LABEL_BG       = 'rgba(11,15,26,0.82)';
const LABEL_TEXT     = '#f1f5f9';
const LANDMARK_COLOUR = 'rgba(34,211,238,0.6)';
const LANDMARK_RADIUS = 1.5;

/* Detection options: smaller inputSize = faster but less accurate */
const TINY_FACE_OPTIONS = new faceapi.TinyFaceDetectorOptions({
  inputSize: 320,      /* must be multiple of 32: 128/160/224/320/416/608 */
  scoreThreshold: 0.45
});

/* ══════════════════════════════════════════════════════════════════
   DOM REFERENCES
══════════════════════════════════════════════════════════════════ */
const video        = document.getElementById('webcam');
const canvas       = document.getElementById('overlay');
const ctx          = canvas.getContext('2d');
const statusBar    = document.getElementById('status-bar');
const statusText   = document.getElementById('status-text');
const progressWrap = document.getElementById('progress-wrap');
const progressFill = document.getElementById('progress-fill');
const progressLbl  = document.getElementById('progress-label');
const errorPanel   = document.getElementById('error-panel');
const errorMsg     = document.getElementById('error-msg');
const viewport     = document.getElementById('viewport');
const fpsBadge     = document.getElementById('fps-badge');
const faceBadge    = document.getElementById('face-badge');
const statsGrid    = document.getElementById('stats-grid');
const emotionPanel = document.getElementById('emotion-panel');
const emoBarsEl    = document.getElementById('emo-bars');
const statAge      = document.getElementById('stat-age');
const statAgeSub   = document.getElementById('stat-age-sub');
const statGender   = document.getElementById('stat-gender');
const statGenderSub= document.getElementById('stat-gender-sub');
const statExpr     = document.getElementById('stat-expr');
const statExprSub  = document.getElementById('stat-expr-sub');

/* ══════════════════════════════════════════════════════════════════
   RUNTIME STATE
══════════════════════════════════════════════════════════════════ */
let isRunning        = false;
let animFrameId      = null;
let lastFrameTime    = performance.now();
let frameCount       = 0;
let fps              = 0;
let fpsUpdateTimer   = 0;

/* ══════════════════════════════════════════════════════════════════
   HELPER: STATUS UPDATES
══════════════════════════════════════════════════════════════════ */
function setStatus(msg, mode = 'loading') {
  statusText.textContent = msg;
  statusBar.className = mode; /* CSS class controls colour */
}

/* ══════════════════════════════════════════════════════════════════
   HELPER: SHOW ERROR
══════════════════════════════════════════════════════════════════ */
function showError(msg) {
  errorMsg.textContent = msg;
  errorPanel.classList.add('visible');
  progressWrap.classList.add('hidden');
  setStatus('Error — see message below', 'error');
}

/* ══════════════════════════════════════════════════════════════════
   STEP 1 — BUILD EMOTION BAR ROWS
   Called once on page load to create the DOM structure for each
   emotion so we can update widths/text cheaply each frame.
══════════════════════════════════════════════════════════════════ */
function buildEmotionBars() {
  EMOTION_LABELS.forEach(emo => {
    const row = document.createElement('div');
    row.className = 'emo-row';
    row.innerHTML = `
      <span class="emo-name">${emo}</span>
      <div class="emo-track">
        <div class="emo-fill ${emo}" id="emobar-${emo}"></div>
      </div>
      <span class="emo-pct" id="emopct-${emo}">0%</span>
    `;
    emoBarsEl.appendChild(row);
  });
}

/* ══════════════════════════════════════════════════════════════════
   STEP 2 — LOAD face-api.js MODELS
   loadFromUri() fetches two files per model from MODEL_URL:
     1. <model>-weights_manifest.json  → describes shards
     2. <model>-shard1 (binary)        → the actual weights
   We load four models in parallel for speed.
══════════════════════════════════════════════════════════════════ */
async function loadModels() {
  const models = [
    { label: 'TinyFaceDetector',  fn: faceapi.nets.tinyFaceDetector  },
    { label: 'FaceLandmark68Net', fn: faceapi.nets.faceLandmark68Net },
    { label: 'AgeGenderNet',      fn: faceapi.nets.ageGenderNet       },
    { label: 'FaceExpressionNet', fn: faceapi.nets.faceExpressionNet  },
  ];

  let loaded = 0;

  for (const model of models) {
    progressLbl.textContent = `Loading ${model.label}…`;
    await model.fn.loadFromUri(MODEL_URL);
    loaded++;
    /* Animate the progress bar proportionally */
    progressFill.style.width = `${(loaded / models.length) * 100}%`;
  }

  progressLbl.textContent = 'All models ready ✓';
}

/* ══════════════════════════════════════════════════════════════════
   STEP 3 — START WEBCAM
   Requests the browser's getUserMedia API for a video stream,
   assigns it to the <video> element, and waits for it to start.
══════════════════════════════════════════════════════════════════ */
async function startWebcam() {
  setStatus('Requesting webcam access…');

  let stream;
  try {
    stream = await navigator.mediaDevices.getUserMedia({
      video: {
        width:  { ideal: 640 },
        height: { ideal: 480 },
        facingMode: 'user'   /* front camera on mobile */
      },
      audio: false
    });
  } catch (err) {
    const hint = err.name === 'NotAllowedError'
      ? 'Camera permission was denied. Please allow camera access in your browser settings and reload.'
      : `Could not access camera: ${err.message}`;
    showError(hint);
    throw err;
  }

  video.srcObject = stream;

  /* Wait for the video metadata to load so we know dimensions */
  await new Promise((resolve, reject) => {
    video.onloadedmetadata = resolve;
    video.onerror = reject;
  });

  await video.play();
}

/* ══════════════════════════════════════════════════════════════════
   STEP 4 — SIZE THE CANVAS TO MATCH THE VIDEO RENDER SIZE
   The canvas must have the SAME pixel dimensions as the video
   element on screen, or the drawings will appear scaled/offset.
   We call this once after play() and again on window resize.
══════════════════════════════════════════════════════════════════ */
function syncCanvasSize() {
  const vw = video.videoWidth;
  const vh = video.videoHeight;
  if (!vw || !vh) return;

  /* Canvas internal resolution == video source resolution */
  canvas.width  = vw;
  canvas.height = vh;

  /* CSS size matches rendered video dimensions */
  const rect = video.getBoundingClientRect();
  canvas.style.width  = rect.width  + 'px';
  canvas.style.height = rect.height + 'px';
}

/* ══════════════════════════════════════════════════════════════════
   STEP 5 — DETECTION LOOP
   Uses requestAnimationFrame so it naturally syncs to the
   display refresh rate (~60 fps). Each iteration:
     a) Runs all four models on the current video frame.
     b) Draws bounding boxes + landmarks on the canvas overlay.
     c) Annotates age / gender / expression as text labels.
     d) Updates the sidebar stats cards and emotion bar chart.
══════════════════════════════════════════════════════════════════ */

/**
 * detectAndDraw() — core detection function called every frame.
 *
 * faceapi.detectAllFaces() returns an array of detection objects.
 * Chaining .withFaceLandmarks() appends 68-point landmark data.
 * Chaining .withFaceExpressions() appends expression probabilities.
 * Chaining .withAgeAndGender() appends estimated age + gender.
 *
 * Each result object looks like:
 * {
 *   detection:   FaceDetection   { _box: Box, _score: number }
 *   landmarks:   FaceLandmarks68 { positions: Point2D[] }
 *   expressions: FaceExpressions { happy:.92, sad:.01, … }
 *   age:         number           (estimated years as float)
 *   gender:      string           ('male' | 'female')
 *   genderProbability: number     (0–1)
 * }
 */
async function detectAndDraw() {
  if (!isRunning) return;

  /* ── a) Run all models in one chained call ── */
  let detections;
  try {
    detections = await faceapi
      .detectAllFaces(video, TINY_FACE_OPTIONS)
      .withFaceLandmarks()
      .withFaceExpressions()
      .withAgeAndGender();
  } catch (e) {
    /* If inference fails (rare), skip frame */
    animFrameId = requestAnimationFrame(detectAndDraw);
    return;
  }

  /* ── b) Resize detections to match canvas display size ──
     face-api returns coordinates in the video's native pixel
     space. resizeResults() scales them to the canvas dimensions
     so everything lines up even when video is CSS-scaled.
  */
  const displaySize = { width: canvas.width, height: canvas.height };
  const resized = faceapi.resizeResults(detections, displaySize);

  /* ── c) Clear previous frame ── */
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  /* ── d) Draw each detected face ── */
  resized.forEach((result, i) => {
    const { detection, landmarks, expressions, age, gender, genderProbability } = result;
    const box = detection.box;  /* { x, y, width, height } in canvas px */

    // ── BOUNDING BOX ──────────────────────────────────────
    drawBoundingBox(box, detection.score);

    // ── LANDMARKS (68 points) ─────────────────────────────
    drawLandmarks(landmarks.positions);

    // ── LABEL TAG (age / gender / expression) ─────────────
    const dominantExpr  = getDominantExpression(expressions);
    const ageLabel      = `${Math.round(age)} yrs`;
    const genderLabel   = gender.charAt(0).toUpperCase() + gender.slice(1);
    const exprLabel     = `${EMOTION_EMOJI[dominantExpr] || ''} ${dominantExpr}`;
    const confLabel     = `${Math.round(genderProbability * 100)}%`;

    drawLabel(box, ageLabel, genderLabel, exprLabel, confLabel);

    // ── UPDATE SIDEBAR STATS (only for first / closest face) ──
    if (i === 0) {
      updateStats(age, gender, genderProbability, dominantExpr, expressions);
    }
  });

  // ── FACE COUNT BADGE ──────────────────────────────────────
  const n = resized.length;
  faceBadge.textContent = `👤 ${n} face${n !== 1 ? 's' : ''}`;

  // ── SHOW SIDEBAR PANELS when at least one face detected ───
  if (n > 0) {
    statsGrid.classList.add('visible');
    emotionPanel.classList.add('visible');
  }

  // ── FPS COUNTER ───────────────────────────────────────────
  frameCount++;
  const now = performance.now();
  fpsUpdateTimer += now - lastFrameTime;
  lastFrameTime = now;
  if (fpsUpdateTimer >= 1000) {
    fps = frameCount;
    frameCount = 0;
    fpsUpdateTimer = 0;
    fpsBadge.textContent = `${fps} FPS`;
  }

  /* ── e) Schedule next frame ── */
  animFrameId = requestAnimationFrame(detectAndDraw);
}

/* ══════════════════════════════════════════════════════════════════
   DRAWING UTILITIES
══════════════════════════════════════════════════════════════════ */

/**
 * drawBoundingBox() — draws the neon-border rectangle around the face.
 * Includes a corner-bracket style for a "tech" look.
 */
function drawBoundingBox(box, score) {
  const { x, y, width: w, height: h } = box;
  const corner = Math.min(w, h) * 0.15;  /* bracket arm length */

  ctx.save();

  /* Subtle fill */
  ctx.fillStyle = 'rgba(99,102,241,0.05)';
  ctx.fillRect(x, y, w, h);

  /* Main glow stroke */
  ctx.strokeStyle = BOX_COLOUR;
  ctx.lineWidth   = 2;
  ctx.shadowColor = BOX_COLOUR;
  ctx.shadowBlur  = 12;
  ctx.strokeRect(x, y, w, h);

  /* Corner brackets (brighter accent) */
  ctx.strokeStyle = '#818cf8';
  ctx.lineWidth   = 3;
  ctx.shadowColor = '#818cf8';
  ctx.shadowBlur  = 18;

  const corners = [
    [x,   y,   corner, 0,     0,  corner],   // top-left
    [x+w, y,  -corner, 0,     0,  corner],   // top-right
    [x,   y+h, corner, 0,     0, -corner],   // bottom-left
    [x+w, y+h,-corner, 0,     0, -corner],   // bottom-right
  ];

  corners.forEach(([cx, cy, dx1, dy1, dx2, dy2]) => {
    ctx.beginPath();
    ctx.moveTo(cx + dx1, cy);
    ctx.lineTo(cx, cy);
    ctx.lineTo(cx, cy + dy2);
    ctx.stroke();
  });

  /* Confidence score dot */
  ctx.shadowBlur  = 0;
  ctx.fillStyle   = score > .8 ? '#4ade80' : score > .6 ? '#facc15' : '#f87171';
  ctx.beginPath();
  ctx.arc(x + w - 6, y + 6, 4, 0, Math.PI * 2);
  ctx.fill();

  ctx.restore();
}

/**
 * drawLandmarks() — renders the 68 facial keypoints as small dots.
 * positions is an array of {x, y} objects from FaceLandmarks68.
 */
function drawLandmarks(positions) {
  ctx.save();
  ctx.fillStyle   = LANDMARK_COLOUR;
  ctx.shadowColor = '#22d3ee';
  ctx.shadowBlur  = 4;

  positions.forEach(pt => {
    ctx.beginPath();
    ctx.arc(pt.x, pt.y, LANDMARK_RADIUS, 0, Math.PI * 2);
    ctx.fill();
  });

  ctx.restore();
}

/**
 * drawLabel() — draws the floating info tag above the bounding box.
 * Shows age, gender, and dominant expression in a dark pill label.
 */
function drawLabel(box, ageLabel, genderLabel, exprLabel, confLabel) {
  const { x, y } = box;
  const FONT      = 'bold 11px "Segoe UI", system-ui, sans-serif';
  const PADDING_X = 10;
  const PADDING_Y = 6;
  const LINE_GAP  = 4;

  ctx.save();
  ctx.font = FONT;

  const line1 = `${genderLabel}  ·  ${ageLabel}`;
  const line2 = exprLabel;

  const w1 = ctx.measureText(line1).width;
  const w2 = ctx.measureText(line2).width;
  const boxW = Math.max(w1, w2) + PADDING_X * 2;
  const boxH = 30 + LINE_GAP;

  const tagX = x;
  const tagY = y - boxH - 8;  /* float 8px above bounding box top */
  const safeY = tagY < 0 ? y + 8 : tagY;  /* clamp to canvas */

  /* Background pill */
  ctx.shadowColor = 'rgba(99,102,241,0.5)';
  ctx.shadowBlur  = 10;
  ctx.fillStyle   = LABEL_BG;
  roundRect(ctx, tagX, safeY, boxW, boxH, 6);
  ctx.fill();

  /* Border */
  ctx.shadowBlur  = 0;
  ctx.strokeStyle = 'rgba(99,102,241,0.7)';
  ctx.lineWidth   = 1;
  roundRect(ctx, tagX, safeY, boxW, boxH, 6);
  ctx.stroke();

  /* Text */
  ctx.fillStyle   = LABEL_TEXT;
  ctx.shadowColor = 'transparent';
  ctx.font        = FONT;
  ctx.fillText(line1, tagX + PADDING_X, safeY + PADDING_Y + 9);
  ctx.fillStyle = '#94a3b8';
  ctx.fillText(line2, tagX + PADDING_X, safeY + PADDING_Y + 9 + 12 + LINE_GAP);

  ctx.restore();
}

/**
 * roundRect() — draws a rounded rectangle path on ctx.
 */
function roundRect(ctx, x, y, w, h, r) {
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.lineTo(x + w - r, y);
  ctx.quadraticCurveTo(x + w, y, x + w, y + r);
  ctx.lineTo(x + w, y + h - r);
  ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
  ctx.lineTo(x + r, y + h);
  ctx.quadraticCurveTo(x, y + h, x, y + h - r);
  ctx.lineTo(x, y + r);
  ctx.quadraticCurveTo(x, y, x + r, y);
  ctx.closePath();
}

/* ══════════════════════════════════════════════════════════════════
   DATA HELPERS
══════════════════════════════════════════════════════════════════ */

/**
 * getDominantExpression() — returns the emotion label with the
 * highest probability score from the expressions object.
 * expressions = { happy: 0.92, sad: 0.01, … }
 */
function getDominantExpression(expressions) {
  return Object.entries(expressions)
    .sort((a, b) => b[1] - a[1])[0][0];
}

/**
 * updateStats() — refreshes the sidebar stat cards and the
 * emotion bar chart with the latest detection values.
 */
function updateStats(age, gender, genderProb, dominantExpr, expressions) {
  /* Age card */
  statAge.textContent    = Math.round(age);
  statAgeSub.textContent = 'estimated years';

  /* Gender card */
  statGender.textContent    = gender.charAt(0).toUpperCase() + gender.slice(1);
  statGenderSub.textContent = `${Math.round(genderProb * 100)}% confidence`;

  /* Expression card */
  statExpr.textContent    = `${EMOTION_EMOJI[dominantExpr] || ''} ${dominantExpr}`;
  statExprSub.textContent = `${Math.round((expressions[dominantExpr] || 0) * 100)}% probability`;

  /* Emotion bar chart */
  EMOTION_LABELS.forEach(emo => {
    const pct  = Math.round((expressions[emo] || 0) * 100);
    const fill = document.getElementById(`emobar-${emo}`);
    const lbl  = document.getElementById(`emopct-${emo}`);
    if (fill) fill.style.width = `${pct}%`;
    if (lbl)  lbl.textContent  = `${pct}%`;
  });
}

/* ══════════════════════════════════════════════════════════════════
   MAIN — ORCHESTRATES ALL STEPS
══════════════════════════════════════════════════════════════════ */
async function main() {
  /* Build emotion bar rows first (pure DOM, no async) */
  buildEmotionBars();

  /* ── Load AI models ── */
  setStatus('Loading AI models…', 'loading');
  try {
    await loadModels();
  } catch (err) {
    showError(`Failed to load AI models: ${err.message}. Check your internet connection and reload.`);
    return;
  }
  setStatus('Models loaded — starting camera…', 'loading');

  /* ── Start webcam ── */
  try {
    await startWebcam();
  } catch {
    return; /* showError() already called inside startWebcam() */
  }

  /* ── Size the canvas to match the video ── */
  syncCanvasSize();
  window.addEventListener('resize', syncCanvasSize);

  /* ── Hide progress UI, show active state ── */
  progressWrap.classList.add('hidden');
  viewport.classList.add('active');
  setStatus('Tracking active', 'ready');

  /* ── Start the detection loop ── */
  isRunning   = true;
  lastFrameTime = performance.now();
  animFrameId = requestAnimationFrame(detectAndDraw);
}

/* ── Kick everything off ── */
main();
</script>
</body>
</html>
