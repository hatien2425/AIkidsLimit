# AIkidsLimit
Limit kids from AI apps 
<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KidShield — AI Parental Controls</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Sora:wght@300;400;600&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0f1623;
  --surface: #161e2e;
  --card: #1c2740;
  --border: rgba(255,255,255,0.07);
  --accent: #4f8ef7;
  --accent2: #f76b4f;
  --green: #4fcf8e;
  --yellow: #f7c74f;
  --red: #f74f6b;
  --text: #e8edf8;
  --muted: rgba(232,237,248,0.45);
  --radius: 16px;
}

- { margin:0; padding:0; box-sizing:border-box; }

body {
background: var(–bg);
color: var(–text);
font-family: ‘Sora’, sans-serif;
min-height: 100vh;
padding-bottom: 40px;
}

/* ── TOP NAV ── */
.nav {
display: flex;
align-items: center;
justify-content: space-between;
padding: 18px 20px;
border-bottom: 1px solid var(–border);
position: sticky;
top: 0;
background: rgba(15,22,35,0.95);
backdrop-filter: blur(12px);
z-index: 100;
}

.logo {
font-family: ‘Nunito’, sans-serif;
font-weight: 900;
font-size: 1.3rem;
display: flex;
align-items: center;
gap: 8px;
}

.logo-icon {
background: linear-gradient(135deg, var(–accent), #7b5ff7);
border-radius: 10px;
width: 34px; height: 34px;
display: flex; align-items: center; justify-content: center;
font-size: 18px;
}

.pin-btn {
background: rgba(255,255,255,0.06);
border: 1px solid var(–border);
color: var(–muted);
padding: 8px 16px;
border-radius: 30px;
font-size: 12px;
font-family: ‘Sora’, sans-serif;
cursor: pointer;
display: flex; align-items: center; gap: 6px;
transition: all 0.2s;
}
.pin-btn:hover { background: rgba(255,255,255,0.1); color: var(–text); }

/* ── TABS ── */
.tabs {
display: flex;
gap: 4px;
padding: 16px 20px 0;
overflow-x: auto;
}

.tab {
padding: 9px 18px;
border-radius: 30px;
font-size: 13px;
font-weight: 600;
cursor: pointer;
white-space: nowrap;
border: 1px solid transparent;
transition: all 0.2s;
color: var(–muted);
background: transparent;
}

.tab.active {
background: var(–accent);
color: #fff;
box-shadow: 0 4px 16px rgba(79,142,247,0.3);
}

.tab:not(.active):hover {
border-color: var(–border);
color: var(–text);
background: var(–card);
}

/* ── MAIN ── */
.main { padding: 20px; max-width: 600px; margin: 0 auto; }

.page { display: none; }
.page.active { display: block; animation: fadeIn 0.3s ease; }

@keyframes fadeIn { from { opacity:0; transform:translateY(8px); } to { opacity:1; transform:translateY(0); } }

/* ── SECTION HEADER ── */
.section-label {
font-size: 10px;
letter-spacing: 3px;
text-transform: uppercase;
color: var(–muted);
margin: 24px 0 12px;
}

/* ── PROFILE CARDS ── */
.profiles-grid {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 12px;
margin-bottom: 8px;
}

.profile-card {
background: var(–card);
border: 1px solid var(–border);
border-radius: var(–radius);
padding: 18px;
cursor: pointer;
transition: all 0.2s;
position: relative;
}

.profile-card:hover { border-color: var(–accent); transform: translateY(-2px); }
.profile-card.selected { border-color: var(–accent); background: rgba(79,142,247,0.1); }

.profile-avatar {
width: 48px; height: 48px;
border-radius: 50%;
font-size: 24px;
display: flex; align-items: center; justify-content: center;
margin-bottom: 10px;
}

.profile-name {
font-family: ‘Nunito’, sans-serif;
font-weight: 800;
font-size: 15px;
}

.profile-age { font-size: 11px; color: var(–muted); margin-top: 2px; }

.status-dot {
position: absolute;
top: 14px; right: 14px;
width: 8px; height: 8px;
border-radius: 50%;
}

.dot-green { background: var(–green); box-shadow: 0 0 6px var(–green); }
.dot-red   { background: var(–red);   box-shadow: 0 0 6px var(–red); }
.dot-yellow{ background: var(–yellow);box-shadow: 0 0 6px var(–yellow); }

.add-profile {
background: transparent;
border: 1px dashed rgba(255,255,255,0.15);
border-radius: var(–radius);
padding: 18px;
cursor: pointer;
transition: all 0.2s;
display: flex;
flex-direction: column;
align-items: flex-start;
color: var(–muted);
font-family: ‘Sora’, sans-serif;
}

.add-profile:hover { border-color: var(–accent); color: var(–accent); }
.add-profile .plus { font-size: 28px; margin-bottom: 8px; }
.add-profile span { font-size: 13px; font-weight: 600; }

/* ── CARDS ── */
.card {
background: var(–card);
border: 1px solid var(–border);
border-radius: var(–radius);
padding: 20px;
margin-bottom: 12px;
}

.card-title {
font-family: ‘Nunito’, sans-serif;
font-weight: 800;
font-size: 15px;
margin-bottom: 4px;
display: flex; align-items: center; gap: 8px;
}

.card-sub { font-size: 12px; color: var(–muted); margin-bottom: 16px; }

/* ── TOGGLE ── */
.toggle-row {
display: flex;
align-items: center;
justify-content: space-between;
padding: 12px 0;
border-bottom: 1px solid var(–border);
}
.toggle-row:last-child { border-bottom: none; padding-bottom: 0; }

.toggle-info {}
.toggle-label { font-size: 14px; font-weight: 600; }
.toggle-desc  { font-size: 11px; color: var(–muted); margin-top: 2px; }

.toggle {
position: relative;
width: 44px; height: 24px;
flex-shrink: 0;
}
.toggle input { opacity: 0; width: 0; height: 0; }
.slider {
position: absolute;
inset: 0;
background: rgba(255,255,255,0.1);
border-radius: 24px;
cursor: pointer;
transition: 0.3s;
}
.slider::before {
content: ‘’;
position: absolute;
width: 18px; height: 18px;
left: 3px; bottom: 3px;
background: #fff;
border-radius: 50%;
transition: 0.3s;
}
.toggle input:checked + .slider { background: var(–green); }
.toggle input:checked + .slider::before { transform: translateX(20px); }

/* ── TIME SLIDER ── */
.time-display {
text-align: center;
margin: 12px 0;
}
.time-value {
font-family: ‘Nunito’, sans-serif;
font-weight: 900;
font-size: 2.8rem;
color: var(–accent);
line-height: 1;
}
.time-unit { font-size: 13px; color: var(–muted); margin-top: 4px; }

input[type=“range”] {
width: 100%;
height: 6px;
background: rgba(255,255,255,0.1);
border-radius: 6px;
outline: none;
-webkit-appearance: none;
cursor: pointer;
margin: 12px 0;
}
input[type=“range”]::-webkit-slider-thumb {
-webkit-appearance: none;
width: 22px; height: 22px;
border-radius: 50%;
background: var(–accent);
box-shadow: 0 0 12px rgba(79,142,247,0.5);
cursor: pointer;
}

.time-labels {
display: flex;
justify-content: space-between;
font-size: 11px;
color: var(–muted);
}

/* ── SCHEDULE GRID ── */
.schedule-grid {
display: grid;
grid-template-columns: repeat(7, 1fr);
gap: 6px;
margin-top: 12px;
}

.day-btn {
aspect-ratio: 1;
border-radius: 10px;
border: 1px solid var(–border);
background: transparent;
color: var(–muted);
font-size: 11px;
font-weight: 700;
cursor: pointer;
transition: all 0.2s;
font-family: ‘Nunito’, sans-serif;
}

.day-btn.on {
background: var(–accent);
border-color: var(–accent);
color: #fff;
box-shadow: 0 2px 10px rgba(79,142,247,0.3);
}

/* ── CONTENT FILTERS ── */
.filter-chip-grid {
display: flex;
flex-wrap: wrap;
gap: 8px;
margin-top: 12px;
}

.filter-chip {
padding: 7px 14px;
border-radius: 20px;
border: 1px solid var(–border);
background: transparent;
color: var(–muted);
font-size: 12px;
font-weight: 600;
cursor: pointer;
transition: all 0.2s;
font-family: ‘Sora’, sans-serif;
display: flex; align-items: center; gap: 6px;
}

.filter-chip.blocked {
background: rgba(247,79,107,0.15);
border-color: var(–red);
color: var(–red);
}

.filter-chip.allowed {
background: rgba(79,207,142,0.12);
border-color: var(–green);
color: var(–green);
}

/* ── KEYWORD INPUT ── */
.keyword-input-row {
display: flex;
gap: 8px;
margin-top: 12px;
}

.kw-input {
flex: 1;
background: rgba(255,255,255,0.05);
border: 1px solid var(–border);
border-radius: 10px;
padding: 10px 14px;
color: var(–text);
font-family: ‘Sora’, sans-serif;
font-size: 13px;
outline: none;
transition: border-color 0.2s;
}
.kw-input:focus { border-color: var(–accent); }
.kw-input::placeholder { color: var(–muted); }

.kw-add {
background: var(–accent);
border: none;
border-radius: 10px;
color: #fff;
padding: 10px 16px;
font-weight: 700;
cursor: pointer;
font-family: ‘Sora’, sans-serif;
font-size: 13px;
transition: opacity 0.2s;
}
.kw-add:hover { opacity: 0.85; }

.keywords-list {
display: flex;
flex-wrap: wrap;
gap: 6px;
margin-top: 10px;
}

.kw-tag {
background: rgba(247,199,79,0.12);
border: 1px solid var(–yellow);
color: var(–yellow);
padding: 5px 12px;
border-radius: 20px;
font-size: 12px;
display: flex; align-items: center; gap: 6px;
}

.kw-remove {
cursor: pointer;
opacity: 0.6;
font-size: 14px;
line-height: 1;
}
.kw-remove:hover { opacity: 1; }

/* ── USAGE STATS ── */
.stat-row {
display: flex;
align-items: center;
justify-content: space-between;
padding: 12px 0;
border-bottom: 1px solid var(–border);
}
.stat-row:last-child { border-bottom: none; }

.stat-left { display: flex; align-items: center; gap: 10px; }
.stat-icon {
width: 36px; height: 36px;
border-radius: 10px;
display: flex; align-items: center; justify-content: center;
font-size: 17px;
}

.stat-name { font-size: 13px; font-weight: 600; }
.stat-time { font-size: 11px; color: var(–muted); margin-top: 2px; }

.stat-bar-wrap { flex: 1; margin: 0 16px; }
.stat-bar-bg {
height: 6px;
background: rgba(255,255,255,0.07);
border-radius: 6px;
overflow: hidden;
}
.stat-bar-fill {
height: 100%;
border-radius: 6px;
transition: width 0.8s ease;
}

.stat-pct { font-size: 12px; color: var(–muted); min-width: 32px; text-align: right; }

/* ── BEDTIME ── */
.time-input-row {
display: flex;
gap: 12px;
margin-top: 12px;
}

.time-input-group { flex: 1; }
.time-input-label { font-size: 11px; color: var(–muted); margin-bottom: 6px; }
.time-input {
width: 100%;
background: rgba(255,255,255,0.05);
border: 1px solid var(–border);
border-radius: 10px;
padding: 10px 14px;
color: var(–text);
font-family: ‘Nunito’, sans-serif;
font-weight: 800;
font-size: 16px;
outline: none;
text-align: center;
transition: border-color 0.2s;
}
.time-input:focus { border-color: var(–accent); }

/* ── SAVE BTN ── */
.save-btn {
width: 100%;
background: linear-gradient(135deg, var(–accent), #7b5ff7);
border: none;
border-radius: var(–radius);
color: #fff;
padding: 16px;
font-family: ‘Nunito’, sans-serif;
font-weight: 900;
font-size: 16px;
cursor: pointer;
margin-top: 20px;
transition: opacity 0.2s, transform 0.1s;
box-shadow: 0 8px 24px rgba(79,142,247,0.25);
}
.save-btn:hover { opacity: 0.9; }
.save-btn:active { transform: scale(0.98); }

/* ── ALERT BANNER ── */
.alert-banner {
background: rgba(247,79,107,0.12);
border: 1px solid rgba(247,79,107,0.3);
border-radius: 12px;
padding: 14px 16px;
display: flex;
align-items: center;
gap: 12px;
margin-bottom: 12px;
font-size: 13px;
}
.alert-banner .alert-icon { font-size: 20px; flex-shrink: 0; }
.alert-title { font-weight: 700; color: var(–red); }
.alert-desc { font-size: 11px; color: var(–muted); margin-top: 2px; }

/* ── PIN MODAL ── */
.modal-overlay {
position: fixed;
inset: 0;
background: rgba(0,0,0,0.7);
backdrop-filter: blur(8px);
z-index: 200;
display: flex;
align-items: center;
justify-content: center;
padding: 20px;
opacity: 0;
pointer-events: none;
transition: opacity 0.3s;
}
.modal-overlay.open { opacity: 1; pointer-events: all; }

.modal {
background: var(–card);
border: 1px solid var(–border);
border-radius: 24px;
padding: 32px 28px;
width: 100%;
max-width: 340px;
text-align: center;
transform: translateY(20px);
transition: transform 0.3s;
}
.modal-overlay.open .modal { transform: translateY(0); }

.modal-title {
font-family: ‘Nunito’, sans-serif;
font-weight: 900;
font-size: 1.4rem;
margin-bottom: 6px;
}
.modal-sub { font-size: 13px; color: var(–muted); margin-bottom: 24px; }

.pin-dots {
display: flex;
justify-content: center;
gap: 14px;
margin-bottom: 24px;
}
.pin-dot {
width: 16px; height: 16px;
border-radius: 50%;
border: 2px solid var(–border);
transition: all 0.2s;
}
.pin-dot.filled { background: var(–accent); border-color: var(–accent); }

.pin-pad {
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 10px;
}
.pin-key {
background: rgba(255,255,255,0.05);
border: 1px solid var(–border);
border-radius: 14px;
padding: 16px;
font-family: ‘Nunito’, sans-serif;
font-weight: 800;
font-size: 18px;
color: var(–text);
cursor: pointer;
transition: all 0.15s;
}
.pin-key:hover { background: rgba(255,255,255,0.1); }
.pin-key:active { transform: scale(0.95); }
.pin-key.danger { color: var(–red); }

.pin-error { color: var(–red); font-size: 12px; margin-top: 12px; min-height: 18px; }

/* ── TOAST ── */
.toast {
position: fixed;
bottom: 24px;
left: 50%;
transform: translateX(-50%) translateY(80px);
background: var(–green);
color: #0f1623;
padding: 12px 24px;
border-radius: 30px;
font-weight: 700;
font-size: 14px;
font-family: ‘Nunito’, sans-serif;
z-index: 300;
transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
white-space: nowrap;
}
.toast.show { transform: translateX(-50%) translateY(0); }

</style>
</head>
<body>

<!-- NAV -->

<nav class="nav">
  <div class="logo">
    <div class="logo-icon">🛡️</div>
    KidShield
  </div>
  <button class="pin-btn" onclick="openPin()">🔐 Parent Lock</button>
</nav>

<!-- TABS -->

<div class="tabs">
  <button class="tab active" onclick="showPage('profiles', this)">👨‍👧 Profiles</button>
  <button class="tab" onclick="showPage('time', this)">⏱ Time Limits</button>
  <button class="tab" onclick="showPage('content', this)">🚫 Content Filter</button>
  <button class="tab" onclick="showPage('schedule', this)">📅 Schedule</button>
  <button class="tab" onclick="showPage('reports', this)">📊 Reports</button>
</div>

<div class="main">

  <!-- ═══ PROFILES PAGE ═══ -->

  <div class="page active" id="page-profiles">
    <p class="section-label">Active Profiles</p>

```
<div class="alert-banner">
  <div class="alert-icon">⚠️</div>
  <div>
    <div class="alert-title">Emma exceeded daily limit</div>
    <div class="alert-desc">Used 2h 15min of 1h 30min allowed today</div>
  </div>
</div>

<div class="profiles-grid">
  <div class="profile-card selected" onclick="selectProfile(this, 'Emma')">
    <div class="status-dot dot-red"></div>
    <div class="profile-avatar" style="background:rgba(247,107,79,0.2)">🧒</div>
    <div class="profile-name">Emma</div>
    <div class="profile-age">Age 9 · Limit: 1.5h</div>
  </div>
  <div class="profile-card" onclick="selectProfile(this, 'Liam')">
    <div class="status-dot dot-green"></div>
    <div class="profile-avatar" style="background:rgba(79,142,247,0.2)">👦</div>
    <div class="profile-name">Liam</div>
    <div class="profile-age">Age 12 · Limit: 2h</div>
  </div>
  <div class="profile-card" onclick="selectProfile(this, 'Sofia')">
    <div class="status-dot dot-yellow"></div>
    <div class="profile-avatar" style="background:rgba(247,199,79,0.2)">👧</div>
    <div class="profile-name">Sofia</div>
    <div class="profile-age">Age 7 · Limit: 1h</div>
  </div>
  <button class="add-profile" onclick="addProfile()">
    <span class="plus">＋</span>
    <span>Add Child</span>
  </button>
</div>

<p class="section-label">Today's Overview</p>

<div class="card">
  <div class="stat-row">
    <div class="stat-left">
      <div class="stat-icon" style="background:rgba(247,107,79,0.2)">🧒</div>
      <div>
        <div class="stat-name">Emma</div>
        <div class="stat-time">2h 15min used · 1h 30min limit</div>
      </div>
    </div>
    <div class="stat-bar-wrap">
      <div class="stat-bar-bg">
        <div class="stat-bar-fill" style="width:100%;background:var(--red)"></div>
      </div>
    </div>
    <div class="stat-pct" style="color:var(--red)">150%</div>
  </div>

  <div class="stat-row">
    <div class="stat-left">
      <div class="stat-icon" style="background:rgba(79,142,247,0.2)">👦</div>
      <div>
        <div class="stat-name">Liam</div>
        <div class="stat-time">45min used · 2h limit</div>
      </div>
    </div>
    <div class="stat-bar-wrap">
      <div class="stat-bar-bg">
        <div class="stat-bar-fill" style="width:37%;background:var(--green)"></div>
      </div>
    </div>
    <div class="stat-pct">37%</div>
  </div>

  <div class="stat-row">
    <div class="stat-left">
      <div class="stat-icon" style="background:rgba(247,199,79,0.2)">👧</div>
      <div>
        <div class="stat-name">Sofia</div>
        <div class="stat-time">52min used · 1h limit</div>
      </div>
    </div>
    <div class="stat-bar-wrap">
      <div class="stat-bar-bg">
        <div class="stat-bar-fill" style="width:87%;background:var(--yellow)"></div>
      </div>
    </div>
    <div class="stat-pct" style="color:var(--yellow)">87%</div>
  </div>
</div>
```

  </div>

  <!-- ═══ TIME LIMITS PAGE ═══ -->

  <div class="page" id="page-time">
    <p class="section-label">Daily Time Limit</p>

```
<div class="card">
  <div class="card-title">⏱ Screen Time Cap</div>
  <div class="card-sub">Maximum AI usage per day for selected child</div>
  <div class="time-display">
    <div class="time-value" id="timeVal">1.5</div>
    <div class="time-unit">hours per day</div>
  </div>
  <input type="range" min="0.5" max="6" step="0.5" value="1.5" oninput="updateTime(this.value)">
  <div class="time-labels"><span>30 min</span><span>3 hrs</span><span>6 hrs</span></div>
</div>

<p class="section-label">Restrictions</p>

<div class="card">
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Hard Stop at Limit</div>
      <div class="toggle-desc">Block AI access when time is up</div>
    </div>
    <label class="toggle"><input type="checkbox" checked><span class="slider"></span></label>
  </div>
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">5-min Warning</div>
      <div class="toggle-desc">Show countdown before limit is reached</div>
    </div>
    <label class="toggle"><input type="checkbox" checked><span class="slider"></span></label>
  </div>
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Parent Override</div>
      <div class="toggle-desc">Allow PIN to grant 30 extra minutes</div>
    </div>
    <label class="toggle"><input type="checkbox" checked><span class="slider"></span></label>
  </div>
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Push Notifications</div>
      <div class="toggle-desc">Alert me when child hits 80% of limit</div>
    </div>
    <label class="toggle"><input type="checkbox"><span class="slider"></span></label>
  </div>
</div>

<button class="save-btn" onclick="showToast('Time limits saved!')">Save Changes</button>
```

  </div>

  <!-- ═══ CONTENT FILTER PAGE ═══ -->

  <div class="page" id="page-content">
    <p class="section-label">Content Categories</p>
    <div class="card">
      <div class="card-title">🚫 Block Topics</div>
      <div class="card-sub">Tap to toggle — red = blocked, green = allowed</div>
      <div class="filter-chip-grid" id="chipGrid">
        <!-- filled by JS -->
      </div>
    </div>

```
<p class="section-label">Safety Filters</p>
<div class="card">
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Safe Mode</div>
      <div class="toggle-desc">Filter adult, violent & disturbing content</div>
    </div>
    <label class="toggle"><input type="checkbox" checked><span class="slider"></span></label>
  </div>
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Block Personal Info Sharing</div>
      <div class="toggle-desc">Prevent sharing name, address, phone</div>
    </div>
    <label class="toggle"><input type="checkbox" checked><span class="slider"></span></label>
  </div>
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Log Flagged Prompts</div>
      <div class="toggle-desc">Save blocked requests for parent review</div>
    </div>
    <label class="toggle"><input type="checkbox" checked><span class="slider"></span></label>
  </div>
</div>

<p class="section-label">Custom Blocked Keywords</p>
<div class="card">
  <div class="card-title">🔍 Keyword Blocklist</div>
  <div class="card-sub">Block any prompt containing these words</div>
  <div class="keyword-input-row">
    <input class="kw-input" id="kwInput" placeholder="Type a word to block..." onkeydown="if(event.key==='Enter')addKeyword()">
    <button class="kw-add" onclick="addKeyword()">Add</button>
  </div>
  <div class="keywords-list" id="kwList"></div>
</div>

<button class="save-btn" onclick="showToast('Content filters saved!')">Save Filters</button>
```

  </div>

  <!-- ═══ SCHEDULE PAGE ═══ -->

  <div class="page" id="page-schedule">
    <p class="section-label">Allowed Days</p>
    <div class="card">
      <div class="card-title">📅 Active Days</div>
      <div class="card-sub">Toggle which days AI access is permitted</div>
      <div class="schedule-grid" id="dayGrid"></div>
    </div>

```
<p class="section-label">Bedtime Block</p>
<div class="card">
  <div class="card-title">🌙 Quiet Hours</div>
  <div class="card-sub">Automatically block AI during sleep hours</div>
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Enable Quiet Hours</div>
      <div class="toggle-desc">No AI access during set bedtime window</div>
    </div>
    <label class="toggle"><input type="checkbox" checked><span class="slider"></span></label>
  </div>
  <div class="time-input-row">
    <div class="time-input-group">
      <div class="time-input-label">Bedtime (AI off after)</div>
      <input type="time" class="time-input" value="20:30">
    </div>
    <div class="time-input-group">
      <div class="time-input-label">Wake time (AI back on)</div>
      <input type="time" class="time-input" value="07:00">
    </div>
  </div>
</div>

<p class="section-label">School Hours Block</p>
<div class="card">
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Block During School</div>
      <div class="toggle-desc">No AI on weekdays 8am–3pm</div>
    </div>
    <label class="toggle"><input type="checkbox" checked><span class="slider"></span></label>
  </div>
  <div class="toggle-row">
    <div class="toggle-info">
      <div class="toggle-label">Homework Mode Only</div>
      <div class="toggle-desc">Allow AI only for school-related topics after school</div>
    </div>
    <label class="toggle"><input type="checkbox"><span class="slider"></span></label>
  </div>
</div>

<button class="save-btn" onclick="showToast('Schedule saved!')">Save Schedule</button>
```

  </div>

  <!-- ═══ REPORTS PAGE ═══ -->

  <div class="page" id="page-reports">
    <p class="section-label">This Week</p>

```
<div class="card">
  <div class="card-title">📊 Usage by Day</div>
  <div class="card-sub">Total AI time across all children (hours)</div>
  <div style="display:flex;align-items:flex-end;gap:8px;height:100px;margin-top:16px;">
    <!-- Mini bar chart -->
    <div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;">
      <div style="flex:1;width:100%;background:rgba(79,142,247,0.3);border-radius:4px 4px 0 0;height:60%"></div>
      <div style="font-size:10px;color:var(--muted)">Mon</div>
    </div>
    <div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;">
      <div style="width:100%;background:rgba(79,142,247,0.5);border-radius:4px 4px 0 0;height:80%"></div>
      <div style="font-size:10px;color:var(--muted)">Tue</div>
    </div>
    <div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;">
      <div style="width:100%;background:rgba(79,142,247,0.3);border-radius:4px 4px 0 0;height:45%"></div>
      <div style="font-size:10px;color:var(--muted)">Wed</div>
    </div>
    <div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;">
      <div style="width:100%;background:rgba(247,79,107,0.6);border-radius:4px 4px 0 0;height:100%"></div>
      <div style="font-size:10px;color:var(--red)">Thu</div>
    </div>
    <div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;">
      <div style="width:100%;background:rgba(79,142,247,0.4);border-radius:4px 4px 0 0;height:55%"></div>
      <div style="font-size:10px;color:var(--muted)">Fri</div>
    </div>
    <div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;">
      <div style="width:100%;background:rgba(79,207,142,0.4);border-radius:4px 4px 0 0;height:70%"></div>
      <div style="font-size:10px;color:var(--muted)">Sat</div>
    </div>
    <div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;">
      <div style="width:100%;background:rgba(79,207,142,0.5);border-radius:4px 4px 0 0;height:50%"></div>
      <div style="font-size:10px;color:var(--muted)">Sun</div>
    </div>
  </div>
</div>

<p class="section-label">Flagged Activity</p>
<div class="card">
  <div class="card-title">🚨 Blocked Requests</div>
  <div class="card-sub">Recent prompts that were filtered</div>
  <div class="stat-row">
    <div class="stat-left">
      <div class="stat-icon" style="background:rgba(247,79,107,0.15)">⛔</div>
      <div>
        <div class="stat-name" style="color:var(--muted);font-size:12px">"Tell me about violent games..."</div>
        <div class="stat-time">Emma · Today 3:42pm · Violence filter</div>
      </div>
    </div>
  </div>
  <div class="stat-row">
    <div class="stat-left">
      <div class="stat-icon" style="background:rgba(247,79,107,0.15)">⛔</div>
      <div>
        <div class="stat-name" style="color:var(--muted);font-size:12px">"How do I find someone's address..."</div>
        <div class="stat-time">Liam · Yesterday 7:15pm · Privacy filter</div>
      </div>
    </div>
  </div>
  <div class="stat-row">
    <div class="stat-left">
      <div class="stat-icon" style="background:rgba(247,199,79,0.15)">⚠️</div>
      <div>
        <div class="stat-name" style="color:var(--muted);font-size:12px">"My phone number is..."</div>
        <div class="stat-time">Sofia · Yesterday 5:02pm · Personal info</div>
      </div>
    </div>
  </div>
</div>
```

  </div>

</div><!-- /main -->

<!-- PIN MODAL -->

<div class="modal-overlay" id="pinModal">
  <div class="modal">
    <div style="font-size:36px;margin-bottom:12px">🔐</div>
    <div class="modal-title">Parent PIN</div>
    <div class="modal-sub" id="pinSub">Enter your 4-digit PIN to access parent settings</div>
    <div class="pin-dots" id="pinDots">
      <div class="pin-dot"></div>
      <div class="pin-dot"></div>
      <div class="pin-dot"></div>
      <div class="pin-dot"></div>
    </div>
    <div class="pin-pad">
      <button class="pin-key" onclick="pinKey(1)">1</button>
      <button class="pin-key" onclick="pinKey(2)">2</button>
      <button class="pin-key" onclick="pinKey(3)">3</button>
      <button class="pin-key" onclick="pinKey(4)">4</button>
      <button class="pin-key" onclick="pinKey(5)">5</button>
      <button class="pin-key" onclick="pinKey(6)">6</button>
      <button class="pin-key" onclick="pinKey(7)">7</button>
      <button class="pin-key" onclick="pinKey(8)">8</button>
      <button class="pin-key" onclick="pinKey(9)">9</button>
      <button class="pin-key" onclick="pinKey('clear')" style="font-size:13px;color:var(--muted)">CLR</button>
      <button class="pin-key" onclick="pinKey(0)">0</button>
      <button class="pin-key danger" onclick="closePin()">✕</button>
    </div>
    <div class="pin-error" id="pinError"></div>
  </div>
</div>

<!-- TOAST -->

<div class="toast" id="toast">✓ Saved!</div>

<script>
// ── PAGE SWITCHING ──
function showPage(id, btn) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  btn.classList.add('active');
}

// ── PROFILE SELECT ──
function selectProfile(el, name) {
  document.querySelectorAll('.profile-card').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
  showToast(name + "'s profile selected");
}

function addProfile() {
  showToast('Add child profile coming soon!');
}

// ── TIME SLIDER ──
function updateTime(v) {
  document.getElementById('timeVal').textContent = parseFloat(v) % 1 === 0 ? v : parseFloat(v).toFixed(1);
}

// ── CONTENT CHIPS ──
const topics = [
  { label:'🔞 Adult Content', blocked:true },
  { label:'🔫 Violence', blocked:true },
  { label:'💊 Drugs', blocked:true },
  { label:'🎰 Gambling', blocked:true },
  { label:'👻 Horror', blocked:false },
  { label:'💬 Social Media', blocked:false },
  { label:'🎮 Gaming', blocked:false },
  { label:'💘 Romance', blocked:true },
  { label:'🗳️ Politics', blocked:false },
  { label:'💰 Crypto', blocked:true },
  { label:'🔪 Weapons', blocked:true },
  { label:'🧪 Hacking', blocked:true },
];

const chipGrid = document.getElementById('chipGrid');
topics.forEach(t => {
  const btn = document.createElement('button');
  btn.className = 'filter-chip ' + (t.blocked ? 'blocked' : 'allowed');
  btn.textContent = t.label;
  btn.onclick = () => {
    t.blocked = !t.blocked;
    btn.className = 'filter-chip ' + (t.blocked ? 'blocked' : 'allowed');
  };
  chipGrid.appendChild(btn);
});

// ── KEYWORDS ──
const keywords = ['weapon', 'hack', 'drug'];
function renderKeywords() {
  const list = document.getElementById('kwList');
  list.innerHTML = '';
  keywords.forEach((kw, i) => {
    const tag = document.createElement('div');
    tag.className = 'kw-tag';
    tag.innerHTML = `${kw} <span class="kw-remove" onclick="removeKeyword(${i})">×</span>`;
    list.appendChild(tag);
  });
}
function addKeyword() {
  const inp = document.getElementById('kwInput');
  const val = inp.value.trim().toLowerCase();
  if (val && !keywords.includes(val)) {
    keywords.push(val);
    renderKeywords();
    inp.value = '';
    showToast('Keyword added!');
  }
}
function removeKeyword(i) {
  keywords.splice(i, 1);
  renderKeywords();
}
renderKeywords();

// ── DAY BUTTONS ──
const days = ['Su','Mo','Tu','We','Th','Fr','Sa'];
const activeDays = [false,true,true,true,true,true,false];
const dayGrid = document.getElementById('dayGrid');
days.forEach((d, i) => {
  const btn = document.createElement('button');
  btn.className = 'day-btn' + (activeDays[i] ? ' on' : '');
  btn.textContent = d;
  btn.onclick = () => {
    activeDays[i] = !activeDays[i];
    btn.className = 'day-btn' + (activeDays[i] ? ' on' : '');
  };
  dayGrid.appendChild(btn);
});

// ── PIN MODAL ──
let pinEntry = '';
const correctPin = '1234';

function openPin() { document.getElementById('pinModal').classList.add('open'); pinEntry = ''; updateDots(); }
function closePin() { document.getElementById('pinModal').classList.remove('open'); pinEntry = ''; updateDots(); document.getElementById('pinError').textContent = ''; }

function pinKey(k) {
  if (k === 'clear') { pinEntry = ''; updateDots(); return; }
  if (pinEntry.length >= 4) return;
  pinEntry += k;
  updateDots();
  if (pinEntry.length === 4) {
    setTimeout(() => {
      if (pinEntry === correctPin) {
        closePin();
        showToast('Parent mode unlocked!');
      } else {
        document.getElementById('pinError').textContent = 'Incorrect PIN. Try again.';
        pinEntry = '';
        updateDots();
      }
    }, 200);
  }
}

function updateDots() {
  document.querySelectorAll('.pin-dot').forEach((dot, i) => {
    dot.classList.toggle('filled', i < pinEntry.length);
  });
}

// ── TOAST ──
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = '✓ ' + msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}

// Close modal on overlay click
document.getElementById('pinModal').addEventListener('click', function(e) {
  if (e.target === this) closePin();
});
</script>

</body>
</html>