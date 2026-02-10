<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Will You Be My Girlfriend?</title>
<style>
html,body{
  margin:0; padding:0; width:100%; height:100%;
  overflow:hidden; font-family:'Segoe UI',sans-serif;
  background:linear-gradient(135deg,#ffe6f0,#ffd6a5);
  display:flex; justify-content:center; align-items:center;
}
.card{
  width:100%; height:100%; display:flex; flex-direction:column;
  justify-content:center; align-items:center; position:relative; overflow:hidden;
  background:rgba(255,255,255,0.9); padding:30px; box-sizing:border-box;
}
/* Floating hearts */
.heart-bg{position:absolute; top:0; left:0; width:100%; height:100%; pointer-events:none; overflow:hidden;}
.heart-bg div{
  position:absolute; width:15px; height:15px;
  background:#f06292; transform:rotate(45deg);
  animation:floatHeart linear infinite; border-radius:3px;
}
@keyframes floatHeart{
  0%{transform:translateY(110vh) rotate(0deg);}
  100%{transform:translateY(-10vh) rotate(360deg);}
}
/* Stage */
h1{font-size:3em; text-align:center; color:#c2185b; margin:20px;}
p{font-size:1.2em; text-align:center; color:#6d1a3c;}
button{padding:16px 36px; border:none; border-radius:30px; font-size:20px; cursor:pointer; margin:10px;}
.yes{background:#c2185b;color:white;}
.no{background:#f48fb1;}
#stage2,#stage3,#stage4{display:none;}
.moveBg{animation:moveBg 0.8s;}
@keyframes moveBg{0%{background-position:center;}100%{background-position:top right;}}

/* Boy + Girl shapes */
.couple{
  width:200px; height:200px; position:relative;
}
.boy,.girl{
  position:absolute; bottom:0; width:40px; height:80px; background:#6a5acd;
  border-radius:10px;
}
.boy{left:50px; animation:boyMove 2s forwards;}
.girl{right:50px; background:#ff69b4; animation:girlMove 2s forwards;}
@keyframes boyMove{0%{left:-60px;}100%{left:50px;}}
@keyframes girlMove{0%{right:-60px;}100%{right:50px;}}

/* Ring */
.ring{
  width:20px; height:20px; border:3px solid gold; border-radius:50%;
  position:absolute; bottom:80px; left:60px; opacity:0; animation:ringAppear 1s forwards 2s;
}
@keyframes ringAppear{0%{opacity:0; transform:scale(0);}100%{opacity:1; transform:scale(1);}}

#finalMessage{
  font-size:3em; color:#c2185b; opacity:0;
  animation:fadeIn 2s forwards; margin-top:30px;
}
@keyframes fadeIn{0%{opacity:0; transform:scale(0.5);}100%{opacity:1; transform:scale(1);}}
</style>
</head>
<body>
<div class="card">

<div class="heart-bg" id="hearts"></div>

<!-- Stage 1 -->
<div id="stage1">
<h1>Will you be my girlfriend? 💖</h1>
<p>Follow your heart</p>
<button class="yes" onclick="yesClick()">YES 💕</button>
<button class="no" onmouseover="noHover()">NO 🙈</button>
</div>

<!-- Stage 2: Propose animation -->
<div id="stage2">
<div class="couple">
  <div class="boy"></div>
  <div class="girl"></div>
  <div class="ring"></div>
</div>
<p>The magical moment ✨</p>
</div>

<!-- Stage 3: Final message -->
<div id="stage3">
<p id="finalMessage">I love you forever ❤️</p>
<audio id="music" autoplay>
<source src="https://cdn.pixabay.com/audio/2022/10/03/audio_946c9c6b94.mp3" type="audio/mpeg">
</audio>
</div>

</div>

<script>
// floating hearts
for(let i=0;i<30;i++){
  let div=document.createElement("div");
  div.style.left=Math.random()*100+"%";
  div.style.animationDuration=5+Math.random()*5+"s";
  div.style.width=10+Math.random()*20+"px";
  div.style.height=10+Math.random()*20+"px";
  document.getElementById("hearts").appendChild(div);
}
// NO hover
function noHover(){document.body.classList.add("moveBg"); setTimeout(()=>document.body.classList.remove("moveBg"),800);}
// YES click
function yesClick(){
  document.getElementById("stage1").style.display="none";
  document.getElementById("stage2").style.display="block";
  setTimeout(()=>{
    document.getElementById("stage2").style.display="none";
    document.getElementById("stage3").style.display="block";
    document.getElementById("music").play();
  },4000);
}
</script>

</body>
</html>
