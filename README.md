<!DOCTYPE html>
<html>
<head>
<title>🔥 SOUROV AURA PAGE+GAME</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
margin:0;
font-family:Arial;
background:#020617;
color:white;
max-width:420px;
margin:auto;
}

/* LOGIN */
#loginPage{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
}

.box{
background:rgba(255,255,255,0.06);
padding:30px;
border-radius:20px;
text-align:center;
}

input{
padding:10px;
margin:8px;
width:220px;
border:none;
border-radius:10px;
}

button{
padding:10px 18px;
border:none;
border-radius:10px;
background:cyan;
font-weight:bold;
cursor:pointer;
}

/* DASHBOARD */
#dashboard{display:none;}

header{
text-align:center;
padding:15px;
background:#111827;
}

nav{display:flex;}

nav button{
flex:1;
padding:10px;
border:none;
background:#111827;
color:white;
}

.page{display:none;padding:15px;}
.active{display:block;}

.card{
background:rgba(255,255,255,0.05);
margin:10px;
padding:20px;
border-radius:15px;
text-align:center;
}

/* GAME */
#game{
display:none;
position:fixed;
top:0;left:0;
width:100%;height:100%;
background:black;
overflow:hidden;
}

/* HUD */
#hud{
position:fixed;
top:10px;
left:10px;
z-index:10;
font-size:14px;
}

/* ROCKET */
#rocket{
width:40px;
height:60px;
position:absolute;
bottom:20px;
left:45%;
}

#rocket img{width:40px;height:60px;}

/* UFO */
.ufo{
width:40px;
height:40px;
position:absolute;
}

/* BOSS */
.boss{
width:70px;
height:70px;
position:absolute;
}

/* BULLET */
.bullet{
width:5px;
height:15px;
background:yellow;
position:absolute;
}

/* CONTROLS */
#controls{
position:fixed;
bottom:10px;
width:100%;
display:flex;
justify-content:space-around;
z-index:20;
}

#controls button{
padding:12px;
font-size:18px;
border:none;
border-radius:10px;
background:rgba(0,255,255,0.3);
color:white;
}
</style>
</head>

<body>

<!-- LOGIN -->
<div id="loginPage">
<div class="box">
<h2>⚡ LOGIN</h2>
<input id="user" placeholder="Username">
<input id="pass" type="password" placeholder="Password">
<button onclick="login()">ENTER 🚀</button>
</div>
</div>

<!-- DASHBOARD -->
<div id="dashboard">

<header>🔥 SOUROV GOD AURA APP</header>

<nav>
<button onclick="show('home')">Home</button>
<button onclick="show('profile')">Profile</button>
<button onclick="show('portfolio')">Portfolio</button>
</nav>

<div id="home" class="page active">
<div class="card">
<h2>Welcome Boss 😎</h2>

<button onclick="openGame()" style="background:lime;">
🎮 ENTER GAME
</button>

</div>
</div>

<div id="profile" class="page">
<div class="card">

<h2>👤 Profile</h2>

<img src="https://i.postimg.cc/FRjSP1hD/653712939-944444041866038-5160397991737255450-n.jpg"
style="width:120px;height:120px;border-radius:50%;border:3px solid cyan;">

<p>Sourov</p>

<a href="https://www.facebook.com/so.ur.ov.922939" style="color:cyan;">Facebook</a><br><br>
<a href="https://www.youtube.com/@souroviislam555" style="color:cyan;">YouTube</a>

</div>
</div>

<div id="portfolio" class="page">
<div class="card">
<p>🎮 Game Dev</p>
<p>🌐 Web Dev</p>
</div>
</div>

</div>

<!-- GAME -->
<div id="game">

<div id="hud">
🏆 Score: <span id="score">0</span> |
❤️ HP: <span id="life">100</span>
</div>

<div id="rocket">
<img src="https://i.postimg.cc/VknDyssr/images.jpg">
</div>

<!-- MOBILE CONTROL -->
<div id="controls">
<button ontouchstart="moveLeft()">⬅️</button>
<button ontouchstart="moveRight()">➡️</button>
<button ontouchstart="shoot()">🔫</button>
</div>

</div>

<script>

let game=document.getElementById("game");
let rocket=document.getElementById("rocket");

let score=0;
let playerHP=100;
let bossHP=100;

let gameStarted=false;
let bossActive=false;

/* LOGIN */
function login(){
if(user.value==="sourov" && pass.value==="sourov"){
loginPage.style.display="none";
dashboard.style.display="block";
}
}

/* NAV */
function show(id){
document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
document.getElementById(id).classList.add("active");
}

/* OPEN GAME */
function openGame(){
game.style.display="block";
startGame();
}

/* MOBILE MOVE */
function moveLeft(){
let l=rocket.offsetLeft;
if(l>0) rocket.style.left=(l-25)+"px";
}
function moveRight(){
let l=rocket.offsetLeft;
if(l<window.innerWidth-40) rocket.style.left=(l+25)+"px";
}

/* DOUBLE FIRE */
function shoot(){
if(!gameStarted) return;

for(let i=0;i<2;i++){
let b=document.createElement("div");
b.className="bullet";

b.style.left=(rocket.offsetLeft+(i?25:10))+"px";
b.style.bottom="80px";

game.appendChild(b);

let move=setInterval(()=>{
b.style.bottom=(parseInt(b.style.bottom)+12)+"px";

document.querySelectorAll(".ufo").forEach(u=>{
if(collide(b,u)){
u.remove(); b.remove();
score++; updateHUD();
}
});

document.querySelectorAll(".boss").forEach(boss=>{
if(collide(b,boss)){
b.remove();
bossHP-=2;
if(bossHP<=0){
boss.remove();
score+=20;
bossActive=false;
updateHUD();
}
}
});

if(parseInt(b.style.bottom)>window.innerHeight){
b.remove(); clearInterval(move);
}
},20);
}
}

/* DAMAGE */
function damage(d=10){
playerHP-=d;
updateHUD();
if(playerHP<=0) gameOver();
}

/* HUD */
function updateHUD(){
scoreEl.innerText=score;
life.innerText=playerHP;
}

/* SPAWN */
function spawn(){
let wave=1;

setInterval(()=>{
if(!gameStarted) return;

if(!bossActive){

for(let i=0;i<wave;i++){
let u=document.createElement("img");
u.src="https://i.postimg.cc/Pr8Bxjrq/images.png";
u.className="ufo";

u.style.left=Math.random()*300+"px";
u.style.top="0px";
game.appendChild(u);

let fall=setInterval(()=>{
u.style.top=(u.offsetTop+4)+"px";

if(collide(u,rocket)){
damage(); u.remove(); clearInterval(fall);
}

if(u.offsetTop>600){
u.remove(); clearInterval(fall);
}
},30);
}

wave++;

if(wave>5) spawnBoss();
}

},2000);
}

/* BOSS */
function spawnBoss(){
bossActive=true;
bossHP=100;

let boss=document.createElement("img");
boss.src="https://i.postimg.cc/Pr8Bxjrq/images.png";
boss.className="boss";
boss.style.left="120px";
boss.style.top="0px";
game.appendChild(boss);

let ai=setInterval(()=>{
if(!bossActive){clearInterval(ai);return;}

let rx=rocket.offsetLeft;
let bx=boss.offsetLeft;

if(rx>bx) boss.style.left=(bx+2)+"px";
if(rx<bx) boss.style.left=(bx-2)+"px";

boss.style.top=(boss.offsetTop+1)+"px";

if(collide(boss,rocket)) damage(20);

},30);
}

/* COLLISION */
function collide(a,b){
let r1=a.getBoundingClientRect();
let r2=b.getBoundingClientRect();
return !(r1.top>r2.bottom||r1.bottom<r2.top||r1.left>r2.right||r1.right<r2.left);
}

/* GAME OVER */
function gameOver(){
gameStarted=false;

document.body.innerHTML+=`
<div style="position:fixed;top:0;left:0;width:100%;height:100%;
background:black;color:red;display:flex;flex-direction:column;
justify-content:center;align-items:center;font-size:28px;">
💀 GAME OVER<br>
🏆 Score: ${score}<br><br>
<button onclick="location.reload()">RESTART</button>
</div>`;
}

/* START */
function startGame(){
gameStarted=true;
score=0;
playerHP=100;
updateHUD();
spawn();
setInterval(shoot,400);
}

</script>

</body>
</html>
