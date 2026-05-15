#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">  
<meta name="apple-mobile-web-app-capable" content="yes">  
<meta name="apple-mobile-web-app-status-bar-style" content="black">  
<meta name="apple-mobile-web-app-title" content="SBD">  
<meta name="theme-color" content="#111111">  
<title>SBD Program</title>  
<script>  
(function(){  
  const svg = '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 180 180"><rect width="180" height="180" rx="40" fill="#111111"/><rect x="8" y="8" width="164" height="164" rx="34" fill="none" stroke="#e02020" stroke-width="3" opacity="0.4"/><rect x="30" y="85" width="120" height="10" rx="5" fill="#e02020"/><rect x="22" y="68" width="14" height="44" rx="5" fill="#e02020"/><rect x="38" y="73" width="8" height="34" rx="3" fill="#c01818"/><rect x="144" y="68" width="14" height="44" rx="5" fill="#e02020"/><rect x="134" y="73" width="8" height="34" rx="3" fill="#c01818"/><text x="90" y="52" font-family="Arial Black,sans-serif" font-size="22" font-weight="900" fill="#e02020" text-anchor="middle" letter-spacing="4">SBD</text><rect x="82" y="78" width="16" height="24" rx="4" fill="#333"/></svg>';  
  const b64 = 'data:image/svg+xml;base64,' + btoa(svg);  
  const a = document.createElement('link'); a.rel='apple-touch-icon'; a.href=b64; document.head.appendChild(a);  
  const f = document.createElement('link'); f.rel='icon'; f.href=b64; document.head.appendChild(f);  
})();  
</script>  
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800&family=Barlow:wght@300;400;500;600&display=swap" rel="stylesheet">  
<style>  
:root {  
  --bg:        #111111;  
  --card:      #1a1a1a;  
  --card2:     #222222;  
  --border:    #2e2e2e;  
  --red:       #e02020;  
  --red-soft:  #c01818;  
  --red-glow:  rgba(224,32,32,0.15);  
  --red-dim:   rgba(224,32,32,0.08);  
  --grey:      #888;  
  --grey-lt:   #aaa;  
  --text:      #f2f2f2;  
  --muted:     #555;  
  --radius:    14px;  
  --radius-sm: 9px;  
}  
  
* { box-sizing:border-box; margin:0; padding:0; -webkit-tap-highlight-color:transparent; }  
  
body {  
  background: var(--bg);  
  color: var(--text);  
  font-family: 'Barlow', sans-serif;  
  min-height: 100vh;  
  padding-bottom: 32px;  
}  
  
.header {  
  background: #161616;  
  border-bottom: 1px solid var(--border);  
  padding: 18px 20px 14px;  
  position: sticky;  
  top: 0;  
  z-index: 200;  
}  
.header-row {  
  display: flex;  
  align-items: center;  
  justify-content: space-between;  
}  
.brand {  
  font-family: 'Barlow Condensed', sans-serif;  
  font-weight: 800;  
  font-size: 26px;  
  letter-spacing: 3px;  
  color: var(--red);  
  text-transform: uppercase;  
}  
.bw-chip {  
  background: var(--card2);  
  border: 1px solid var(--border);  
  border-radius: 20px;  
  padding: 5px 12px;  
  font-size: 12px;  
  font-weight: 600;  
  color: var(--grey-lt);  
  letter-spacing: 1px;  
}  
  
.stats-row {  
  display: grid;  
  grid-template-columns: repeat(4, 1fr);  
  gap: 8px;  
  padding: 14px 16px;  
  background: #161616;  
  border-bottom: 1px solid var(--border);  
}  
.stat-box {  
  background: var(--card);  
  border: 1px solid var(--border);  
  border-radius: var(--radius-sm);  
  padding: 10px 8px;  
  text-align: center;  
}  
.stat-lift {  
  font-family: 'Barlow Condensed', sans-serif;  
  font-size: 11px;  
  font-weight: 600;  
  letter-spacing: 2px;  
  color: var(--grey);  
  text-transform: uppercase;  
  margin-bottom: 3px;  
}  
.stat-kg {  
  font-family: 'Barlow Condensed', sans-serif;  
  font-size: 22px;  
  font-weight: 700;  
  line-height: 1;  
}  
.stat-kg .unit { font-size: 13px; color: var(--grey); font-weight: 400; }  
.red-val { color: var(--red); }  
.grey-val { color: var(--grey-lt); }  
  
.nav {  
  display: flex;  
  background: #161616;  
  border-bottom: 1px solid var(--border);  
  overflow-x: auto;  
  scrollbar-width: none;  
  position: sticky;  
  top: 69px;  
  z-index: 190;  
}  
.nav::-webkit-scrollbar { display:none; }  
.nav-btn {  
  flex-shrink: 0;  
  background: none;  
  border: none;  
  border-bottom: 2.5px solid transparent;  
  color: var(--grey);  
  font-family: 'Barlow Condensed', sans-serif;  
  font-size: 14px;  
  font-weight: 600;  
  letter-spacing: 1.5px;  
  text-transform: uppercase;  
  padding: 12px 18px;  
  cursor: pointer;  
  transition: color .15s, border-color .15s;  
}  
.nav-btn.active { color: var(--red); border-bottom-color: var(--red); }  
  
.page { display:none; padding: 16px; }  
.page.active { display:block; }  
  
.page-title {  
  font-family: 'Barlow Condensed', sans-serif;  
  font-size: 28px;  
  font-weight: 800;  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  color: var(--text);  
  margin-bottom: 2px;  
}  
.page-sub {  
  font-size: 12px;  
  color: var(--grey);  
  letter-spacing: 1px;  
  text-transform: uppercase;  
  margin-bottom: 18px;  
  font-weight: 500;  
}  
  
.week-grid {  
  display: grid;  
  grid-template-columns: repeat(6, 1fr);  
  gap: 6px;  
  margin-bottom: 18px;  
}  
.wg-cell {  
  background: var(--card);  
  border: 1px solid var(--border);  
  border-radius: var(--radius-sm);  
  padding: 8px 4px;  
  text-align: center;  
  font-family: 'Barlow Condensed', sans-serif;  
}  
.wg-day { font-size: 10px; letter-spacing: 1px; color: var(--grey); margin-bottom: 5px; text-transform: uppercase; }  
.wg-dot { width: 9px; height: 9px; border-radius: 50%; margin: 0 auto 4px; }  
.wg-tag { font-size: 9px; color: var(--grey); letter-spacing: 0.5px; }  
.dot-s { background: var(--red); }  
.dot-h { background: #555; }  
  
.legend { display: flex; gap: 14px; margin-bottom: 18px; flex-wrap: wrap; }  
.legend-item { display: flex; align-items: center; gap: 6px; font-size: 12px; color: var(--grey-lt); font-weight: 500; }  
.leg-dot { width: 8px; height: 8px; border-radius: 50%; }  
  
.day-card {  
  background: var(--card);  
  border: 1px solid var(--border);  
  border-radius: var(--radius);  
  margin-bottom: 10px;  
  overflow: hidden;  
  transition: border-color .2s;  
}  
.day-card.open { border-color: #3a1515; }  
  
.day-header {  
  display: flex;  
  align-items: center;  
  justify-content: space-between;  
  padding: 15px 18px;  
  cursor: pointer;  
  user-select: none;  
}  
.day-header:active { background: rgba(255,255,255,0.02); }  
  
.day-left { display: flex; align-items: center; gap: 10px; }  
.day-num {  
  width: 32px; height: 32px;  
  background: var(--red-dim);  
  border: 1px solid rgba(224,32,32,0.2);  
  border-radius: 8px;  
  display: flex; align-items: center; justify-content: center;  
  font-family: 'Barlow Condensed', sans-serif;  
  font-size: 15px; font-weight: 700; color: var(--red);  
}  
.day-num.rest-num { background: var(--card2); border-color: var(--border); color: var(--muted); }  
.day-name {  
  font-family: 'Barlow Condensed', sans-serif;  
  font-size: 17px; font-weight: 700; letter-spacing: 1px;  
  text-transform: uppercase; line-height: 1.1;  
}  
.day-focus { font-size: 11px; color: var(--grey); font-weight: 500; letter-spacing: 0.5px; margin-top: 1px; }  
.day-right { display: flex; align-items: center; gap: 8px; }  
.day-badge {  
  font-family: 'Barlow Condensed', sans-serif;  
  font-size: 11px; font-weight: 700; letter-spacing: 1.5px;  
  text-transform: uppercase; padding: 4px 10px; border-radius: 20px;  
}  
.badge-str { background: var(--red-dim); color: var(--red); border: 1px solid rgba(224,32,32,0.2); }  
.badge-hyp { background: rgba(255,255,255,0.04); color: var(--grey-lt); border: 1px solid var(--border); }  
.badge-rest { background: transparent; color: var(--muted); border: 1px solid var(--border); }  
.chevron { color: var(--muted); font-size: 12px; transition: transform .25s; line-height: 1; }  
.day-card.open .chevron { transform: rotate(180deg); color: var(--red); }  
.info-card.open .chevron { transform: rotate(180deg); color: var(--red); }  
  
.day-body { display: none; padding: 0 14px 14px; border-top: 1px solid var(--border); }  
.day-card.open .day-body { display: block; }  
  
.ex-block { background: var(--card2); border: 1px solid var(--border); border-radius: var(--radius-sm); margin-top: 10px; overflow: hidden; }  
.ex-header { display: flex; align-items: center; justify-content: space-between; padding: 11px 13px 4px; }  
.ex-name { font-family: 'Barlow Condensed', sans-serif; font-size: 16px; font-weight: 700; letter-spacing: 0.5px; color: var(--text); text-transform: uppercase; }  
.main-lift-tag { font-size: 9px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--red); background: var(--red-dim); border: 1px solid rgba(224,32,32,0.18); padding: 2px 7px; border-radius: 20px; }  
.ex-chips { display: flex; gap: 6px; flex-wrap: wrap; padding: 4px 13px 8px; }  
.chip { font-size: 11px; font-weight: 600; padding: 3px 9px; border-radius: 20px; letter-spacing: 0.3px; white-space: nowrap; }  
.chip-sets  { background: rgba(224,32,32,0.1); color: #e06060; border: 1px solid rgba(224,32,32,0.18); }  
.chip-rest  { background: rgba(100,100,100,0.12); color: var(--grey-lt); border: 1px solid var(--border); }  
.chip-tempo { background: rgba(255,255,255,0.04); color: var(--grey); border: 1px solid var(--border); }  
.ex-note { font-size: 13px; color: var(--grey-lt); line-height: 1.65; padding: 0 13px 11px; font-weight: 400; }  
.ex-note strong { color: var(--text); font-weight: 600; }  
  
.info-card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); margin-bottom: 10px; overflow: hidden; }  
.info-card.open { border-color: #2e2020; }  
.info-card-header { display: flex; align-items: center; justify-content: space-between; padding: 14px 16px; cursor: pointer; user-select: none; }  
.info-card-header:active { background: rgba(255,255,255,0.02); }  
.ic-left { display: flex; align-items: center; gap: 10px; }  
.ic-icon { width: 36px; height: 36px; background: var(--card2); border-radius: 9px; display: flex; align-items: center; justify-content: center; font-size: 18px; }  
.ic-title { font-family: 'Barlow Condensed', sans-serif; font-size: 16px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--text); }  
.ic-body { display: none; padding: 0 16px 14px; border-top: 1px solid var(--border); font-size: 13px; color: var(--grey-lt); line-height: 1.75; }  
.info-card.open .ic-body { display: block; }  
.ic-body strong { color: var(--text); font-weight: 600; }  
.ic-body .highlight { display: inline-block; background: var(--red-dim); border-left: 2px solid var(--red); border-radius: 0 6px 6px 0; padding: 6px 10px; margin: 8px 0; color: #e08080; font-size: 12px; }  
  
.macro-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 14px; }  
.macro-box { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 14px 12px; text-align: center; }  
.macro-num { font-family: 'Barlow Condensed', sans-serif; font-size: 28px; font-weight: 800; line-height: 1; margin-bottom: 3px; }  
.macro-unit { font-size: 10px; color: var(--grey); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 2px; }  
.macro-label { font-size: 11px; color: var(--grey); font-weight: 500; letter-spacing: 0.5px; }  
.m-red { color: var(--red); } .m-white { color: var(--text); } .m-grey { color: var(--grey-lt); }  
  
.alert { background: var(--red-dim); border: 1px solid rgba(224,32,32,0.18); border-radius: var(--radius-sm); padding: 12px 14px; font-size: 13px; color: #e08080; line-height: 1.6; margin-bottom: 14px; font-weight: 500; }  
  
.timer-card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 24px 20px; text-align: center; margin-bottom: 14px; }  
.timer-label { font-family: 'Barlow Condensed', sans-serif; font-size: 11px; letter-spacing: 3px; color: var(--grey); text-transform: uppercase; margin-bottom: 8px; }  
.timer-clock { font-family: 'Barlow Condensed', sans-serif; font-size: 80px; font-weight: 700; letter-spacing: 2px; line-height: 1; color: var(--red); margin-bottom: 4px; transition: color .3s; }  
.timer-clock.done { color: var(--grey-lt); }  
.timer-status { font-size: 11px; letter-spacing: 2px; color: var(--grey); text-transform: uppercase; margin-bottom: 20px; font-weight: 600; min-height: 16px; }  
.preset-row { display: flex; gap: 6px; justify-content: center; flex-wrap: wrap; margin-bottom: 18px; }  
.preset-btn { background: var(--card2); border: 1px solid var(--border); color: var(--grey-lt); font-family: 'Barlow Condensed', sans-serif; font-size: 13px; font-weight: 600; padding: 9px 14px; border-radius: 25px; cursor: pointer; transition: all .15s; text-align: center; line-height: 1.2; }  
.preset-btn .sub { font-size: 9px; color: var(--muted); display: block; letter-spacing: 0.5px; margin-top: 1px; }  
.preset-btn.sel { background: var(--red); color: #fff; border-color: var(--red); }  
.preset-btn.sel .sub { color: rgba(255,255,255,0.7); }  
.timer-btns { display: flex; gap: 10px; justify-content: center; }  
.tbtn { flex: 1; max-width: 140px; padding: 15px; border: none; border-radius: var(--radius-sm); font-family: 'Barlow Condensed', sans-serif; font-size: 17px; font-weight: 700; letter-spacing: 2px; cursor: pointer; transition: opacity .15s, transform .1s; text-transform: uppercase; }  
.tbtn:active { opacity: .8; transform: scale(.97); }  
.tbtn-start { background: var(--red); color: #fff; }  
.tbtn-reset { background: var(--card2); color: var(--grey-lt); border: 1px solid var(--border); }  
  
.target-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 14px; }  
.target-box { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 14px; text-align: center; }  
.target-lift { font-family: 'Barlow Condensed', sans-serif; font-size: 11px; letter-spacing: 2px; text-transform: uppercase; color: var(--grey); margin-bottom: 4px; }  
.target-now { font-size: 12px; color: var(--muted); margin-bottom: 2px; }  
.target-arrow { color: var(--red); font-size: 14px; margin: 2px 0; }  
.target-goal { font-family: 'Barlow Condensed', sans-serif; font-size: 26px; font-weight: 800; color: var(--red); }  
.target-goal .kg { font-size: 14px; color: var(--grey); font-weight: 400; }  
  
.ref-table { width:100%; border-collapse: collapse; margin-top: 8px; }  
.ref-table td { padding: 8px 10px; font-size: 13px; border-bottom: 1px solid var(--border); vertical-align: top; }  
.ref-table tr:last-child td { border-bottom: none; }  
.ref-table td:first-child { color: var(--red); font-weight: 600; white-space: nowrap; width: 70px; }  
.ref-table td:last-child { color: var(--grey-lt); }  
</style>  
</head>  
<body>  
  
<div class="header">  
  <div class="header-row">  
    <div class="brand">SBD Program</div>  
    <div class="bw-chip">83 KG · BULK</div>  
  </div>  
</div>  
  
<div class="stats-row">  
  <div class="stat-box"><div class="stat-lift">SQ</div><div class="stat-kg red-val">100<span class="unit">kg</span></div></div>  
  <div class="stat-box"><div class="stat-lift">BP</div><div class="stat-kg red-val">80<span class="unit">kg</span></div></div>  
  <div class="stat-box"><div class="stat-lift">DL</div><div class="stat-kg red-val">140<span class="unit">kg</span></div></div>  
  <div class="stat-box"><div class="stat-lift">TOT</div><div class="stat-kg grey-val">320<span class="unit">kg</span></div></div>  
</div>  
  
<div class="nav">  
  <button class="nav-btn active" onclick="goPage('program',this)">Program</button>  
  <button class="nav-btn" onclick="goPage('principles',this)">Principles</button>  
  <button class="nav-btn" onclick="goPage('nutrition',this)">Nutrition</button>  
  <button class="nav-btn" onclick="goPage('timer',this)">Timer</button>  
  <button class="nav-btn" onclick="goPage('progress',this)">Progress</button>  
</div>  
  
<!-- PROGRAM -->  
<div id="page-program" class="page active">  
  <div class="page-title">6-Day Split</div>  
  <div class="page-sub">Powerbuilding · SBD Focus</div>  
  
  <div class="week-grid">  
    <div class="wg-cell"><div class="wg-day">MON</div><div class="wg-dot dot-s"></div><div class="wg-tag">Lower</div></div>  
    <div class="wg-cell"><div class="wg-day">TUE</div><div class="wg-dot dot-s"></div><div class="wg-tag">Upper</div></div>  
    <div class="wg-cell"><div class="wg-day">WED</div><div class="wg-dot dot-h"></div><div class="wg-tag">Lower</div></div>  
    <div class="wg-cell"><div class="wg-day">THU</div><div class="wg-dot dot-h"></div><div class="wg-tag">Upper</div></div>  
    <div class="wg-cell"><div class="wg-day">FRI</div><div class="wg-dot dot-s"></div><div class="wg-tag">Full</div></div>  
    <div class="wg-cell"><div class="wg-day">SAT</div><div class="wg-dot dot-h"></div><div class="wg-tag">Arms</div></div>  
  </div>  
  <div class="legend">  
    <div class="legend-item"><div class="leg-dot" style="background:var(--red)"></div> Strength</div>  
    <div class="legend-item"><div class="leg-dot" style="background:#555"></div> Hypertrophy</div>  
  </div>  
  
  <!-- DAY 1 -->  
  <div class="day-card" onclick="toggleCard(this)">  
    <div class="day-header">  
      <div class="day-left">  
        <div class="day-num">1</div>  
        <div class="day-info">  
          <div class="day-name">Monday · Lower A</div>  
          <div class="day-focus">Squat strength + posterior chain</div>  
        </div>  
      </div>  
      <div class="day-right"><span class="day-badge badge-str">Strength</span><span class="chevron">▼</span></div>  
    </div>  
    <div class="day-body">  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Back Squat</div><div class="main-lift-tag">Main Lift</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">5 × 3 · RPE 8</span><span class="chip chip-rest">Rest 3–5 min</span><span class="chip chip-tempo">Tempo 3-1-X</span></div>  
        <div class="ex-note"><strong>3s descent, 1s pause at bottom, drive hard.</strong> Use 82–87kg. Brace hard before unrack. Slow negative builds tendon strength and bottom-end power. Add 2.5kg when all 5 sets feel RPE 7 or below.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Romanian Deadlift</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 8</span><span class="chip chip-rest">Rest 2–3 min</span><span class="chip chip-tempo">Tempo 3-1-1</span></div>  
        <div class="ex-note"><strong>3s hinge down, feel max hamstring stretch</strong>, slight knee bend. 70–90kg. Control the eccentric — rushing is leaving gains on the floor.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Leg Press</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 12–15</span><span class="chip chip-rest">Rest 2 min</span><span class="chip chip-tempo">Tempo 2-0-1</span></div>  
        <div class="ex-note">High foot placement for glute/hamstring bias. Full depth. Great quad volume without extra spinal load after heavy squats.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Leg Curl</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 12–15</span><span class="chip chip-rest">Rest 90 sec</span><span class="chip chip-tempo">Tempo 3-0-1</span></div>  
        <div class="ex-note"><strong>Slow 3s negative.</strong> Last set to failure. Balances quad dominance and protects knees long term.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Standing Calf Raises</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 15–20</span><span class="chip chip-rest">Rest 60 sec</span><span class="chip chip-tempo">Tempo 2-1-2</span></div>  
        <div class="ex-note">Pause at top and bottom. Calves only respond to slow, full-range work. Can superset with abs to save time.</div>  
      </div>  
    </div>  
  </div>  
  
  <!-- DAY 2 -->  
  <div class="day-card" onclick="toggleCard(this)">  
    <div class="day-header">  
      <div class="day-left">  
        <div class="day-num">2</div>  
        <div class="day-info">  
          <div class="day-name">Tuesday · Upper A</div>  
          <div class="day-focus">Bench strength + back volume</div>  
        </div>  
      </div>  
      <div class="day-right"><span class="day-badge badge-str">Strength</span><span class="chevron">▼</span></div>  
    </div>  
    <div class="day-body">  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Bench Press</div><div class="main-lift-tag">Main Lift</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">5 × 3 · RPE 8</span><span class="chip chip-rest">Rest 3–4 min</span><span class="chip chip-tempo">Tempo 3-1-X</span></div>  
        <div class="ex-note"><strong>3s down, 1s pause on chest, drive explosively.</strong> Use 67–72kg. Pausing builds the bottom-end — biggest weakness for most benchers. Leg drive, arch, stay tight.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Barbell Row (pronated)</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 6–8</span><span class="chip chip-rest">Rest 2.5 min</span><span class="chip chip-tempo">Tempo 2-1-2</span></div>  
        <div class="ex-note"><strong>Pull to lower rib, hold 1s, slow back down.</strong> 60–75kg. Critical for shoulder health and upper back thickness.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Incline DB Press</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 10–12</span><span class="chip chip-rest">Rest 2 min</span><span class="chip chip-tempo">Tempo 3-0-1</span></div>  
        <div class="ex-note">30–45° incline. <strong>3s negative.</strong> Upper chest and anterior delt volume. Adds size that carries directly to your bench.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Strict Overhead Press</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 8–10</span><span class="chip chip-rest">Rest 2 min</span><span class="chip chip-tempo">Tempo 2-0-X</span></div>  
        <div class="ex-note">No leg drive. Full lockout. Builds anterior delts and triceps — both key for bench lock-out strength.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Cable Lateral Raise</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 15–20</span><span class="chip chip-rest">Rest 60 sec</span><span class="chip chip-tempo">Tempo 2-1-2</span></div>  
        <div class="ex-note">Cable = constant tension. <strong>2s hold at top.</strong> Light weight, pure feel. Shoulder width and cap development.</div>  
      </div>  
    </div>  
  </div>  
  
  <!-- DAY 3 -->  
  <div class="day-card" onclick="toggleCard(this)">  
    <div class="day-header">  
      <div class="day-left">  
        <div class="day-num">3</div>  
        <div class="day-info">  
          <div class="day-name">Wednesday · Lower B</div>  
          <div class="day-focus">Deadlift strength + quad volume</div>  
        </div>  
      </div>  
      <div class="day-right"><span class="day-badge badge-hyp">Volume</span><span class="chevron">▼</span></div>  
    </div>  
    <div class="day-body">  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Deadlift (Conventional)</div><div class="main-lift-tag">Main Lift</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">5 × 3 · RPE 8</span><span class="chip chip-rest">Rest 4–5 min</span><span class="chip chip-tempo">Tempo 2-0-X</span></div>  
        <div class="ex-note"><strong>Brace, hinge down 2s with control, drive floor away.</strong> 117–127kg. Full reset each rep OR consistent touch-and-go — pick one. No hitching. Give it the most rest of any movement.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Deficit Deadlift</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 4–5</span><span class="chip chip-rest">Rest 3 min</span><span class="chip chip-tempo">Tempo 3-0-X</span></div>  
        <div class="ex-note">Stand on 5cm plate. <strong>~85% of regular DL weight.</strong> Attacks weakness off the floor. Full reset every rep.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Front Squat</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 6–8</span><span class="chip chip-rest">Rest 2 min</span><span class="chip chip-tempo">Tempo 3-1-X</span></div>  
        <div class="ex-note">Upper back, core, and quad depth. Brutal carry-over to squat. Light-moderate weight — depth and control over load.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Hip Thrust</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 10–12</span><span class="chip chip-rest">Rest 90 sec</span><span class="chip chip-tempo">Tempo 2-2-1</span></div>  
        <div class="ex-note"><strong>2s hold at lockout.</strong> Glutes = engine of squat and deadlift. Load heavy over time. Squeeze hard at top.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Cable Pull-Through</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 15</span><span class="chip chip-rest">Rest 60 sec</span></div>  
        <div class="ex-note">Lower back and glute finisher. Essential for DL longevity. Light, controlled, feel the glute at extension.</div>  
      </div>  
    </div>  
  </div>  
  
  <!-- DAY 4 -->  
  <div class="day-card" onclick="toggleCard(this)">  
    <div class="day-header">  
      <div class="day-left">  
        <div class="day-num">4</div>  
        <div class="day-info">  
          <div class="day-name">Thursday · Upper B</div>  
          <div class="day-focus">Back volume + bench hypertrophy</div>  
        </div>  
      </div>  
      <div class="day-right"><span class="day-badge badge-hyp">Volume</span><span class="chevron">▼</span></div>  
    </div>  
    <div class="day-body">  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Weighted Pull-Up</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 5–8</span><span class="chip chip-rest">Rest 2.5 min</span><span class="chip chip-tempo">Tempo 2-1-3</span></div>  
        <div class="ex-note"><strong>3s slow descent to full dead hang.</strong> Add weight when you hit 8 clean reps. Lats = biggest upper body muscle for size.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Close-Grip Bench</div><div class="main-lift-tag">Bench Variation</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 6–8 · RPE 8</span><span class="chip chip-rest">Rest 3 min</span><span class="chip chip-tempo">Tempo 3-1-X</span></div>  
        <div class="ex-note">Shoulder-width grip, same pause protocol. <strong>60–67kg.</strong> Builds tricep lock-out — direct carry-over to max bench.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Chest-Supported DB Row</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 10–12</span><span class="chip chip-rest">Rest 90 sec</span><span class="chip chip-tempo">Tempo 2-1-2</span></div>  
        <div class="ex-note">Chest on incline bench. <strong>1s hold at top.</strong> Zero cheating. Mid-back, rhomboids, rear delts.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Dips (weighted)</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 8–12</span><span class="chip chip-rest">Rest 2 min</span><span class="chip chip-tempo">Tempo 3-0-X</span></div>  
        <div class="ex-note">Lean forward for chest emphasis. <strong>3s negative.</strong> Go to failure on last set. Best chest + tricep mass builder.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Face Pulls + Rear Delt Fly</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 15–20 each</span><span class="chip chip-rest">Rest 60 sec</span></div>  
        <div class="ex-note">Superset. <strong>Non-negotiable for bench longevity.</strong> Prevents internal rotation dysfunction. Every single week.</div>  
      </div>  
    </div>  
  </div>  
  
  <!-- DAY 5 -->  
  <div class="day-card" onclick="toggleCard(this)">  
    <div class="day-header">  
      <div class="day-left">  
        <div class="day-num">5</div>  
        <div class="day-info">  
          <div class="day-name">Friday · Full Body</div>  
          <div class="day-focus">All 3 competition lifts · moderate intensity</div>  
        </div>  
      </div>  
      <div class="day-right"><span class="day-badge badge-str">Strength</span><span class="chevron">▼</span></div>  
    </div>  
    <div class="day-body">  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Squat</div><div class="main-lift-tag">Main Lift</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 5 · RPE 7</span><span class="chip chip-rest">Rest 3 min</span><span class="chip chip-tempo">Tempo 2-0-X</span></div>  
        <div class="ex-note">Third squat session — keep at RPE 7. <strong>~77–80kg.</strong> Focus on technique, depth, bar speed. Practice not a max day.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Bench Press</div><div class="main-lift-tag">Main Lift</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 5 · RPE 7</span><span class="chip chip-rest">Rest 3 min</span><span class="chip chip-tempo">Tempo 2-1-X</span></div>  
        <div class="ex-note">Third bench session. <strong>~62–65kg.</strong> 1s pause on chest. Groove the movement — accumulating reps at submaximal load builds the skill.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Deadlift (lighter)</div><div class="main-lift-tag">Main Lift</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 3 · RPE 7</span><span class="chip chip-rest">Rest 3–4 min</span><span class="chip chip-tempo">Tempo 2-0-X</span></div>  
        <div class="ex-note">Third pull of week. <strong>~105–115kg.</strong> Crisp and controlled. Reinforce position and tightness — not a heavy day.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Lat Pulldown</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 12</span><span class="chip chip-rest">Rest 90 sec</span><span class="chip chip-tempo">Tempo 2-1-3</span></div>  
        <div class="ex-note">Full stretch at top, 3s negative. Back volume to balance the three SBD sets. Finish without destroying recovery.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Core — Abs Circuit</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 rounds</span><span class="chip chip-rest">Rest 60 sec</span></div>  
        <div class="ex-note">Ab wheel rollout × 10 + Hanging leg raise × 12 + Plank 30–45s. Core strength is the foundation of all three lifts.</div>  
      </div>  
    </div>  
  </div>  
  
  <!-- DAY 6 -->  
  <div class="day-card" onclick="toggleCard(this)">  
    <div class="day-header">  
      <div class="day-left">  
        <div class="day-num">6</div>  
        <div class="day-info">  
          <div class="day-name">Saturday · Arms + Shoulders</div>  
          <div class="day-focus">Hypertrophy · low CNS fatigue</div>  
        </div>  
      </div>  
      <div class="day-right"><span class="day-badge badge-hyp">Volume</span><span class="chevron">▼</span></div>  
    </div>  
    <div class="day-body">  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">EZ-Bar Skull Crushers</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 10–12</span><span class="chip chip-rest">Rest 90 sec</span><span class="chip chip-tempo">Tempo 3-0-1</span></div>  
        <div class="ex-note"><strong>3s negative — long head tricep stretch.</strong> Biggest part of the arm. Lower slowly. Don't let elbows flare wide.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Barbell or DB Curl</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 10–12</span><span class="chip chip-rest">Rest 90 sec</span><span class="chip chip-tempo">Tempo 2-1-3</span></div>  
        <div class="ex-note"><strong>3s negative, full dead hang at bottom.</strong> No swinging. Supinate at top for full contraction.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Tricep Pushdown (cable)</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 15</span><span class="chip chip-rest">Rest 60 sec</span><span class="chip chip-tempo">Tempo 2-1-1</span></div>  
        <div class="ex-note">Full lockout, squeeze at bottom. Builds bench lockout and arm volume. Rope or straight bar.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Hammer Curls</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 12–15</span><span class="chip chip-rest">Rest 60 sec</span></div>  
        <div class="ex-note">Brachialis and brachioradialis. Adds thickness and forearm development. Neutral grip throughout.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">DB Lateral Raise</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">4 × 15–20</span><span class="chip chip-rest">Rest 60 sec</span><span class="chip chip-tempo">Tempo 2-1-2</span></div>  
        <div class="ex-note">Light weight. <strong>2s hold at top.</strong> Controlled — this is not a heavy movement.</div>  
      </div>  
      <div class="ex-block">  
        <div class="ex-header"><div class="ex-name">Rear Delt Machine</div></div>  
        <div class="ex-chips"><span class="chip chip-sets">3 × 20</span><span class="chip chip-rest">Rest 45 sec</span></div>  
        <div class="ex-note">End every week with rear delt work. High reps, light weight, feel the squeeze. Shoulder longevity staple.</div>  
      </div>  
    </div>  
  </div>  
  
  <div class="day-card">  
    <div class="day-header">  
      <div class="day-left">  
        <div class="day-num rest-num">7</div>  
        <div class="day-info">  
          <div class="day-name" style="color:var(--grey)">Sunday · Full Rest</div>  
          <div class="day-focus">Recover. Eat. Sleep.</div>  
        </div>  
      </div>  
      <div class="day-right"><span class="day-badge badge-rest">Rest</span></div>  
    </div>  
  </div>  
</div>  
  
<!-- PRINCIPLES -->  
<div id="page-principles" class="page">  
  <div class="page-title">Principles</div>  
  <div class="page-sub">Science behind the program</div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">🔽</div><div class="ic-title">Eccentric / Negatives</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <strong>Slow the lowering phase on every compound lift.</strong> The eccentric phase causes 2–3× more muscle damage and growth stimulus than the concentric.<br><br>  
      Standard rule: <strong>3 seconds down, pause, drive up.</strong> On isolation work, 2–3s negatives are enough.  
      <div class="highlight">3-1-X = 3s down · 1s pause · Explode up</div>  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">⏱️</div><div class="ic-title">Rest Periods</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <strong>Strength main lifts (SBD):</strong> 3–5 minutes. Full CNS recovery = heavier weights moved.<br><br>  
      <strong>Hypertrophy accessories:</strong> 90 sec – 2.5 min. Enough recovery but keeps metabolic stress elevated.<br><br>  
      <strong>Isolation / finishers:</strong> 45–90 seconds. Short rests increase pump and hormonal response.  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">🎯</div><div class="ic-title">RPE Scale</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <table class="ref-table">  
        <tr><td>RPE 6</td><td>Easy · 4+ reps left in tank</td></tr>  
        <tr><td>RPE 7</td><td>Moderate · 3 reps left</td></tr>  
        <tr><td>RPE 8</td><td><strong style="color:var(--red)">Target · 2 reps left</strong></td></tr>  
        <tr><td>RPE 9</td><td>Hard · 1 rep left</td></tr>  
        <tr><td>RPE 10</td><td>True max · nothing left</td></tr>  
      </table>  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">📈</div><div class="ic-title">Progressive Overload</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <strong>Never repeat the same session identically.</strong><br><br>  
      • Add <strong>2.5kg</strong> when all sets feel RPE 7 or below<br>  
      • Add <strong>1 rep</strong> per set before adding weight<br>  
      • Add <strong>1 extra set</strong> every 2–3 weeks<br>  
      • Slow the <strong>negative</strong> when weight feels easy<br><br>  
      <strong>Log every session.</strong> If you didn't write it down, it didn't happen.  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">💥</div><div class="ic-title">Powerbuilding Logic</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      Strength before hypertrophy every session. Heavy main lift sets fire the CNS and prime the muscle — you'll lift more on accessories afterwards. More weight = more mechanical tension = more hypertrophy. Don't reverse the order.  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">🔄</div><div class="ic-title">Deload — Every 4–5 Weeks</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      Drop volume by 40–50%, intensity to RPE 6. <strong>Do not skip deloads.</strong> CNS fatigue accumulates silently. Deload → come back in week 5 and hit new numbers. This is part of the program, not a break from it.  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">😴</div><div class="ic-title">Sleep — The Real Anabolic</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <strong>8–9 hours is part of the program.</strong> Growth hormone is released in deep sleep — this is when muscle is built. Gaining 0.8–1.0kg/week while sleeping 6 hours is nearly impossible. Treat sleep as training.  
    </div>  
  </div>  
</div>  
  
<!-- NUTRITION -->  
<div id="page-nutrition" class="page">  
  <div class="page-title">Nutrition</div>  
  <div class="page-sub">Targeting 0.8–1.0 kg/week</div>  
  
  <div class="alert">⚡ Your targets: 4300–4700 kcal · 240g protein · 560g carbs · 120g fats. Adjust based on weekly scale average.</div>  
  
  <div class="macro-grid">  
    <div class="macro-box"><div class="macro-num m-red">4300–4700</div><div class="macro-unit">kcal / day</div><div class="macro-label">Total Calories</div></div>  
    <div class="macro-box"><div class="macro-num m-white">240g</div><div class="macro-unit">g / day</div><div class="macro-label">Protein</div></div>  
    <div class="macro-box"><div class="macro-num m-grey">560g</div><div class="macro-unit">g / day</div><div class="macro-label">Carbohydrates</div></div>  
    <div class="macro-box"><div class="macro-num m-grey">120g</div><div class="macro-unit">g / day</div><div class="macro-label">Fats</div></div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">🥩</div><div class="ic-title">Protein — Non-Negotiable</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <strong>240g per day.</strong> Spread across 4–5 meals. Best sources: chicken, beef, eggs, Greek yogurt, cottage cheese, fish, whey. No protein target = no gains, regardless of how well you train.  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">🍚</div><div class="ic-title">Carb Timing</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <strong>Pre-workout (60–90 min before):</strong> 60–80g carbs — oats, rice, banana, bread<br><br>  
      <strong>Post-workout (within 30 min):</strong> 60–80g fast carbs + 40g protein — white rice + shake or chicken + potato<br><br>  
      <strong>Rest of day:</strong> Spread remaining carbs across other meals. Don't go low-carb — carbs fuel strength training and spare muscle protein.  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">📊</div><div class="ic-title">Tracking Your Gain Rate</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      Weigh yourself <strong>every morning after toilet, before eating or drinking.</strong> Take the weekly average — daily weight swings 1–3kg from water and food. Target: <strong>+0.8–1.0kg per week average.</strong><br><br>  
      Gaining less → add 200–300 kcal/day<br>  
      Gaining more than 1.2kg/week → cut 200 kcal/day  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">💊</div><div class="ic-title">Supplements Worth Taking</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <strong>Creatine monohydrate:</strong> 5g/day every day — most proven supplement. Adds 5–10% to strength within weeks.<br><br>  
      <strong>Caffeine:</strong> 100–200mg pre-workout. Improves output on heavy sets.<br><br>  
      <strong>Whey protein:</strong> If you struggle to hit daily protein from food alone.<br><br>  
      Everything else: food and sleep come first.  
    </div>  
  </div>  
</div>  
  
<!-- TIMER -->  
<div id="page-timer" class="page">  
  <div class="page-title">Rest Timer</div>  
  <div class="page-sub">Tap a preset · hit start</div>  
  
  <div class="timer-card">  
    <div class="timer-label">Rest Period</div>  
    <div class="timer-clock" id="timerClock">3:00</div>  
    <div class="timer-status" id="timerStatus">READY</div>  
    <div class="preset-row">  
      <button class="preset-btn" onclick="setTimer(60,this)">1:00<span class="sub">isolation</span></button>  
      <button class="preset-btn" onclick="setTimer(90,this)">1:30<span class="sub">accessory</span></button>  
      <button class="preset-btn" onclick="setTimer(120,this)">2:00<span class="sub">hypertrophy</span></button>  
      <button class="preset-btn sel" onclick="setTimer(180,this)">3:00<span class="sub">strength</span></button>  
      <button class="preset-btn" onclick="setTimer(300,this)">5:00<span class="sub">heavy SBD</span></button>  
    </div>  
    <div class="timer-btns">  
      <button class="tbtn tbtn-start" id="startBtn" onclick="toggleTimer()">Start</button>  
      <button class="tbtn tbtn-reset" onclick="resetTimer()">Reset</button>  
    </div>  
  </div>  
  
  <div class="info-card">  
    <div class="info-card-header" style="cursor:default">  
      <div class="ic-left"><div class="ic-icon">📋</div><div class="ic-title">Quick Reference</div></div>  
    </div>  
    <div class="ic-body" style="display:block; border-top: 1px solid var(--border);">  
      <table class="ref-table">  
        <tr><td>60 sec</td><td>Calves, curls, laterals, tricep pushdowns</td></tr>  
        <tr><td>90 sec</td><td>Accessories at 12–15 rep range</td></tr>  
        <tr><td>2 min</td><td>Accessories at 8–12 rep range</td></tr>  
        <tr><td>3 min</td><td>Bench, squat, row working sets</td></tr>  
        <tr><td>4–5 min</td><td>Heavy deadlift, squat PR attempts</td></tr>  
      </table>  
    </div>  
  </div>  
</div>  
  
<!-- PROGRESS -->  
<div id="page-progress" class="page">  
  <div class="page-title">Progress</div>  
  <div class="page-sub">12-week targets · current → goal</div>  
  
  <div class="target-grid">  
    <div class="target-box"><div class="target-lift">Squat</div><div class="target-now">Now: 100kg</div><div class="target-arrow">↓</div><div class="target-goal">120–125<span class="kg"> kg</span></div></div>  
    <div class="target-box"><div class="target-lift">Bench</div><div class="target-now">Now: 80kg</div><div class="target-arrow">↓</div><div class="target-goal">95–100<span class="kg"> kg</span></div></div>  
    <div class="target-box"><div class="target-lift">Deadlift</div><div class="target-now">Now: 140kg</div><div class="target-arrow">↓</div><div class="target-goal">165–175<span class="kg"> kg</span></div></div>  
    <div class="target-box"><div class="target-lift">Bodyweight</div><div class="target-now">Now: 83kg</div><div class="target-arrow">↓</div><div class="target-goal">92–95<span class="kg"> kg</span></div></div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">📅</div><div class="ic-title">12-Week Structure</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      <strong>Weeks 1–3:</strong> Accumulation — build volume, nail tempos, don't max out yet<br>  
      <strong>Week 4:</strong> Deload — drop volume 40–50%, intensity at RPE 6<br>  
      <strong>Weeks 5–7:</strong> Intensification — increase load, reduce reps on main lifts<br>  
      <strong>Week 8:</strong> Deload<br>  
      <strong>Weeks 9–11:</strong> Peak — push RPE, attempt near-maxes<br>  
      <strong>Week 12:</strong> Test — new 1RM attempts on all three lifts  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">⚠️</div><div class="ic-title">Red Flags — Stop & Reassess</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      • <strong>Joint pain</strong> (not muscle soreness) on any main lift<br>  
      • 3+ sessions in a row with <strong>zero strength progress</strong><br>  
      • Gaining more than <strong>1.5kg/week</strong> consistently<br>  
      • Sleep dropping below <strong>7 hours</strong> consistently<br>  
      • Entering sessions with <strong>heavy legs/fatigue</strong> — take an extra rest day  
    </div>  
  </div>  
  
  <div class="info-card" onclick="toggleCard(this)">  
    <div class="info-card-header"><div class="ic-left"><div class="ic-icon">✅</div><div class="ic-title">Signs It's Working</div></div><span class="chevron">▼</span></div>  
    <div class="ic-body">  
      • Weight on the bar goes up every 1–2 weeks<br>  
      • Clothes tighter in shoulders, chest, thighs<br>  
      • Scale moving +0.8–1.0kg/week average<br>  
      • Pumps improving, sessions feel productive<br>  
      • Energy high outside the gym, sleep quality good  
    </div>  
  </div>  
</div>  
  
<script>  
function goPage(id, btn) {  
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));  
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));  
  document.getElementById('page-' + id).classList.add('active');  
  btn.classList.add('active');  
  window.scrollTo(0, 0);  
}  
  
function toggleCard(card) {  
  const isOpen = card.classList.contains('open');  
  const parent = card.parentElement;  
  parent.querySelectorAll('.day-card.open, .info-card.open').forEach(c => {  
    if (c !== card) c.classList.remove('open');  
  });  
  card.classList.toggle('open', !isOpen);  
}  
  
let timerDuration = 180, timerRemaining = 180, timerRunning = false, timerInterval = null;  
  
function fmt(s) {  
  return Math.floor(s/60) + ':' + String(s%60).padStart(2,'0');  
}  
  
function setTimer(secs, btn) {  
  resetTimer();  
  timerDuration = secs; timerRemaining = secs;  
  document.getElementById('timerClock').textContent = fmt(secs);  
  document.querySelectorAll('.preset-btn').forEach(b => b.classList.remove('sel'));  
  if (btn) btn.classList.add('sel');  
}  
  
function toggleTimer() {  
  if (timerRunning) {  
    clearInterval(timerInterval); timerRunning = false;  
    document.getElementById('startBtn').textContent = 'Resume';  
    document.getElementById('timerStatus').textContent = 'PAUSED';  
  } else {  
    if (timerRemaining <= 0) { resetTimer(); return; }  
    timerRunning = true;  
    document.getElementById('startBtn').textContent = 'Pause';  
    document.getElementById('timerStatus').textContent = 'RUNNING';  
    document.getElementById('timerClock').classList.remove('done');  
    timerInterval = setInterval(() => {  
      timerRemaining--;  
      document.getElementById('timerClock').textContent = fmt(timerRemaining);  
      if (timerRemaining <= 0) {  
        clearInterval(timerInterval); timerRunning = false;  
        document.getElementById('startBtn').textContent = 'Start';  
        document.getElementById('timerStatus').textContent = '— NEXT SET —';  
        document.getElementById('timerClock').classList.add('done');  
        if (navigator.vibrate) navigator.vibrate([400,150,400]);  
      }  
    }, 1000);  
  }  
}  
  
function resetTimer() {  
  clearInterval(timerInterval); timerRunning = false; timerRemaining = timerDuration;  
  document.getElementById('timerClock').textContent = fmt(timerDuration);  
  document.getElementById('timerClock').classList.remove('done');  
  document.getElementById('startBtn').textContent = 'Start';  
  document.getElementById('timerStatus').textContent = 'READY';  
}  
</script>  
</body>  
</html>  
  
