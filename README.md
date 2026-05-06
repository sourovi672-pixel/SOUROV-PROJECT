let game=document.getElementById("game");
let rocket=document.getElementById("rocket");

let score=0;
let playerHP=100;
let gameStarted=false;

let spawnInterval=null;
let shootInterval=null;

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

/* OPEN GAME (FIXED) */
function openGame(){
game.style.display="block";

/* reset bug safe */
setTimeout(()=>{
startGame();
},100);
}

/* MOVE SAFE */
function moveLeft(){
let l=rocket.offsetLeft;
if(l>10) rocket.style.left=(l-25)+"px";
}

function moveRight(){
let l=rocket.offsetLeft;
if(l<window.innerWidth-60) rocket.style.left=(l+25)+"px";
}

/* SHOOT (SAFE) */
function shoot(){
if(!gameStarted) return;

let b=document.createElement("div");
b.className="bullet";
b.style.left=(rocket.offsetLeft+15)+"px";
b.style.bottom="80px";
game.appendChild(b);

let move=setInterval(()=>{

b.style.bottom=(parseInt(b.style.bottom)+12)+"px";

/* REMOVE SAFE */
if(parseInt(b.style.bottom)>window.innerHeight){
b.remove();
clearInterval(move);
}

},20);
}

/* START GAME (FULL FIX) */
function startGame(){

gameStarted=true;

score=0;
playerHP=100;

updateHUD();

/* STOP OLD INTERVALS */
clearInterval(spawnInterval);
clearInterval(shootInterval);

/* SAFE NEW LOOP */
spawnInterval=setInterval(spawn,2000);
shootInterval=setInterval(shoot,500);
}

/* UFO SPAWN FIX */
function spawn(){

if(!gameStarted) return;

let u=document.createElement("img");
u.src="https://i.postimg.cc/Pr8Bxjrq/images.png";
u.className="ufo";

u.style.left=Math.random()*(window.innerWidth-50)+"px";
u.style.top="0px";

game.appendChild(u);

let fall=setInterval(()=>{

if(!gameStarted){
u.remove();
clearInterval(fall);
return;
}

u.style.top=(u.offsetTop+4)+"px";

/* collision simple safe */
let r1=u.getBoundingClientRect();
let r2=rocket.getBoundingClientRect();

if(!(r1.bottom<r2.top || r1.top>r2.bottom || r1.left>r2.right || r1.right<r2.left)){
playerHP-=10;
updateHUD();
u.remove();
clearInterval(fall);
}

/* out */
if(u.offsetTop>window.innerHeight){
u.remove();
clearInterval(fall);
}

},30);
}

/* HUD SAFE */
function updateHUD(){
document.getElementById("score").innerText=score;
document.getElementById("life").innerText=playerHP;

if(playerHP<=0){
gameOver();
}
}

/* GAME OVER FIX */
function gameOver(){

gameStarted=false;

clearInterval(spawnInterval);
clearInterval(shootInterval);

let div=document.createElement("div");
div.style="position:fixed;top:0;left:0;width:100%;height:100%;background:black;color:red;display:flex;justify-content:center;align-items:center;flex-direction:column;font-size:28px;z-index:999;";

div.innerHTML=`
💀 GAME OVER<br>
🏆 Score: ${score}<br><br>
<button onclick="location.reload()">RESTART</button>
`;

document.body.appendChild(div);
}
