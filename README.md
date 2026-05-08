# MF-Dashboard
Mutual Funds analysis
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MF Analysis Dashboard — ICICI</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#f0f2f7;color:#1a1a2e;min-height:100vh;padding:0}

/* ── Top header bar ── */
.header-bar{background:#002D62;padding:10px 24px;display:flex;align-items:center;gap:14px;box-shadow:0 2px 8px rgba(0,45,98,0.3)}
.header-bar .logo-block{display:flex;align-items:center;gap:10px}
.logo-icon{width:36px;height:36px;background:#F47920;border-radius:6px;display:flex;align-items:center;justify-content:center;font-weight:800;font-size:14px;color:#fff;letter-spacing:-0.5px;flex-shrink:0}
.header-bar .brand{color:#fff;font-size:15px;font-weight:700;letter-spacing:0.01em}
.header-bar .brand-sub{color:#99b4d8;font-size:11px;margin-top:1px}
.header-divider{width:1px;height:30px;background:#1e4a85;margin:0 6px}
.header-title{color:#fff;font-size:18px;font-weight:600}
.header-sub{color:#99b4d8;font-size:12px;margin-top:1px}

.dash{max-width:1200px;margin:0 auto;padding:1.5rem}

/* ── Topbar filters ── */
.topbar{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:1.5rem}
.filters{display:flex;gap:8px;flex-wrap:wrap;margin-left:auto}
.filters select{font-size:12px;padding:6px 12px;border-radius:6px;border:1px solid #c2cfe0;background:#fff;color:#002D62;cursor:pointer;outline:none;font-weight:500}
.filters select:hover{border-color:#F47920}
.filters select:focus{border-color:#F47920;box-shadow:0 0 0 2px rgba(244,121,32,0.15)}

/* ── KPI cards ── */
.kpis{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:1.5rem}
.kpi{background:#fff;border-radius:10px;padding:16px 18px;border-top:3px solid #F47920;box-shadow:0 1px 6px rgba(0,45,98,0.08)}
.kpi .lbl{font-size:11px;color:#6b7a9a;margin-bottom:6px;font-weight:500;text-transform:uppercase;letter-spacing:0.04em}
.kpi .val{font-size:26px;font-weight:700;color:#002D62}
.kpi .sub2{font-size:11px;color:#8a96b0;margin-top:3px}

/* ── Cards ── */
.section{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1rem}
.section.wide{grid-template-columns:1fr}
.card{background:#fff;border:1px solid #dbe4f0;border-radius:10px;padding:1rem 1.25rem;box-shadow:0 1px 4px rgba(0,45,98,0.06)}
.card h3{font-size:11px;font-weight:700;color:#002D62;margin-bottom:1rem;text-transform:uppercase;letter-spacing:0.06em;border-bottom:1.5px solid #f0f4fb;padding-bottom:8px}

/* ── Legend ── */
.legend{display:flex;flex-wrap:wrap;gap:12px;margin-bottom:8px;font-size:11px;color:#6b7a9a}
.leg-dot{width:9px;height:9px;border-radius:2px;display:inline-block;margin-right:4px;vertical-align:middle}

/* ── Table ── */
table.ft{width:100%;border-collapse:collapse;font-size:12px}
table.ft th{text-align:left;padding:8px 8px;font-weight:700;color:#002D62;border-bottom:2px solid #dbe4f0;font-size:11px;white-space:nowrap;background:#f5f8fd;text-transform:uppercase;letter-spacing:0.04em}
table.ft td{padding:7px 8px;border-bottom:0.5px solid #edf1f9;color:#1a1a2e}
table.ft tr:last-child td{border-bottom:none}
table.ft tr:hover td{background:#fdf4ec}

/* ── Score bar ── */
.score-bar{display:flex;align-items:center;gap:6px}
.bar-track{flex:1;height:5px;background:#e5eaf4;border-radius:4px;overflow:hidden;min-width:60px}
.bar-fill{height:100%;border-radius:4px}

/* ── Tabs ── */
.tab-row{display:flex;gap:6px;margin-bottom:1rem;flex-wrap:wrap}
.tab{font-size:12px;padding:5px 14px;border-radius:20px;border:1px solid #c2cfe0;cursor:pointer;color:#6b7a9a;background:transparent;font-weight:500;transition:all 0.15s}
.tab:hover{background:#fff5ec;border-color:#F47920;color:#F47920}
.tab.active{background:#F47920;color:#fff;font-weight:700;border-color:#F47920}

/* ── Fund type badges ── */
.badge-passive{font-size:10px;padding:2px 7px;border-radius:20px;background:#e8f0fd;color:#002D62;font-weight:600}
.badge-active{font-size:10px;padding:2px 7px;border-radius:20px;background:#fff3e8;color:#c45d00;font-weight:600}

@media(max-width:700px){.kpis{grid-template-columns:1fr 1fr}.section{grid-template-columns:1fr}}
</style>
</head>
<body>

<!-- ICICI-style header -->
<div class="header-bar">
  <div class="logo-block">
    <div class="logo-icon">IC</div>
    <div>
      <div class="brand">Analytical Dashboard</div>
      <div class="brand-sub"></div>
    </div>
  </div>
  <div class="header-divider"></div>
  <div>
    <div class="header-title">Comparison of Active v/s Passive Funds </div>
    <div class="header-sub"></div>
  </div>
</div>

<div class="dash">
<div class="topbar">
  <div class="filters" style="margin-left:auto">
    <select id="assetFilter" onchange="render()">
      <option value="All">All asset classes</option>
      <option value="Equity">Equity</option>
      <option value="Debt">Debt</option>
      <option value="Hybrid">Hybrid</option>
      <option value="Passive">Passive</option>
    </select>
    <select id="sortFilter" onchange="render()">
      <option value="composite">Sort: composite score</option>
      <option value="returns">Sort: 5yr returns</option>
      <option value="sharpe">Sort: Sharpe ratio</option>
      <option value="aum">Sort: AUM</option>
    </select>
  </div>
</div>

<div class="kpis" id="kpis"></div>

<div class="section">
  <div class="card">
    <h3>Score breakdown by asset class</h3>
    <div style="position:relative;height:220px"><canvas id="radarChart" role="img" aria-label="Radar chart of average scores by dimension per asset class"></canvas></div>
  </div>
  <div class="card">
    <h3>Composite score distribution</h3>
    <div class="legend" id="distLegend"></div>
    <div style="position:relative;height:200px"><canvas id="distChart" role="img" aria-label="Score distribution histogram"></canvas></div>
  </div>
</div>

<div class="section">
  <div class="card">
    <h3>Risk vs return (5yr) — bubble = AUM</h3>
    <div style="position:relative;height:220px"><canvas id="bubbleChart" role="img" aria-label="Bubble chart of max drawdown vs 5yr return"></canvas></div>
  </div>
  <div class="card">
    <h3>Anchor A vs B — composite score delta</h3>
    <div style="position:relative;height:220px"><canvas id="deltaChart" role="img" aria-label="Bar chart of composite score delta per stratum"></canvas></div>
  </div>
</div>

<div class="card section wide" style="margin-bottom:1rem">
  <h3>Fund scorecard <span id="tableCount" style="font-weight:400;color:#8a96b0;text-transform:none;letter-spacing:0"></span></h3>
  <div class="tab-row">
    <div class="tab active" onclick="setTab('all',this)">All</div>
    <div class="tab" onclick="setTab('Equity',this)">Equity</div>
    <div class="tab" onclick="setTab('Debt',this)">Debt</div>
    <div class="tab" onclick="setTab('Hybrid',this)">Hybrid</div>
    <div class="tab" onclick="setTab('Passive',this)">Passive</div>
  </div>
  <div style="overflow-x:auto">
    <table class="ft" id="scoreTable">
      <thead><tr>
        <th>Fund name</th><th>AMC</th><th>Type</th><th>Composite</th><th>Perf</th><th>Risk</th><th>Ops</th><th>5yr ret %</th><th>Sharpe</th><th>Max DD %</th><th>AUM (Cr)</th><th>TER %</th>
      </tr></thead>
      <tbody id="tableBody"></tbody>
    </table>
  </div>
</div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
const raw = [
  {id:"E1_A",stratum:"E1",assetClass:"Equity",subType:"Large Cap",name:"SBI Large Cap Fund",amc:"SBI MF",type:"Active",composite:6.12,perf:5.67,risk:4.66,cost:10,ops:6.39,ret5:15.6,sharpe:0.72,dd:-28.4,aum:42800,ter:0.77},
  {id:"E1_B",stratum:"E1",assetClass:"Equity",subType:"Large Cap",name:"Canara Rob Large Cap",amc:"Canara Robeco",type:"Active",composite:8.19,perf:7.68,risk:8.60,cost:10,ops:6.94,ret5:17.9,sharpe:0.89,dd:-24.1,aum:10200,ter:0.44},
  {id:"E2_A",stratum:"E2",assetClass:"Equity",subType:"Large & Mid Cap",name:"Mirae Asset Large & Mid",amc:"Mirae Asset",type:"Active",composite:5.91,perf:5.97,risk:4.23,cost:10,ops:5.02,ret5:19.2,sharpe:0.81,dd:-31.2,aum:32100,ter:0.61},
  {id:"E2_B",stratum:"E2",assetClass:"Equity",subType:"Large & Mid Cap",name:"Kotak Equity Opp",amc:"Kotak MF",type:"Active",composite:6.35,perf:5.60,risk:4.79,cost:10,ops:7.80,ret5:18.1,sharpe:0.79,dd:-29.8,aum:19800,ter:0.50},
  {id:"E3_A",stratum:"E3",assetClass:"Equity",subType:"Flexi Cap",name:"Parag Parikh Flexi Cap",amc:"PPFAS MF",type:"Active",composite:8.47,perf:7.89,risk:8.12,cost:9.23,ops:8.65,ret5:21.4,sharpe:0.94,dd:-22.8,aum:61200,ter:0.58},
  {id:"E3_B",stratum:"E3",assetClass:"Equity",subType:"Flexi Cap",name:"HDFC Flexi Cap",amc:"HDFC MF",type:"Active",composite:7.84,perf:7.12,risk:7.34,cost:9.23,ops:8.65,ret5:20.8,sharpe:0.87,dd:-25.4,aum:48700,ter:0.77},
  {id:"E4_A",stratum:"E4",assetClass:"Equity",subType:"Mid Cap",name:"Nippon India Mid Cap",amc:"Nippon India",type:"Active",composite:6.78,perf:7.24,risk:5.81,cost:7.69,ops:6.33,ret5:24.6,sharpe:0.83,dd:-38.2,aum:28400,ter:0.70},
  {id:"E4_B",stratum:"E4",assetClass:"Equity",subType:"Mid Cap",name:"Kotak Emerging Equity",amc:"Kotak MF",type:"Active",composite:7.23,perf:7.56,risk:6.12,cost:7.69,ops:7.54,ret5:25.1,sharpe:0.86,dd:-36.4,aum:41300,ter:0.47},
  {id:"E5_A",stratum:"E5",assetClass:"Equity",subType:"Small Cap",name:"Quant Small Cap",amc:"Quant MF",type:"Active",composite:5.44,perf:8.34,risk:3.22,cost:6.15,ops:4.08,ret5:29.4,sharpe:0.78,dd:-52.6,aum:20100,ter:0.62},
  {id:"E5_B",stratum:"E5",assetClass:"Equity",subType:"Small Cap",name:"Nippon India Small Cap",amc:"Nippon India",type:"Active",composite:7.02,perf:7.91,risk:5.67,cost:6.15,ops:7.35,ret5:27.8,sharpe:0.81,dd:-48.2,aum:51800,ter:0.70},
  {id:"D1_A",stratum:"D1",assetClass:"Debt",subType:"Liquid",name:"HDFC Liquid Fund",amc:"HDFC MF",type:"Active",composite:8.34,perf:7.92,risk:9.21,cost:8.46,ops:7.78,ret5:6.02,sharpe:2.14,dd:-0.4,aum:64200,ter:0.20},
  {id:"D1_B",stratum:"D1",assetClass:"Debt",subType:"Liquid",name:"ICICI Pru Liquid Fund",amc:"ICICI Pru",type:"Active",composite:8.56,perf:8.12,risk:9.34,cost:8.46,ops:8.31,ret5:6.08,sharpe:2.18,dd:-0.3,aum:58400,ter:0.20},
  {id:"D2_A",stratum:"D2",assetClass:"Debt",subType:"Short Duration",name:"HDFC Short Duration",amc:"HDFC MF",type:"Active",composite:7.68,perf:7.34,risk:7.89,cost:7.69,ops:7.80,ret5:7.14,sharpe:1.72,dd:-3.2,aum:22100,ter:0.36},
  {id:"D2_B",stratum:"D2",assetClass:"Debt",subType:"Short Duration",name:"Axis Short Duration",amc:"Axis MF",type:"Active",composite:7.12,perf:6.89,risk:7.34,cost:7.69,ops:6.56,ret5:6.98,sharpe:1.68,dd:-3.8,aum:8700,ter:0.40},
  {id:"D3_A",stratum:"D3",assetClass:"Debt",subType:"Gilt",name:"SBI Magnum Gilt Fund",amc:"SBI MF",type:"Active",composite:6.89,perf:6.78,risk:5.34,cost:9.23,ops:5.36,ret5:8.34,sharpe:1.34,dd:-12.4,aum:9800,ter:0.46},
  {id:"D3_B",stratum:"D3",assetClass:"Debt",subType:"Gilt",name:"ICICI Pru Gilt Fund",amc:"ICICI Pru",type:"Active",composite:7.34,perf:7.12,risk:5.89,cost:9.23,ops:6.12,ret5:8.62,sharpe:1.42,dd:-11.8,aum:4600,ter:0.46},
  {id:"H1_A",stratum:"H1",assetClass:"Hybrid",subType:"Aggressive Hybrid",name:"ICICI Pru Equity & Debt",amc:"ICICI Pru",type:"Active",composite:8.12,perf:7.68,risk:7.89,cost:8.46,ops:8.34,ret5:16.8,sharpe:0.94,dd:-26.4,aum:32400,ter:0.99},
  {id:"H1_B",stratum:"H1",assetClass:"Hybrid",subType:"Aggressive Hybrid",name:"Kotak Equity Hybrid",amc:"Kotak MF",type:"Active",composite:7.45,perf:6.89,risk:7.12,cost:8.46,ops:7.33,ret5:15.9,sharpe:0.88,dd:-28.1,aum:8900,ter:1.56},
  {id:"H2_A",stratum:"H2",assetClass:"Hybrid",subType:"Balanced Advantage",name:"HDFC Balanced Advantage",amc:"HDFC MF",type:"Active",composite:7.89,perf:7.34,risk:8.12,cost:7.69,ops:8.10,ret5:14.6,sharpe:0.96,dd:-19.8,aum:86200,ter:0.77},
  {id:"H2_B",stratum:"H2",assetClass:"Hybrid",subType:"Balanced Advantage",name:"ICICI Pru Balanced Adv",amc:"ICICI Pru",type:"Active",composite:8.23,perf:7.78,risk:8.67,cost:7.69,ops:8.77,ret5:14.2,sharpe:1.02,dd:-17.4,aum:54700,ter:0.77},
  {id:"P1_A",stratum:"P1",assetClass:"Passive",subType:"Large Cap ETF",name:"Nippon India ETF Nifty 50",amc:"Nippon India",type:"Passive",composite:7.07,perf:6.24,risk:4.82,cost:9.92,ops:6.36,ret5:14.8,sharpe:0.74,dd:-28.4,aum:26400,ter:0.04},
  {id:"P1_B",stratum:"P1",assetClass:"Passive",subType:"Large Cap ETF",name:"HDFC Nifty 50 ETF",amc:"HDFC MF",type:"Passive",composite:7.26,perf:6.89,risk:5.13,cost:9.69,ops:6.35,ret5:14.6,sharpe:0.76,dd:-27.8,aum:19700,ter:0.05},
  {id:"P2_A",stratum:"P2",assetClass:"Passive",subType:"Broad Market ETF",name:"Motilal Nifty 500 ETF",amc:"Motilal Oswal",type:"Passive",composite:7.04,perf:6.84,risk:4.42,cost:4.54,ops:5.32,ret5:16.2,sharpe:0.72,dd:-32.4,aum:4200,ter:0.19},
  {id:"P3_A",stratum:"P3",assetClass:"Passive",subType:"Mid Cap ETF",name:"Nippon ETF Nifty Midcap 150",amc:"Nippon India",type:"Passive",composite:6.52,perf:6.28,risk:4.58,cost:8.62,ops:6.91,ret5:22.4,sharpe:0.78,dd:-42.2,aum:3800,ter:0.19},
  {id:"P3_B",stratum:"P3",assetClass:"Passive",subType:"Mid Cap ETF",name:"Motilal Midcap 100 ETF",amc:"Motilal Oswal",type:"Passive",composite:7.14,perf:6.58,risk:4.79,cost:8.62,ops:6.91,ret5:22.8,sharpe:0.80,dd:-40.8,aum:2700,ter:0.16},
  {id:"P4_A",stratum:"P4",assetClass:"Passive",subType:"Gilt Bond ETF",name:"Nippon ETF Gilt 2028",amc:"Nippon India",type:"Passive",composite:6.68,perf:7.08,risk:4.68,cost:9.69,ops:5.36,ret5:7.82,sharpe:1.42,dd:-10.2,aum:2100,ter:0.13},
  {id:"P4_B",stratum:"P4",assetClass:"Passive",subType:"Gilt Bond ETF",name:"BHARAT Bond ETF Apr 2030",amc:"Edelweiss MF",type:"Passive",composite:8.08,perf:7.78,risk:5.18,cost:9.69,ops:5.36,ret5:8.12,sharpe:1.56,dd:-9.4,aum:18600,ter:0.05},
  {id:"P5_A",stratum:"P5",assetClass:"Passive",subType:"Small Cap ETF",name:"Nippon ETF Nifty Smallcap 250",amc:"Nippon India",type:"Passive",composite:5.55,perf:7.64,risk:5.12,cost:5.48,ops:4.28,ret5:26.4,sharpe:0.76,dd:-50.2,aum:1400,ter:0.30},
  {id:"P5_B",stratum:"P5",assetClass:"Passive",subType:"Small Cap ETF",name:"HDFC Nifty Smallcap 250 ETF",amc:"HDFC MF",type:"Passive",composite:6.06,perf:8.09,risk:5.62,cost:5.48,ops:4.28,ret5:26.8,sharpe:0.78,dd:-48.6,aum:890,ter:0.28},
  {id:"P6_A",stratum:"P6",assetClass:"Passive",subType:"International ETF",name:"Mirae Asset NYSE FANG+ ETF",amc:"Mirae Asset",type:"Passive",composite:2.86,perf:8.18,risk:1.56,cost:0.62,ops:6.34,ret5:18.4,sharpe:0.64,dd:-36.4,aum:1900,ter:0.69},
  {id:"P6_B",stratum:"P6",assetClass:"Passive",subType:"International ETF",name:"Motilal Nasdaq 100 ETF",amc:"Motilal Oswal",type:"Passive",composite:3.31,perf:8.73,risk:1.84,cost:0.62,ops:6.34,ret5:20.2,sharpe:0.68,dd:-34.8,aum:4100,ter:0.58}
];

let tabFilter='all';
let charts={};

function getFiltered(){
  const asset=document.getElementById('assetFilter').value;
  let d=asset==='All'?[...raw]:raw.filter(f=>f.assetClass===asset);
  if(tabFilter!=='all')d=d.filter(f=>f.assetClass===tabFilter);
  const sort=document.getElementById('sortFilter').value;
  d.sort((a,b)=>sort==='returns'?b.ret5-a.ret5:sort==='sharpe'?b.sharpe-a.sharpe:sort==='aum'?b.aum-a.aum:b.composite-a.composite);
  return d;
}

// ICICI palette for score colors: orange accent, navy, amber, red
function scoreColor(v){if(v>=8)return'#005B2E';if(v>=6.5)return'#002D62';if(v>=5)return'#C45D00';return'#B82020';}
function barColor(v){if(v>=8)return'#1D8348';if(v>=6.5)return'#F47920';if(v>=5)return'#E8A020';return'#E24B4A';}

// ICICI chart palette
const clrMap={Equity:'#F47920',Debt:'#002D62',Hybrid:'#1A9E75',Passive:'#8B5CF6'};

function setTab(t,el){
  tabFilter=t;
  document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));
  el.classList.add('active');
  renderTable(getFiltered());
}

function renderKPIs(data){
  const avg=arr=>arr.reduce((a,b)=>a+b,0)/arr.length;
  const avgComp=avg(data.map(f=>f.composite));
  const top=data.filter(f=>f.composite>=8).length;
  const avgRet=avg(data.map(f=>f.ret5));
  document.getElementById('kpis').innerHTML=`
    <div class="kpi"><div class="lbl">Funds analysed</div><div class="val" style="color:#002D62">${data.length}</div><div class="sub2">across ${[...new Set(data.map(f=>f.assetClass))].length} asset classes</div></div>
    <div class="kpi"><div class="lbl">Avg composite score</div><div class="val" style="color:${scoreColor(avgComp)}">${avgComp.toFixed(2)}</div><div class="sub2">out of 10</div></div>
    <div class="kpi"><div class="lbl">Top-rated (score ≥ 8)</div><div class="val" style="color:#F47920">${top}</div><div class="sub2">${(top/data.length*100).toFixed(0)}% of universe</div></div>
    <div class="kpi"><div class="lbl">Avg 5yr return</div><div class="val" style="color:#002D62">${avgRet.toFixed(1)}%</div><div class="sub2">median rolling returns</div></div>`;
}

function renderTable(data){
  document.getElementById('tableCount').textContent='— '+data.length+' funds';
  const rows=data.map(f=>`<tr>
    <td style="max-width:180px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-weight:500">${f.name}</td>
    <td style="color:#6b7a9a;font-size:11px;white-space:nowrap">${f.amc}</td>
    <td><span class="${f.type==='Passive'?'badge-passive':'badge-active'}">${f.type}</span></td>
    <td><div class="score-bar"><div class="bar-track"><div class="bar-fill" style="width:${f.composite*10}%;background:${barColor(f.composite)}"></div></div><span style="font-size:12px;font-weight:700;color:${scoreColor(f.composite)};min-width:30px">${f.composite.toFixed(1)}</span></div></td>
    <td style="font-size:12px">${f.perf.toFixed(1)}</td>
    <td style="font-size:12px">${f.risk.toFixed(1)}</td>
    <td style="font-size:12px">${f.ops.toFixed(1)}</td>
    <td style="font-weight:700;color:#002D62">${f.ret5.toFixed(1)}</td>
    <td>${f.sharpe.toFixed(2)}</td>
    <td style="color:#B82020">${f.dd.toFixed(1)}</td>
    <td style="font-size:11px;color:#6b7a9a;white-space:nowrap">${f.aum.toLocaleString('en-IN')}</td>
    <td style="font-size:11px">${f.ter.toFixed(2)}</td>
  </tr>`).join('');
  document.getElementById('tableBody').innerHTML=rows;
}

function renderCharts(data){
  const classes=['Equity','Debt','Hybrid','Passive'];

  if(charts.radar){charts.radar.destroy();}
  charts.radar=new Chart(document.getElementById('radarChart'),{type:'radar',data:{
    labels:['Composite','Perf','Risk','Cost','Ops'],
    datasets:classes.map(c=>({
      label:c,
      data:['composite','perf','risk','cost','ops'].map(k=>{const d=data.filter(f=>f.assetClass===c);return d.length?+(d.reduce((a,b)=>a+b[k],0)/d.length).toFixed(2):0}),
      borderColor:clrMap[c],backgroundColor:clrMap[c]+'22',borderWidth:1.5,pointRadius:2
    })).filter(d=>d.data[0]>0)
  },options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{font:{size:10},boxWidth:10,color:'#002D62'}}},scales:{r:{min:0,max:10,ticks:{stepSize:2,font:{size:9}},pointLabels:{font:{size:10},color:'#002D62'}}}}});

  if(charts.dist){charts.dist.destroy();}
  const distByClass=classes.map(c=>{
    const b=[0,0,0,0,0];
    data.filter(f=>f.assetClass===c).forEach(f=>{const i=Math.min(4,Math.floor(f.composite/2));b[i]++;});
    return{label:c,data:b,backgroundColor:clrMap[c]+'CC',borderWidth:0};
  });
  document.getElementById('distLegend').innerHTML=classes.map(c=>`<span><span class="leg-dot" style="background:${clrMap[c]}"></span>${c}</span>`).join('');
  charts.dist=new Chart(document.getElementById('distChart'),{type:'bar',data:{labels:['0–2','2–4','4–6','6–8','8–10'],datasets:distByClass},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{stacked:true,ticks:{font:{size:10}}},y:{stacked:true,ticks:{font:{size:10}},title:{display:true,text:'# funds',font:{size:10}}}}}});

  if(charts.bubble){charts.bubble.destroy();}
  charts.bubble=new Chart(document.getElementById('bubbleChart'),{type:'bubble',data:{datasets:classes.map(c=>({
    label:c,
    data:data.filter(f=>f.assetClass===c).map(f=>({x:f.dd,y:f.ret5,r:Math.sqrt(f.aum/100)*0.7+2,label:f.name})),
    backgroundColor:clrMap[c]+'99',borderColor:clrMap[c],borderWidth:1
  }))},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{font:{size:10},boxWidth:10}},tooltip:{callbacks:{label:p=>`${p.raw.label}: DD ${p.raw.x.toFixed(1)}% | 5yr ${p.raw.y.toFixed(1)}%`}}},scales:{x:{title:{display:true,text:'Max Drawdown %',font:{size:10}},ticks:{font:{size:9}}},y:{title:{display:true,text:'5yr Return %',font:{size:10}},ticks:{font:{size:9}}}}}});

  if(charts.delta){charts.delta.destroy();}
  const strata=[...new Set(data.map(f=>f.stratum))].sort();
  const strataF=strata.filter(s=>{const a=data.find(f=>f.stratum===s&&f.id.endsWith('_A'));const b=data.find(f=>f.stratum===s&&f.id.endsWith('_B'));return a&&b;});
  const deltas=strataF.map(s=>{
    const a=data.find(f=>f.stratum===s&&f.id.endsWith('_A'));
    const b=data.find(f=>f.stratum===s&&f.id.endsWith('_B'));
    return+(a.composite-b.composite).toFixed(2);
  });
  charts.delta=new Chart(document.getElementById('deltaChart'),{type:'bar',data:{labels:strataF,datasets:[{label:'A minus B delta',data:deltas,backgroundColor:deltas.map(v=>v>=0?'#F4792099':'#B8202099'),borderColor:deltas.map(v=>v>=0?'#C45D00':'#8B0000'),borderWidth:1}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{font:{size:9}}},y:{title:{display:true,text:'Score delta (A−B)',font:{size:10}},ticks:{font:{size:9}}}}}});
}

function render(){
  const data=getFiltered();
  renderKPIs(data);
  renderCharts(data);
  renderTable(data);
}

render();
</script>
</body>
</html>
