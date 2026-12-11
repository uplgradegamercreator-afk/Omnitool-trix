# Omnitool-trixfrom pathlib import Path
import zipfile, textwrap, os

root = Path("/mnt/data/OMNITOOL_v1")
(root / "assets").mkdir(parents=True, exist_ok=True)

files = {}

files["index.html"] = r'''<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#090b16">
  <meta name="description" content="OMNITOOL — central multifuncional digital.">
  <link rel="manifest" href="manifest.json">
  <link rel="icon" href="assets/icon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="style.css">
  <title>OMNITOOL</title>
</head>
<body>
  <div class="app-shell">
    <header class="topbar">
      <a class="brand" href="#" aria-label="OMNITOOL início">
        <span class="brand-mark">◒</span>
        <span><strong>OMNI<span>TOOL</span></strong><small>CONTROL CENTER</small></span>
      </a>
      <div class="top-actions">
        <span class="status-dot" title="Interface pronta"></span>
        <button class="icon-btn" id="installBtn" hidden aria-label="Instalar aplicativo">⇩</button>
        <button class="icon-btn" id="settingsBtn" aria-label="Configurações">⚙</button>
      </div>
    </header>

    <main>
      <section class="hero panel">
        <div class="hero-copy">
          <p class="eyebrow">DIGITAL ENVIRONMENT <span>• V1.0</span></p>
          <h1>Seu mundo.<br><em>Suas ferramentas.</em></h1>
          <p class="muted">Uma central para organizar, calcular, acompanhar e criar.</p>
          <div class="hero-meta"><span class="live-pulse"></span> SISTEMA OPERACIONAL</div>
        </div>
        <div class="orb-wrap" aria-hidden="true">
          <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
          <div class="orb">✦</div><div class="moon">◔</div>
        </div>
      </section>

      <section class="quick-stats">
        <article class="stat panel"><span>HORÁRIO LOCAL</span><strong id="miniClock">--:--:--</strong><small id="todayDate">Carregando data…</small></article>
        <article class="stat panel"><span>FERRAMENTAS</span><strong id="toolCount">08</strong><small>disponíveis nesta versão</small></article>
      </section>

      <section class="section-head">
        <div><p class="eyebrow">SEU PAINEL</p><h2>Ferramentas</h2></div>
        <button class="text-btn" id="showAllBtn">Ver todas <span>↗</span></button>
      </section>

      <label class="search panel">
        <span>⌕</span><input id="searchInput" type="search" placeholder="Pesquisar ferramenta…" autocomplete="off">
        <kbd>/</kbd>
      </label>

      <div class="category-row" id="categoryRow">
        <button class="chip active" data-category="all">Todas</button>
        <button class="chip" data-category="time">Tempo</button>
        <button class="chip" data-category="utility">Utilidades</button>
        <button class="chip" data-category="organize">Organização</button>
      </div>

      <section class="tool-grid" id="toolGrid" aria-live="polite"></section>

      <section class="workspace panel" id="workspace">
        <div class="workspace-empty">
          <div class="empty-symbol">✧</div>
          <h3>Escolha uma ferramenta</h3>
          <p class="muted">Toque em um cartão acima para abrir seu módulo aqui.</p>
        </div>
      </section>

      <section class="section-head extra-head">
        <div><p class="eyebrow">PRÓXIMAS EXPANSÕES</p><h2>Em desenvolvimento</h2></div>
      </section>
      <div class="coming-grid">
        <div class="coming panel"><span>⌁</span><b>Conectividade</b><small>Diagnóstico de rede e consulta online</small></div>
        <div class="coming panel"><span>♫</span><b>Multimídia</b><small>Player e ferramentas de áudio</small></div>
        <div class="coming panel"><span>文</span><b>Idiomas</b><small>Tradutor e vocabulário</small></div>
        <div class="coming panel"><span>✧</span><b>Inteligência</b><small>Assistente e pesquisa inteligente</small></div>
      </div>
    </main>

    <footer><span>OMNITOOL <b>V1.0</b></span><span>FEITO PARA EXPANDIR <i>◆</i></span></footer>
  </div>

  <dialog id="settingsDialog" class="modal">
    <form method="dialog">
      <div class="modal-head"><div><p class="eyebrow">PERSONALIZAÇÃO</p><h2>Configurações</h2></div><button class="close-btn" aria-label="Fechar">×</button></div>
      <label class="setting-row"><span><b>Efeitos visuais</b><small>Animações holográficas</small></span><input id="effectsToggle" type="checkbox" checked></label>
      <label class="setting-row"><span><b>Vibração do temporizador</b><small>Quando suportada pelo dispositivo</small></span><input id="vibrateToggle" type="checkbox" checked></label>
      <button class="primary-btn full" value="close">Concluído</button>
    </form>
  </dialog>
  <script src="app.js"></script>
</body>
</html>
'''

files["style.css"] = r'''@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Orbitron:wght@500;600;700;800&display=swap');
:root{--bg:#090b16;--panel:#111526;--panel2:#171b30;--line:rgba(154,164,218,.17);--text:#f2efff;--muted:#9a9bb7;--cyan:#55dff5;--pink:#bd68bd;--red:#692c4b;--gold:#ffc86b;--radius:20px}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(ellipse at 85% 4%,rgba(106,45,91,.25),transparent 34%),radial-gradient(ellipse at 5% 38%,rgba(47,94,137,.12),transparent 35%),var(--bg);color:var(--text);font-family:'Space Grotesk',system-ui,sans-serif;min-height:100vh}
button,input,textarea,select{font:inherit}button{cursor:pointer}.app-shell{max-width:1100px;margin:auto;padding:0 20px 24px}.topbar{height:82px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line);margin-bottom:26px}.brand{display:flex;align-items:center;gap:11px;text-decoration:none;color:var(--text)}.brand-mark{width:42px;height:42px;display:grid;place-items:center;border:1px solid rgba(85,223,245,.5);border-radius:14px;color:var(--cyan);font-size:30px;box-shadow:0 0 22px rgba(85,223,245,.12)}.brand strong{display:block;font:800 19px Orbitron,sans-serif;letter-spacing:1px}.brand strong span{color:var(--cyan)}.brand small{display:block;color:var(--muted);font-size:9px;letter-spacing:2px;margin-top:3px}.top-actions{display:flex;gap:10px;align-items:center}.status-dot,.live-pulse{width:8px;height:8px;border-radius:50%;background:#65efbd;box-shadow:0 0 12px #65efbd}.icon-btn{width:42px;height:42px;border:1px solid var(--line);background:var(--panel);color:var(--cyan);border-radius:13px;font-size:20px}.panel{background:linear-gradient(145deg,rgba(24,29,51,.96),rgba(14,17,31,.96));border:1px solid var(--line);border-radius:var(--radius);box-shadow:0 14px 40px rgba(0,0,0,.14)}
.hero{min-height:260px;padding:30px 34px;display:flex;justify-content:space-between;align-items:center;position:relative;overflow:hidden;background:linear-gradient(115deg,rgba(70,30,61,.64),rgba(18,25,48,.94) 56%,rgba(12,27,42,.95))}.hero:after{content:"";position:absolute;inset:auto -10% -90% 25%;height:250px;background:radial-gradient(ellipse,rgba(85,223,245,.13),transparent 65%);pointer-events:none}.hero-copy{position:relative;z-index:2;max-width:550px}.eyebrow{font:600 10px Orbitron,sans-serif;letter-spacing:2px;color:var(--cyan);margin:0 0 12px}.eyebrow span{color:var(--pink)}h1{font:700 clamp(30px,5vw,48px) Orbitron,sans-serif;line-height:1.15;margin:0 0 13px;letter-spacing:-1.5px}h1 em{font-style:normal;color:var(--cyan);text-shadow:0 0 22px rgba(85,223,245,.22)}.muted{color:var(--muted);line-height:1.55}.hero-meta{display:flex;align-items:center;gap:9px;font:600 9px Orbitron,sans-serif;letter-spacing:1.3px;color:#b9c6d9;margin-top:23px}.live-pulse{width:6px;height:6px}.orb-wrap{width:210px;height:190px;position:relative;display:grid;place-items:center;flex:none}.orb{width:102px;height:102px;border-radius:50%;display:grid;place-items:center;font-size:38px;color:#f8eaff;background:radial-gradient(circle at 34% 30%,#e6d5f7 0,#a36db4 13%,#402d61 38%,#111a35 70%);box-shadow:0 0 25px rgba(189,104,189,.5),inset -12px -10px 24px #080b19,inset 8px 6px 20px rgba(85,223,245,.4)}.moon{position:absolute;top:15px;right:24px;color:var(--cyan);font-size:54px;filter:drop-shadow(0 0 13px var(--cyan));transform:rotate(-25deg)}.orbit{position:absolute;border:1px solid rgba(85,223,245,.35);border-radius:50%;transform:rotate(-25deg)}.orbit-one{width:185px;height:75px}.orbit-two{width:145px;height:170px;border-color:rgba(189,104,189,.4);transform:rotate(55deg)}
.quick-stats{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:15px}.stat{padding:17px 20px}.stat span{display:block;color:var(--muted);font:600 9px Orbitron,sans-serif;letter-spacing:1.4px}.stat strong{display:block;font:700 23px Orbitron,sans-serif;color:var(--cyan);margin:7px 0 3px}.stat small{color:var(--muted);font-size:11px}.section-head{display:flex;justify-content:space-between;align-items:end;margin:34px 0 14px}.section-head h2,.modal h2{font:700 22px Orbitron,sans-serif;margin:0}.text-btn{background:none;border:0;color:var(--cyan);font-size:12px}.search{height:52px;display:flex;align-items:center;padding:0 15px;gap:10px}.search>span{font-size:25px;color:var(--cyan)}.search input{flex:1;min-width:0;background:transparent;border:0;outline:0;color:var(--text)}.search input::placeholder{color:#777b99}.search kbd{border:1px solid var(--line);border-radius:6px;padding:3px 7px;color:var(--muted);font-size:11px}.category-row{display:flex;gap:8px;overflow:auto;padding:14px 0 5px;scrollbar-width:none}.chip{white-space:nowrap;border:1px solid var(--line);background:var(--panel);color:var(--muted);border-radius:30px;padding:8px 14px;font-size:11px}.chip.active{background:rgba(85,223,245,.12);border-color:rgba(85,223,245,.5);color:var(--cyan)}
.tool-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin-top:12px}.tool-card{min-height:124px;padding:16px;border:1px solid var(--line);border-radius:17px;background:linear-gradient(145deg,#171c31,#101425);color:var(--text);text-align:left;transition:.2s;position:relative;overflow:hidden}.tool-card:before{content:"";position:absolute;width:90px;height:90px;border-radius:50%;right:-42px;top:-44px;background:var(--glow,rgba(85,223,245,.1));filter:blur(4px)}.tool-card:hover,.tool-card:focus-visible{transform:translateY(-3px);border-color:rgba(85,223,245,.55);outline:none}.tool-icon{width:39px;height:39px;display:grid;place-items:center;border-radius:12px;background:rgba(85,223,245,.1);color:var(--cyan);font-size:21px;margin-bottom:12px}.tool-card b{display:block;font-size:13px}.tool-card small{display:block;color:var(--muted);font-size:10px;margin-top:4px}.workspace{margin-top:24px;min-height:180px;padding:22px}.workspace-empty{text-align:center;padding:22px 10px}.empty-symbol{font-size:30px;color:var(--pink)}.workspace h3{font:600 17px Orbitron,sans-serif;margin:8px 0}.workspace p{font-size:12px}.module-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:17px}.module-head h3{margin:0;font:600 17px Orbitron,sans-serif}.module-head button{border:0;background:none;color:var(--muted);font-size:20px}.clock-face{text-align:center;padding:16px 0}.clock-time{font:700 clamp(35px,8vw,56px) Orbitron,sans-serif;letter-spacing:2px;color:var(--cyan);text-shadow:0 0 20px rgba(85,223,245,.2)}.clock-date{color:var(--muted);font-size:12px;margin-top:8px}.module-actions{display:flex;flex-wrap:wrap;gap:9px;justify-content:center;margin-top:15px}.primary-btn,.secondary-btn{border:0;border-radius:11px;padding:11px 16px;font-weight:600;font-size:12px}.primary-btn{background:linear-gradient(100deg,#49cde4,#8a8bdb);color:#07111d}.secondary-btn{background:#242941;border:1px solid var(--line);color:var(--text)}.full{width:100%;margin-top:18px}.display-box{background:#090d1b;border:1px solid var(--line);border-radius:13px;padding:17px;text-align:center;font:700 28px Orbitron,sans-serif;color:var(--cyan);margin:12px 0}.field{width:100%;background:#090d1b;border:1px solid var(--line);border-radius:10px;padding:12px;color:var(--text);outline:none;margin:5px 0 12px}.field:focus{border-color:var(--cyan)}.field-label{font-size:11px;color:var(--muted);display:block}.calc{max-width:360px;margin:auto}.calc-display{width:100%;text-align:right;font:600 28px Orbitron,sans-serif;background:#080c18;color:var(--cyan);padding:16px;border:1px solid var(--line);border-radius:12px;margin-bottom:10px}.calc-keys{display:grid;grid-template-columns:repeat(4,1fr);gap:7px}.calc-keys button{padding:14px 5px;border:1px solid var(--line);border-radius:10px;background:#1a2035;color:var(--text);font-size:16px}.calc-keys button.operator{color:var(--cyan)}.calc-keys button.equals{background:linear-gradient(120deg,#49cde4,#8a8bdb);color:#07111d}.note-area{min-height:145px;resize:vertical}.task-list{list-style:none;padding:0;margin:12px 0}.task-list li{display:flex;align-items:center;gap:9px;padding:10px 0;border-bottom:1px solid var(--line);font-size:13px}.task-list li.done span{text-decoration:line-through;color:var(--muted)}.task-list li button{margin-left:auto;background:none;border:0;color:#e48caa;font-size:17px}.task-add{display:flex;gap:7px}.task-add .field{margin:0}.converter-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.coming-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.coming{padding:15px;display:flex;flex-direction:column;gap:7px}.coming span{font-size:22px;color:var(--pink)}.coming b{font-size:12px}.coming small{color:var(--muted);font-size:10px;line-height:1.4}footer{display:flex;justify-content:space-between;padding:27px 2px 8px;color:#6e718c;font:600 9px Orbitron,sans-serif;letter-spacing:1px}footer b,footer i{color:var(--cyan);font-style:normal}.modal{width:min(440px,calc(100% - 28px));background:#13182b;color:var(--text);border:1px solid var(--line);border-radius:20px;padding:22px}.modal::backdrop{background:rgba(0,0,0,.7);backdrop-filter:blur(5px)}.modal-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px}.close-btn{background:none;border:0;color:var(--muted);font-size:26px}.setting-row{display:flex;justify-content:space-between;align-items:center;padding:15px 0;border-bottom:1px solid var(--line)}.setting-row b,.setting-row small{display:block}.setting-row small{color:var(--muted);font-size:10px;margin-top:4px}.setting-row input{accent-color:#55dff5;width:18px;height:18px}
body.no-effects *{transition:none!important;animation:none!important}
@media(max-width:700px){.app-shell{padding:0 14px 20px}.hero{padding:24px 20px;min-height:230px}.orb-wrap{width:130px;transform:scale(.75);margin-right:-15px}.tool-grid{grid-template-columns:repeat(3,minmax(0,1fr));gap:9px}.tool-card{padding:12px;min-height:116px}.coming-grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:430px){.hero{min-height:215px}.orb-wrap{position:absolute;right:-8px;opacity:.65}.hero-copy{max-width:78%}.hero .muted{font-size:12px}.tool-grid{grid-template-columns:repeat(3,minmax(0,1fr))}.tool-card b{font-size:11px}.tool-card small{font-size:9px}.tool-icon{width:34px;height:34px}.quick-stats{gap:9px}.stat{padding:14px}.stat strong{font-size:18px}.section-head{margin-top:28px}footer{font-size:8px}}
'''

files["app.js"] = r'''const $ = (s, root=document) => root.querySelector(s);
const $$ = (s, root=document) => [...root.querySelectorAll(s)];

const tools = [
  {id:"clock",name:"Relógio",desc:"Hora e data",icon:"◷",category:"time",color:"rgba(85,223,245,.15)"},
  {id:"stopwatch",name:"Cronômetro",desc:"Medir intervalos",icon:"◴",category:"time",color:"rgba(189,104,189,.18)"},
  {id:"timer",name:"Temporizador",desc:"Contagem regressiva",icon:"◴",category:"time",color:"rgba(255,200,107,.15)"},
  {id:"calculator",name:"Calculadora",desc:"Operações básicas",icon:"＋",category:"utility",color:"rgba(85,223,245,.15)"},
  {id:"notes",name:"Bloco de notas",desc:"Anotações locais",icon:"▤",category:"organize",color:"rgba(189,104,189,.18)"},
  {id:"tasks",name:"Tarefas",desc:"Lista de afazeres",icon:"☑",category:"organize",color:"rgba(255,200,107,.15)"},
  {id:"converter",name:"Conversor",desc:"Medidas e unidades",icon:"⇄",category:"utility",color:"rgba(85,223,245,.15)"},
  {id:"favorites",name:"Favoritos",desc:"Acesso rápido",icon:"☆",category:"organize",color:"rgba(189,104,189,.18)"}
];

let activeCategory = "all";
let stopwatchInterval = null, stopwatchStart = 0, stopwatchElapsed = 0;
let timerInterval = null, timerRemaining = 0;
let installPrompt = null;

function renderTools(){
  const q = ($("#searchInput").value || "").trim().toLocaleLowerCase("pt-BR");
  const list = tools.filter(t => (activeCategory==="all" || t.category===activeCategory) &&
    (t.name.toLocaleLowerCase("pt-BR").includes(q) || t.desc.toLocaleLowerCase("pt-BR").includes(q)));
  $("#toolGrid").innerHTML = list.map(t => `<button class="tool-card" data-tool="${t.id}" style="--glow:${t.color}">
    <span class="tool-icon">${t.icon}</span><b>${t.name}</b><small>${t.desc}</small></button>`).join("");
  $("#toolCount").textContent = String(tools.length).padStart(2,"0");
}
function setWorkspace(html){ $("#workspace").innerHTML = html; }
function moduleHeader(title){ return `<div class="module-head"><h3>${title}</h3><button data-close-module aria-label="Fechar módulo">×</button></div>`; }
function openTool(id){
  const t = tools.find(x=>x.id===id);
  if(!t) return;
  if(id==="clock") showClock();
  if(id==="stopwatch") showStopwatch();
  if(id==="timer") showTimer();
  if(id==="calculator") showCalculator();
  if(id==="notes") showNotes();
  if(id==="tasks") showTasks();
  if(id==="converter") showConverter();
  if(id==="favorites") showFavorites();
  $("#workspace").scrollIntoView({behavior:"smooth",block:"nearest"});
}
function showClock(){
  setWorkspace(`${moduleHeader("Relógio")}<div class="clock-face"><div class="clock-time" id="bigClock">--:--:--</div><div class="clock-date" id="bigDate"></div></div><p class="muted" style="text-align:center;font-size:11px">Horário fornecido pelo relógio do seu dispositivo.</p>`);
  updateClock();
}
function updateClock(){
  const now=new Date(), time=now.toLocaleTimeString("pt-BR"), date=now.toLocaleDateString("pt-BR",{weekday:"long",day:"2-digit",month:"long",year:"numeric"});
  $("#miniClock").textContent=time; $("#todayDate").textContent=now.toLocaleDateString("pt-BR");
  if($("#bigClock")){$("#bigClock").textContent=time;$("#bigDate").textContent=date;}
}
function fmt(ms){
  const total=Math.max(0,Math.floor(ms/10)), cs=total%100, sec=Math.floor(total/100)%60, min=Math.floor(total/6000)%60, hr=Math.floor(total/360000);
  return [hr,min,sec].map(n=>String(n).padStart(2,"0")).join(":")+":"+String(cs).padStart(2,"0");
}
function showStopwatch(){
  clearInterval(stopwatchInterval);
  setWorkspace(`${moduleHeader("Cronômetro")}<div class="display-box" id="stopwatchDisplay">00:00:00:00</div><div class="module-actions"><button class="primary-btn" id="swStart">Iniciar</button><button class="secondary-btn" id="swReset">Zerar</button></div>`);
  $("#swStart").onclick=()=>{
    if(stopwatchInterval){clearInterval(stopwatchInterval);stopwatchInterval=null;stopwatchElapsed+=Date.now()-stopwatchStart;$("#swStart").textContent="Continuar";}
    else{stopwatchStart=Date.now();stopwatchInterval=setInterval(()=>$("#stopwatchDisplay").textContent=fmt(stopwatchElapsed+Date.now()-stopwatchStart),30);$("#swStart").textContent="Pausar";}
  };
  $("#swReset").onclick=()=>{clearInterval(stopwatchInterval);stopwatchInterval=null;stopwatchElapsed=0;$("#stopwatchDisplay").textContent="00:00:00:00";$("#swStart").textContent="Iniciar";};
}
function showTimer(){
  clearInterval(timerInterval); timerInterval=null; timerRemaining=0;
  setWorkspace(`${moduleHeader("Temporizador")}<label class="field-label" for="timerMinutes">Duração em minutos</label><input class="field" id="timerMinutes" type="number" min="1" max="1440" value="5" inputmode="numeric"><div class="display-box" id="timerDisplay">05:00</div><div class="module-actions"><button class="primary-btn" id="timerStart">Iniciar</button><button class="secondary-btn" id="timerReset">Reiniciar</button></div><p class="muted" style="font-size:10px;text-align:center">Mantenha esta tela aberta para a contagem continuar. Não substitui um alarme nativo do Android.</p>`);
  const display=$("#timerDisplay");
  const paint=()=>{const m=Math.floor(timerRemaining/60),s=timerRemaining%60;display.textContent=String(m).padStart(2,"0")+":"+String(s).padStart(2,"0");};
  $("#timerStart").onclick=()=>{
    if(timerInterval){clearInterval(timerInterval);timerInterval=null;$("#timerStart").textContent="Continuar";return;}
    if(timerRemaining<=0){const mins=Number($("#timerMinutes").value);if(!Number.isFinite(mins)||mins<1||mins>1440){alert("Escolha entre 1 e 1440 minutos.");return;}timerRemaining=Math.floor(mins*60);}
    $("#timerStart").textContent="Pausar";
    timerInterval=setInterval(()=>{timerRemaining--;paint();if(timerRemaining<=0){clearInterval(timerInterval);timerInterval=null;$("#timerStart").textContent="Iniciar novamente";if($("#vibrateToggle")?.checked && navigator.vibrate)navigator.vibrate([250,120,250]);alert("Tempo encerrado!");}},1000);
  };
  $("#timerReset").onclick=()=>{clearInterval(timerInterval);timerInterval=null;timerRemaining=Math.max(1,Number($("#timerMinutes").value)||5)*60;paint();$("#timerStart").textContent="Iniciar";};
  $("#timerMinutes").onchange=()=>{if(!timerInterval){timerRemaining=Math.max(1,Number($("#timerMinutes").value)||5)*60;paint();}};
}
function showCalculator(){
  setWorkspace(`${moduleHeader("Calculadora")}<div class="calc"><input class="calc-display" id="calcDisplay" value="0" readonly aria-label="Visor da calculadora"><div class="calc-keys">${["7","8","9","÷","4","5","6","×","1","2","3","−","C","0",".","+","⌫","(",")","="].map(k=>`<button class="${["÷","×","−","+","="].includes(k)?"operator":""} ${k==="="?"equals":""}" data-key="${k}">${k}</button>`).join("")}</div></div>`);
}
function safeCalculate(expression){
  const s=expression.replace(/×/g,"*").replace(/÷/g,"/").replace(/−/g,"-").replace(/\s/g,"");
  let i=0;
  function number(){let start=i;if(s[i]==="+"||s[i]==="-")i++;while(i<s.length&&(/[0-9.]/.test(s[i])))i++;if(start===i)throw Error();const n=Number(s.slice(start,i));if(!Number.isFinite(n))throw Error();return n;}
  function factor(){if(s[i]==="("){i++;const v=expr();if(s[i]!==")")throw Error();i++;return v;}return number();}
  function term(){let v=factor();while(s[i]==="*"||s[i]==="/"){const op=s[i++],r=factor();v=op==="*"?v*r:v/r;}return v;}
  function expr(){let v=term();while(s[i]==="+"||s[i]==="-"){const op=s[i++],r=term();v=op==="+"?v+r:v-r;}return v;}
  const result=expr();if(i!==s.length||!Number.isFinite(result))throw Error();return result;
}
function showNotes(){
  const saved=localStorage.getItem("omni-notes")||"";
  setWorkspace(`${moduleHeader("Bloco de notas")}<label class="field-label" for="noteText">Suas anotações ficam salvas neste dispositivo.</label><textarea class="field note-area" id="noteText" placeholder="Escreva suas ideias aqui…"></textarea><div class="module-actions"><button class="primary-btn" id="saveNote">Salvar anotação</button><button class="secondary-btn" id="clearNote">Limpar</button></div><p id="noteStatus" class="muted" style="font-size:10px;text-align:center"></p>`);
  $("#noteText").value=saved;
  $("#saveNote").onclick=()=>{localStorage.setItem("omni-notes",$("#noteText").value);$("#noteStatus").textContent="Anotação salva neste dispositivo.";};
  $("#clearNote").onclick=()=>{if(confirm("Apagar esta anotação?")){$("#noteText").value="";localStorage.removeItem("omni-notes");$("#noteStatus").textContent="Anotação removida.";}}
}
function getTasks(){try{return JSON.parse(localStorage.getItem("omni-tasks")||"[]")}catch{return []}}
function saveTasks(tasks){localStorage.setItem("omni-tasks",JSON.stringify(tasks))}
function showTasks(){
  setWorkspace(`${moduleHeader("Lista de tarefas")}<div class="task-add"><input class="field" id="taskInput" placeholder="Adicionar uma tarefa…" maxlength="120"><button class="primary-btn" id="addTask">+</button></div><ul class="task-list" id="taskList"></ul>`);
  const draw=()=>{$("#taskList").innerHTML=getTasks().map((t,i)=>`<li class="${t.done?"done":""}"><input type="checkbox" data-task-check="${i}" ${t.done?"checked":""}><span>${escapeHTML(t.text)}</span><button data-task-delete="${i}" aria-label="Excluir tarefa">×</button></li>`).join("")||'<p class="muted" style="font-size:12px">Nenhuma tarefa por enquanto.</p>';};
  const add=()=>{const v=$("#taskInput").value.trim();if(!v)return;const a=getTasks();a.push({text:v,done:false});saveTasks(a);$("#taskInput").value="";draw();};
  $("#addTask").onclick=add;$("#taskInput").onkeydown=e=>{if(e.key==="Enter")add();};draw();
}
function escapeHTML(s){return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
function showConverter(){
  setWorkspace(`${moduleHeader("Conversor de medidas")}<div class="converter-grid"><div><label class="field-label">Valor</label><input class="field" id="convertValue" type="number" value="1"></div><div><label class="field-label">Conversão</label><select class="field" id="convertType"><option value="km-mi">Km → Milhas</option><option value="mi-km">Milhas → Km</option><option value="m-ft">Metros → Pés</option><option value="ft-m">Pés → Metros</option><option value="kg-lb">Kg → Libras</option><option value="lb-kg">Libras → Kg</option><option value="c-f">°C → °F</option><option value="f-c">°F → °C</option></select></div></div><div class="display-box" id="convertResult">1,60934</div><p class="muted" style="font-size:10px;text-align:center">Conversões matemáticas aproximadas.</p>`);
  const calc=()=>{const v=Number($("#convertValue").value),type=$("#convertType").value;const f={"km-mi":v=>v*.621371,"mi-km":v=>v/0.621371,"m-ft":v=>v*3.28084,"ft-m":v=>v/3.28084,"kg-lb":v=>v*2.20462,"lb-kg":v=>v/2.20462,"c-f":v=>v*9/5+32,"f-c":v=>(v-32)*5/9}[type];$("#convertResult").textContent=Number.isFinite(v)?f(v).toLocaleString("pt-BR",{maximumFractionDigits:5}):"—";};
  $("#convertValue").oninput=calc;$("#convertType").onchange=calc;calc();
}
function showFavorites(){
  setWorkspace(`${moduleHeader("Acesso rápido")}<p class="muted" style="font-size:12px">Seus módulos disponíveis nesta versão:</p><div class="module-actions">${tools.filter(t=>t.id!=="favorites").map(t=>`<button class="secondary-btn" data-fav-open="${t.id}">${t.icon} ${t.name}</button>`).join("")}</div>`);
}
function updateClock(){const now=new Date();$("#miniClock").textContent=now.toLocaleTimeString("pt-BR");$("#todayDate").textContent=now.toLocaleDateString("pt-BR");if($("#bigClock")){$("#bigClock").textContent=now.toLocaleTimeString("pt-BR");$("#bigDate").textContent=now.toLocaleDateString("pt-BR",{weekday:"long",day:"2-digit",month:"long",year:"numeric"});}}
setInterval(updateClock,1000);updateClock();renderTools();

$("#toolGrid").addEventListener("click",e=>{const b=e.target.closest("[data-tool]");if(b)openTool(b.dataset.tool);});
$("#workspace").addEventListener("click",e=>{
  if(e.target.closest("[data-close-module]"))setWorkspace('<div class="workspace-empty"><div class="empty-symbol">✧</div><h3>Escolha uma ferramenta</h3><p class="muted">Toque em um cartão acima para abrir seu módulo aqui.</p></div>');
  const key=e.target.closest("[data-key]");if(key){const d=$("#calcDisplay"),k=key.dataset.key;if(k==="C")d.value="0";else if(k==="⌫")d.value=d.value.length>1?d.value.slice(0,-1):"0";else if(k==="="){try{d.value=String(safeCalculate(d.value));}catch{d.value="Erro";}}else d.value=d.value==="0"||d.value==="Erro"?k:d.value+k;}
  const del=e.target.closest("[data-task-delete]");if(del){const a=getTasks();a.splice(Number(del.dataset.taskDelete),1);saveTasks(a);showTasks();}
  const fav=e.target.closest("[data-fav-open]");if(fav)openTool(fav.dataset.favOpen);
});
$("#workspace").addEventListener("change",e=>{const c=e.target.closest("[data-task-check]");if(c){const a=getTasks();a[Number(c.dataset.taskCheck)].done=c.checked;saveTasks(a);showTasks();}});
$("#searchInput").addEventListener("input",renderTools);
$("#categoryRow").addEventListener("click",e=>{const b=e.target.closest("[data-category]");if(!b)return;activeCategory=b.dataset.category;$$(".chip").forEach(x=>x.classList.toggle("active",x===b));renderTools();});
$("#showAllBtn").onclick=()=>{activeCategory="all";$("#searchInput").value="";$$(".chip").forEach(x=>x.classList.toggle("active",x.dataset.category==="all"));renderTools();};
$("#settingsBtn").onclick=()=>$("#settingsDialog").showModal();
$("#effectsToggle").onchange=e=>document.body.classList.toggle("no-effects",!e.target.checked);
$("#installBtn").onclick=async()=>{if(!installPrompt)return;installPrompt.prompt();await installPrompt.userChoice;installPrompt=null;$("#installBtn").hidden=true;};
window.addEventListener("beforeinstallprompt",e=>{e.preventDefault();installPrompt=e;$("#installBtn").hidden=false;});
if("serviceWorker" in navigator && location.protocol.startsWith("http"))window.addEventListener("load",()=>navigator.serviceWorker.register("./service-worker.js").catch(()=>{}));
document.addEventListener("keydown",e=>{if(e.key==="/" && !["INPUT","TEXTAREA"].includes(document.activeElement.tagName)){e.preventDefault();$("#searchInput").focus();}});
'''

files["manifest.json"] = r'''{
  "name": "OMNITOOL — Central Multifuncional",
  "short_name": "OMNITOOL",
  "description": "Central multifuncional digital, híbrida e expansível.",
  "lang": "pt-BR",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#090b16",
  "theme_color": "#090b16",
  "icons": [
    {"src": "assets/icon.svg", "sizes": "any", "type": "image/svg+xml", "purpose": "any maskable"}
  ]
}'''

files["service-worker.js"] = r'''const CACHE_NAME = "omnitool-v1-cache";
const CORE = ["./", "./index.html", "./style.css", "./app.js", "./manifest.json", "./assets/icon.svg"];
self.addEventListener("install", event => {
  event.waitUntil(caches.open(CACHE_NAME).then(cache => cache.addAll(CORE)));
  self.skipWaiting();
});
self.addEventListener("activate", event => {
  event.waitUntil(caches.keys().then(keys => Promise.all(keys.filter(k => k !== CACHE_NAME).map(k => caches.delete(k)))));
  self.clients.claim();
});
self.addEventListener("fetch", event => {
  if (event.request.method !== "GET") return;
  event.respondWith(caches.match(event.request).then(cached => cached || fetch(event.request).then(response => {
    const copy = response.clone();
    caches.open(CACHE_NAME).then(cache => cache.put(event.request, copy));
    return response;
  }).catch(() => caches.match("./index.html"))));
});
'''

files["assets/icon.svg"] = r'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
<defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#55dff5"/><stop offset=".52" stop-color="#a56cc4"/><stop offset="1" stop-color="#692c4b"/></linearGradient><radialGradient id="b"><stop stop-color="#293b62"/><stop offset="1" stop-color="#090b16"/></radialGradient></defs>
<rect width="512" height="512" rx="112" fill="url(#b)"/><circle cx="256" cy="256" r="174" fill="none" stroke="url(#g)" stroke-width="9" opacity=".8"/><path d="M302 104c-91 18-145 103-121 190 22 80 102 125 181 101-34 46-92 72-151 59-95-20-156-113-136-208 20-96 113-157 208-137 7 1 13 3 19 5z" fill="url(#g)"/><path d="M256 157l24 75 75 24-75 24-24 75-24-75-75-24 75-24z" fill="#eafaff" opacity=".9"/></svg>'''

files["README.md"] = r'''# OMNITOOL v1.0

        
