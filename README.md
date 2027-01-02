<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>для тебя |</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #000;
      color: #fff;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      height: 100dvh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 44px 14px 22px;
    }

    .title {
      font-size: 32px;
      font-weight: 500;
      letter-spacing: 0.4px;
      z-index: 3;
      display: flex;
      align-items: center;
      gap: 3px;
      text-shadow: 0 0 18px rgba(255, 255, 255, 0.15);
    }

    .cursor {
      display: inline-block;
      width: 2px;
      height: 32px;
      background: #f5f5f5;
      animation: blink 0.85s steps(1) infinite;
    }

    @keyframes blink {
      0%, 50% { opacity: 1; }
      51%, 100% { opacity: 0; }
    }

    canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    .code-card {
      position: relative;
      z-index: 3;
      width: min(92vw, 390px);
      background: rgba(18, 18, 20, 0.92);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 16px;
      padding: 13px 16px 15px;
      backdrop-filter: blur(10px);
      box-shadow: 0 14px 36px rgba(0, 0, 0, 0.75);
      font-family: "SF Mono", "Fira Code", Menlo, Consolas, monospace;
      font-size: 13.5px;
      line-height: 1.72;
    }

    .dots {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 11px;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
    }
    .dot.r { background: #ff5f56; }
    .dot.y { background: #ffbd2e; }
    .dot.g { background: #27c93f; }

    .filename {
      margin-left: 8px;
      color: #a1a1aa;
      font-size: 13px;
    }

    .line {
      display: flex;
      align-items: baseline;
      gap: 14px;
      padding: 1px 8px 1px 6px;
      margin: 0 -8px;
      border-left: 2.5px solid transparent;
      color: #9ca3af;
      white-space: nowrap;
    }

    .line.active {
      background: rgba(255, 255, 255, 0.07);
      border-left-color: #38bdf8;
      color: #f4f4f5;
    }

    .ln {
      color: #52525b;
      width: 18px;
      text-align: right;
      user-select: none;
      font-size: 12.5px;
    }

    .kw { color: #c084fc; }
    .str { color: #86efac; }
    .fn { color: #60a5fa; }
    .prop { color: #facc15; }
  </style>
</head>
<body>
  <div class="title">для тебя<span class="cursor"></span></div>
  <canvas id="scene"></canvas>

  <div class="code-card">
    <div class="dots">
      <span class="dot r"></span>
      <span class="dot y"></span>
      <span class="dot g"></span>
      <span class="filename">wish.ts</span>
    </div>
    <div id="codeLines"></div>
  </div>

  <script>
    const canvas = document.getElementById("scene");
    const ctx = canvas.getContext("2d");

    const phrases = [
      "я тебя люблю",
      "i love you",
      "je t'aime",
      "ich liebe dich",
      "ti amo",
      "te amo",
      "seni seviyorum",
      "kocham cię",
      "я тебе кохаю",
      "eu te amo"
    ];

    const codePages = [
      [
        { n: 1, html: '<span class="kw">const</span> words = <span class="str">"я тебя люблю"</span>', active: true },
        { n: 2, html: '<span class="kw">const</span> heart = <span class="fn">fill</span>(words)' },
        { n: 3, html: '<span class="kw">const</span> fir = <span class="fn">grow</span>(heart)' },
        { n: 4, html: '<span class="kw">for</span> (<span class="kw">const</span> branch <span class="kw">of</span> fir) {' }
      ],
      [
        { n: 5, html: '&nbsp;&nbsp;<span class="kw">await</span> branch.<span class="fn">unfold</span>()' },
        { n: 6, html: '}' },
        { n: 7, html: '<span class="kw">const</span> light = fir.<span class="fn">glow</span>()', active: true },
        { n: 8, html: 'light.<span class="fn">spiralTo</span>(fir.<span class="prop">top</span>)' }
      ],
      [
        { n: 8, html: 'light.<span class="fn">spiralTo</span>(fir.<span class="prop">top</span>)' },
        { n: 9, html: '<span class="kw">await</span> heart.<span class="fn">pause</span>()' },
        { n: 10, html: 'heart.<span class="fn">shine</span>()' },
        { n: 11, html: '<span class="kw">return</span> heart.<span class="fn">wish</span>()', active: true }
      ]
    ];

    let activePage = -1;
    function renderCodePage(idx) {
      if (idx === activePage) return;
      activePage = idx;
      const el = document.getElementById("codeLines");
      el.innerHTML = codePages[idx]
        .map(
          (l) =>
            `<div class="line ${l.active ? "active" : ""}"><span class="ln">${l.n}</span><span>${l.html}</span></div>`
        )
        .join("");
    }

    function heartSDF(x, y) {
      // Нормализованное сердце: центр около (0, 0)
      const nx = x;
      const ny = -y;
      const a = nx * nx + ny * ny - 1;
      return a * a * a - nx * nx * ny * ny * ny;
    }

    // Контур ёлки с 4 ярусами и стволом, как на скриншотах 1 и 3
    function treeHalfWidth(v) {
      // v от 0 (верхушка) до 1 (низ)
      if (v < 0 || v > 1) return -1;
      if (v > 0.9) return 0.085; // ствол
      const tiers = [
        [0.00, 0.27, 0.02, 0.27],
        [0.19, 0.48, 0.14, 0.46],
        [0.39, 0.71, 0.24, 0.68],
        [0.61, 0.91, 0.36, 0.88]
      ];
      let w = -1;
      for (const [start, end, wStart, wEnd] of tiers) {
        if (v >= start && v <= end) {
          const u = (v - start) / (end - start);
          w = Math.max(w, wStart + (wEnd - wStart) * u);
        }
      }
      return w;
    }

    let vw = 0, vh = 0, cx = 0, cy = 0, scale = 0;
    let heartRows = [];
    let treeRows = [];
    let heartCells = [];

    function rebuildGeometry() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      vw = window.innerWidth;
      vh = window.innerHeight;
      canvas.width = Math.floor(vw * dpr);
      canvas.height = Math.floor(vh * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      cx = vw * 0.5;
      cy = vh * 0.44;
      scale = Math.min(vw * 0.42, vh * 0.25);

      // Плотные строки текста для ёлки
      treeRows = [];
      const rowH = 9.5;
      const topY = cy - scale * 1.15;
      const botY = cy + scale * 1.18;
      let phraseCursor = 0;

      for (let y = topY, r = 0; y <= botY; y += rowH, r++) {
        const v = (y - topY) / (botY - topY);
        const hw = treeHalfWidth(v) * scale * 1.12;
        if (hw <= 0) continue;

        const chars = [];
        let x = cx - hw;
        while (x <= cx + hw) {
          const p = phrases[phraseCursor % phrases.length] + " ";
          for (let i = 0; i < p.length && x <= cx + hw; i++) {
            const ch = p[i];
            if (ch !== " ") {
              chars.push({ ch, x, y, v, seed: (r * 31 + i * 17) % 100 });
            }
            x += 5.4;
          }
          phraseCursor++;
        }
        treeRows.push({ y, v, chars });
      }

      // Пиксельное сердце + текстовый ореол (как на скриншоте 2)
      heartCells = [];
      const cell = 6;
      const hRadius = scale * 0.88;
      for (let dy = -hRadius; dy <= hRadius; dy += cell) {
        for (let dx = -hRadius * 1.15; dx <= hRadius * 1.15; dx += cell) {
          const nx = dx / (hRadius * 0.92);
          const ny = dy / (hRadius * 0.92);
          const val = heartSDF(nx, ny);
          if (val <= 0) {
            const dist = Math.sqrt(nx * nx + ny * ny);
            heartCells.push({
              x: cx + dx,
              y: cy - scale * 0.05 + dy,
              size: cell - 1.1,
              dist,
              phase: (dx * 0.07 + dy * 0.09)
            });
          }
        }
      }

      heartRows = [];
      let pIdx = 0;
      for (let y = cy - hRadius * 1.25; y <= cy + hRadius * 1.15; y += 10.5) {
        const dy = (y - (cy - scale * 0.05)) / (hRadius * 0.92);
        const spans = [];
        let inSpan = false;
        let startX = 0;
        for (let x = cx - hRadius * 1.45; x <= cx + hRadius * 1.45; x += 6) {
          const dx = (x - cx) / (hRadius * 0.92);
          const val = heartSDF(dx, dy);
          const near = val <= 0.45 && val > -0.15;
          if (near && !inSpan) {
            inSpan = true;
            startX = x;
          } else if (!near && inSpan) {
            inSpan = false;
            spans.push([startX, x]);
          }
        }
        if (inSpan) spans.push([startX, cx + hRadius * 1.45]);

        const textItems = [];
        for (const [s, e] of spans) {
          if (e - s < 18) continue;
          const phrase = phrases[pIdx % phrases.length] + " ";
          pIdx++;
          let px = s;
          for (let i = 0; i < phrase.length && px < e; i++) {
            if (phrase[i] !== " ") {
              textItems.push({ ch: phrase[i], x: px, y });
            }
            px += 5.6;
          }
        }
        heartRows.push(...textItems);
      }
    }

    function drawMiniRedHeart(x, y, s, alpha) {
      if (alpha <= 0) return;
      ctx.save();
      ctx.translate(x, y);
      ctx.globalAlpha = alpha;
      ctx.fillStyle = "#ff2a4b";
      ctx.shadowColor = "rgba(255, 35, 70, 0.95)";
      ctx.shadowBlur = 14;
      ctx.beginPath();
      ctx.moveTo(0, s * 0.45);
      ctx.bezierCurveTo(-s * 1.1, -s * 0.35, -s * 0.55, -s * 1.15, 0, -s * 0.45);
      ctx.bezierCurveTo(s * 0.55, -s * 1.15, s * 1.1, -s * 0.35, 0, s * 0.45);
      ctx.fill();
      ctx.restore();
    }

    function drawStarFlare(x, y, intensity, pulse) {
      ctx.save();
      ctx.translate(x, y);
      ctx.globalCompositeOperation = "lighter";

      const halo = ctx.createRadialGradient(0, 0, 1, 0, 0, 120 * intensity);
      halo.addColorStop(0, "rgba(255, 252, 230, 1)");
      halo.addColorStop(0.18, "rgba(255, 215, 90, 0.85)");
      halo.addColorStop(0.5, "rgba(245, 158, 11, 0.25)");
      halo.addColorStop(1, "rgba(245, 158, 11, 0)");
      ctx.fillStyle = halo;
      ctx.beginPath();
      ctx.arc(0, 0, 120 * intensity, 0, Math.PI * 2);
      ctx.fill();

      // Горизонтальный и вертикальный лучи
      const rayLen = 135 * intensity * pulse;
      const hGrad = ctx.createLinearGradient(-rayLen, 0, rayLen, 0);
      hGrad.addColorStop(0, "rgba(255,240,180,0)");
      hGrad.addColorStop(0.5, "rgba(255,252,235,0.95)");
      hGrad.addColorStop(1, "rgba(255,240,180,0)");
      ctx.fillStyle = hGrad;
      ctx.fillRect(-rayLen, -2.2, rayLen * 2, 4.4);

      const vGrad = ctx.createLinearGradient(0, -rayLen * 0.72, 0, rayLen * 0.72);
      vGrad.addColorStop(0, "rgba(255,240,180,0)");
      vGrad.addColorStop(0.5, "rgba(255,252,235,0.95)");
      vGrad.addColorStop(1, "rgba(255,240,180,0)");
      ctx.fillStyle = vGrad;
      ctx.fillRect(-2.2, -rayLen * 0.72, 4.4, rayLen * 1.44);

      // 4-конечная звезда
      ctx.fillStyle = "#fffef5";
      ctx.beginPath();
      const rOuter = 24 * intensity * pulse;
      const rInner = 4 * intensity * pulse;
      for (let i = 0; i < 8; i++) {
        const a = (i * Math.PI) / 4;
        const r = i % 2 === 0 ? rOuter
