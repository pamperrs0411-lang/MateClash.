# MateClash-
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Матклаш</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
[hidden]{display:none!important}
body{margin:0;padding:10px 8px 24px;background:radial-gradient(circle at 50% 0,#232a3d,#11141c 70%) #11141c;background-attachment:fixed;color:#eef1f8;font:15px system-ui,sans-serif;min-height:100vh}
main{max-width:520px;margin:auto}
header{display:flex;align-items:center;gap:6px;margin-bottom:8px}
h1{flex:1;margin:0;font-size:24px;font-weight:900;letter-spacing:2px}
h1 span{color:#ff5d6c}
header button{padding:8px 10px;border:0;border-radius:10px;background:#2c3348;color:#fff;font:inherit;font-size:14px}
#menu{margin:0 0 8px;background:#1c2232;border-radius:12px;padding:0 10px}
#menu summary{padding:10px 0;font-weight:700}
.frame{display:grid;grid-template-columns:14px minmax(0,1fr);gap:3px;margin:6px 0;background:#090b11;padding:5px 5px 3px 2px;border-radius:12px;box-shadow:0 8px 24px #0008}
.ranks,.files{display:grid;font-size:10px;color:#8b93ab;text-align:center;align-items:center}
.ranks{grid-template-rows:repeat(10,1fr)}
.files{grid-column:2;grid-template-columns:repeat(10,1fr)}
#board{display:grid;grid-template-columns:repeat(10,minmax(0,1fr));gap:2px;touch-action:manipulation}
.c{aspect-ratio:1;position:relative;background:#262c3d;border:0;padding:0;border-radius:5px;color:#fff}
.c.alt{background:#2e354a}
.c.r0{background:#62242f;box-shadow:inset 0 0 0 1px #c9485688}.c.r1{background:#19406b;box-shadow:inset 0 0 0 1px #3f8fda88}
.c.r2{background:#5e4f12;box-shadow:inset 0 0 0 1px #c9a72a88}.c.r3{background:#17502d;box-shadow:inset 0 0 0 1px #37ab6288}
.c.wall{background:linear-gradient(90deg,transparent 46%,#4a2618 46% 54%,transparent 54%) 0 0/100% 50% no-repeat,linear-gradient(90deg,transparent 22%,#4a2618 22% 30%,transparent 30% 70%,#4a2618 70% 78%,transparent 78%) 0 100%/100% 50% no-repeat,linear-gradient(#4a2618,#4a2618) 0 50%/100% 8% no-repeat,#a35a3c;box-shadow:inset 0 2px 0 #fff3,inset 0 -3px 0 #0006}
.c.sel{outline:3px solid #ffe66b;outline-offset:-2px}
.c.go{box-shadow:inset 0 0 0 2px #52f0a0;animation:pulse 1.2s ease-in-out infinite}
.c.kr{box-shadow:inset 0 0 0 3px #ffb02e}
.c.go:empty::after{content:"";position:absolute;left:37%;top:37%;width:26%;height:26%;border-radius:50%;background:#52f0a0}
@keyframes pulse{50%{filter:brightness(1.5)}}
@media (prefers-reduced-motion:reduce){.c.go{animation:none}}
.d{position:absolute;left:11%;width:78%;height:42%;border-radius:50%;border:1px solid #0009}
.x{position:absolute;left:10%;width:80%;height:26%;border-radius:3px;background:linear-gradient(#d19a5b,#a9713c);border:1px solid #402a10;box-shadow:0 3px 0 #5d3d1c}
.k0{background:radial-gradient(ellipse at 40% 30%,#ffb3ba,#ff4d5e 55%,#d8293b);box-shadow:0 3px 0 #8e1522,0 4px 3px #0008}
.k1{background:radial-gradient(ellipse at 40% 30%,#c2e4ff,#3f9fff 55%,#1a72cf);box-shadow:0 3px 0 #0d437d,0 4px 3px #0008}
.k2{background:radial-gradient(ellipse at 40% 30%,#fff3bd,#ffd02e 55%,#e0a800);box-shadow:0 3px 0 #8a6500,0 4px 3px #0008}
.k3{background:radial-gradient(ellipse at 40% 30%,#c3ffd9,#35d36b 55%,#179a48);box-shadow:0 3px 0 #0b5c2a,0 4px 3px #0008}
.n{position:absolute;right:-1px;bottom:-1px;min-width:14px;height:14px;border-radius:7px;background:#000d;font:800 11px/14px system-ui;text-align:center;z-index:1}
.m{position:absolute;left:2px;top:1px;font:800 11px/1 system-ui;text-shadow:0 0 3px #000,0 0 3px #000}
.v{position:absolute;right:1px;top:1px;font:10px/1 system-ui;color:#ffe66b;letter-spacing:-1px;text-shadow:0 0 2px #000,0 0 2px #000;z-index:1}
#report{font-size:13px;background:#1c2232;border-radius:12px;padding:2px 12px;margin:6px 0}
.badge{position:absolute;top:-3px;width:16px;height:16px;border-radius:50%;font:800 9px/16px system-ui;color:#fff;text-align:center;box-shadow:0 0 0 1px #fff8,0 1px 3px #000;z-index:2}
.g0{background:#14a79a}.g1{background:#4d82c4}.g2{background:#5fa83c}.g3{background:#7cab3e}.g4{background:#77915f}.g5{background:#d9a514}.g6{background:#dd7a1c}.g7{background:#d1342f}.g8{background:#777}
.fly{position:fixed;border-radius:50%;border:1px solid #000a;pointer-events:none;z-index:20}
.c.was{outline:2px dashed #fff9;outline-offset:-3px}
.row{display:flex;gap:6px;margin:6px 0}
button.b{flex:1;min-width:0;padding:11px 2px;border:0;border-radius:10px;background:#333b54;color:#fff;font:inherit;font-size:14px;box-shadow:0 2px 0 #0007}
button.b:active{transform:translateY(1px)}
button.chip{padding:6px 2px;font-weight:700;font-size:13px;border-bottom:4px solid #0006}
button.chip small{display:block;font-weight:400;font-size:12px;opacity:.9}
button.t0{background:#a8323e}button.t1{background:#1f63a8}button.t2{background:#8a7010}button.t3{background:#1f7a42}
select.b{flex:1;min-width:0;padding:10px;border:0;border-radius:10px;background:#333b54;color:#fff;font:inherit;font-size:14px}
button.b.on{outline:3px solid #ffe66b}
button.b:disabled{opacity:.45}
button.chip:disabled{opacity:.75}
#info{font-size:13px;color:#aeb6cf;text-align:center}
#msg{min-height:36px;background:#1c2232;border-radius:10px;padding:8px 10px}
#plans,#log,#msg{font-size:13px;overflow-wrap:anywhere}
#plans{color:#aeb6cf}
#log{max-height:240px;overflow:auto;list-style:none;padding:0}
#log li{background:#1c2232;border-radius:10px;padding:6px 10px;margin-bottom:6px}
#log li>b{display:block;color:#8b93ab;font-size:11px}
#log div::before{content:"";display:inline-block;width:8px;height:8px;border-radius:50%;margin-right:6px;background:#8b93ab}
#log div.p0::before{background:#ff4d5e}#log div.p1::before{background:#3f9fff}#log div.p2::before{background:#ffd02e}#log div.p3::before{background:#35d36b}
#log div.big{font-weight:700;color:#ffe66b}
details{margin:8px 0;font-size:13px}
/* Светлая тема: серое поле в клетку, плоские круги с толстой обводкой. */
body.light{background:#cdcdcd;color:#333;font-family:Ubuntu,system-ui,sans-serif}
.light h1{color:#fff;-webkit-text-stroke:5px #444;paint-order:stroke fill}.light h1 span{color:#f14e54}
.light header button,.light button.b,.light select.b{background:#e8e8e8;color:#333;border:3px solid #727272;box-shadow:inset 0 -4px 0 #0002;font-weight:700}
.light button.t0{background:#f14e54;border-color:#b4393f;color:#fff}.light button.t1{background:#00b2e1;border-color:#0085a8;color:#fff}
.light button.t2{background:#f5d327;border-color:#b89e1d;color:#333}.light button.t3{background:#00c862;border-color:#009148;color:#fff}
.light button.b.on{outline:3px solid #333}
.light #menu,.light #msg,.light #report,.light #log li{background:#e4e4e4;border:3px solid #999}
.light #info,.light #plans,.light #log li>b{color:#555}
.light #log div.big{color:#a12a30}
.light .frame{background:#999;border:3px solid #727272;border-radius:8px;box-shadow:none}
.light .ranks,.light .files{color:#fff;font-weight:700}
.light #board{gap:1px;background:#bbb}
.light .c,.light .c.alt{background:#cdcdcd;border-radius:0;color:#333}
.light .c.r0{background:#dcaeb0;box-shadow:none}.light .c.r1{background:#a5cbd8;box-shadow:none}
.light .c.r2{background:#ded49f;box-shadow:none}.light .c.r3{background:#a6d3ba;box-shadow:none}
.light .c.wall{background:#bbb;box-shadow:inset 0 0 0 3px #868686}
.light .c.sel{outline:3px solid #333}
.light .c.go{box-shadow:inset 0 0 0 3px #555}.light .c.kr{box-shadow:inset 0 0 0 3px #e8781a}
.light .c.go:empty::after{background:#555}
.light .c.was{outline:2px dashed #555}
.light .d,.light .fly{border:2px solid;box-shadow:none}
.light .d.solo{left:14%;width:72%;height:72%;bottom:14%!important}
.light .k0{background:#f14e54;border-color:#b4393f}.light .k1{background:#00b2e1;border-color:#0085a8}
.light .k2{background:#ffe869;border-color:#bfae4e}.light .k3{background:#00e16e;border-color:#00a852}
.light .x{background:#ffe0a3;border:2px solid #a8864f;box-shadow:none}
.light .v{color:#333;text-shadow:none}
.light .n{background:#555}
.light .m{color:#333;text-shadow:none}
/* Фишки под стеной: бледные и маленькие в углу, чтобы не казалось, что они стоят сверху. */
.c.wall .d,.light .c.wall .d,.light .c.wall .d.solo{left:auto;right:2px;bottom:2px!important;width:34%;height:22%;opacity:.45;box-shadow:none}
</style>
</head>
<body>
<main>
<header><h1>МАТ<span>КЛАШ</span></h1><button id="learn">🎓 Обучение</button><button id="sound" aria-label="Звук">🔊</button></header>
<details id="menu"><summary>☰ Меню: соперники и настройки</summary>
<div class="row"><select id="count" class="b" aria-label="Сколькими командами вы управляете"></select></div>
<div class="row"><select id="level" class="b" aria-label="Сложность ботов"></select></div>
<div class="row"><button class="b" id="theme">⚪ Белый режим</button></div>
<div class="row"><button class="b" id="watch">Режим зрителя</button><button class="b" id="new">Новая партия</button></div>
<label for="speed">Скорость анимации: <b id="speedText"></b></label>
<input type="range" id="speed" min="1" max="6" step="0.5" style="display:block;width:100%;height:36px">
</details>
<div class="row" id="teams"></div>
<div id="info"></div>
<div class="row" id="lessonRow" hidden><button class="b" id="again">Заново</button><button class="b" id="nextLesson">Следующий урок</button></div>
<div class="frame"><div class="ranks" aria-hidden="true"></div><div id="board"></div><div class="files" aria-hidden="true"></div></div>
<div class="row" id="player" hidden><button class="b" id="first" aria-label="В начало">⏮</button><button class="b" id="prev" aria-label="Назад">◀</button><button class="b" id="auto">▶ Пуск</button><button class="b" id="fwd" aria-label="Вперёд">▶</button><button class="b" id="last" aria-label="В конец">⏭</button></div>
<div id="msg" aria-live="polite"></div>
<div class="row"><button class="b" id="wallBtn">🧱 Стена</button></div>
<div class="row"><button class="b" id="clear">Отменить выбор</button><button class="b" id="offer">🤝 Предлагаю ничью</button></div>
<div class="row"><button class="b" id="run">Выполнить общий ход</button></div>
<div id="plans"></div>
<div class="row"><button class="b" id="replay">Повтор матча</button><button class="b" id="show">Отчёт о партии</button></div>
<div id="report" hidden></div>
<ol id="log" reversed></ol>
<details><summary>Правила</summary>
<p><b>Боты.</b> Вы выбираете, сколькими командами управлять (по порядку: красные, синие, жёлтые, зелёные), остальными играют боты. Если ваших команд несколько, выберите ход за каждую, и общий ход выполнится. Кнопками команд можно вернуться и изменить выбор. Смена числа команд начинает новую партию. Боты выбирают ход в начале общего хода и не меняют его, их планы видны. В режиме зрителя играют четыре бота.</p>
<p><b>Сохранение.</b> Партия сохраняется в этом браузере после каждого общего хода. «Новая партия» начинает заново.</p>
<p><b>Ход.</b> Все команды ходят одновременно. Общий ход выполняется сразу после вашего выбора. Если можно прыгать дальше, повторное нажатие на конечную клетку заканчивает ход. Пропуск запрещён. Ходит только верхняя фишка, только по прямой.</p>
<p><b>Высота</b> = фишки + Коробы.</p>
<p><b>Ход по высоте:</b> по прямой ровно на высоту своей стопки: одиночная на соседнюю, из 2 фишек через одну клетку, из 3 через две. На пустую клетку или на стопку (чужую не выше вашей). Пустые клетки между не мешают, стены и чужие стопки выше вашей мешают. Если вы прошли над пустой клеткой и встали на пустую, ход заканчивается.</p>
<p><b>Обычный прыжок:</b> ровно на высоту своей стопки, все клетки между заняты. Чужую стопку выше своей не перепрыгнуть и на неё не сесть. Свои — любые. </p>
<p><b>Застоп:</b> прыжок через соседнюю занятую клетку на следующую. Перепрыгиваемая и конечная стопки (свои тоже) не выше вашей. Прыжки разных видов можно соединять в цепочку.</p>
<p><b>Крутень:</b> 4 и более прыжков с возвратом на старт, клетки по пути не повторяются (оранжевая рамка). Под стопкой появляется Короб.</p>
<p><b>Территория:</b> клетка красится, когда фишка уходит с нейтральной клетки. На чужую клетку можно прыжком со стопки или на фишку, чтобы получилась стопка; клетка сразу становится вашей. Счётчик заходов при этом не сбрасывается.</p>
<p><b>Стопка красит клетку</b> в цвет своей верхней фишки.</p>
<p><b>Блокировка:</b> на окрашенную клетку можно встать 3 раза за партию (точки), потом она закрыта для всех (замок). Стоящие на ней фишки могут уйти.</p>
<p><b>Повтор:</b> после партии кнопка «Повтор матча», а «Отчёт о партии» показывает повтор со значками оценок (доступен и по ходу партии). Пунктир показывает, откуда пошли.</p>
<p><b>Отчёт:</b> каждый ход сравнивается с лучшим по той же простой оценке, что и у ботов.</p>
<p><b>Переклаш:</b> общая конечная клетка — фишки уничтожены, стена. Общая цель и общая перепрыгиваемая стопка — обе на месте. Прыжок на клетку, которую покидает последний объект — стена. Обмен местами запрещён.</p>
<p><b>Бутерброд:</b> внутри одной стопки С–К–С, все участвующие фишки уничтожаются.</p>
<p><b>Пат:</b> ничья, если 50 общих ходов подряд нет ни Переклаша, ни новой стены, ни Бутерброда, ни Крутня с Коробом, ни захвата чужой клетки прыжком со стопки. Любое из этих событий начинает счёт заново.</p>
<p><b>Пат по повтору:</b> ничья, если одна позиция (фишки, Коробы, стены, цвета клеток) случилась 3 раза.</p>
<p><b>Ничья одиночек:</b> у каждой оставшейся команды по одной фишке и 10 общих ходов без уничтожений.</p>
<p><b>Ничья по договорённости:</b> все ваши команды нажали «Предлагаю ничью», а боты согласны, если у них меньше фишек, чем у лидера. Предложение действует до конца хода.</p>
<p><b>Конец:</b> команда без допустимых ходов выбывает, её фишки и территория остаются. Побеждает последняя.</p>
<p><b>Постройка стены:</b> вместо хода, на клетке без фишек, Короба и стены, один раз за партию на команду. Если на эту клетку в тот же ход прыгали, фишка остаётся на месте (временное решение).</p>
</details>
</main>
<script id="logic">
const PAT=50,N=10,T=['Красные','Синие','Жёлтые','Зелёные'],L=['К','С','Ж','З'],DIRS=[[1,0],[-1,0],[0,1],[0,-1]];
const nm=i=>'abcdefghij'[i%N]+(N-Math.floor(i/N));
const sq=n=>(N-+n.slice(1))*N+'abcdefghij'.indexOf(n[0]);
const START=[['a1','a2','b1'],['a10','a9','b10'],['j10','j9','i10'],['j1','j2','i1']];
function newState(){
  const cells=Array.from({length:N*N},()=>({s:[],box:0,wall:false,terr:-1,visits:0}));
  START.forEach((list,t)=>list.forEach(n=>cells[sq(n)].s=[t]));
  return {cells,dead:[0,0,0,0],out:[false,false,false,false],turn:1,walls:[1,1,1,1],over:null,quiet:0,lone:0,seen:{}};
}
const topOf=c=>c.s[c.s.length-1];
const height=c=>c.s.length+c.box;
/* Все следующие прыжки для хода m (path: старт и клетки приземлений). */
function legs(st,team,m){
  const from=m.path[0],cur=m.path[m.path.length-1],n=m.path.length;
  const H=i=>height(st.cells[i])-(i===from?1:0);
  const who=i=>{const s=st.cells[i].s;return s[s.length-(i===from?2:1)];};
  const moved=cur!==from;
  if(n>1&&!moved)return [];
  const onEmpty=moved&&H(cur)===0;
  if(onEmpty){const p=m.path[n-2];if(Math.abs(p%N-cur%N)+Math.abs(Math.floor(p/N)-Math.floor(cur/N))===1)return [];}
  const h=moved?H(cur)+1:height(st.cells[from]);
  /* После хода через пустую клетку цепочка не продолжается. */
  if(n===2&&onEmpty){
    const dx=Math.sign(cur%N-from%N),dy=Math.sign(Math.floor(cur/N)-Math.floor(from/N));
    for(let i=from+dy*N+dx;i!==cur;i+=dy*N+dx)if(H(i)===0)return [];
  }
  const found=new Map();
  const cell=(dx,dy,k)=>{const x=cur%N+dx*k,y=Math.floor(cur/N)+dy*k;return x<0||y<0||x>=N||y>=N?-1:y*N+x;};
  function land(to,over,jumper){
    if(to<0||st.cells[to].wall||st.cells[to].visits>=3)return;
    const size=H(to);
    if(to===from&&!(n>=4&&new Set(m.path).size===n))return;
    /* На чужую территорию: прыжком со стопки или на фишку, чтобы получилась стопка. */
    const t=st.cells[to].terr;
    if(to!==from&&t>=0&&t!==team&&h<2&&size===0)return;
    if(size>0&&(jumper||who(to)!==team)&&size>h)return;
    if(!found.has(to))found.set(to,{from,to,path:[...m.path,to],over:[...m.over,...over]});
  }
  for(const [dx,dy] of DIRS){
    /* Ход на высоту своей стопки по прямой: пустые клетки между не мешают. */
    if(n===1){
      const end=cell(dx,dy,h),over=[];
      let ok=end>=0;
      for(let k=1;k<h&&ok;k++){
        const i=cell(dx,dy,k);
        if(st.cells[i].wall||(who(i)!==team&&H(i)>h))ok=false;else if(H(i)>0)over.push(i);
      }
      if(ok)land(end,over,false);
    }
    if(!onEmpty){
      const over=[];let ok=true;
      for(let k=1;k<h&&ok;k++){
        const i=cell(dx,dy,k);
        if(i<0||st.cells[i].wall||H(i)===0||(who(i)!==team&&H(i)>h))ok=false;else over.push(i);
      }
      if(ok)land(cell(dx,dy,h),over,false);
    }
    const mid=cell(dx,dy,1);
    if(mid>=0&&!st.cells[mid].wall&&H(mid)>0&&H(mid)<=h)land(cell(dx,dy,2),[mid],true);
  }
  return [...found.values()];
}
function firstMoves(st,team,from){
  const c=st.cells[from];
  if(st.out[team]||c.wall||!c.s.length||topOf(c)!==team)return [];
  return legs(st,team,{path:[from],over:[]});
}
const allMoves=(st,t)=>st.cells.flatMap((_,i)=>firstMoves(st,t,i));
/* plan[t] — ход команды t или null. Всё считается по исходному полю. */
/* Стена вместо хода: на клетке без фишек, Короба и стены. */
const canBuild=(st,i)=>!st.cells[i].wall&&!st.cells[i].s.length&&!st.cells[i].box;
const buildMove=i=>({build:i,from:-1,to:i,path:[i],over:[]});
const isBuild=m=>m.build!==undefined;
const txt=m=>isBuild(m)?'стена на '+nm(m.to):m.path.map(nm).join('→');
const canAct=(st,t)=>allMoves(st,t).length>0||(st.walls[t]>0&&st.cells.some((c,i)=>canBuild(st,i))&&st.cells.some(c=>!c.wall&&c.s.includes(t)));
function judge(st,plan){
  const ts=[0,1,2,3].filter(t=>plan[t]),stay=new Set(),clash=new Set(),walled=new Set();
  /* Приземление на клетку, где в этот же ход строят стену: фишка остаётся на месте. */
  const built=new Set(ts.filter(t=>isBuild(plan[t])).map(t=>plan[t].to));
  for(const t of ts)if(!isBuild(plan[t])&&plan[t].path.slice(1).some(i=>built.has(i)))stay.add(t);
  for(const a of ts)for(const b of ts){
    if(a>=b)continue;
    const A=plan[a],B=plan[b];
    if(A.to===B.from&&B.to===A.from)return {bad:'Обмен местами запрещён: '+T[a]+' и '+T[b]+'.',teams:[a,b]};
    if(A.to===B.to&&A.over.some(i=>B.over.includes(i))){stay.add(a);stay.add(b);}
  }
  const go=ts.filter(t=>!stay.has(t));
  for(const a of go)if(!isBuild(plan[a])&&go.some(b=>b!==a&&!isBuild(plan[b])&&plan[b].to===plan[a].to))clash.add(a);
  for(const a of go)if(!clash.has(a)&&go.some(b=>b!==a&&plan[b].from===plan[a].to&&height(st.cells[plan[b].from])===1))walled.add(a);
  return {stay,clash,walled,go};
}
function sandwich(s){
  const bad=new Set();
  for(let i=0;i<s.length;i++){
    let j=i+1;const y=s[j];
    if(y===undefined||y===s[i])continue;
    while(s[j]===y)j++;
    if(s[j]===s[i])for(let k=i;k<=j;k++)bad.add(k);
  }
  return bad;
}
/* Позиция для повтора: фишки, Коробы, стены, цвета клеток. */
const posKey=st=>st.cells.map((c,i)=>c.s.length||c.box||c.wall||c.terr>=0?i+':'+c.s.join('')+','+c.box+(c.wall?'w':'')+c.terr:'').join(';');
function resolve(st,plan){
  const v=judge(st,plan);
  if(v.bad)return {error:v.bad};
  const n=JSON.parse(JSON.stringify(st)),log=[],claim=new Map();
  n.turn++;
  const built=new Set(v.go.filter(t=>isBuild(plan[t])).map(t=>plan[t].to));
  for(const t of v.stay)log.push(T[t]+(plan[t].path.some(i=>built.has(i))?': там построили стену, фишка осталась на месте.':': встреча прыжков, фишка осталась на месте.'));
  for(const t of v.go){
    const m=plan[t];if(isBuild(m))continue;n.cells[m.from].s.pop();
    for(const i of m.path.slice(0,-1))if(i!==m.to){if(!claim.has(i))claim.set(i,new Set());claim.get(i).add(t);}
  }
  for(const [i,set] of claim){
    if(n.cells[i].terr>=0)continue;
    if(set.size===1)n.cells[i].terr=[...set][0];
    else log.push('Клетку '+nm(i)+' покинули разные команды сразу: она осталась нейтральной.');
  }
  /* Чужая клетка, на которую прыгнули со стопки, переходит прыгнувшему. Счётчик заходов не сбрасывается. */
  const taken=new Map();
  let event=v.clash
