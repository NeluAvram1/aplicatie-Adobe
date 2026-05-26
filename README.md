[Opriș Dumitru.html](https://github.com/user-attachments/files/28253137/Opri.Dumitru.html)
<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
  <title>HandballCoach Pro — CSS Făgăraș</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;900&family=Barlow:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --hb-red: #C0392B;
      --hb-red-dark: #922B21;
      --hb-red-light: #F9EBEA;
      --hb-navy: #1A2744;
      --hb-navy-light: #253660;
      --hb-gold: #D4AC0D;
      --hb-green: #1E8449;
      --hb-green-light: #E9F7EF;
      --hb-orange: #D35400;
      --hb-orange-light: #FEF9E7;
      --hb-blue: #1A6EA8;
      --hb-blue-light: #EAF4FD;
      --hb-surface: #ffffff;
      --hb-muted: #f5f5f3;
      --hb-border: rgba(0,0,0,0.1);
      --hb-text: #1a1a1a;
      --hb-text2: #666;
      --ff-display: 'Barlow Condensed', sans-serif;
      --ff-body: 'Barlow', sans-serif;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --hb-surface: #1e1e1e;
        --hb-muted: #2a2a2a;
        --hb-border: rgba(255,255,255,0.1);
        --hb-text: #f0f0f0;
        --hb-text2: #aaa;
        --hb-navy: #243560;
        --hb-navy-light: #2f4480;
        --hb-green-light: #1a3a28;
        --hb-orange-light: #3a2800;
        --hb-blue-light: #1a2e40;
        --hb-red-light: #3a1a1a;
      }
      .hb-metodic { background: #3a2800 !important; color: #d4a96a !important; }
    }

    html, body {
      height: 100%;
      font-family: var(--ff-body);
      background: #e8e8e4;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    #hb-app {
      width: 100%;
      max-width: 480px;
      min-height: 100vh;
      background: var(--hb-muted);
      display: flex;
      flex-direction: column;
      position: relative;
      color: var(--hb-text);
    }

    /* ── HEADER ── */
    .hb-header {
      background: var(--hb-navy);
      color: white;
      padding: 14px 16px 10px;
      display: flex;
      align-items: center;
      gap: 10px;
      flex-shrink: 0;
    }
    .hb-logo {
      width: 38px; height: 38px;
      background: var(--hb-red);
      border-radius: 8px;
      display: flex; align-items: center; justify-content: center;
      font-family: var(--ff-display);
      font-size: 20px; font-weight: 900; color: white;
      flex-shrink: 0;
    }
    .hb-header-text h1 {
      font-family: var(--ff-display);
      font-size: 20px; font-weight: 700; line-height: 1.1;
      letter-spacing: 0.5px;
    }
    .hb-header-text p {
      font-size: 11px; opacity: 0.65; margin-top: 1px;
      letter-spacing: 0.3px;
    }

    /* ── SEARCH ── */
    .hb-search {
      padding: 10px 16px;
      background: var(--hb-surface);
      border-bottom: 0.5px solid var(--hb-border);
      flex-shrink: 0;
    }
    .hb-search-wrap { position: relative; }
    .hb-search-icon {
      position: absolute; left: 10px; top: 50%; transform: translateY(-50%);
      font-size: 15px; color: var(--hb-text2); pointer-events: none;
    }
    .hb-search input {
      width: 100%;
      padding: 8px 12px 8px 34px;
      border: 0.5px solid var(--hb-border);
      border-radius: 20px;
      font-family: var(--ff-body);
      font-size: 14px;
      background: var(--hb-muted);
      color: var(--hb-text);
      outline: none;
    }
    .hb-search input:focus { border-color: var(--hb-navy); }

    /* ── NAV ── */
    .hb-nav {
      display: flex;
      overflow-x: auto;
      padding: 0 8px;
      background: var(--hb-surface);
      border-bottom: 0.5px solid var(--hb-border);
      gap: 2px;
      scrollbar-width: none;
      flex-shrink: 0;
    }
    .hb-nav::-webkit-scrollbar { display: none; }
    .hb-nav-btn {
      flex-shrink: 0;
      padding: 10px 12px;
      border: none; background: none; cursor: pointer;
      font-family: var(--ff-display);
      font-size: 13px; font-weight: 600;
      color: var(--hb-text2);
      border-bottom: 2px solid transparent;
      transition: all 0.15s;
      letter-spacing: 0.3px;
      white-space: nowrap;
    }
    .hb-nav-btn.active { color: var(--hb-red); border-bottom-color: var(--hb-red); }

    /* ── LEVEL FILTER ── */
    .hb-level-filter {
      display: flex; gap: 6px; padding: 10px 16px;
      background: var(--hb-muted);
      border-bottom: 0.5px solid var(--hb-border);
      overflow-x: auto; scrollbar-width: none;
      flex-shrink: 0;
    }
    .hb-level-filter::-webkit-scrollbar { display: none; }
    .hb-chip {
      padding: 4px 12px;
      border-radius: 20px;
      border: 0.5px solid var(--hb-border);
      background: var(--hb-surface);
      font-size: 12px; font-weight: 500;
      cursor: pointer; white-space: nowrap;
      color: var(--hb-text2);
      transition: all 0.15s;
      user-select: none;
    }
    .hb-chip.active { background: var(--hb-navy); color: white; border-color: var(--hb-navy); }

    /* ── SECTION HEADER ── */
    .hb-section-header {
      padding: 12px 16px 6px;
      display: flex; align-items: center; gap: 8px;
      flex-shrink: 0;
    }
    .hb-phase-badge {
      display: inline-flex; align-items: center; gap: 5px;
      background: var(--hb-navy);
      color: white;
      padding: 4px 10px;
      border-radius: 6px;
      font-family: var(--ff-display);
      font-size: 14px; font-weight: 700;
      letter-spacing: 0.5px;
    }
    .hb-count { margin-left: auto; font-size: 12px; color: var(--hb-text2); }

    /* ── CARDS ── */
    .hb-list {
      padding: 0 12px 16px;
      display: flex; flex-direction: column; gap: 10px;
      overflow-y: auto;
    }
    .hb-card {
      background: var(--hb-surface);
      border: 0.5px solid var(--hb-border);
      border-radius: 12px;
      overflow: hidden;
      cursor: pointer;
      transition: border-color 0.15s, transform 0.1s;
    }
    .hb-card:hover { border-color: var(--hb-navy-light); transform: translateY(-1px); }
    .hb-card:active { transform: translateY(0); }
    .hb-card-top { padding: 12px 14px 8px; }
    .hb-card-header { display: flex; align-items: flex-start; gap: 8px; margin-bottom: 6px; }
    .hb-phase-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; margin-top: 5px; }
    .hb-card-title { font-family: var(--ff-display); font-size: 16px; font-weight: 700; line-height: 1.2; flex: 1; }
    .hb-fav-btn {
      background: none; border: none; cursor: pointer;
      font-size: 18px; padding: 0; line-height: 1; flex-shrink: 0;
      color: var(--hb-gold);
    }
    .hb-card-meta { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 6px; }
    .hb-badge {
      padding: 2px 8px; border-radius: 4px;
      font-size: 11px; font-weight: 600; letter-spacing: 0.3px;
    }
    .badge-incepator { background: var(--hb-green-light); color: #145A32; }
    .badge-mediu { background: var(--hb-orange-light); color: #6E2C00; }
    .badge-avansat { background: #F4ECF7; color: #512E5F; }
    .hb-card-desc {
      font-size: 13px; color: var(--hb-text2); line-height: 1.5;
      display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical;
      overflow: hidden;
    }
    .hb-card-bottom {
      border-top: 0.5px solid var(--hb-border);
      padding: 8px 14px;
      display: flex; gap: 14px; align-items: center;
    }
    .hb-stat { display: flex; align-items: center; gap: 4px; font-size: 12px; color: var(--hb-text2); }

    /* ── VIEWS ── */
    #main-view { display: flex; flex-direction: column; flex: 1; overflow: hidden; }
    #detail-view { display: none; flex-direction: column; flex: 1; overflow-y: auto; }
    #detail-view.visible { display: flex; }
    #plan-view { display: none; flex-direction: column; flex: 1; overflow-y: auto; }
    #plan-view.visible { display: flex; }
    #list-view { display: flex; flex-direction: column; flex: 1; overflow: hidden; }
    .hb-list { flex: 1; overflow-y: auto; }

    /* ── DETAIL ── */
    .hb-back-bar {
      display: flex; align-items: center; gap: 8px;
      padding: 10px 16px;
      border-bottom: 0.5px solid var(--hb-border);
      cursor: pointer;
      background: var(--hb-muted);
      flex-shrink: 0;
    }
    .hb-back-bar:hover { opacity: 0.8; }
    .hb-back-label { font-size: 13px; color: var(--hb-text2); }
    .hb-detail-title { padding: 16px 16px 10px; }
    .hb-detail-title h2 {
      font-family: var(--ff-display);
      font-size: 26px; font-weight: 900; line-height: 1.1; letter-spacing: 0.5px;
    }
    .hb-court-wrap { padding: 0 16px 12px; }
    .hb-court-label {
      font-size: 11px; color: var(--hb-text2);
      text-transform: uppercase; letter-spacing: 0.5px;
      margin-bottom: 6px; font-weight: 600;
    }
    .hb-court-svg { width: 100%; border-radius: 8px; overflow: hidden; }
    .hb-section { padding: 10px 16px; border-top: 0.5px solid var(--hb-border); }
    .hb-section h4 {
      font-family: var(--ff-display);
      font-size: 11px; font-weight: 700;
      color: var(--hb-text2);
      text-transform: uppercase; letter-spacing: 0.8px;
      margin-bottom: 8px;
    }
    .hb-section p { font-size: 14px; line-height: 1.6; }
    .hb-obiective-list { list-style: none; display: flex; flex-direction: column; gap: 5px; }
    .hb-obiective-list li {
      font-size: 13px; display: flex; gap: 8px; align-items: flex-start; line-height: 1.5;
    }
    .hb-obiective-list li::before {
      content: '';
      width: 6px; height: 6px; border-radius: 50%;
      background: var(--hb-red); flex-shrink: 0; margin-top: 5px;
    }
    .hb-metodic {
      background: #FDF2E9;
      border-left: 3px solid var(--hb-orange);
      border-radius: 0 8px 8px 0;
      padding: 10px 12px;
      font-size: 13px; line-height: 1.7;
      color: #5D4037;
      font-style: italic;
    }
    .hb-metodic strong {
      font-style: normal; color: var(--hb-orange);
      display: block; margin-bottom: 4px;
      font-size: 10px; text-transform: uppercase; letter-spacing: 0.8px;
    }
    .hb-add-plan-btn {
      margin: 12px 16px;
      width: calc(100% - 32px);
      padding: 13px;
      background: var(--hb-navy);
      color: white;
      border: none;
      border-radius: 10px;
      font-family: var(--ff-display);
      font-size: 16px; font-weight: 700;
      cursor: pointer; letter-spacing: 0.5px;
      transition: background 0.2s;
      flex-shrink: 0;
    }
    .hb-add-plan-btn:hover { background: var(--hb-navy-light); }
    .hb-add-plan-btn.added { background: var(--hb-green); }

    /* ── PLAN ── */
    .hb-plan-header {
      padding: 14px 16px;
      background: var(--hb-navy);
      color: white;
      flex-shrink: 0;
    }
    .hb-plan-header h2 { font-family: var(--ff-display); font-size: 22px; font-weight: 700; }
    .hb-plan-header p { font-size: 12px; opacity: 0.65; margin-top: 3px; }
    .hb-plan-empty { padding: 40px 16px; text-align: center; color: var(--hb-text2); font-size: 14px; line-height: 1.8; }
    .hb-plan-item {
      padding: 10px 14px;
      border-bottom: 0.5px solid var(--hb-border);
      display: flex; align-items: center; gap: 10px;
      background: var(--hb-surface);
    }
    .hb-plan-num {
      width: 26px; height: 26px;
      background: var(--hb-navy); color: white;
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 12px; font-weight: 700;
      flex-shrink: 0;
    }
    .hb-plan-item-info { flex: 1; }
    .hb-plan-item-title { font-size: 14px; font-weight: 600; }
    .hb-plan-item-sub { font-size: 12px; color: var(--hb-text2); margin-top: 2px; }
    .hb-plan-remove {
      background: none; border: none; cursor: pointer;
      color: var(--hb-text2); font-size: 16px; padding: 4px;
    }
    .hb-plan-remove:hover { color: var(--hb-red); }
    .hb-plan-total {
      padding: 12px 16px;
      background: var(--hb-muted);
      font-size: 13px; color: var(--hb-text2);
      border-top: 0.5px solid var(--hb-border);
      flex-shrink: 0;
    }
    .hb-ai-btn {
      margin: 10px 16px 16px;
      width: calc(100% - 32px);
      padding: 13px;
      background: var(--hb-red);
      color: white;
      border: none;
      border-radius: 10px;
      font-family: var(--ff-display);
      font-size: 15px; font-weight: 700;
      cursor: pointer; letter-spacing: 0.5px;
      transition: opacity 0.15s;
      flex-shrink: 0;
    }
    .hb-ai-btn:hover { opacity: 0.88; }

    /* ── BOTTOM NAV ── */
    .hb-bottom-nav {
      display: flex;
      background: var(--hb-surface);
      border-top: 0.5px solid var(--hb-border);
      flex-shrink: 0;
    }
    .hb-bnav-btn {
      flex: 1; display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      padding: 8px 4px 10px;
      border: none; background: none; cursor: pointer;
      color: var(--hb-text2); font-size: 10px;
      font-family: var(--ff-body); gap: 3px;
      transition: color 0.15s;
    }
    .hb-bnav-btn svg { width: 20px; height: 20px; }
    .hb-bnav-btn.active { color: var(--hb-red); }

    /* ── TOAST ── */
    .hb-toast {
      position: fixed; bottom: 80px; left: 50%; transform: translateX(-50%);
      background: var(--hb-navy); color: white;
      padding: 8px 18px; border-radius: 20px;
      font-size: 13px; opacity: 0;
      transition: opacity 0.3s; pointer-events: none;
      white-space: nowrap; z-index: 1000;
    }
    .hb-toast.show { opacity: 1; }

    /* ── EMPTY STATE ── */
    .hb-empty {
      padding: 40px 20px; text-align: center;
      color: var(--hb-text2); font-size: 14px; line-height: 1.8;
    }
  </style>
</head>
<body>
<div id="hb-app">

  <div class="hb-header">
    <div class="hb-logo">H</div>
    <div class="hb-header-text">
      <h1>HandballCoach Pro</h1>
      <p>Metodologia Opriș Dumitru — CSS Făgăraș</p>
    </div>
  </div>

  <!-- MAIN VIEW -->
  <div id="main-view">
    <div class="hb-search">
      <div class="hb-search-wrap">
        <span class="hb-search-icon">⌕</span>
        <input type="text" id="search-input" placeholder="Caută exercițiu...">
      </div>
    </div>

    <nav class="hb-nav">
      <button class="hb-nav-btn active" data-phase="toate">Toate</button>
      <button class="hb-nav-btn" data-phase="atac-pozitional">Atac Pozițional</button>
      <button class="hb-nav-btn" data-phase="contraatac">Contraatac</button>
      <button class="hb-nav-btn" data-phase="repliere">Repliere</button>
      <button class="hb-nav-btn" data-phase="aparare-60">Apărare 6-0</button>
      <button class="hb-nav-btn" data-phase="aparare-51">Apărare 5-1</button>
      <button class="hb-nav-btn" data-phase="situatii-speciale">Situații Speciale</button>
    </nav>

    <div class="hb-level-filter">
      <div class="hb-chip active" data-level="toate">Toate nivelele</div>
      <div class="hb-chip" data-level="incepator">Începător</div>
      <div class="hb-chip" data-level="mediu">Mediu</div>
      <div class="hb-chip" data-level="avansat">Avansat</div>
    </div>

    <div id="list-view">
      <div class="hb-section-header">
        <div class="hb-phase-badge" id="phase-title-badge">Toate fazele</div>
        <span class="hb-count" id="count-label"></span>
      </div>
      <div class="hb-list" id="ex-list"></div>
    </div>
  </div>

  <!-- DETAIL VIEW -->
  <div id="detail-view">
    <div class="hb-back-bar" id="back-btn">
      <span style="font-size:18px">←</span>
      <span class="hb-back-label">Înapoi la exerciții</span>
    </div>
    <div id="detail-content" style="flex:1;overflow-y:auto;"></div>
    <button class="hb-add-plan-btn" id="add-plan-btn">+ Adaugă la plan de antrenament</button>
  </div>

  <!-- PLAN VIEW -->
  <div id="plan-view">
    <div class="hb-plan-header">
      <h2>Plan de antrenament</h2>
      <p id="plan-date"></p>
    </div>
    <div id="plan-list" style="flex:1;overflow-y:auto;"></div>
    <div class="hb-plan-total" id="plan-total"></div>
    <button class="hb-ai-btn" id="ai-gen-btn">✦ Sugerează un exercițiu nou</button>
  </div>

  <!-- BOTTOM NAV -->
  <nav class="hb-bottom-nav">
    <button class="hb-bnav-btn active" id="bnav-exercitii">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/>
        <rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/>
      </svg>
      Exerciții
    </button>
    <button class="hb-bnav-btn" id="bnav-favorite">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>
      </svg>
      Favorite
    </button>
    <button class="hb-bnav-btn" id="bnav-plan">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 01-2 2H5a2 2 0 01-2-2V5a2 2 0 012-2h11"/>
      </svg>
      Plan
    </button>
  </nav>

  <div class="hb-toast" id="toast"></div>
</div>

<script>
const PHASES = {
  'atac-pozitional': { label: 'Atac Pozițional', color: '#C0392B' },
  'contraatac':      { label: 'Contraatac',       color: '#1A6EA8' },
  'repliere':        { label: 'Repliere',          color: '#D35400' },
  'aparare-60':      { label: 'Apărare 6-0',       color: '#1E8449' },
  'aparare-51':      { label: 'Apărare 5-1',       color: '#7D3C98' },
  'situatii-speciale':{ label: 'Situații Speciale', color: '#D4AC0D' }
};

const EXERCISES = [
  {
    id: 1,
    title: 'Pasarea în triunghi 3-2-1',
    phase: 'atac-pozitional',
    level: 'incepator',
    jucatori: 6,
    durata: '12 min',
    desc: 'Trei jucători în triunghi pasează consecutiv, cu schimb de poziție după fiecare pasă. Pivotul primește mingea în ax, se întoarce și finalizează.',
    obiective: ['Fluidizarea circulației mingii','Ocuparea permanentă a axului','Timing-ul intrării pivotului','Coordonarea atacanților extremă-inter-pivot'],
    metodic: 'Opriș insistă că "mingea trebuie să alerge mai repede decât jucătorul." Pauza în dribling este interzisă. Se execută mai întâi fără apărare, apoi cu un apărător pasiv pe ax.',
    diagram: 'atac1'
  },
  {
    id: 2,
    title: 'Circulație 2+1 cu finalizare',
    phase: 'atac-pozitional',
    level: 'mediu',
    jucatori: 7,
    durata: '15 min',
    desc: 'Doi inter pasează prin extremă cu schimb de poziție. Pivotul se mișcă pe linia 6 metri căutând spațiu liber. Finalizarea se face după blocaj pivot-inter.',
    obiective: ['Blocajul cu pivot','Penetrarea inter după blocat','Crearea de supranumeric local','Citirea apărării 6-0'],
    metodic: '"Pivotul nu stă în același loc mai mult de 2 secunde!" — regulă de bază la CSS Făgăraș. Exercițiu folosit obligatoriu la fiecare antrenament cu juniorii D.',
    diagram: 'atac2'
  },
  {
    id: 3,
    title: 'Atacul în doi — inter-extremă',
    phase: 'atac-pozitional',
    level: 'mediu',
    jucatori: 5,
    durata: '14 min',
    desc: 'Interul dă mingea extremei și se mișcă pentru a primi în angajare. Extrema pasează înapoi inter-ului care a intrat în spațiu liber creat de schimbul de poziție.',
    obiective: ['Combinația inter-extremă','Schimbul de poziție','Crearea de spațiu','Timing-ul angajării'],
    metodic: '"Extrema nu ține mingea niciodată mai mult de 1 secundă fără opțiune de pasă!" Exercițiu de bază din metodologia Opriș, adaptat pentru juniorii C.',
    diagram: 'atac3'
  },
  {
    id: 4,
    title: 'Contraatac rapid 2 contra 1',
    phase: 'contraatac',
    level: 'incepator',
    jucatori: 5,
    durata: '10 min',
    desc: 'Portarul repornește rapid mingea la extrema cea mai avansată. Doi atacanți pornesc în superioritate numerică contra unui singur apărător repliat.',
    obiective: ['Viteza de tranziție','Pasarea lungă a portarului','Comunicarea dintre atacanți','Finalizarea 2 vs 1'],
    metodic: 'Portarul trebuie să plece cu mingea în 3 secunde. "Prima fază a contraatacului e câștigată sau pierdută în primele 3 secunde" — Opriș Dumitru. Repetați de minim 20 ori per antrenament.',
    diagram: 'contra1'
  },
  {
    id: 5,
    title: 'Contraatac faza II — 3 contra 2',
    phase: 'contraatac',
    level: 'mediu',
    jucatori: 8,
    durata: '15 min',
    desc: 'Extrem primește de la portar, pasează intersului aflat în alergare. Trei atacanți finalizează contra doi apărători. Variante: finalizare extremă sau șut inter.',
    obiective: ['Pasarea în alergare fără a opri','Supranumeric 3 vs 2','Decizia corectă în faza a doua','Viteza de execuție'],
    metodic: 'Atenție la pasarea în unghi ascuțit — eroare frecventă la juniori. "Nu arunca mingea unde ești tu, arunc-o unde va fi colegul tău."',
    diagram: 'contra2'
  },
  {
    id: 6,
    title: 'Portarul — repornire joc rapid',
    phase: 'contraatac',
    level: 'incepator',
    jucatori: 4,
    durata: '10 min',
    desc: 'Portarul prinde mingea și repornește imediat lung la jucătorul cel mai avansat sau lateral la extremele libere. Exercițiu de decizie rapidă.',
    obiective: ['Decizia rapidă a portarului','Pasarea lungă precisă','Declanșarea contraatacului','Comunicarea portar-câmp'],
    metodic: '"Portarul care stă cu mingea în mână mai mult de 3 secunde ucide contraatacul." La Făgăraș portarii se antrenează zilnic separat pe această secvență.',
    diagram: 'portar1'
  },
  {
    id: 7,
    title: 'Repliere organizată 6 jucători',
    phase: 'repliere',
    level: 'mediu',
    jucatori: 12,
    durata: '12 min',
    desc: 'La pierderea mingii, toată echipa se replică în zonele prestabilite. Jucătorul 1 acoperă axul, interele vin pe liniile 2-3, extremele revin pe lateral.',
    obiective: ['Disciplina tactică în repliere','Viteza de revenire','Acoperirea axului central','Comunicare și organizare rapidă'],
    metodic: '"Primul jucător care ajunge în zona proprie trebuie să protejeze poarta, nu să alerge haotic." La Făgăraș se lucrează repliera zilnic, separat de apărare.',
    diagram: 'repliere1'
  },
  {
    id: 8,
    title: 'Sistematizarea apărării 6-0',
    phase: 'aparare-60',
    level: 'incepator',
    jucatori: 8,
    durata: '15 min',
    desc: 'Cei 6 apărători se deplasează lateral în bloc, păstrând distanțele de 1-1.5m. Exercițiu de glisare fără minge, apoi cu minge simulând circulația adversă.',
    obiective: ['Alinierea corectă a blocului','Glisarea laterală sincronizată','Comunicarea în lanț','Marcajul pivot-ului advers'],
    metodic: '"Apărarea 6-0 este un organism viu. Dacă un jucător greșește poziția, toți suferă." Se execută 15 minute zilnic la juniorii B și A ai CSS Făgăraș.',
    diagram: 'aparare60'
  },
  {
    id: 9,
    title: 'Apărarea 5-1 cu jucătorul avansat',
    phase: 'aparare-51',
    level: 'avansat',
    jucatori: 8,
    durata: '18 min',
    desc: 'Jucătorul avansat presează intermediarul cu mingea. Cei 5 rămași se compactează. La penetrare, se face alunecare și recuperare rapidă în formație.',
    obiective: ['Presarea jucătorului cu minge','Compactarea blocului de 5','Alunecarea la penetrare','Recuperarea formației'],
    metodic: '"Jucătorul avansat nu urmărește — el canalizează!" Greșeala clasică e că jucătorul avansat se duce după minge în loc să blocheze culoarele.',
    diagram: 'aparare51'
  },
  {
    id: 10,
    title: 'Superioritate numerică 7 vs 6',
    phase: 'situatii-speciale',
    level: 'avansat',
    jucatori: 13,
    durata: '20 min',
    desc: 'Echipa în superioritate practică sistemul 3-3 cu rotație rapidă. Jucătorul în plus creează supranumeric local prin circulație diagonală.',
    obiective: ['Exploatarea superiorității','Rotația 3-3','Circulația diagonală','Finalizarea calitativă'],
    metodic: '"Superioritatea nu se joacă cu frică. Trebuie să creezi 2 vs 1 local în cel mult 4 pase." Variantă: cu apărare activă după 5 secunde.',
    diagram: 'superior'
  },
  {
    id: 11,
    title: 'Inferioritate — apărare 5 vs 6',
    phase: 'situatii-speciale',
    level: 'avansat',
    jucatori: 11,
    durata: '20 min',
    desc: 'Apărarea în inferioritate cu sistem 5-0 compact. Presare organizată, evitarea penetrărilor pe ax. Portarul participă activ la comunicare.',
    obiective: ['Compactarea apărării în inferioritate','Evitarea golurilor ușoare','Comunicarea portar-apărători','Ieșirea rapidă din inferioritate'],
    metodic: '"În inferioritate, fiecare atingere a mingii de portarul advers trebuie să coste echipa adversă timp." Opriș lucrează mult timp pe recuperarea disciplinei mentale în inferioritate.',
    diagram: 'inferior'
  }
];

// ── STATE ──
let currentPhase = 'toate';
let currentLevel = 'toate';
let currentSearch = '';
let currentDetail = null;
let favorites = new Set(JSON.parse(localStorage.getItem('hb_fav') || '[]'));
let planExercises = JSON.parse(localStorage.getItem('hb_plan') || '[]');
let currentTab = 'exercitii';

function saveFav() { localStorage.setItem('hb_fav', JSON.stringify([...favorites])); }
function savePlan() { localStorage.setItem('hb_plan', JSON.stringify(planExercises)); }

// ── HELPERS ──
function getPhaseColor(p) { return PHASES[p] ? PHASES[p].color : '#888'; }
function getPhaseLabel(p) { return PHASES[p] ? PHASES[p].label : 'Toate'; }
function getLevelClass(l) { return l === 'incepator' ? 'badge-incepator' : l === 'mediu' ? 'badge-mediu' : 'badge-avansat'; }
function getLevelLabel(l) { return l === 'incepator' ? 'Începător' : l === 'mediu' ? 'Mediu' : 'Avansat'; }

function filteredExercises() {
  return EXERCISES.filter(ex => {
    const matchPhase = currentPhase === 'toate' || ex.phase === currentPhase;
    const matchLevel = currentLevel === 'toate' || ex.level === currentLevel;
    const matchSearch = !currentSearch ||
      ex.title.toLowerCase().includes(currentSearch.toLowerCase()) ||
      ex.desc.toLowerCase().includes(currentSearch.toLowerCase());
    const matchFav = currentTab !== 'favorite' || favorites.has(ex.id);
    return matchPhase && matchLevel && matchSearch && matchFav;
  });
}

// ── COURT DIAGRAMS ──
function renderCourtDiagram(type) {
  const W = 280, H = 160;
  const base = `<svg viewBox="0 0 ${W} ${H}" xmlns="http://www.w3.org/2000/svg" class="hb-court-svg">
    <rect width="${W}" height="${H}" fill="#2d6a2d"/>
    <rect x="10" y="10" width="260" height="140" fill="none" stroke="white" stroke-width="1" opacity="0.5"/>
    <rect x="10" y="55" width="42" height="50" fill="none" stroke="white" stroke-width="0.8" opacity="0.4"/>
    <path d="M52 55 Q95 55 95 80 Q95 105 52 105" fill="none" stroke="white" stroke-width="0.8" opacity="0.4"/>
    <rect x="228" y="55" width="42" height="50" fill="none" stroke="white" stroke-width="0.8" opacity="0.4"/>
    <path d="M228 55 Q185 55 185 80 Q185 105 228 105" fill="none" stroke="white" stroke-width="0.8" opacity="0.4"/>
    <line x1="140" y1="10" x2="140" y2="150" stroke="white" stroke-width="0.5" opacity="0.25" stroke-dasharray="4,4"/>
    <defs>
      <marker id="arr" markerWidth="5" markerHeight="5" refX="3.5" refY="2.5" orient="auto">
        <path d="M0,0 L5,2.5 L0,5 Z" fill="#FFD700"/>
      </marker>
    </defs>`;

  const diagrams = {
    atac1: base + `
      <circle cx="82" cy="62" r="8" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <text x="82" y="65" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">PIV</text>
      <circle cx="118" cy="48" r="8" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <text x="118" y="51" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">IL</text>
      <circle cx="155" cy="80" r="8" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <text x="155" y="83" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">C</text>
      <circle cx="118" cy="112" r="8" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <text x="118" y="115" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">IR</text>
      <path d="M118 56 L148 74" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
      <path d="M155 88 L120 106" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
      <path d="M118 104 L84 70" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    atac2: base + `
      <circle cx="76" cy="80" r="8" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <text x="76" y="83" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">PIV</text>
      <circle cx="112" cy="54" r="8" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <text x="112" y="57" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">IL</text>
      <circle cx="112" cy="106" r="8" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <text x="112" y="109" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">IR</text>
      <circle cx="148" cy="48" r="8" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <text x="148" y="51" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">EL</text>
      <circle cx="148" cy="112" r="8" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <text x="148" y="115" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">ER</text>
      <path d="M112 62 L80 76" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
      <path d="M112 98 L140 56" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    atac3: base + `
      <circle cx="100" cy="58" r="8" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <text x="100" y="61" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">INT</text>
      <circle cx="140" cy="80" r="8" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <text x="140" y="83" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">EXT</text>
      <path d="M108 62 L133 77" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
      <path d="M132 80 Q115 60 104 66" stroke="#FFD700" stroke-width="1.5" fill="none" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    contra1: base + `
      <circle cx="30" cy="80" r="9" fill="#555" stroke="white" stroke-width="1.5"/>
      <text x="30" y="83" text-anchor="middle" font-size="6" fill="white" font-weight="700" font-family="sans-serif">GK</text>
      <circle cx="96" cy="58" r="8" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <text x="96" y="61" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">A1</text>
      <circle cx="96" cy="102" r="8" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <text x="96" y="105" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">A2</text>
      <circle cx="172" cy="80" r="8" fill="#555" stroke="white" stroke-width="1.5" stroke-dasharray="2,2"/>
      <text x="172" y="83" text-anchor="middle" font-size="6" fill="white" font-family="sans-serif">Ap</text>
      <path d="M38 76 L88 60" stroke="#FFD700" stroke-width="2" marker-end="url(#arr)"/>
      <path d="M96 66 L96 94" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
      <path d="M96 102 Q130 90 166 82" stroke="#FFD700" stroke-width="1.5" fill="none" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    contra2: base + `
      <circle cx="28" cy="80" r="9" fill="#555" stroke="white" stroke-width="1.5"/>
      <text x="28" y="83" text-anchor="middle" font-size="6" fill="white" font-weight="700" font-family="sans-serif">GK</text>
      <circle cx="80" cy="55" r="8" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <text x="80" y="58" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">E</text>
      <circle cx="116" cy="70" r="8" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <text x="116" y="73" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">I1</text>
      <circle cx="116" cy="100" r="8" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <text x="116" y="103" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">I2</text>
      <circle cx="168" cy="60" r="8" fill="#555" stroke="white" stroke-width="1.5" stroke-dasharray="2,2"/>
      <circle cx="168" cy="100" r="8" fill="#555" stroke="white" stroke-width="1.5" stroke-dasharray="2,2"/>
      <path d="M36 76 L74 57" stroke="#FFD700" stroke-width="1.5" marker-end="url(#arr)"/>
      <path d="M80 63 L110 68" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
      <path d="M116 78 L116 92" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    portar1: base + `
      <circle cx="28" cy="80" r="9" fill="#D35400" stroke="white" stroke-width="2"/>
      <text x="28" y="83" text-anchor="middle" font-size="6" fill="white" font-weight="700" font-family="sans-serif">GK</text>
      <circle cx="120" cy="50" r="8" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <text x="120" y="53" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">E</text>
      <circle cx="120" cy="110" r="8" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <text x="120" y="113" text-anchor="middle" font-size="7" fill="white" font-weight="700" font-family="sans-serif">I</text>
      <path d="M36 75 L113 52" stroke="#FFD700" stroke-width="2" marker-end="url(#arr)"/>
      <path d="M36 84 Q70 100 113 108" stroke="#FFD700" stroke-width="1.5" fill="none" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    repliere1: base + `
      <circle cx="200" cy="50" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <circle cx="80" cy="90" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="100" cy="88" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="120" cy="87" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="140" cy="87" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="160" cy="88" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="180" cy="90" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <path d="M200 56 Q185 72 182 83" stroke="#FFD700" stroke-width="1.5" fill="none" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    aparare60: base + `
      <circle cx="62" cy="92" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="82" cy="92" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="102" cy="92" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="122" cy="92" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="142" cy="92" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <circle cx="162" cy="92" r="7" fill="#1E8449" stroke="white" stroke-width="1.5"/>
      <line x1="58" y1="92" x2="168" y2="92" stroke="#1E8449" stroke-width="0.8" opacity="0.5"/>
      <circle cx="80" cy="56" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <circle cx="112" cy="50" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <circle cx="144" cy="56" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <path d="M70 92 L80 92" stroke="white" stroke-width="3" opacity="0.5" marker-end="url(#arr)"/>
    </svg>`,
    aparare51: base + `
      <circle cx="70" cy="95" r="7" fill="#7D3C98" stroke="white" stroke-width="1.5"/>
      <circle cx="90" cy="95" r="7" fill="#7D3C98" stroke="white" stroke-width="1.5"/>
      <circle cx="110" cy="95" r="7" fill="#7D3C98" stroke="white" stroke-width="1.5"/>
      <circle cx="130" cy="95" r="7" fill="#7D3C98" stroke="white" stroke-width="1.5"/>
      <circle cx="150" cy="95" r="7" fill="#7D3C98" stroke="white" stroke-width="1.5"/>
      <circle cx="110" cy="65" r="8" fill="#C0392B" stroke="white" stroke-width="2"/>
      <text x="110" y="68" text-anchor="middle" font-size="6" fill="white" font-weight="700" font-family="sans-serif">ADV</text>
      <circle cx="140" cy="48" r="7" fill="#7D3C98" stroke="white" stroke-width="2"/>
      <text x="140" y="51" text-anchor="middle" font-size="6" fill="white" font-weight="700" font-family="sans-serif">1</text>
      <path d="M140 56 L116 62" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    superior: base + `
      <circle cx="72" cy="58" r="7" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <circle cx="105" cy="48" r="7" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <circle cx="138" cy="48" r="7" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <circle cx="172" cy="58" r="7" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <circle cx="75" cy="80" r="7" fill="#D4AC0D" stroke="white" stroke-width="2"/>
      <circle cx="115" cy="75" r="7" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <circle cx="155" cy="75" r="7" fill="#C0392B" stroke="white" stroke-width="1.5"/>
      <circle cx="80" cy="97" r="7" fill="#555" stroke="white" stroke-width="1.5" stroke-dasharray="2,2"/>
      <circle cx="120" cy="97" r="7" fill="#555" stroke="white" stroke-width="1.5" stroke-dasharray="2,2"/>
      <circle cx="160" cy="97" r="7" fill="#555" stroke="white" stroke-width="1.5" stroke-dasharray="2,2"/>
      <path d="M75 88 L80 90" stroke="#FFD700" stroke-width="1.5" stroke-dasharray="3,2" marker-end="url(#arr)"/>
    </svg>`,
    inferior: base + `
      <circle cx="78" cy="95" r="7" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <circle cx="100" cy="95" r="7" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <circle cx="122" cy="95" r="7" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <circle cx="144" cy="95" r="7" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <circle cx="166" cy="95" r="7" fill="#1A6EA8" stroke="white" stroke-width="1.5"/>
      <circle cx="80" cy="56" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <circle cx="110" cy="48" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <circle cx="140" cy="48" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <circle cx="170" cy="56" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <circle cx="200" cy="64" r="7" fill="#C0392B" stroke="white" stroke-width="1.5" opacity="0.7"/>
      <circle cx="35" cy="80" r="9" fill="#555" stroke="white" stroke-width="1.5"/>
      <text x="35" y="83" text-anchor="middle" font-size="6" fill="white" font-weight="700" font-family="sans-serif">GK</text>
    </svg>`
  };
  return diagrams[type] || base + `
    <text x="140" y="84" text-anchor="middle" font-size="10" fill="white" opacity="0.5" font-family="sans-serif">Teren handbal</text>
  </svg>`;
}

// ── RENDER CARD ──
function renderCard(ex) {
  const isFav = favorites.has(ex.id);
  const color = getPhaseColor(ex.phase);
  return `<div class="hb-card" data-id="${ex.id}">
    <div class="hb-card-top">
      <div class="hb-card-header">
        <div class="hb-phase-dot" style="background:${color}"></div>
        <div class="hb-card-title">${ex.title}</div>
        <button class="hb-fav-btn" data-fav="${ex.id}" title="Favorit">${isFav ? '★' : '☆'}</button>
      </div>
      <div class="hb-card-meta">
        <span class="hb-badge ${getLevelClass(ex.level)}">${getLevelLabel(ex.level)}</span>
        <span class="hb-badge" style="background:var(--hb-muted);color:var(--hb-text2)">${getPhaseLabel(ex.phase)}</span>
      </div>
      <div class="hb-card-desc">${ex.desc}</div>
    </div>
    <div class="hb-card-bottom">
      <div class="hb-stat"><span>👥</span><span>${ex.jucatori} jucători</span></div>
      <div class="hb-stat"><span>⏱</span><span>${ex.durata}</span></div>
    </div>
  </div>`;
}

// ── RENDER DETAIL ──
function renderDetail(ex) {
  const inPlan = planExercises.find(p => p.id === ex.id);
  const addBtn = document.getElementById('add-plan-btn');
  if (addBtn) {
    addBtn.textContent = inPlan ? '✓ Adăugat în plan' : '+ Adaugă la plan de antrenament';
    addBtn.className = 'hb-add-plan-btn' + (inPlan ? ' added' : '');
    addBtn.dataset.eid = ex.id;
  }
  return `
    <div class="hb-detail-title">
      <div style="display:flex;align-items:center;gap:8px;margin-bottom:6px">
        <div style="width:10px;height:10px;border-radius:50%;background:${getPhaseColor(ex.phase)};flex-shrink:0"></div>
        <span style="font-size:11px;color:var(--hb-text2);font-weight:600;text-transform:uppercase;letter-spacing:0.8px">${getPhaseLabel(ex.phase)}</span>
      </div>
      <h2>${ex.title}</h2>
      <div class="hb-card-meta" style="margin-top:10px">
        <span class="hb-badge ${getLevelClass(ex.level)}">${getLevelLabel(ex.level)}</span>
        <span class="hb-badge" style="background:var(--hb-muted);color:var(--hb-text2)">👥 ${ex.jucatori} jucători</span>
        <span class="hb-badge" style="background:var(--hb-muted);color:var(--hb-text2)">⏱ ${ex.durata}</span>
      </div>
    </div>
    <div class="hb-court-wrap">
      <div class="hb-court-label">Diagramă teren</div>
      ${renderCourtDiagram(ex.diagram)}
    </div>
    <div class="hb-section">
      <h4>Descriere</h4>
      <p>${ex.desc}</p>
    </div>
    <div class="hb-section">
      <h4>Obiective tactice &amp; tehnice</h4>
      <ul class="hb-obiective-list">
        ${ex.obiective.map(o => `<li>${o}</li>`).join('')}
      </ul>
    </div>
    <div class="hb-section">
      <h4>Indicații metodice</h4>
      <div class="hb-metodic">
        <strong>Opriș Dumitru — CSS Făgăraș</strong>
        ${ex.metodic}
      </div>
    </div>
    <div style="height:8px"></div>`;
}

// ── RENDER LIST ──
function renderList() {
  const list = filteredExercises();
  const container = document.getElementById('ex-list');
  const badge = document.getElementById('phase-title-badge');
  const countLabel = document.getElementById('count-label');

  if (currentTab === 'favorite') {
    badge.textContent = 'Exerciții favorite';
    badge.style.background = '#D4AC0D';
  } else if (currentPhase === 'toate') {
    badge.textContent = 'Toate fazele';
    badge.style.background = 'var(--hb-navy)';
  } else {
    badge.textContent = getPhaseLabel(currentPhase);
    badge.style.background = getPhaseColor(currentPhase);
  }
  countLabel.textContent = `${list.length} exerciții`;
  container.innerHTML = list.length
    ? list.map(renderCard).join('')
    : `<div class="hb-empty">${currentTab === 'favorite' ? '☆ Niciun exercițiu marcat ca favorit.<br>Apasă ☆ pe un exercițiu.' : 'Niciun exercițiu corespunzător filtrelor selectate.'}</div>`;
}

// ── RENDER PLAN ──
function renderPlan() {
  const list = document.getElementById('plan-list');
  const total = document.getElementById('plan-total');
  const today = new Date().toLocaleDateString('ro-RO', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });
  document.getElementById('plan-date').textContent = today;
  if (planExercises.length === 0) {
    list.innerHTML = `<div class="hb-plan-empty">📋 Planul de antrenament este gol.<br><br>Deschide un exercițiu și apasă<br>"+ Adaugă la plan de antrenament".</div>`;
    total.textContent = '';
    return;
  }
  let totalMin = 0;
  list.innerHTML = planExercises.map((ex, i) => {
    totalMin += parseInt(ex.durata) || 0;
    return `<div class="hb-plan-item">
      <div class="hb-plan-num">${i + 1}</div>
      <div class="hb-plan-item-info">
        <div class="hb-plan-item-title">${ex.title}</div>
        <div class="hb-plan-item-sub">${getPhaseLabel(ex.phase)} · ${ex.durata} · ${ex.jucatori} jucători</div>
      </div>
      <button class="hb-plan-remove" data-pid="${ex.id}" title="Elimină">✕</button>
    </div>`;
  }).join('');
  total.textContent = `Total: ${planExercises.length} exerciții · ${totalMin} minute`;
}

// ── TOAST ──
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2000);
}

// ── TABS ──
function showTab(tab) {
  currentTab = tab;
  document.getElementById('detail-view').classList.remove('visible');
  document.getElementById('detail-view').style.display = 'none';
  const mainView = document.getElementById('main-view');
  const planView = document.getElementById('plan-view');
  document.querySelectorAll('.hb-bnav-btn').forEach(b => b.classList.remove('active'));
  if (tab === 'plan') {
    mainView.style.display = 'none';
    planView.classList.add('visible');
    document.getElementById('bnav-plan').classList.add('active');
    renderPlan();
  } else {
    mainView.style.display = 'flex';
    planView.classList.remove('visible');
    document.getElementById(tab === 'favorite' ? 'bnav-favorite' : 'bnav-exercitii').classList.add('active');
    renderList();
  }
}

function showDetail(id) {
  const ex = EXERCISES.find(e => e.id === id);
  if (!ex) return;
  currentDetail = ex;
  document.getElementById('main-view').style.display = 'none';
  document.getElementById('plan-view').classList.remove('visible');
  const dv = document.getElementById('detail-view');
  dv.style.display = 'flex';
  dv.classList.add('visible');
  document.getElementById('detail-content').innerHTML = renderDetail(ex);
  dv.scrollTop = 0;
}

function hideDetail() {
  document.getElementById('detail-view').classList.remove('visible');
  document.getElementById('detail-view').style.display = 'none';
  document.getElementById('main-view').style.display = 'flex';
  renderList();
}

// ── EVENTS ──
document.addEventListener('click', function(e) {
  const favBtn = e.target.closest('.hb-fav-btn');
  const planRemove = e.target.closest('.hb-plan-remove');
  const card = e.target.closest('.hb-card');
  const navBtn = e.target.closest('.hb-nav-btn');
  const chip = e.target.closest('.hb-chip');
  const bnav = e.target.closest('.hb-bnav-btn');

  if (favBtn) {
    e.stopPropagation();
    const id = parseInt(favBtn.dataset.fav);
    if (favorites.has(id)) { favorites.delete(id); showToast('Eliminat din favorite'); }
    else { favorites.add(id); showToast('⭐ Adăugat la favorite'); }
    saveFav(); renderList(); return;
  }
  if (planRemove) {
    const pid = parseInt(planRemove.dataset.pid);
    planExercises = planExercises.filter(p => p.id !== pid);
    savePlan(); renderPlan(); return;
  }
  if (card) { showDetail(parseInt(card.dataset.id)); return; }
  if (navBtn) {
    document.querySelectorAll('.hb-nav-btn').forEach(b => b.classList.remove('active'));
    navBtn.classList.add('active');
    currentPhase = navBtn.dataset.phase;
    renderList(); return;
  }
  if (chip) {
    document.querySelectorAll('.hb-chip').forEach(c => c.classList.remove('active'));
    chip.classList.add('active');
    currentLevel = chip.dataset.level;
    renderList(); return;
  }
  if (bnav) {
    const id = bnav.id;
    if (id === 'bnav-exercitii') showTab('exercitii');
    if (id === 'bnav-favorite') showTab('favorite');
    if (id === 'bnav-plan') showTab('plan');
    return;
  }
});

document.getElementById('back-btn').addEventListener('click', hideDetail);

document.getElementById('search-input').addEventListener('input', function() {
  currentSearch = this.value;
  renderList();
});

document.getElementById('add-plan-btn').addEventListener('click', function() {
  if (!currentDetail) return;
  if (!planExercises.find(p => p.id === currentDetail.id)) {
    planExercises.push(currentDetail);
    savePlan();
    this.textContent = '✓ Adăugat în plan';
    this.classList.add('added');
    showToast('✓ Adăugat în planul de antrenament!');
  } else {
    showToast('Exercițiul este deja în plan.');
  }
});

document.getElementById('ai-gen-btn').addEventListener('click', function() {
  const phases = planExercises.length > 0
    ? [...new Set(planExercises.map(p => getPhaseLabel(p.phase)))].join(', ')
    : 'atac pozițional';
  alert('Funcție AI: Generează un exercițiu nou pentru fazele: ' + phases + '.\n\nÎn versiunea completă, aceasta apelează API-ul Anthropic pentru a genera un exercițiu personalizat în stilul metodologiei Opriș Dumitru.');
});

// ── INIT ──
document.getElementById('main-view').style.display = 'flex';
renderList();
</script>
</body>
</html>
