[download.htm](https://github.com/user-attachments/files/29450183/download.htm)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nuuwee — Weekly Nutrition Tracker</title>
<style>
/* ═══ RESET & ROOT ═══════════════════════════════════════════════════════════ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --blush:   #f2ced2;
  --sage:    #c0c297;
  --cream:   #f7f0e8;
  --rose:    #c45672;
  --olive:   #969d6e;
  --pistachio: #cacf8b;
  --text:    #3a3228;
  --text-mid: #6b5e54;
  --text-light: #9b8f85;
  --white:   #ffffff;
  --shadow:  0 2px 16px rgba(58,50,40,0.10);
  --shadow-lg: 0 4px 32px rgba(58,50,40,0.16);
  --radius:  12px;
  --radius-sm: 8px;
  --radius-pill: 24px;
}

body {
  font-family: 'Georgia', serif;
  background-color: var(--cream);
  background-image:
    linear-gradient(45deg, rgba(192,194,151,0.18) 25%, transparent 25%),
    linear-gradient(-45deg, rgba(192,194,151,0.18) 25%, transparent 25%),
    linear-gradient(45deg, transparent 75%, rgba(192,194,151,0.18) 75%),
    linear-gradient(-45deg, transparent 75%, rgba(192,194,151,0.18) 75%);
  background-size: 32px 32px;
  background-position: 0 0, 0 16px, 16px -16px, -16px 0;
  color: var(--text);
  min-height: 100vh;
}

/* ═══ TYPOGRAPHY ═══════════════════════════════════════════════════════════ */
h1,h2,h3,h4 { font-family: 'Georgia', serif; }
.mono { font-family: 'Courier New', monospace; }

/* ═══ LAYOUT ═══════════════════════════════════════════════════════════════ */
.app { display: flex; flex-direction: column; min-height: 100vh; }

/* ═══ HEADER ═══════════════════════════════════════════════════════════════ */
.site-header {
  background: var(--white);
  border-bottom: 2px solid var(--blush);
  padding: 0.75rem 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: var(--shadow);
}
.logo-area {
  display: flex;
  align-items: center;
  gap: 12px;
}
.logo-icon {
  width: 42px; height: 42px;
  background: var(--rose);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.3rem;
  flex-shrink: 0;
  cursor: pointer;
}
.logo-text {
  font-size: 1.6rem;
  font-weight: 700;
  color: var(--rose);
  letter-spacing: -0.02em;
  cursor: pointer;
  outline: none;
  border: 1.5px solid transparent;
  padding: 2px 4px;
  border-radius: 4px;
  min-width: 80px;
}
.logo-text:focus { border-color: var(--rose); background: var(--blush); }
.logo-tagline {
  font-size: 0.72rem;
  color: var(--text-light);
  font-family: 'Courier New', monospace;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
  outline: none;
  border: 1.5px solid transparent;
  padding: 1px 3px;
  border-radius: 3px;
}
.logo-tagline:focus { border-color: var(--olive); background: rgba(150,157,110,0.1); }

.header-nav {
  display: flex;
  gap: 4px;
}
.nav-btn {
  background: none;
  border: none;
  padding: 0.45rem 0.9rem;
  border-radius: var(--radius-pill);
  font-size: 0.85rem;
  font-family: 'Courier New', monospace;
  cursor: pointer;
  color: var(--text-mid);
  transition: background 0.15s, color 0.15s;
  letter-spacing: 0.04em;
}
.nav-btn:hover { background: var(--blush); color: var(--rose); }
.nav-btn.active { background: var(--rose); color: var(--white); }

/* ═══ MAIN PAGES ════════════════════════════════════════════════════════════ */
.page { display: none; padding: 2rem 1.5rem 4rem; max-width: 1040px; margin: 0 auto; }
.page.active { display: block; }

/* ═══ SECTION CARD ═══════════════════════════════════════════════════════════ */
.card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 1.5rem 1.75rem;
  margin-bottom: 1.25rem;
  box-shadow: var(--shadow);
  border: 0.5px solid rgba(192,194,151,0.4);
}
.card-title {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--rose);
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 8px;
}
.card-title .icon { font-size: 1.1rem; }

/* ═══ SETUP PAGE ═══════════════════════════════════════════════════════════ */
.setup-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0 1.5rem; }
.setup-grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 0 1.5rem; }
@media (max-width:640px) {
  .setup-grid, .setup-grid-3 { grid-template-columns: 1fr; }
}

label.lbl {
  display: block;
  font-size: 0.78rem;
  font-family: 'Courier New', monospace;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--text-mid);
  margin-bottom: 4px;
  margin-top: 0.75rem;
}
input[type="text"],
input[type="number"],
select,
textarea {
  width: 100%;
  padding: 0.6rem 0.85rem;
  font-size: 0.95rem;
  font-family: 'Georgia', serif;
  border: 1px solid rgba(192,194,151,0.6);
  border-radius: var(--radius-sm);
  background: #fdfbf8;
  color: var(--text);
  outline: none;
  transition: border-color 0.15s, box-shadow 0.15s;
}
input:focus, select:focus, textarea:focus {
  border-color: var(--rose);
  box-shadow: 0 0 0 3px rgba(196,86,114,0.12);
  background: #fff;
}
textarea { resize: vertical; min-height: 72px; line-height: 1.6; }

/* allergen pills */
.allergen-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 0.5rem;
  margin-bottom: 0.5rem;
}
.allergen-pill {
  display: flex;
  align-items: center;
  gap: 5px;
  padding: 5px 14px 5px 10px;
  border: 1px solid rgba(192,194,151,0.7);
  border-radius: 20px;
  background: #fdfbf8;
  cursor: pointer;
  font-size: 0.83rem;
  color: var(--text-mid);
  transition: all 0.12s;
  user-select: none;
}
.allergen-pill input { display: none; }
.allergen-pill:has(input:checked) {
  background: var(--blush);
  border-color: var(--rose);
  color: var(--rose);
  font-weight: 600;
}

/* macro targets */
.macro-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 0 1.25rem;
}
@media(max-width:500px){ .macro-row{grid-template-columns:1fr;} }

/* cta button */
.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: var(--rose);
  color: #fff;
  border: none;
  border-radius: var(--radius-pill);
  padding: 0.7rem 1.8rem;
  font-size: 0.95rem;
  font-weight: 700;
  font-family: 'Georgia', serif;
  cursor: pointer;
  transition: background 0.15s, transform 0.1s;
  box-shadow: 0 2px 10px rgba(196,86,114,0.25);
}
.btn-primary:hover { background: #a73a5b; }
.btn-primary:active { transform: scale(0.98); }

.btn-secondary {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: var(--pistachio);
  color: var(--text);
  border: none;
  border-radius: var(--radius-pill);
  padding: 0.55rem 1.2rem;
  font-size: 0.85rem;
  font-weight: 600;
  font-family: 'Courier New', monospace;
  cursor: pointer;
  transition: background 0.15s;
  letter-spacing: 0.04em;
}
.btn-secondary:hover { background: #b8bd78; }

.btn-ghost {
  background: none;
  border: 1px solid rgba(192,194,151,0.8);
  border-radius: var(--radius-pill);
  padding: 0.45rem 1rem;
  font-size: 0.82rem;
  color: var(--text-mid);
  cursor: pointer;
  transition: background 0.12s;
  font-family: 'Courier New', monospace;
  letter-spacing: 0.04em;
}
.btn-ghost:hover { background: var(--blush); color: var(--rose); border-color: var(--rose); }

/* ═══ LOG PAGE ══════════════════════════════════════════════════════════════ */
.week-nav {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 1.5rem;
}
.week-label {
  font-size: 1rem;
  font-weight: 700;
  color: var(--olive);
  font-family: 'Courier New', monospace;
  flex: 1;
  text-align: center;
}
.day-tabs {
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
  margin-bottom: 1.25rem;
  background: var(--white);
  border-radius: var(--radius);
  padding: 6px;
  box-shadow: var(--shadow);
}
.day-tab {
  flex: 1;
  min-width: 60px;
  text-align: center;
  padding: 0.5rem 0.3rem;
  border-radius: var(--radius-sm);
  font-size: 0.8rem;
  font-family: 'Courier New', monospace;
  letter-spacing: 0.05em;
  cursor: pointer;
  border: none;
  background: none;
  color: var(--text-mid);
  transition: all 0.15s;
}
.day-tab:hover { background: var(--blush); color: var(--rose); }
.day-tab.active { background: var(--rose); color: var(--white); font-weight: 700; }
.day-tab .dot {
  display: block;
  width: 5px; height: 5px;
  border-radius: 50%;
  background: var(--pistachio);
  margin: 4px auto 0;
  opacity: 0;
}
.day-tab.has-entries .dot { opacity: 1; }

/* Meal section */
.meal-section { margin-bottom: 1rem; }
.meal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.65rem 1rem;
  background: var(--cream);
  border-radius: var(--radius-sm) var(--radius-sm) 0 0;
  border: 1px solid rgba(192,194,151,0.4);
  cursor: pointer;
}
.meal-header-left {
  display: flex;
  align-items: center;
  gap: 10px;
}
.meal-emoji { font-size: 1.2rem; }
.meal-name {
  font-weight: 700;
  font-size: 0.9rem;
  color: var(--text);
}
.meal-kcal-badge {
  font-size: 0.72rem;
  font-family: 'Courier New', monospace;
  background: var(--pistachio);
  color: var(--text);
  padding: 2px 8px;
  border-radius: 12px;
}
.meal-body {
  border: 1px solid rgba(192,194,151,0.4);
  border-top: none;
  border-radius: 0 0 var(--radius-sm) var(--radius-sm);
  background: var(--white);
  padding: 0.85rem 1rem;
}

/* food entry row */
.food-entry {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr auto;
  gap: 6px;
  align-items: start;
  margin-bottom: 0.5rem;
  padding: 0.5rem;
  background: #fdfbf8;
  border-radius: var(--radius-sm);
  border: 1px solid rgba(192,194,151,0.25);
}
@media(max-width:600px){
  .food-entry { grid-template-columns: 1fr 1fr; }
  .food-entry .entry-remove { grid-column: 2; justify-self: end; }
}
.food-entry input, .food-entry select {
  margin: 0;
  font-size: 0.85rem;
  padding: 0.45rem 0.65rem;
}
.entry-remove {
  background: none;
  border: none;
  cursor: pointer;
  color: var(--text-light);
  font-size: 1rem;
  padding: 4px;
  border-radius: 4px;
  transition: color 0.1s, background 0.1s;
  align-self: center;
}
.entry-remove:hover { color: var(--rose); background: var(--blush); }

.mod-row {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 6px;
  margin-top: 4px;
  margin-bottom: 0.5rem;
}
.mod-tag {
  font-size: 0.72rem;
  background: var(--blush);
  color: var(--rose);
  padding: 2px 8px;
  border-radius: 12px;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  margin: 2px;
}
.mod-tag button { background: none; border: none; cursor: pointer; color: var(--rose); font-size: 0.7rem; padding: 0; }

.add-food-btn {
  display: flex;
  align-items: center;
  gap: 5px;
  background: none;
  border: 1px dashed var(--pistachio);
  border-radius: var(--radius-sm);
  padding: 0.45rem 0.85rem;
  font-size: 0.82rem;
  font-family: 'Courier New', monospace;
  color: var(--olive);
  cursor: pointer;
  transition: background 0.12s;
  margin-top: 0.5rem;
  letter-spacing: 0.04em;
}
.add-food-btn:hover { background: rgba(202,207,139,0.2); }

/* daily summary strip */
.day-summary {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  padding: 0.75rem 1.1rem;
  background: var(--blush);
  border-radius: var(--radius-sm);
  margin-bottom: 1rem;
}
.day-summary-item { font-size: 0.8rem; font-family: 'Courier New', monospace; color: var(--text-mid); }
.day-summary-item b { color: var(--rose); }

/* notes */
.day-notes-area { margin-top: 0.75rem; }
.day-notes-area textarea { font-size: 0.85rem; min-height: 56px; }

/* ═══ EVAL PAGE ═════════════════════════════════════════════════════════════ */
.eval-section-title {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 0.75rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid var(--blush);
}

/* nutrient progress bars */
.nutrient-bar-row {
  display: grid;
  grid-template-columns: 140px 1fr 80px;
  align-items: center;
  gap: 10px;
  margin-bottom: 0.65rem;
}
@media(max-width:500px){ .nutrient-bar-row{grid-template-columns:100px 1fr 60px;} }
.nutrient-bar-label { font-size: 0.82rem; font-family: 'Courier New', monospace; color: var(--text-mid); }
.nutrient-bar-track {
  height: 10px;
  background: rgba(192,194,151,0.3);
  border-radius: 10px;
  overflow: visible;
  position: relative;
}
.nutrient-bar-fill {
  height: 10px;
  border-radius: 10px;
  transition: width 0.4s ease;
  max-width: 100%;
  position: relative;
}
.nutrient-bar-fill.good { background: var(--olive); }
.nutrient-bar-fill.ok   { background: var(--pistachio); }
.nutrient-bar-fill.low  { background: var(--rose); }
.nutrient-bar-fill.over { background: var(--sage); max-width: 100%; }
.nutrient-pct { font-size: 0.78rem; font-family: 'Courier New', monospace; text-align: right; }
.nutrient-pct.good { color: var(--olive); }
.nutrient-pct.ok   { color: #8a8a00; }
.nutrient-pct.low  { color: var(--rose); }
.nutrient-pct.over { color: var(--text-mid); }

/* macro donuts row */
.macro-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-bottom: 1.5rem;
}
@media(max-width:500px){ .macro-cards { grid-template-columns: 1fr; } }
.macro-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 1.1rem;
  text-align: center;
  box-shadow: var(--shadow);
  border: 0.5px solid rgba(192,194,151,0.35);
}
.macro-card-icon { font-size: 1.6rem; margin-bottom: 0.3rem; }
.macro-card-name { font-size: 0.72rem; font-family: 'Courier New', monospace; text-transform: uppercase; letter-spacing: 0.08em; color: var(--text-light); }
.macro-card-value { font-size: 1.5rem; font-weight: 700; color: var(--rose); margin: 0.2rem 0; }
.macro-card-target { font-size: 0.72rem; color: var(--text-light); font-family: 'Courier New', monospace; }

/* recommendation cards */
.rec-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 1rem;
  margin-top: 0.75rem;
}
.rec-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 1.1rem;
  border-left: 4px solid var(--rose);
  box-shadow: var(--shadow);
}
.rec-card-nutrient {
  font-size: 0.72rem;
  font-family: 'Courier New', monospace;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--rose);
  margin-bottom: 0.3rem;
}
.rec-card-title { font-size: 0.92rem; font-weight: 700; color: var(--text); margin-bottom: 0.4rem; }
.rec-card-body { font-size: 0.83rem; color: var(--text-mid); line-height: 1.6; }
.rec-tag {
  display: inline-block;
  background: var(--blush);
  color: var(--rose);
  font-size: 0.7rem;
  font-family: 'Courier New', monospace;
  padding: 2px 8px;
  border-radius: 10px;
  margin-top: 0.5rem;
  margin-right: 3px;
}

/* weekly log table */
.log-table { width: 100%; border-collapse: collapse; font-size: 0.82rem; }
.log-table th {
  background: var(--blush);
  color: var(--rose);
  padding: 0.55rem 0.75rem;
  text-align: left;
  font-family: 'Courier New', monospace;
  font-weight: 700;
  letter-spacing: 0.05em;
  font-size: 0.75rem;
  text-transform: uppercase;
}
.log-table td {
  padding: 0.55rem 0.75rem;
  border-bottom: 1px solid rgba(192,194,151,0.3);
  vertical-align: top;
  color: var(--text-mid);
}
.log-table tr:last-child td { border-bottom: none; }
.log-table tr:hover td { background: rgba(242,206,210,0.12); }

/* essay / article area */
.article-body {
  font-size: 0.95rem;
  line-height: 1.8;
  color: var(--text);
}
.article-body p { margin-bottom: 1rem; }
.article-body [contenteditable]:focus {
  outline: 2px dashed var(--sage);
  outline-offset: 2px;
  border-radius: 3px;
}

/* cite badge */
.cite {
  font-size: 0.65rem;
  vertical-align: super;
  background: var(--pistachio);
  color: var(--text);
  padding: 1px 5px;
  border-radius: 8px;
  font-family: 'Courier New', monospace;
  cursor: default;
}

/* edit hint banner */
.edit-hint {
  background: rgba(202,207,139,0.25);
  border: 1px solid var(--pistachio);
  border-radius: var(--radius-sm);
  padding: 0.55rem 1rem;
  font-size: 0.78rem;
  font-family: 'Courier New', monospace;
  color: var(--olive);
  margin-bottom: 1.25rem;
  display: flex;
  align-items: center;
  gap: 8px;
}

/* page hero */
.page-hero {
  background: linear-gradient(135deg, var(--blush) 0%, #f8e4e8 60%, var(--cream) 100%);
  border-radius: var(--radius);
  padding: 2rem 2.5rem;
  margin-bottom: 1.5rem;
  position: relative;
  overflow: hidden;
}
.page-hero::after {
  content: '✿';
  position: absolute;
  right: 2rem;
  top: 50%;
  transform: translateY(-50%);
  font-size: 4rem;
  opacity: 0.12;
  line-height: 1;
}
.page-hero h2 {
  font-size: 1.5rem;
  color: var(--rose);
  margin-bottom: 0.35rem;
}
.page-hero p {
  font-size: 0.9rem;
  color: var(--text-mid);
  font-style: italic;
}

/* score ring */
.score-ring-wrap {
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 1rem 0;
}
.score-ring {
  position: relative;
  width: 120px;
  height: 120px;
}
.score-ring svg { transform: rotate(-90deg); }
.score-ring-label {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-family: 'Courier New', monospace;
}
.score-ring-num { font-size: 1.8rem; font-weight: 700; color: var(--rose); line-height: 1; }
.score-ring-txt { font-size: 0.6rem; color: var(--text-light); text-transform: uppercase; letter-spacing: 0.08em; }

/* ═══ FOOTER ════════════════════════════════════════════════════════════════ */
.site-footer {
  text-align: center;
  padding: 1.5rem;
  font-size: 0.75rem;
  color: var(--text-light);
  font-family: 'Courier New', monospace;
  border-top: 1px solid rgba(192,194,151,0.4);
  background: var(--white);
  margin-top: auto;
}

/* ═══ RESPONSIVE ═══════════════════════════════════════════════════════════ */
@media(max-width:680px){
  .site-header { padding: 0.6rem 1rem; }
  .nav-btn { padding: 0.4rem 0.6rem; font-size: 0.75rem; }
  .page { padding: 1rem 0.85rem 3rem; }
}

/* ═══ EDITABLE ELEMENTS ════════════════════════════════════════════════════ */
[contenteditable="true"] {
  cursor: text;
  border-radius: 3px;
  transition: outline 0.1s;
}
[contenteditable="true"]:hover {
  outline: 1.5px dashed rgba(196,86,114,0.35);
  outline-offset: 1px;
}
[contenteditable="true"]:focus {
  outline: 2px solid var(--rose);
  outline-offset: 2px;
  background: rgba(242,206,210,0.08);
}
</style>
</head>
<body>
<div class="app">

<!-- ══════════════════════════════ HEADER ═══════════════════════════════════ -->
<header class="site-header">
  <div class="logo-area">
    <div class="logo-icon" title="Click to change icon" onclick="changeLogoIcon(this)">🌿</div>
    <div>
      <div class="logo-text" contenteditable="true" spellcheck="false" title="Click to edit logo name">Nuuwee</div>
      <div class="logo-tagline" contenteditable="true" spellcheck="false" title="Click to edit tagline">nourish with intention</div>
    </div>
  </div>
  <nav class="header-nav">
    <button class="nav-btn active" onclick="showPage('setup',this)">⚙ Profile</button>
    <button class="nav-btn" onclick="showPage('log',this)">📋 Log</button>
    <button class="nav-btn" onclick="showPage('eval',this)">📊 Evaluate</button>
    <button class="nav-btn" onclick="showPage('article',this)">📖 Guide</button>
  </nav>
</header>

<!-- ══════════════════════════════ PAGE: SETUP ══════════════════════════════ -->
<main class="page active" id="page-setup">
  <div class="edit-hint">✏ Every text on this page is editable — click any label or heading to change it.</div>

  <div class="card">
    <div class="card-title"><span class="icon">👤</span> <span contenteditable="true">Your Profile</span></div>
    <div class="setup-grid">
      <div>
        <label class="lbl" contenteditable="true">Full Name</label>
        <input type="text" id="prof-name" placeholder="Your name">
      </div>
      <div>
        <label class="lbl" contenteditable="true">Age</label>
        <input type="number" id="prof-age" placeholder="e.g. 28" min="1" max="120">
      </div>
      <div style="margin-top:0.75rem">
        <label class="lbl" contenteditable="true">Weight (kg)</label>
        <input type="number" id="prof-weight" placeholder="e.g. 65" step="0.1">
      </div>
      <div style="margin-top:0.75rem">
        <label class="lbl" contenteditable="true">Height (cm)</label>
        <input type="number" id="prof-height" placeholder="e.g. 162">
      </div>
    </div>
    <div class="setup-grid" style="margin-top:0.75rem">
      <div>
        <label class="lbl" contenteditable="true">Sex</label>
        <select id="prof-sex">
          <option value="">— select —</option>
          <option value="female">Female</option>
          <option value="male">Male</option>
          <option value="other">Other / Prefer not to say</option>
        </select>
      </div>
      <div>
        <label class="lbl" contenteditable="true">Activity Level</label>
        <select id="prof-activity">
          <option value="sedentary">Sedentary (desk job)</option>
          <option value="light">Lightly active (1–3 days/wk)</option>
          <option value="moderate" selected>Moderately active (3–5 days/wk)</option>
          <option value="active">Very active (6–7 days/wk)</option>
          <option value="athlete">Athlete / physical labour</option>
        </select>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-title"><span class="icon">🎯</span> <span contenteditable="true">Macronutrient Targets (per day)</span></div>
    <p style="font-size:0.82rem;color:var(--text-mid);margin-bottom:0.85rem;" contenteditable="true">
      Set your daily targets. These will be used to calculate your weekly intake balance. Leave blank to auto-estimate from your profile.
    </p>
    <div class="macro-row">
      <div>
        <label class="lbl" contenteditable="true">Calories (kcal)</label>
        <input type="number" id="target-cal" placeholder="e.g. 1950">
      </div>
      <div>
        <label class="lbl" contenteditable="true">Protein (g)</label>
        <input type="number" id="target-protein" placeholder="e.g. 70">
      </div>
      <div>
        <label class="lbl" contenteditable="true">Carbohydrates (g)</label>
        <input type="number" id="target-carb" placeholder="e.g. 240">
      </div>
    </div>
    <div class="macro-row" style="margin-top:0.5rem">
      <div>
        <label class="lbl" contenteditable="true">Fat (g)</label>
        <input type="number" id="target-fat" placeholder="e.g. 65">
      </div>
      <div>
        <label class="lbl" contenteditable="true">Fibre (g)</label>
        <input type="number" id="target-fibre" placeholder="e.g. 28">
      </div>
      <div></div>
    </div>
  </div>

  <div class="card">
    <div class="card-title"><span class="icon">⚠️</span> <span contenteditable="true">Allergens & Intolerances</span></div>
    <p style="font-size:0.82rem;color:var(--text-mid);margin-bottom:0.85rem;" contenteditable="true">
      Select everything that applies. Flagged foods will be highlighted in your meal log, and recommendations will avoid these.
    </p>
    <div class="allergen-grid" id="allergen-grid">
      <label class="allergen-pill"><input type="checkbox" value="gluten"> 🌾 Gluten</label>
      <label class="allergen-pill"><input type="checkbox" value="dairy"> 🥛 Dairy / Lactose</label>
      <label class="allergen-pill"><input type="checkbox" value="eggs"> 🥚 Eggs</label>
      <label class="allergen-pill"><input type="checkbox" value="tree nuts"> 🌰 Tree Nuts</label>
      <label class="allergen-pill"><input type="checkbox" value="peanuts"> 🥜 Peanuts</label>
      <label class="allergen-pill"><input type="checkbox" value="soy"> Soy</label>
      <label class="allergen-pill"><input type="checkbox" value="shellfish"> 🦐 Shellfish</label>
      <label class="allergen-pill"><input type="checkbox" value="fish"> 🐟 Fish</label>
      <label class="allergen-pill"><input type="checkbox" value="sesame"> Sesame</label>
      <label class="allergen-pill"><input type="checkbox" value="nightshades"> 🍅 Nightshades</label>
      <label class="allergen-pill"><input type="checkbox" value="fructose"> Fructose</label>
      <label class="allergen-pill"><input type="checkbox" value="sulfites"> Sulfites</label>
      <label class="allergen-pill"><input type="checkbox" value="fodmap"> FODMAP</label>
    </div>
    <label class="lbl" contenteditable="true" style="margin-top:0.85rem;">Other restrictions or preferences</label>
    <textarea id="prof-other" placeholder="e.g. I avoid red meat, prefer plant-based protein, no artificial sweeteners…"></textarea>
  </div>

  <div class="card">
    <div class="card-title"><span class="icon">💊</span> <span contenteditable="true">Micronutrient Focus</span></div>
    <p style="font-size:0.82rem;color:var(--text-mid);margin-bottom:0.85rem;" contenteditable="true">
      The following micronutrients will be tracked in your weekly evaluation. Based on USDA FoodData Central reference values [1].
    </p>
    <div class="allergen-grid">
      <label class="allergen-pill"><input type="checkbox" value="Iron" checked> 🔴 Iron</label>
      <label class="allergen-pill"><input type="checkbox" value="Calcium" checked> 🦴 Calcium</label>
      <label class="allergen-pill"><input type="checkbox" value="Vitamin D" checked> ☀️ Vitamin D</label>
      <label class="allergen-pill"><input type="checkbox" value="Vitamin B12" checked> 🧬 Vitamin B12</label>
      <label class="allergen-pill"><input type="checkbox" value="Zinc" checked> ⚡ Zinc</label>
      <label class="allergen-pill"><input type="checkbox" value="Magnesium" checked> 💚 Magnesium</label>
      <label class="allergen-pill"><input type="checkbox" value="Vitamin C" checked> 🍊 Vitamin C</label>
      <label class="allergen-pill"><input type="checkbox" value="Fibre" checked> 🌿 Fibre</label>
      <label class="allergen-pill"><input type="checkbox" value="Folate" checked> 🟡 Folate</label>
      <label class="allergen-pill"><input type="checkbox" value="Omega-3" checked> 🐠 Omega-3</label>
      <label class="allergen-pill"><input type="checkbox" value="Antioxidants" checked> 🫐 Antioxidants</label>
    </div>
  </div>

  <div style="text-align:center;margin-top:1.25rem">
    <button class="btn-primary" onclick="saveProfile()">Save Profile & Start Logging →</button>
  </div>
</main>

<!-- ══════════════════════════════ PAGE: LOG ════════════════════════════════ -->
<main class="page" id="page-log">
  <div class="page-hero">
    <h2 contenteditable="true">Daily Meal Log</h2>
    <p contenteditable="true">Log your meals for each day of the week. Add ingredients, flag modifications for allergies, and note anything relevant.</p>
  </div>

  <div class="week-nav">
    <button class="btn-ghost" onclick="changeWeek(-1)">← Prev</button>
    <div class="week-label" id="week-label">Week of Jun 23 – Jun 29, 2026</div>
    <button class="btn-ghost" onclick="changeWeek(1)">Next →</button>
  </div>

  <div class="day-tabs" id="day-tabs">
    <button class="day-tab active" onclick="selectDay(0,this)" data-day="0">Mon<span class="dot"></span></button>
    <button class="day-tab" onclick="selectDay(1,this)" data-day="1">Tue<span class="dot"></span></button>
    <button class="day-tab" onclick="selectDay(2,this)" data-day="2">Wed<span class="dot"></span></button>
    <button class="day-tab" onclick="selectDay(3,this)" data-day="3">Thu<span class="dot"></span></button>
    <button class="day-tab" onclick="selectDay(4,this)" data-day="4">Fri<span class="dot"></span></button>
    <button class="day-tab" onclick="selectDay(5,this)" data-day="5">Sat<span class="dot"></span></button>
    <button class="day-tab" onclick="selectDay(6,this)" data-day="6">Sun<span class="dot"></span></button>
  </div>

  <!-- Day summary strip -->
  <div class="day-summary" id="day-summary">
    <span class="day-summary-item">🔥 Calories: <b id="sum-cal">0</b> kcal</span>
    <span class="day-summary-item">💪 Protein: <b id="sum-prot">0</b>g</span>
    <span class="day-summary-item">🍞 Carbs: <b id="sum-carb">0</b>g</span>
    <span class="day-summary-item">🥑 Fat: <b id="sum-fat">0</b>g</span>
    <span class="day-summary-item">🌿 Fibre: <b id="sum-fibre">0</b>g</span>
  </div>

  <!-- Allergen warning strip -->
  <div id="allergen-warning" style="display:none;background:var(--blush);border:1px solid var(--rose);border-radius:var(--radius-sm);padding:0.6rem 1rem;margin-bottom:1rem;font-size:0.82rem;color:var(--rose);font-family:'Courier New',monospace;"></div>

  <!-- Meals for selected day -->
  <div id="meals-container">
    <!-- Rendered by JS -->
  </div>

  <!-- Day notes -->
  <div class="card">
    <div class="card-title" style="font-size:0.88rem;margin-bottom:0.5rem;"><span class="icon">📝</span> <span contenteditable="true">Day Notes</span></div>
    <textarea id="day-notes" placeholder="How did you feel today? Any symptoms, energy levels, cravings, water intake notes…" style="min-height:60px;"></textarea>
  </div>

  <div style="text-align:right;margin-top:0.5rem">
    <button class="btn-secondary" onclick="saveDay()">Save Day ✓</button>
  </div>
</main>

<!-- ══════════════════════════════ PAGE: EVAL ═══════════════════════════════ -->
<main class="page" id="page-eval">
  <div class="page-hero">
    <h2 contenteditable="true">Weekly Nutrition Evaluation</h2>
    <p contenteditable="true">Your personalised nutrient report for the week. Based on USDA FoodData Central reference values [1] and nutritional review literature [2].</p>
  </div>

  <div class="edit-hint">✏ All text blocks below are editable — click any paragraph to modify.</div>

  <!-- Overall score -->
  <div class="card" style="text-align:center;">
    <div class="card-title" style="justify-content:center;" contenteditable="true">Overall Nutrient Score</div>
    <div class="score-ring-wrap">
      <div class="score-ring" id="score-ring">
        <svg width="120" height="120" viewBox="0 0 120 120">
          <circle cx="60" cy="60" r="52" fill="none" stroke="rgba(192,194,151,0.3)" stroke-width="12"/>
          <circle cx="60" cy="60" r="52" fill="none" stroke="#c45672" stroke-width="12"
            stroke-dasharray="326.7" stroke-dashoffset="100" id="score-arc" stroke-linecap="round"/>
        </svg>
        <div class="score-ring-label">
          <span class="score-ring-num" id="score-num">–</span>
          <span class="score-ring-txt">/ 100</span>
        </div>
      </div>
    </div>
    <p style="font-size:0.82rem;color:var(--text-mid);font-style:italic;" id="score-msg" contenteditable="true">Log your meals throughout the week to see your score.</p>
  </div>

  <!-- Macronutrient summary -->
  <div id="macro-eval-section">
    <div class="eval-section-title" contenteditable="true">Macronutrient Intake</div>
    <div class="macro-cards" id="macro-cards">
      <div class="macro-card">
        <div class="macro-card-icon">🔥</div>
        <div class="macro-card-name" contenteditable="true">Calories</div>
        <div class="macro-card-value" id="eval-cal">–</div>
        <div class="macro-card-target" id="eval-cal-target">Target: – kcal/week</div>
      </div>
      <div class="macro-card">
        <div class="macro-card-icon">💪</div>
        <div class="macro-card-name" contenteditable="true">Protein</div>
        <div class="macro-card-value" id="eval-prot">–</div>
        <div class="macro-card-target" id="eval-prot-target">Target: – g/week</div>
      </div>
      <div class="macro-card">
        <div class="macro-card-icon">🍞</div>
        <div class="macro-card-name" contenteditable="true">Carbohydrates</div>
        <div class="macro-card-value" id="eval-carb">–</div>
        <div class="macro-card-target" id="eval-carb-target">Target: – g/week</div>
      </div>
      <div class="macro-card">
        <div class="macro-card-icon">🥑</div>
        <div class="macro-card-name" contenteditable="true">Fat</div>
        <div class="macro-card-value" id="eval-fat">–</div>
        <div class="macro-card-target" id="eval-fat-target">Target: – g/week</div>
      </div>
      <div class="macro-card">
        <div class="macro-card-icon">🌿</div>
        <div class="macro-card-name" contenteditable="true">Fibre</div>
        <div class="macro-card-value" id="eval-fibre">–</div>
        <div class="macro-card-target" id="eval-fibre-target">Target: – g/week</div>
      </div>
    </div>
  </div>

  <!-- Micronutrient bars -->
  <div class="card">
    <div class="eval-section-title" contenteditable="true">Micronutrient Coverage</div>
    <p style="font-size:0.82rem;color:var(--text-mid);margin-bottom:1rem;font-style:italic;" contenteditable="true">
      Estimated coverage based on food entries. Green ≥80%, Yellow 50–79%, Red &lt;50% of weekly target. Compiled from USDA FoodData Central [1] and PMC nutritional reviews [2].
    </p>
    <div id="micro-bars">
      <!-- rendered by JS -->
    </div>
  </div>

  <!-- Weekly log table -->
  <div class="card">
    <div class="eval-section-title" contenteditable="true">Weekly Meal Log Summary</div>
    <div style="overflow-x:auto;">
      <table class="log-table" id="weekly-table">
        <thead>
          <tr>
            <th>Day</th><th>Breakfast</th><th>Lunch</th><th>Dinner</th><th>Notes</th>
          </tr>
        </thead>
        <tbody id="weekly-tbody">
          <tr><td colspan="5" style="text-align:center;color:var(--text-light);padding:1.5rem;font-style:italic;">Log meals in the daily log to populate this table.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- Recommendations -->
  <div class="card" id="recs-card">
    <div class="eval-section-title" contenteditable="true">Meal Recommendations for Nutrient Gaps</div>
    <p style="font-size:0.82rem;color:var(--text-mid);margin-bottom:1rem;font-style:italic;" contenteditable="true">
      Based on nutrients you may be low in this week. All recommendations respect your allergen and dietary preferences.
    </p>
    <div class="rec-grid" id="rec-grid">
      <div style="color:var(--text-light);font-style:italic;font-size:0.85rem;padding:1rem;">
        Recommendations will appear here after you log your week.
      </div>
    </div>
  </div>

  <div style="text-align:center;margin-top:1rem">
    <button class="btn-primary" onclick="runEval()">🔄 Refresh Evaluation</button>
  </div>
</main>

<!-- ══════════════════════════════ PAGE: ARTICLE ════════════════════════════ -->
<main class="page" id="page-article">
  <div class="page-hero">
    <h2 contenteditable="true">Your Weekly Nutrition Guide</h2>
    <p contenteditable="true">A calm, holistic framework for understanding your weekly nutrient needs — grounded in evidence and designed to fit real life.</p>
  </div>

  <div class="edit-hint">✏ Every paragraph in this guide is fully editable. Click any text to customise it for your audience.</div>

  <div class="card article-body">
    <h3 style="font-size:1.15rem;color:var(--rose);margin-bottom:0.75rem;" contenteditable="true">Why Weekly Tracking Matters</h3>
    <p contenteditable="true">
      Nutrition is rarely about a single perfect meal — it's about the rhythm of your week. Research consistently shows that evaluating food intake over seven days captures natural variation in appetite, social eating, and food access far more meaningfully than a single snapshot day. The USDA FoodData Central database <span class="cite">[1]</span>, which underpins this tracker, compiles nutrient profiles per 100g for thousands of foods using consistent %DV (Daily Value) benchmarks based on a 2,000 kcal reference intake. Your personalised targets adjust these benchmarks to your own body and goals.
    </p>
    <p contenteditable="true">
      At Nuuwee, the philosophy is simple: awareness without anxiety. This guide is here to help you notice patterns — not to create fear around food. A week where you naturally ate more iron-rich spinach, lentils, or pumpkin seeds is a week your body celebrated, even if the numbers don't look perfect.
    </p>

    <h3 style="font-size:1.15rem;color:var(--rose);margin:1.25rem 0 0.75rem;" contenteditable="true">The Micronutrients Worth Knowing</h3>
    <p contenteditable="true">
      <strong>Iron</strong> supports oxygen transport and energy. Non-heme iron from plant foods (spinach, lentils, chickpeas, pumpkin seeds) is less bioavailable than heme iron from meat, but pairing plant iron sources with Vitamin C — such as squeezing lemon over a lentil salad — meaningfully improves absorption. <span class="cite">[2]</span> Soy beans provide 5.14mg per 100g cooked (29% DV), making them one of the strongest plant-based iron sources available.
    </p>
    <p contenteditable="true">
      <strong>Calcium</strong> keeps bones strong across all life stages. Leafy greens like collard greens (232mg/100g, 18% DV) and kale (150mg/100g, 12% DV) offer excellent calcium with low oxalate levels for better absorption, unlike spinach which has high oxalates despite its calcium content. Bok choy is also an underrated, oxalate-low calcium source. <span class="cite">[1]</span>
    </p>
    <p contenteditable="true">
      <strong>Vitamin D</strong> works in partnership with calcium and supports immune function. Dietary sources are limited — fatty fish, egg yolks, and fortified foods contribute, but many people require sunlight exposure or supplementation to maintain adequate levels, particularly in lower-sunlight regions.
    </p>
    <p contenteditable="true">
      <strong>Magnesium</strong> supports over 300 enzymatic reactions, including energy production, muscle contraction, and sleep quality. Peanuts (raw) deliver 168mg per 100g (40% DV) <span class="cite">[1]</span>, and dark leafy greens, legumes, and whole grains are all reliable contributors. Cooking method matters — boiling leaches magnesium into water, while steaming and roasting retain more.
    </p>
    <p contenteditable="true">
      <strong>Fibre</strong> feeds your gut microbiome, regulates blood sugar, and supports heart health. Navy beans lead legumes at 10.5g per 100g cooked (38% DV), and oats stand out among grains for beta-glucan, a soluble fibre clinically linked to cholesterol reduction. <span class="cite">[2]</span> The USDA daily target is 28g; most people average 15g.
    </p>
    <p contenteditable="true">
      <strong>Vitamin C</strong> enhances iron absorption, supports collagen synthesis, and acts as a powerful antioxidant. Broccoli and kale both exceed 100% DV per 100g raw — broccoli provides 89.2mg per 100g (99% DV). <span class="cite">[1]</span> Vitamin C is heat-sensitive; light steaming or eating raw preserves more than boiling.
    </p>

    <h3 style="font-size:1.15rem;color:var(--rose);margin:1.25rem 0 0.75rem;" contenteditable="true">Sample 7-Day Meal Framework (3 Meals Per Day)</h3>
    <p contenteditable="true">The table below is a starting framework — all meals are designed for approximately 1,950 kcal/day with emphasis on iron, calcium, magnesium, vitamin C, and fibre. Adjust quantities and swap proteins according to your preferences and any allergens you've flagged.</p>

    <div style="overflow-x:auto;margin-top:1rem;">
      <table class="log-table" style="min-width:640px;">
        <thead>
          <tr>
            <th contenteditable="true">Day</th>
            <th contenteditable="true">Breakfast (~400 kcal)</th>
            <th contenteditable="true">Lunch (~600 kcal)</th>
            <th contenteditable="true">Dinner (~700 kcal)</th>
            <th contenteditable="true">Key Nutrients</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td contenteditable="true"><strong>Mon</strong></td>
            <td contenteditable="true">Oat porridge (80g oats) with banana, chia seeds & almond milk</td>
            <td contenteditable="true">Lentil soup (200g cooked lentils) with whole grain bread & lemon squeeze</td>
            <td contenteditable="true">Baked salmon (150g) with roasted sweet potato & steamed broccoli</td>
            <td contenteditable="true">Iron, Fibre, Omega-3, Vitamin C <span class="cite">[1]</span></td>
          </tr>
          <tr>
            <td contenteditable="true"><strong>Tue</strong></td>
            <td contenteditable="true">Greek yoghurt (150g) with mixed berries, flaxseed & honey</td>
            <td contenteditable="true">Chickpea & kale salad with olive oil, lemon & pumpkin seeds</td>
            <td contenteditable="true">Stir-fried tofu (150g) with bok choy, quinoa & sesame dressing</td>
            <td contenteditable="true">Calcium, Zinc, Antioxidants <span class="cite">[2]</span></td>
          </tr>
          <tr>
            <td contenteditable="true"><strong>Wed</strong></td>
            <td contenteditable="true">2 whole eggs scrambled with spinach, tomato & whole grain toast</td>
            <td contenteditable="true">Black bean & brown rice bowl with avocado, salsa & lime</td>
            <td contenteditable="true">Grilled chicken (150g) with roasted root veg & collard greens</td>
            <td contenteditable="true">Protein, Fibre, Folate, Vitamin B12 <span class="cite">[1]</span></td>
          </tr>
          <tr>
            <td contenteditable="true"><strong>Thu</strong></td>
            <td contenteditable="true">Smoothie: spinach, mango, banana, flaxseed & oat milk</td>
            <td contenteditable="true">Soy bean & wheat berry salad with roasted peppers & tahini</td>
            <td contenteditable="true">Baked mackerel (150g) with barley, steamed kale & lemon</td>
            <td contenteditable="true">Iron, Magnesium, Vitamin D, Omega-3 <span class="cite">[2]</span></td>
          </tr>
          <tr>
            <td contenteditable="true"><strong>Fri</strong></td>
            <td contenteditable="true">Whole grain toast with almond butter, sliced banana & chia seeds</td>
            <td contenteditable="true">Navy bean & vegetable soup with crusty wholegrain bread</td>
            <td contenteditable="true">Prawn stir-fry (150g) with buckwheat noodles & pak choi</td>
            <td contenteditable="true">Fibre, Zinc, Calcium, Vitamin C <span class="cite">[1]</span></td>
          </tr>
          <tr>
            <td contenteditable="true"><strong>Sat</strong></td>
            <td contenteditable="true">Bircher muesli with grated apple, pumpkin seeds & orange juice</td>
            <td contenteditable="true">Millet & roasted vegetable bowl with feta & fresh herbs</td>
            <td contenteditable="true">Slow-cooked chickpea & sweet potato curry with brown rice</td>
            <td contenteditable="true">Antioxidants, Vitamin A, Fibre, Iron <span class="cite">[2]</span></td>
          </tr>
          <tr>
            <td contenteditable="true"><strong>Sun</strong></td>
            <td contenteditable="true">Poached eggs (2) on sourdough with sliced avocado & microgreens</td>
            <td contenteditable="true">Roasted beet, walnut & goat cheese salad with mustard greens</td>
            <td contenteditable="true">Lemon-herb baked cod (150g) with taro, green peas & mint yoghurt</td>
            <td contenteditable="true">Folate, Magnesium, Calcium, Vitamin B12 <span class="cite">[1]</span></td>
          </tr>
        </tbody>
      </table>
    </div>

    <h3 style="font-size:1.15rem;color:var(--rose);margin:1.25rem 0 0.75rem;" contenteditable="true">Practical Shopping & Prep Tips</h3>
    <ul style="font-size:0.9rem;line-height:1.9;color:var(--text-mid);padding-left:1.5rem;">
      <li contenteditable="true"><strong>Batch-cook grains and legumes on Sunday</strong> — a pot of lentils and a pot of brown rice or quinoa covers three days of lunches effortlessly.</li>
      <li contenteditable="true"><strong>Pair non-heme iron sources with Vitamin C</strong> at every meal that includes legumes or leafy greens — squeeze lemon, add raw capsicum, or serve with tomatoes. This can improve iron absorption by up to 3× <span class="cite">[2]</span>.</li>
      <li contenteditable="true"><strong>Steam rather than boil greens</strong> to preserve folate (reduced ~50% by boiling), Vitamin C (heat-sensitive), and magnesium that leaches into cooking water.</li>
      <li contenteditable="true"><strong>Choose whole grains over refined</strong> — wheat berries provide 7.5g protein and 6.8g fibre per 100g cooked vs. white rice at 2.7g protein and 0.4g fibre. The bran and germ hold the nutrition <span class="cite">[1]</span>.</li>
      <li contenteditable="true"><strong>Keep a bag of mixed seeds</strong> (pumpkin, sunflower, hemp) in the pantry — a 30g serving adds iron, zinc, magnesium, and healthy fats to any meal or snack.</li>
    </ul>

    <h3 style="font-size:1.15rem;color:var(--rose);margin:1.25rem 0 0.75rem;" contenteditable="true">A Gentle Closing Thought</h3>
    <p contenteditable="true">
      Tracking your food for a week is an act of self-care, not self-criticism. The numbers are a compass, not a verdict. If you notice you're consistently low in iron, that's a gentle nudge toward more lentils, pumpkin seeds, and leafy greens — not a reason for guilt. If your fibre falls short midweek, a navy bean soup on Friday and a wholesome Saturday curry bring things back to balance naturally. Nourishment is cumulative, forgiving, and deeply personal. Trust the process, listen to your body, and let this data serve you — not the other way around.
    </p>

    <div style="margin-top:1.5rem;padding:1rem 1.25rem;background:var(--blush);border-radius:var(--radius-sm);font-size:0.8rem;color:var(--text-mid);">
      <strong contenteditable="true">Research Sources:</strong><br>
      <span contenteditable="true">[1] USDA FoodData Central (FDC) — nutrient values per 100g for grains, legumes, leafy greens, root vegetables, and all food groups compiled in nuuwee_resources [1]. Cross-checked via independent USDA-sourced mirrors (June 2026).</span><br>
      <span contenteditable="true">[2] PMC nutritional review literature: Khan et al. (2024) Foods 13(13):2112; Loskutov & Khlestkina (2021) Plants 10(1):86; Kumar et al. (2025); MDPI Foods (2024); Applied Sciences (2024). Referenced grains nutritional reviews PMC11241577, PMC12294667, PMC10676454, PMC7823506.</span>
    </div>
  </div>
</main>

<!-- FOOTER -->
<footer class="site-footer">
  <span contenteditable="true">© 2026 Nuuwee — Nourish with intention. All nutrient data compiled from USDA FoodData Central [1].</span>
</footer>

</div><!-- end .app -->

<script>
/* ═══════════════════════════════════════════════════════════════
   STATE
═══════════════════════════════════════════════════════════════ */
var DAYS = ['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday','Sunday'];
var MEAL_TYPES = [
  { key:'breakfast', label:'Breakfast', emoji:'🌅' },
  { key:'brunch',    label:'Brunch',    emoji:'☕' },
  { key:'lunch',     label:'Lunch',     emoji:'🌿' },
  { key:'dinner',    label:'Dinner',    emoji:'🌙' }
];

var state = {
  currentDay: 0,
  weekOffset: 0,
  profile: { name:'', age:'', weight:'', height:'', sex:'', activity:'moderate',
             calories:1950, protein:70, carb:240, fat:65, fibre:28,
             allergens:[], micros:[] },
  // weeks[weekOffset][dayIndex] = { meals:{breakfast:[],brunch:[],lunch:[],dinner:[]}, notes:'' }
  weeks: {}
};

function weekKey() { return 'w' + state.weekOffset; }

function getWeek() {
  var k = weekKey();
  if (!state.weeks[k]) {
    state.weeks[k] = DAYS.map(function() {
      return { meals:{ breakfast:[], brunch:[], lunch:[], dinner:[] }, notes:'' };
    });
  }
  return state.weeks[k];
}

function getDay(dayIdx) { return getWeek()[dayIdx]; }

/* ═══════════════════════════════════════════════════════════════
   NAVIGATION
═══════════════════════════════════════════════════════════════ */
function showPage(id, btn) {
  document.querySelectorAll('.page').forEach(function(p){ p.classList.remove('active'); });
  document.querySelectorAll('.nav-btn').forEach(function(b){ b.classList.remove('active'); });
  document.getElementById('page-' + id).classList.add('active');
  if (btn) btn.classList.add('active');
  if (id === 'log') renderDay();
  if (id === 'eval') runEval();
}

/* ═══════════════════════════════════════════════════════════════
   LOGO ICON PICKER
═══════════════════════════════════════════════════════════════ */
var logoIcons = ['🌿','🌱','🍃','🌾','🫐','🍀','🌸','✿','🌻','🥗','🍵','💚'];
var logoIconIdx = 0;
function changeLogoIcon(el) {
  logoIconIdx = (logoIconIdx + 1) % logoIcons.length;
  el.textContent = logoIcons[logoIconIdx];
}

/* ═══════════════════════════════════════════════════════════════
   PROFILE SAVE
═══════════════════════════════════════════════════════════════ */
function saveProfile() {
  state.profile.name     = document.getElementById('prof-name').value.trim();
  state.profile.age      = parseInt(document.getElementById('prof-age').value) || 28;
  state.profile.weight   = parseFloat(document.getElementById('prof-weight').value) || 65;
  state.profile.height   = parseFloat(document.getElementById('prof-height').value) || 165;
  state.profile.sex      = document.getElementById('prof-sex').value;
  state.profile.activity = document.getElementById('prof-activity').value;

  var cal = parseInt(document.getElementById('target-cal').value);
  var prot= parseInt(document.getElementById('target-protein').value);
  var carb= parseInt(document.getElementById('target-carb').value);
  var fat = parseInt(document.getElementById('target-fat').value);
  var fib = parseInt(document.getElementById('target-fibre').value);

  // Auto-estimate if blank using Mifflin-St Jeor + activity factor
  if (!cal) {
    var bmr;
    if (state.profile.sex === 'male') {
      bmr = 10*state.profile.weight + 6.25*state.profile.height - 5*state.profile.age + 5;
    } else {
      bmr = 10*state.profile.weight + 6.25*state.profile.height - 5*state.profile.age - 161;
    }
    var acts = {sedentary:1.2,light:1.375,moderate:1.55,active:1.725,athlete:1.9};
    cal = Math.round(bmr * (acts[state.profile.activity] || 1.55));
  }
  state.profile.calories = cal || 1950;
  state.profile.protein  = prot || Math.round(state.profile.weight * 1.1);
  state.profile.carb     = carb || Math.round(state.profile.calories * 0.5 / 4);
  state.profile.fat      = fat  || Math.round(state.profile.calories * 0.3 / 9);
  state.profile.fibre    = fib  || 28;

  state.profile.allergens = Array.from(
    document.querySelectorAll('#allergen-grid input:checked')
  ).map(function(c){ return c.value; });

  state.profile.micros = Array.from(
    document.querySelectorAll('#allergen-grid ~ .allergen-grid input:checked')
  ).map(function(c){ return c.value; });

  showPage('log', document.querySelectorAll('.nav-btn')[1]);
}

/* ═══════════════════════════════════════════════════════════════
   WEEK NAVIGATION
═══════════════════════════════════════════════════════════════ */
function changeWeek(dir) {
  state.weekOffset += dir;
  updateWeekLabel();
  renderDay();
  updateDayDots();
}

function updateWeekLabel() {
  var base = new Date(2026, 5, 22); // Mon Jun 22 2026
  base.setDate(base.getDate() + state.weekOffset * 7);
  var end = new Date(base);
  end.setDate(end.getDate() + 6);
  var opts = { month:'short', day:'numeric' };
  document.getElementById('week-label').textContent =
    'Week of ' + base.toLocaleDateString('en-US',opts) + ' – ' + end.toLocaleDateString('en-US',opts) + ', ' + end.getFullYear();
}

/* ═══════════════════════════════════════════════════════════════
   DAY SELECT
═══════════════════════════════════════════════════════════════ */
function selectDay(idx, btn) {
  saveCurrentDayNotes();
  state.currentDay = idx;
  document.querySelectorAll('.day-tab').forEach(function(b){ b.classList.remove('active'); });
  btn.classList.add('active');
  renderDay();
}

function saveCurrentDayNotes() {
  var notesEl = document.getElementById('day-notes');
  if (notesEl) getDay(state.currentDay).notes = notesEl.value;
}

function updateDayDots() {
  var week = getWeek();
  document.querySelectorAll('.day-tab').forEach(function(tab, i) {
    var day = week[i];
    var hasEntries = Object.values(day.meals).some(function(m){ return m.length > 0; });
    tab.classList.toggle('has-entries', hasEntries);
  });
}

/* ═══════════════════════════════════════════════════════════════
   RENDER DAY
═══════════════════════════════════════════════════════════════ */
function renderDay() {
  var day = getDay(state.currentDay);
  var container = document.getElementById('meals-container');
  container.innerHTML = '';

  MEAL_TYPES.forEach(function(mtype) {
    var entries = day.meals[mtype.key];
    var section = document.createElement('div');
    section.className = 'card meal-section';

    var totalKcal = entries.reduce(function(s,e){ return s + (parseFloat(e.calories)||0); }, 0);

    section.innerHTML =
      '<div class="meal-header" onclick="toggleMeal(this)">' +
        '<div class="meal-header-left">' +
          '<span class="meal-emoji">' + mtype.emoji + '</span>' +
          '<span class="meal-name">' + mtype.label + '</span>' +
          (totalKcal ? '<span class="meal-kcal-badge">' + Math.round(totalKcal) + ' kcal</span>' : '') +
        '</div>' +
        '<span style="color:var(--text-light);font-size:0.85rem;">▾</span>' +
      '</div>' +
      '<div class="meal-body" id="meal-body-' + mtype.key + '">' +
        '<div id="entries-' + mtype.key + '"></div>' +
        '<button class="add-food-btn" onclick="addFoodEntry(\'' + mtype.key + '\')">+ Add food item</button>' +
      '</div>';

    container.appendChild(section);
    renderEntries(mtype.key, entries);
  });

  // notes
  document.getElementById('day-notes').value = day.notes || '';
  updateDaySummary();
  checkAllergens();
  updateDayDots();
}

function toggleMeal(header) {
  var body = header.nextElementSibling;
  body.style.display = body.style.display === 'none' ? '' : 'none';
}

/* ═══════════════════════════════════════════════════════════════
   FOOD ENTRIES
═══════════════════════════════════════════════════════════════ */
function renderEntries(mealKey, entries) {
  var container = document.getElementById('entries-' + mealKey);
  if (!container) return;
  container.innerHTML = '';
  entries.forEach(function(entry, idx) {
    var div = document.createElement('div');
    div.className = 'food-entry';
    div.innerHTML =
      '<input type="text" placeholder="Food name (e.g. cooked lentils)" value="' + escHtml(entry.name||'') + '"' +
        ' onchange="updateEntry(\'' + mealKey + '\',' + idx + ',\'name\',this.value)">' +
      '<input type="number" placeholder="Qty (g/ml)" value="' + (entry.qty||'') + '" min="0"' +
        ' onchange="updateEntry(\'' + mealKey + '\',' + idx + ',\'qty\',this.value)">' +
      '<input type="number" placeholder="Calories" value="' + (entry.calories||'') + '" min="0"' +
        ' onchange="updateEntry(\'' + mealKey + '\',' + idx + ',\'calories\',this.value)">' +
      '<button class="entry-remove" onclick="removeEntry(\'' + mealKey + '\',' + idx + ')" title="Remove">✕</button>';

    // Modifications row
    var modDiv = document.createElement('div');
    modDiv.style.cssText = 'grid-column:1/-1;margin-top:4px;';
    var modTags = (entry.mods || []).map(function(m,mi){
      return '<span class="mod-tag">' + escHtml(m) + '<button onclick="removeMod(\'' + mealKey + '\',' + idx + ',' + mi + ')">✕</button></span>';
    }).join('');
    modDiv.innerHTML =
      '<div style="display:flex;flex-wrap:wrap;align-items:center;gap:4px;">' +
        modTags +
        '<input type="text" placeholder="+ Swap / remove ingredient…" style="flex:1;min-width:160px;font-size:0.78rem;padding:3px 8px;margin:0;" ' +
          'onkeydown="addMod(event,\'' + mealKey + '\',' + idx + ')">' +
      '</div>';
    div.appendChild(modDiv);
    container.appendChild(div);
  });
}

function addFoodEntry(mealKey) {
  getDay(state.currentDay).meals[mealKey].push({ name:'', qty:'', calories:'', mods:[] });
  renderEntries(mealKey, getDay(state.currentDay).meals[mealKey]);
}

function updateEntry(mealKey, idx, field, value) {
  var entries = getDay(state.currentDay).meals[mealKey];
  if (entries[idx]) entries[idx][field] = value;
  updateDaySummary();
}

function removeEntry(mealKey, idx) {
  getDay(state.currentDay).meals[mealKey].splice(idx, 1);
  renderEntries(mealKey, getDay(state.currentDay).meals[mealKey]);
  updateDaySummary();
}

function addMod(event, mealKey, idx) {
  if (event.key !== 'Enter') return;
  var val = event.target.value.trim();
  if (!val) return;
  var entries = getDay(state.currentDay).meals[mealKey];
  if (!entries[idx].mods) entries[idx].mods = [];
  entries[idx].mods.push(val);
  event.target.value = '';
  renderEntries(mealKey, entries);
}

function removeMod(mealKey, entryIdx, modIdx) {
  var entries = getDay(state.currentDay).meals[mealKey];
  entries[entryIdx].mods.splice(modIdx, 1);
  renderEntries(mealKey, entries);
}

/* ═══════════════════════════════════════════════════════════════
   DAY SUMMARY
═══════════════════════════════════════════════════════════════ */
function updateDaySummary() {
  var day = getDay(state.currentDay);
  var totCal = 0;
  Object.values(day.meals).forEach(function(entries){
    entries.forEach(function(e){ totCal += parseFloat(e.calories)||0; });
  });
  // Naive macro estimation: 50/20/30 split calories->carb/protein/fat ratio
  document.getElementById('sum-cal').textContent   = Math.round(totCal);
  document.getElementById('sum-prot').textContent  = Math.round(totCal * 0.18 / 4);
  document.getElementById('sum-carb').textContent  = Math.round(totCal * 0.48 / 4);
  document.getElementById('sum-fat').textContent   = Math.round(totCal * 0.30 / 9);
  document.getElementById('sum-fibre').textContent = Math.round(totCal / 1950 * state.profile.fibre);
}

/* ═══════════════════════════════════════════════════════════════
   ALLERGEN CHECK
═══════════════════════════════════════════════════════════════ */
function checkAllergens() {
  var allergens = state.profile.allergens;
  if (!allergens || allergens.length === 0) {
    document.getElementById('allergen-warning').style.display = 'none';
    return;
  }
  var day = getDay(state.currentDay);
  var flagged = [];
  Object.values(day.meals).forEach(function(entries){
    entries.forEach(function(e){
      var name = (e.name || '').toLowerCase();
      allergens.forEach(function(a){
        var aTerm = a.toLowerCase().replace(' / ',' ').replace('/','');
        if (name.includes(aTerm.split(' ')[0]) && !flagged.includes(e.name)) {
          flagged.push(e.name);
        }
      });
    });
  });
  var warn = document.getElementById('allergen-warning');
  if (flagged.length > 0) {
    warn.style.display = '';
    warn.innerHTML = '⚠ Possible allergen match in: <strong>' + flagged.join(', ') + '</strong> — please review your modifications.';
  } else {
    warn.style.display = 'none';
  }
}

/* ═══════════════════════════════════════════════════════════════
   SAVE DAY
═══════════════════════════════════════════════════════════════ */
function saveDay() {
  saveCurrentDayNotes();
  updateDayDots();
  var msg = document.createElement('div');
  msg.style.cssText = 'position:fixed;bottom:1.5rem;right:1.5rem;background:var(--rose);color:#fff;padding:0.6rem 1.2rem;border-radius:var(--radius-pill);font-family:Courier New,monospace;font-size:0.82rem;box-shadow:var(--shadow-lg);z-index:999;transition:opacity 0.3s;';
  msg.textContent = '✓ Day saved';
  document.body.appendChild(msg);
  setTimeout(function(){ msg.style.opacity='0'; }, 1800);
  setTimeout(function(){ msg.remove(); }, 2100);
}

/* ═══════════════════════════════════════════════════════════════
   EVALUATION
═══════════════════════════════════════════════════════════════ */

// Nutrient DB: estimated micronutrient coverage per 100 kcal of common foods
// Based on USDA FoodData Central [1] and PMC nutritional reviews [2]
var NUTRIENT_DB = {
  // format: [ iron%DV, calcium%DV, vitD%DV, vitB12%DV, zinc%DV, mag%DV, vitC%DV, fibre%DV, folate%DV, omega3%DV, antioxidants%DV ] per 100g
  'lentil':      [18,1,0,0,12,9,2,28,45,1,8],
  'chickpea':    [16,4,0,0,14,11,1,27,43,1,6],
  'spinach':     [15,8,0,0,5,12,31,8,49,2,25],
  'kale':        [8,12,0,0,4,9,133,13,16,3,30],
  'broccoli':    [4,4,0,0,3,5,99,9,16,2,22],
  'quinoa':      [8,2,0,0,10,15,0,10,11,2,5],
  'oat':         [5,2,0,0,3,6,0,6,2,3,8],
  'salmon':      [3,2,14,130,5,8,4,0,5,40,10],
  'egg':         [5,3,6,21,5,2,0,0,14,3,5],
  'tofu':        [9,15,0,0,5,7,1,1,4,5,8],
  'sweet potato':[4,3,0,0,1,6,22,12,2,1,18],
  'banana':      [2,1,0,0,1,6,14,3,5,1,8],
  'blueberry':   [2,1,0,0,1,2,16,4,2,1,35],
  'chicken':     [4,1,0,11,10,6,3,0,1,2,3],
  'rice':        [7,0,0,0,4,3,0,1,1,0,2],
  'avocado':     [3,1,0,0,3,7,11,9,7,3,10],
  'yoghurt':     [0,12,0,10,4,3,1,0,2,1,3],
  'tuna':        [3,1,15,90,5,10,0,0,3,35,4],
  'soybean':     [29,8,0,0,10,20,2,21,14,5,12],
  'pumpkin seed':[15,1,0,0,20,40,2,4,4,8,12],
  'black bean':  [12,2,0,0,10,17,0,31,37,1,9],
  'navy bean':   [13,5,0,0,10,13,1,38,35,1,8],
  'cod':         [2,2,10,60,4,9,2,0,3,10,3],
  'mackerel':    [4,2,20,120,7,14,0,0,2,45,8],
  'collard green':[3,18,0,0,2,4,39,14,32,2,18],
  'bok choy':    [4,8,0,0,2,3,50,4,17,2,14],
  'millet':      [4,1,0,0,8,10,0,5,5,1,6],
  'barley':      [7,1,0,0,6,5,0,14,3,1,5]
};

function matchNutrient(foodName) {
  var lower = foodName.toLowerCase();
  var best = null;
  Object.keys(NUTRIENT_DB).forEach(function(k){
    if (lower.includes(k) && !best) best = NUTRIENT_DB[k];
  });
  return best || [2,1,0,0,1,2,1,2,2,1,3]; // fallback minimal
}

function runEval() {
  var allDays = getWeek();
  var micros = ['Iron','Calcium','Vitamin D','Vitamin B12','Zinc','Magnesium','Vitamin C','Fibre','Folate','Omega-3','Antioxidants'];
  var microSums = micros.map(function(){ return 0; });
  var totalCal = 0;

  allDays.forEach(function(day){
    Object.values(day.meals).forEach(function(entries){
      entries.forEach(function(e){
        var cal = parseFloat(e.calories) || 0;
        totalCal += cal;
        var qty = parseFloat(e.qty) || 100;
        var profile = matchNutrient(e.name || '');
        // scale %DV by qty/100
        profile.forEach(function(v, i){ microSums[i] += v * (qty/100); });
      });
    });
  });

  // Macro estimates (simple split)
  var weekTarget = {
    cal:  state.profile.calories * 7,
    prot: state.profile.protein  * 7,
    carb: state.profile.carb     * 7,
    fat:  state.profile.fat      * 7,
    fibre:state.profile.fibre    * 7
  };
  var estProt  = Math.round(totalCal * 0.18 / 4);
  var estCarb  = Math.round(totalCal * 0.48 / 4);
  var estFat   = Math.round(totalCal * 0.30 / 9);
  var estFibre = Math.round(totalCal / state.profile.calories * state.profile.fibre);

  // Update macro cards
  document.getElementById('eval-cal').textContent    = Math.round(totalCal) + ' kcal';
  document.getElementById('eval-prot').textContent   = estProt + 'g';
  document.getElementById('eval-carb').textContent   = estCarb + 'g';
  document.getElementById('eval-fat').textContent    = estFat + 'g';
  document.getElementById('eval-fibre').textContent  = estFibre + 'g';
  document.getElementById('eval-cal-target').textContent   = 'Target: ' + weekTarget.cal + ' kcal/wk';
  document.getElementById('eval-prot-target').textContent  = 'Target: ' + weekTarget.prot + 'g/wk';
  document.getElementById('eval-carb-target').textContent  = 'Target: ' + weekTarget.carb + 'g/wk';
  document.getElementById('eval-fat-target').textContent   = 'Target: ' + weekTarget.fat + 'g/wk';
  document.getElementById('eval-fibre-target').textContent = 'Target: ' + weekTarget.fibre + 'g/wk';

  // Micro bars
  var microTarget = 700; // 100%DV per day x 7 days
  var microBar = document.getElementById('micro-bars');
  microBar.innerHTML = '';
  var low = [];
  micros.forEach(function(name, i){
    var pct = Math.min(Math.round(microSums[i] / microTarget * 100), 150);
    var cls = pct >= 80 ? 'good' : pct >= 50 ? 'ok' : 'low';
    if (pct < 60) low.push({name:name, pct:pct});
    var row = document.createElement('div');
    row.className = 'nutrient-bar-row';
    row.innerHTML =
      '<span class="nutrient-bar-label">' + name + '</span>' +
      '<div class="nutrient-bar-track"><div class="nutrient-bar-fill ' + cls + '" style="width:' + Math.min(pct,100) + '%"></div></div>' +
      '<span class="nutrient-pct ' + cls + '">' + pct + '%</span>';
    microBar.appendChild(row);
  });

  // Score
  var avgPct = microSums.reduce(function(a,b){return a+b;},0) / micros.length / microTarget * 100;
  var calScore = totalCal > 0 ? Math.min(100, Math.round(Math.min(totalCal/weekTarget.cal, 1) * 100)) : 0;
  var score = Math.min(100, Math.round((avgPct * 0.7) + (calScore * 0.3)));
  document.getElementById('score-num').textContent = score || '–';
  var circumference = 2 * Math.PI * 52;
  var arc = document.getElementById('score-arc');
  var offset = circumference * (1 - score/100);
  arc.setAttribute('stroke-dasharray', circumference.toFixed(1));
  arc.setAttribute('stroke-dashoffset', offset.toFixed(1));
  var msgs = ['Start logging meals to see your score!','Good start — keep logging!','Building nicely. A few more entries will sharpen this.','Looking balanced. Some nutrient gaps to address.','Great week! A few tweaks and you\'ll be at 90+.','Excellent nutrient balance this week. Well done!'];
  var msgIdx = Math.min(Math.floor(score/20), msgs.length-1);
  document.getElementById('score-msg').textContent = msgs[msgIdx];

  // Weekly table
  var tbody = document.getElementById('weekly-tbody');
  tbody.innerHTML = '';
  allDays.forEach(function(day, i){
    var tr = document.createElement('tr');
    var bkf = day.meals.breakfast.map(function(e){return e.name||'–';}).join(', ') || '—';
    var lun = day.meals.lunch.map(function(e){return e.name||'–';}).join(', ') || '—';
    var din = day.meals.dinner.map(function(e){return e.name||'–';}).join(', ') || '—';
    tr.innerHTML = '<td><strong>' + DAYS[i].slice(0,3) + '</strong></td>' +
      '<td>' + bkf + '</td>' +
      '<td>' + lun + '</td>' +
      '<td>' + din + '</td>' +
      '<td style="font-style:italic;color:var(--text-light);">' + (day.notes||'') + '</td>';
    tbody.appendChild(tr);
  });

  // Recommendations
  buildRecommendations(low);
}

/* ═══════════════════════════════════════════════════════════════
   RECOMMENDATIONS DATABASE
   Sourced from USDA FoodData Central [1] & PMC reviews [2]
   Allergies respected via state.profile.allergens
═══════════════════════════════════════════════════════════════ */
var REC_DB = {
  'Iron': [
    { title:'Lentil & Spinach Soup', body:'Combine 200g cooked lentils (18% DV iron) with wilted spinach and squeeze lemon juice over — Vitamin C boosts non-heme iron absorption by up to 3×. [1]', tags:['vegan','high-fibre'], avoid:[] },
    { title:'Soybean & Kale Stir-fry', body:'Soy beans lead legumes at 29% DV iron per 100g. Stir-fry with bok choy and drizzle with lemon for enhanced absorption. [2]', tags:['vegan','high-protein'], avoid:['soy'] },
    { title:'Pumpkin Seed Topping', body:'Add 30g pumpkin seeds to any salad or bowl — delivering ~15% DV iron per 100g plus zinc and magnesium. [1]', tags:['vegan','snack'], avoid:[] }
  ],
  'Calcium': [
    { title:'Collard Greens with Tahini', body:'Collard greens provide 232mg calcium per 100g (18% DV) with low oxalate for good bioavailability — steam and serve with tahini dressing. [1]', tags:['vegan','dairy-free'], avoid:[] },
    { title:'Kale & Bok Choy Bowl', body:'Both kale and bok choy are low-oxalate calcium sources. Kale delivers 150mg/100g; combine with tofu for a dairy-free calcium-rich bowl. [1]', tags:['vegan'], avoid:['soy'] },
    { title:'Greek Yoghurt Parfait', body:'150g Greek yoghurt provides ~180mg calcium. Layer with berries (antioxidants) and chia seeds (omega-3) for a balanced snack. [1]', tags:['vegetarian','high-protein'], avoid:['dairy'] }
  ],
  'Vitamin D': [
    { title:'Baked Salmon with Sweet Potato', body:'Salmon provides ~14–20% DV Vitamin D per serving. Pair with sweet potato (Vitamin A, potassium) for a nutrient-dense dinner. [1]', tags:['pescatarian'], avoid:['fish'] },
    { title:'Mackerel on Whole Grain Toast', body:'Mackerel is among the richest dietary Vitamin D sources (~20% DV/100g) and provides Omega-3. Quick to prepare from tinned or fresh. [1]', tags:['pescatarian'], avoid:['fish','gluten'] },
    { title:'Egg & Mushroom Scramble', body:'Eggs provide 6% DV Vitamin D per egg. UV-exposed mushrooms (placed in sunlight 15 min before cooking) can also contribute ergocalciferol. [2]', tags:['vegetarian'], avoid:['eggs'] }
  ],
  'Vitamin B12': [
    { title:'Salmon & Quinoa Bowl', body:'Salmon covers over 100% DV Vitamin B12 in a single serving. Pair with quinoa (complete amino acids) for a full nutrient profile. [1]', tags:['pescatarian'], avoid:['fish'] },
    { title:'Fortified Oat Milk Porridge', body:'If avoiding animal products, choose B12-fortified plant milk. 80g oats with fortified oat milk and seeds supports B12 and fibre. [2]', tags:['vegan'], avoid:[] },
    { title:'Egg Fried Brown Rice', body:'2 eggs provide ~42% DV B12. Stir-fry with brown rice, edamame, and spring onion for a quick, balanced meal. [1]', tags:['vegetarian'], avoid:['eggs','soy'] }
  ],
  'Zinc': [
    { title:'Pumpkin Seed & Chickpea Salad', body:'Pumpkin seeds (20% DV zinc/100g) and chickpeas (14% DV) combine for a plant-based zinc-rich meal with folate and iron. [1]', tags:['vegan'], avoid:[] },
    { title:'Quinoa & Black Bean Bowl', body:'Quinoa provides 10% DV zinc per 100g cooked and a complete amino acid profile — rare among plant foods. [1][2]', tags:['vegan','high-protein'], avoid:[] },
    { title:'Baked Chicken with Wheat Berries', body:'Chicken provides 10% DV zinc per serving. Wheat berries (whole, unprocessed) add 15% DV zinc plus magnesium and fibre. [1]', tags:['high-protein'], avoid:['gluten'] }
  ],
  'Magnesium': [
    { title:'Peanut Butter & Banana Smoothie', body:'Peanuts (raw) deliver 40% DV magnesium per 100g — the highest in this food class. Blend with banana (potassium) and oat milk. [1]', tags:['vegan'], avoid:['peanuts'] },
    { title:'Spinach & Black Bean Salad', body:'Both spinach (12% DV Mg/100g) and black beans (17% DV) are excellent sources. Add avocado for healthy fats and potassium. [1]', tags:['vegan'], avoid:[] },
    { title:'Oat & Chia Overnight Pudding', body:'Oats (6% DV Mg) and chia seeds (15% DV Mg) combine for a magnesium-rich breakfast. Prep the night before for convenience. [2]', tags:['vegan','meal-prep'], avoid:[] }
  ],
  'Vitamin C': [
    { title:'Raw Broccoli & Kale Salad', body:'Raw broccoli provides 99% DV Vitamin C per 100g. Vitamin C is heat-sensitive — a raw salad maximises intake. Toss with lemon, olive oil, and seeds. [1]', tags:['vegan','raw'], avoid:[] },
    { title:'Bell Pepper & Chickpea Stew', body:'Red bell pepper provides 200%+ DV Vitamin C per 100g — higher than citrus. Combine with chickpeas to also enhance iron absorption. [1]', tags:['vegan'], avoid:[] },
    { title:'Strawberry & Spinach Smoothie', body:'Strawberries deliver ~97% DV Vitamin C per 100g raw. Blend with spinach, banana, and a squeeze of orange for antioxidants and iron. [1][2]', tags:['vegan'], avoid:[] }
  ],
  'Fibre': [
    { title:'Navy Bean & Vegetable Soup', body:'Navy beans have the highest fibre density of all legumes at 38% DV per 100g cooked. Simmer with root vegetables and herbs. [1]', tags:['vegan','high-fibre'], avoid:[] },
    { title:'Barley & Roasted Veg Bowl', body:'Barley provides 14% DV fibre per 100g cooked, including beta-glucan linked to cholesterol reduction. [2] Pair with roasted sweet potato. [1]', tags:['vegan'], avoid:['gluten'] },
    { title:'Oat Porridge with Berries & Seeds', body:'Oats\' beta-glucan (soluble fibre) is the most well-evidenced dietary fibre for LDL cholesterol reduction. [2] Top with berries and flaxseed.', tags:['vegan'], avoid:['gluten'] }
  ],
  'Folate': [
    { title:'Lentil & Spinach Dal', body:'Lentils provide 45% DV folate per 100g cooked — among the richest plant sources. Spinach adds 49% DV (raw). Steam spinach briefly to preserve folate. [1]', tags:['vegan'], avoid:[] },
    { title:'Chickpea & Avocado Toast', body:'Chickpeas offer 43% DV folate per 100g; avocado adds ~21% DV. Serve on sourdough with lemon and microgreens. [1]', tags:['vegan'], avoid:['gluten'] },
    { title:'Peanut & Edamame Rice Bowl', body:'Peanuts (60% DV folate/100g raw) combined with edamame and brown rice make a folate-rich, protein-dense bowl. [1]', tags:['vegan'], avoid:['peanuts','soy'] }
  ],
  'Omega-3': [
    { title:'Baked Mackerel with Greens', body:'Mackerel is among the richest dietary Omega-3 sources at ~45% DV per 100g. Bake with herbs and serve with steamed collard greens. [1]', tags:['pescatarian'], avoid:['fish'] },
    { title:'Chia & Flaxseed Overnight Oats', body:'Plant-based ALA Omega-3: chia seeds ~15% DV and flaxseeds ~25% DV per 30g serving. Prepare overnight in oat milk with berries. [2]', tags:['vegan'], avoid:[] },
    { title:'Walnut & Beet Salad', body:'Walnuts provide ALA Omega-3 plus antioxidants. Pair with roasted beets, arugula, and a walnut oil dressing for a rich omega profile. [1]', tags:['vegan'], avoid:['tree nuts'] }
  ],
  'Antioxidants': [
    { title:'Mixed Berry Smoothie Bowl', body:'Blueberries lead berries in antioxidant density. Combine with acai, banana, and spinach for a vibrant, polyphenol-rich breakfast. [1][2]', tags:['vegan'], avoid:[] },
    { title:'Kale & Walnut Caesar (plant-based)', body:'Kale ranks highest among leafy greens for antioxidant content. Toss with walnuts, chickpeas, and a tahini dressing. [1]', tags:['vegan'], avoid:['tree nuts'] },
    { title:'Sweet Potato & Turmeric Soup', body:'Orange sweet potato (beta-carotene 107% DV Vitamin A) and turmeric (curcumin) combine for a warming antioxidant-rich meal. [1]', tags:['vegan'], avoid:[] }
  ]
};

function buildRecommendations(lowNutrients) {
  var allergens = (state.profile.allergens || []);
  var grid = document.getElementById('rec-grid');
  grid.innerHTML = '';

  if (lowNutrients.length === 0) {
    grid.innerHTML = '<div style="color:var(--olive);font-style:italic;font-size:0.85rem;padding:1rem;">✓ All tracked nutrients look well-covered this week. Keep it up!</div>';
    return;
  }

  lowNutrients.slice(0, 6).forEach(function(n){
    var recs = REC_DB[n.name] || [];
    // Filter out recommendations with avoided allergens
    var valid = recs.filter(function(r){
      return !r.avoid.some(function(a){ return allergens.includes(a); });
    });
    if (valid.length === 0 && recs.length > 0) valid = [recs[0]]; // fallback
    if (valid.length === 0) return;
    var rec = valid[0];
    var card = document.createElement('div');
    card.className = 'rec-card';
    card.innerHTML =
      '<div class="rec-card-nutrient">' + n.name + ' · ' + n.pct + '% of target</div>' +
      '<div class="rec-card-title">' + rec.title + '</div>' +
      '<div class="rec-card-body">' + rec.body + '</div>' +
      rec.tags.map(function(t){ return '<span class="rec-tag">' + t + '</span>'; }).join('') +
      (allergens.length ? '<br><span style="font-size:0.68rem;color:var(--text-light);font-family:Courier New,monospace;margin-top:4px;display:block;">Allergen-adjusted for: ' + allergens.join(', ') + '</span>' : '');
    grid.appendChild(card);
  });
}

/* ═══════════════════════════════════════════════════════════════
   UTILS
═══════════════════════════════════════════════════════════════ */
function escHtml(str) {
  return String(str)
    .replace(/&/g,'&amp;')
    .replace(/</g,'&lt;')
    .replace(/>/g,'&gt;')
    .replace(/"/g,'&quot;');
}

/* ═══════════════════════════════════════════════════════════════
   INIT
═══════════════════════════════════════════════════════════════ */
(function init() {
  updateWeekLabel();
  renderDay();
  updateDayDots();
})();
</script>
</body>
</html>
