<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Vinicius Galeria</title>
  <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
  <script>window.AFRAME || document.write('<script src="https://cdn.jsdelivr.net/npm/aframe@1.5.0/dist/aframe.min.js"><\/script>');</script>
  <style>
    html, body { margin: 0; height: 100%; background: #111; font-family: Georgia, "Times New Roman", serif; overflow: hidden; }
    #hint {
      position: fixed; left: 50%; bottom: 18px; transform: translateX(-50%);
      color: #f1e9d8; background: rgba(0,0,0,.55); padding: 8px 16px; border-radius: 20px;
      font-size: 14px; letter-spacing: .02em; pointer-events: none; z-index: 5; text-align: center; max-width: 92vw;
    }
    #hud {
      position: fixed; left: 14px; top: 14px; z-index: 5; color: #e9e0b8; font-size: 13px;
      background: rgba(0,0,0,.5); padding: 8px 12px; border-radius: 8px; line-height: 1.5;
    }
    #hud button {
      margin-top: 6px; font: inherit; font-size: 13px; cursor: pointer; color: #2a2118;
      background: #e9e0b8; border: 0; border-radius: 4px; padding: 4px 10px;
    }
    #hud button:hover { background: #fff3c4; }
    #hud .vol { display: flex; align-items: center; gap: 8px; margin-top: 4px; }
    #hud .vol input { width: 110px; accent-color: #e9e0b8; cursor: pointer; }
    #map {
      position: fixed; right: 14px; top: 14px; z-index: 5; width: 160px; height: 160px;
      background: rgba(0,0,0,.55); border: 1px solid rgba(233,224,184,.35); border-radius: 6px;
      image-rendering: pixelated;
    }
    #overlay {
      position: fixed; inset: 0; z-index: 10; display: none;
      background: rgba(10,8,6,.88); align-items: center; justify-content: center; padding: 16px; box-sizing: border-box;
    }
    #overlay.open { display: flex; }
    #card {
      max-width: 880px; width: 100%; max-height: 100%; overflow: auto;
      background: #f4ecdc; color: #2a2118; border-radius: 6px; padding: 18px 18px 22px;
      box-shadow: 0 20px 60px rgba(0,0,0,.6);
    }
    #frame { background: #3a2a1a; padding: 14px; border-radius: 3px; box-shadow: inset 0 0 0 3px #8a6a3b; }
    #frame img { display: block; width: 100%; height: auto; }
    #title { margin: 18px 4px 4px; font-size: 26px; }
    #meta { margin: 0 4px 10px; color: #7a6a55; font-style: italic; font-size: 15px; }
    #desc { margin: 0 4px; font-size: 17px; line-height: 1.55; }
    #close {
      margin: 18px 4px 0; padding: 9px 20px; font: inherit; font-size: 15px; cursor: pointer;
      background: #2a2118; color: #f4ecdc; border: 0; border-radius: 4px;
    }
    #close:hover { background: #4a3a28; }
  </style>
</head>
<body>

<div id="hint">Clique e arraste para olhar &bull; W A S D para andar &bull; Clique em um quadro para vê-lo &bull; N novo nível &bull; H música liga/desliga</div>

<div id="hud">
  <div>Semente do nível: <span id="seed">-</span></div>
  <label class="vol">Volume <input id="vol" type="range" min="0" max="1" step="0.01" value="0.4"></label>
  <button id="regen">Gerar novo nível (N)</button>
</div>
<canvas id="map" width="160" height="160"></canvas>

<div id="overlay" role="dialog" aria-modal="true">
  <div id="card">
    <div id="frame"><img id="ov-img" alt=""></div>
    <h2 id="title"></h2>
    <p id="meta"></p>
    <p id="desc"></p>
    <button id="close">Fechar (Esc)</button>
  </div>
</div>

<a-scene id="scene" vr-mode-ui="enabled: false" fog="type: linear; color: #2b2410; near: 1.5; far: 24" background="color: #2b2410">
  <a-entity id="rig" position="0 0 0" wasd-controls="acceleration: 22" collide>
    <a-camera position="0 1.6 0" look-controls="pointerLockEnabled: false"></a-camera>
  </a-entity>
</a-scene>

<script>
  const THREE = AFRAME.THREE;

  /* ---------- Painting data (same four paintings) ---------- */
  const PAINTINGS = [
    {
      title: "Let it all go",
      meta: "Feito com photoshop e illustrator",
      description: "P\u00f4ster conceitual criado como atividade acad\u00eamica com foco na aplica\u00e7\u00e3o e sobreposi\u00e7\u00e3o de texturas. A composi\u00e7\u00e3o mistura a est\u00e9tica dos anos 2000 com cores vibrantes Uma menina com cabelo castanho comprido est\u00e1 capturada numa pose de dan\u00e7a din\u00e2mica. Usa uma camisa sem mangas laranja, com uma m\u00e3o levantada no ar, com a frase let i all go, as textures nos vetores adicionam um ruido para maior interpreta\u00e7\u00e3o.",
      aspect: 4 / 3,
      image: ["https://i.imgur.com/pjc4GsP.jpg", "https://i.imgur.com/pjc4GsP.png"]
    },
    {
      title: "Fim Google",
      meta: "Feito com illustrator",
      description: "magem em formato de mockup desenvolvida para uma publica\u00e7\u00e3o em m\u00eddias sociais, como exerc\u00edcio pr\u00e1tico com o objetivo de ampliar os conhecimentos e aprimorar habilidades nas \u00e1reas de UI (Interface de Usuario) e Web Design. A proposta consiste na cria\u00e7\u00e3o de uma representa\u00e7\u00e3o fict\u00edcia de como seria uma p\u00e1gina do Google.com caso o site tivesse encerrado suas atividades no ano de 2010. O layout foi desenvolvido buscando reproduzir a est\u00e9tica visual e os padr\u00f5es de interface caracter\u00edsticos da \u00e9poca.",
      aspect: 4 / 3,
      image: ["https://i.imgur.com/YAlHB4V.jpg", "https://i.imgur.com/YAlHB4V.png"]
    },
    {
      title: "Cry of fear",
      meta: "Feito com illustrator",
      description: "P\u00f4ster desenvolvido como exerc\u00edcio pr\u00e1tico com o objetivo de aprimorar os conhecimentos e as habilidades na cria\u00e7\u00e3o e no desenvolvimento de an\u00fancios publicit\u00e1rios para revistas, p\u00f4steres e pe\u00e7as voltadas \u00e0s m\u00eddias sociais. O projeto tem como foco a divulga\u00e7\u00e3o de um jogo de terror, utilizando uma identidade visual que busca transmitir a atmosfera sombria e misteriosa caracter\u00edstica do g\u00eanero",
      aspect: 4 / 3,
      image: ["https://i.imgur.com/EfJQ7pj.jpg", "https://i.imgur.com/EfJQ7pj.png"]
    },
    {
      title: "ViniciusBorges",
      meta: "20 anos. Quarto semestre",
      description: "Estudante de Design Gr\u00e1fico na Universidade Anhembi Morumbi, com foco e interesse nas \u00e1reas de artes gr\u00e1ficas, design digital e Web Design. Possui habilidades na cria\u00e7\u00e3o e desenvolvimento de pe\u00e7as visuais, explorando diferentes estilos, composi\u00e7\u00f5es e linguagens gr\u00e1ficas para transformar ideias em projetos criativos e funcionais. Adora a est\u00e9tica e design pr\u00e9 anos 2010",
      aspect: 4 / 3,
      image: ["https://i.imgur.com/le5M88h.jpg", "https://i.imgur.com/le5M88h.png"]
    }
  ];

  /* ---------- Seeded RNG ---------- */
  function rng(seed) {
    let s = seed >>> 0;
    return function () {
      s = (s + 0x6D2B79F5) >>> 0;
      let t = s;
      t = Math.imul(t ^ (t >>> 15), t | 1);
      t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
      return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
    };
  }

  /* ---------- Procedural paintings (all original artwork) ---------- */
  function paintSaltFlat(ctx, W, H) {
    const r = rng(11);
    let g = ctx.createLinearGradient(0, 0, 0, H * 0.55);
    g.addColorStop(0, "#2d2a5c"); g.addColorStop(0.5, "#b4527a"); g.addColorStop(1, "#f6a56b");
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H * 0.55);
    let sg = ctx.createRadialGradient(W * 0.62, H * 0.5, 4, W * 0.62, H * 0.5, 180);
    sg.addColorStop(0, "rgba(255,244,200,1)"); sg.addColorStop(0.25, "rgba(255,210,140,.85)"); sg.addColorStop(1, "rgba(255,170,110,0)");
    ctx.fillStyle = sg; ctx.fillRect(0, 0, W, H * 0.55);
    ctx.fillStyle = "rgba(90,60,120,.55)";
    ctx.fillRect(0, H * 0.5, W, H * 0.05);
    g = ctx.createLinearGradient(0, H * 0.55, 0, H);
    g.addColorStop(0, "#f2b88a"); g.addColorStop(0.4, "#c2799a"); g.addColorStop(1, "#3c3470");
    ctx.fillStyle = g; ctx.fillRect(0, H * 0.55, W, H * 0.45);
    sg = ctx.createRadialGradient(W * 0.62, H * 0.58, 4, W * 0.62, H * 0.58, 220);
    sg.addColorStop(0, "rgba(255,240,190,.9)"); sg.addColorStop(1, "rgba(255,200,140,0)");
    ctx.fillStyle = sg; ctx.fillRect(0, H * 0.55, W, H * 0.45);
    ctx.strokeStyle = "rgba(255,255,255,.18)"; ctx.lineWidth = 2;
    for (let i = 0; i < 38; i++) {
      const y = H * 0.56 + Math.pow(r(), 1.8) * H * 0.43;
      const x = r() * W, len = 30 + (y - H * 0.55) * 0.5;
      ctx.beginPath(); ctx.moveTo(x, y); ctx.lineTo(x + len, y + (r() - 0.5) * 8); ctx.stroke();
    }
    ctx.fillStyle = "#4a3a78";
    ctx.beginPath(); ctx.moveTo(0, H * 0.55);
    for (let x = 0; x <= W; x += 40) ctx.lineTo(x, H * 0.53 - Math.sin(x * 0.01 + 1) * 10 - r() * 6);
    ctx.lineTo(W, H * 0.55); ctx.closePath(); ctx.fill();
  }

  function paintLanterns(ctx, W, H) {
    const r = rng(23);
    let g = ctx.createLinearGradient(0, 0, 0, H);
    g.addColorStop(0, "#0a0f2b"); g.addColorStop(1, "#1a1740");
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
    ctx.fillStyle = "rgba(5,6,20,.75)";
    for (let i = 0; i < 9; i++) {
      const x = r() * W, w = 14 + r() * 26;
      ctx.fillRect(x, 0, w, H);
    }
    const colors = ["255,170,80", "255,120,100", "255,210,120", "255,150,170", "180,200,255"];
    for (let i = 0; i < 160; i++) {
      const x = r() * W, y = r() * H * 0.92;
      const depth = r();
      const rad = 10 + depth * 38;
      const c = colors[Math.floor(r() * colors.length)];
      const rg = ctx.createRadialGradient(x, y, 1, x, y, rad * 2.2);
      rg.addColorStop(0, `rgba(${c},${0.95})`);
      rg.addColorStop(0.28, `rgba(${c},${0.55})`);
      rg.addColorStop(1, `rgba(${c},0)`);
      ctx.fillStyle = rg; ctx.beginPath(); ctx.arc(x, y, rad * 2.2, 0, 6.283); ctx.fill();
      ctx.fillStyle = `rgba(255,245,220,${0.5 + depth * 0.4})`;
      ctx.beginPath(); ctx.ellipse(x, y, rad * 0.32, rad * 0.4, 0, 0, 6.283); ctx.fill();
      ctx.strokeStyle = "rgba(255,230,190,.12)"; ctx.lineWidth = 1;
      ctx.beginPath(); ctx.moveTo(x, y - rad * 0.4); ctx.lineTo(x + (r() - 0.5) * 20, 0); ctx.stroke();
    }
  }

  function paintTide(ctx, W, H) {
    const layers = 14;
    let g = ctx.createLinearGradient(0, 0, 0, H);
    g.addColorStop(0, "#e9f1ee"); g.addColorStop(1, "#8bbdb8");
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
    for (let i = 0; i < layers; i++) {
      const t = i / (layers - 1);
      const baseY = H * (0.12 + t * 0.9);
      const amp = 10 + t * 38;
      const freq = 0.006 + (1 - t) * 0.006;
      const phase = i * 0.8;
      const hue = 188 + t * 14, light = 78 - t * 52;
      ctx.fillStyle = `hsl(${hue}, ${42 + t * 20}%, ${light}%)`;
      ctx.beginPath(); ctx.moveTo(0, H);
      for (let x = 0; x <= W; x += 8) {
        ctx.lineTo(x, baseY + Math.sin(x * freq + phase) * amp + Math.sin(x * freq * 2.3 + phase * 1.7) * amp * 0.3);
      }
      ctx.lineTo(W, H); ctx.closePath(); ctx.fill();
      ctx.strokeStyle = `rgba(255,255,255,${0.5 - t * 0.3})`; ctx.lineWidth = 3 + t * 2;
      ctx.beginPath();
      for (let x = 0; x <= W; x += 8) {
        const y = baseY + Math.sin(x * freq + phase) * amp + Math.sin(x * freq * 2.3 + phase * 1.7) * amp * 0.3;
        if (x === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
      }
      ctx.stroke();
    }
  }

  function paintOrchard(ctx, W, H) {
    const r = rng(37);
    let g = ctx.createLinearGradient(0, 0, 0, H * 0.45);
    g.addColorStop(0, "#f7d99a"); g.addColorStop(1, "#fbe9c6");
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
    ctx.fillStyle = "#c9c183";
    ctx.beginPath(); ctx.moveTo(0, H * 0.45);
    ctx.bezierCurveTo(W * 0.25, H * 0.28, W * 0.6, H * 0.4, W, H * 0.3);
    ctx.lineTo(W, H * 0.5); ctx.lineTo(0, H * 0.5); ctx.closePath(); ctx.fill();
    g = ctx.createLinearGradient(0, H * 0.45, 0, H);
    g.addColorStop(0, "#a9a85a"); g.addColorStop(1, "#5d6a2e");
    ctx.fillStyle = g; ctx.fillRect(0, H * 0.45, W, H * 0.55);
    const sg = ctx.createRadialGradient(W * 0.25, H * 0.3, 5, W * 0.25, H * 0.3, 260);
    sg.addColorStop(0, "rgba(255,235,170,.9)"); sg.addColorStop(1, "rgba(255,235,170,0)");
    ctx.fillStyle = sg; ctx.fillRect(0, 0, W, H);
    const vx = W * 0.5, vy = H * 0.46;
    const rows = 9;
    for (let row = rows; row >= 0; row--) {
      const t = row / rows;
      const s = 0.12 + Math.pow(t, 1.6) * 1.1;
      const y = vy + (H - vy) * Math.pow(t, 1.5) * 0.92;
      const cols = 7;
      for (let c = -cols; c <= cols; c++) {
        const x = vx + c * 120 * s * 1.15 + (r() - 0.5) * 8 * s;
        if (x < -80 || x > W + 80) continue;
        const trunkH = 70 * s, crown = 62 * s;
        ctx.fillStyle = "rgba(40,50,20,.25)";
        ctx.beginPath(); ctx.ellipse(x + crown * 0.3, y + 4 * s, crown * 0.95, crown * 0.22, 0, 0, 6.283); ctx.fill();
        ctx.fillStyle = "#5a3f26";
        ctx.fillRect(x - 5 * s, y - trunkH, 10 * s, trunkH);
        const lg = ctx.createRadialGradient(x - crown * 0.3, y - trunkH - crown * 0.4, 2, x, y - trunkH - crown * 0.2, crown * 1.1);
        lg.addColorStop(0, "#9bb447"); lg.addColorStop(1, "#4f6a26");
        ctx.fillStyle = lg;
        ctx.beginPath(); ctx.arc(x, y - trunkH - crown * 0.3, crown, 0, 6.283); ctx.fill();
        ctx.fillStyle = "#e0623a";
        for (let k = 0; k < 6; k++) {
          const a = r() * 6.283, d = r() * crown * 0.8;
          ctx.beginPath(); ctx.arc(x + Math.cos(a) * d, y - trunkH - crown * 0.3 + Math.sin(a) * d, 3.2 * s + 0.6, 0, 6.283); ctx.fill();
        }
      }
    }
  }

  function setSRGB(tex) {
    if ("colorSpace" in tex && THREE.SRGBColorSpace) tex.colorSpace = THREE.SRGBColorSpace;
    else if (THREE.sRGBEncoding) tex.encoding = THREE.sRGBEncoding;
  }

  // Placeholder shown for image-based paintings until their image finishes loading
  function paintPlaceholder(ctx, W, H, text, c1, c2) {
    const g = ctx.createLinearGradient(0, 0, W, H);
    g.addColorStop(0, c1); g.addColorStop(1, c2);
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
    ctx.fillStyle = "rgba(255,255,255,.85)";
    ctx.font = "italic 72px Georgia, serif";
    ctx.textAlign = "center"; ctx.textBaseline = "middle";
    ctx.fillText(text, W / 2, H / 2);
  }

  const painters = [
    (c, w, h) => paintPlaceholder(c, w, h, "Let it all go", "#ff8a3d", "#b23a8a"),
    (c, w, h) => paintPlaceholder(c, w, h, "Fim Google", "#3b6fd4", "#e8eefc"),
    (c, w, h) => paintPlaceholder(c, w, h, "Cry of fear", "#3a0f0f", "#0a0a0a"),
    (c, w, h) => paintPlaceholder(c, w, h, "ViniciusBorges", "#2f4858", "#86a8b6")
  ];
  const imageData = [];
  const artTextures = [];
  const labelTextures = [];
  painters.forEach((fn, i) => {
    const cv = document.createElement("canvas");
    cv.width = 960; cv.height = 720;
    fn(cv.getContext("2d"), cv.width, cv.height);
    imageData[i] = cv.toDataURL("image/png");
    const tex = new THREE.CanvasTexture(cv);
    setSRGB(tex);
    artTextures[i] = tex;

    const lc = document.createElement("canvas");
    lc.width = 512; lc.height = 72;
    const lx = lc.getContext("2d");
    lx.fillStyle = "#e8dfc8"; lx.fillRect(0, 0, 512, 72);
    lx.strokeStyle = "#8a6a3b"; lx.lineWidth = 4; lx.strokeRect(2, 2, 508, 68);
    lx.fillStyle = "#3a2a1a"; lx.font = "italic 34px Georgia, serif";
    lx.textAlign = "center"; lx.textBaseline = "middle";
    lx.fillText(PAINTINGS[i].title, 256, 38);
    const lt = new THREE.CanvasTexture(lc);
    setSRGB(lt);
    labelTextures[i] = lt;
  });

  /* ---------- Backrooms textures ---------- */
  function makeTexture(w, h, draw) {
    const cv = document.createElement("canvas");
    cv.width = w; cv.height = h;
    draw(cv.getContext("2d"), w, h);
    const t = new THREE.CanvasTexture(cv);
    setSRGB(t);
    t.anisotropy = 4;
    return t;
  }

  const wallTex = makeTexture(256, 230, (c, w, h) => {
    const r = rng(5);
    c.fillStyle = "#cdbc5e"; c.fillRect(0, 0, w, h);
    for (let x = 0; x < w; x += 16) {
      c.fillStyle = "rgba(120,100,30,.16)"; c.fillRect(x, 0, 6, h);
      c.fillStyle = "rgba(255,245,170,.10)"; c.fillRect(x + 8, 0, 3, h);
    }
    for (let y = 8; y < h; y += 16) for (let x = 8; x < w; x += 16) {
      c.fillStyle = "rgba(110,90,20,.14)";
      c.beginPath(); c.arc(x, y, 1.6, 0, 6.283); c.fill();
    }
    for (let i = 0; i < 7; i++) {
      const x = r() * w, y = r() * h * 0.6, rad = 20 + r() * 50;
      const g = c.createRadialGradient(x, y, 1, x, y, rad);
      g.addColorStop(0, "rgba(110,80,20,.16)"); g.addColorStop(1, "rgba(110,80,20,0)");
      c.fillStyle = g; c.fillRect(x - rad, y - rad, rad * 2, rad * 2);
    }
    c.fillStyle = "#5b4a20"; c.fillRect(0, h - 16, w, 16);
    c.fillStyle = "#7b6630"; c.fillRect(0, h - 18, w, 3);
  });

  const floorTex = makeTexture(256, 256, (c, w, h) => {
    const r = rng(9);
    c.fillStyle = "#6b1219"; c.fillRect(0, 0, w, h);
    for (let i = 0; i < 5000; i++) {
      const v = r();
      c.fillStyle = v < 0.5 ? "rgba(25,0,4,.28)" : "rgba(170,50,55,.16)";
      c.fillRect(r() * w, r() * h, 2, 2);
    }
  });

  const ceilTex = makeTexture(256, 256, (c, w, h) => {
    const r = rng(13);
    c.fillStyle = "#d6cd9e"; c.fillRect(0, 0, w, h);
    for (let i = 0; i < 1800; i++) {
      c.fillStyle = "rgba(120,110,70,.18)";
      c.fillRect(r() * w, r() * h, 2, 2);
    }
    c.strokeStyle = "#9b9068"; c.lineWidth = 4;
    c.strokeRect(0, 0, w, h);
    c.lineWidth = 2;
    c.beginPath(); c.moveTo(w / 2, 0); c.lineTo(w / 2, h); c.moveTo(0, h / 2); c.lineTo(w, h / 2); c.stroke();
  });

  /* ---------- Painting size follows each image's aspect ratio ---------- */
  function layoutPainting(art) {
    const a = PAINTINGS[art.userData.index].aspect || 4 / 3;
    let w = 1.6, h = w / a;
    if (h > 1.5) { h = 1.5; w = h * a; }
    art.scale.set(w, h, 1);
    art.userData.frame.scale.set(w + 0.3, h + 0.3, 1);
    art.userData.label.position.y = -((h + 0.3) / 2 + 0.13);
  }

  // Load the real image for an image-based painting, trying each candidate URL in turn
  function loadPosterImage(index, urls) {
    if (!urls.length) { console.warn("Could not load the image for painting " + index); return; }
    const img = new Image();
    img.crossOrigin = "anonymous";
    img.onload = () => {
      PAINTINGS[index].aspect = img.naturalWidth / img.naturalHeight;
      const tex = new THREE.Texture(img);
      setSRGB(tex);
      tex.anisotropy = 4;
      tex.needsUpdate = true;
      artTextures[index] = tex;
      imageData[index] = img.src;
      artMeshes.forEach((m) => {
        if (m.userData.index === index) {
          m.material.map = tex;
          m.material.needsUpdate = true;
          layoutPainting(m);
        }
      });
    };
    img.onerror = () => loadPosterImage(index, urls.slice(1));
    img.src = urls[0];
  }

  /* ---------- Level generation ---------- */
  const S = 3;          // cell size (m)
  const WH = 2.7;       // wall height (m)
  const GW = 36, GH = 36;

  let grid = new Uint8Array(GW * GH);
  let visited = new Uint8Array(GW * GH);
  let levelGroup = null;
  let pickables = [];
  let artMeshes = [];
  let wallMesh = null;
  let wallMat, floorMat, ceilMat, lightMat;
  let startCell = { x: 1, y: 1 };

  const isOpen = (cx, cy) => cx >= 0 && cy >= 0 && cx < GW && cy < GH && grid[cy * GW + cx] === 1;

  function floodCount(sx, sy) {
    const seen = new Uint8Array(GW * GH);
    const stack = [sy * GW + sx];
    seen[sy * GW + sx] = 1;
    let n = 0;
    while (stack.length) {
      const i = stack.pop();
      n++;
      const x = i % GW, y = (i / GW) | 0;
      const nb = [[x + 1, y], [x - 1, y], [x, y + 1], [x, y - 1]];
      for (const [nx, ny] of nb) {
        if (isOpen(nx, ny) && !seen[ny * GW + nx]) { seen[ny * GW + nx] = 1; stack.push(ny * GW + nx); }
      }
    }
    return n;
  }

  function buildGrid(r) {
    grid = new Uint8Array(GW * GH);
    const carve = (x, y) => { if (x > 0 && y > 0 && x < GW - 1 && y < GH - 1) grid[y * GW + x] = 1; };
    const rooms = [];

    for (let a = 0; a < 120 && rooms.length < 18; a++) {
      const w = 3 + Math.floor(r() * 6), h = 3 + Math.floor(r() * 6);
      const x = 1 + Math.floor(r() * (GW - w - 2)), y = 1 + Math.floor(r() * (GH - h - 2));
      let ok = true;
      for (const o of rooms) {
        if (!(x + w + 2 <= o.x || o.x + o.w + 2 <= x || y + h + 2 <= o.y || o.y + o.h + 2 <= y)) { ok = false; break; }
      }
      if (!ok) continue;
      rooms.push({ x, y, w, h, cx: x + (w >> 1), cy: y + (h >> 1) });
      for (let j = 0; j < h; j++) for (let i = 0; i < w; i++) carve(x + i, y + j);
      if (r() < 0.4) { // L-shaped extension
        const w2 = 2 + Math.floor(r() * 4), h2 = 2 + Math.floor(r() * 4);
        const x2 = x + (w >> 1), y2 = y + (h >> 1);
        for (let j = 0; j < h2; j++) for (let i = 0; i < w2; i++) carve(x2 + i, y2 + j);
      }
    }

    const carveL = (ax, ay, bx, by, wid) => {
      const horizFirst = r() < 0.5;
      const hLine = (x0, x1, y) => {
        for (let x = Math.min(x0, x1); x <= Math.max(x0, x1); x++) for (let k = 0; k < wid; k++) carve(x, y + k);
      };
      const vLine = (y0, y1, x) => {
        for (let y = Math.min(y0, y1); y <= Math.max(y0, y1); y++) for (let k = 0; k < wid; k++) carve(x + k, y);
      };
      if (horizFirst) { hLine(ax, bx, ay); vLine(ay, by, bx); }
      else { vLine(ay, by, ax); hLine(ax, bx, by); }
    };

    for (let i = 1; i < rooms.length; i++) {
      let best = 0, bd = Infinity;
      for (let j = 0; j < i; j++) {
        const d = Math.abs(rooms[i].cx - rooms[j].cx) + Math.abs(rooms[i].cy - rooms[j].cy);
        if (d < bd) { bd = d; best = j; }
      }
      carveL(rooms[i].cx, rooms[i].cy, rooms[best].cx, rooms[best].cy, r() < 0.25 ? 2 : 1);
    }
    for (let k = 0; k < 6 && rooms.length > 2; k++) {
      const a = rooms[Math.floor(r() * rooms.length)], b = rooms[Math.floor(r() * rooms.length)];
      if (a !== b) carveL(a.cx, a.cy, b.cx, b.cy, 1);
    }

    const start = rooms[0] || { cx: 2, cy: 2 };
    carve(start.cx, start.cy);
    startCell = { x: start.cx, y: start.cy };

    // pillars / stubs, only where connectivity survives
    let openCount = 0;
    for (let i = 0; i < grid.length; i++) openCount += grid[i];
    for (let a = 0; a < 220; a++) {
      const x = 1 + Math.floor(r() * (GW - 2)), y = 1 + Math.floor(r() * (GH - 2));
      if (!isOpen(x, y)) continue;
      if (Math.abs(x - startCell.x) <= 1 && Math.abs(y - startCell.y) <= 1) continue;
      let nb = 0;
      if (isOpen(x + 1, y)) nb++; if (isOpen(x - 1, y)) nb++; if (isOpen(x, y + 1)) nb++; if (isOpen(x, y - 1)) nb++;
      if (nb < 4) continue;
      grid[y * GW + x] = 0;
      if (floodCount(startCell.x, startCell.y) === openCount - 1) openCount--;
      else grid[y * GW + x] = 1;
    }
  }

  function disposeLevel() {
    if (!levelGroup) return;
    levelGroup.traverse((o) => {
      if (o.geometry) o.geometry.dispose();
      if (o.material && o.material.dispose) o.material.dispose();
    });
    levelGroup.parent && levelGroup.parent.remove(levelGroup);
    levelGroup = null;
  }

  function generate(seed) {
    const scene = document.getElementById("scene");
    disposeLevel();
    const r = rng(seed);
    buildGrid(r);

    levelGroup = new THREE.Group();
    pickables = []; artMeshes = [];
    visited = new Uint8Array(GW * GH);

    wallMat = new THREE.MeshBasicMaterial({ map: wallTex });
    floorMat = new THREE.MeshBasicMaterial({ map: floorTex });
    ceilMat = new THREE.MeshBasicMaterial({ map: ceilTex });
    lightMat = new THREE.MeshBasicMaterial({ color: 0xfff7d6 });

    const walls = [], floors = [], lights = [];
    const dirs = [
      { dx: 1, dy: 0, ry: -Math.PI / 2, shade: 0.86 },
      { dx: -1, dy: 0, ry: Math.PI / 2, shade: 0.94 },
      { dx: 0, dy: 1, ry: Math.PI, shade: 0.80 },
      { dx: 0, dy: -1, ry: 0, shade: 1.0 }
    ];
    for (let cy = 0; cy < GH; cy++) for (let cx = 0; cx < GW; cx++) {
      if (!isOpen(cx, cy)) continue;
      floors.push([cx * S, cy * S]);
      if ((cx + cy) % 2 === 0 && r() > 0.12) lights.push([cx * S, cy * S]);
      for (const d of dirs) {
        if (!isOpen(cx + d.dx, cy + d.dy)) {
          walls.push({
            x: cx * S + d.dx * S / 2, z: cy * S + d.dy * S / 2, ry: d.ry,
            shade: d.shade * (0.94 + r() * 0.08), cell: cy * GW + cx
          });
        }
      }
    }

    const dummy = new THREE.Object3D();
    const col = new THREE.Color();

    // walls
    wallMesh = new THREE.InstancedMesh(new THREE.PlaneGeometry(S, WH), wallMat, walls.length);
    wallMesh.frustumCulled = false;
    walls.forEach((w, i) => {
      dummy.position.set(w.x, WH / 2, w.z);
      dummy.rotation.set(0, w.ry, 0);
      dummy.updateMatrix();
      wallMesh.setMatrixAt(i, dummy.matrix);
      wallMesh.setColorAt(i, col.setRGB(w.shade, w.shade, w.shade));
    });
    wallMesh.instanceMatrix.needsUpdate = true;
    if (wallMesh.instanceColor) wallMesh.instanceColor.needsUpdate = true;
    levelGroup.add(wallMesh);

    // floor + ceiling
    const floorMesh = new THREE.InstancedMesh(new THREE.PlaneGeometry(S, S), floorMat, floors.length);
    const ceilMesh = new THREE.InstancedMesh(new THREE.PlaneGeometry(S, S), ceilMat, floors.length);
    floorMesh.frustumCulled = false; ceilMesh.frustumCulled = false;
    floors.forEach(([x, z], i) => {
      dummy.position.set(x, 0, z); dummy.rotation.set(-Math.PI / 2, 0, 0); dummy.updateMatrix();
      floorMesh.setMatrixAt(i, dummy.matrix);
      dummy.position.set(x, WH, z); dummy.rotation.set(Math.PI / 2, 0, 0); dummy.updateMatrix();
      ceilMesh.setMatrixAt(i, dummy.matrix);
    });
    levelGroup.add(floorMesh, ceilMesh);

    // fluorescent panels
    const lightMesh = new THREE.InstancedMesh(new THREE.PlaneGeometry(1.3, 1.3), lightMat, Math.max(1, lights.length));
    lightMesh.frustumCulled = false;
    lights.forEach(([x, z], i) => {
      dummy.position.set(x, WH - 0.02, z); dummy.rotation.set(Math.PI / 2, 0, 0); dummy.updateMatrix();
      lightMesh.setMatrixAt(i, dummy.matrix);
    });
    lightMesh.count = lights.length;
    levelGroup.add(lightMesh);

    // paintings
    const order = [0, 1, 2, 3];
    for (let i = order.length - 1; i > 0; i--) { const j = Math.floor(r() * (i + 1)); [order[i], order[j]] = [order[j], order[i]]; }
    const idxs = walls.map((_, i) => i);
    for (let i = idxs.length - 1; i > 0; i--) { const j = Math.floor(r() * (i + 1)); [idxs[i], idxs[j]] = [idxs[j], idxs[i]]; }
    const target = Math.max(4, Math.min(40, Math.round(walls.length * 0.07)));
    const usedCells = new Set();
    let placed = 0;
    const frameGeo = new THREE.BoxGeometry(1, 1, 0.09);   // scaled per painting by layoutPainting
    const artGeo = new THREE.PlaneGeometry(1, 1);
    const labelGeo = new THREE.PlaneGeometry(1.5, 0.21);
    for (const wi of idxs) {
      if (placed >= target) break;
      const w = walls[wi];
      if (usedCells.has(w.cell)) continue;
      usedCells.add(w.cell);
      const type = placed < 4 ? order[placed] : Math.floor(r() * 4);
      const g = new THREE.Group();
      g.position.set(w.x, 1.55, w.z);
      g.rotation.y = w.ry;
      const frame = new THREE.Mesh(frameGeo, new THREE.MeshBasicMaterial({ color: 0x5a3d1f }));
      frame.position.z = 0.05;
      const art = new THREE.Mesh(artGeo, new THREE.MeshBasicMaterial({ map: artTextures[type] }));
      art.position.z = 0.098;
      const label = new THREE.Mesh(labelGeo, new THREE.MeshBasicMaterial({ map: labelTextures[type] }));
      label.position.set(0, -0.98, 0.03);
      art.userData = { index: type, frame, label };
      layoutPainting(art);
      g.add(frame, art, label);
      levelGroup.add(g);
      artMeshes.push(art);
      placed++;
    }
    pickables = [wallMesh, ...artMeshes];

    scene.object3D.add(levelGroup);

    // place player
    const rig = document.getElementById("rig");
    rig.object3D.position.set(startCell.x * S, 0, startCell.y * S);
    prevPos.copy(rig.object3D.position);

    document.getElementById("seed").textContent = seed;
  }

  /* ---------- Overlay ---------- */
  const overlay = document.getElementById("overlay");
  let overlayOpen = false;
  function setMoving(on) {
    const rig = document.getElementById("rig");
    rig.setAttribute("wasd-controls", "enabled", on);
  }
  function openPainting(i) {
    const p = PAINTINGS[i];
    document.getElementById("ov-img").src = imageData[i];
    document.getElementById("ov-img").alt = p.title;
    document.getElementById("title").textContent = p.title;
    document.getElementById("meta").textContent = p.meta;
    document.getElementById("desc").textContent = p.description;
    overlay.classList.add("open");
    overlayOpen = true;
    setMoving(false);
  }
  function closePainting() {
    overlay.classList.remove("open");
    overlayOpen = false;
    setMoving(true);
  }
  document.getElementById("close").addEventListener("click", closePainting);
  overlay.addEventListener("click", (e) => { if (e.target === overlay) closePainting(); });

  /* ---------- New level ---------- */
  function newLevel() {
    const seed = Math.floor(Math.random() * 1e9);
    try { history.replaceState(null, "", "#" + seed); } catch (e) {}
    generate(seed);
  }
  document.getElementById("regen").addEventListener("click", (e) => { e.target.blur(); startAudio(); newLevel(); });

  /* ---------- Background music ---------- */
  const MUSIC_URL = "https://www.image2url.com/r2/default/audio/1796184056483-6fe2c51c-0219-4ecf-b692-79e876d3ffdd.mp3";
  const volEl = document.getElementById("vol");
  let music = null, muted = false;
  try {
    const saved = localStorage.getItem("backrooms-volume");
    if (saved !== null && isFinite(parseFloat(saved))) volEl.value = saved;
  } catch (e) {}

  function applyVolume() {
    if (music) music.volume = muted ? 0 : parseFloat(volEl.value);
  }
  // Browsers only allow audio after a user gesture, so this runs on the first click/key.
  function startAudio() {
    if (!music) {
      music = new Audio(MUSIC_URL);
      music.loop = true;
      music.preload = "auto";
      applyVolume();
    }
    if (music.paused) {
      const p = music.play();
      if (p && p.catch) p.catch(() => {});
    }
  }
  volEl.addEventListener("input", () => {
    muted = false;
    startAudio();
    applyVolume();
    try { localStorage.setItem("backrooms-volume", volEl.value); } catch (e) {}
  });

  window.addEventListener("keydown", (e) => {
    startAudio();
    if (e.key === "Escape") { closePainting(); return; }
    if (overlayOpen) return;
    const k = e.key.toLowerCase();
    if (k === "n") newLevel();
    if (k === "h") { muted = !muted; applyVolume(); }
  });

  /* ---------- Picking (hover + click) ---------- */
  const raycaster = new THREE.Raycaster();
  raycaster.far = 7;
  const ndc = new THREE.Vector2();
  let hovered = null;
  function pickAt(ev) {
    const sceneEl = document.getElementById("scene");
    if (!sceneEl.camera || !pickables.length) return null;
    const rect = sceneEl.canvas.getBoundingClientRect();
    ndc.set(((ev.clientX - rect.left) / rect.width) * 2 - 1, -((ev.clientY - rect.top) / rect.height) * 2 + 1);
    raycaster.setFromCamera(ndc, sceneEl.camera);
    const hits = raycaster.intersectObjects(pickables, false);
    if (hits.length && hits[0].object.userData && hits[0].object.userData.index !== undefined) return hits[0].object;
    return null;
  }
  function setHover(obj) {
    if (hovered === obj) return;
    if (hovered) hovered.userData.frame.material.color.setHex(0x5a3d1f);
    hovered = obj;
    if (hovered) hovered.userData.frame.material.color.setHex(0xb8863f);
    const cv = document.getElementById("scene").canvas;
    if (cv) cv.style.cursor = hovered ? "pointer" : "";
  }

  function wireInput() {
    const cv = document.getElementById("scene").canvas;
    let down = null;
    cv.addEventListener("pointerdown", (e) => { down = { x: e.clientX, y: e.clientY }; startAudio(); });
    cv.addEventListener("pointerup", (e) => {
      if (!down) return;
      const moved = Math.hypot(e.clientX - down.x, e.clientY - down.y);
      down = null;
      if (moved > 6 || overlayOpen) return;
      const hit = pickAt(e);
      if (hit) openPainting(hit.userData.index);
    });
    let pending = false, lastEv = null;
    cv.addEventListener("pointermove", (e) => {
      if (overlayOpen || e.buttons) { if (e.buttons) setHover(null); return; }
      lastEv = e;
      if (pending) return;
      pending = true;
      requestAnimationFrame(() => { pending = false; setHover(pickAt(lastEv)); });
    });
  }

  /* ---------- Player: collision, flicker, minimap ---------- */
  const prevPos = new THREE.Vector3();
  const R = 0.35;
  function solidAt(x, z) {
    for (const dx of [-R, R]) for (const dz of [-R, R]) {
      if (!isOpen(Math.round((x + dx) / S), Math.round((z + dz) / S))) return true;
    }
    return false;
  }

  const mapCv = document.getElementById("map");
  const mapCtx = mapCv.getContext("2d");
  let mapTimer = 0;
  function drawMap(px, pz, yaw) {
    const u = mapCv.width / GW;
    mapCtx.clearRect(0, 0, mapCv.width, mapCv.height);
    mapCtx.fillStyle = "rgba(226,214,150,.85)";
    for (let y = 0; y < GH; y++) for (let x = 0; x < GW; x++) {
      if (visited[y * GW + x] && grid[y * GW + x]) mapCtx.fillRect(x * u, y * u, u + 0.5, u + 0.5);
    }
    const cx = (px / S + 0.5) * u, cy = (pz / S + 0.5) * u;
    mapCtx.fillStyle = "#e0523a";
    mapCtx.beginPath(); mapCtx.arc(cx, cy, 3, 0, 6.283); mapCtx.fill();
    mapCtx.strokeStyle = "#e0523a"; mapCtx.lineWidth = 2;
    mapCtx.beginPath(); mapCtx.moveTo(cx, cy);
    mapCtx.lineTo(cx - Math.sin(yaw) * 9, cy - Math.cos(yaw) * 9); mapCtx.stroke();
  }

  let flickerUntil = 0, nextFlicker = 3000;
  AFRAME.registerComponent("collide", {
    tick: function (time) {
      const p = this.el.object3D.position;
      if (solidAt(p.x, prevPos.z)) p.x = prevPos.x;
      if (solidAt(p.x, p.z)) p.z = prevPos.z;
      p.y = 0;
      prevPos.copy(p);

      // reveal minimap
      const cx = Math.round(p.x / S), cy = Math.round(p.z / S);
      for (let dy = -2; dy <= 2; dy++) for (let dx = -2; dx <= 2; dx++) {
        const x = cx + dx, y = cy + dy;
        if (x >= 0 && y >= 0 && x < GW && y < GH) visited[y * GW + x] = 1;
      }
      if (time - mapTimer > 120) {
        mapTimer = time;
        const cam = this.el.querySelector("a-camera");
        const yaw = cam ? cam.object3D.rotation.y : 0;
        drawMap(p.x, p.z, yaw);
      }

      // fluorescent flicker
      if (lightMat && wallMat) {
        if (time > nextFlicker) { flickerUntil = time + 120 + Math.random() * 280; nextFlicker = time + 4000 + Math.random() * 9000; }
        let k = 1;
        if (time < flickerUntil) k = Math.random() < 0.5 ? 0.45 : 0.85;
        lightMat.color.setRGB(1 * k, 0.97 * k, 0.84 * k);
        wallMat.color.setScalar(0.72 + 0.28 * k);
        floorMat.color.setScalar(0.72 + 0.28 * k);
        ceilMat.color.setScalar(0.72 + 0.28 * k);
      }
    }
  });

  /* ---------- Boot ---------- */
  const sceneEl = document.getElementById("scene");
  function boot() {
    wireInput();
    PAINTINGS.forEach((p, i) => { if (p.image) loadPosterImage(i, p.image); });
    let seed = parseInt((location.hash || "").slice(1), 10);
    if (!isFinite(seed)) {
      seed = Math.floor(Math.random() * 1e9);
      try { history.replaceState(null, "", "#" + seed); } catch (e) {}
    }
    generate(seed);
  }
  if (sceneEl.hasLoaded) boot(); else sceneEl.addEventListener("loaded", boot);
</script>
</body>
</html>
