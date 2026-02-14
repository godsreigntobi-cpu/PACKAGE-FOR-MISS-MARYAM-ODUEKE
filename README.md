# PACKAGE-FOR-MISS-MARYAM-ODUEKE
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>A Message...</title>

<style>
body{
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
font-family:Arial;
text-align:center;
overflow:hidden;
background:black;
color:white;
}

/* Movie intro */
.intro{
font-size:28px;
animation:fade 3s ease-in-out infinite alternate;
}

@keyframes fade{
from{opacity:0.2;}
to{opacity:1;}
}

/* Phone notification */
.notification{
position:absolute;
top:30px;
background:white;
color:black;
padding:15px 25px;
border-radius:12px;
box-shadow:0 5px 20px rgba(0,0,0,0.3);
animation:slideDown 1s forwards;
}

@keyframes slideDown{
from{transform:translateY(-100px);}
to{transform:translateY(0);}
}

/* Romantic */
.romantic{
background:linear-gradient(135deg,#ff9a9e,#fad0c4);
color:black;
}

/* Hearts */
.heart{
position:absolute;
color:#ff4d6d;
font-size:20px;
animation:float 7s linear infinite;
}

@keyframes float{
0%{transform:translateY(100vh);}
100%{transform:translateY(-10vh);}
}

.container{
background:white;
padding:40px;
border-radius:20px;
max-width:420px;
box-shadow:0 10px 30px rgba(0,0,0,0.2);
}

button{
padding:12px 25px;
font-size:16px;
border:none;
border-radius:12px;
cursor:pointer;
margin-top:15px;
background:#ff4d6d;
color:white;
}

/* Envelope */
.envelope{
font-size:60px;
cursor:pointer;
}
</style>
</head>

<body>

<div class="intro">
🎬 Loading Special Message...
</div>

<script>

/* ===== Movie Intro ===== */
setTimeout(showNotification,3000);


/* ===== Fake Phone Notification ===== */
function showNotification(){
document.body.innerHTML=`
<div class="notification">
📩 New Message From Toby
<br><br>
<button onclick="showApology()">Open</button>
</div>`;
}


/* ===== First Apology ===== */
function showApology(){
document.body.innerHTML=`
<div class="container">
<h1>Maryam ❤️</h1>
<p>
I want to start by saying I'm truly sorry.  
You mean so much to me and I regret hurting you.
</p>
<button onclick="startHack()">Continue</button>
</div>`;
}


/* ===== Fake Hack ===== */
function startHack(){
document.body.style.background="black";
document.body.style.color="#00ff00";
document.body.innerHTML="<h1 id='hack'></h1>";

let lines=[
"ACCESSING DEVICE...",
"DOWNLOADING MEMORIES...",
"SCANNING HEART STATUS...",
"ERROR...",
"JUST KIDDING..."
];

let i=0;

function type(){
if(i<lines.length){
document.getElementById("hack").innerHTML+=lines[i]+"<br>";
i++;
setTimeout(type,1000);
}else{
setTimeout(showEnvelope,1500);
}
}

type();
}


/* ===== Envelope Letter ===== */
function showEnvelope(){
document.body.className="romantic";
document.body.innerHTML=`
<div class="container">
<div class="envelope" onclick="openLetter()">💌</div>
<p>Tap the envelope</p>
</div>`;
startHearts();
}


/* Hearts */
function startHearts(){
setInterval(()=>{
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="💖";
heart.style.left=Math.random()*100+"vw";
document.body.appendChild(heart);
setTimeout(()=>heart.remove(),7000);
},400);
}


/* ===== Open Letter ===== */
function openLetter(){
document.querySelector(".container").innerHTML=`
<h1 id="title"></h1>
<p id="msg"></p>

<input type="file" id="musicUpload" accept="audio/*">
<br>
<button onclick="playMusic()">Play Your Song 🎵</button>

<div id="buttons" style="display:none;">
<button onclick="accepted()">Yes ❤️</button>
<button onclick="needTime()">I Need Time 🥺</button>
</div>
`;

typeLetter();
}


/* ===== Upload Song ===== */
let audio;

function playMusic(){
let file=document.getElementById("musicUpload").files[0];
if(file){
audio=new Audio(URL.createObjectURL(file));
audio.loop=true;
audio.play();
}
}


/* ===== Typing Letter ===== */
let title="Maryam ❤️";
let message="Okay… you're not hacked 🥹. I just needed your attention. I’m deeply sorry for my mistakes. You are truly special to me and losing you would hurt me deeply.";

let i=0;
let j=0;

function typeLetter(){

function typeTitle(){
if(i<title.length){
document.getElementById("title").innerHTML+=title.charAt(i);
i++;
setTimeout(typeTitle,70);
}else{
typeMsg();
}
}

function typeMsg(){
if(j<message.length){
document.getElementById("msg").innerHTML+=message.charAt(j);
j++;
setTimeout(typeMsg,35);
}else{
askAccept();
}
}

typeTitle();
}


/* ===== Ask Acceptance ===== */
function askAccept(){
setTimeout(()=>{
document.getElementById("msg").innerHTML+="<br><br>Is my apology accepted? 🥹";
document.getElementById("buttons").style.display="block";
},1500);
}


/* ===== Endings ===== */
function accepted(){
document.body.innerHTML=`
<div class="container">
<h1>Thank You Maryam ❤️</h1>
<p>You just made me very happy 🥹</p>
</div>`;
}

function needTime(){
document.body.innerHTML=`
<div class="container">
<h1>I Understand ❤️</h1>
<p>Take your time. I will be here.</p>
</div>`;
}

</script>

</body>
</html>
