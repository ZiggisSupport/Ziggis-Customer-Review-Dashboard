[Customer-Review-Dashboard.html](https://github.com/user-attachments/files/29016745/Customer-Review-Dashboard.html)
# Ziggis-Customer-Review-Dashboard<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Ziggi's Customer Review Dashboard</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<style>
  :root {
    --brand: #2F7586; --brand-dark: #245C6B; --brand-light: #E6EFF2;
    --gray: #6A6A71; --gray-light: #F5F6F7; --white: #FFFFFF;
    --pos: #2E7D32; --pos-light: #E8F5E9;
    --neg: #C62828; --neg-light: #FDECEA;
    --neutral: #ED9A1A; --neutral-light: #FFF4E0;
    --border: #E5E7EB; --text: #1F2937; --text-muted: #6A6A71;
    --shadow: 0 1px 3px rgba(0,0,0,0.06), 0 1px 2px rgba(0,0,0,0.04);
  }
  * { box-sizing: border-box; }
  html, body { margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif; background: var(--gray-light); color: var(--text); font-size: 14px; line-height: 1.45; }
  .topbar { background: var(--brand); color: var(--white); padding: 18px 28px; display: flex; align-items: center; justify-content: space-between; box-shadow: var(--shadow); }
  .topbar h1 { margin: 0; font-size: 20px; font-weight: 600; letter-spacing: 0.2px; }
  .topbar .subtitle { margin: 0; font-size: 12px; opacity: 0.85; margin-top: 2px; }
  .topbar .right { font-size: 12px; opacity: 0.9; display: flex; align-items: center; gap: 12px; }
  .badge { display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 11px; font-weight: 600; letter-spacing: 0.5px; text-transform: uppercase; }
  .badge.live, .badge.demo { background: rgba(255,255,255,0.18); color: #fff; }
  .badge.error { background: #C62828; color: #fff; }
  .reload-btn { background: rgba(255,255,255,0.15); border: 1px solid rgba(255,255,255,0.3); color: #fff; padding: 5px 12px; border-radius: 6px; cursor: pointer; font-size: 12px; font-family: inherit; }
  .reload-btn:hover { background: rgba(255,255,255,0.25); }
  .reload-btn:disabled { opacity: 0.5; cursor: not-allowed; }
  .banner { margin: 0 28px; margin-top: 12px; padding: 10px 14px; border-radius: 6px; font-size: 13px; display: none; }
  .banner.visible { display: block; }
  .banner.warn { background: #FFF4E0; color: #8A5A00; border: 1px solid #F0C470; }
  .banner.error { background: #FDECEA; color: #8B1F1F; border: 1px solid #F4B9B5; }
  .container { max-width: 1400px; margin: 0 auto; padding: 20px 28px 60px; }
  .filter-bar { background: var(--white); border: 1px solid var(--border); border-radius: 8px; padding: 14px 18px; margin-bottom: 18px; display: flex; flex-wrap: wrap; gap: 16px; align-items: center; box-shadow: var(--shadow); }
  .filter-group { display: flex; flex-direction: column; gap: 4px; min-width: 140px; }
  .filter-group label { font-size: 11px; font-weight: 600; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.4px; }
  .filter-group select, .filter-group input { padding: 7px 10px; border: 1px solid var(--border); border-radius: 6px; font-size: 13px; font-family: inherit; background: var(--white); color: var(--text); cursor: pointer; }
  .filter-group select:focus, .filter-group input:focus { outline: none; border-color: var(--brand); box-shadow: 0 0 0 3px rgba(47,117,134,0.15); }
  .date-presets { display: flex; gap: 6px; margin-top: 4px; }
  .preset-btn { padding: 6px 10px; border: 1px solid var(--border); background: var(--white); color: var(--gray); border-radius: 6px; cursor: pointer; font-size: 12px; transition: all 0.15s; }
  .preset-btn:hover { border-color: var(--brand); color: var(--brand); }
  .preset-btn.active { background: var(--brand); color: var(--white); border-color: var(--brand); }
  .custom-dates { display: none; gap: 10px; align-items: end; }
  .custom-dates.visible { display: flex; }
  .reset-btn { margin-left: auto; padding: 8px 14px; background: var(--white); border: 1px solid var(--border); color: var(--gray); border-radius: 6px; cursor: pointer; font-size: 13px; }
  .reset-btn:hover { color: var(--brand); border-color: var(--brand); }
  .kpi-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-bottom: 18px; }
  .kpi-card { background: var(--white); border: 1px solid var(--border); border-radius: 8px; padding: 16px 18px; box-shadow: var(--shadow); }
  .kpi-card .kpi-label { font-size: 11px; font-weight: 600; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.4px; margin-bottom: 8px; }
  .kpi-card .kpi-value { font-size: 28px; font-weight: 700; color: var(--text); line-height: 1.1; }
  .kpi-card .kpi-trend { margin-top: 6px; font-size: 12px; color: var(--text-muted); display: flex; align-items: center; gap: 4px; }
  .trend-up { color: var(--pos); } .trend-down { color: var(--neg); } .trend-flat { color: var(--text-muted); }
  .kpi-card.alert .kpi-value { color: var(--neg); }
  .charts-row { display: grid; grid-template-columns: 2fr 1fr; gap: 14px; margin-bottom: 18px; }
  .card { background: var(--white); border: 1px solid var(--border); border-radius: 8px; padding: 18px; box-shadow: var(--shadow); }
  .card-title { font-size: 14px; font-weight: 600; color: var(--text); margin: 0 0 14px; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px; }
  .card-title .toggle-group { display: flex; gap: 4px; }
  .toggle-btn { padding: 4px 10px; border: 1px solid var(--border); background: var(--white); color: var(--text-muted); border-radius: 5px; cursor: pointer; font-size: 11px; font-weight: 600; }
  .toggle-btn.active { background: var(--brand); color: var(--white); border-color: var(--brand); }
  .chart-wrap { height: 240px; position: relative; }
  .leaderboard-section { margin-bottom: 18px; }
  table.lb { width: 100%; border-collapse: collapse; font-size: 13px; }
  table.lb thead th { text-align: left; padding: 10px 12px; background: var(--gray-light); color: var(--text-muted); font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.4px; border-bottom: 1px solid var(--border); cursor: pointer; user-select: none; }
  table.lb thead th:hover { color: var(--brand); }
  table.lb tbody td { padding: 10px 12px; border-bottom: 1px solid var(--border); }
  table.lb tbody tr:hover { background: var(--gray-light); }
  table.lb tbody tr:last-child td { border-bottom: none; }
  .lb-state-cell { color: var(--text-muted); font-size: 12px; }
  .count-bar-wrap { display: flex; align-items: center; gap: 8px; }
  .count-bar { height: 8px; border-radius: 4px; background: var(--brand); min-width: 4px; }
  .lb-expand-row { padding-top: 14px; text-align: center; }
  .lb-expand-btn { padding: 8px 16px; background: var(--white); border: 1px solid var(--border); color: var(--brand); border-radius: 6px; cursor: pointer; font-size: 13px; font-weight: 600; font-family: inherit; }
  .lb-expand-btn:hover { background: var(--brand-light); border-color: var(--brand); }
  .reviews-section { display: grid; grid-template-columns: 1fr; gap: 14px; }
  .review-search-wrap { position: relative; min-width: 260px; flex: 1; max-width: 360px; }
  .review-search-wrap input { width: 100%; padding: 7px 32px 7px 32px; border: 1px solid var(--border); border-radius: 6px; font-size: 13px; font-family: inherit; background: var(--white); color: var(--text); }
  .review-search-wrap input:focus { outline: none; border-color: var(--brand); box-shadow: 0 0 0 3px rgba(47,117,134,0.15); }
  .review-search-wrap .search-icon { position: absolute; left: 10px; top: 50%; transform: translateY(-50%); color: var(--text-muted); pointer-events: none; font-size: 14px; }
  .review-search-wrap .clear-btn { position: absolute; right: 8px; top: 50%; transform: translateY(-50%); background: none; border: none; color: var(--text-muted); cursor: pointer; font-size: 14px; padding: 4px; display: none; }
  .review-search-wrap .clear-btn.visible { display: block; }
  .review-list { max-height: 520px; overflow-y: auto; padding-right: 6px; }
  .review-card { border: 1px solid var(--border); border-radius: 8px; padding: 14px 16px; margin-bottom: 10px; background: var(--white); }
  .review-card.negative { border-left: 4px solid var(--neg); }
  .review-card.positive { border-left: 4px solid var(--pos); }
  .review-card.neutral { border-left: 4px solid var(--neutral); }
  .review-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 6px; flex-wrap: wrap; gap: 8px; }
  .review-head .left { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
  .review-store { font-weight: 600; color: var(--brand); font-size: 13px; }
  .review-stars { letter-spacing: 1px; font-size: 14px; }
  .star-on { color: var(--neutral); } .star-off { color: #D1D5DB; }
  .review-type { display: inline-block; padding: 2px 8px; border-radius: 10px; background: var(--brand-light); color: var(--brand-dark); font-size: 11px; font-weight: 600; }
  .review-meta { font-size: 12px; color: var(--text-muted); }
  .review-body { margin-top: 6px; font-size: 13px; color: var(--text); line-height: 1.55; }
  .review-body mark { background: #FFF4B8; color: inherit; padding: 0 2px; border-radius: 2px; }
  .empty-state { padding: 40px; text-align: center; color: var(--text-muted); font-size: 13px; }
  /* Multi-select */
  .multi-select-wrap { position: relative; min-width: 200px; }
  .multi-select-trigger { padding: 7px 10px; border: 1px solid var(--border); border-radius: 6px; background: var(--white); cursor: pointer; font-size: 13px; display: flex; justify-content: space-between; align-items: center; min-height: 32px; }
  .multi-select-trigger .placeholder { color: var(--text-muted); }
  .multi-select-dropdown { display: none; position: absolute; top: calc(100% + 4px); left: 0; right: 0; min-width: 240px; background: var(--white); border: 1px solid var(--border); border-radius: 6px; box-shadow: 0 8px 24px rgba(0,0,0,0.12); z-index: 50; padding: 0; display: none; flex-direction: column; max-height: 360px; }
  .multi-select-dropdown.open { display: flex; }
  .ms-search-box { padding: 8px 10px 6px; border-bottom: 1px solid var(--border); }
  .ms-search-box input { width: 100%; padding: 6px 10px; border: 1px solid var(--border); border-radius: 5px; font-size: 12px; font-family: inherit; }
  .ms-search-box input:focus { outline: none; border-color: var(--brand); box-shadow: 0 0 0 2px rgba(47,117,134,0.15); }
  .ms-items { flex: 1; overflow-y: auto; padding: 6px 0; min-height: 0; }
  .ms-items::-webkit-scrollbar { width: 6px; }
  .ms-items::-webkit-scrollbar-thumb { background: #C7CBD1; border-radius: 3px; }
  .multi-select-option { padding: 6px 12px; cursor: pointer; font-size: 13px; display: flex; align-items: center; gap: 8px; }
  .multi-select-option:hover { background: var(--brand-light); }
  .multi-select-option input { margin: 0; cursor: pointer; }
  .multi-select-actions { padding: 8px 12px; border-top: 1px solid var(--border); display: flex; gap: 10px; font-size: 12px; }
  .multi-select-actions a { color: var(--brand); cursor: pointer; text-decoration: none; }
  .multi-select-actions a:hover { text-decoration: underline; }
  @media (max-width: 1100px) { .kpi-row { grid-template-columns: 1fr 1fr; } .charts-row { grid-template-columns: 1fr; } }
  @media (max-width: 640px) { .kpi-row { grid-template-columns: 1fr; } .filter-bar { flex-direction: column; align-items: stretch; } .container { padding: 14px; } }
  .review-list::-webkit-scrollbar { width: 8px; }
  .review-list::-webkit-scrollbar-track { background: var(--gray-light); border-radius: 4px; }
  .review-list::-webkit-scrollbar-thumb { background: #C7CBD1; border-radius: 4px; }
  /* Login overlay */
  .login-overlay { position: fixed; inset: 0; background: rgba(31,41,55,0.55); backdrop-filter: blur(4px); display: none; align-items: center; justify-content: center; z-index: 200; padding: 20px; }
  .login-overlay.visible { display: flex; }
  .login-card { background: var(--white); border-radius: 12px; box-shadow: 0 18px 60px rgba(0,0,0,0.25); width: 100%; max-width: 380px; overflow: hidden; }
  .login-card-head { background: var(--brand); color: var(--white); padding: 22px 26px; }
  .login-card-head h2 { margin: 0; font-size: 18px; font-weight: 600; }
  .login-card-head p { margin: 6px 0 0; font-size: 13px; opacity: 0.85; }
  .login-card-body { padding: 22px 26px 26px; }
  .login-card-body label { display: block; font-size: 12px; font-weight: 600; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.4px; margin-bottom: 8px; }
  .login-card-body input[type="password"], .login-card-body input[type="text"] { width: 100%; padding: 10px 12px; border: 1px solid var(--border); border-radius: 6px; font-size: 14px; font-family: inherit; background: var(--white); color: var(--text); }
  .login-card-body input:focus { outline: none; border-color: var(--brand); box-shadow: 0 0 0 3px rgba(47,117,134,0.18); }
  .login-card-body .submit-btn { margin-top: 16px; width: 100%; padding: 11px 14px; background: var(--brand); color: var(--white); border: none; border-radius: 6px; cursor: pointer; font-size: 14px; font-weight: 600; font-family: inherit; }
  .login-card-body .submit-btn:hover { background: var(--brand-dark); }
  .login-card-body .submit-btn:disabled { opacity: 0.6; cursor: not-allowed; }
  .login-error { color: var(--neg); font-size: 12px; margin-top: 10px; min-height: 16px; }
  .login-row { display: flex; align-items: center; justify-content: space-between; margin-top: 12px; }
  .login-row label.remember { font-size: 12px; color: var(--text-muted); display: flex; align-items: center; gap: 6px; text-transform: none; letter-spacing: 0; font-weight: 400; margin: 0; cursor: pointer; }
  .login-row label.remember input { width: auto; }
  .show-pw { background: none; border: none; color: var(--text-muted); cursor: pointer; font-size: 12px; padding: 0; }
  .show-pw:hover { color: var(--brand); }
  .signout-btn { background: rgba(255,255,255,0.15); border: 1px solid rgba(255,255,255,0.3); color: #fff; padding: 5px 12px; border-radius: 6px; cursor: pointer; font-size: 12px; font-family: inherit; }
  .signout-btn:hover { background: rgba(255,255,255,0.25); }
  .signout-btn.hidden { display: none; }
</style>
</head>
<body>

<!-- Apps Script template injects the live data URL into this variable. -->
<script>
  window.DATA_URL_INJECTED = '<?!= dataApiUrl ?>';
</script>

<div class="topbar">
  <div>
    <h1>Ziggi's Customer Review Dashboard</h1>
    <p class="subtitle">Leadership view &middot; trends, reviews, and store performance</p>
  </div>
  <div class="right">
    <span class="badge demo" id="source-badge">DEMO DATA</span>
    <span id="last-updated"></span>
    <button class="reload-btn" id="reload-btn">&#8635; Reload</button>
    <button class="signout-btn hidden" id="signout-btn" title="Sign out">Sign out</button>
  </div>
</div>

<!-- Login overlay (shown when the API returns Unauthorized) -->
<div class="login-overlay" id="login-overlay" aria-hidden="true">
  <form class="login-card" id="login-form" autocomplete="on">
    <div class="login-card-head">
      <h2>Ziggi's Customer Review Dashboard</h2>
      <p>Enter the dashboard password to continue.</p>
    </div>
    <div class="login-card-body">
      <label for="login-password">Password</label>
      <input type="password" id="login-password" autocomplete="current-password" required>
      <div class="login-row">
        <label class="remember"><input type="checkbox" id="login-remember" checked> Remember on this device</label>
        <button type="button" class="show-pw" id="show-pw-btn">Show</button>
      </div>
      <button type="submit" class="submit-btn" id="login-submit">Sign in</button>
      <div class="login-error" id="login-error"></div>
    </div>
  </form>
</div>

<div class="banner" id="banner"></div>

<div class="container">

  <div class="filter-bar">
    <div class="filter-group">
      <label>Date range</label>
      <div class="date-presets" id="date-presets">
        <button class="preset-btn" data-days="7">7d</button>
        <button class="preset-btn active" data-days="30">30d</button>
        <button class="preset-btn" data-days="90">90d</button>
        <button class="preset-btn" data-days="ytd">YTD</button>
        <button class="preset-btn" data-days="custom">Custom</button>
      </div>
    </div>
    <div class="filter-group custom-dates" id="custom-dates">
      <div><label>From</label><input type="date" id="date-from"></div>
      <div><label>To</label><input type="date" id="date-to"></div>
    </div>
    <div class="filter-group">
      <label>State</label>
      <div class="multi-select-wrap" id="state-ms">
        <div class="multi-select-trigger" data-role="trigger">
          <span class="placeholder" data-role="label">All states</span>
          <span>&#9662;</span>
        </div>
        <div class="multi-select-dropdown" data-role="dropdown"></div>
      </div>
    </div>
    <div class="filter-group">
      <label>Stores</label>
      <div class="multi-select-wrap" id="store-ms">
        <div class="multi-select-trigger" data-role="trigger">
          <span class="placeholder" data-role="label">All stores</span>
          <span>&#9662;</span>
        </div>
        <div class="multi-select-dropdown" data-role="dropdown"></div>
      </div>
    </div>
    <div class="filter-group">
      <label>Type</label>
      <div class="multi-select-wrap" id="type-ms">
        <div class="multi-select-trigger" data-role="trigger">
          <span class="placeholder" data-role="label">All types</span>
          <span>&#9662;</span>
        </div>
        <div class="multi-select-dropdown" data-role="dropdown"></div>
      </div>
    </div>
    <button class="reset-btn" id="reset-btn">Reset</button>
  </div>

  <div class="kpi-row" id="kpi-row"></div>

  <div class="charts-row">
    <div class="card">
      <h3 class="card-title">Review Volume Over Time</h3>
      <div class="chart-wrap"><canvas id="trend-chart"></canvas></div>
    </div>
    <div class="card">
      <h3 class="card-title">Reviews by Type</h3>
      <div class="chart-wrap"><canvas id="type-chart"></canvas></div>
    </div>
  </div>

  <div class="card leaderboard-section">
    <h3 class="card-title">
      <span id="lb-title">Reviews by Store</span>
      <div class="toggle-group" id="lb-toggle">
        <button class="toggle-btn active" data-mode="total">Total</button>
        <button class="toggle-btn" data-mode="positive">Positive</button>
        <button class="toggle-btn" data-mode="negative">Negative</button>
      </div>
    </h3>
    <table class="lb" id="lb-table">
      <thead>
        <tr>
          <th data-sort="store">Store</th>
          <th data-sort="state">State</th>
          <th data-sort="total" style="text-align:right">Total</th>
          <th data-sort="positive" style="text-align:right">Positive</th>
          <th data-sort="negative" style="text-align:right">Negative</th>
          <th>Distribution</th>
        </tr>
      </thead>
      <tbody id="lb-body"></tbody>
    </table>
    <div class="lb-expand-row" id="lb-expand-row" style="display:none">
      <button class="lb-expand-btn" id="lb-expand-btn">Show all stores</button>
    </div>
  </div>

  <div class="card reviews-section">
    <h3 class="card-title">
      <span id="reviews-title">Recent Reviews</span>
      <div style="display:flex;align-items:center;gap:14px;flex-wrap:wrap">
        <div class="toggle-group" id="reviews-toggle">
          <button class="toggle-btn active" data-mode="total">Total</button>
          <button class="toggle-btn" data-mode="positive">Positive</button>
          <button class="toggle-btn" data-mode="negative">Negative</button>
        </div>
        <span style="font-size:12px;color:var(--text-muted);font-weight:400" id="reviews-count"></span>
        <div class="review-search-wrap">
          <span class="search-icon">&#128269;</span>
          <input type="search" id="review-search" placeholder="Search review text..." autocomplete="off">
          <button class="clear-btn" id="review-search-clear" title="Clear">&times;</button>
        </div>
      </div>
    </h3>
    <div class="review-list" id="review-list"></div>
  </div>

</div>

<script>
// =====================================================
// LIVE DATA CONFIG
// =====================================================
//
// 👉 PASTE YOUR APPS SCRIPT URL BELOW (between the quotes on DATA_URL_FALLBACK).
//
// To find your URL:
//   1. Open your Apps Script project.
//   2. Click "Deploy" → "Manage deployments".
//   3. Copy the URL that ends in /exec.
//   4. Append "?api=1" to the end.
//
// Example value:
//   const DATA_URL_FALLBACK = 'https://script.google.com/macros/s/AKfycby…long-id…/exec?api=1';
//
// If you leave it blank, the dashboard runs in DEMO DATA mode (the page
// shows but data is sample-only). When deployed on GitHub Pages or any
// other static host, this is the ONE line you need to edit.
// =====================================================
const _INJECTED = (typeof window !== 'undefined' && window.DATA_URL_INJECTED) ? window.DATA_URL_INJECTED : '';
const DATA_URL_FALLBACK = '';   // ← paste your /exec?api=1 URL here
const DATA_URL = /^https?:\/\//.test(_INJECTED) ? _INJECTED : DATA_URL_FALLBACK;
const CACHE_TTL_MS = 5 * 60 * 1000;

// =====================================================
// DEMO DATA
// =====================================================
let STORES = ['Example 1','Example 2','Example 3','Example 4','Example 5','Example 6','Example 7','Example 8','Example 9','Example 10','Example 11','Example 12'];
let TYPES = ['Service','Product Quality','Wait Time','Cleanliness','Staff','Promotion'];
let STORE_META = {
  'Example 1':  { state: 'CO' }, 'Example 2':  { state: 'CO' },
  'Example 3':  { state: 'CO' }, 'Example 4':  { state: 'CO' },
  'Example 5':  { state: 'CO' }, 'Example 6':  { state: 'CO' },
  'Example 7':  { state: 'TX' }, 'Example 8':  { state: 'TX' },
  'Example 9':  { state: 'TX' }, 'Example 10': { state: 'AZ' },
  'Example 11': { state: 'AZ' }, 'Example 12': { state: 'NV' }
};
let STATES = ['CO','TX','AZ','NV'];

function generateSampleReviews() {
  const reviews = [];
  const now = new Date('2026-05-21T12:00:00');
  let seed = 12345;
  function rand() { seed = (seed * 1103515245 + 12345) & 0x7fffffff; return seed / 0x7fffffff; }
  function pick(arr) { return arr[Math.floor(rand() * arr.length)]; }
  function gauss(mean, sd) {
    let u = 0, v = 0;
    while (u === 0) u = rand();
    while (v === 0) v = rand();
    return mean + sd * Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * v);
  }
  const posSnippets = ['The barista remembered my name and order — felt like home.','Drink was perfect, line moved fast, even at peak.','Quick service and the new seasonal latte is excellent.','Staff went out of their way to make a substitution work for my dietary needs.','Cleanest Ziggi\'s I\'ve been in. Tables wiped, floors spotless.','My order was wrong but they remade it instantly with a smile.','Best drive-thru coffee in town. Consistent every visit.','Friendly team, drink was made exactly right. Keep it up.','Loved the new promo drink. Will definitely be back.'];
  const negSnippets = ['Waited 18 minutes in the drive-thru. Two cars left ahead of me.','Drink was scalding and tasted burnt. Threw it out.','Cashier was rude when I asked about the loyalty program.','Order was wrong twice in a row. No apology offered.','Bathroom was out of order, lobby tables were sticky.','Charged for a large but received a medium.','Promo drink was watery — nothing like the picture.','Staff was on their phones and ignored the line.','Whipped cream was old. Strange aftertaste.'];
  const neutralSnippets = ['Decent coffee, nothing memorable but the line was reasonable.','Average experience. Staff friendly but the drink was lukewarm.','Fine. Got what I ordered, took about 6 minutes.','Coffee was okay, lobby a bit cluttered but not bad.'];
  const storeProfiles = {};
  STORES.forEach(s => { storeProfiles[s] = { volume: 8 + Math.floor(rand() * 18), ratingBias: gauss(0, 0.5) }; });
  for (let day = 0; day < 100; day++) {
    const date = new Date(now); date.setDate(now.getDate() - day);
    const dayOfWeek = date.getDay();
    const weekendBoost = (dayOfWeek === 0 || dayOfWeek === 6) ? 1.4 : 1.0;
    STORES.forEach(store => {
      const profile = storeProfiles[store];
      const expected = (profile.volume / 7) * weekendBoost;
      const reviewsToday = Math.max(0, Math.round(gauss(expected, 1.2)));
      for (let r = 0; r < reviewsToday; r++) {
        const raw = gauss(4.0 + profile.ratingBias, 1.0);
        let rating = Math.max(1, Math.min(5, Math.round(raw)));
        if (day < 14 && rand() < 0.1) rating = Math.min(5, rating + 1);
        let type;
        if (rating <= 2) type = rand() < 0.55 ? pick(['Wait Time','Service','Staff']) : pick(['Product Quality','Cleanliness','Promotion']);
        else type = pick(TYPES);
        let text;
        if (rating >= 4) text = pick(posSnippets);
        else if (rating === 3) text = pick(neutralSnippets);
        else text = pick(negSnippets);
        const hour = 6 + Math.floor(rand() * 16);
        const minute = Math.floor(rand() * 60);
        const reviewDate = new Date(date); reviewDate.setHours(hour, minute, 0, 0);
        reviews.push({ store: store, type: type, rating: rating, date: reviewDate.toISOString(), text: text });
      }
    });
  }
  return reviews;
}
let REVIEWS = generateSampleReviews();

// =====================================================
// STATE
// =====================================================
const LB_TOP_N = 10;
const state = {
  preset: 30, from: null, to: null,
  stores: new Set(STORES),
  states: new Set(STATES),
  types: new Set(TYPES),
  leaderboardMode: 'total',
  leaderboardExpanded: false,
  reviewSearch: '',
  reviewsMode: 'total'
};

// =====================================================
// HELPERS
// =====================================================
function fmtDateTime(d) { return d.toLocaleString('en-US', { month: 'short', day: 'numeric', hour: 'numeric', minute: '2-digit' }); }
function startOfDay(d) { const n = new Date(d); n.setHours(0,0,0,0); return n; }
function endOfDay(d) { const n = new Date(d); n.setHours(23,59,59,999); return n; }
function bucketByRating(rating) { if (rating >= 4) return 'positive'; if (rating === 3) return 'neutral'; return 'negative'; }
function bucketReview(r) {
  if (r.sentiment) {
    const s = String(r.sentiment).trim().toLowerCase();
    if (s === 'positive') return 'positive';
    if (s === 'negative') return 'negative';
    if (s === 'neutral' || s === 'mixed') return 'neutral';
  }
  if (r.rating != null && !isNaN(r.rating)) return bucketByRating(r.rating);
  return 'neutral';
}
function stars(rating) {
  if (rating == null || isNaN(rating)) return '';
  let s = '';
  for (let i = 1; i <= 5; i++) s += i <= rating ? '<span class="star-on">&#9733;</span>' : '<span class="star-off">&#9733;</span>';
  return s;
}
function sentimentPill(r) {
  const b = bucketReview(r);
  const map = { positive: { bg: '#E8F5E9', fg: '#2E7D32', label: 'Positive' }, neutral: { bg: '#FFF4E0', fg: '#ED9A1A', label: 'Neutral' }, negative: { bg: '#FDECEA', fg: '#C62828', label: 'Negative' } };
  const m = map[b] || map.neutral;
  return '<span style="display:inline-block;padding:2px 8px;border-radius:10px;font-size:11px;font-weight:600;background:' + m.bg + ';color:' + m.fg + '">' + m.label + '</span>';
}
function escapeHtml(s) { return String(s == null ? '' : s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
function escapeRegex(s) { return String(s).replace(/[.*+?^${}()|[\]\\]/g, '\\$&'); }
function storeState(name) { return (STORE_META[name] && STORE_META[name].state) || ''; }

// =====================================================
// FILTERING
// =====================================================
function getDateRange() {
  const now = new Date('2026-05-21T23:59:59');
  let from, to = endOfDay(now);
  if (state.preset === 'custom') {
    from = state.from ? startOfDay(state.from) : new Date(now.getFullYear() - 1, 0, 1);
    to = state.to ? endOfDay(state.to) : endOfDay(now);
  } else if (state.preset === 'ytd') {
    from = new Date(now.getFullYear(), 0, 1);
  } else {
    const days = Number(state.preset);
    from = new Date(now); from.setDate(now.getDate() - days + 1); from = startOfDay(from);
  }
  return { from, to };
}
function passesNonDateFilters(r) {
  if (!state.stores.has(r.store)) return false;
  if (state.states.size < STATES.length) {
    if (!state.states.has(storeState(r.store))) return false;
  }
  if (state.types.size < TYPES.length) {
    if (!state.types.has(r.type)) return false;
  }
  return true;
}
function getFilteredReviews() {
  const { from, to } = getDateRange();
  return REVIEWS.filter(r => {
    const d = new Date(r.date);
    if (d < from || d > to) return false;
    return passesNonDateFilters(r);
  });
}
function getPriorPeriodReviews() {
  const { from, to } = getDateRange();
  const span = to - from;
  const priorTo = new Date(from.getTime() - 1);
  const priorFrom = new Date(priorTo.getTime() - span);
  return REVIEWS.filter(r => {
    const d = new Date(r.date);
    if (d < priorFrom || d > priorTo) return false;
    return passesNonDateFilters(r);
  });
}

// =====================================================
// RENDER
// =====================================================
function renderKPIs() {
  const current = getFilteredReviews();
  const prior = getPriorPeriodReviews();
  const total = current.length;
  const priorTotal = prior.length;
  const negative = current.filter(r => bucketReview(r) === 'negative').length;
  const priorNegative = prior.filter(r => bucketReview(r) === 'negative').length;
  const typeCounts = {};
  current.forEach(r => { if (r.type) typeCounts[r.type] = (typeCounts[r.type] || 0) + 1; });
  const topType = Object.entries(typeCounts).sort((a, b) => b[1] - a[1])[0];
  function trendBadge(curr, prev, opts) {
    opts = opts || {};
    const goodDirection = opts.lowerIsBetter ? -1 : 1;
    if (prev === 0 && curr === 0) return '<span class="trend-flat">— no prior data</span>';
    if (prev === 0) return '<span class="trend-flat">vs prior: n/a</span>';
    const diff = curr - prev;
    const pct = (diff / prev) * 100;
    const dir = diff === 0 ? 0 : (diff > 0 ? 1 : -1);
    const good = (dir * goodDirection) > 0;
    const cls = dir === 0 ? 'trend-flat' : (good ? 'trend-up' : 'trend-down');
    const arrow = dir === 0 ? '&#8594;' : (dir > 0 ? '&#9650;' : '&#9660;');
    return '<span class="' + cls + '">' + arrow + ' ' + Math.abs(pct).toFixed(1) + '% vs prior period</span>';
  }
  const cards = [
    { label: 'Total Reviews', value: total.toLocaleString(), trend: trendBadge(total, priorTotal) },
    { label: 'Negative Reviews', value: negative.toLocaleString(), trend: trendBadge(negative, priorNegative, { lowerIsBetter: true }), alert: negative > 0 },
    { label: 'Top Type', value: topType ? topType[0] : '—', trend: topType ? topType[1] + ' reviews' : '' }
  ];
  document.getElementById('kpi-row').innerHTML = cards.map(c =>
    '<div class="kpi-card' + (c.alert ? ' alert' : '') + '">' +
      '<div class="kpi-label">' + c.label + '</div>' +
      '<div class="kpi-value">' + c.value + '</div>' +
      '<div class="kpi-trend">' + c.trend + '</div>' +
    '</div>'
  ).join('');
}

let trendChart, typeChart;

function renderTrendChart() {
  const current = getFilteredReviews();
  const { from, to } = getDateRange();
  const days = Math.ceil((to - from) / 86400000);
  const useWeekly = days > 45;
  const bucketSize = useWeekly ? 7 : 1;
  const buckets = {}; const order = [];
  let cursor = startOfDay(from);
  while (cursor <= to) {
    const key = cursor.toISOString().slice(0, 10);
    buckets[key] = { positive: 0, neutral: 0, negative: 0, label: cursor };
    order.push(key);
    cursor = new Date(cursor.getTime() + bucketSize * 86400000);
  }
  current.forEach(r => {
    const d = startOfDay(new Date(r.date));
    const idx = Math.floor((d - startOfDay(from)) / 86400000 / bucketSize);
    const bucketStart = new Date(startOfDay(from).getTime() + idx * bucketSize * 86400000);
    const key = bucketStart.toISOString().slice(0, 10);
    if (buckets[key]) buckets[key][bucketReview(r)]++;
  });
  const labels = order.map(k => buckets[k].label.toLocaleDateString('en-US', { month: 'short', day: 'numeric' }));
  const posData = order.map(k => buckets[k].positive);
  const neuData = order.map(k => buckets[k].neutral);
  const negData = order.map(k => buckets[k].negative);
  const ctx = document.getElementById('trend-chart').getContext('2d');
  if (trendChart) trendChart.destroy();
  trendChart = new Chart(ctx, {
    type: 'line',
    data: { labels: labels, datasets: [
      { label: 'Positive', data: posData, borderColor: '#2E7D32', backgroundColor: 'rgba(46,125,50,0.1)', tension: 0.3, fill: true, pointRadius: 2, borderWidth: 2 },
      { label: 'Neutral', data: neuData, borderColor: '#ED9A1A', backgroundColor: 'rgba(237,154,26,0.08)', tension: 0.3, fill: true, pointRadius: 2, borderWidth: 2 },
      { label: 'Negative', data: negData, borderColor: '#C62828', backgroundColor: 'rgba(198,40,40,0.1)', tension: 0.3, fill: true, pointRadius: 2, borderWidth: 2 }
    ]},
    options: {
      responsive: true, maintainAspectRatio: false, interaction: { intersect: false, mode: 'index' },
      plugins: { legend: { position: 'bottom', labels: { boxWidth: 10, font: { size: 11 }, color: '#6A6A71' } }, tooltip: { padding: 10, backgroundColor: '#1F2937' } },
      scales: {
        x: { grid: { display: false }, ticks: { color: '#6A6A71', font: { size: 10 }, maxRotation: 0, autoSkip: true, maxTicksLimit: 8 } },
        y: { beginAtZero: true, grid: { color: '#F0F1F3' }, ticks: { color: '#6A6A71', font: { size: 10 }, precision: 0 } }
      }
    }
  });
}

function renderTypeChart() {
  const current = getFilteredReviews();
  const counts = {};
  current.forEach(r => { if (r.type) counts[r.type] = (counts[r.type] || 0) + 1; });
  const labels = Object.keys(counts);
  const data = Object.values(counts);
  const ctx = document.getElementById('type-chart').getContext('2d');
  if (typeChart) typeChart.destroy();
  typeChart = new Chart(ctx, {
    type: 'doughnut',
    data: { labels: labels, datasets: [{ data: data, backgroundColor: ['#2F7586','#5B9DAB','#88C0CC','#A8D5DD','#C8E3E8','#E6EFF2','#7BA7B0','#4A8693'], borderWidth: 2, borderColor: '#FFFFFF' }] },
    options: { responsive: true, maintainAspectRatio: false, cutout: '60%',
      plugins: { legend: { position: 'bottom', labels: { boxWidth: 10, font: { size: 11 }, color: '#6A6A71', padding: 8 } }, tooltip: { padding: 10, backgroundColor: '#1F2937' } }
    }
  });
}

let lbSortKey = 'total'; let lbSortDir = -1;

function renderLeaderboard() {
  const current = getFilteredReviews();
  const byStore = {};
  STORES.forEach(s => byStore[s] = { store: s, total: 0, positive: 0, neutral: 0, negative: 0, state: storeState(s) });
  current.forEach(r => {
    if (!byStore[r.store]) byStore[r.store] = { store: r.store, total: 0, positive: 0, neutral: 0, negative: 0, state: storeState(r.store) };
    byStore[r.store].total++;
    byStore[r.store][bucketReview(r)]++;
  });
  let rows = Object.values(byStore).filter(s => state.stores.has(s.store) && (state.states.size >= STATES.length || state.states.has(s.state)));
  rows.sort((a, b) => { if (a[lbSortKey] < b[lbSortKey]) return -1 * lbSortDir; if (a[lbSortKey] > b[lbSortKey]) return 1 * lbSortDir; return 0; });
  if (state.leaderboardMode === 'positive') rows.sort((a, b) => b.positive - a.positive);
  else if (state.leaderboardMode === 'negative') rows.sort((a, b) => b.negative - a.negative);
  else if (lbSortKey === 'total') rows.sort((a, b) => b.total - a.total);

  const totalRows = rows.length;
  const displayRows = state.leaderboardExpanded ? rows : rows.slice(0, LB_TOP_N);
  const maxTotal = Math.max(1, ...rows.map(r => r.total));

  const expandRow = document.getElementById('lb-expand-row');
  const expandBtn = document.getElementById('lb-expand-btn');
  if (totalRows > LB_TOP_N) {
    expandRow.style.display = '';
    expandBtn.textContent = state.leaderboardExpanded
      ? 'Show top ' + LB_TOP_N
      : 'Show all stores (' + totalRows + ')';
  } else {
    expandRow.style.display = 'none';
  }

  document.getElementById('lb-title').textContent = state.leaderboardExpanded
    ? 'Reviews by Store (' + totalRows + ')'
    : (totalRows > LB_TOP_N ? 'Reviews by Store — Top ' + LB_TOP_N : 'Reviews by Store');

  const html = displayRows.map(r => {
    const barPct = (r.total / maxTotal) * 100;
    const ptotal = Math.max(r.total, 1);
    const posPct = (r.positive / ptotal) * 100;
    const neuPct = (r.neutral / ptotal) * 100;
    const negPct = (r.negative / ptotal) * 100;
    const distBar = '<div style="display:flex;height:8px;border-radius:4px;overflow:hidden;width:140px;background:#E5E7EB">' +
      (posPct > 0 ? '<div style="background:#2E7D32;width:' + posPct + '%" title="Positive: ' + r.positive + '"></div>' : '') +
      (neuPct > 0 ? '<div style="background:#ED9A1A;width:' + neuPct + '%" title="Neutral: ' + r.neutral + '"></div>' : '') +
      (negPct > 0 ? '<div style="background:#C62828;width:' + negPct + '%" title="Negative: ' + r.negative + '"></div>' : '') +
    '</div>';
    return '<tr>' +
      '<td><strong>' + escapeHtml(r.store) + '</strong></td>' +
      '<td class="lb-state-cell">' + escapeHtml(r.state || '—') + '</td>' +
      '<td style="text-align:right"><div class="count-bar-wrap" style="justify-content:flex-end"><span>' + r.total + '</span><div class="count-bar" style="width:' + Math.max(barPct, 2) + 'px"></div></div></td>' +
      '<td style="text-align:right;color:#2E7D32;font-weight:600">' + r.positive + '</td>' +
      '<td style="text-align:right;color:#C62828;font-weight:600">' + r.negative + '</td>' +
      '<td>' + distBar + '</td>' +
    '</tr>';
  }).join('');
  document.getElementById('lb-body').innerHTML = html || '<tr><td colspan="6" class="empty-state">No data for current filters</td></tr>';
}

function highlightSearch(text, query) {
  if (!query) return escapeHtml(text);
  const escaped = escapeHtml(text);
  const re = new RegExp('(' + escapeRegex(query) + ')', 'gi');
  return escaped.replace(re, '<mark>$1</mark>');
}

function renderReviews() {
  let current = getFilteredReviews().slice().sort((a, b) => new Date(b.date) - new Date(a.date));
  if (state.reviewsMode !== 'total') {
    current = current.filter(r => bucketReview(r) === state.reviewsMode);
  }
  const q = state.reviewSearch.trim().toLowerCase();
  if (q) {
    current = current.filter(r => {
      return (r.text && r.text.toLowerCase().includes(q))
          || (r.store && r.store.toLowerCase().includes(q))
          || (r.type && r.type.toLowerCase().includes(q));
    });
  }
  const totalFiltered = current.length;
  const modeNote = state.reviewsMode === 'positive' ? ' positive' : (state.reviewsMode === 'negative' ? ' negative' : '');
  const filterNote = q ? ' matching "' + escapeHtml(state.reviewSearch.trim()) + '"' : '';
  document.getElementById('reviews-count').textContent = totalFiltered + modeNote + ' review' + (totalFiltered === 1 ? '' : 's') + filterNote;
  if (totalFiltered === 0) {
    document.getElementById('review-list').innerHTML = '<div class="empty-state">No reviews match the current filters.</div>';
    return;
  }
  const html = current.slice(0, 100).map(r => {
    const bucket = bucketReview(r);
    const hasRating = r.rating != null && !isNaN(r.rating);
    return '<div class="review-card ' + bucket + '">' +
      '<div class="review-head">' +
        '<div class="left">' +
          '<span class="review-store">' + escapeHtml(r.store) + '</span>' +
          (hasRating ? '<span class="review-stars">' + stars(r.rating) + '</span>' : sentimentPill(r)) +
          (r.type ? '<span class="review-type">' + escapeHtml(r.type) + '</span>' : '') +
        '</div>' +
        '<span class="review-meta">' + fmtDateTime(new Date(r.date)) + '</span>' +
      '</div>' +
      '<div class="review-body">' + highlightSearch(r.text || '', q) + '</div>' +
    '</div>';
  }).join('');
  document.getElementById('review-list').innerHTML = html;
}

function renderAll() { renderKPIs(); renderTrendChart(); renderTypeChart(); renderLeaderboard(); renderReviews(); }

// =====================================================
// GENERIC MULTI-SELECT
// =====================================================
const MS_REGISTRY = {};

function setupMultiSelect(opts) {
  const wrap = document.getElementById(opts.id);
  const trigger = wrap.querySelector('[data-role="trigger"]');
  const dropdown = wrap.querySelector('[data-role="dropdown"]');
  const labelEl = wrap.querySelector('[data-role="label"]');
  MS_REGISTRY[opts.id] = { wrap, trigger, dropdown, labelEl, opts };

  trigger.addEventListener('click', e => {
    e.stopPropagation();
    Object.keys(MS_REGISTRY).forEach(id => { if (id !== opts.id) MS_REGISTRY[id].dropdown.classList.remove('open'); });
    dropdown.classList.toggle('open');
    if (dropdown.classList.contains('open') && opts.search) {
      const si = dropdown.querySelector('.ms-search-box input');
      if (si) si.focus();
    }
  });
  dropdown.addEventListener('click', e => e.stopPropagation());
  renderMultiSelect(opts.id);
}

function renderMultiSelect(id) {
  const r = MS_REGISTRY[id];
  if (!r) return;
  const { dropdown, opts } = r;
  const items = opts.getItems();
  const sel = opts.getSelected();
  const searchValue = (dropdown.querySelector('.ms-search-box input') || {}).value || '';
  let html = '';
  if (opts.search) {
    html += '<div class="ms-search-box"><input type="search" placeholder="' + escapeHtml(opts.searchPlaceholder || ('Search ' + (opts.itemLabel || 'items') + '...')) + '" value="' + escapeHtml(searchValue) + '" autocomplete="off"></div>';
  }
  html += '<div class="ms-items">';
  items.forEach(item => {
    const checked = sel.has(item) ? 'checked' : '';
    html += '<label class="multi-select-option" data-value="' + escapeHtml(item) + '"><input type="checkbox" value="' + escapeHtml(item) + '" ' + checked + '> ' + escapeHtml(item) + '</label>';
  });
  html += '</div><div class="multi-select-actions"><a data-action="select-all">Select all</a><a data-action="clear-all">Clear all</a></div>';
  dropdown.innerHTML = html;

  // Re-apply current search filter visually
  if (opts.search && searchValue) {
    applyMsSearch(id, searchValue);
  }

  // Wire change
  dropdown.querySelectorAll('input[type="checkbox"]').forEach(cb => {
    cb.addEventListener('change', () => {
      const v = cb.value;
      if (cb.checked) sel.add(v); else sel.delete(v);
      updateMsLabel(id);
      opts.onChange();
    });
  });
  // Search input
  const searchInput = dropdown.querySelector('.ms-search-box input');
  if (searchInput) {
    searchInput.addEventListener('input', () => applyMsSearch(id, searchInput.value));
    searchInput.addEventListener('keydown', e => { if (e.key === 'Escape') { searchInput.value = ''; applyMsSearch(id, ''); }});
  }
  // Action links
  dropdown.querySelector('[data-action="select-all"]').addEventListener('click', e => {
    e.preventDefault();
    // Select-all respects the current search filter: select only visible
    const visibleItems = getVisibleItems(id);
    visibleItems.forEach(v => sel.add(v));
    dropdown.querySelectorAll('input[type="checkbox"]').forEach(cb => {
      if (visibleItems.indexOf(cb.value) !== -1) cb.checked = true;
    });
    updateMsLabel(id);
    opts.onChange();
  });
  dropdown.querySelector('[data-action="clear-all"]').addEventListener('click', e => {
    e.preventDefault();
    const visibleItems = getVisibleItems(id);
    visibleItems.forEach(v => sel.delete(v));
    dropdown.querySelectorAll('input[type="checkbox"]').forEach(cb => {
      if (visibleItems.indexOf(cb.value) !== -1) cb.checked = false;
    });
    updateMsLabel(id);
    opts.onChange();
  });
  updateMsLabel(id);
}

function applyMsSearch(id, query) {
  const r = MS_REGISTRY[id];
  if (!r) return;
  const q = query.toLowerCase();
  r.dropdown.querySelectorAll('.multi-select-option').forEach(opt => {
    const v = (opt.dataset.value || '').toLowerCase();
    opt.style.display = !q || v.indexOf(q) !== -1 ? '' : 'none';
  });
}

function getVisibleItems(id) {
  const r = MS_REGISTRY[id];
  if (!r) return [];
  return Array.from(r.dropdown.querySelectorAll('.multi-select-option'))
    .filter(opt => opt.style.display !== 'none')
    .map(opt => opt.dataset.value);
}

function updateMsLabel(id) {
  const r = MS_REGISTRY[id];
  if (!r) return;
  const { labelEl, opts } = r;
  const items = opts.getItems();
  const sel = opts.getSelected();
  const total = items.length;
  if (sel.size === total && total > 0) {
    labelEl.textContent = 'All ' + (opts.itemLabel || 'items');
    labelEl.classList.add('placeholder');
  } else if (sel.size === 0) {
    labelEl.textContent = 'No ' + (opts.itemLabel || 'items') + ' selected';
    labelEl.classList.add('placeholder');
  } else if (sel.size === 1) {
    labelEl.textContent = Array.from(sel)[0];
    labelEl.classList.remove('placeholder');
  } else {
    labelEl.textContent = sel.size + ' ' + (opts.itemLabel || 'items') + ' selected';
    labelEl.classList.remove('placeholder');
  }
}

// Close any open dropdown on outside click
document.addEventListener('click', () => {
  Object.keys(MS_REGISTRY).forEach(id => MS_REGISTRY[id].dropdown.classList.remove('open'));
});

// =====================================================
// FILTER WIRING
// =====================================================
function setupDatePresets() {
  const btns = document.querySelectorAll('#date-presets .preset-btn');
  btns.forEach(b => {
    b.addEventListener('click', () => {
      btns.forEach(x => x.classList.remove('active'));
      b.classList.add('active');
      const v = b.dataset.days;
      state.preset = v;
      const cd = document.getElementById('custom-dates');
      if (v === 'custom') {
        cd.classList.add('visible');
        if (!state.from) {
          const t = new Date('2026-05-21'); const f = new Date(t); f.setDate(t.getDate() - 30);
          document.getElementById('date-from').value = f.toISOString().slice(0, 10);
          document.getElementById('date-to').value = t.toISOString().slice(0, 10);
          state.from = f; state.to = t;
        }
      } else cd.classList.remove('visible');
      renderAll();
    });
  });
  document.getElementById('date-from').addEventListener('change', e => { state.from = new Date(e.target.value); renderAll(); });
  document.getElementById('date-to').addEventListener('change', e => { state.to = new Date(e.target.value); renderAll(); });
}

function setupAllMultiSelects() {
  setupMultiSelect({
    id: 'state-ms',
    itemLabel: 'states',
    search: false,
    getItems: () => STATES,
    getSelected: () => state.states,
    onChange: () => { renderAll(); }
  });
  setupMultiSelect({
    id: 'store-ms',
    itemLabel: 'stores',
    search: true,
    searchPlaceholder: 'Search stores...',
    getItems: () => STORES,
    getSelected: () => state.stores,
    onChange: () => { renderAll(); }
  });
  setupMultiSelect({
    id: 'type-ms',
    itemLabel: 'types',
    search: false,
    getItems: () => TYPES,
    getSelected: () => state.types,
    onChange: () => { renderAll(); }
  });
}

function setupReset() {
  document.getElementById('reset-btn').addEventListener('click', () => {
    state.preset = 30; state.from = null; state.to = null;
    state.stores = new Set(STORES);
    state.states = new Set(STATES);
    state.types = new Set(TYPES);
    state.leaderboardMode = 'total';
    state.leaderboardExpanded = false;
    state.reviewSearch = '';
    state.reviewsMode = 'total';
    document.querySelectorAll('#date-presets .preset-btn').forEach(b => b.classList.toggle('active', b.dataset.days === '30'));
    document.getElementById('custom-dates').classList.remove('visible');
    document.querySelectorAll('#lb-toggle .toggle-btn').forEach(b => b.classList.toggle('active', b.dataset.mode === 'total'));
    document.querySelectorAll('#reviews-toggle .toggle-btn').forEach(b => b.classList.toggle('active', b.dataset.mode === 'total'));
    document.getElementById('review-search').value = '';
    document.getElementById('review-search-clear').classList.remove('visible');
    // Re-render multi-selects to reflect reset
    renderMultiSelect('state-ms');
    renderMultiSelect('store-ms');
    renderMultiSelect('type-ms');
    renderAll();
  });
}
function setupLeaderboardToggle() {
  document.querySelectorAll('#lb-toggle .toggle-btn').forEach(b => {
    b.addEventListener('click', () => {
      document.querySelectorAll('#lb-toggle .toggle-btn').forEach(x => x.classList.remove('active'));
      b.classList.add('active');
      state.leaderboardMode = b.dataset.mode;
      renderLeaderboard();
    });
  });
  document.getElementById('lb-expand-btn').addEventListener('click', () => {
    state.leaderboardExpanded = !state.leaderboardExpanded;
    renderLeaderboard();
  });
}
function setupReviewsToggle() {
  document.querySelectorAll('#reviews-toggle .toggle-btn').forEach(b => {
    b.addEventListener('click', () => {
      document.querySelectorAll('#reviews-toggle .toggle-btn').forEach(x => x.classList.remove('active'));
      b.classList.add('active');
      state.reviewsMode = b.dataset.mode;
      renderReviews();
    });
  });
}
function setupTableSort() {
  document.querySelectorAll('#lb-table thead th').forEach(th => {
    th.addEventListener('click', () => {
      const key = th.dataset.sort; if (!key) return;
      if (lbSortKey === key) lbSortDir *= -1;
      else { lbSortKey = key; lbSortDir = (key === 'store' || key === 'state') ? 1 : -1; }
      renderLeaderboard();
    });
  });
}
function setupReviewSearch() {
  const input = document.getElementById('review-search');
  const clearBtn = document.getElementById('review-search-clear');
  input.addEventListener('input', () => {
    state.reviewSearch = input.value;
    clearBtn.classList.toggle('visible', !!input.value);
    renderReviews();
  });
  clearBtn.addEventListener('click', () => {
    input.value = '';
    state.reviewSearch = '';
    clearBtn.classList.remove('visible');
    renderReviews();
    input.focus();
  });
}

// =====================================================
// DATA LOADING
// =====================================================
function showBanner(kind, msg) { const el = document.getElementById('banner'); el.className = 'banner ' + kind + ' visible'; el.textContent = msg; }
function hideBanner() { document.getElementById('banner').className = 'banner'; }
function setBadge(kind, label) { const b = document.getElementById('source-badge'); b.className = 'badge ' + kind; b.textContent = label; }
function setUpdated(when) { document.getElementById('last-updated').textContent = 'Updated ' + new Date(when).toLocaleString('en-US'); }
function cacheKey() { return 'ziggis-review-dashboard:v2:' + DATA_URL; }
function readCache() {
  if (!CACHE_TTL_MS) return null;
  try { const raw = localStorage.getItem(cacheKey()); if (!raw) return null;
    const o = JSON.parse(raw); if (Date.now() - o.t > CACHE_TTL_MS) return null; return o.payload;
  } catch (_) { return null; }
}
function writeCache(payload) { if (!CACHE_TTL_MS) return; try { localStorage.setItem(cacheKey(), JSON.stringify({ t: Date.now(), payload: payload })); } catch (_) {} }

function applyPayload(payload, sourceLabel) {
  if (!payload || !Array.isArray(payload.reviews)) throw new Error('Bad payload from web app');
  if (Array.isArray(payload.stores) && payload.stores.length > 0) STORES = payload.stores.slice().sort();
  if (payload.storeMeta && typeof payload.storeMeta === 'object') {
    STORE_META = payload.storeMeta;
    // Rebuild STATES from metadata
    const stateSet = new Set();
    Object.keys(STORE_META).forEach(k => { const st = (STORE_META[k] || {}).state; if (st) stateSet.add(st); });
    STATES = Array.from(stateSet).sort();
  }
  const typeSet = new Set();
  payload.reviews.forEach(r => { if (r.type) typeSet.add(r.type); if (Array.isArray(r.types)) r.types.forEach(t => t && typeSet.add(t)); });
  if (typeSet.size > 0) TYPES = Array.from(typeSet).sort();
  REVIEWS = payload.reviews;
  // Reset selections to include everything new
  state.stores = new Set(STORES);
  state.states = new Set(STATES);
  state.types = new Set(TYPES);
  renderMultiSelect('state-ms');
  renderMultiSelect('store-ms');
  renderMultiSelect('type-ms');
  setBadge(sourceLabel === 'live' ? 'live' : 'demo', sourceLabel === 'live' ? 'LIVE DATA' : 'DEMO DATA');
  setUpdated(payload.generatedAt || new Date());
  renderAll();
}

// =====================================================
// AUTH — password gate (token sent with each API call)
// =====================================================
const AUTH_KEY = 'ziggis-dashboard-pwd';
function readPw() {
  try { return localStorage.getItem(AUTH_KEY) || sessionStorage.getItem(AUTH_KEY) || ''; }
  catch (_) { return ''; }
}
function writePw(pw, remember) {
  try {
    if (remember) localStorage.setItem(AUTH_KEY, pw);
    else sessionStorage.setItem(AUTH_KEY, pw);
  } catch (_) {}
}
function clearPw() {
  try { localStorage.removeItem(AUTH_KEY); sessionStorage.removeItem(AUTH_KEY); } catch (_) {}
}
function dataUrlWithToken() {
  if (!DATA_URL) return '';
  const pw = readPw();
  if (!pw) return DATA_URL;
  const sep = DATA_URL.indexOf('?') >= 0 ? '&' : '?';
  return DATA_URL + sep + 'token=' + encodeURIComponent(pw);
}

function showLogin(errorMsg) {
  const ov = document.getElementById('login-overlay');
  ov.classList.add('visible');
  ov.setAttribute('aria-hidden', 'false');
  document.getElementById('login-error').textContent = errorMsg || '';
  document.getElementById('signout-btn').classList.add('hidden');
  setTimeout(() => document.getElementById('login-password').focus(), 50);
}
function hideLogin() {
  const ov = document.getElementById('login-overlay');
  ov.classList.remove('visible');
  ov.setAttribute('aria-hidden', 'true');
  document.getElementById('login-error').textContent = '';
  document.getElementById('login-password').value = '';
  if (readPw()) document.getElementById('signout-btn').classList.remove('hidden');
}

function fetchLive() {
  const url = dataUrlWithToken();
  return fetch(url, { method: 'GET', redirect: 'follow' })
    .then(res => { if (!res.ok) throw new Error('HTTP ' + res.status); return res.json(); })
    .catch(() => new Promise((resolve, reject) => {
      const cb = '__ziggis_cb_' + Date.now();
      const sep = url.indexOf('?') >= 0 ? '&' : '?';
      const fullUrl = url + sep + 'callback=' + cb;
      window[cb] = function(data) { delete window[cb]; if (script.parentNode) script.parentNode.removeChild(script); resolve(data); };
      const script = document.createElement('script');
      script.src = fullUrl;
      script.onerror = () => { delete window[cb]; if (script.parentNode) script.parentNode.removeChild(script); reject(new Error('Both fetch and JSONP failed')); };
      document.body.appendChild(script);
      setTimeout(() => { if (window[cb]) { delete window[cb]; if (script.parentNode) script.parentNode.removeChild(script); reject(new Error('Request timed out after 20s')); } }, 20000);
    }));
}

function loadData(force) {
  if (!DATA_URL) {
    setBadge('demo', 'DEMO DATA');
    setUpdated(new Date());
    showBanner('warn', 'Showing demo data. Open via your Apps Script /exec URL to see live data.');
    return;
  }
  hideBanner();
  setBadge('live', 'LOADING…');
  if (!force) {
    const cached = readCache();
    if (cached) { try { applyPayload(cached, 'live'); hideLogin(); return; } catch (_) {} }
  }
  fetchLive()
    .then(payload => {
      if (payload && payload.error) {
        if (/unauthor/i.test(payload.error)) {
          // Password missing or wrong — prompt
          setBadge('error', 'SIGN IN');
          clearPw();
          showLogin('Incorrect password. Try again.');
          return;
        }
        throw new Error(payload.error);
      }
      writeCache(payload);
      applyPayload(payload, 'live');
      hideBanner();
      hideLogin();
    })
    .catch(err => {
      setBadge('error', 'CONNECTION ERROR');
      showBanner('error', 'Could not load live data: ' + err.message + '. Showing demo data instead. Verify the web app deployment access is set to "Anyone".');
      setUpdated(new Date());
    });
}

function setupLoginForm() {
  const form = document.getElementById('login-form');
  const pwInput = document.getElementById('login-password');
  const rememberInput = document.getElementById('login-remember');
  const submitBtn = document.getElementById('login-submit');
  const errEl = document.getElementById('login-error');
  const showBtn = document.getElementById('show-pw-btn');
  showBtn.addEventListener('click', () => {
    if (pwInput.type === 'password') { pwInput.type = 'text'; showBtn.textContent = 'Hide'; }
    else { pwInput.type = 'password'; showBtn.textContent = 'Show'; }
  });
  form.addEventListener('submit', e => {
    e.preventDefault();
    const pw = pwInput.value;
    if (!pw) return;
    errEl.textContent = '';
    submitBtn.disabled = true;
    submitBtn.textContent = 'Signing in…';
    // Try the API with this password. Don't write to storage yet —
    // wait until the API accepts it.
    const sep = DATA_URL.indexOf('?') >= 0 ? '&' : '?';
    const testUrl = DATA_URL + sep + 'token=' + encodeURIComponent(pw);
    fetch(testUrl, { method: 'GET', redirect: 'follow' })
      .then(res => res.json())
      .then(payload => {
        if (payload && payload.error && /unauthor/i.test(payload.error)) {
          errEl.textContent = 'Incorrect password.';
          submitBtn.disabled = false;
          submitBtn.textContent = 'Sign in';
          pwInput.focus();
          pwInput.select();
          return;
        }
        if (payload && payload.error) {
          errEl.textContent = 'Sign-in failed: ' + payload.error;
          submitBtn.disabled = false;
          submitBtn.textContent = 'Sign in';
          return;
        }
        // Success — store and apply
        writePw(pw, !!rememberInput.checked);
        writeCache(payload);
        applyPayload(payload, 'live');
        hideBanner();
        hideLogin();
        submitBtn.disabled = false;
        submitBtn.textContent = 'Sign in';
      })
      .catch(err => {
        errEl.textContent = 'Could not reach the server. Try again.';
        submitBtn.disabled = false;
        submitBtn.textContent = 'Sign in';
      });
  });
}

function setupSignOut() {
  document.getElementById('signout-btn').addEventListener('click', () => {
    clearPw();
    try { localStorage.removeItem(cacheKey()); } catch (_) {}
    showLogin('Signed out.');
  });
}

// =====================================================
// INIT
// =====================================================
function init() {
  setupAllMultiSelects();
  setupDatePresets();
  setupReset();
  setupLeaderboardToggle();
  setupReviewsToggle();
  setupTableSort();
  setupReviewSearch();
  setupLoginForm();
  setupSignOut();
  renderAll();
  setUpdated(new Date());
  // If running against a live API, loadData() handles 401 by showing
  // the login overlay. If no DATA_URL (demo file mode), no login is needed.
  loadData(false);
  if (DATA_URL && readPw()) {
    document.getElementById('signout-btn').classList.remove('hidden');
  }
  document.getElementById('reload-btn').addEventListener('click', () => {
    const btn = document.getElementById('reload-btn');
    btn.disabled = true; btn.textContent = '↻ Loading…';
    loadData(true);
    setTimeout(() => { btn.disabled = false; btn.textContent = '↻ Reload'; }, 1200);
  });
}
init();
</script>
</body>
</html>
