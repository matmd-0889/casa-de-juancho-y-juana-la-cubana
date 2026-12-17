<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>La Casa de Juancho y Juana</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;600;700&family=JetBrains+Mono:wght@400;700&display=swap');

    :root {
      --cyan: #22d3ee;
      --green: #4ade80;
      --orange: #fb923c;
      --pink: #f472b6;
      --bg: #090d16;
      --panel: #111827;
    }

    body {
      font-family: 'Space Grotesk', sans-serif;
      background-color: var(--bg);
      color: #f3f4f6;
      background-image: radial-gradient(circle at 15% 15%, rgba(34, 211, 238, 0.08), transparent 35%),
                        radial-gradient(circle at 85% 20%, rgba(251, 146, 60, 0.08), transparent 35%);
    }

    .mono { font-family: 'JetBrains Mono', monospace; }

    .oled-screen {
      background: #020617;
      border: 3px solid #1e293b;
      box-shadow: inset 0 0 24px rgba(34, 211, 238, 0.15), 0 0 18px rgba(34, 211, 238, 0.12);
    }

    .oled-screen-juana {
      background: #020617;
      border: 3px solid #3f1d2e;
      box-shadow: inset 0 0 24px rgba(244, 114, 182, 0.18), 0 0 18px rgba(251, 146, 60, 0.15);
    }

    .eye {
      transition: transform 0.08s ease-out, height 0.15s ease, border-radius 0.2s ease, background-color 0.2s ease;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }

    @keyframes dance {
      0%, 100% { transform: rotate(-6deg) translateY(0); }
      50% { transform: rotate(6deg) translateY(-8px); }
    }

    .float-anim { animation: float 3s ease-in-out infinite; }
    .dance-anim { animation: dance 0.6s ease-in-out infinite; }

    canvas {
      touch-action: none;
      cursor: crosshair;
    }
  </style>
</head>
<body class="min-h-screen pb-16">

  <!-- Header -->
  <header class="border-b border-slate-800 bg-slate-950/80 backdrop-blur sticky top-0 z-30">
    <div class="max-w-6xl mx-auto px-4 py-4 flex flex-wrap items-center justify-between gap-4">
      <div>
        <h1 class="text-2xl md:text-3xl font-bold tracking-tight bg-gradient-to-r from-cyan-400 via-emerald-400 to-orange-400 bg-clip-text text-transparent">
          La Casa de Juancho y Juana
        </h1>
        <p class="text-xs md:text-sm text-slate-400 mono">Comunidad maker • Dibujos, amor, ideas y consejos</p>
      </div>
      <div class="flex items-center gap-3">
        <button id="loveBtn" class="px-4 py-2 rounded-xl bg-pink-500/20 border border-pink-400/50 text-pink-300 hover:bg-pink-500/30 font-semibold transition flex items-center gap-2">
          <span>❤️ Mandar Amor</span>
          <span id="loveCount" class="mono bg-pink-500/30 px-2 py-0.5 rounded-lg text-sm">0</span>
        </button>
        <button id="soundToggle" class="px-3 py-2 rounded-xl bg-slate-800 border border-slate-700 text-slate-200 hover:bg-slate-700 text-sm mono">
          🔊 Audio: ON
        </button>
      </div>
    </div>
  </header>

  <main class="max-w-6xl mx-auto px-4 mt-8 space-y-10">

    <!-- Alerta de Moderación -->
    <div id="modBanner" class="hidden rounded-xl border border-red-500/60 bg-red-950/60 p-4 text-red-200 text-sm font-medium"></div>

    <!-- Pantallas OLED de Juancho y Juana -->
    <section class="grid md:grid-cols-2 gap-6">
      <!-- Juancho -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-6 space-y-4">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-xl font-bold text-cyan-400">JUANCHO-ESP32</h2>
            <p id="juanchoStatus" class="text-xs text-slate-400 mono">Estado: Feliz y vigilante</p>
          </div>
          <span class="px-2.5 py-1 rounded-full text-xs mono bg-cyan-500/10 text-cyan-300 border border-cyan-500/30">ONLINE</span>
        </div>

        <div id="juanchoScreen" class="oled-screen rounded-2xl h-48 flex flex-col items-center justify-center relative overflow-hidden">
          <div class="flex items-center gap-10">
            <div id="jEyeL" class="eye w-12 h-14 bg-cyan-400 rounded-2xl shadow-[0_0_20px_#22d3ee]"></div>
            <div id="jEyeR" class="eye w-12 h-14 bg-cyan-400 rounded-2xl shadow-[0_0_20px_#22d3ee]"></div>
          </div>
          <div id="jMouth" class="mt-5 w-14 h-2 bg-cyan-400 rounded-full opacity-80"></div>
          <div id="jFx" class="absolute top-3 right-4 text-2xl opacity-0 transition-opacity"></div>
        </div>

        <div class="flex flex-wrap gap-2">
          <button onclick="setMood('feliz')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-cyan-500/20 border border-slate-700 text-xs">😄 Feliz</button>
          <button onclick="setMood('enamorado')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-pink-500/20 border border-slate-700 text-xs">😍 Enamorado</button>
          <button onclick="setMood('sorprendido')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-amber-500/20 border border-slate-700 text-xs">😮 Sorprendido</button>
          <button onclick="setMood('fiesta')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-emerald-500/20 border border-slate-700 text-xs">🎉 Fiesta</button>
          <button onclick="setMood('pensando')" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-indigo-500/20 border border-slate-700 text-xs">🤔 Pensando</button>
        </div>
      </div>

      <!-- Juana la Cubana -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-6 space-y-4">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-xl font-bold text-orange-400">Juana la Cubana</h2>
            <p id="juanaStatus" class="text-xs text-slate-400 mono">Estado: Tirando buena vibra</p>
          </div>
          <span class="px-2.5 py-1 rounded-full text-xs mono bg-orange-500/10 text-orange-300 border border-orange-500/30">RITMO ON</span>
        </div>

        <div id="juanaScreen" class="oled-screen-juana rounded-2xl h-48 flex flex-col items-center justify-center relative overflow-hidden">
          <div id="juanaFlower" class="absolute top-3 left-4 text-3xl float-anim">🌺</div>
          <div class="flex items-center gap-10">
            <div id="juEyeL" class="eye w-12 h-14 bg-pink-400 rounded-full shadow-[0_0_20px_#f472b6]"></div>
            <div id="juEyeR" class="eye w-12 h-14 bg-pink-400 rounded-full shadow-[0_0_20px_#f472b6]"></div>
          </div>
          <div id="juMouth" class="mt-5 w-16 h-3 border-b-4 border-orange-400 rounded-b-full"></div>
          <div id="juFx" class="absolute top-3 right-4 text-2xl opacity-0 transition-opacity">🎵</div>
        </div>

        <div class="flex flex-wrap gap-2">
          <button onclick="toggleJuanaDance()" id="danceBtn" class="px-4 py-1.5 rounded-lg bg-orange-500/20 hover:bg-orange-500/30 border border-orange-400/40 text-orange-200 text-xs font-semibold">
            💃 Poner a bailar a Juana
          </button>
          <button onclick="sendLove()" class="px-4 py-1.5 rounded-lg bg-pink-500/20 hover:bg-pink-500/30 border border-pink-400/40 text-pink-200 text-xs font-semibold">
            💖 Tirar flores
          </button>
        </div>
      </div>
    </section>

    <!-- Estación de Dibujos + Buzón -->
    <section class="grid lg:grid-cols-2 gap-6">
      <!-- Estación de Dibujos -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-6 space-y-4">
        <h3 class="text-lg font-bold text-emerald-400">🎨 Estación de Dibujos</h3>
        <p class="text-xs text-slate-400">Dibuja algo bonito para Juancho o Juana. El filtro bloquea palabras o dibujos inapropiados.</p>

        <div class="bg-slate-950 border border-slate-700 rounded-xl overflow-hidden">
          <canvas id="drawCanvas" width="520" height="280" class="w-full h-64 block"></canvas>
        </div>

        <div class="flex flex-wrap items-center gap-3">
          <div class="flex items-center gap-1.5" id="colorPalette">
            <button data-color="#22d3ee" class="w-7 h-7 rounded-full bg-cyan-400 ring-2 ring-white"></button>
            <button data-color="#4ade80" class="w-7 h-7 rounded-full bg-emerald-400"></button>
            <button data-color="#fb923c" class="w-7 h-7 rounded-full bg-orange-400"></button>
            <button data-color="#f472b6" class="w-7 h-7 rounded-full bg-pink-400"></button>
            <button data-color="#facc15" class="w-7 h-7 rounded-full bg-yellow-400"></button>
            <button data-color="#f8fafc" class="w-7 h-7 rounded-full bg-slate-50"></button>
            <button data-color="#020617" title="Borrador" class="px-2 py-1 rounded-lg bg-slate-800 text-xs border border-slate-600">Borrador</button>
          </div>

          <label class="flex items-center gap-2 text-xs text-slate-300 ml-auto">
            Grosor
            <input id="brushSize" type="range" min="2" max="20" value="5" class="w-20 accent-cyan-400" />
          </label>
          <button id="clearCanvas" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs border border-slate-700">Limpiar</button>
        </div>

        <div class="grid sm:grid-cols-2 gap-3">
          <input id="drawAuthor" type="text" placeholder="Tu nombre o apodo" class="bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-cyan-400" />
          <input id="drawMessage" type="text" placeholder="Dedicatoria corta" class="bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-cyan-400" />
        </div>

        <button id="submitDrawing" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 text-slate-950 font-bold hover:opacity-90 transition">
          Enviar dibujo a la galería
        </button>
      </div>

      <!-- Buzón de Mejoras, Funciones y Consejos -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-6 space-y-4">
        <h3 class="text-lg font-bold text-orange-400">💡 Buzón de Mejoras y Consejos</h3>
        <p class="text-xs text-slate-400">Comparte ideas de código, hardware, animaciones, consejos o buenas vibras.</p>

        <form id="ideaForm" class="space-y-3">
          <div class="grid sm:grid-cols-2 gap-3">
            <input id="ideaAuthor" type="text" placeholder="Tu nombre" required class="bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-orange-400" />
            <select id="ideaCategory" class="bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-orange-400">
              <option value="Mejora">🔧 Mejora</option>
              <option value="Nueva Función">✨ Nueva Función</option>
              <option value="Consejo / Tip">🧠 Consejo / Tip</option>
              <option value="Hardware">🔌 Hardware</option>
              <option value="Animación">🎞️ Animación</option>
              <option value="Buenas Vibras">❤️ Buenas Vibras</option>
            </select>
          </div>
          <textarea id="ideaText" rows="3" placeholder="Escribe tu idea, consejo o mensaje bonito..." required class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-orange-400"></textarea>
          <button type="submit" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-orange-500 to-pink-500 text-slate-950 font-bold hover:opacity-90 transition">
            Publicar en el muro
          </button>
        </form>

        <div class="border-t border-slate-800 pt-4">
          <h4 class="text-sm font-semibold text-slate-300 mb-3">Muro de Ideas en vivo</h4>
          <div id="ideasList" class="space-y-3 max-h-64 overflow-y-auto pr-1"></div>
        </div>
      </div>
    </section>

    <!-- Galería de Dibujos -->
    <section class="bg-slate-900/90 border border-slate-800 rounded-2xl p-6 space-y-4">
      <div class="flex items-center justify-between flex-wrap gap-2">
        <h3 class="text-lg font-bold text-cyan-400">🖼️ Galería de la Comunidad</h3>
        <span class="text-xs text-slate-400 mono">Guardado local en este navegador</span>
      </div>
      <div id="galleryGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </section>

  </main>

  <footer class="max-w-6xl mx-auto px-4 mt-12 text-center text-xs text-slate-500 mono">
    La Casa de Juancho y Juana • Hecho con ❤️ y buena vibra maker
  </footer>

  <script>
    // ---------- Audio Retro (Web Audio API) ----------
    let soundEnabled = true;
    let audioCtx = null;

    function playBeep(freq = 660, duration = 0.08, type = 'sine') {
      if (!soundEnabled) return;
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.value = freq;
        gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (e) {}
    }

    document.getElementById('soundToggle').addEventListener('click', (e) => {
      soundEnabled = !soundEnabled;
      e.target.textContent = soundEnabled ? '🔊 Audio: ON' : '🔇 Audio: OFF';
      if (soundEnabled) playBeep(520, 0.07);
    });

    // ---------- Filtro de Moderación Local ----------
    const BANNED_WORDS = [
      'idiota','estupido','estúpido','imbecil','imbécil','pendejo','puta','puto',
      'mierda','verga','cabron','cabrón','maldito','asco','muere','matar','odio',
      'tonto','basura','perra','zorra','sex','porn','nazi','droga'
    ];

    function checkModeration(text) {
      const lower = (text || '').toLowerCase();
      for (const word of BANNED_WORDS) {
        if (lower.includes(word)) {
          return { ok: false, reason: 'Contenido bloqueado por el filtro de respeto de La Casa de Juancho y Juana.' };
        }
      }
      return { ok: true };
    }

    function showBanner(msg) {
      const banner = document.getElementById('modBanner');
      banner.textContent = '🛡️ ' + msg;
      banner.classList.remove('hidden');
      setMood('alerta');
      playBeep(200, 0.25, 'sawtooth');
      setTimeout(() => banner.classList.add('hidden'), 4500);
    }

    // ---------- Ojos OLED y Ánimos ----------
    const jEyeL = document.getElementById('jEyeL');
    const jEyeR = document.getElementById('jEyeR');
    const jMouth = document.getElementById('jMouth');
    const jFx = document.getElementById('jFx');
    const jStatus = document.getElementById('juanchoStatus');

    document.addEventListener('mousemove', (e) => {
      const dx = (e.clientX / window.innerWidth - 0.5) * 18;
      const dy = (e.clientY / window.innerHeight - 0.5) * 14;
      jEyeL.style.transform = `translate(${dx}px, ${dy}px)`;
      jEyeR.style.transform = `translate(${dx}px, ${dy}px)`;
      document.getElementById('juEyeL').style.transform = `translate(${dx * 0.7}px, ${dy * 0.7}px)`;
      document.getElementById('juEyeR').style.transform = `translate(${dx * 0.7}px, ${dy * 0.7}px)`;
    });

    function setMood(mood) {
      jEyeL.style.backgroundColor = '#22d3ee';
      jEyeR.style.backgroundColor = '#22d3ee';
      jEyeL.style.height = '3.5rem';
      jEyeR.style.height = '3.5rem';
      jFx.style.opacity = '0';

      if (mood === 'feliz') {
        jStatus.textContent = 'Estado: Feliz y vigilante';
        jMouth.className = 'mt-5 w-16 h-3 border-b-4 border-cyan-400 rounded-b-full';
        playBeep(700, 0.08);
      } else if (mood === 'enamorado') {
        jStatus.textContent = 'Estado: ¡Lleno de amor!';
        jEyeL.style.backgroundColor = '#f472b6';
        jEyeR.style.backgroundColor = '#f472b6';
        jFx.textContent = '❤️';
        jFx.style.opacity = '1';
        playBeep(880, 0.12);
      } else if (mood === 'sorprendido') {
        jStatus.textContent = 'Estado: ¡Whoa!';
        jEyeL.style.height = '4.5rem';
        jEyeR.style.height = '4.5rem';
        jMouth.className = 'mt-5 w-6 h-6 border-2 border-cyan-400 rounded-full';
        playBeep(980, 0.09);
      } else if (mood === 'fiesta') {
        jStatus.textContent = 'Estado: ¡Modo fiesta!';
        jEyeL.style.backgroundColor = '#4ade80';
        jEyeR.style.backgroundColor = '#fb923c';
        jFx.textContent = '🎉';
        jFx.style.opacity = '1';
        playBeep(660, 0.07);
        setTimeout(() => playBeep(880, 0.09), 90);
      } else if (mood === 'pensando') {
        jStatus.textContent = 'Estado: Procesando ideas...';
        jEyeL.style.height = '1.6rem';
        jEyeR.style.height = '2.6rem';
        jFx.textContent = '💭';
        jFx.style.opacity = '1';
        playBeep(440, 0.1);
      } else if (mood === 'alerta') {
        jStatus.textContent = 'Estado: Filtro de seguridad activado';
        jEyeL.style.backgroundColor = '#ef4444';
        jEyeR.style.backgroundColor = '#ef4444';
        jFx.textContent = '🛡️';
        jFx.style.opacity = '1';
      }
    }

    // ---------- Juana Baila ----------
    let dancing = false;
    function toggleJuanaDance() {
      dancing = !dancing;
      const flower = document.getElementById('juanaFlower');
      const fx = document.getElementById('juFx');
      const status = document.getElementById('juanaStatus');
      const btn = document.getElementById('danceBtn');
      if (dancing) {
        flower.className = 'absolute top-3 left-4 text-3xl dance-anim';
        fx.style.opacity = '1';
        status.textContent = 'Estado: ¡Bailando con sabor!';
        btn.textContent = '⏸️ Pausar baile';
        playBeep(587, 0.08);
      } else {
        flower.className = 'absolute top-3 left-4 text-3xl float-anim';
        fx.style.opacity = '0';
        status.textContent = 'Estado: Tirando buena vibra';
        btn.textContent = '💃 Poner a bailar a Juana';
      }
    }

    // ---------- Contador de Amor ----------
    let loveCount = Number(localStorage.getItem('jj_love') || 0);
    document.getElementById('loveCount').textContent = loveCount;

    function sendLove() {
      loveCount++;
      localStorage.setItem('jj_love', loveCount);
      document.getElementById('loveCount').textContent = loveCount;
      setMood('enamorado');
      document.getElementById('juFx').textContent = '💖';
      document.getElementById('juFx').style.opacity = '1';
      setTimeout(() => { if (!dancing) document.getElementById('juFx').style.opacity = '0'; }, 1200);
    }
    document.getElementById('loveBtn').addEventListener('click', sendLove);

    // ---------- Canvas de Dibujo ----------
    const canvas = document.getElementById('drawCanvas');
    const ctx = canvas.getContext('2d');
    ctx.fillStyle = '#020617';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    let drawing = false;
    let currentColor = '#22d3ee';
    let brushSize = 5;

    function getPos(e) {
      const rect = canvas.getBoundingClientRect();
      const scaleX = canvas.width / rect.width;
      const scaleY = canvas.height / rect.height;
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return { x: (clientX - rect.left) * scaleX, y: (clientY - rect.top) * scaleY };
    }

    function startDraw(e) {
      drawing = true;
      const pos = getPos(e);
      ctx.beginPath();
      ctx.moveTo(pos.x, pos.y);
      e.preventDefault();
    }
    function doDraw(e) {
      if (!drawing) return;
      const pos = getPos(e);
      ctx.lineTo(pos.x, pos.y);
      ctx.strokeStyle = currentColor;
      ctx.lineWidth = brushSize;
      ctx.lineCap = 'round';
      ctx.stroke();
      e.preventDefault();
    }
    function stopDraw() { drawing = false; }

    canvas.addEventListener('mousedown', startDraw);
    canvas.addEventListener('mousemove', doDraw);
    window.addEventListener('mouseup', stopDraw);
    canvas.addEventListener('touchstart', startDraw, { passive: false });
    canvas.addEventListener('touchmove', doDraw, { passive: false });
    window.addEventListener('touchend', stopDraw);

    document.querySelectorAll('#colorPalette button').forEach(btn => {
      btn.addEventListener('click', () => {
        currentColor = btn.dataset.color;
        document.querySelectorAll('#colorPalette button').forEach(b => b.classList.remove('ring-2', 'ring-white'));
        btn.classList.add('ring-2', 'ring-white');
      });
    });

    document.getElementById('brushSize').addEventListener('input', (e) => {
      brushSize = Number(e.target.value);
    });

    document.getElementById('clearCanvas').addEventListener('click', () => {
      ctx.fillStyle = '#020617';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
    });

    // ---------- Galería e Ideas (localStorage) ----------
    let drawings = JSON.parse(localStorage.getItem('jj_drawings') || '[]');
    let ideas = JSON.parse(localStorage.getItem('jj_ideas') || '[]');

    function renderGallery() {
      const grid = document.getElementById('galleryGrid');
      if (!drawings.length) {
        grid.innerHTML = '<p class="text-sm text-slate-500 col-span-full">Aún no hay dibujos. ¡Sé el primero en mandar uno!</p>';
        return;
      }
      grid.innerHTML = drawings.map((d, i) => `
        <div class="bg-slate-950 border border-slate-800 rounded-xl overflow-hidden">
          <img src="${d.img}" alt="Dibujo" class="w-full h-44 object-cover bg-slate-900" />
          <div class="p-3 flex items-start justify-between gap-2">
            <div>
              <p class="text-sm font-semibold text-cyan-300">${d.author}</p>
              <p class="text-xs text-slate-400">${d.message || 'Sin dedicatoria'}</p>
            </div>
            <button onclick="reportDrawing(${i})" class="text-[11px] text-slate-500 hover:text-red-400">Reportar</button>
          </div>
        </div>
      `).join('');
    }

    function reportDrawing(idx) {
      drawings.splice(idx, 1);
      localStorage.setItem('jj_drawings', JSON.stringify(drawings));
      renderGallery();
      showBanner('Dibujo reportado y retirado de la galería.');
    }

    document.getElementById('submitDrawing').addEventListener('click', () => {
      const author = document.getElementById('drawAuthor').value.trim() || 'Anónimo';
      const message = document.getElementById('drawMessage').value.trim();
      const mod = checkModeration(author + ' ' + message);
      if (!mod.ok) return showBanner(mod.reason);

      drawings.unshift({ author, message, img: canvas.toDataURL('image/png') });
      localStorage.setItem('jj_drawings', JSON.stringify(drawings));
      renderGallery();
      document.getElementById('drawMessage').value = '';
      ctx.fillStyle = '#020617';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      setMood('fiesta');
    });

    function renderIdeas() {
      const list = document.getElementById('ideasList');
      if (!ideas.length) {
        list.innerHTML = '<p class="text-xs text-slate-500">Aún no hay ideas. ¡Deja tu primer consejo!</p>';
        return;
      }
      list.innerHTML = ideas.map((item, i) => `
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-3 space-y-1.5">
          <div class="flex items-center justify-between text-xs">
            <span class="font-semibold text-orange-300">${item.author}</span>
            <span class="px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">${item.category}</span>
          </div>
          <p class="text-sm text-slate-200">${item.text}</p>
          <div class="flex items-center justify-between pt-1">
            <button onclick="voteIdea(${i})" class="text-xs px-2 py-1 rounded-lg bg-emerald-500/15 text-emerald-300 hover:bg-emerald-500/25">👍 Apoyar (${item.votes})</button>
            <button onclick="reportIdea(${i})" class="text-[11px] text-slate-500 hover:text-red-400">Reportar</button>
          </div>
        </div>
      `).join('');
    }

    function voteIdea(i) {
      ideas[i].votes++;
      localStorage.setItem('jj_ideas', JSON.stringify(ideas));
      renderIdeas();
      playBeep(760, 0.06);
    }

    function reportIdea(i) {
      ideas.splice(i, 1);
      localStorage.setItem('jj_ideas', JSON.stringify(ideas));
      renderIdeas();
      showBanner('Publicación reportada y ocultada.');
    }

    document.getElementById('ideaForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const author = document.getElementById('ideaAuthor').value.trim();
      const category = document.getElementById('ideaCategory').value;
      const text = document.getElementById('ideaText').value.trim();
      const mod = checkModeration(author + ' ' + text);
      if (!mod.ok) return showBanner(mod.reason);

      ideas.unshift({ author, category, text, votes: 1 });
      localStorage.setItem('jj_ideas', JSON.stringify(ideas));
      renderIdeas();
      e.target.reset();
      setMood('feliz');
    });

    renderGallery();
    renderIdeas();
  </script>
</body>
</html>
