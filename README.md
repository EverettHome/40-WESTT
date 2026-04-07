<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="theme-color" content="#10131a" />
  <title>40 Westt Service Coach</title>
  <link rel="manifest" href="manifest.json" />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="topbar glass">
    <h1>40 Westt Service Coach</h1>
    <div class="topbar-actions">
      <button id="theme-toggle-btn" class="ghost-btn" type="button" aria-label="Open appearance settings">Appearance</button>
      <button id="quick-search-btn" class="ghost-btn" type="button" aria-label="Open search">Search</button>
    </div>
  </header>

  <main>
    <section class="view active" data-view="dashboard">
      <div class="study-focus glass" id="study-focus"></div>
      <div class="panel glass" id="appearance-panel">
        <div class="panel-head">
          <div>
            <p class="eyebrow">Appearance</p>
            <h3>Readable presets for every page</h3>
          </div>
          <button id="cycle-theme-btn" class="ghost-btn" type="button">Next preset</button>
        </div>
        <div class="stack">
          <p class="muted">Switch between dark, light, and nine fixed luxury presets. Each theme keeps text, controls, and cards bright enough to stay legible across the app.</p>
          <div class="theme-mode-row" role="group" aria-label="Theme mode">
            <button class="chip theme-mode-btn" type="button" data-theme-mode="dark">Dark</button>
            <button class="chip theme-mode-btn" type="button" data-theme-mode="light">Light</button>
          </div>
          <div id="theme-swatches" class="theme-swatches" role="group" aria-label="Theme presets"></div>
        </div>
      </div>
      <!-- other dashboard content -->
    </section>
    <!-- other views -->
  </main>

  <script src="app.js"></script>
</body>
</html>
  
:root{
  --bg:#10131a;
  --bg-2:#171c25;
  --panel:rgba(24,30,40,.88);
  --panel-solid:#171d27;
  --card:#1b2230;
  --card-2:#20293a;
  --line:rgba(255,255,255,.12);
  --line-strong:rgba(255,255,255,.18);
  --text:#f6f8fc;
  --text-strong:#ffffff;
  --muted:#d1d8e3;
  --gold:#e0c37a;
  --gold-2:#9f8244;
  --accent:#e0c37a;
  --accent-contrast:#10131a;
  --danger:#ff8f79;
  --ok:#84ddb0;
  --shadow:0 18px 50px rgba(0,0,0,.28);
  --radius:22px;
  --radius-sm:16px;
  --nav-h:74px;
}

html,body{margin:0;padding:0;background:
  radial-gradient(circle at top, color-mix(in srgb, var(--accent) 14%, transparent), transparent 24%),
  linear-gradient(180deg,var(--bg) 0%,var(--bg-2) 100%);
  color:var(--text);font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","Segoe UI",Roboto,Arial,sans-serif;min-height:100%}

.glass{backdrop-filter:blur(18px);background:var(--panel);border:1px solid var(--line-strong);box-shadow:var(--shadow)}

.stat{background:color-mix(in srgb, var(--card) 86%, white 14%);border:1px solid var(--line);padding:12px;border-radius:18px;text-align:center}

.stat span{display:block;font-size:1.4rem;font-weight:700;color:var(--accent)}

.module-card{padding:16px;min-height:108px;background:linear-gradient(180deg,color-mix(in srgb, var(--card) 82%, white 18%),color-mix(in srgb, var(--card-2) 90%, transparent 10%));border:1px solid var(--line);transition:transform .18s ease, border-color .18s ease, box-shadow .18s ease, background .18s ease}
.module-card p{margin:0 0 6px}
.module-card:hover,.module-card:focus-visible,
.info-card:hover,.lane-card:hover,.target-card:hover,.search-result:hover,.debrief-card:hover,
.item-card:hover,.accordion:hover,.result-block:hover,.drill-choice:hover,.flashcard:hover{
  transform:translateY(-2px);
  border-color:var(--line-strong);
  box-shadow:0 12px 28px rgba(0,0,0,.16);
}
.module-card:active,.drill-choice:active,.chip:active,.ghost-btn:active,.primary-btn:active{transform:translateY(0) scale(.99)}

.primary-btn,.ghost-btn,.nav-btn,.chip,.drill-choice{
  border-radius:14px;border:1px solid var(--line);padding:12px 14px;background:color-mix(in srgb, var(--card) 85%, white 15%);color:var(--text);transition:transform .16s ease, border-color .16s ease, background .16s ease, box-shadow .16s ease
}

.primary-btn{background:linear-gradient(180deg,var(--accent),color-mix(in srgb, var(--accent) 74%, black 26%));color:var(--accent-contrast);font-weight:800;border-color:color-mix(in srgb, var(--accent) 58%, white 42%)}

.primary-btn.secondary{background:color-mix(in srgb, var(--card) 86%, white 14%);color:var(--text)}

input,select,textarea,.search-input{width:100%;padding:14px 14px;border-radius:16px;border:1px solid var(--line-strong);background:color-mix(in srgb, var(--panel-solid) 88%, white 12%);color:var(--text-strong)}
input::placeholder,textarea::placeholder,.search-input::placeholder{color:color-mix(in srgb, var(--muted) 86%, transparent 14%)}
input:focus,select:focus,textarea:focus,.search-input:focus,
.primary-btn:focus-visible,.ghost-btn:focus-visible,.nav-btn:focus-visible,.chip:focus-visible,.drill-choice:focus-visible,.module-card:focus-visible{
  outline:none;
  border-color:color-mix(in srgb, var(--accent) 70%, white 30%);
  box-shadow:0 0 0 3px color-mix(in srgb, var(--accent) 18%, transparent);
}

.accordion{overflow:hidden;border:1px solid var(--line);background:color-mix(in srgb, var(--card) 84%, white 16%);transition:transform .18s ease, border-color .18s ease, box-shadow .18s ease}

.item-card,.info-card,.lane-card,.target-card,.search-result,.debrief-card{
  background:linear-gradient(180deg,color-mix(in srgb, var(--card) 88%, white 12%),color-mix(in srgb, var(--card-2) 92%, transparent 8%));border:1px solid var(--line);padding:14px;border-radius:18px;transition:transform .18s ease, border-color .18s ease, box-shadow .18s ease
}

.badge,.pill{display:inline-flex;align-items:center;gap:6px;padding:6px 10px;border-radius:999px;font-size:.75rem;background:color-mix(in srgb, var(--accent) 18%, transparent);color:color-mix(in srgb, var(--accent) 82%, var(--text) 18%);border:1px solid color-mix(in srgb, var(--accent) 28%, transparent)}

.pill.alt{background:color-mix(in srgb, var(--card-2) 82%, white 18%);color:var(--muted);border-color:var(--line)}

.item-grid b,.info-card b,.lane-card b,.target-card b,.result-block b{color:color-mix(in srgb, var(--accent) 74%, var(--text) 26%)}

.flashcard{min-height:240px;padding:18px;border-radius:24px;background:linear-gradient(180deg,color-mix(in srgb, var(--accent) 22%, var(--card) 78%),color-mix(in srgb, var(--card-2) 90%, transparent 10%));border:1px solid color-mix(in srgb, var(--accent) 34%, transparent);display:flex;align-items:center;justify-content:center;text-align:center;font-size:1.05rem;line-height:1.55;transition:transform .18s ease, border-color .18s ease, box-shadow .18s ease}

.bottom-nav{position:fixed;left:0;right:0;bottom:0;z-index:50;padding:8px 10px max(8px, env(safe-area-inset-bottom));display:grid;grid-template-columns:repeat(9,1fr);gap:6px;border-top:1px solid var(--line);background:color-mix(in srgb, var(--bg) 90%, transparent 10%);backdrop-filter:blur(18px)}

.nav-btn.active{background:color-mix(in srgb, var(--accent) 20%, transparent);color:color-mix(in srgb, var(--accent) 80%, var(--text) 20%);border-color:color-mix(in srgb, var(--accent) 40%, transparent)}

.result-block{padding:12px;border-radius:16px;background:linear-gradient(180deg,color-mix(in srgb, var(--card) 88%, white 12%),color-mix(in srgb, var(--card-2) 94%, transparent 6%));border:1px solid var(--line);transition:transform .18s ease, border-color .18s ease, box-shadow .18s ease}

.empty{padding:14px;border-radius:16px;background:color-mix(in srgb, var(--card) 90%, white 10%);color:var(--muted);border:1px dashed var(--line)}

.topbar-actions{display:flex;gap:8px;align-items:center}
#appearance-panel{margin-bottom:14px}
.theme-mode-row{display:flex;gap:8px;flex-wrap:wrap}
.theme-swatches{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}
.theme-swatch{display:grid;gap:8px;text-align:left;padding:12px;border-radius:16px;border:1px solid var(--line);background:linear-gradient(180deg,color-mix(in srgb, var(--card) 86%, white 14%),color-mix(in srgb, var(--card-2) 92%, transparent 8%));color:var(--text);transition:transform .16s ease, border-color .16s ease, box-shadow .16s ease}
.theme-swatch.active,.theme-mode-btn.active{border-color:color-mix(in srgb, var(--accent) 48%, white 12%);box-shadow:0 0 0 2px color-mix(in srgb, var(--accent) 16%, transparent)}
.theme-swatch-name{font-weight:700;font-size:.92rem}
.theme-preview{display:grid;grid-template-columns:repeat(3,1fr);gap:6px}
.theme-preview span{display:block;height:18px;border-radius:999px;border:1px solid rgba(255,255,255,.14)}
body[data-theme-mode="light"] .theme-preview span{border-color:rgba(0,0,0,.12)}

@media(max-width:560px){
  .topbar{align-items:center}
  .topbar{padding:14px}
  .topbar-actions{width:100%;justify-content:flex-end}
  .theme-swatches{grid-template-columns:repeat(2,minmax(0,1fr))}
  .module-card p,.item-grid p,.info-card p,.lane-card p,.target-card p,.debrief-card p,.search-result p,.result-block span{font-size:.97rem;line-height:1.55}
}

const STORAGE_KEYS = {
  debriefs: 'westt-debriefs-v1',
  drillCount: 'westt-drill-count-v1',
  themeMode: 'westt-theme-mode-v1',
  themePreset: 'westt-theme-preset-v1'
};

const THEME_PRESETS = {
  obsidian: { name: 'Obsidian Gold', modes: { dark: { bg:'#10131a', bg2:'#171c25', panel:'rgba(24,30,40,.88)', panelSolid:'#171d27', card:'#1b2230', card2:'#20293a', line:'rgba(255,255,255,.12)', lineStrong:'rgba(255,255,255,.18)', text:'#f6f8fc', textStrong:'#ffffff', muted:'#d1d8e3', accent:'#e0c37a', accentContrast:'#10131a', shadow:'0 18px 50px rgba(0,0,0,.28)' }, light: { bg:'#f5f1e8', bg2:'#ece5d8', panel:'rgba(255,252,247,.92)', panelSolid:'#f7f2e9', card:'#fffdfa', card2:'#f2ebdf', line:'rgba(70,54,26,.14)', lineStrong:'rgba(70,54,26,.22)', text:'#1f1a13', textStrong:'#15110d', muted:'#5b5144', accent:'#9e7b39', accentContrast:'#fffdf8', shadow:'0 18px 40px rgba(72,52,18,.10)' } } },
  graphite: { name: 'Graphite Blue', modes: { dark: { bg:'#0f1722', bg2:'#182232', panel:'rgba(23,33,49,.9)', panelSolid:'#182334', card:'#1c2a3d', card2:'#22334a', line:'rgba(255,255,255,.12)', lineStrong:'rgba(255,255,255,.18)', text:'#f5f8ff', textStrong:'#ffffff', muted:'#ced8e8', accent:'#7ec8ff', accentContrast:'#0d1a26', shadow:'0 18px 50px rgba(0,0,0,.26)' }, light: { bg:'#eff5fb', bg2:'#dfeaf7', panel:'rgba(255,255,255,.93)', panelSolid:'#f7fbff', card:'#ffffff', card2:'#eaf2fb', line:'rgba(33,61,93,.13)', lineStrong:'rgba(33,61,93,.20)', text:'#142131', textStrong:'#0d1825', muted:'#4f647b', accent:'#256ea8', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(30,72,109,.10)' } } },
  emerald: { name: 'Emerald Reserve', modes: { dark: { bg:'#0f1716', bg2:'#172320', panel:'rgba(20,34,31,.9)', panelSolid:'#172623', card:'#1d2e2a', card2:'#243833', line:'rgba(255,255,255,.11)', lineStrong:'rgba(255,255,255,.17)', text:'#f5fbf8', textStrong:'#ffffff', muted:'#c8ddd5', accent:'#6bc3a0', accentContrast:'#0f1a17', shadow:'0 18px 50px rgba(0,0,0,.24)' }, light: { bg:'#eef7f3', bg2:'#dfeee7', panel:'rgba(255,255,255,.93)', panelSolid:'#f8fcfa', card:'#ffffff', card2:'#e6f1ec', line:'rgba(34,82,66,.13)', lineStrong:'rgba(34,82,66,.19)', text:'#14241f', textStrong:'#0e1916', muted:'#4d665d', accent:'#2c8b68', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(26,86,63,.10)' } } },
  burgundy: { name: 'Burgundy Cellar', modes: { dark: { bg:'#181015', bg2:'#231721', panel:'rgba(38,23,33,.9)', panelSolid:'#281924', card:'#33202a', card2:'#3e2734', line:'rgba(255,255,255,.11)', lineStrong:'rgba(255,255,255,.17)', text:'#fcf6f9', textStrong:'#ffffff', muted:'#dfccd5', accent:'#d58ca5', accentContrast:'#26141c', shadow:'0 18px 50px rgba(0,0,0,.25)' }, light: { bg:'#faf0f4', bg2:'#f1e1e8', panel:'rgba(255,255,255,.94)', panelSolid:'#fff8fa', card:'#ffffff', card2:'#f7e8ee', line:'rgba(101,49,68,.13)', lineStrong:'rgba(101,49,68,.19)', text:'#27161c', textStrong:'#1a0f13', muted:'#6c4f5b', accent:'#a34667', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(120,54,78,.10)' } } },
  aubergine: { name: 'Aubergine Velvet', modes: { dark: { bg:'#140f1b', bg2:'#1d1628', panel:'rgba(31,23,45,.9)', panelSolid:'#21182f', card:'#2a203b', card2:'#35284b', line:'rgba(255,255,255,.11)', lineStrong:'rgba(255,255,255,.17)', text:'#faf7ff', textStrong:'#ffffff', muted:'#d9d0eb', accent:'#b89df3', accentContrast:'#191126', shadow:'0 18px 50px rgba(0,0,0,.26)' }, light: { bg:'#f5f1fb', bg2:'#e8e0f5', panel:'rgba(255,255,255,.94)', panelSolid:'#fcfbff', card:'#ffffff', card2:'#f1ebfb', line:'rgba(71,56,112,.13)', lineStrong:'rgba(71,56,112,.19)', text:'#1f1930', textStrong:'#130f20', muted:'#5f5678', accent:'#7056b3', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(79,64,129,.10)' } } },
  copper: { name: 'Copper House', modes: { dark: { bg:'#17110d', bg2:'#241a14', panel:'rgba(38,28,22,.9)', panelSolid:'#261b15', card:'#33251c', card2:'#423026', line:'rgba(255,255,255,.11)', lineStrong:'rgba(255,255,255,.17)', text:'#fcf8f4', textStrong:'#ffffff', muted:'#e0d1c5', accent:'#d79a68', accentContrast:'#24150b', shadow:'0 18px 50px rgba(0,0,0,.26)' }, light: { bg:'#faf4ee', bg2:'#f1e3d5', panel:'rgba(255,255,255,.94)', panelSolid:'#fff9f4', card:'#ffffff', card2:'#f8ecdf', line:'rgba(104,66,40,.13)', lineStrong:'rgba(104,66,40,.20)', text:'#251910', textStrong:'#180f09', muted:'#6d5648', accent:'#aa6130', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(119,76,48,.10)' } } },
  slate: { name: 'Slate Silver', modes: { dark: { bg:'#111417', bg2:'#1a2027', panel:'rgba(24,29,35,.9)', panelSolid:'#191f26', card:'#202731', card2:'#27313c', line:'rgba(255,255,255,.11)', lineStrong:'rgba(255,255,255,.17)', text:'#f7f9fc', textStrong:'#ffffff', muted:'#d3d9e2', accent:'#b9c7da', accentContrast:'#11161d', shadow:'0 18px 50px rgba(0,0,0,.25)' }, light: { bg:'#f1f4f7', bg2:'#e3e8ee', panel:'rgba(255,255,255,.94)', panelSolid:'#fafcff', card:'#ffffff', card2:'#edf1f6', line:'rgba(51,67,86,.12)', lineStrong:'rgba(51,67,86,.18)', text:'#18202a', textStrong:'#10161d', muted:'#566575', accent:'#607387', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(65,82,101,.10)' } } },
  sapphire: { name: 'Sapphire Ink', modes: { dark: { bg:'#0e1520', bg2:'#152033', panel:'rgba(21,31,49,.9)', panelSolid:'#172238', card:'#1c2941', card2:'#243553', line:'rgba(255,255,255,.11)', lineStrong:'rgba(255,255,255,.17)', text:'#f4f8ff', textStrong:'#ffffff', muted:'#ccd8eb', accent:'#8db1ff', accentContrast:'#0e1830', shadow:'0 18px 50px rgba(0,0,0,.25)' }, light: { bg:'#eef3ff', bg2:'#dde7fb', panel:'rgba(255,255,255,.94)', panelSolid:'#f8fbff', card:'#ffffff', card2:'#e8eefb', line:'rgba(41,71,126,.12)', lineStrong:'rgba(41,71,126,.18)', text:'#12203a', textStrong:'#0b162b', muted:'#4c6187', accent:'#355ea8', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(46,82,142,.10)' } } },
  olive: { name: 'Olive Terrace', modes: { dark: { bg:'#14170f', bg2:'#1c2315', panel:'rgba(28,35,21,.9)', panelSolid:'#1d2617', card:'#26311e', card2:'#314026', line:'rgba(255,255,255,.11)', lineStrong:'rgba(255,255,255,.17)', text:'#f8fbf2', textStrong:'#ffffff', muted:'#d5dfc8', accent:'#b8c46e', accentContrast:'#161b0d', shadow:'0 18px 50px rgba(0,0,0,.25)' }, light: { bg:'#f4f7eb', bg2:'#e8eed9', panel:'rgba(255,255,255,.94)', panelSolid:'#fbfdf7', card:'#ffffff', card2:'#eef3e3', line:'rgba(80,96,46,.12)', lineStrong:'rgba(80,96,46,.18)', text:'#1d2412', textStrong:'#12180b', muted:'#5a6744', accent:'#6e7f31', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(86,104,49,.10)' } } },
  rosewood: { name: 'Rosewood Noir', modes: { dark: { bg:'#170f10', bg2:'#251719', panel:'rgba(38,23,25,.9)', panelSolid:'#27181a', card:'#341f22', card2:'#45282c', line:'rgba(255,255,255,.11)', lineStrong:'rgba(255,255,255,.17)', text:'#fdf7f7', textStrong:'#ffffff', muted:'#e1d0d2', accent:'#f0a1a5', accentContrast:'#2a1417', shadow:'0 18px 50px rgba(0,0,0,.25)' }, light: { bg:'#fbf1f2', bg2:'#f2e0e2', panel:'rgba(255,255,255,.94)', panelSolid:'#fff9f9', card:'#ffffff', card2:'#f8e8e9', line:'rgba(108,61,67,.12)', lineStrong:'rgba(108,61,67,.18)', text:'#281517', textStrong:'#190d0e', muted:'#6e5054', accent:'#b24f56', accentContrast:'#ffffff', shadow:'0 18px 40px rgba(113,65,71,.10)' } } }
};
const THEME_ORDER = Object.keys(THEME_PRESETS);

const state = {
  debriefs: [],
  drillCount: 0,
  themeMode: localStorage.getItem(STORAGE_KEYS.themeMode) || 'dark',
  themePreset: localStorage.getItem(STORAGE_KEYS.themePreset) || 'obsidian'
};

function saveDebriefs() {
  localStorage.setItem(STORAGE_KEYS.debriefs, JSON.stringify(state.debriefs));
}

function getThemePalette() {
  const preset = THEME_PRESETS[state.themePreset] || THEME_PRESETS.obsidian;
  return preset.modes[state.themeMode] || preset.modes.dark;
}

function applyTheme() {
  const palette = getThemePalette();
  const root = document.documentElement;
  root.style.setProperty('--bg', palette.bg);
  root.style.setProperty('--bg-2', palette.bg2);
  root.style.setProperty('--panel', palette.panel);
  root.style.setProperty('--panel-solid', palette.panelSolid);
  root.style.setProperty('--card', palette.card);
  root.style.setProperty('--card-2', palette.card2);
  root.style.setProperty('--line', palette.line);
  root.style.setProperty('--line-strong', palette.lineStrong);
  root.style.setProperty('--text', palette.text);
  root.style.setProperty('--text-strong', palette.textStrong);
  root.style.setProperty('--muted', palette.muted);
  root.style.setProperty('--accent', palette.accent);
  root.style.setProperty('--accent-contrast', palette.accentContrast);
  root.style.setProperty('--shadow', palette.shadow);
  document.body.dataset.themeMode = state.themeMode;
  const themeColor = state.themeMode === 'light' ? palette.panelSolid : palette.bg;
  const themeMeta = document.querySelector('meta[name="theme-color"]');
  if (themeMeta) themeMeta.setAttribute('content', themeColor);
}

function saveThemeState() {
  localStorage.setItem(STORAGE_KEYS.themeMode, state.themeMode);
  localStorage.setItem(STORAGE_KEYS.themePreset, state.themePreset);
}

function setThemeMode(mode) {
  state.themeMode = mode === 'light' ? 'light' : 'dark';
  applyTheme();
  saveThemeState();
  renderThemeControls();
}

function setThemePreset(presetKey) {
  if (!THEME_PRESETS[presetKey]) return;
  state.themePreset = presetKey;
  applyTheme();
  saveThemeState();
  renderThemeControls();
}

function cycleThemePreset() {
  const currentIndex = THEME_ORDER.indexOf(state.themePreset);
  const nextIndex = currentIndex >= 0 ? (currentIndex + 1) % THEME_ORDER.length : 0;
  setThemePreset(THEME_ORDER[nextIndex]);
}

function renderThemeControls() {
  const swatches = document.getElementById('theme-swatches');
  if (!swatches) return;
  swatches.innerHTML = THEME_ORDER.map(key => {
    const preset = THEME_PRESETS[key];
    const preview = preset.modes[state.themeMode] || preset.modes.dark;
    return `
      <button class="theme-swatch ${key === state.themePreset ? 'active' : ''}" type="button" data-theme-preset="${escapeHtml(key)}" aria-pressed="${key === state.themePreset ? 'true' : 'false'}">
        <span class="theme-swatch-name">${escapeHtml(preset.name)}</span>
        <span class="theme-preview" aria-hidden="true">
          <span style="background:${preview.bg}"></span>
          <span style="background:${preview.card}"></span>
          <span style="background:${preview.accent}"></span>
        </span>
      </button>
    `;
  }).join('');

  document.querySelectorAll('.theme-mode-btn').forEach(btn => {
    btn.classList.toggle('active', btn.dataset.themeMode === state.themeMode);
    btn.setAttribute('aria-pressed', btn.dataset.themeMode === state.themeMode ? 'true' : 'false');
  });

  swatches.querySelectorAll('[data-theme-preset]').forEach(btn => {
    btn.addEventListener('click', () => setThemePreset(btn.dataset.themePreset));
  });
}

function initNav() {
  // existing nav button listeners
  // ...
  document.getElementById('quick-search-btn').addEventListener('click', () => setView('search'));
  document.getElementById('theme-toggle-btn').addEventListener('click', () => {
    setView('dashboard');
    document.getElementById('appearance-panel')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
}

function renderDashboard() {
  // existing dashboard rendering code
}

function initThemeControls() {
  document.querySelectorAll('.theme-mode-btn').forEach(btn => {
    btn.addEventListener('click', () => setThemeMode(btn.dataset.themeMode));
  });
  document.getElementById('cycle-theme-btn')?.addEventListener('click', cycleThemePreset);
  renderThemeControls();
}

function init() {
  applyTheme();
  initNav();
  initInputs();
  initThemeControls();
  renderDashboard();
  // other initialization code
}
