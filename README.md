<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>HighBuff AI — 주식 예측</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Syne:wght@400;600;800&display=swap" rel="stylesheet" />
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg:        #090d14;
    --bg2:       #0f1623;
    --bg3:       #151e2e;
    --border:    rgba(255,255,255,0.07);
    --border2:   rgba(255,255,255,0.13);
    --text:      #e8edf5;
    --muted:     #6b7a96;
    --gold:      #f0b429;
    --gold-dim:  rgba(240,180,41,0.12);
    --green:     #22d3a0;
    --green-dim: rgba(34,211,160,0.10);
    --red:       #f25f5c;
    --red-dim:   rgba(242,95,92,0.10);
    --blue:      #4fa3f7;
    --blue-dim:  rgba(79,163,247,0.10);
    --radius:    12px;
    --font-display: 'Syne', sans-serif;
    --font-mono:    'DM Mono', monospace;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font-mono);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Grid background */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(79,163,247,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(79,163,247,0.03) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  /* Glow orbs */
  body::after {
    content: '';
    position: fixed;
    width: 600px; height: 600px;
    top: -200px; left: -200px;
    background: radial-gradient(circle, rgba(79,163,247,0.06) 0%, transparent 70%);
    pointer-events: none;
    z-index: 0;
  }

  .page {
    position: relative;
    z-index: 1;
    max-width: 960px;
    margin: 0 auto;
    padding: 48px 24px 80px;
  }

  /* ── HEADER ─────────────────────────── */
  header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 56px;
    animation: fadeUp 0.6s ease both;
  }

  .logo {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  .logo-sub {
    font-family: var(--font-mono);
    font-size: 10px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    opacity: 0.8;
  }

  .logo-title {
    font-family: var(--font-display);
    font-size: 28px;
    font-weight: 800;
    letter-spacing: -0.02em;
    background: linear-gradient(135deg, var(--text) 40%, var(--blue) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .status-dot {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    color: var(--muted);
  }

  .dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--green);
    box-shadow: 0 0 8px var(--green);
    animation: pulse 2s ease infinite;
  }

  /* ── SEARCH BAR ──────────────────────── */
  .search-wrap {
    margin-bottom: 48px;
    animation: fadeUp 0.6s 0.1s ease both;
  }

  .search-label {
    font-size: 10px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 12px;
    display: block;
  }

  .search-row {
    display: flex;
    gap: 12px;
    align-items: stretch;
  }

  .search-input-wrap {
    flex: 1;
    position: relative;
  }

  .search-input-wrap::before {
    content: '›';
    position: absolute;
    left: 18px;
    top: 50%;
    transform: translateY(-50%);
    color: var(--gold);
    font-size: 20px;
    pointer-events: none;
  }

  input[type="text"] {
    width: 100%;
    padding: 16px 20px 16px 42px;
    background: var(--bg2);
    border: 1px solid var(--border2);
    border-radius: var(--radius);
    color: var(--text);
    font-family: var(--font-mono);
    font-size: 15px;
    letter-spacing: 0.05em;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
  }

  input[type="text"]::placeholder { color: var(--muted); }

  input[type="text"]:focus {
    border-color: var(--blue);
    box-shadow: 0 0 0 3px rgba(79,163,247,0.12);
  }

  button.search-btn {
    padding: 16px 32px;
    background: var(--gold);
    border: none;
    border-radius: var(--radius);
    color: #0d0d0d;
    font-family: var(--font-display);
    font-size: 14px;
    font-weight: 600;
    letter-spacing: 0.05em;
    cursor: pointer;
    white-space: nowrap;
    transition: opacity 0.2s, transform 0.15s;
  }

  button.search-btn:hover { opacity: 0.88; transform: translateY(-1px); }
  button.search-btn:active { transform: scale(0.97); }
  button.search-btn:disabled { opacity: 0.4; cursor: not-allowed; transform: none; }

  /* ── SECTION TITLE ──────────────────── */
  .section-header {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
  }

  .section-line {
    flex: 1;
    height: 1px;
    background: var(--border);
  }

  .section-label {
    font-size: 10px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--muted);
    white-space: nowrap;
  }

  /* ── MARKET CAP GRID ─────────────────── */
  .market-section {
    margin-bottom: 48px;
    animation: fadeUp 0.6s 0.2s ease both;
  }

  .market-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 12px;
  }

  .market-card {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 20px;
    position: relative;
    overflow: hidden;
    transition: border-color 0.2s, transform 0.2s;
  }

  .market-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--gold), transparent);
    opacity: 0.6;
  }

  .market-card:hover {
    border-color: var(--border2);
    transform: translateY(-2px);
  }

  .card-label {
    font-size: 11px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 10px;
  }

  .card-value {
    font-family: var(--font-display);
    font-size: 22px;
    font-weight: 700;
    color: var(--text);
    letter-spacing: -0.02em;
  }

  .card-unit {
    font-size: 11px;
    color: var(--muted);
    margin-top: 4px;
  }

  /* ── RAW DATA PILLS ──────────────────── */
  .raw-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
  }

  .pill {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 6px 12px;
    font-size: 11px;
    color: var(--muted);
    display: flex;
    gap: 6px;
  }

  .pill span:last-child { color: var(--text); }

  /* ── PREDICTION RESULT ──────────────── */
  .result-section {
    animation: fadeUp 0.5s ease both;
  }

  .result-card {
    background: var(--bg2);
    border: 1px solid var(--border2);
    border-radius: 16px;
    overflow: hidden;
  }

  /* Signal banner */
  .signal-banner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20px 28px;
  }

  .signal-banner.buy  { background: var(--green-dim); border-bottom: 1px solid rgba(34,211,160,0.15); }
  .signal-banner.sell { background: var(--red-dim);   border-bottom: 1px solid rgba(242,95,92,0.15); }
  .signal-banner.hold { background: var(--gold-dim);  border-bottom: 1px solid rgba(240,180,41,0.15); }
  .signal-banner.default { background: var(--blue-dim); border-bottom: 1px solid rgba(79,163,247,0.15); }

  .signal-name {
    font-family: var(--font-display);
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted);
  }

  .signal-badge {
    font-family: var(--font-display);
    font-size: 26px;
    font-weight: 800;
    letter-spacing: -0.02em;
  }

  .signal-badge.buy  { color: var(--green); }
  .signal-badge.sell { color: var(--red); }
  .signal-badge.hold { color: var(--gold); }
  .signal-badge.default { color: var(--blue); }

  /* Result body */
  .result-body {
    padding: 24px 28px;
  }

  .metrics-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 20px;
    margin-bottom: 24px;
  }

  .metric {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .metric-label {
    font-size: 10px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--muted);
  }

  .metric-value {
    font-family: var(--font-display);
    font-size: 20px;
    font-weight: 700;
    color: var(--text);
  }

  /* Analysis text */
  .analysis-box {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 18px 20px;
    font-size: 13px;
    line-height: 1.75;
    color: var(--muted);
    white-space: pre-wrap;
    word-break: keep-all;
  }

  /* Raw JSON fallback */
  .raw-json {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 18px 20px;
    font-size: 12px;
    line-height: 1.7;
    color: var(--muted);
    overflow-x: auto;
    max-height: 400px;
    overflow-y: auto;
  }

  /* ── LOADING ─────────────────────────── */
  .loading-wrap {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 32px 0;
    color: var(--muted);
    font-size: 13px;
  }

  .spinner {
    width: 18px; height: 18px;
    border: 2px solid var(--border2);
    border-top-color: var(--gold);
    border-radius: 50%;
    animation: spin 0.7s linear infinite;
  }

  /* ── ERROR ───────────────────────────── */
  .error-box {
    background: var(--red-dim);
    border: 1px solid rgba(242,95,92,0.25);
    border-radius: var(--radius);
    padding: 16px 20px;
    font-size: 13px;
    color: var(--red);
    margin-bottom: 24px;
  }

  /* ── PLACEHOLDER ─────────────────────── */
  .placeholder {
    text-align: center;
    padding: 60px 0;
    color: var(--muted);
  }

  .placeholder-icon {
    font-size: 48px;
    margin-bottom: 16px;
    opacity: 0.2;
  }

  .placeholder p { font-size: 13px; line-height: 1.7; }

  /* ── ANIMATIONS ──────────────────────── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(16px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50%       { opacity: 0.4; }
  }

  /* ── RESPONSIVE ──────────────────────── */
  @media (max-width: 600px) {
    .search-row { flex-direction: column; }
    header { flex-direction: column; align-items: flex-start; gap: 12px; }
    .signal-banner { flex-direction: column; align-items: flex-start; gap: 6px; }
    .logo-title { font-size: 22px; }
  }
</style>
</head>
<body>
<div class="page">

  <!-- HEADER -->
  <header>
    <div class="logo">
      <span class="logo-sub">AI Powered</span>
      <span class="logo-title">HighBuff Stock AI</span>
    </div>
    <div class="status-dot">
      <div class="dot"></div>
      실시간 연결
    </div>
  </header>

  <!-- SEARCH -->
  <div class="search-wrap">
    <span class="search-label">종목 AI 예측</span>
    <div class="search-row">
      <div class="search-input-wrap">
        <input type="text" id="stockInput" placeholder="종목명 입력  (예: APPLE, SAMSUNG, TSLA…)" autocomplete="off" />
      </div>
      <button class="search-btn" id="searchBtn" onclick="searchStock()">예측 실행</button>
    </div>
  </div>

  <!-- MARKET CAP -->
  <div class="market-section">
    <div class="section-header">
      <span class="section-label">시가총액 현황</span>
      <div class="section-line"></div>
      <button onclick="loadMarketCap()" style="background:none;border:none;color:var(--muted);font-family:var(--font-mono);font-size:11px;cursor:pointer;letter-spacing:0.1em;">↻ 새로고침</button>
    </div>
    <div id="marketCapArea">
      <div class="loading-wrap"><div class="spinner"></div>시장 데이터 로딩 중…</div>
    </div>
  </div>

  <!-- PREDICTION RESULT -->
  <div id="resultArea"></div>

</div>

<script>
const API_BASE = 'https://openai.highbuff.com';

/* ── 시가총액 ─────────────────────────── */
async function loadMarketCap() {
  const el = document.getElementById('marketCapArea');
  el.innerHTML = '<div class="loading-wrap"><div class="spinner"></div>시장 데이터 로딩 중…</div>';
  try {
    const res = await fetch(`${API_BASE}/?method=marketCap`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    renderMarketCap(data);
  } catch (e) {
    el.innerHTML = `<div class="error-box">시가총액 데이터를 불러오지 못했습니다: ${e.message}</div>`;
  }
}

function renderMarketCap(data) {
  const el = document.getElementById('marketCapArea');
  if (!data || typeof data !== 'object') {
    el.innerHTML = `<div class="error-box">데이터 형식이 올바르지 않습니다.</div>`;
    return;
  }

  const entries = Object.entries(data);
  if (entries.length === 0) {
    el.innerHTML = `<div class="error-box">데이터가 없습니다.</div>`;
    return;
  }

  /* 숫자형 vs 문자형 분리 */
  const numericEntries = entries.filter(([, v]) => typeof v === 'number');
  const otherEntries   = entries.filter(([, v]) => typeof v !== 'number');

  let html = '';

  if (numericEntries.length) {
    html += `<div class="market-grid">`;
    numericEntries.forEach(([key, value]) => {
      const formatted = formatNumber(value);
      html += `
        <div class="market-card">
          <div class="card-label">${escHtml(key)}</div>
          <div class="card-value">${formatted.value}</div>
          <div class="card-unit">${formatted.unit}</div>
        </div>`;
    });
    html += `</div>`;
  }

  if (otherEntries.length) {
    html += `<div class="raw-pills">`;
    otherEntries.forEach(([k, v]) => {
      html += `<div class="pill"><span>${escHtml(k)}</span><span>${escHtml(String(v))}</span></div>`;
    });
    html += `</div>`;
  }

  el.innerHTML = html;
}

function formatNumber(val) {
  const abs = Math.abs(val);
  if (abs >= 1e12) return { value: (val / 1e12).toFixed(2), unit: '조 달러 (Trillion)' };
  if (abs >= 1e9)  return { value: (val / 1e9).toFixed(2),  unit: '십억 달러 (Billion)' };
  if (abs >= 1e6)  return { value: (val / 1e6).toFixed(2),  unit: '백만 달러 (Million)' };
  return { value: Number(val).toLocaleString(), unit: '' };
}

/* ── 주식 예측 ───────────────────────── */
async function searchStock() {
  const input = document.getElementById('stockInput');
  const btn   = document.getElementById('searchBtn');
  const name  = input.value.trim();
  if (!name) { input.focus(); return; }

  const result = document.getElementById('resultArea');
  btn.disabled = true;
  btn.textContent = '분석 중…';
  result.innerHTML = `
    <div class="section-header" style="margin-bottom:24px">
      <span class="section-label">${escHtml(name)} — AI 예측 결과</span>
      <div class="section-line"></div>
    </div>
    <div class="loading-wrap"><div class="spinner"></div>AI가 포트폴리오를 분석하고 있습니다…</div>`;

  try {
    const res = await fetch(`${API_BASE}/?method=portfolioAI&name=${encodeURIComponent(name)}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    renderPrediction(name, data);
  } catch (e) {
    result.innerHTML = `
      <div class="section-header" style="margin-bottom:16px">
        <span class="section-label">${escHtml(name)} — AI 예측 결과</span>
        <div class="section-line"></div>
      </div>
      <div class="error-box">예측 데이터를 불러오지 못했습니다: ${e.message}</div>`;
  } finally {
    btn.disabled = false;
    btn.textContent = '예측 실행';
  }
}

function renderPrediction(name, data) {
  const el = document.getElementById('resultArea');

  /* signal 판별 */
  const rawSignal = (data.signal || data.recommendation || data.action || '').toString().toUpperCase();
  const signalClass = rawSignal.includes('BUY') ? 'buy'
    : rawSignal.includes('SELL') ? 'sell'
    : rawSignal.includes('HOLD') ? 'hold'
    : 'default';

  const signalLabel = rawSignal || 'ANALYSIS';

  /* 수치 필드 */
  const metrics = [];
  if (data.confidence !== undefined) metrics.push({ label: '신뢰도', value: (data.confidence * 100 > 1 ? data.confidence.toFixed(1) : (data.confidence * 100).toFixed(1)) + '%' });
  if (data.targetPrice !== undefined) metrics.push({ label: '목표가', value: '$' + Number(data.targetPrice).toFixed(2) });
  if (data.currentPrice !== undefined) metrics.push({ label: '현재가', value: '$' + Number(data.currentPrice).toFixed(2) });
  if (data.upside !== undefined)   metrics.push({ label: '상승여력', value: Number(data.upside).toFixed(1) + '%' });
  if (data.risk !== undefined)     metrics.push({ label: '리스크', value: escHtml(String(data.risk)) });

  /* 분석 텍스트 */
  const analysis = data.analysis || data.summary || data.description || data.reason || '';

  /* 기타 키-값 */
  const knownKeys = new Set(['signal','recommendation','action','confidence','targetPrice','currentPrice','upside','risk','analysis','summary','description','reason']);
  const extras = Object.entries(data).filter(([k]) => !knownKeys.has(k));

  let html = `
    <div class="section-header" style="margin-bottom:20px">
      <span class="section-label">${escHtml(name)} — AI 예측 결과</span>
      <div class="section-line"></div>
    </div>
    <div class="result-section">
      <div class="result-card">

        <div class="signal-banner ${signalClass}">
          <div class="signal-name">${escHtml(name)}</div>
          <div class="signal-badge ${signalClass}">${escHtml(signalLabel)}</div>
        </div>

        <div class="result-body">`;

  if (metrics.length) {
    html += `<div class="metrics-row">`;
    metrics.forEach(m => {
      html += `<div class="metric">
        <div class="metric-label">${m.label}</div>
        <div class="metric-value">${m.value}</div>
      </div>`;
    });
    html += `</div>`;
  }

  if (analysis) {
    html += `<div class="analysis-box">${escHtml(analysis)}</div>`;
  }

  if (extras.length) {
    html += `<div class="raw-pills" style="margin-top:16px">`;
    extras.forEach(([k, v]) => {
      html += `<div class="pill"><span>${escHtml(k)}</span><span>${escHtml(JSON.stringify(v))}</span></div>`;
    });
    html += `</div>`;
  }

  /* 아무 의미있는 필드도 없으면 raw JSON */
  if (!metrics.length && !analysis && !extras.length) {
    html += `<div class="raw-json">${escHtml(JSON.stringify(data, null, 2))}</div>`;
  }

  html += `</div></div></div>`;
  el.innerHTML = html;
}

/* ── helpers ────────────────────────── */
function escHtml(str) {
  return String(str)
    .replace(/&/g,'&amp;').replace(/</g,'&lt;')
    .replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

/* Enter key */
document.addEventListener('DOMContentLoaded', () => {
  loadMarketCap();
  document.getElementById('stockInput').addEventListener('keydown', e => {
    if (e.key === 'Enter') searchStock();
  });
});
</script>
</body>
</html>
