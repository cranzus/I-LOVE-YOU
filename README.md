<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Heart Bloom — Я люблю тебе</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%; height: 100%;
      background: #050208;
      overflow: hidden;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
    }
    canvas { display: block; width: 100%; height: 100%; }
    .badge {
      position: fixed; left: 50%; top: 50%;
      transform: translate(-50%, -50%) scale(0.9);
      padding: 12px 26px;
      border-radius: 999px;
      border: 1.5px solid rgba(255, 105, 180, 0.9);
      background: rgba(12, 3, 16, 0.85);
      color: #fff;
      font-size: clamp(16px, 2.4vw, 24px);
      font-weight: 600;
      box-shadow: 0 0 24px rgba(255, 79, 163, 0.65);
      opacity: 0;
      transition: opacity 0.8s ease, transform 0.8s ease;
      pointer-events: none;
      white-space: nowrap;
    }
    .badge.show { opacity: 1; transform: translate(-50%, -50%) scale(1); }
    .replay {
      position: fixed; right: 18px; bottom: 18px;
      padding: 8px 16px; border-radius: 999px;
      border: 1px solid rgba(255, 105, 180, 0.5);
      background: rgba(255, 79, 163, 0.14);
      color: #ffb3d9; cursor: pointer; font-size: 13px;
    }
  </style>
</head>
<body>
  <canvas id="c"></canvas>
  <div class="badge" id="badge">я люблю тебе Іруся</div>
  <button class="replay" id="replay">Повторити</button>
  <script>
    const canvas = document.getElementById('c');
    const ctx = canvas.getContext('2d');
    const badge = document.getElementById('badge');
    const params = new URLSearchParams(location.search);
    if (params.get('text')) badge.textContent = params.get('text');

    const phrases = [
      "Я люблю тебе", "I love you", "Je t'aime", "Te amo", "Ti amo",
      "Ich liebe dich", "Kocham cię", "Eu te amo", "Te iubesc", "Miluji tě",
      "Szeretlek", "Jag älskar dig", "Jeg elsker deg", "Rakastan sinua",
      "Seni seviyorum", "愛してる", "사랑해", "我爱你", "أحبك", "Ljubim te",
      "Volim te", "Обичам те", "Aš tave myliu", "Es tevi mīlu", "Ma armastan sind",
      "T'estimo", "Mahal kita", "Aku cinta kamu", "Anh yêu em", "ฉันรักคุณ"
    ];

    let w, h, dpr, startTime, rafId;
    const stepMs = 180;

    function resize() {
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      w = canvas.clientWidth; h = canvas.clientHeight;
      canvas.width = w * dpr; canvas.height = h * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    function heartPoint(t, scale) {
      const x = 16 * Math.pow(Math.sin(t), 3);
      const y = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
      return { x: w / 2 + x * scale, y: h / 2 + y * scale - 10 };
    }

    function draw(now) {
      const elapsed = now - startTime;
      ctx.clearRect(0, 0, w, h);

      const scale = Math.min(w, h) / 36;
      const count = phrases.length;

      for (let i = 0; i < count; i++) {
        const appearAt = i * stepMs;
        if (elapsed < appearAt) continue;

        const alpha = Math.min((elapsed - appearAt) / 450, 1);
        const t = (i / count) * Math.PI * 2;
        const p = heartPoint(t, scale);

        ctx.save();
        ctx.globalAlpha = alpha;
        ctx.font = `600 ${Math.max(11, Math.min(15, scale * 0.85))}px system-ui, sans-serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.shadowColor = '#ff2a9d';
        ctx.shadowBlur = 12;
        ctx.fillStyle = i === 0 ? '#ffffff' : '#ff79be';
        ctx.fillText(phrases[i], p.x, p.y);
        ctx.restore();
      }

      if (elapsed > count * stepMs + 300) {
        badge.classList.add('show');
      }

      rafId = requestAnimationFrame(draw);
    }

    function restart() {
      cancelAnimationFrame(rafId);
      badge.classList.remove('show');
      startTime = performance.now();
      rafId = requestAnimationFrame(draw);
    }

    window.addEventListener('resize', resize);
    document.getElementById('replay').addEventListener('click', restart);
    resize();
    restart();
  </script>
</body>
</html>
