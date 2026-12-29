padding: 0; width: 100%; height: 100%;
      background: #0b1213; color: #f3f7f6; font-family: system-ui, -apple-system, sans-serif;
      overflow: hidden; touch-action: none;
    }
    #app { position: relative; width: 100%; height: 100%; display: flex; flex-direction: column; }
    canvas { display: block; width: 100%; height: 100%; }
    .screen {
      position: absolute; inset: 0; display: none; flex-direction: column;
      align-items: center; justify-content: center; padding: 20px;
      background: radial-gradient(circle at top, #153839 0%, #0b1213 70%);
      z-index: 20; overflow-y: auto;
    }
    .screen.active { display: flex; }
    .card {
      width: 100%; max-width: 520px; background: rgba(18, 28, 30, 0.94);
      border: 1px solid rgba(255,255,255,0.12); border-radius: 18px; padding: 20px;
      box-shadow: 0 20px 50px rgba(0,0,0,0.5);
    }
    h1 { margin: 0 0 6px; font-size: 32px; letter-spacing: 1px; color: #2ee6c5; text-align: center; }
    .sub { margin: 0 0 16px; text-align: center; color: #9eb3b0; font-size: 14px; }
    .row { display: flex; gap: 10px; margin-bottom: 14px; flex-wrap: wrap; }
    input {
      flex: 1; min-width: 180px; padding: 12px 14px; border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.16); background: #0d1617; color: #fff; font-size: 15px;
    }
    .classes { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 16px; }
    .cls {
      border: 1px solid rgba(255,255,255,0.12); background: #101d1f; border-radius: 14px;
      padding: 12px 8px; text-align: center; cursor: pointer; transition: 0.15s;
    }
    .cls.selected { border-color: #2ee6c5; background: rgba(46, 230, 197, 0.14); transform: translateY(-2px); }
    .cls strong { display: block; font-size: 14px; margin-bottom: 4px; }
    .cls span { font-size: 11px; color: #9eb3b0; }
    .btn {
      width: 100%; padding: 14px; border: 0; border-radius: 14px; font-size: 17px;
      font-weight: 700; cursor: pointer; background: linear-gradient(135deg, #19c9a8, #0f9d8a);
      color: #061312;
    }
    #hud {
      position: absolute; top: 10px; left: 10px; right: 10px; display: none;
      justify-content: space-between; align-items: center; pointer-events: none; z-index: 10;
    }
    .pill {
      background: rgba(10,18,19,0.8); border: 1px solid rgba(255,255,255,0.14);
      padding: 8px 14px; border-radius: 999px; font-weight: 700; font-size: 14px;
    }
    .blue { color: #2ee6c5; }
    .red { color: #ff5c77; }
    #hud-right { display: flex; gap: 8px; align-items: center; pointer-events: auto; }
    .icon-btn {
      background: rgba(10,18,19,0.85); color: #fff; border: 1px solid rgba(255,255,255,0.16);
      border-radius: 999px; padding: 8px 12px; font-weight: 700; cursor: pointer;
    }
    #touch-controls {
      position: absolute; inset: 0; display: none; pointer-events: none; z-index: 12;
    }
    #stick-zone {
      position: absolute; left: 22px; bottom: 22px; width: 132px; height: 132px;
      border-radius: 50%; background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.2);
      pointer-events: auto;
    }
    #stick-knob {
      position: absolute; left: 41px; top: 41px; width: 50px; height: 50px;
      border-radius: 50%; background: rgba(46,230,197,0.75);
    }
    #action-btns {
      position: absolute; right: 20px; bottom: 24px; display: flex; gap: 12px; align-items: flex-end;
      pointer-events: auto;
    }
    .act-btn {
      width: 72px; height: 72px; border-radius: 50%; border: 2px solid rgba(255,255,255,0.25);
      color: #fff; font-weight: 800; font-size: 12px; cursor: pointer;
    }
    #btn-dash { width: 58px; height: 58px; background: rgba(59,130,246,0.75); }
    #btn-super { width: 64px; height: 64px; background: rgba(245,158,11,0.8); }
    #btn-fire { width: 84px; height: 84px; background: rgba(239,68,68,0.85); font-size: 14px; }
    .mvp-box {
      display: flex; align-items: center; gap: 14px; background: rgba(46,230,197,0.12);
      border: 1px solid rgba(46,230,197,0.35); border-radius: 14px; padding: 12px; margin-bottom: 14px;
    }
    table { width: 100%; border-collapse: collapse; font-size: 12px; margin-bottom: 14px; }
    th, td { padding: 7px 5px; text-align: center; border-bottom: 1px solid rgba(255,255,255,0.08); }
    th:first-child, td:first-child { text-align: left; }
    .team-b { border-left: 3px solid #2ee6c5; }
    .team-r { border-left: 3px solid #ff5c77; }
  </style>
</head>
<body>
<div id="app">
  <canvas id="game"></canvas>

  <div id="hud">
    <div class="pill">
      <span class="blue" id="score-blue">0</span> — <span class="red" id="score-red">0</span>
      <span id="timer-txt" style="margin-left:10px;color:#ffd166;">01:30</span>
    </div>
    <div id="hud-right">
      <button class="icon-btn" id="btn-mute">Son: ON</button>
    </div>
  </div>

  <div id="touch-controls">
    <div id="stick-zone"><div id="stick-knob"></div></div>
    <div id="action-btns">
      <button class="act-btn" id="btn-dash">DASH</button>
      <button class="act-btn" id="btn-super">SUPER</button>
      <button class="act-btn" id="btn-fire">TIR</button>
    </div>
  </div>

  <div id="menu-screen" class="screen active">
    <div class="card">
      <h1>JADE RUSH</h1>
      <p class="sub">Arène 3v3 — Récupère 10 gemmes et tiens le compte à rebours</p>
      <div class="row">
        <input id="nick" maxlength="14" placeholder="Ton pseudo" value="Joueur" />
      </div>
      <div class="classes">
        <div class="cls selected" data-cls="scout"><strong>Éclaireur</strong><span>Rapide • Rafale</span></div>
        <div class="cls" data-cls="tank"><strong>Colosse</strong><span>PV hauts • Choc</span></div>
        <div class="cls" data-cls="archer"><strong>Archère</strong><span>Longue portée</span></div>
      </div>
      <button class="btn" id="btn-play">JOUER</button>
    </div>
  </div>

  <div id="end-screen" class="screen">
    <div class="card">
      <h1 id="end-title" style="text-align:center;">VICTOIRE</h1>
      <p class="sub" id="end-sub">L’équipe turquoise gagne en gardant ses gemmes.</p>
      <div class="mvp-box">
        <svg width="64" height="64" viewBox="0 0 64 64">
          <rect width="64" height="64" rx="12" fill="#124e4a"/>
          <circle cx="32" cy="24" r="11" fill="#f4c29a"/>
