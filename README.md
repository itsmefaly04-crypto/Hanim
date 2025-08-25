<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Happy Birthday!</title>
  <meta name="description" content="Kartu ucapan ulang tahun interaktif ala TikTok – 1 file HTML" />
  <style>
    :root{
      --bg1:#0f0c29; --bg2:#302b63; --bg3:#24243e;
      --card: rgba(255,255,255,.09);
      --border: rgba(255,255,255,.18);
      --txt: #f8fafc;
      --accent: #ff71c6;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial;
      background: radial-gradient(1200px 600px at 20% -10%, #1f1147 0%, transparent 60%), linear-gradient(135deg,var(--bg1),var(--bg2) 60%,var(--bg3));
      color:var(--txt);
      overflow:hidden;
    }
    .stage{position:fixed; inset:0; display:grid; place-items:center}
    .hidden{display:none !important}

    /* COVER */
    .cover{position:relative; width:100%; height:100%; display:grid; place-items:center}
    .cover .glass{backdrop-filter: blur(10px); background: rgba(255,255,255,.06); border:1px solid var(--border); border-radius:28px; padding:28px; width:min(92%,520px); text-align:center; box-shadow: 0 20px 60px rgba(0,0,0,.45)}
    .cover h1{margin:10px 0 6px; font-size:clamp(26px, 6vw, 40px)}
    .cover p{margin:0 0 16px; opacity:.9}
    .btn{cursor:pointer; border:0; border-radius:16px; padding:14px 18px; font-weight:700; background:var(--accent); color:#160014; box-shadow:0 8px 20px rgba(255,113,198,.35)}
    .btn.ghost{background:transparent; color:var(--txt); border:1px solid var(--border)}
    .avatar{width:110px; height:110px; border-radius:50%; object-fit:cover; border:3px solid var(--border); box-shadow:0 10px 30px rgba(0,0,0,.35)}

    /* CARD */
    .card{position:relative; width:min(92%,760px); margin:auto; border-radius:28px; background:linear-gradient(180deg, rgba(255,255,255,.10), rgba(255,255,255,.06)); border:1px solid var(--border); padding:22px; box-shadow: 0 20px 60px rgba(0,0,0,.45)}
    .hdr{display:flex; align-items:center; gap:16px}
    .hdr .name{font-size:clamp(22px, 5vw, 34px); line-height:1.2}
    .badge{display:inline-block; padding:6px 10px; border-radius:999px; font-size:12px; background:rgba(255,113,198,.15); color:var(--accent)}
    .msg{font-size:clamp(16px, 3.5vw, 20px); line-height:1.7; margin:14px 0 8px; opacity:.95}
    .actions{display:flex; gap:10px; flex-wrap:wrap}
    .pill{font-size:12px; opacity:.8}

    /* FLOATERS */
    .float{position:fixed; left:0; top:0; width:100%; height:100%; pointer-events:none; overflow:hidden}
    .emoji{position:absolute; font-size:28px; animation:rise linear forwards; opacity:.9; filter: drop-shadow(0 6px 10px rgba(0,0,0,.35))}
    @keyframes rise{ to { transform: translateY(-110vh) rotate(360deg); opacity:.3 } }

    /* TYPEWRITER */
    .type{--dur:3s; display:inline-block; border-right:2px solid rgba(255,255,255,.7); white-space:nowrap; overflow:hidden; animation: typing var(--dur) steps(30,end), blink .9s step-end infinite}
    @keyframes typing{ from {width:0} to {width:100%} }
    @keyframes blink{ 50% { border-color: transparent } }

    /* PLAYER */
    .player{position:fixed; right:14px; bottom:14px; display:flex; align-items:center; gap:10px; background:rgba(0,0,0,.35); border:1px solid var(--border); padding:10px 12px; border-radius:14px; backdrop-filter: blur(6px)}
    .player button{cursor:pointer; border:0; background:var(--accent); color:#160014; border-radius:12px; padding:8px 12px; font-weight:700}
    .player small{opacity:.85}

    /* CANVAS */
    canvas#confetti{position:fixed; inset:0; width:100%; height:100%; pointer-events:none}

    /* SHARE TIP */
    .tip{position:fixed; left:50%; transform:translateX(-50%); bottom:64px; background:rgba(0,0,0,.4); border:1px solid var(--border); padding:10px 14px; border-radius:999px; font-size:12px; backdrop-filter: blur(6px)}
  </style>
</head>
<body>
  <canvas id="confetti"></canvas>
  <div class="float" id="float"></div>

  <!-- COVER/TAP TO OPEN -->
  <section class="stage cover" id="cover">
    <div class="glass">
      <img id="coverImg" class="avatar" alt="Foto" hidden />
      <h1>🎉 Ada Ucapan Buat <span id="coverTo">Kamu</span></h1>
      <p class="pill">Tap untuk membuka & nyalakan musik</p>
      <div style="display:flex; gap:10px; justify-content:center; margin-top:10px">
        <button class="btn" id="openBtn">Buka Sekarang</button>
        <button class="btn ghost" id="muteBtn">Tanpa Musik</button>
      </div>
    </div>
  </section>

  <!-- CARD CONTENT -->
  <main class="stage hidden" id="main">
    <section class="card">
      <div class="hdr">
        <img id="avatar" class="avatar" alt="Foto" hidden />
        <div>
          <div class="badge">Happy Birthday</div>
          <div class="name">Untuk <span id="toName">Sahabatku</span> 🥳</div>
        </div>
      </div>
      <p class="msg"><span class="type" id="line1">Semoga hari ini penuh tawa & kejutan manis.</span></p>
      <p class="msg" id="line2">Sehat selalu, dimudahkan semua urusan, dan semua mimpimu selangkah lebih dekat. 🎂✨</p>
      <div class="actions">
        <button class="btn" id="confettiBtn">Konfeti 🎊</button>
        <button class="btn ghost" id="shareBtn">Bagikan Link</button>
      </div>
    </section>
  </main>

  <!-- AUDIO -->
  <audio id="bgm" preload="auto" loop>
    <source id="bgmSrc" src="" type="audio/mpeg" />
  </audio>

  <div class="player hidden" id="player">
    <button id="playBtn">⏸︎</button>
    <small id="songName">Musik diputar</small>
  </div>

  <div class="tip hidden" id="tip">Tekan tombol Bagikan untuk kirim ke temanmu</div>

  <script>
    const $ = id=>document.getElementById(id);
    const qs = new URLSearchParams(location.search);

    // Params
    const P = {
      to: qs.get('to') || 'Sahabatku',
      msg1: qs.get('msg1') || 'Semoga hari ini penuh tawa & kejutan manis.',
      msg2: qs.get('msg2') || 'Sehat selalu, dimudahkan semua urusan, dan semua mimpimu selangkah lebih dekat. 🎂✨',
      photo: qs.get('photo') || '',
      bgm: qs.get('bgm') || 'https://files.freemusicarchive.org/storage-freemusicarchive-org/music/no_curator/Kevin_MacLeod/Calming/Kevin_MacLeod_-_Carefree.mp3',
      song: qs.get('song') || 'Carefree — Kevin MacLeod',
      accent: qs.get('accent') || '#ff71c6'
    };

    // Apply params
    $('toName').textContent = P.to;
    $('coverTo').textContent = P.to;
    $('line1').textContent = P.msg1; // typewriter
    $('line2').textContent = P.msg2;
    document.documentElement.style.setProperty('--accent', P.accent);
    $('bgmSrc').src = P.bgm; $('bgm').load();
    $('songName').textContent = P.song;

    if(P.photo){
      $('avatar').src = P.photo; $('avatar').hidden = false;
      $('coverImg').src = P.photo; $('coverImg').hidden = false;
    }

    // MUSIC CONTROL
    const bgm = $('bgm');
    const player = $('player');
    const playBtn = $('playBtn');
    let wantsMusic = true; // default: with music

    function showMain(){
      $('cover').classList.add('hidden');
      $('main').classList.remove('hidden');
      player.classList.remove('hidden');
      launchConfetti(140);
      spawnEmojis();
      if(wantsMusic){ bgm.play().catch(()=>{}); }
    }

    $('openBtn').addEventListener('click', ()=>{ wantsMusic = true; showMain(); });
    $('muteBtn').addEventListener('click', ()=>{ wantsMusic = false; showMain(); });

    playBtn.addEventListener('click', ()=>{
      if(bgm.paused){ bgm.play(); playBtn.textContent = '⏸︎'; }
      else{ bgm.pause(); playBtn.textContent = '▶︎'; }
    });

    // SHARE
    $('shareBtn').addEventListener('click', async ()=>{
      const url = location.href;
      if(navigator.share){
        try{ await navigator.share({title:'Ucapan Ulang Tahun 🎂', text:P.msg1, url}); }
        catch{}
      } else {
        try{ await navigator.clipboard.writeText(url); showTip('Link disalin!'); }
        catch{ prompt('Salin link ini:', url); }
      }
    });

    // Confetti button
    $('confettiBtn').addEventListener('click', ()=> launchConfetti(120));

    // Tip helper
    function showTip(txt){ const tip=$('tip'); tip.textContent=txt; tip.classList.remove('hidden'); setTimeout(()=>tip.classList.add('hidden'), 2200); }

    // FLOATING EMOJIS
    const float = $('float');
    const emojis = (qs.get('emoji') || '🎈,🎉,✨,🎂,💖').split(',');
    function spawnEmojis(){
      for(let i=0;i<30;i++) addEmoji();
      setInterval(addEmoji, 700);
    }
    function addEmoji(){
      const e = document.createElement('div');
      e.className = 'emoji';
      e.style.left = Math.random()*100 + 'vw';
      e.style.bottom = '-40px';
      e.style.animationDuration = 6 + Math.random()*6 + 's';
      e.style.fontSize = (24+Math.random()*16)+'px';
      e.textContent = emojis[Math.floor(Math.random()*emojis.length)];
      float.appendChild(e);
      setTimeout(()=> e.remove(), 13000);
    }

    // CONFETTI (vanilla)
    const conf = $('confetti');
    const ctx = conf.getContext('2d');
    function size(){ conf.width = innerWidth; conf.height = innerHeight; }
    addEventListener('resize', size); size();
    let dots = []; let anim = null;
    function launchConfetti(n=100){
      const W=conf.width, H=conf.height; const colors=['#ff71c6','#ffd166','#95d5b2','#56cfe1','#bdb2ff'];
      for(let i=0;i<n;i++) dots.push({x:Math.random()*W, y:-10, s:4+Math.random()*6, v:2+Math.random()*3, a:Math.random()*Math.PI, c:colors[Math|0(Math.random()*colors.length)]});
      if(!anim) anim=requestAnimationFrame(step);
    }
    function step(){
      const W=conf.width,H=conf.height; ctx.clearRect(0,0,W,H);
      dots.forEach(p=>{ p.y+=p.v; p.x+=Math.sin(p.y*0.02)*0.9; p.a+=0.05; ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.a); ctx.fillStyle=p.c; ctx.fillRect(-p.s/2,-p.s/2,p.s,p.s); ctx.restore(); });
      dots = dots.filter(p=>p.y<H+20);
      if(dots.length){ anim=requestAnimationFrame(step); } else { cancelAnimationFrame(anim); anim=null; }
    }
  </script>
</body>
</html>
