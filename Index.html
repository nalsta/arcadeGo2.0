
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Arcade GO!</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090e1b;color:white;font-family:Arial,sans-serif}
header{background:#111b2d;padding:18px 5%;display:flex;align-items:center;gap:25px;flex-wrap:wrap;position:sticky;top:0;z-index:5}
.logo{font-size:25px;font-weight:900}.logo span{color:#28d6d1}
nav{display:flex;gap:18px}
nav a{color:white;text-decoration:none;font-weight:bold}
input{padding:12px;border:1px solid #344563;background:#202e46;color:white;border-radius:12px}
.search{margin-left:auto;width:min(280px,100%)}
main{max-width:1300px;margin:auto;padding:25px 4%}
.hero{padding:35px;border-radius:22px;background:radial-gradient(circle at 80%,#345cb5,#192b51 55%,#111b30);min-height:270px}
.hero h1{font-size:clamp(35px,7vw,58px);margin:15px 0}
.hero p{color:#cbd8ef;line-height:1.6}
button{cursor:pointer;color:white;border:0;font-weight:bold}
.primary{background:linear-gradient(100deg,#548cff,#865aff);padding:16px 23px;border-radius:12px;font-size:16px}
.filters{display:flex;gap:10px;flex-wrap:wrap;margin:25px 0}
.chip{background:#17243a;border:1px solid #34445f;padding:12px 17px;border-radius:30px}
.chip.active{background:#31599f;border-color:#76a5ff}
h2{margin-top:30px}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:15px}
.card{background:#142139;border:1px solid #263957;border-radius:15px;overflow:hidden;cursor:pointer;transition:.2s}
.card:hover{transform:translateY(-5px);border-color:#6b91ed}
.thumb{height:145px;display:grid;place-items:center;font-size:65px}
.c1{background:linear-gradient(135deg,#087d79,#18375c)}
.c2{background:linear-gradient(135deg,#773fbb,#25245a)}
.c3{background:linear-gradient(135deg,#b34b36,#45223e)}
.c4{background:linear-gradient(135deg,#2465b5,#15294a)}
.c5{background:linear-gradient(135deg,#b17b25,#512e28)}
.info{padding:14px;font-weight:bold}
.info small{display:block;color:#9eafca;margin-top:8px}
.modal{display:none;position:fixed;inset:0;background:#030711f5;z-index:10;padding:12px;align-items:center;justify-content:center}
.modal.show{display:flex}
.window{width:min(950px,100%);background:#111d31;border:1px solid #405578;border-radius:16px;overflow:hidden}
.top{display:flex;align-items:center;padding:13px 17px;gap:15px}
.top strong{font-size:20px}.top button{margin-left:auto;background:#354763;padding:10px 15px;border-radius:9px}
canvas{display:block;width:100%;height:auto;max-height:70vh;background:#07101e;touch-action:none}
.help{padding:12px;color:#c5d3e9;font-size:13px}
.actions{display:flex;gap:10px;padding:0 12px 12px}
.actions button{background:#30476c;padding:11px 15px;border-radius:9px}
footer{text-align:center;padding:30px;color:#8798b4}
@media(max-width:850px){.grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:520px){header{gap:12px}nav{width:100%;justify-content:center;order:3}.search{width:100%;margin:0}.hero{padding:25px 20px}.thumb{height:115px}}
</style>
</head>
<body>

<header>
<div class="logo">ARCADE <span>GO!</span></div>
<nav>
<a href="#home">Home</a>
<a href="#games">Games</a>
</nav>
<input class="search" id="search" placeholder="🔎 Zoek een game...">
</header>

<main id="home">
<section class="hero">
<h3 style="color:#28d6d1">JOUW GAMEPLEK</h3>
<h1>PLAY MORE.<br>HAVE FUN.</h1>
<p>Ontdek games, speel direct en verbeter je highscores!</p>
<button class="primary" onclick="document.getElementById('games').scrollIntoView({behavior:'smooth'})">ONTDEK GAMES ➜</button>
</section>

<div class="filters">
<button class="chip active" data-filter="all">🔥 Alles</button>
<button class="chip" data-filter="eigen">⭐ Eigen games</button>
<button class="chip" data-filter="actie">⚡ Actie</button>
<button class="chip" data-filter="race">🏎️ Race</button>
<button class="chip" data-filter="puzzel">🧩 Puzzel</button>
</div>

<section id="games">
<h2>🔥 Populaire games</h2>
<div class="grid" id="grid">

<div class="card" data-name="Neon Snake" data-cat="eigen actie" onclick="start('snake')">
<div class="thumb c1">🐍</div><div class="info">Neon Snake<small>⭐ Eigen game · Arcade</small></div>
</div>

<div class="card" data-name="Block Breaker" data-cat="eigen actie" onclick="start('blocks')">
<div class="thumb c2">🧱</div><div class="info">Block Breaker<small>⭐ Eigen game · Actie</small></div>
</div>

<div class="card" data-name="Neon Pong" data-cat="eigen actie" onclick="start('pong')">
<div class="thumb c3">🏓</div><div class="info">Neon Pong<small>⭐ Eigen game · 2 spelers</small></div>
</div>

<div class="card" data-name="Galaxy Clicker" data-cat="eigen puzzel" onclick="start('clicker')">
<div class="thumb c4">🌌</div><div class="info">Galaxy Clicker<small>⭐ Eigen game · Clicker</small></div>
</div>

<div class="card" data-name="Race Challenge" data-cat="eigen race" onclick="start('race')">
<div class="thumb c5">🏎️</div><div class="info">Race Challenge<small>⭐ Eigen game · Race</small></div>
</div>

</div>
<p id="empty" style="display:none;color:#aab8cf">Geen games gevonden.</p>
</section>
</main>

<footer>ARCADE GO! · PLAY YOUR WAY</footer>

<div class="modal" id="modal">
<div class="window">
<div class="top">
<strong id="title">Game</strong>
<button onclick="closeGame()">✕</button>
</div>
<canvas id="game" width="800" height="450"></canvas>
<div class="help" id="help"></div>
<div class="actions">
<button onclick="restart()">↻ Opnieuw</button>
<button onclick="closeGame()">Sluiten</button>
</div>
</div>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
const modal=document.getElementById("modal");
let mode="",s={},timer=0,keys={};

function closeGame(){
clearInterval(timer);
modal.classList.remove("show");
mode="";
}

function restart(){if(mode)start(mode)}

function start(name){
clearInterval(timer);
mode=name;
s={};
modal.classList.add("show");
canvas.onclick=null;

if(name==="snake"){
document.getElementById("title").textContent="🐍 Neon Snake";
document.getElementById("help").textContent="Pijltjes of WASD. Op mobiel kun je vegen.";
s.body=[{x:10,y:7},{x:9,y:7},{x:8,y:7}];
s.dir={x:1,y:0};s.next={x:1,y:0};
s.food={x:15,y:7};s.score=0;s.over=false;
timer=setInterval(snake,125);
drawSnake();
}

if(name==="blocks"){
document.getElementById("title").textContent="🧱 Block Breaker";
document.getElementById("help").textContent="Pijltjes of sleep je vinger om het balkje te bewegen.";
s.x=400;s.y=350;s.vx=4;s.vy=-4;s.p=350;s.score=0;
s.blocks=[];
for(let r=0;r<5;r++)for(let c=0;c<10;c++)
s.blocks.push({x:65+c*68,y:55+r*28,on:true,color:["#ff5ca8","#8b65ff","#399bff","#25d6b8","#ffc04d"][r]});
timer=setInterval(blocks,16);
}

if(name==="pong"){
document.getElementById("title").textContent="🏓 Neon Pong";
document.getElementById("help").textContent="Speler 1: W/S. Speler 2: pijltjes omhoog/omlaag.";
s.a=180;s.b=180;s.x=400;s.y=225;s.vx=5;s.vy=3;s.sa=0;s.sb=0;
timer=setInterval(pong,16);
}

if(name==="clicker"){
document.getElementById("title").textContent="🌌 Galaxy Clicker";
document.getElementById("help").textContent="Tik op de planeet om sterren te verdienen. Koop upgrades onderaan.";
s.coins=0;s.power=1;s.cost=25;
canvas.onclick=clicker;
clickerDraw();
}

if(name==="race"){
document.getElementById("title").textContent="🏎️ Race Challenge";
document.getElementById("help").textContent="Gebruik links/rechts of de pijltjes. Ontwijk de auto's!";
s.x=375;s.obstacles=[];s.score=0;s.over=false;s.frame=0;
timer=setInterval(race,25);
}
}

function background(){
ctx.fillStyle="#07101e";ctx.fillRect(0,0,800,450);
ctx.strokeStyle="#14243b";
for(let x=0;x<800;x+=40){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,450);ctx.stroke()}
}

function label(t,x,y,size=22,color="white",align="left"){
ctx.fillStyle=color;ctx.font="bold "+size+"px Arial";ctx.textAlign=align;ctx.fillText(t,x,y);
}

function snake(){
if(s.over)return;
s.dir=s.next;
let h={x:s.body[0].x+s.dir.x,y:s.body[0].y+s.dir.y};
if(h.x<0||h.x>=20||h.y<0||h.y>=11||s.body.some(p=>p.x===h.x&&p.y===h.y)){
s.over=true;drawSnake();return;
}
s.body.unshift(h);
if(h.x===s.food.x&&h.y===s.food.y){
s.score+=10;
s.food={x:Math.floor(Math.random()*20),y:Math.floor(Math.random()*11)};
}else s.body.pop();
drawSnake();
}

function drawSnake(){
background();
ctx.fillStyle="#0d2032";ctx.fillRect(100,50,600,330);
ctx.fillStyle="#ff5ca8";
ctx.beginPath();ctx.arc(115+s.food.x*30,65+s.food.y*30,10,0,7);ctx.fill();
s.body.forEach((p,i)=>{
ctx.fillStyle=i?"#20bfae":"#9bffdf";
ctx.beginPath();ctx.roundRect(102+p.x*30,52+p.y*30,26,26,7);ctx.fill();
});
label("SCORE "+s.score,110,35,18,"#9bffdf");
if(s.over)gameOver();
}

function gameOver(){
ctx.fillStyle="#000b";ctx.fillRect(100,100,600,230);
label("GAME OVER",400,205,42,"#ff6a9f","center");
label("Druk op Opnieuw",400,250,20,"white","center");
}

function blocks(){
background();
s.p=Math.max(0,Math.min(700,s.p));
if(keys.ArrowLeft)s.p-=8;
if(keys.ArrowRight)s.p+=8;
s.x+=s.vx;s.y+=s.vy;
if(s.x<9||s.x>791)s.vx*=-1;
if(s.y<9)s.vy*=-1;
if(s.y>405&&s.x>s.p&&s.x<s.p+100){s.vy=-Math.abs(s.vy);s.vx+=(s.x-s.p-50)*.04}
for(let b of s.blocks){
if(b.on){
ctx.fillStyle=b.color;ctx.fillRect(b.x,b.y,60,17);
if(s.x>b.x&&s.x<b.x+60&&s.y>b.y&&s.y<b.y+17){b.on=false;s.vy*=-1;s.score+=10}
}}
ctx.fillStyle="white";ctx.fillRect(s.p,415,100,12);
ctx.fillStyle="#36e5d1";ctx.beginPath();ctx.arc(s.x,s.y,9,0,7);ctx.fill();
label("SCORE "+s.score,20,30,18);
if(s.y>450||s.blocks.every(b=>!b.on)){
clearInterval(timer);
label(s.y>450?"GAME OVER":"GEWONNEN!",400,240,40,"#ff75b5","center");
}
}

function pong(){
background();
if(keys.KeyW)s.a-=7;if(keys.KeyS)s.a+=7;
if(keys.ArrowUp)s.b-=7;if(keys.ArrowDown)s.b+=7;
s.a=Math.max(0,Math.min(375,s.a));s.b=Math.max(0,Math.min(375,s.b));
s.x+=s.vx;s.y+=s.vy;
if(s.y<10||s.y>440)s.vy*=-1;
if(s.x<43&&s.y>s.a&&s.y<s.a+75){s.vx=Math.abs(s.vx);s.vy+=(s.y-s.a-37)*.06}
if(s.x>757&&s.y>s.b&&s.y<s.b+75){s.vx=-Math.abs(s.vx);s.vy+=(s.y-s.b-37)*.06}
if(s.x<0){s.sb++;s.x=400;s.y=225;s.vx=5}
if(s.x>800){s.sa++;s.x=400;s.y=225;s.vx=-5}
ctx.setLineDash([10,12]);ctx.strokeStyle="#526888";ctx.beginPath();ctx.moveTo(400,0);ctx.lineTo(400,450);ctx.stroke();ctx.setLineDash([]);
ctx.fillStyle="#59a6ff";ctx.fillRect(25,s.a,13,75);
ctx.fillStyle="#ff5ca8";ctx.fillRect(762,s.b,13,75);
ctx.fillStyle="white";ctx.beginPath();ctx.arc(s.x,s.y,10,0,7);ctx.fill();
label(s.sa+"       "+s.sb,400,40,28,"white","center");
}

function clickerDraw(){
background();
label("GALAXY CLICKER",400,65,32,"#9edcff","center");
label("⭐ "+s.coins+" sterren",400,115,27,"white","center");
let g=ctx.createRadialGradient(400,235,5,400,235,100);
g.addColorStop(0,"#fff4b0");g.addColorStop(.4,"#8b75ff");g.addColorStop(1,"#30216c");
ctx.fillStyle=g;ctx.beginPath();ctx.arc(400,235,90,0,7);ctx.fill();
label("TIK!",400,245,30,"white","center");
ctx.fillStyle="#263b5d";ctx.fillRect(270,360,260,55);
label("UPGRADE "+s.cost+" ⭐",400,394,19,"white","center");
label("Per tik: "+s.power,400,445,16,"#9edcff","center");
}

function clicker(e){
let r=canvas.getBoundingClientRect();
let x=(e.clientX-r.left)*800/r.width;
let y=(e.clientY-r.top)*450/r.height;
if(y>340&&x>260&&x<540&&s.coins>=s.cost){
s.coins-=s.cost;s.power++;s.cost=Math.ceil(s.cost*1.6);
}else if(y<340){s.coins+=s.power}
clickerDraw();
}

function race(){
background();
s.frame++;
if(keys.ArrowLeft)s.x-=7;
if(keys.ArrowRight)s.x+=7;
s.x=Math.max(100,Math.min(650,s.x));
if(s.frame%55===0)s.obstacles.push({x:130+Math.random()*500,y:-50});
s.obstacles.forEach(o=>o.y+=5);
s.obstacles=s.obstacles.filter(o=>o.y<480);
ctx.fillStyle="#25354a";ctx.fillRect(90,0,620,450);
ctx.strokeStyle="white";ctx.setLineDash([25,25]);
ctx.beginPath();ctx.moveTo(400,0);ctx.lineTo(400,450);ctx.stroke();ctx.setLineDash([]);
s.obstacles.forEach(o=>{
ctx.fillStyle="#ff5b73";ctx.fillRect(o.x,o.y,55,80);
if(o.y+70>350&&o.y<430&&Math.abs(o.x-s.x)<50){s.over=true}
});
ctx.fillStyle="#38d9d0";ctx.fillRect(s.x,350,48,80);
s.score++;
label("SCORE "+s.score,20,30,18);
if(s.over){clearInterval(timer);gameOver()}
}

document.addEventListener("keydown",e=>{
keys[e.code]=true;
if(mode==="snake"){
let d=s.dir;
if((e.code==="ArrowUp"||e.code==="KeyW")&&d.y!==1)s.next={x:0,y:-1};
if((e.code==="ArrowDown"||e.code==="KeyS")&&d.y!==-1)s.next={x:0,y:1};
if((e.code==="ArrowLeft"||e.code==="KeyA")&&d.x!==1)s.next={x:-1,y:0};
if((e.code==="ArrowRight"||e.code==="KeyD")&&d.x!==-1)s.next={x:1,y:0};
}
});
document.addEventListener("keyup",e=>keys[e.code]=false);

let touch=null;
canvas.addEventListener("touchstart",e=>{
let t=e.touches[0];touch={x:t.clientX,y:t.clientY};
},{passive:true});
canvas.addEventListener("touchend",e=>{
if(!touch)return;
let t=e.changedTouches[0],dx=t.clientX-touch.x,dy=t.clientY-touch.y;
if(mode==="snake"){
let d=s.dir;
if(Math.abs(dx)>Math.abs(dy)){
if(dx>0&&d.x!==-1)s.next={x:1,y:0};
if(dx<0&&d.x!==1)s.next={x:-1,y:0};
}else{
if(dy>0&&d.y!==-1)s.next={x:0,y:1};
if(dy<0&&d.y!==1)s.next={x:0,y:-1};
}
}
if(mode==="race"&&Math.abs(dx)>10)s.x+=dx>0?55:-55;
touch=null;
},{passive:true});

document.querySelectorAll(".chip").forEach(b=>{
b.onclick=()=>{
document.querySelectorAll(".chip").forEach(x=>x.classList.remove("active"));
b.classList.add("active");
filter();
};
});
let category="all";
function filter(){
let q=document.getElementById("search").value.toLowerCase();
let shown=0;
document.querySelectorAll(".chip").forEach(b=>{if(b.classList.contains("active"))category=b.dataset.filter});
document.querySelectorAll(".card").forEach(c=>{
let ok=c.dataset.name.toLowerCase().includes(q)&&(category==="all"||c.dataset.cat.split(" ").includes(category));
c.style.display=ok?"block":"none";
if(ok)shown++;
});
document.getElementById("empty").style.display=shown?"none":"block";
}
document.getElementById("search").addEventListener("input",filter);
</script>
</body>
</html>
