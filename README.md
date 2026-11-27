[index.html](https://github.com/user-attachments/files/35531849/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Broker Dashboard</title>
<style>
/* Layout: encabezado, 3 totales, ranking + formulario a la izquierda, columna lateral de 250px. Tema claro fijo. */
:root{
  color-scheme:light;
  --bg:#f0f4f8; --card:#ffffff; --soft:#f7f9fc; --line:#e8edf5; --field:#d0d8ea;
  --navy:#1a3a8c; --navy-d:#142d6e; --ink:#2a3a5a; --muted:#66769a; --on-navy:#a9c0ee;
  --gold:#f0c020; --gold-ink:#a97a00; --gold-soft:#fffbe6;
  --ok:#2e7d32; --ok-bg:#e8f5e9; --ok-line:#a5d6a7;
  --warn:#b45f06; --warn-bg:#fff8e1; --bad:#c62828; --bad-bg:#ffebee;
  --font:Arial,Helvetica,sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:var(--font);background:var(--bg);color:var(--ink);overflow-x:hidden}
.bills{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:0}
.bill{position:absolute;top:-80px;aspect-ratio:2.3;border:2px solid var(--ok);border-radius:4px;background:var(--ok-bg);color:var(--ok);display:grid;place-items:center;font-weight:700;opacity:0;animation:fall linear infinite}
.bill::before{content:"";position:absolute;inset:4px;border:1px dashed var(--ok);border-radius:2px}
@keyframes fall{0%{transform:translateY(0) rotate(0);opacity:0}10%,90%{opacity:.16}100%{transform:translateY(115vh) rotate(360deg) scale(.8);opacity:0}}
@media (prefers-reduced-motion:reduce){.bills{display:none}}
.wrap{position:relative;z-index:1;max-width:1200px;margin:0 auto;padding-block:16px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));display:flex;flex-direction:column;gap:14px}
.card{background:var(--card);border-radius:12px;box-shadow:0 2px 8px rgba(30,90,200,.08);min-width:0}
header{display:flex;flex-wrap:wrap;align-items:center;gap:16px 20px;padding:16px 24px;border-radius:16px;border-bottom:4px solid var(--gold)}
.logo{width:84px;height:84px;flex:none;border-radius:50%;background:var(--navy);color:var(--gold);display:grid;place-items:center;font-size:28px;font-weight:700;overflow:hidden}
.logo img{width:100%;height:100%;object-fit:contain;background:var(--card)}
.brand{flex:1;min-width:180px;overflow-wrap:anywhere}
h1{font-size:22px;color:var(--navy)}
.brand p{font-size:11px;color:var(--muted);letter-spacing:2px;margin-top:3px;text-transform:uppercase}
.linkbtn{background:none;border:0;padding:0;margin-top:8px;font:12px var(--font);color:var(--navy);text-decoration:underline;cursor:pointer}
.hdr-right{display:flex;flex-direction:column;align-items:flex-end;gap:6px;margin-left:auto;text-align:right}
.eyebrow{font-size:10px;color:var(--muted);display:block;text-transform:uppercase;letter-spacing:.8px}
.hdr-right strong{font-size:26px;color:var(--navy)}
.status{font-size:11px;padding:3px 10px;border-radius:10px;background:var(--ok-bg);color:var(--ok);border:1px solid var(--ok-line)}
.status.busy{background:var(--warn-bg);color:var(--warn);border-color:var(--gold)}
.status.err{background:var(--bad-bg);color:var(--bad);border-color:var(--bad)}
.banner{display:flex;flex-wrap:wrap;gap:8px 14px;align-items:center;justify-content:space-between;padding:10px 16px;border-radius:10px;background:var(--warn-bg);border:1px solid var(--gold);font-size:13px}
.stats{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.stat{padding:14px 18px;border-top:3px solid var(--gold)}
.stat .val{display:block;margin-top:5px;font-size:22px;font-weight:700;color:var(--navy);overflow-wrap:anywhere}
.stat .val.gold{color:var(--gold-ink)}
.main{display:grid;grid-template-columns:minmax(0,1fr) 250px;gap:14px;align-items:start}
.col{display:flex;flex-direction:column;gap:12px;min-width:0}
.panel{overflow:hidden}
.panel h2{background:var(--navy);color:var(--gold);padding:10px 16px;font-size:12px;letter-spacing:.6px;text-transform:uppercase}
.scroll{overflow-x:auto}
table{width:100%;min-width:480px;border-collapse:collapse;table-layout:fixed;font-variant-numeric:tabular-nums}
th{font-size:10px;color:var(--muted);padding:9px 10px;background:var(--soft);text-align:left;border-bottom:1px solid var(--line);letter-spacing:.6px;text-transform:uppercase}
td{font-size:12px;padding:10px;border-bottom:1px solid var(--line);overflow-wrap:anywhere}
th:nth-child(n+3),td:nth-child(n+3){text-align:right}
tbody tr[data-id]{cursor:pointer}
tbody tr[data-id]:hover{background:#f0f4ff}
tbody tr.top{background:var(--gold-soft);box-shadow:inset 3px 0 0 var(--gold)}
tbody tr.sel{background:#e3ebff}
.rank{color:var(--muted);font-weight:700;font-size:11px}
.top .rank{color:var(--gold-ink);font-size:14px}
.pick{background:none;border:0;font:inherit;color:inherit;cursor:pointer;text-align:left}
.top .pick{font-weight:700}
.fee{color:var(--navy);font-weight:700}
.goal{color:var(--muted)}
.pct{display:flex;gap:6px;align-items:center;justify-content:flex-end;font-size:11px;font-weight:700;color:var(--muted)}
.bar{width:44px;height:5px;background:var(--line);border-radius:3px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--navy)}
.pct.mid{color:var(--gold-ink)} .pct.mid i{background:var(--gold)}
.pct.done{color:var(--ok)} .pct.done i{background:var(--ok)}
td.empty{text-align:center;color:var(--muted);padding:22px}
.addrow{display:flex;flex-wrap:wrap;gap:8px;padding:12px 16px;background:var(--soft)}
.addrow input{flex:1 1 150px}
input,select{font:13px var(--font);padding:7px 10px;border:1px solid var(--field);border-radius:8px;background:var(--soft);color:var(--ink);width:100%;min-width:0}
.addrow input{background:var(--card);width:auto}
:focus-visible{outline:2px solid var(--navy);outline-offset:2px}
.edit{padding:16px 18px;border-top:3px solid var(--navy)}
h3{font-size:13px;color:var(--navy);margin-bottom:10px;text-transform:uppercase;letter-spacing:.4px}
.selinfo{font-size:12px;color:var(--muted);margin-bottom:10px}
.selinfo strong{color:var(--navy)}
.grid2{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.f{display:flex;flex-direction:column;gap:4px;min-width:0}
.f.wide{grid-column:1/-1}
.auto{font-size:13px;padding:7px 10px;background:var(--ok-bg);border:1px solid var(--ok-line);border-radius:8px;color:var(--ok);font-weight:700}
.hint{font-size:11px;color:var(--ok)}
.msg{font-size:12px;color:var(--bad);margin-top:8px;min-height:1em}
.actions{display:flex;flex-wrap:wrap;gap:8px;margin-top:6px}
.btn{font:700 13px var(--font);background:var(--navy);color:var(--gold);border:1px solid var(--navy);border-radius:8px;padding:9px 16px;cursor:pointer}
.btn:hover{background:var(--navy-d)}
.btn.grow{flex:1}
.btn.ghost{background:var(--soft);color:var(--muted);border-color:var(--field);font-weight:400}
.btn.ghost:hover{background:var(--line)}
.btn.danger{color:var(--bad)}
.btn:disabled,input:disabled,select:disabled{opacity:.55;cursor:default}
.today{background:var(--navy);padding:16px 18px;border-radius:12px;color:var(--on-navy)}
.today .eyebrow{color:var(--on-navy)}
.today b{display:block;font-size:28px;color:var(--gold);margin-top:5px;overflow-wrap:anywhere}
.today small{font-size:11px}
.side{padding:6px 14px}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:7px 0;border-bottom:1px solid var(--line);font-size:12px;color:var(--muted)}
.row:last-child{border-bottom:0}
.row b{color:var(--navy)}
.money{display:flex;align-items:center;gap:4px;color:var(--gold-ink);font-weight:700}
.money input{width:100px;text-align:right;font-weight:700;color:var(--navy);font-size:12px;padding:4px 6px}
.records label{font-size:10px;text-transform:uppercase;letter-spacing:.4px}
footer{display:flex;justify-content:flex-end}
.brandform{padding:16px 18px;border-top:3px solid var(--gold)}
@media (max-width:760px){.main{grid-template-columns:minmax(0,1fr)}}
@media (max-width:560px){.stats,.grid2{grid-template-columns:minmax(0,1fr)}header{padding:14px 16px}
  table{min-width:320px}th,td{padding-left:4px;padding-right:4px}th{letter-spacing:0;font-size:9px}td{font-size:11px}
  th:nth-child(1){width:28px!important}th:nth-child(3),th:nth-child(4){width:80px!important}th:nth-child(5){width:70px!important}.bar{display:none}.pick{padding:0}}
[hidden]{display:none!important}
</style>
</head>
<body>

<div class="bills" id="bills" aria-hidden="true"></div>
<div class="wrap">
  <header class="card">
    <div class="logo" id="logo"></div>
    <div class="brand">
      <h1 id="co-name">Tu Empresa LLC</h1>
      <p id="co-slogan">Tu lema aquí</p>
      <button class="linkbtn" id="brand-open" type="button" data-write>Cambiar nombre y logo</button>
    </div>
    <div class="hdr-right">
      <div><span class="eyebrow">Monthly Charged</span><strong id="h-month">$0.00</strong></div>
      <div class="status busy" id="status" role="status">Cargando...</div>
    </div>
  </header>

  <form class="card brandform" id="brandform" hidden>
    <h3>Tu marca</h3>
    <div class="grid2">
      <div class="f"><label class="eyebrow" for="b-name">Nombre de la empresa</label><input id="b-name" maxlength="80"></div>
      <div class="f"><label class="eyebrow" for="b-slogan">Lema</label><input id="b-slogan" maxlength="80"></div>
      <div class="f wide"><label class="eyebrow" for="b-logo">Logo (imagen)</label><input id="b-logo" type="file" accept="image/png,image/jpeg,image/webp"></div>
    </div>
    <div class="msg" id="b-msg"></div>
    <div class="actions"><button class="btn" type="submit" data-write>Guardar</button><button class="btn ghost" type="button" id="brand-close">Cerrar</button></div>
  </form>

  <div class="banner" id="examples" hidden>
    <span>Los brokers y montos que ves son de ejemplo.</span>
    <button class="btn" type="button" id="clear-examples" data-write>Borrar ejemplos</button>
  </div>

  <div class="stats">
    <div class="card stat"><span class="eyebrow">Charged Today</span><span class="val gold" id="s-today">$0.00</span></div>
    <div class="card stat"><span class="eyebrow">Total Broker Fees</span><span class="val" id="s-total">$0.00</span></div>
    <div class="card stat"><span class="eyebrow">Top Broker</span><span class="val" id="s-top">—</span></div>
  </div>

  <div class="main">
    <div class="col">
      <section class="card panel">
        <h2>Broker Leaderboard</h2>
        <div class="scroll"><table>
          <thead><tr><th style="width:42px">#</th><th>Broker</th><th style="width:110px">Broker Fee</th><th style="width:100px">Goal</th><th style="width:118px">% Collected</th></tr></thead>
          <tbody id="lb"><tr><td colspan="5" class="empty">Cargando datos...</td></tr></tbody>
        </table></div>
        <form class="addrow" id="addform">
          <input id="new-name" maxlength="60" placeholder="Nombre del nuevo broker" aria-label="Nombre del nuevo broker" data-write>
          <button class="btn" type="submit" data-write>Add Broker</button>
        </form>
      </section>

      <form class="card edit" id="editform">
        <h3>Update Broker Data</h3>
        <div class="selinfo">Selected: <strong id="sel-name">click a row above</strong></div>
        <div class="grid2">
          <div class="f"><label class="eyebrow" for="i-today">Charged Today ($)</label><input id="i-today" type="number" step="0.01" inputmode="decimal" placeholder="0.00" data-write><span class="hint">Se suma al Fee automáticamente. Usa un número negativo para corregir.</span></div>
          <div class="f"><label class="eyebrow" for="i-week">Apply to Week</label><select id="i-week" data-write><option value="">-- Selecciona semana --</option><option value="wk1">Week 1</option><option value="wk2">Week 2</option><option value="wk3">Week 3</option><option value="wk4">Week 4</option></select></div>
          <div class="f wide"><label class="eyebrow" for="i-goal">Goal ($)</label><input id="i-goal" type="number" step="0.01" min="0" inputmode="decimal" placeholder="0.00" data-write></div>
          <div class="f"><span class="eyebrow">Broker Fee (auto)</span><div class="auto" id="o-fee">$0.00</div></div>
          <div class="f"><span class="eyebrow">% Collected (auto)</span><div class="auto" id="o-pct">0.00%</div></div>
        </div>
        <div class="msg" id="e-msg" role="alert"></div>
        <div class="actions">
          <button class="btn grow" type="submit" id="update" data-write>Update Broker</button>
          <button class="btn ghost" type="button" id="clear">Clear</button>
          <button class="btn ghost danger" type="button" id="remove" data-write hidden>Eliminar</button>
        </div>
      </form>
    </div>

    <aside class="col">
      <div class="today"><span class="eyebrow">Charged Today</span><b id="side-today">$0.00</b><small id="side-date"></small></div>
      <section class="card panel"><h2>Today — By Broker</h2><div class="side" id="today-list"></div></section>
      <section class="card panel"><h2>Weekly Charged</h2><div class="side" id="weeks"></div></section>
      <section class="card panel"><h2>Records</h2><div class="side records" id="records"></div></section>
    </aside>
  </div>

  <footer><button class="btn ghost" type="button" id="reset" data-write>Reiniciar mes</button></footer>
</div>

<script>
(function(){
const $ = id => document.getElementById(id);
const money = n => (n<0?'-$':'$') + Math.abs(Number(n)||0).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
const round = n => Math.round(n*100)/100;
const num = v => Number.isFinite(+v) ? +v : 0;
const dayKey = () => { const d=new Date(); return d.getFullYear()+'-'+(d.getMonth()+1)+'-'+d.getDate(); };
const todayOf = b => b.todayDate===dayKey() ? num(b.today) : 0;
const pctOf = (fee,goal) => goal>0 ? Math.max(0,Math.min(100,fee/goal*100)) : 0;

const state = {brokers:[], weeks:{}, records:{}, brand:{}};
const STORE='broker-dashboard';
let selId=null, canWrite=true, loaded=false, pending=0, chain=Promise.resolve();

/* Billetes decorativos */
for(let i=0;i<16;i++){
  const b=document.createElement('div'); b.className='bill'; b.textContent='$';
  const w=60+Math.random()*50;
  Object.assign(b.style,{width:w+'px',fontSize:w/4+'px',left:Math.random()*96+'vw',animationDuration:(7+Math.random()*10)+'s',animationDelay:(Math.random()*12)+'s'});
  $('bills').appendChild(b);
}

/* Filas fijas de la columna lateral */
function fieldRow(host,id,label){
  const r=document.createElement('div'); r.className='row';
  r.innerHTML='<label for="'+id+'">'+label+'</label><span class="money">$<input id="'+id+'" type="number" step="0.01" inputmode="decimal" placeholder="0.00" data-write></span>';
  $(host).appendChild(r);
}
[1,2,3,4].forEach(i=>fieldRow('weeks','wk'+i,'Week '+i));
fieldRow('records','company','Company record');
fieldRow('records','broker','Broker record');
fieldRow('records','monthly','Monthly charged');

function setStatus(text,kind){ const s=$('status'); s.textContent=text; s.className='status'+(kind?' '+kind:''); }
function el(tag,cls,text){ const e=document.createElement(tag); if(cls)e.className=cls; if(text!=null)e.textContent=text; return e; }

function gate(){
  const off = !loaded || !canWrite;
  document.querySelectorAll('[data-write]').forEach(e=>e.disabled=off||(pending>0&&e.tagName==='BUTTON'));
}

function render(){
  const list=[...state.brokers].sort((a,b)=>num(b.fee)-num(a.fee)||String(a.name).localeCompare(String(b.name)));
  const body=$('lb'); body.textContent='';
  if(!list.length){
    const td=el('td','empty', loaded?'Aún no hay brokers. Agrega el primero abajo.':'Cargando datos...'); td.colSpan=5;
    body.appendChild(el('tr')).appendChild(td);
  }
  list.forEach((b,i)=>{
    const top=i===0&&b.fee>0, p=pctOf(num(b.fee),num(b.goal));
    const tr=el('tr',(top?'top ':'')+(b.id===selId?'sel':'')); tr.dataset.id=b.id;
    tr.appendChild(el('td','rank',top?'★':i+1));
    const pick=el('button','pick',b.name); pick.type='button';
    tr.appendChild(el('td')).appendChild(pick);
    tr.appendChild(el('td','fee',money(b.fee)));
    tr.appendChild(el('td','goal',money(b.goal)));
    const box=el('div','pct'+(p>=100?' done':p>=50?' mid':''));
    box.appendChild(el('span','',p.toFixed(1)+'%'));
    const fill=el('i'); fill.style.width=p+'%'; box.appendChild(el('div','bar')).appendChild(fill);
    tr.appendChild(el('td')).appendChild(box);
    body.appendChild(tr);
  });
  const total=round(list.reduce((s,b)=>s+num(b.fee),0));
  const today=round(list.reduce((s,b)=>s+todayOf(b),0));
  $('s-total').textContent=money(total);
  $('s-today').textContent=$('side-today').textContent=money(today);
  $('s-top').textContent=list[0]&&list[0].fee>0?list[0].name:'—';
  $('h-month').textContent=money(num(state.records.monthly)||total);
  $('side-date').textContent=new Date().toLocaleDateString('en-US',{weekday:'short',month:'short',day:'numeric',year:'numeric'});
  const tl=$('today-list'); tl.textContent='';
  list.filter(b=>todayOf(b)!==0).forEach(b=>{ const r=el('div','row'); r.appendChild(el('span','',b.name)); r.appendChild(el('b','',money(todayOf(b)))); tl.appendChild(r); });
  if(!tl.children.length) tl.appendChild(el('div','row','No charges yet'));
  [['wk1','weeks'],['wk2','weeks'],['wk3','weeks'],['wk4','weeks'],['company','records'],['broker','records'],['monthly','records']].forEach(([id,doc])=>{
    const input=$(id); if(document.activeElement!==input) input.value=state[doc][id]?num(state[doc][id]).toFixed(2):'';
  });
  const name=state.brand.name||'Tu Empresa LLC';
  $('co-name').textContent=name;
  $('co-slogan').textContent=state.brand.slogan||'Tu lema aquí';
  const logo=$('logo'); logo.textContent='';
  if(/^data:image\/(png|jpeg|webp);base64,/.test(state.brand.logo||'')){ const img=el('img'); img.src=state.brand.logo; img.alt=name; logo.appendChild(img); }
  else logo.textContent=name.split(/\s+/).slice(0,2).map(w=>w[0]||'').join('').toUpperCase();
  $('examples').hidden=!state.brokers.some(b=>b.example);
  const sel=current();
  if(selId&&!sel){ clearSel(); return; }
  $('sel-name').textContent=sel?sel.name:'click a row above';
  $('remove').hidden=!sel;
  preview();
  gate();
}

const current = () => state.brokers.find(b=>b.id===selId);
function preview(){
  const b=current();
  const fee=b?round(num(b.fee)+num($('i-today').value)):0;
  const goal=b?($('i-goal').value===''?num(b.goal):num($('i-goal').value)):0;
  $('o-fee').textContent=money(fee);
  $('o-pct').textContent=pctOf(fee,goal).toFixed(2)+'%';
}
function disarm(){ $('remove').textContent='Eliminar'; delete $('remove').dataset.armed; }
function clearSel(){ selId=null; ['i-today','i-week','i-goal'].forEach(i=>$(i).value=''); $('e-msg').textContent=''; disarm(); render(); }

/* Guardado en este navegador (localStorage) */
const memory = {
  put(col,id,data){
    if(col==='brokers'){ state.brokers=state.brokers.filter(b=>b.id!==id); if(data) state.brokers.push({...data,id}); }
    else state[id]=data||{};
  }
};
function persist(){
  try{ localStorage.setItem(STORE,JSON.stringify(state)); setStatus('✓ Guardado en este navegador'); return true; }
  catch(e){ setStatus('No se pudo guardar en este navegador','err'); return false; }
}
/* Las escrituras van en fila; cada una calcula sus cambios con los datos más recientes */
function write(makeOps){
  pending++; gate();
  const job=chain.then(()=>{
    let done=0;
    try{
      for(const [col,id,data] of makeOps()){ memory.put(col,id,data); done++; }
      persist();
      return {ok:true,done};
    }finally{ pending--; render(); }
  });
  chain=job.catch(()=>{});
  return job;
}
const brokerData = (b,changes) => { const {id,...rest}=b; return {...rest,...changes}; };

$('lb').addEventListener('click',e=>{
  const tr=e.target.closest('tr[data-id]'); if(!tr) return;
  selId=tr.dataset.id; const b=current();
  $('i-today').value=''; $('i-week').value=''; $('i-goal').value=num(b.goal)||''; $('e-msg').textContent=''; disarm(); render();
});
$('i-today').addEventListener('input',preview);
$('i-goal').addEventListener('input',preview);
$('clear').addEventListener('click',clearSel);

$('editform').addEventListener('submit',async e=>{
  e.preventDefault();
  const b=current(), msg=$('e-msg'); msg.textContent='';
  if(!b){ msg.textContent='Primero haz clic en un broker del ranking.'; return; }
  const amount=round(num($('i-today').value)), week=$('i-week').value;
  const typed=$('i-goal').value, id=b.id;
  if(amount!==0&&!week){ msg.textContent='Selecciona la semana a la que aplica este cargo.'; return; }
  if(pending) return;
  $('i-today').value='';
  const result=await write(()=>{
    const now=state.brokers.find(x=>x.id===id); if(!now) return [];
    const goal=typed===''?num(now.goal):Math.max(0,round(num(typed)));
    const ops=[['brokers',id,brokerData(now,{goal,fee:round(num(now.fee)+amount),today:round(todayOf(now)+amount),todayDate:dayKey()})]];
    if(amount!==0) ops.push(['board','weeks',{...state.weeks,[week]:round(num(state.weeks[week])+amount)}]);
    return ops;
  });
  if(result.ok) $('i-week').value='';
  else if(!result.done) $('i-today').value=amount||'';
  else msg.textContent='El cargo se guardó en el broker, pero no en la semana. Ajusta la semana a mano.';
  preview();
});

$('remove').addEventListener('click',async()=>{
  const btn=$('remove'), b=current(); if(!b) return;
  if(btn.dataset.armed!==b.id){ btn.dataset.armed=b.id; btn.textContent='Confirmar: eliminar a '+b.name; return; }
  disarm(); await write(()=>[['brokers',b.id,null]]);
});

$('addform').addEventListener('submit',async e=>{
  e.preventDefault();
  const name=$('new-name').value.trim(); if(!name) return;
  const id='b'+Date.now().toString(36)+Math.random().toString(36).slice(2,6);
  if((await write(()=>[['brokers',id,{name,fee:0,goal:0,today:0,todayDate:dayKey()}]])).ok) $('new-name').value='';
});

['weeks','records'].forEach(host=>$(host).addEventListener('change',e=>{
  const key=e.target.id, value=round(num(e.target.value));
  write(()=>[['board',host,{...state[host],[key]:value}]]);
}));

$('clear-examples').addEventListener('click',()=>{
  write(()=>state.brokers.filter(b=>b.example).map(b=>['brokers',b.id,null]));
});

let resetTimer;
$('reset').addEventListener('click',()=>{
  const btn=$('reset');
  const back=()=>{ delete btn.dataset.armed; btn.textContent='Reiniciar mes'; };
  clearTimeout(resetTimer);
  if(!btn.dataset.armed){ btn.dataset.armed='1'; btn.textContent='Confirmar: poner fees y semanas en $0'; resetTimer=setTimeout(back,6000); return; }
  back();
  write(()=>[
    ...state.brokers.map(b=>['brokers',b.id,brokerData(b,{fee:0,today:0})]),
    ['board','weeks',{}],['board','records',{...state.records,monthly:0}]
  ]);
});

/* Marca */
let newLogo=null;
$('brand-open').addEventListener('click',()=>{ newLogo=null; $('b-logo').value=''; $('b-msg').textContent=''; $('b-name').value=state.brand.name||''; $('b-slogan').value=state.brand.slogan||''; $('brandform').hidden=false; $('b-name').focus(); });
$('brand-close').addEventListener('click',()=>$('brandform').hidden=true);
$('b-logo').addEventListener('change',e=>{
  const file=e.target.files[0]; if(!file) return;
  const reader=new FileReader();
  reader.onload=()=>{
    const img=new Image();
    img.onload=()=>{
      const k=Math.min(1,240/Math.max(img.width,img.height));
      const c=document.createElement('canvas'); c.width=Math.max(1,Math.round(img.width*k)); c.height=Math.max(1,Math.round(img.height*k));
      c.getContext('2d').drawImage(img,0,0,c.width,c.height);
      newLogo=c.toDataURL('image/png'); $('b-msg').textContent='';
    };
    img.onerror=()=>$('b-msg').textContent='No se pudo leer esa imagen. Prueba con un PNG o JPG.';
    img.src=reader.result;
  };
  reader.readAsDataURL(file);
});
$('brandform').addEventListener('submit',async e=>{
  e.preventDefault();
  const data={name:$('b-name').value.trim(),slogan:$('b-slogan').value.trim(),logo:newLogo||state.brand.logo||''};
  if((await write(()=>[['board','brand',data]])).ok) $('brandform').hidden=true;
  else $('b-msg').textContent='No se pudo guardar.';
});

function load(){
  try{ Object.assign(state,JSON.parse(localStorage.getItem(STORE))||{}); setStatus('✓ Listo'); }
  catch(e){ setStatus('No se pudieron leer los datos guardados','err'); }
  loaded=true; render();
}
setInterval(render,60000);
window.addEventListener('storage',load);
load();
})();
</script>
</body>
</html>
