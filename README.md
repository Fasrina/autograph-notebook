# autograph-notebook
An online autograph notebook for my friends to write messages and memories.
<!DOCTYPE html>
<html>
<head>

<title>Fasrina's Scrapbook</title>

<link href="https://fonts.googleapis.com/css2?family=Patrick+Hand&family=Indie+Flower&display=swap" rel="stylesheet">

<style>

body{
background:#ffe8f0;
font-family:'Indie Flower',cursive;
text-align:center;
margin:0;
}

h1{
font-size:40px;
margin-top:20px;
}

.book{
width:90%;
max-width:750px;
margin:auto;
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 10px 25px rgba(0,0,0,0.2);
}

.page{
background:white;
padding:20px;
border-radius:10px;
margin-bottom:25px;

background-image: repeating-linear-gradient(
white,
white 30px,
#d0e4ff 31px
);
}

input,textarea{
width:80%;
padding:10px;
margin:10px;
border-radius:8px;
border:1px solid #bbb;
font-size:18px;
font-family:'Patrick Hand',cursive;
}

button{
padding:10px 20px;
border:none;
background:#ff6fa0;
color:white;
border-radius:8px;
cursor:pointer;
margin:5px;
font-size:16px;
}

button:hover{
background:#ff4c86;
}

canvas{
border:1px solid #ccc;
border-radius:5px;
background:white;
}

.entry{
background:#fff7cc;
padding:15px;
margin:15px;
border-radius:10px;
}

.polaroid{
background:white;
padding:10px;
width:140px;
box-shadow:0 5px 10px rgba(0,0,0,0.2);
margin:auto;
}

.polaroid img{
width:120px;
}

.signature{
width:120px;
}

</style>

</head>

<body>

<h1>📓 Fasrina's Digital Scrapbook</h1>

<p>Leave a memory before you go 💛</p>

<div class="book">

<div class="page">

<input id="name" placeholder="Your name"><br>

<textarea id="message" rows="4" placeholder="Write your message"></textarea><br>

<input type="file" id="photo"><br>

<p>✍️ Draw your signature</p>

<canvas id="signature" width="300" height="100"></canvas><br>

<button onclick="clearSignature()">Clear Signature</button>

<br>

<button onclick="addEntry()">Sign Notebook</button>

<button onclick="sharePage()">Share With Friends</button>

</div>

<h2>📖 Autographs</h2>

<div id="entries"></div>

</div>

<script>

let canvas=document.getElementById("signature")
let ctx=canvas.getContext("2d")

let drawing=false

canvas.addEventListener("mousedown",start)
canvas.addEventListener("mouseup",stop)
canvas.addEventListener("mousemove",draw)

canvas.addEventListener("touchstart",start)
canvas.addEventListener("touchend",stop)
canvas.addEventListener("touchmove",draw)

function start(e){
drawing=true
draw(e)
}

function stop(){
drawing=false
ctx.beginPath()
}

function draw(e){

if(!drawing)return

let rect=canvas.getBoundingClientRect()

let x=(e.touches?e.touches[0].clientX:e.clientX)-rect.left
let y=(e.touches?e.touches[0].clientY:e.clientY)-rect.top

ctx.lineWidth=2
ctx.lineCap="round"
ctx.strokeStyle="black"

ctx.lineTo(x,y)
ctx.stroke()
ctx.beginPath()
ctx.moveTo(x,y)

}

function clearSignature(){
ctx.clearRect(0,0,canvas.width,canvas.height)
}

function addEntry(){

let name=document.getElementById("name").value
let message=document.getElementById("message").value
let photo=document.getElementById("photo").files[0]

if(name==""||message==""){
alert("Please write your name and message")
return
}

let reader=new FileReader()

reader.onload=function(){

let signature=canvas.toDataURL()

let entry=document.createElement("div")

entry.className="entry"

entry.innerHTML=
"<b>"+name+"</b><br>"+
message+"<br>"+
"<div class='polaroid'><img src='"+reader.result+"'></div>"+
"<br><img class='signature' src='"+signature+"'>"

document.getElementById("entries").appendChild(entry)

}

if(photo){
reader.readAsDataURL(photo)
}else{
reader.onload()
}

}

function sharePage(){

if(navigator.share){
navigator.share({
title:"Fasrina's Scrapbook",
text:"Write in my digital autograph notebook!",
url:window.location.href
})
}else{

alert("Copy this link and send to friends:\n"+window.location.href)

}

}

</script>

</body>

</html>
