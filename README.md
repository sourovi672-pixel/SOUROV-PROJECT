<!DOCTYPE html>
<html>
<head>
<title>🔥 SOUROV AURA PAGE+GAME</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- FIREBASE -->
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-database.js"></script>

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
z-index:2;
}
#rocket img{width:100%;height:100%;}

/* UFO */
.ufo,.boss{
position:absolute;
width:40px;
height:40px;
z-index:2;
}

/* BULLET */
.bullet{
width:5px;
height:15px;
background:yellow;
position:absolute;
z-index:2;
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

/* LEADERBOARD */
#leaderboard{
position:fixed;
right:10px;
top:60px;
background:rgba(0,0,0,0.6);
padding:10px;
border-radius:10px;
width:140px;
font-size:12px;
z-index:10;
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
<button onclick="openGame()" style="background:lime;">🎮 ENTER GAME</button>
</div>
</div>

<div id="profile" class="page">
<div class="card">
<h2>👤 Profile</h2>
<img src="https://i.postimg.cc/FRjSP1hD/653712939-944444041866038-5160397991737255450-n.jpg"
style="width:120px;height:120px;border-radius:50%;border:3px solid cyan;">
<p>Sourov</p>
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

<div id="controls">
<button ontouchstart="moveLeft()">⬅️</button>
<button ontouchstart="moveRight()">➡️</button>
<button ontouchstart="shoot()">🔫</button>
</div>

<div id="leaderboard">🏆 Loading...</div>

</div>

<script>

/* FIREBASE INIT */
const firebaseConfig = {
apiKey:"YOUR_API_KEY",
authDomain:"YOUR_AUTH_DOMAIN",
databaseURL:"YOUR_DATABASE_URL",
projectId:"YOUR_PROJECT_ID",
storageBucket:"YOUR_BUCKET",
messagingSenderId:"YOUR_ID",
appId:"YOUR_APP"
};

firebase.initializeApp(firebaseConfig);
const db=firebase.database();

/* VARIABLES */
let game=document.getElementById("game");
let rocket=document.getElementById("rocket");

let score=0;
let playerHP=100;
let gameStarted=false;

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

/* GAME OPEN */
function openGame(){
game.style.display="block";
startGame();
}

/* MOVE */
function moveLeft(){
let l=rocket.offsetLeft;
if(l>0) rocket.style.left=(l-25)+"px";
}
function moveRight(){
let l=rocket.offsetLeft;
if(l<window.innerWidth-50) rocket.style.left=(l+25)+"px";
}

/* SHOOT */
function shoot(){
let b=document.createElement("div");
b.className="bullet";
b.style.left=(rocket.offsetLeft+15)+"px";
b.style.bottom="80px";
game.appendChild(b);

let move=setInterval(()=>{
b.style.bottom=(parseInt(b.style.bottom)+12)+"px";

if(parseInt(b.style.bottom)>window.innerHeight){
b.remove(); clearInterval(move);
}
},20);
}

/* START */
function startGame(){
gameStarted=true;
score=0;
playerHP=100;
updateHUD();
spawn();
setInterval(shoot,500);
}

/* UFO */
function spawn(){
setInterval(()=>{

let u=document.createElement("img");
u.src="https://i.postimg.cc/Pr8Bxjrq/images.png";
u.className="ufo";

u.style.left=Math.random()*(window.innerWidth-40)+"px";
u.style.top="0px";
game.appendChild(u);

let fall=setInterval(()=>{
u.style.top=(u.offsetTop+4)+"px";

if(u.offsetTop>window.innerHeight){
u.remove(); clearInterval(fall);
}
},30);

},2000);
}

/* HUD */
function updateHUD(){
document.getElementById("score").innerText=score;
document.getElementById("life").innerText=playerHP;

if(score>0){
saveScore();
}
}

/* SAVE SCORE */
function saveScore(){

let name="Sourov";

db.ref("scores").push({
name:name,
score:score
});

loadLeaderboard();
}

/* LEADERBOARD */
function loadLeaderboard(){

db.ref("scores")
.orderByChild("score")
.limitToLast(5)
.on("value",(snap)=>{

let data=snap.val();
let arr=[];

for(let id in data){
arr.push(data[id]);
}

arr.sort((a,b)=>b.score-a.score);

let html="🏆 TOP<br>";

arr.forEach(p=>{
html+=`🔥 ${p.name} : ${p.score}<br>`;
});

document.getElementById("leaderboard").innerHTML=html;

});
}

loadLeaderboard();

</script>

</body>
</html>
