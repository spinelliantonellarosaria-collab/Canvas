---
marp: true
theme: default
size: 16:9
paginate: true
header: "Tecnologia · Classe 2ª media"
footer: "Dal 3D al 2D — Le proiezioni ortogonali"
style: |
  :root {
    --bg: #f8fafc;
    --ink: #0f172a;
    --muted: #475569;
    --pv: #1d4ed8;
    --pv-bg: #dbeafe;
    --pv-bd: #2563eb;
    --po: #047857;
    --po-bg: #d1fae5;
    --po-bd: #059669;
    --pl: #c2410c;
    --pl-bg: #ffedd5;
    --pl-bd: #ea580c;
    --lt: #be123c;
    --line: #cbd5e1;
  }

  section {
    background: var(--bg);
    color: var(--ink);
    font-family: 'Segoe UI', 'Inter', system-ui, -apple-system, sans-serif;
    padding: 48px 56px 46px 56px;
    font-size: 23px;
    line-height: 1.38;
    justify-content: flex-start;
  }

  section::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 7px;
    background: linear-gradient(90deg, var(--pv) 0%, var(--pv) 33.3%, var(--po) 33.3%, var(--po) 66.6%, var(--pl) 66.6%, var(--pl) 100%);
  }

  header {
    font-size: 14px;
    color: #64748b;
    top: 18px;
    left: 56px;
  }

  footer {
    font-size: 14px;
    color: #64748b;
    bottom: 14px;
    left: 56px;
  }

  section::after {
    font-size: 14px;
    color: #64748b;
    bottom: 14px;
    right: 40px;
  }

  h1 {
    font-size: 40px;
    font-weight: 800;
    color: var(--ink);
    margin: 0 0 18px 0;
    line-height: 1.15;
    letter-spacing: -0.02em;
  }

  h2 {
    font-size: 26px;
    font-weight: 700;
    margin: 0 0 10px 0;
    color: var(--ink);
  }

  p {
    margin: 0 0 12px 0;
  }

  ul {
    margin: 6px 0 0 0;
    padding-left: 24px;
  }

  li {
    margin-bottom: 9px;
  }

  section.lead {
    background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 60%, #0f4c5c 100%);
    color: #ffffff;
    justify-content: center;
    padding: 60px 68px;
  }

  section.lead::before {
    height: 8px;
  }

  section.lead h1 {
    color: #ffffff;
    font-size: 56px;
    margin-bottom: 16px;
  }

  section.lead header,
  section.lead footer,
  section.lead::after {
    color: rgba(255, 255, 255, 0.55);
  }

  section.closing {
    background: linear-gradient(135deg, #0f172a 0%, #1e293b 55%, #065f46 100%);
    color: #ffffff;
    justify-content: center;
    padding: 54px 64px;
  }

  section.closing h1 {
    color: #ffffff;
    font-size: 46px;
  }

  section.closing header,
  section.closing footer,
  section.closing::after {
    color: rgba(255, 255, 255, 0.55);
  }

  .cover-grid {
    display: grid;
    grid-template-columns: 1.25fr 0.95fr;
    gap: 28px;
    align-items: center;
  }

  .cover-tag {
    display: inline-block;
    background: rgba(255, 255, 255, 0.14);
    border: 1px solid rgba(255, 255, 255, 0.3);
    color: #e2e8f0;
    padding: 6px 16px;
    border-radius: 999px;
    font-size: 16px;
    font-weight: 600;
    margin-bottom: 18px;
    letter-spacing: 0.03em;
  }

  .cover-sub {
    font-size: 26px;
    color: #cbd5e1;
    font-weight: 400;
    line-height: 1.35;
    margin-bottom: 24px;
  }

  .pill-row {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
  }

  .pill {
    padding: 6px 14px;
    border-radius: 999px;
    font-size: 15px;
    font-weight: 700;
    display: inline-block;
  }

  .pill-pv { background: var(--pv-bg); color: var(--pv); border: 1.5px solid var(--pv-bd); }
  .pill-po { background: var(--po-bg); color: var(--po); border: 1.5px solid var(--po-bd); }
  .pill-pl { background: var(--pl-bg); color: var(--pl); border: 1.5px solid var(--pl-bd); }
  .pill-lt { background: #ffe4e6; color: var(--lt); border: 1.5px solid var(--lt); }

  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 28px;
    align-items: center;
  }

  .grid-2-wide {
    display: grid;
    grid-template-columns: 1.18fr 0.82fr;
    gap: 24px;
    align-items: center;
  }

  .grid-2-right {
    display: grid;
    grid-template-columns: 0.8fr 1.2fr;
    gap: 24px;
    align-items: center;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    align-items: stretch;
  }

  .grid-4 {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 18px;
  }

  .card {
    background: #ffffff;
    border: 1.5px solid #e2e8f0;
    border-radius: 16px;
    padding: 20px 22px;
    box-shadow: 0 4px 12px rgba(15, 23, 42, 0.05);
  }

  .card-pv { background: #eff6ff; border-color: #93c5fd; border-left: 6px solid var(--pv); }
  .card-po { background: #ecfdf5; border-color: #6ee7b7; border-left: 6px solid var(--po); }
  .card-pl { background: #fff7ed; border-color: #fdba74; border-left: 6px solid var(--pl); }
  .card-lt { background: #fff1f2; border-color: #fda4af; border-left: 6px solid var(--lt); }

  .callout {
    background: #e0f2fe;
    border-left: 6px solid #0284c7;
    border-radius: 12px;
    padding: 14px 20px;
    font-size: 20px;
    color: #0c4a6e;
    margin-top: 14px;
  }

  .callout-warn {
    background: #fef3c7;
    border-left: 6px solid #d97706;
    border-radius: 12px;
    padding: 14px 20px;
    font-size: 19px;
    color: #78350f;
    margin-top: 12px;
  }

  .kicker {
    font-size: 15px;
    font-weight: 800;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #0284c7;
    margin-bottom: 4px;
  }

  .small {
    font-size: 18px;
    color: var(--muted);
  }

  .svg-box {
    background: #ffffff;
    border: 1.5px solid #e2e8f0;
    border-radius: 16px;
    padding: 12px;
    box-shadow: 0 4px 12px rgba(15, 23, 42, 0.04);
    text-align: center;
  }

  table.lines-tbl {
    width: 100%;
    border-collapse: collapse;
    font-size: 18px;
    background: #ffffff;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 3px 10px rgba(15, 23, 42, 0.05);
  }

  table.lines-tbl th {
    background: #0f172a;
    color: #ffffff;
    text-align: left;
    padding: 10px 14px;
    font-weight: 700;
  }

  table.lines-tbl td {
    padding: 10px 14px;
    border-bottom: 1px solid #e2e8f0;
    vertical-align: middle;
  }

  table.lines-tbl tr:last-child td {
    border-bottom: none;
  }

  .quiz-card {
    background: #ffffff;
    border: 2px solid #cbd5e1;
    border-radius: 16px;
    padding: 16px;
    text-align: center;
  }

  .quiz-badge {
    display: inline-block;
    background: #0f172a;
    color: #ffffff;
    font-weight: 800;
    font-size: 18px;
    padding: 3px 14px;
    border-radius: 999px;
    margin-bottom: 8px;
  }

  .step-card {
    background: rgba(255, 255, 255, 0.11);
    border: 1.5px solid rgba(255, 255, 255, 0.25);
    border-radius: 16px;
    padding: 20px;
    color: #f8fafc;
  }

  .step-num {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    background: #38bdf8;
    color: #0f172a;
    font-weight: 800;
    font-size: 20px;
    margin-bottom: 10px;
  }

  .btn-group {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 12px;
  }

  .btn-opt {
    appearance: none;
    border: 1.8px solid #cbd5e1;
    background: #ffffff;
    color: #1e293b;
    font-family: inherit;
    font-size: 15px;
    font-weight: 700;
    padding: 7px 13px;
    border-radius: 10px;
    cursor: pointer;
    transition: all 0.15s ease;
  }

  .btn-opt:hover {
    border-color: #0284c7;
    background: #f0f9ff;
  }

  .btn-opt.active {
    background: #0f172a;
    color: #ffffff;
    border-color: #0f172a;
  }

  .btn-opt.active-pv { background: var(--pv); color: #ffffff; border-color: var(--pv); }
  .btn-opt.active-po { background: var(--po); color: #ffffff; border-color: var(--po); }
  .btn-opt.active-pl { background: var(--pl); color: #ffffff; border-color: var(--pl); }

  .quiz-opts {
    display: flex;
    justify-content: center;
    gap: 6px;
    margin-top: 8px;
    flex-wrap: wrap;
  }

  .quiz-btn {
    appearance: none;
    border: 1.8px solid #cbd5e1;
    background: #f8fafc;
    color: #0f172a;
    font-family: inherit;
    font-size: 14px;
    font-weight: 700;
    padding: 5px 11px;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.15s ease;
  }

  .quiz-btn:hover {
    border-color: #0284c7;
    background: #e0f2fe;
  }

  .quiz-btn.ok {
    background: #059669;
    color: #ffffff;
    border-color: #047857;
  }

  .quiz-btn.ko {
    background: #e11d48;
    color: #ffffff;
    border-color: #be123c;
  }

  .quiz-fb {
    font-size: 13px;
    font-weight: 700;
    min-height: 20px;
    margin-top: 6px;
    color: #475569;
  }

  .quiz-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: #e0f2fe;
    border-left: 6px solid #0284c7;
    border-radius: 12px;
    padding: 10px 18px;
    margin-top: 12px;
    font-size: 18px;
    color: #0c4a6e;
  }
---

<!-- _class: lead -->
<!-- _paginate: false -->

<div class="cover-grid">
  <div>
    <div class="cover-tag">TECNOLOGIA · DISEGNO TECNICO · 2ª MEDIA</div>
    <h1>Dal 3D al 2D:<br>le proiezioni ortogonali</h1>
    <div class="cover-sub">Come raccontare un oggetto reale da ogni lato… usando un semplice foglio piatto!</div>
    <div class="pill-row">
      <span class="pill pill-pv">P.V. Fronte</span>
      <span class="pill pill-po">P.O. Alto</span>
      <span class="pill pill-pl">P.L. Fianco</span>
    </div>
  </div>
  <div style="text-align:center;">
    <svg viewBox="0 0 360 320" width="350" xmlns="http://www.w3.org/2000/svg">
      <polygon points="48,224 190,174 288,224 146,274" fill="#d1fae5" fill-opacity="0.9" stroke="#059669" stroke-width="2.5"/>
      <polygon points="48,224 190,174 190,46 48,96" fill="#dbeafe" fill-opacity="0.9" stroke="#2563eb" stroke-width="2.5"/>
      <polygon points="190,174 288,224 288,96 190,46" fill="#ffedd5" fill-opacity="0.9" stroke="#ea580c" stroke-width="2.5"/>
      <line x1="48" y1="224" x2="190" y2="174" stroke="#be123c" stroke-width="4"/>
      <polygon points="88,186 154,163 154,102 121,113.5 121,144 88,155.5" fill="#2563eb" fill-opacity="0.35" stroke="#1d4ed8" stroke-width="2"/>
      <polygon points="219,165 259,185 259,124 219,104" fill="#ea580c" fill-opacity="0.35" stroke="#c2410c" stroke-width="2"/>
      <polygon points="116,232 182,209 222,229 156,252" fill="#059669" fill-opacity="0.35" stroke="#047857" stroke-width="2"/>
      <polygon points="114,204 150,222 150,192 114,174" fill="#fb923c" stroke="#0f172a" stroke-width="2.2"/>
      <polygon points="148,162 184,180 184,150 148,132" fill="#fb923c" stroke="#0f172a" stroke-width="2.2"/>
      <polygon points="114,174 148,162 184,180 150,192" fill="#34d399" stroke="#0f172a" stroke-width="2.2"/>
      <polygon points="148,132 182,120 218,138 184,150" fill="#34d399" stroke="#0f172a" stroke-width="2.2"/>
      <polygon points="150,222 218,198 218,138 184,150 184,180 150,192" fill="#60a5fa" stroke="#0f172a" stroke-width="2.2"/>
      <text x="115" y="92" font-size="18" font-weight="800" fill="#1d4ed8" text-anchor="middle">P.V.</text>
      <text x="242" y="92" font-size="18" font-weight="800" fill="#c2410c" text-anchor="middle">P.L.</text>
      <text x="230" y="246" font-size="18" font-weight="800" fill="#047857" text-anchor="middle">P.O.</text>
    </svg>
  </div>
</div>

<!--
Nota per l'insegnante:
Apri la lezione chiedendo: "Se dovessi spiegare a un amico com'è fatto il tuo zaino o un mattoncino LEGO usando solo una foto dall'alto, basterebbe?". Tempo stimato dell'intera presentazione: 40-50 minuti con momenti di confronto in classe.
-->

---

<div class="kicker">1 · Il problema</div>
<h1>Come si disegna un oggetto 3D su un foglio piatto?</h1>

<div class="grid-2">
  <div class="svg-box">
    <svg viewBox="0 0 320 230" width="380" xmlns="http://www.w3.org/2000/svg">
      <text x="160" y="26" font-size="17" font-weight="800" fill="#0f172a" text-anchor="middle">NEL MONDO REALE: 3 DIMENSIONI</text>
      <polygon points="52,152 102.4,181.4 102.4,107.8 52,78.4" fill="#fdba74" stroke="#0f172a" stroke-width="2.4"/>
      <polygon points="102.4,181.4 204.8,149.4 204.8,75.8 102.4,107.8" fill="#93c5fd" stroke="#0f172a" stroke-width="2.4"/>
      <polygon points="52,78.4 154.4,46.4 204.8,75.8 102.4,107.8" fill="#6ee7b7" stroke="#0f172a" stroke-width="2.4"/>
      <line x1="102.4" y1="194" x2="204.8" y2="162" stroke="#1d4ed8" stroke-width="3"/>
      <text x="162" y="198" font-size="15" font-weight="800" fill="#1d4ed8" text-anchor="middle">Larghezza (L)</text>
      <line x1="163" y1="41" x2="213.4" y2="70.4" stroke="#c2410c" stroke-width="3"/>
      <text x="262" y="54" font-size="15" font-weight="800" fill="#c2410c" text-anchor="middle">Profondità</text>
      <text x="262" y="72" font-size="15" font-weight="800" fill="#c2410c" text-anchor="middle">(P)</text>
      <line x1="40" y1="152" x2="40" y2="78" stroke="#047857" stroke-width="3"/>
      <text x="26" y="120" font-size="15" font-weight="800" fill="#047857" text-anchor="middle">H</text>
      <text x="160" y="218" font-size="13" fill="#475569" text-anchor="middle">Scatola reale: ha volume!</text>
    </svg>
  </div>
  <div>
    <div class="svg-box" style="margin-bottom:14px;">
      <svg viewBox="0 0 320 155" width="350" xmlns="http://www.w3.org/2000/svg">
        <text x="160" y="24" font-size="17" font-weight="800" fill="#0f172a" text-anchor="middle">SUL FOGLIO: SOLO 2 DIMENSIONI</text>
        <rect x="64" y="42" width="192" height="82" rx="4" fill="#ffffff" stroke="#64748b" stroke-width="2.5"/>
        <line x1="64" y1="138" x2="256" y2="138" stroke="#1d4ed8" stroke-width="3"/>
        <text x="160" y="152" font-size="14" font-weight="700" fill="#1d4ed8" text-anchor="middle">Orizzontale</text>
        <line x1="48" y1="42" x2="48" y2="124" stroke="#047857" stroke-width="3"/>
        <text x="28" y="88" font-size="14" font-weight="700" fill="#047857" text-anchor="middle">Vert.</text>
        <text x="160" y="90" font-size="22" font-weight="800" fill="#94a3b8" text-anchor="middle">SOLO 2D</text>
      </svg>
    </div>
    <div class="card">
      <p style="margin:0;"><strong>Una sola vista inganna!</strong></p>
      <p class="small" style="margin:6px 0 0 0;">Guardando solo davanti, una sfera sembra un cerchio e un cilindro sembra un rettangolo. Per conoscere un oggetto intero ci servono <strong>più punti di vista</strong>.</p>
    </div>
  </div>
</div>

<!--
Nota per l'insegnante:
Mostra una gomma o un astuccio in mano: giralo davanti, di lato e dall'alto. Chiedi: "Cambia forma o cambia solo il lato da cui lo guardo?".
-->

---

<div class="kicker">2 · La parola chiave</div>
<h1>Che cosa vuol dire «proiezione ortogonale»?</h1>

<div class="grid-2" style="margin-bottom:14px;">
  <div class="card card-pv">
    <h2>PROIEZIONE</h2>
    <p style="margin:0;">Come l'<strong>ombra</strong> di un oggetto su una parete, creata da raggi dritti e paralleli che attraversano ogni spigolo.</p>
  </div>
  <div class="card card-po">
    <h2>ORTOGONALE</h2>
    <p style="margin:0;">Dal greco <em>orthós</em> (dritto) + <em>gōnía</em> (angolo): i raggi arrivano sulla parete ad <strong>angolo retto (90°)</strong>!</p>
  </div>
</div>

<div class="svg-box">
  <svg viewBox="0 0 760 225" width="760" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <marker id="arr" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto">
        <path d="M0,0 L9,4.5 L0,9 z" fill="#0284c7"/>
      </marker>
    </defs>
    <text x="112" y="34" font-size="17" font-weight="800" fill="#0f172a" text-anchor="middle">Raggi paralleli</text>
    <text x="112" y="54" font-size="14" fill="#475569" text-anchor="middle">(come la luce del Sole)</text>
    <line x1="60" y1="80" x2="215" y2="80" stroke="#0284c7" stroke-width="3" marker-end="url(#arr)"/>
    <line x1="60" y1="120" x2="215" y2="120" stroke="#0284c7" stroke-width="3" marker-end="url(#arr)"/>
    <line x1="60" y1="160" x2="215" y2="160" stroke="#0284c7" stroke-width="3" marker-end="url(#arr)"/>
    <rect x="240" y="72" width="110" height="96" rx="6" fill="#60a5fa" stroke="#0f172a" stroke-width="3"/>
    <text x="295" y="126" font-size="18" font-weight="800" fill="#0f172a" text-anchor="middle">OGGETTO</text>
    <line x1="355" y1="72" x2="590" y2="72" stroke="#64748b" stroke-width="2" stroke-dasharray="7 6"/>
    <line x1="355" y1="168" x2="590" y2="168" stroke="#64748b" stroke-width="2" stroke-dasharray="7 6"/>
    <polygon points="595,30 635,14 635,205 595,220" fill="#dbeafe" stroke="#2563eb" stroke-width="2.5"/>
    <rect x="600" y="72" width="28" height="96" fill="#1d4ed8" fill-opacity="0.75" stroke="#1e3a8a" stroke-width="2"/>
    <path d="M 575,72 L 575,92 L 595,92" fill="none" stroke="#be123c" stroke-width="2.5"/>
    <circle cx="585" cy="82" r="2.5" fill="#be123c"/>
    <text x="560" y="60" font-size="16" font-weight="800" fill="#be123c" text-anchor="middle">90°</text>
    <text x="698" y="110" font-size="16" font-weight="800" fill="#1d4ed8" text-anchor="middle">PIANO DI</text>
    <text x="698" y="130" font-size="16" font-weight="800" fill="#1d4ed8" text-anchor="middle">PROIEZIONE</text>
    <text x="472" y="125" font-size="15" font-weight="700" fill="#475569" text-anchor="middle">misure REALI</text>
    <text x="472" y="145" font-size="14" fill="#64748b" text-anchor="middle">(non si deforma!)</text>
  </svg>
</div>

<!--
Nota per l'insegnante:
Sottolinea la differenza con la torcia vicina (che ingrandisce l'ombra!). Con raggi paralleli e perpendicolari, la proiezione ha esattamente le stesse misure della faccia dell'oggetto.
-->

---

<div class="kicker">3 · L'idea di Monge</div>
<h1>Immaginiamo una «stanza» d'angolo: il Triedro</h1>

<div class="grid-2-wide">
  <div class="svg-box">
    <svg viewBox="0 0 430 320" width="465" xmlns="http://www.w3.org/2000/svg">
      <polygon points="95,235 260.6,184.4 364.2,239.9 198.6,290.5" fill="#d1fae5" stroke="#059669" stroke-width="2.5"/>
      <polygon points="95,235 260.6,184.4 260.6,50 95,100.6" fill="#dbeafe" stroke="#2563eb" stroke-width="2.5"/>
      <polygon points="260.6,184.4 364.2,239.9 364.2,105.5 260.6,50" fill="#ffedd5" stroke="#ea580c" stroke-width="2.5"/>
      <line x1="95" y1="235" x2="260.6" y2="184.4" stroke="#be123c" stroke-width="5"/>
      <line x1="260.6" y1="184.4" x2="260.6" y2="50" stroke="#334155" stroke-width="3"/>
      <line x1="260.6" y1="184.4" x2="364.2" y2="239.9" stroke="#334155" stroke-width="3"/>
      <circle cx="260.6" cy="184.4" r="6" fill="#be123c" stroke="#ffffff" stroke-width="2"/>
      <text x="275" y="180" font-size="18" font-weight="800" fill="#be123c">O</text>
      <text x="177" y="138" font-size="28" font-weight="800" fill="#1d4ed8" text-anchor="middle">P.V.</text>
      <text x="177" y="160" font-size="14" font-weight="700" fill="#1e40af" text-anchor="middle">Parete di fronte</text>
      <text x="313" y="141" font-size="28" font-weight="800" fill="#c2410c" text-anchor="middle">P.L.</text>
      <text x="313" y="163" font-size="14" font-weight="700" fill="#9a3412" text-anchor="middle">Parete laterale</text>
      <text x="232" y="239" font-size="28" font-weight="800" fill="#047857" text-anchor="middle">P.O.</text>
      <text x="232" y="261" font-size="14" font-weight="700" fill="#065f46" text-anchor="middle">Pavimento</text>
      <text x="150" y="203" font-size="14" font-weight="800" fill="#be123c" transform="rotate(-17 150 203)">Linea di Terra (L.T.)</text>
    </svg>
  </div>
  <div style="display:flex; flex-direction:column; gap:12px;">
    <div class="card card-pv" style="padding:14px 18px;">
      <strong style="color:#1d4ed8;">P.V. · Piano Verticale</strong><br>
      <span class="small">La parete di fondo: accoglie la vista <strong>frontale</strong>.</span>
    </div>
    <div class="card card-po" style="padding:14px 18px;">
      <strong style="color:#047857;">P.O. · Piano Orizzontale</strong><br>
      <span class="small">Il pavimento: accoglie la vista <strong>dall'alto</strong>.</span>
    </div>
    <div class="card card-pl" style="padding:14px 18px;">
      <strong style="color:#c2410c;">P.L. · Piano Laterale</strong><br>
      <span class="small">La parete a destra: accoglie la vista <strong>da sinistra</strong>.</span>
    </div>
    <div class="card card-lt" style="padding:14px 18px;">
      <strong style="color:#be123c;">L.T. · Linea di Terra</strong><br>
      <span class="small">Dove il pavimento <strong>P.O.</strong> incontra la parete <strong>P.V.</strong></span>
    </div>
  </div>
</div>

<!--
Nota per l'insegnante:
Fai notare l'angolo reale della classe! Pavimento = P.O., parete della lavagna = P.V., parete destra = P.L. È esattamente il metodo europeo (1° diedro), inventato dal matematico francese Gaspard Monge.
-->

---

<div class="kicker">4 · Un oggetto dentro il triedro</div>
<h1>Guardiamo lo stesso «gradino» da 3 direzioni</h1>

<div class="grid-2-wide">
  <div class="svg-box">
    <svg viewBox="195 16 375 300" width="520" xmlns="http://www.w3.org/2000/svg">
      <polygon points="220,235 417.2,171.2 534.8,234.2 337.6,298" fill="#ecfdf5" stroke="#059669" stroke-width="2.2"/>
      <polygon points="220,235 417.2,171.2 417.2,27.2 220,91" fill="#eff6ff" stroke="#2563eb" stroke-width="2.2"/>
      <polygon points="417.2,171.2 534.8,234.2 534.8,90.2 417.2,27.2" fill="#fff7ed" stroke="#ea580c" stroke-width="2.2"/>
      <line x1="220" y1="235" x2="417.2" y2="171.2" stroke="#be123c" stroke-width="4"/>
      <polygon points="247.2,197.4 349.2,164.4 349.2,94 298.2,110.5 298.2,145.7 247.2,162.2" fill="#3b82f6" fill-opacity="0.45" stroke="#1d4ed8" stroke-width="2.4"/>
      <polygon points="464.8,167.9 501.2,187.4 501.2,152.2 464.8,132.7" fill="#fb923c" fill-opacity="0.45" stroke="#c2410c" stroke-width="2.4"/>
      <polygon points="464.8,132.7 501.2,152.2 501.2,117 464.8,97.5" fill="#fb923c" fill-opacity="0.6" stroke="#c2410c" stroke-width="2.4"/>
      <polygon points="294.8,251.7 345.8,235.2 382.2,254.7 331.2,271.2" fill="#10b981" fill-opacity="0.4" stroke="#047857" stroke-width="2.2"/>
      <polygon points="345.8,235.2 396.8,218.7 433.2,238.2 382.2,254.7" fill="#10b981" fill-opacity="0.62" stroke="#047857" stroke-width="2.2"/>
      <line x1="294.8" y1="222.9" x2="247.2" y2="197.4" stroke="#1d4ed8" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="294.8" y1="187.7" x2="247.2" y2="162.2" stroke="#1d4ed8" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="345.8" y1="136" x2="298.2" y2="110.5" stroke="#1d4ed8" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="396.8" y1="119.5" x2="349.2" y2="94" stroke="#1d4ed8" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="396.8" y1="119.5" x2="464.8" y2="97.5" stroke="#c2410c" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="433.2" y1="139" x2="501.2" y2="117" stroke="#c2410c" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="433.2" y1="174.2" x2="501.2" y2="152.2" stroke="#c2410c" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="433.2" y1="209.4" x2="501.2" y2="187.4" stroke="#c2410c" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="331.2" y1="242.4" x2="331.2" y2="271.2" stroke="#047857" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="433.2" y1="209.4" x2="433.2" y2="238.2" stroke="#047857" stroke-width="1.3" stroke-dasharray="4 4"/>
      <line x1="294.8" y1="222.9" x2="294.8" y2="251.7" stroke="#047857" stroke-width="1.3" stroke-dasharray="4 4"/>
      <polygon points="294.8,222.9 331.2,242.4 331.2,207.2 294.8,187.7" fill="#fb923c" stroke="#0f172a" stroke-width="2"/>
      <polygon points="345.8,171.2 382.2,190.7 382.2,155.5 345.8,136" fill="#fb923c" stroke="#0f172a" stroke-width="2"/>
      <polygon points="294.8,187.7 345.8,171.2 382.2,190.7 331.2,207.2" fill="#6ee7b7" stroke="#0f172a" stroke-width="2"/>
      <polygon points="345.8,136 396.8,119.5 433.2,139 382.2,155.5" fill="#34d399" stroke="#0f172a" stroke-width="2"/>
      <polygon points="331.2,242.4 433.2,209.4 433.2,139 382.2,155.5 382.2,190.7 331.2,207.2" fill="#60a5fa" stroke="#0f172a" stroke-width="2"/>
      <text x="315" y="76" font-size="18" font-weight="800" fill="#1d4ed8" text-anchor="middle">P.V.</text>
      <text x="480" y="76" font-size="18" font-weight="800" fill="#c2410c" text-anchor="middle">P.L.</text>
      <text x="478" y="243" font-size="18" font-weight="800" fill="#047857" text-anchor="middle">P.O.</text>
    </svg>
  </div>
  <div>
    <h2 style="margin-bottom:14px;">Ogni parete cattura 2 misure:</h2>
    <div class="card card-pv" style="margin-bottom:12px; padding:14px 18px;">
      <strong style="color:#1d4ed8;">Su P.V. (di fronte)</strong><br>
      Vedo la forma a <strong>gradino</strong>:<br>
      <span class="small">Larghezza (L) + Altezza (H)</span>
    </div>
    <div class="card card-po" style="margin-bottom:12px; padding:14px 18px;">
      <strong style="color:#047857;">Su P.O. (dall'alto)</strong><br>
      Vedo <strong>2 rettangoli affiancati</strong>:<br>
      <span class="small">Larghezza (L) + Profondità (P)</span>
    </div>
    <div class="card card-pl" style="padding:14px 18px;">
      <strong style="color:#c2410c;">Su P.L. (da sinistra)</strong><br>
      Vedo <strong>2 rettangoli sovrapposti</strong>:<br>
      <span class="small">Profondità (P) + Altezza (H)</span>
    </div>
  </div>
</div>

<!--
Nota per l'insegnante:
Fai contare i gradini su ciascuna parete: sul P.V. il profilo a L, sul P.O. la linea che separa il tetto basso dal tetto alto, sul P.L. la linea orizzontale dove finisce il gradino basso e inizia la parete della torre alta.
-->

---

<div class="kicker">5 · Il ribaltamento</div>
<h1>La magia: apriamo la «scatola» sul foglio!</h1>

<div class="svg-box" style="margin-top:8px;">
  <svg viewBox="0 0 880 340" width="880" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <marker id="arrDark" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
        <path d="M0,0 L10,5 L0,10 z" fill="#0f172a"/>
      </marker>
      <marker id="arrGreen" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto">
        <path d="M0,0 L9,4.5 L0,9 z" fill="#047857"/>
      </marker>
      <marker id="arrOrange" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto">
        <path d="M0,0 L9,4.5 L0,9 z" fill="#c2410c"/>
      </marker>
    </defs>
    <text x="195" y="30" font-size="18" font-weight="800" fill="#0f172a" text-anchor="middle">1. TRIEDRO 3D CHIUSO</text>
    <polygon points="82,190 218,148 218,52 82,94" fill="#dbeafe" stroke="#2563eb" stroke-width="2.5"/>
    <polygon points="218,148 310,192 310,96 218,52" fill="#ffedd5" stroke="#ea580c" stroke-width="2.5"/>
    <polygon points="82,190 218,148 310,192 174,234" fill="#d1fae5" stroke="#059669" stroke-width="2.5"/>
    <line x1="82" y1="190" x2="218" y2="148" stroke="#be123c" stroke-width="4.5"/>
    <text x="148" y="130" font-size="24" font-weight="800" fill="#1d4ed8" text-anchor="middle">P.V.</text>
    <text x="266" y="130" font-size="24" font-weight="800" fill="#c2410c" text-anchor="middle">P.L.</text>
    <text x="196" y="200" font-size="24" font-weight="800" fill="#047857" text-anchor="middle">P.O.</text>
    <path d="M 155,232 Q 125,270 155,294" fill="none" stroke="#047857" stroke-width="3.5" marker-end="url(#arrGreen)"/>
    <text x="155" y="318" font-size="14" font-weight="700" fill="#047857" text-anchor="middle">ruota in basso (90°)</text>
    <path d="M 308,140 Q 348,118 358,162" fill="none" stroke="#c2410c" stroke-width="3.5" marker-end="url(#arrOrange)"/>
    <text x="342" y="102" font-size="14" font-weight="700" fill="#c2410c" text-anchor="middle">ruota a destra (90°)</text>
    <line x1="382" y1="180" x2="462" y2="180" stroke="#0f172a" stroke-width="4" marker-end="url(#arrDark)"/>
    <text x="422" y="164" font-size="14" font-weight="800" fill="#0f172a" text-anchor="middle">APRI</text>
    <text x="672" y="30" font-size="18" font-weight="800" fill="#0f172a" text-anchor="middle">2. FOGLIO PIATTO (2D)</text>
    <rect x="492" y="54" width="180" height="126" fill="#dbeafe" stroke="#2563eb" stroke-width="2.5"/>
    <rect x="672" y="54" width="180" height="126" fill="#ffedd5" stroke="#ea580c" stroke-width="2.5"/>
    <rect x="492" y="180" width="180" height="126" fill="#d1fae5" stroke="#059669" stroke-width="2.5"/>
    <rect x="672" y="180" width="180" height="126" fill="#f1f5f9" stroke="#94a3b8" stroke-width="2" stroke-dasharray="6 5"/>
    <line x1="484" y1="180" x2="860" y2="180" stroke="#be123c" stroke-width="4.5"/>
    <line x1="672" y1="46" x2="672" y2="314" stroke="#334155" stroke-width="2.5"/>
    <text x="582" y="126" font-size="28" font-weight="800" fill="#1d4ed8" text-anchor="middle">P.V.</text>
    <text x="762" y="126" font-size="28" font-weight="800" fill="#c2410c" text-anchor="middle">P.L.</text>
    <text x="582" y="252" font-size="28" font-weight="800" fill="#047857" text-anchor="middle">P.O.</text>
    <path d="M 672,226 A 46,46 0 0,0 718,180" fill="none" stroke="#64748b" stroke-width="2.2" stroke-dasharray="5 4"/>
    <path d="M 672,272 A 92,92 0 0,0 764,180" fill="none" stroke="#64748b" stroke-width="2.2" stroke-dasharray="5 4"/>
    <text x="762" y="254" font-size="16" font-weight="700" fill="#475569" text-anchor="middle">Ribaltamento</text>
    <text x="762" y="274" font-size="13" fill="#64748b" text-anchor="middle">(archi di compasso)</text>
    <circle cx="672" cy="180" r="5" fill="#be123c"/>
  </svg>
</div>

<div class="callout">
  <strong>Come una scatola di cartone aperta!</strong> Il <strong>P.V.</strong> resta fermo, il <strong>P.O.</strong> scende in basso e il <strong>P.L.</strong> si apre verso destra.
</div>

<!--
Nota per l'insegnante:
Funziona benissimo portare in classe una scatola tagliata lungo uno spigolo anteriore (o un foglio A4 piegato in 3!) e aprirla fisicamente sul banco mentre mostri questa slide.
-->

---

<div class="kicker">6 · La mappa del foglio</div>
<h1>I 4 quadranti della tavola da disegno</h1>

<div class="grid-2-right">
  <div>
    <p>Ogni volta che prepariamo una tavola di proiezioni ortogonali, dividiamo il foglio squadrato in <strong>4 quadranti uguali</strong>:</p>
    <ul>
      <li>La linea orizzontale al centro è la <strong style="color:#be123c;">Linea di Terra (L.T.)</strong>.</li>
      <li>L'incrocio centrale si chiama <strong style="color:#be123c;">O</strong> (qui si punta il compasso!).</li>
      <li>Il <strong>4° quadrante</strong> in basso a destra non contiene un disegno dell'oggetto: serve a <strong>collegare</strong> P.O. e P.L.</li>
    </ul>
    <div class="callout-warn" style="font-size:17px;">
      <strong>Trucco di memoria:</strong> leggi da sinistra come un libro! <strong>P.V.</strong> (alto sx) → <strong>P.L.</strong> (alto dx), e sotto il P.V. c'è il pavimento <strong>P.O.</strong>
    </div>
  </div>
  <div class="svg-box">
    <svg viewBox="0 0 540 365" width="540" xmlns="http://www.w3.org/2000/svg">
      <rect x="20" y="20" width="250" height="162" fill="#eff6ff" stroke="#2563eb" stroke-width="2.5"/>
      <rect x="270" y="20" width="250" height="162" fill="#fff7ed" stroke="#ea580c" stroke-width="2.5"/>
      <rect x="20" y="182" width="250" height="162" fill="#ecfdf5" stroke="#059669" stroke-width="2.5"/>
      <rect x="270" y="182" width="250" height="162" fill="#f8fafc" stroke="#94a3b8" stroke-width="2"/>
      <line x1="12" y1="182" x2="528" y2="182" stroke="#be123c" stroke-width="4.5"/>
      <line x1="270" y1="12" x2="270" y2="352" stroke="#334155" stroke-width="2.5"/>
      <circle cx="270" cy="182" r="6" fill="#be123c" stroke="#ffffff" stroke-width="2"/>
      <text x="285" y="172" font-size="18" font-weight="800" fill="#be123c">O</text>
      <text x="48" y="173" font-size="14" font-weight="800" fill="#be123c">L.T.</text>
      <text x="145" y="78" font-size="30" font-weight="800" fill="#1d4ed8" text-anchor="middle">P.V.</text>
      <text x="145" y="106" font-size="17" font-weight="700" fill="#1e40af" text-anchor="middle">VISTA DI FRONTE</text>
      <rect x="75" y="122" width="140" height="32" rx="16" fill="#dbeafe" stroke="#2563eb" stroke-width="1.5"/>
      <text x="145" y="143" font-size="15" font-weight="800" fill="#1d4ed8" text-anchor="middle">Larghezza + Altezza</text>
      <text x="395" y="78" font-size="30" font-weight="800" fill="#c2410c" text-anchor="middle">P.L.</text>
      <text x="395" y="106" font-size="17" font-weight="700" fill="#9a3412" text-anchor="middle">VISTA DA SINISTRA</text>
      <rect x="322" y="122" width="146" height="32" rx="16" fill="#ffedd5" stroke="#ea580c" stroke-width="1.5"/>
      <text x="395" y="143" font-size="15" font-weight="800" fill="#c2410c" text-anchor="middle">Profondità + Altezza</text>
      <text x="145" y="242" font-size="30" font-weight="800" fill="#047857" text-anchor="middle">P.O.</text>
      <text x="145" y="270" font-size="17" font-weight="700" fill="#065f46" text-anchor="middle">VISTA DALL'ALTO</text>
      <rect x="65" y="286" width="160" height="32" rx="16" fill="#d1fae5" stroke="#059669" stroke-width="1.5"/>
      <text x="145" y="307" font-size="15" font-weight="800" fill="#047857" text-anchor="middle">Larghezza + Profondità</text>
      <path d="M 270,224 A 42,42 0 0,0 312,182" fill="none" stroke="#64748b" stroke-width="2" stroke-dasharray="5 4"/>
      <path d="M 270,266 A 84,84 0 0,0 354,182" fill="none" stroke="#64748b" stroke-width="2" stroke-dasharray="5 4"/>
      <path d="M 270,308 A 126,126 0 0,0 396,182" fill="none" stroke="#64748b" stroke-width="2" stroke-dasharray="5 4"/>
      <text x="415" y="316" font-size="16" font-weight="800" fill="#475569" text-anchor="middle">P.R. · Ribaltamento</text>
      <text x="415" y="335" font-size="13" fill="#64748b" text-anchor="middle">(compasso puntato in O)</text>
    </svg>
  </div>
</div>

<!--
Nota per l'insegnante:
Ricorda che le scritte P.V., P.O., P.L., L.T. vanno sempre scritte in modo piccolo e ordinato agli angoli della tavola, mai dentro il disegno.
-->

---

<div class="kicker">7 · Esempio guidato</div>
<h1>Proiettiamo insieme il nostro «gradino»!</h1>

<div class="grid-2-right">
  <div>
    <div class="svg-box" style="margin-bottom:12px;">
      <svg viewBox="0 0 215 178" width="265" xmlns="http://www.w3.org/2000/svg">
        <text x="108" y="16" font-size="13" font-weight="800" fill="#475569" text-anchor="middle">OGGETTO 3D DI PARTENZA</text>
        <polygon points="22,128 62,152 62,116 22,92" fill="#fb923c" stroke="#0f172a" stroke-width="2"/>
        <polygon points="74,74 114,98 114,62 74,38" fill="#fb923c" stroke="#0f172a" stroke-width="2"/>
        <polygon points="22,92 74,74 114,98 62,116" fill="#6ee7b7" stroke="#0f172a" stroke-width="2"/>
        <polygon points="74,38 126,20 166,44 114,62" fill="#34d399" stroke="#0f172a" stroke-width="2"/>
        <polygon points="62,152 166,116 166,44 114,62 114,98 62,116" fill="#60a5fa" stroke="#0f172a" stroke-width="2"/>
        <line x1="62" y1="162" x2="166" y2="126" stroke="#1d4ed8" stroke-width="2.5"/>
        <text x="118" y="160" font-size="12" font-weight="800" fill="#1d4ed8" text-anchor="middle">L = 4</text>
        <line x1="176" y1="113" x2="176" y2="41" stroke="#0f172a" stroke-width="2.5"/>
        <text x="196" y="82" font-size="12" font-weight="800" fill="#0f172a" text-anchor="middle">H = 3</text>
        <text x="155" y="101" font-size="11" font-weight="700" fill="#1e3a8a" text-anchor="middle">P.V.</text>
        <text x="120" y="45" font-size="11" font-weight="700" fill="#065f46" text-anchor="middle">P.O.</text>
        <text x="42" y="128" font-size="11" font-weight="700" fill="#7c2d12" text-anchor="middle">P.L.</text>
      </svg>
    </div>
    <ul style="font-size:19px;">
      <li><strong style="color:#1d4ed8;">P.V.</strong>: disegniamo il profilo a L (basso a sx, alto a dx).</li>
      <li><strong style="color:#047857;">P.O.</strong>: scendiamo verticalmente per la larghezza (2 rettangoli!).</li>
      <li><strong style="color:#c2410c;">P.L.</strong>: uniamo altezze dal P.V. e profondità dal compasso!</li>
    </ul>
  </div>
  <div class="svg-box">
    <svg viewBox="0 0 540 375" width="540" xmlns="http://www.w3.org/2000/svg">
      <rect x="20" y="15" width="250" height="175" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>
      <rect x="270" y="15" width="250" height="175" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>
      <rect x="20" y="190" width="250" height="170" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>
      <rect x="270" y="190" width="250" height="170" fill="#f1f5f9" stroke="#cbd5e1" stroke-width="1.5"/>
      <line x1="12" y1="190" x2="528" y2="190" stroke="#be123c" stroke-width="3.5"/>
      <line x1="270" y1="10" x2="270" y2="365" stroke="#334155" stroke-width="2"/>
      <!-- Projection lines (thin 2H) -->
      <line x1="66" y1="115" x2="66" y2="306" stroke="#64748b" stroke-width="1.3"/>
      <line x1="142" y1="55" x2="142" y2="306" stroke="#64748b" stroke-width="1.3"/>
      <line x1="218" y1="55" x2="218" y2="306" stroke="#64748b" stroke-width="1.3"/>
      <line x1="142" y1="55" x2="386" y2="55" stroke="#64748b" stroke-width="1.3"/>
      <line x1="66" y1="115" x2="386" y2="115" stroke="#64748b" stroke-width="1.3"/>
      <line x1="66" y1="175" x2="386" y2="175" stroke="#64748b" stroke-width="1.3"/>
      <line x1="218" y1="230" x2="270" y2="230" stroke="#64748b" stroke-width="1.3"/>
      <line x1="218" y1="306" x2="270" y2="306" stroke="#64748b" stroke-width="1.3"/>
      <!-- Compass arcs centered at O(270,190): radii 40 and 116 -->
      <path d="M 270,230 A 40,40 0 0,0 310,190" fill="none" stroke="#475569" stroke-width="1.5" stroke-dasharray="4 3"/>
      <path d="M 270,306 A 116,116 0 0,0 386,190" fill="none" stroke="#475569" stroke-width="1.5" stroke-dasharray="4 3"/>
      <line x1="310" y1="190" x2="310" y2="55" stroke="#64748b" stroke-width="1.3"/>
      <line x1="386" y1="190" x2="386" y2="55" stroke="#64748b" stroke-width="1.3"/>
      <!-- PV: L shape (low left x=66..142, high right x=142..218, z: bottom 175, mid 115, top 55) -->
      <polygon points="66,175 218,175 218,55 142,55 142,115 66,115" fill="#60a5fa" stroke="#0f172a" stroke-width="3.2"/>
      <!-- PO: two side-by-side rectangles (x=66..142, 142..218; y=230..306) -->
      <rect x="66" y="230" width="76" height="76" fill="#6ee7b7" stroke="#0f172a" stroke-width="3.2"/>
      <rect x="142" y="230" width="76" height="76" fill="#34d399" stroke="#0f172a" stroke-width="3.2"/>
      <!-- PL: two stacked rectangles (y->x: 310..386; z: bottom 175, mid 115, top 55) -->
      <rect x="310" y="115" width="76" height="60" fill="#fb923c" stroke="#0f172a" stroke-width="3.2"/>
      <rect x="310" y="55" width="76" height="60" fill="#fdba74" stroke="#0f172a" stroke-width="3.2"/>
      <circle cx="270" cy="190" r="5" fill="#be123c"/>
      <text x="278" y="182" font-size="14" font-weight="800" fill="#be123c">O</text>
      <text x="30" y="38" font-size="18" font-weight="800" fill="#1d4ed8">P.V.</text>
      <text x="480" y="38" font-size="18" font-weight="800" fill="#c2410c">P.L.</text>
      <text x="34" y="216" font-size="18" font-weight="800" fill="#047857">P.O.</text>
      <text x="34" y="184" font-size="12" font-weight="800" fill="#be123c">L.T.</text>
      <text x="104" y="273" font-size="12" font-weight="700" fill="#064e3b" text-anchor="middle">basso</text>
      <text x="180" y="273" font-size="12" font-weight="700" fill="#064e3b" text-anchor="middle">alto</text>
      <text x="348" y="150" font-size="12" font-weight="700" fill="#7c2d12" text-anchor="middle">basso</text>
      <text x="348" y="90" font-size="12" font-weight="700" fill="#7c2d12" text-anchor="middle">alto</text>
      <text x="142" y="328" font-size="13" font-weight="700" fill="#1d4ed8" text-anchor="middle">L = 4 unità</text>
      <text x="44" y="268" font-size="13" font-weight="700" fill="#047857" text-anchor="middle">P=2</text>
      <text x="424" y="118" font-size="13" font-weight="700" fill="#0f172a" text-anchor="middle">H = 3</text>
      <text x="395" y="346" font-size="12" font-weight="700" fill="#475569" text-anchor="middle">Archi con centro in O</text>
    </svg>
  </div>
</div>

<!--
Nota per l'insegnante:
Verifica insieme ai ragazzi: la parte alta nel P.O. è a destra, esattamente sotto la torre alta del P.V.! Sul P.L. guardiamo da sinistra: il gradino basso è davanti a noi (tutto visibile) e dietro spunta la parete della torre alta.
-->

---

<div class="kicker">7bis · Laboratorio interattivo</div>
<h1>Prova tu: costruisci e cambia l'oggetto!</h1>

<div class="grid-2-right">
  <div>
    <div style="font-size:15px; font-weight:800; color:#475569; margin-bottom:6px; text-transform:uppercase;">1. Scegli l'oggetto 3D</div>
    <div class="btn-group">
      <button type="button" class="btn-opt active" data-lab-obj="step1">Gradino</button>
      <button type="button" class="btn-opt" data-lab-obj="step2">Gradino girato</button>
      <button type="button" class="btn-opt" data-lab-obj="pyr">Piramide</button>
    </div>
    <div style="font-size:15px; font-weight:800; color:#475569; margin-bottom:6px; text-transform:uppercase;">2. Accendi o spegni le viste</div>
    <div class="btn-group">
      <button type="button" class="btn-opt active-pv" data-lab-layer="pv">P.V. Fronte</button>
      <button type="button" class="btn-opt active-po" data-lab-layer="po">P.O. Alto</button>
      <button type="button" class="btn-opt active-pl" data-lab-layer="pl">P.L. Fianco</button>
      <button type="button" class="btn-opt active" data-lab-layer="rays">Linee 2H</button>
    </div>
    <div style="font-size:15px; font-weight:800; color:#475569; margin-bottom:6px; text-transform:uppercase;">3. Ribaltamento nel 4° quadrante</div>
    <div class="btn-group">
      <button type="button" class="btn-opt active" data-lab-rib="comp">Compasso (centro O)</button>
      <button type="button" class="btn-opt" data-lab-rib="deg45">Squadra 45°</button>
    </div>
    <div id="lab-info" class="callout" style="font-size:16px; margin-top:8px;">
      <strong>Gradino classico:</strong> tutti gli spigoli sono in vista. Prova a passare a <em>Gradino girato</em> per vedere cosa succede sul P.L.!
    </div>
  </div>
  <div class="svg-box">
    <svg id="lab-svg" viewBox="0 0 540 375" width="520" xmlns="http://www.w3.org/2000/svg">
      <rect x="20" y="15" width="250" height="175" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>
      <rect x="270" y="15" width="250" height="175" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>
      <rect x="20" y="190" width="250" height="170" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>
      <rect x="270" y="190" width="250" height="170" fill="#f1f5f9" stroke="#cbd5e1" stroke-width="1.5"/>
      <line x1="12" y1="190" x2="528" y2="190" stroke="#be123c" stroke-width="3.5"/>
      <line x1="270" y1="10" x2="270" y2="365" stroke="#334155" stroke-width="2"/>
      <!-- RAYS: STEP -->
      <g id="lab-rays-step">
        <line x1="66" y1="55" x2="66" y2="306" stroke="#64748b" stroke-width="1.3"/>
        <line x1="142" y1="55" x2="142" y2="306" stroke="#64748b" stroke-width="1.3"/>
        <line x1="218" y1="55" x2="218" y2="306" stroke="#64748b" stroke-width="1.3"/>
        <line x1="66" y1="55" x2="386" y2="55" stroke="#64748b" stroke-width="1.3"/>
        <line x1="66" y1="115" x2="386" y2="115" stroke="#64748b" stroke-width="1.3"/>
        <line x1="66" y1="175" x2="386" y2="175" stroke="#64748b" stroke-width="1.3"/>
        <line x1="218" y1="230" x2="270" y2="230" stroke="#64748b" stroke-width="1.3"/>
        <line x1="218" y1="306" x2="270" y2="306" stroke="#64748b" stroke-width="1.3"/>
        <line x1="310" y1="190" x2="310" y2="55" stroke="#64748b" stroke-width="1.3"/>
        <line x1="386" y1="190" x2="386" y2="55" stroke="#64748b" stroke-width="1.3"/>
        <g id="lab-rib-comp-step">
          <path d="M 270,230 A 40,40 0 0,0 310,190" fill="none" stroke="#475569" stroke-width="1.6" stroke-dasharray="4 3"/>
          <path d="M 270,306 A 116,116 0 0,0 386,190" fill="none" stroke="#475569" stroke-width="1.6" stroke-dasharray="4 3"/>
        </g>
        <g id="lab-rib-45-step" style="display:none;">
          <line x1="270" y1="190" x2="425" y2="345" stroke="#0284c7" stroke-width="1.6" stroke-dasharray="6 4"/>
          <line x1="270" y1="230" x2="310" y2="230" stroke="#475569" stroke-width="1.4"/>
          <line x1="310" y1="230" x2="310" y2="190" stroke="#475569" stroke-width="1.4"/>
          <line x1="270" y1="306" x2="386" y2="306" stroke="#475569" stroke-width="1.4"/>
          <line x1="386" y1="306" x2="386" y2="190" stroke="#475569" stroke-width="1.4"/>
        </g>
      </g>
      <!-- RAYS: PYRAMID -->
      <g id="lab-rays-pyr" style="display:none;">
        <line x1="92" y1="175" x2="92" y2="324" stroke="#64748b" stroke-width="1.3"/>
        <line x1="142" y1="50" x2="142" y2="274" stroke="#64748b" stroke-width="1.3"/>
        <line x1="192" y1="175" x2="192" y2="324" stroke="#64748b" stroke-width="1.3"/>
        <line x1="142" y1="50" x2="354" y2="50" stroke="#64748b" stroke-width="1.3"/>
        <line x1="92" y1="175" x2="404" y2="175" stroke="#64748b" stroke-width="1.3"/>
        <line x1="192" y1="224" x2="270" y2="224" stroke="#64748b" stroke-width="1.3"/>
        <line x1="142" y1="274" x2="270" y2="274" stroke="#64748b" stroke-width="1.3"/>
        <line x1="192" y1="324" x2="270" y2="324" stroke="#64748b" stroke-width="1.3"/>
        <line x1="304" y1="190" x2="304" y2="175" stroke="#64748b" stroke-width="1.3"/>
        <line x1="354" y1="190" x2="354" y2="50" stroke="#64748b" stroke-width="1.3"/>
        <line x1="404" y1="190" x2="404" y2="175" stroke="#64748b" stroke-width="1.3"/>
        <g id="lab-rib-comp-pyr">
          <path d="M 270,224 A 34,34 0 0,0 304,190" fill="none" stroke="#475569" stroke-width="1.6" stroke-dasharray="4 3"/>
          <path d="M 270,274 A 84,84 0 0,0 354,190" fill="none" stroke="#475569" stroke-width="1.6" stroke-dasharray="4 3"/>
          <path d="M 270,324 A 134,134 0 0,0 404,190" fill="none" stroke="#475569" stroke-width="1.6" stroke-dasharray="4 3"/>
        </g>
        <g id="lab-rib-45-pyr" style="display:none;">
          <line x1="270" y1="190" x2="425" y2="345" stroke="#0284c7" stroke-width="1.6" stroke-dasharray="6 4"/>
          <line x1="270" y1="224" x2="304" y2="224" stroke="#475569" stroke-width="1.4"/>
          <line x1="304" y1="224" x2="304" y2="190" stroke="#475569" stroke-width="1.4"/>
          <line x1="270" y1="274" x2="354" y2="274" stroke="#475569" stroke-width="1.4"/>
          <line x1="354" y1="274" x2="354" y2="190" stroke="#475569" stroke-width="1.4"/>
          <line x1="270" y1="324" x2="404" y2="324" stroke="#475569" stroke-width="1.4"/>
          <line x1="404" y1="324" x2="404" y2="190" stroke="#475569" stroke-width="1.4"/>
        </g>
      </g>
      <!-- OBJECT: STEP1 -->
      <g id="lab-obj-step1">
        <g class="lab-pv"><polygon points="66,175 218,175 218,55 142,55 142,115 66,115" fill="#60a5fa" stroke="#0f172a" stroke-width="3.2"/></g>
        <g class="lab-po"><rect x="66" y="230" width="76" height="76" fill="#6ee7b7" stroke="#0f172a" stroke-width="3.2"/><rect x="142" y="230" width="76" height="76" fill="#34d399" stroke="#0f172a" stroke-width="3.2"/></g>
        <g class="lab-pl"><rect x="310" y="115" width="76" height="60" fill="#fb923c" stroke="#0f172a" stroke-width="3.2"/><rect x="310" y="55" width="76" height="60" fill="#fdba74" stroke="#0f172a" stroke-width="3.2"/></g>
      </g>
      <!-- OBJECT: STEP2 (mirrored: hidden edge on PL!) -->
      <g id="lab-obj-step2" style="display:none;">
        <g class="lab-pv"><polygon points="66,175 218,175 218,115 142,115 142,55 66,55" fill="#60a5fa" stroke="#0f172a" stroke-width="3.2"/></g>
        <g class="lab-po"><rect x="66" y="230" width="76" height="76" fill="#34d399" stroke="#0f172a" stroke-width="3.2"/><rect x="142" y="230" width="76" height="76" fill="#6ee7b7" stroke="#0f172a" stroke-width="3.2"/></g>
        <g class="lab-pl"><rect x="310" y="55" width="76" height="120" fill="#fdba74" stroke="#0f172a" stroke-width="3.2"/><line x1="310" y1="115" x2="386" y2="115" stroke="#be123c" stroke-width="3" stroke-dasharray="8 5"/></g>
      </g>
      <!-- OBJECT: PYRAMID -->
      <g id="lab-obj-pyr" style="display:none;">
        <g class="lab-pv"><polygon points="92,175 192,175 142,50" fill="#60a5fa" stroke="#0f172a" stroke-width="3.2"/></g>
        <g class="lab-po"><rect x="92" y="224" width="100" height="100" fill="#6ee7b7" stroke="#0f172a" stroke-width="3.2"/><line x1="92" y1="224" x2="192" y2="324" stroke="#0f172a" stroke-width="2.2"/><line x1="192" y1="224" x2="92" y2="324" stroke="#0f172a" stroke-width="2.2"/></g>
        <g class="lab-pl"><polygon points="304,175 404,175 354,50" fill="#fdba74" stroke="#0f172a" stroke-width="3.2"/></g>
      </g>
      <circle cx="270" cy="190" r="5" fill="#be123c"/>
      <text x="278" y="182" font-size="14" font-weight="800" fill="#be123c">O</text>
      <text x="30" y="38" font-size="18" font-weight="800" fill="#1d4ed8">P.V.</text>
      <text x="480" y="38" font-size="18" font-weight="800" fill="#c2410c">P.L.</text>
      <text x="34" y="216" font-size="18" font-weight="800" fill="#047857">P.O.</text>
      <text x="34" y="184" font-size="12" font-weight="800" fill="#be123c">L.T.</text>
    </svg>
  </div>
</div>

<!--
Nota per l'insegnante:
Slide interattiva! Esporta in HTML per usarla dal vivo sulla LIM: spegni prima P.O. e P.L., mostra solo il P.V., poi chiedi ai ragazzi di prevedere come sarà il P.O. prima di accenderlo con un clic!
-->

---

<div class="kicker">8 · Come non sbagliare le misure</div>
<h1>Il segreto delle «autostrade» (linee di proiezione)</h1>

<div class="grid-2-wide">
  <div style="display:flex; flex-direction:column; gap:14px;">
    <div class="card card-pv">
      <strong>1. Dal P.V. al P.O. (verticale)</strong><br>
      <span class="small">Le linee scendono dritte: la <strong>Larghezza</strong> è la stessa!</span>
    </div>
    <div class="card card-pl">
      <strong>2. Dal P.V. al P.L. (orizzontale)</strong><br>
      <span class="small">Le linee vanno dritte a destra: l'<strong>Altezza</strong> è la stessa!</span>
    </div>
    <div class="card card-po">
      <strong>3. Dal P.O. al P.L. (con il compasso!)</strong><br>
      <span class="small">Orizzontale fino all'asse verticale → <strong>arco puntato in O</strong> fino alla L.T. → verticale su nel P.L. (In alternativa: squadra a <strong>45°</strong>!).</span>
    </div>
  </div>
  <div class="svg-box" style="padding:18px;">
    <svg viewBox="0 0 320 270" width="330" xmlns="http://www.w3.org/2000/svg">
      <line x1="15" y1="138" x2="305" y2="138" stroke="#be123c" stroke-width="3"/>
      <line x1="160" y1="15" x2="160" y2="255" stroke="#334155" stroke-width="2"/>
      <rect x="45" y="55" width="75" height="65" fill="#dbeafe" stroke="#1d4ed8" stroke-width="2.5"/>
      <rect x="45" y="165" width="75" height="55" fill="#d1fae5" stroke="#047857" stroke-width="2.5"/>
      <rect x="187" y="55" width="55" height="65" fill="#ffedd5" stroke="#c2410c" stroke-width="2.5"/>
      <line x1="45" y1="120" x2="45" y2="165" stroke="#1d4ed8" stroke-width="2.5" stroke-dasharray="5 3"/>
      <line x1="120" y1="120" x2="120" y2="165" stroke="#1d4ed8" stroke-width="2.5" stroke-dasharray="5 3"/>
      <line x1="120" y1="55" x2="187" y2="55" stroke="#c2410c" stroke-width="2.5" stroke-dasharray="5 3"/>
      <line x1="120" y1="120" x2="187" y2="120" stroke="#c2410c" stroke-width="2.5" stroke-dasharray="5 3"/>
      <line x1="120" y1="165" x2="160" y2="165" stroke="#047857" stroke-width="2.5"/>
      <line x1="120" y1="220" x2="160" y2="220" stroke="#047857" stroke-width="2.5"/>
      <path d="M 160,165 A 27,27 0 0,0 187,138" fill="none" stroke="#047857" stroke-width="2.5"/>
      <path d="M 160,220 A 82,82 0 0,0 242,138" fill="none" stroke="#047857" stroke-width="2.5"/>
      <line x1="187" y1="138" x2="187" y2="120" stroke="#047857" stroke-width="2.5" stroke-dasharray="4 3"/>
      <line x1="242" y1="138" x2="242" y2="120" stroke="#047857" stroke-width="2.5" stroke-dasharray="4 3"/>
      <circle cx="160" cy="138" r="5" fill="#be123c"/>
      <text x="82" y="92" font-size="16" font-weight="800" fill="#1d4ed8" text-anchor="middle">P.V.</text>
      <text x="82" y="198" font-size="16" font-weight="800" fill="#047857" text-anchor="middle">P.O.</text>
      <text x="214" y="92" font-size="16" font-weight="800" fill="#c2410c" text-anchor="middle">P.L.</text>
      <text x="256" y="232" font-size="13" font-weight="800" fill="#047857" text-anchor="middle">centro in O</text>
      <text x="28" y="34" font-size="12" font-weight="700" fill="#475569">Usa sempre</text>
      <text x="28" y="48" font-size="12" font-weight="700" fill="#475569">le 2 squadre!</text>
    </svg>
    <div style="margin-top:8px; font-size:16px; color:#334155;">
      <strong>Le 2 matite:</strong> <code>2H</code> (leggera) per le linee di proiezione · <code>HB</code> (scura) per l'oggetto finito!
    </div>
  </div>
</div>

<!--
Nota per l'insegnante:
Ricorda la regola d'oro: non misurare due volte la stessa cosa con il righello! Basta riportarla con le linee di proiezione e il compasso.
-->

---

<div class="kicker">9 · La grammatica delle linee</div>
<h1>E se giriamo il gradino? Gli spigoli nascosti!</h1>

<div class="grid-2-right">
  <div>
    <div class="svg-box" style="margin-bottom:12px;">
      <svg viewBox="0 0 210 172" width="250" xmlns="http://www.w3.org/2000/svg">
        <text x="105" y="16" font-size="13" font-weight="800" fill="#be123c" text-anchor="middle">ORA LA TORRE È A SINISTRA!</text>
        <polygon points="22,128 62,152 62,80 22,56" fill="#fb923c" stroke="#0f172a" stroke-width="2"/>
        <polygon points="22,56 74,38 114,62 62,80" fill="#34d399" stroke="#0f172a" stroke-width="2"/>
        <polygon points="74,74 126,56 166,80 114,98" fill="#6ee7b7" stroke="#0f172a" stroke-width="2"/>
        <polygon points="62,152 166,116 166,80 114,98 114,62 62,80" fill="#60a5fa" stroke="#0f172a" stroke-width="2"/>
        <line x1="22" y1="92" x2="62" y2="116" stroke="#be123c" stroke-width="2.5" stroke-dasharray="5 4"/>
        <text x="14" y="114" font-size="18" font-weight="800" fill="#be123c">→</text>
        <text x="105" y="166" font-size="12" fill="#475569" text-anchor="middle">Da sinistra la torre copre il gradino!</text>
      </svg>
    </div>
    <div class="svg-box" style="padding:10px;">
      <svg viewBox="0 0 240 120" width="245" xmlns="http://www.w3.org/2000/svg">
        <text x="120" y="16" font-size="13" font-weight="800" fill="#c2410c" text-anchor="middle">COSA SI VEDE SUL P.L.?</text>
        <rect x="82" y="26" width="76" height="82" fill="#fdba74" stroke="#0f172a" stroke-width="3"/>
        <line x1="82" y1="67" x2="158" y2="67" stroke="#be123c" stroke-width="2.8" stroke-dasharray="7 5"/>
        <text x="195" y="62" font-size="11" font-weight="800" fill="#be123c" text-anchor="middle">spigolo</text>
        <text x="195" y="75" font-size="11" font-weight="800" fill="#be123c" text-anchor="middle">nascosto!</text>
      </svg>
    </div>
  </div>
  <div>
    <h2 style="margin-bottom:12px;">I 3 tipi di linea da ricordare:</h2>
    <table class="lines-tbl">
      <thead>
        <tr>
          <th style="width:32%;">Segno</th>
          <th style="width:28%;">Nome</th>
          <th>Quando si usa</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><svg viewBox="0 0 110 20" width="110"><line x1="6" y1="10" x2="104" y2="10" stroke="#0f172a" stroke-width="4.5"/></svg></td>
          <td><strong>Continua spessa</strong><br><span class="small" style="font-size:14px;">(matita HB)</span></td>
          <td>Spigoli e contorni <strong>che si vedono</strong></td>
        </tr>
        <tr>
          <td><svg viewBox="0 0 110 20" width="110"><line x1="6" y1="10" x2="104" y2="10" stroke="#64748b" stroke-width="1.6"/></svg></td>
          <td><strong>Continua fine</strong><br><span class="small" style="font-size:14px;">(matita 2H)</span></td>
          <td>Linee di proiezione e archi di compasso</td>
        </tr>
        <tr>
          <td><svg viewBox="0 0 110 20" width="110"><line x1="6" y1="10" x2="104" y2="10" stroke="#be123c" stroke-width="2.8" stroke-dasharray="10 6"/></svg></td>
          <td><strong>Tratteggiata</strong><br><span class="small" style="font-size:14px;">(matita HB fine)</span></td>
          <td>Spigoli <strong>nascosti</strong> dietro una faccia!</td>
        </tr>
      </tbody>
    </table>
    <div class="callout" style="font-size:18px;">
      Lo spigolo c'è anche se non lo vedo: la <strong>linea tratteggiata</strong> è come avere la vista a raggi X!
    </div>
  </div>
</div>

<!--
Nota per l'insegnante:
Confronta questa slide con la slide 7! È lo stesso identico oggetto girato al contrario: nel P.L. non cambiano né la forma esterna né l'altezza del gradino, ma la linea centrale diventa tratteggiata perché la torre alta ci sta davanti.
-->

---

<div class="kicker">10 · Nel mondo reale</div>
<h1>A cosa servono le proiezioni ortogonali?</h1>

<div class="grid-4" style="margin-top:16px;">
  <div class="card card-pv" style="display:flex; gap:16px; align-items:center;">
    <svg viewBox="0 0 64 64" width="60" style="flex-shrink:0;" xmlns="http://www.w3.org/2000/svg">
      <polygon points="8,30 32,12 56,30" fill="#93c5fd" stroke="#1d4ed8" stroke-width="3"/>
      <rect x="14" y="30" width="36" height="26" fill="#ffffff" stroke="#1d4ed8" stroke-width="3"/>
      <rect x="27" y="40" width="10" height="16" fill="#1d4ed8"/>
    </svg>
    <div>
      <h2 style="font-size:23px; margin-bottom:4px;">Architettura</h2>
      <p class="small" style="margin:0;">Piantine, facciate e progetti di case, scuole e palazzi (il P.O. è la <strong>pianta</strong>!).</p>
    </div>
  </div>
  <div class="card card-po" style="display:flex; gap:16px; align-items:center;">
    <svg viewBox="0 0 64 64" width="60" style="flex-shrink:0;" xmlns="http://www.w3.org/2000/svg">
      <rect x="10" y="22" width="44" height="26" rx="4" fill="#6ee7b7" stroke="#047857" stroke-width="3"/>
      <rect x="16" y="14" width="10" height="8" rx="2" fill="#34d399" stroke="#047857" stroke-width="2.5"/>
      <rect x="38" y="14" width="10" height="8" rx="2" fill="#34d399" stroke="#047857" stroke-width="2.5"/>
    </svg>
    <div>
      <h2 style="font-size:23px; margin-bottom:4px;">LEGO e mobili</h2>
      <p class="small" style="margin:0;">Le istruzioni per montare una libreria o un set LEGO usano viste dall'alto e di fronte.</p>
    </div>
  </div>
  <div class="card card-pl" style="display:flex; gap:16px; align-items:center;">
    <svg viewBox="0 0 64 64" width="60" style="flex-shrink:0;" xmlns="http://www.w3.org/2000/svg">
      <circle cx="32" cy="32" r="20" fill="#fed7aa" stroke="#c2410c" stroke-width="3"/>
      <circle cx="32" cy="32" r="8" fill="#ffffff" stroke="#c2410c" stroke-width="3"/>
      <line x1="32" y1="6" x2="32" y2="12" stroke="#c2410c" stroke-width="4"/>
      <line x1="32" y1="52" x2="32" y2="58" stroke="#c2410c" stroke-width="4"/>
      <line x1="6" y1="32" x2="12" y2="32" stroke="#c2410c" stroke-width="4"/>
      <line x1="52" y1="32" x2="58" y2="32" stroke="#c2410c" stroke-width="4"/>
    </svg>
    <div>
      <h2 style="font-size:23px; margin-bottom:4px;">Meccanica e auto</h2>
      <p class="small" style="margin:0;">Ogni bullone, ruota o parte di bici viene disegnato con le misure esatte prima di essere costruito.</p>
    </div>
  </div>
  <div class="card" style="background:#f5f3ff; border-color:#c4b5fd; border-left:6px solid #7c3aed; display:flex; gap:16px; align-items:center;">
    <svg viewBox="0 0 64 64" width="60" style="flex-shrink:0;" xmlns="http://www.w3.org/2000/svg">
      <polygon points="32,8 54,20 54,44 32,56 10,44 10,20" fill="#ddd6fe" stroke="#6d28d9" stroke-width="3"/>
      <polyline points="10,20 32,32 54,20" fill="none" stroke="#6d28d9" stroke-width="2.5"/>
      <line x1="32" y1="32" x2="32" y2="56" stroke="#6d28d9" stroke-width="2.5"/>
    </svg>
    <div>
      <h2 style="font-size:23px; margin-bottom:4px;">Stampa 3D e CAD</h2>
      <p class="small" style="margin:0;">I programmi come Tinkercad o Blender hanno proprio le viste <em>Top</em>, <em>Front</em> e <em>Side</em>!</p>
    </div>
  </div>
</div>

<!--
Nota per l'insegnante:
Chiedi se qualcuno ha mai usato Minecraft, Tinkercad o montato mobili con le istruzioni: in tutti quei casi si usano viste ortogonali.
-->

---

<div class="kicker">11 · Mettiamoci alla prova!</div>
<h1>Sfida lampo: indovina l'oggetto 3D</h1>

<div class="grid-3" style="margin-top:4px;">
  <div class="quiz-card" style="padding:12px;">
    <div class="quiz-badge">OGGETTO A</div>
    <svg viewBox="0 0 220 190" width="190" xmlns="http://www.w3.org/2000/svg">
      <line x1="8" y1="96" x2="212" y2="96" stroke="#be123c" stroke-width="2.5"/>
      <line x1="110" y1="8" x2="110" y2="182" stroke="#475569" stroke-width="1.5"/>
      <rect x="30" y="22" width="54" height="60" fill="#93c5fd" stroke="#0f172a" stroke-width="2.8"/>
      <rect x="136" y="22" width="54" height="60" fill="#fdba74" stroke="#0f172a" stroke-width="2.8"/>
      <circle cx="57" cy="140" r="26" fill="#6ee7b7" stroke="#0f172a" stroke-width="2.8"/>
      <text x="16" y="20" font-size="11" font-weight="800" fill="#1d4ed8">P.V.</text>
      <text x="180" y="20" font-size="11" font-weight="800" fill="#c2410c">P.L.</text>
      <text x="16" y="116" font-size="11" font-weight="800" fill="#047857">P.O.</text>
      <text x="163" y="146" font-size="22" font-weight="800" fill="#cbd5e1" text-anchor="middle">?</text>
    </svg>
    <div class="quiz-opts" data-quiz="a" data-ans="cilindro">
      <button type="button" class="quiz-btn" data-val="cubo">Cubo</button>
      <button type="button" class="quiz-btn" data-val="cilindro">Cilindro</button>
      <button type="button" class="quiz-btn" data-val="cono">Cono</button>
    </div>
    <div class="quiz-fb" id="fb-a">Scegli una risposta!</div>
  </div>
  <div class="quiz-card" style="padding:12px;">
    <div class="quiz-badge">OGGETTO B</div>
    <svg viewBox="0 0 220 190" width="190" xmlns="http://www.w3.org/2000/svg">
      <line x1="8" y1="96" x2="212" y2="96" stroke="#be123c" stroke-width="2.5"/>
      <line x1="110" y1="8" x2="110" y2="182" stroke="#475569" stroke-width="1.5"/>
      <polygon points="30,82 84,82 57,22" fill="#93c5fd" stroke="#0f172a" stroke-width="2.8"/>
      <polygon points="136,82 190,82 163,22" fill="#fdba74" stroke="#0f172a" stroke-width="2.8"/>
      <circle cx="57" cy="140" r="26" fill="#6ee7b7" stroke="#0f172a" stroke-width="2.8"/>
      <circle cx="57" cy="140" r="3" fill="#0f172a"/>
      <text x="16" y="20" font-size="11" font-weight="800" fill="#1d4ed8">P.V.</text>
      <text x="180" y="20" font-size="11" font-weight="800" fill="#c2410c">P.L.</text>
      <text x="16" y="116" font-size="11" font-weight="800" fill="#047857">P.O.</text>
      <text x="163" y="146" font-size="22" font-weight="800" fill="#cbd5e1" text-anchor="middle">?</text>
    </svg>
    <div class="quiz-opts" data-quiz="b" data-ans="cono">
      <button type="button" class="quiz-btn" data-val="cono">Cono</button>
      <button type="button" class="quiz-btn" data-val="cilindro">Cilindro</button>
      <button type="button" class="quiz-btn" data-val="piramide">Piramide</button>
    </div>
    <div class="quiz-fb" id="fb-b">Scegli una risposta!</div>
  </div>
  <div class="quiz-card" style="padding:12px;">
    <div class="quiz-badge">OGGETTO C</div>
    <svg viewBox="0 0 220 190" width="190" xmlns="http://www.w3.org/2000/svg">
      <line x1="8" y1="96" x2="212" y2="96" stroke="#be123c" stroke-width="2.5"/>
      <line x1="110" y1="8" x2="110" y2="182" stroke="#475569" stroke-width="1.5"/>
      <polygon points="30,82 84,82 57,22" fill="#93c5fd" stroke="#0f172a" stroke-width="2.8"/>
      <polygon points="136,82 190,82 163,22" fill="#fdba74" stroke="#0f172a" stroke-width="2.8"/>
      <rect x="31" y="114" width="52" height="52" fill="#6ee7b7" stroke="#0f172a" stroke-width="2.8"/>
      <line x1="31" y1="114" x2="83" y2="166" stroke="#0f172a" stroke-width="2"/>
      <line x1="83" y1="114" x2="31" y2="166" stroke="#0f172a" stroke-width="2"/>
      <text x="16" y="20" font-size="11" font-weight="800" fill="#1d4ed8">P.V.</text>
      <text x="180" y="20" font-size="11" font-weight="800" fill="#c2410c">P.L.</text>
      <text x="16" y="116" font-size="11" font-weight="800" fill="#047857">P.O.</text>
      <text x="163" y="146" font-size="22" font-weight="800" fill="#cbd5e1" text-anchor="middle">?</text>
    </svg>
    <div class="quiz-opts" data-quiz="c" data-ans="piramide">
      <button type="button" class="quiz-btn" data-val="cubo">Cubo</button>
      <button type="button" class="quiz-btn" data-val="cono">Cono</button>
      <button type="button" class="quiz-btn" data-val="piramide">Piramide</button>
    </div>
    <div class="quiz-fb" id="fb-c">Scegli una risposta!</div>
  </div>
</div>

<div class="quiz-bar">
  <div><strong>Punteggio in classe:</strong> <span id="quiz-score">0</span> / 3 &nbsp;·&nbsp; <span class="small" style="font-size:15px;">(Indizio: guarda sempre la base sul P.O.!)</span></div>
  <button type="button" class="btn-opt" id="quiz-reset" style="font-size:14px; padding:5px 12px;">Ricomincia</button>
</div>

<!--
Nota per l'insegnante:
Lascia 1 minuto di discussione tra vicini di banco! Chiedi anche: "Che differenza c'è tra il P.V. di B e quello di C? È uguale! Ecco perché serve il P.O.!".
-->

---

<div class="kicker">12 · Soluzioni e ripasso</div>
<h1>Ecco gli oggetti… e le 4 regole d'oro!</h1>

<div class="grid-3" style="margin-bottom:18px;">
  <div class="card" style="text-align:center; padding:14px;">
    <svg viewBox="0 0 120 96" width="110" xmlns="http://www.w3.org/2000/svg">
      <path d="M 30,22 L 30,76 A 30,10 0 0,0 90,76 L 90,22 Z" fill="#60a5fa" stroke="#0f172a" stroke-width="2.2"/>
      <ellipse cx="60" cy="22" rx="30" ry="10" fill="#6ee7b7" stroke="#0f172a" stroke-width="2.2"/>
    </svg>
    <div style="font-size:21px; font-weight:800; color:#1d4ed8;">A · Cilindro</div>
    <div class="small" style="font-size:15px;">(come una lattina)</div>
  </div>
  <div class="card" style="text-align:center; padding:14px;">
    <svg viewBox="0 0 120 96" width="110" xmlns="http://www.w3.org/2000/svg">
      <path d="M 28,74 A 32,10 0 0,0 92,74 L 60,12 Z" fill="#fdba74" stroke="#0f172a" stroke-width="2.2"/>
      <path d="M 28,74 A 32,10 0 0,1 92,74" fill="none" stroke="#0f172a" stroke-width="1.4" stroke-dasharray="4 3"/>
    </svg>
    <div style="font-size:21px; font-weight:800; color:#c2410c;">B · Cono</div>
    <div class="small" style="font-size:15px;">(come un gelato)</div>
  </div>
  <div class="card" style="text-align:center; padding:14px;">
    <svg viewBox="0 0 120 96" width="110" xmlns="http://www.w3.org/2000/svg">
      <polygon points="22,70 64,84 60,12" fill="#60a5fa" stroke="#0f172a" stroke-width="2.2"/>
      <polygon points="64,84 98,64 60,12" fill="#fb923c" stroke="#0f172a" stroke-width="2.2"/>
    </svg>
    <div style="font-size:21px; font-weight:800; color:#047857;">C · Piramide</div>
    <div class="small" style="font-size:15px;">(a base quadrata!)</div>
  </div>
</div>

<div class="grid-4">
  <div class="card card-pv" style="padding:12px 16px; font-size:18px;"><strong>1. Posizioni fisse:</strong> P.V. alto sx · P.L. alto dx · P.O. basso sx.</div>
  <div class="card card-po" style="padding:12px 16px; font-size:18px;"><strong>2. Allineati!</strong> Usa squadre e compasso puntato in <strong>O</strong>.</div>
  <div class="card card-pl" style="padding:12px 16px; font-size:18px;"><strong>3. Due pressioni:</strong> fine (<code>2H</code>) per costruire, spessa (<code>HB</code>) per finire.</div>
  <div class="card card-lt" style="padding:12px 16px; font-size:18px;"><strong>4. Nascosti:</strong> ciò che è coperto va disegnato <strong>tratteggiato</strong>.</div>
</div>

<!--
Nota per l'insegnante:
Fai notare come B e C abbiano la stessa vista frontale (triangolo) e laterale (triangolo): solo il P.O. rivela se la base è un cerchio o un quadrato!
-->

---

<!-- _class: closing -->
<!-- _paginate: false -->

<div class="cover-tag" style="margin-bottom:14px;">MISSIONE PRATICA · 10 MINUTI</div>
<h1>Tocca a te: il tuo primo schizzo!</h1>
<p style="font-size:23px; color:#e2e8f0; margin-bottom:24px;">Scegli un oggetto semplice dal tuo astuccio (una <strong>gomma</strong>, un <strong>temperamatite</strong> o un <strong>mattoncino LEGO 2×4</strong>).</p>

<div class="grid-3">
  <div class="step-card">
    <div class="step-num">1</div>
    <h2 style="color:#ffffff; font-size:22px;">Dividi il foglio</h2>
    <p style="font-size:18px; color:#cbd5e1; margin:0;">Disegna una croce al centro del quaderno e scrivi <strong>P.V.</strong>, <strong>P.L.</strong>, <strong>P.O.</strong> e <strong>L.T.</strong></p>
  </div>
  <div class="step-card">
    <div class="step-num" style="background:#34d399;">2</div>
    <h2 style="color:#ffffff; font-size:22px;">Osserva da 3 lati</h2>
    <p style="font-size:18px; color:#cbd5e1; margin:0;">Mettilo sul banco e guardalo bene <strong>di fronte</strong>, <strong>dall'alto</strong> e <strong>da sinistra</strong>.</p>
  </div>
  <div class="step-card">
    <div class="step-num" style="background:#fb923c;">3</div>
    <h2 style="color:#ffffff; font-size:22px;">Disegna le 3 viste</h2>
    <p style="font-size:18px; color:#cbd5e1; margin:0;">Controlla che gli spigoli restino <strong>allineati</strong> tra P.V., P.O. e P.L.!</p>
  </div>
</div>

<p style="margin-top:28px; font-size:20px; color:#a7f3d0; font-weight:700;">Prossima lezione: la prima tavola tecnica con squadre e compasso! 📐</p>

<!--
Nota per l'insegnante:
Per chi finisce prima: sfida bonus! Scambia lo schizzo con il compagno senza dirgli che oggetto hai scelto e vedi se riesce a indovinarlo dalle 3 viste.
-->
<script>
(function() {
  function initInteractive() {
    var obj = 'step1';
    var rib = 'comp';
    var layers = { pv: true, po: true, pl: true, rays: true };
    var infos = {
      step1: '<strong>Gradino classico:</strong> tutti gli spigoli sono in vista. Prova a passare a <em>Gradino girato</em> per vedere cosa succede sul P.L.!',
      step2: '<strong>Gradino girato:</strong> ora da sinistra la torre alta copre il gradino basso: sul P.L. compare la <strong>linea tratteggiata rossa</strong>!',
      pyr: '<strong>Piramide a base quadrata:</strong> sul P.O. vedi le <strong>diagonali (×)</strong> degli spigoli che salgono fino al vertice!'
    };
    function renderLab() {
      var s1 = document.getElementById('lab-obj-step1');
      var s2 = document.getElementById('lab-obj-step2');
      var sp = document.getElementById('lab-obj-pyr');
      var rs = document.getElementById('lab-rays-step');
      var rp = document.getElementById('lab-rays-pyr');
      if (!s1 || !s2 || !sp) return;
      s1.style.display = (obj === 'step1') ? '' : 'none';
      s2.style.display = (obj === 'step2') ? '' : 'none';
      sp.style.display = (obj === 'pyr') ? '' : 'none';
      if (rs) rs.style.display = (layers.rays && obj !== 'pyr') ? '' : 'none';
      if (rp) rp.style.display = (layers.rays && obj === 'pyr') ? '' : 'none';
      ['comp', '45'].forEach(function(m) {
        var cs = document.getElementById('lab-rib-' + m + '-step');
        var cp = document.getElementById('lab-rib-' + m + '-pyr');
        var show = (rib === m || (rib === 'deg45' && m === '45'));
        if (cs) cs.style.display = show ? '' : 'none';
        if (cp) cp.style.display = show ? '' : 'none';
      });
      ['pv', 'po', 'pl'].forEach(function(l) {
        var els = document.querySelectorAll('.lab-' + l);
        for (var i = 0; i < els.length; i++) {
          els[i].style.display = layers[l] ? '' : 'none';
        }
      });
      var infoEl = document.getElementById('lab-info');
      if (infoEl) {
        var extra = (rib === 'deg45') ? ' <em>(Metodo con squadra a 45°)</em>' : '';
        infoEl.innerHTML = infos[obj] + extra;
      }
    }
    var objBtns = document.querySelectorAll('[data-lab-obj]');
    for (var i = 0; i < objBtns.length; i++) {
      objBtns[i].addEventListener('click', function() {
        obj = this.getAttribute('data-lab-obj');
        for (var j = 0; j < objBtns.length; j++) objBtns[j].classList.remove('active');
        this.classList.add('active');
        renderLab();
      });
    }
    var layerBtns = document.querySelectorAll('[data-lab-layer]');
    for (var i = 0; i < layerBtns.length; i++) {
      layerBtns[i].addEventListener('click', function() {
        var l = this.getAttribute('data-lab-layer');
        layers[l] = !layers[l];
        var cls = (l === 'rays') ? 'active' : ('active-' + l);
        this.classList.toggle(cls, layers[l]);
        renderLab();
      });
    }
    var ribBtns = document.querySelectorAll('[data-lab-rib]');
    for (var i = 0; i < ribBtns.length; i++) {
      ribBtns[i].addEventListener('click', function() {
        rib = this.getAttribute('data-lab-rib');
        for (var j = 0; j < ribBtns.length; j++) ribBtns[j].classList.remove('active');
        this.classList.add('active');
        renderLab();
      });
    }
    var solved = { a: false, b: false, c: false };
    var hints = {
      a: 'Guarda il P.O.: è un cerchio, quindi ha base tonda!',
      b: 'Guarda P.V. e P.O.: punta in alto e base circolare!',
      c: 'Guarda il P.O.: la base è un quadrato con le diagonali!'
    };
    function updateScore() {
      var n = (solved.a ? 1 : 0) + (solved.b ? 1 : 0) + (solved.c ? 1 : 0);
      var sc = document.getElementById('quiz-score');
      if (sc) sc.textContent = String(n);
    }
    var qGroups = document.querySelectorAll('[data-quiz]');
    for (var i = 0; i < qGroups.length; i++) {
      (function(grp) {
        var qid = grp.getAttribute('data-quiz');
        var ans = grp.getAttribute('data-ans');
        var btns = grp.querySelectorAll('.quiz-btn');
        for (var k = 0; k < btns.length; k++) {
          btns[k].addEventListener('click', function() {
            var val = this.getAttribute('data-val');
            var fb = document.getElementById('fb-' + qid);
            for (var m = 0; m < btns.length; m++) btns[m].classList.remove('ok', 'ko');
            if (val === ans) {
              this.classList.add('ok');
              solved[qid] = true;
              if (fb) { fb.textContent = 'Esatto! Ottimo colpo d\'occhio!'; fb.style.color = '#047857'; }
            } else {
              this.classList.add('ko');
              if (fb) { fb.textContent = hints[qid]; fb.style.color = '#be123c'; }
            }
            updateScore();
          });
        }
      })(qGroups[i]);
    }
    var resetBtn = document.getElementById('quiz-reset');
    if (resetBtn) {
      resetBtn.addEventListener('click', function() {
        solved = { a: false, b: false, c: false };
        var allB = document.querySelectorAll('.quiz-btn');
        for (var i = 0; i < allB.length; i++) allB[i].classList.remove('ok', 'ko');
        ['a', 'b', 'c'].forEach(function(id) {
          var fb = document.getElementById('fb-' + id);
          if (fb) { fb.textContent = 'Scegli una risposta!'; fb.style.color = '#475569'; }
        });
        updateScore();
      });
    }
    renderLab();
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initInteractive);
  } else {
    initInteractive();
  }
})();
</script>
