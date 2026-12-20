

<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Pannang ❤️</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}

body{
 min-height:100vh;overflow:hidden;
 display:flex;align-items:center;justify-content:center;
 font-family:Georgia,serif;
 background:radial-gradient(circle,#58152c,#16050d 75%);
 color:white
}

.stars{position:fixed;inset:0;pointer-events:none}
.star{
 position:absolute;width:3px;height:3px;border-radius:50%;
 background:#ffc5d5;animation:twinkle 2s infinite alternate
}
@keyframes twinkle{from{opacity:.2}to{opacity:1}}

.music-btn{
 position:fixed;top:20px;right:20px;z-index:50;
 border:1px solid #ff9db9;border-radius:30px;
 padding:10px 15px;background:#6b1839;
 color:white;cursor:pointer
}

.main{text-align:center;z-index:2}
.subtitle{
 color:#ffb6ca;letter-spacing:4px;
 font-size:12px;margin-bottom:45px
}

.envelope{
 position:relative;width:290px;height:190px;
 cursor:pointer;perspective:900px;
 filter:drop-shadow(0 10px 30px #ff477b55)
}
.body{position:absolute;inset:0;background:#e84d78;border-radius:7px}
.left{
 position:absolute;inset:0;background:#fa7396;
 clip-path:polygon(0 0,50% 55%,0 100%);z-index:3
}
.right{
 position:absolute;inset:0;background:#d93668;
 clip-path:polygon(100% 0,50% 55%,100% 100%);z-index:3
}
.bottom{
 position:absolute;inset:0;background:#ff8eaa;
 clip-path:polygon(0 100%,50% 45%,100% 100%);z-index:4
}
.flap{
 position:absolute;inset:0;background:#ffacc1;
 clip-path:polygon(0 0,100% 0,50% 60%);
 transform-origin:top;transition:transform .9s ease;z-index:5
}
.seal{
 position:absolute;top:48%;left:50%;
 transform:translate(-50%,-50%);font-size:30px;
 z-index:6;transition:opacity .3s
}
.envelope.open .flap{transform:rotateX(180deg)}
.envelope.open .seal{opacity:0}

.hint{
 margin-top:35px;color:#ffc4d5;font-size:12px;
 letter-spacing:3px;animation:pulse 1.8s infinite
}
@keyframes pulse{50%{opacity:.4}}

.letter-screen{
 position:fixed;inset:0;z-index:10;
 background:#180711;display:flex;
 align-items:center;justify-content:center;padding:20px;
 opacity:0;visibility:hidden;
 transition:opacity .5s,visibility .5s
}
.letter-screen.show{opacity:1;visibility:visible}

.paper{
 width:100%;max-width:430px;max-height:85vh;
 overflow-y:auto;padding:35px 27px;border-radius:12px;
 color:#632039;background:linear-gradient(145deg,#fff4f5,#ffdce5);
 box-shadow:0 0 50px #ff5c8b44;
 transform:scale(.15);
 transition:transform .85s cubic-bezier(.2,.8,.2,1)
}
.letter-screen.show .paper{transform:scale(1)}
.paper h1{
 text-align:center;font-size:27px;color:#d73568;margin-bottom:25px
}
.message{
 font-size:16px;line-height:2;white-space:pre-line;min-height:100px
}
.signature{text-align:right;margin-top:30px;color:#d73568;font-size:17px}
.heart{text-align:center;margin-top:20px;font-size:25px}

.close,.finish{
 display:block;margin:20px auto 0;padding:11px 25px;
 background:#df4774;border:none;border-radius:25px;
 color:white;cursor:pointer
}
.finish{display:none;background:#a91f50}

.floating-heart{
 position:fixed;bottom:-30px;z-index:20;
 pointer-events:none;color:#ff7099;
 animation:floatUp 5s linear forwards;
 text-shadow:0 0 12px #ff477b
}
@keyframes floatUp{
 0%{transform:translateY(0) rotate(0) scale(.7);opacity:0}
 15%{opacity:1}
 100%{transform:translateY(-110vh) rotate(40deg) scale(1.5);opacity:0}
}

.final-screen{
 position:fixed;inset:0;z-index:40;
 display:flex;flex-direction:column;
 align-items:center;justify-content:center;
 text-align:center;padding:25px;
 background:radial-gradient(circle,#7d173d,#16050d 80%);
 opacity:0;visibility:hidden;transition:.8s
}
.final-screen.show{opacity:1;visibility:visible}
.final-heart{font-size:75px;animation:heartbeat 1.2s infinite}
@keyframes heartbeat{0%,100%{transform:scale(1)}50%{transform:scale(1.2)}}
.final-screen h1{
 color:#ffb5cc;font-size:clamp(27px,7vw,42px);
 margin-top:25px;text-shadow:0 0 20px #ff477b
}
.final-screen p{color:#ffdce7;margin-top:20px;line-height:1.8;font-size:16px}
</style>
</head>

<body>

<div class="stars" id="stars"></div>

<audio id="music" src="music.mp3" loop preload="auto"></audio>
<button class="music-btn" id="musicBtn">♫ Music OFF</button>

<div class="main">
 <div class="subtitle">A SPECIAL LETTER FOR YOU</div>
 <div class="envelope" id="envelope">
  <div class="body"></div>
  <div class="left"></div>
  <div class="right"></div>
  <div class="bottom"></div>
  <div class="flap"></div>
  <div class="seal">❤️</div>
 </div>
 <div class="hint">TAP TO OPEN</div>
</div>

<div class="letter-screen" id="letterScreen">
 <div class="paper">
  <h1>Dear พะแนง ❤️</h1>
  <div class="message" id="message"></div>
  <div class="signature">With love,<br>ตั้น ❤️</div>
  <div class="heart">♥ ♥ ♥</div>
  <button class="finish" id="finish">One last thing... ❤️</button>
  <button class="close" id="close">Close</button>
 </div>
</div>

<div class="final-screen" id="finalScreen">
 <div class="final-heart">❤️</div>
 <h1>I LOVE YOU, PANNANG</h1>
 <p>
  You're my favourite person.<br>
  Thank you for being in my life.
  <br><br>— ตั้น ❤️
 </p>
</div>

<script>
/* STARS */
const stars=document.getElementById("stars");
for(let i=0;i<90;i++){
 const star=document.createElement("div");
 star.className="star";
 star.style.left=Math.random()*100+"%";
 star.style.top=Math.random()*100+"%";
 star.style.animationDelay=Math.random()*2+"s";
 stars.appendChild(star);
}

/* FLOATING HEARTS */
function createHeart(){
 const heart=document.createElement("div");
 heart.className="floating-heart";
 heart.textContent=["❤️","💕","💗","💖"][Math.floor(Math.random()*4)];
 heart.style.left=Math.random()*100+"vw";
 heart.style.fontSize=(14+Math.random()*22)+"px";
 heart.style.animationDuration=(4+Math.random()*3)+"s";
 document.body.appendChild(heart);
 setTimeout(()=>heart.remove(),7000);
}
let heartTimer=null;
function startHearts(){
 if(heartTimer)return;
 createHeart();
 heartTimer=setInterval(createHeart,450);
}

/* MUSIC */
const music=document.getElementById("music");
const musicBtn=document.getElementById("musicBtn");
let musicOn=false;

async function toggleMusic(){
 if(musicOn){
  music.pause();
  musicOn=false;
  musicBtn.textContent="♫ Music OFF";
 }else{
  try{
   await music.play();
   musicOn=true;
   musicBtn.textContent="♫ Music ON";
  }catch(error){
   musicBtn.textContent="♫ Tap to retry";
  }
 }
}
musicBtn.addEventListener("click",toggleMusic);

/* LETTER */
const envelope=document.getElementById("envelope");
const screen=document.getElementById("letterScreen");
const message=document.getElementById("message");
const finish=document.getElementById("finish");

const text=`ขอบคุณที่เข้ามาในชีวิต
และทำให้วันธรรมดาของผมมีสีสันขึ้นมาอีกครั้ง

ขอโทษนะที่บางครั้งไม่ได้เป็นฝ่ายทักไปก่อน
ไม่ใช่ว่าไม่อยากคุยนะ แต่บางทีผมก็ไม่รู้ว่าจะเริ่มต้นบทสนทนายังไงดี 555

แล้วก็ขอโทษที่เราอาจจะไม่ได้โทรคุยกันบ่อย ๆ
เพราะบางครั้งเราต่างก็มีธุระและเวลาที่ไม่ตรงกัน

แต่ถึงจะไม่ได้คุยกันตลอดเวลา
ก็ไม่ได้แปลว่าผมจะคิดถึงเธอน้อยลงเลยนะ

ผมอาจจะไม่ใช่คนที่พูดเก่ง
หรือแสดงความรู้สึกเก่งที่สุด
แต่ผมอยากให้เธอรู้ว่า
ทุกครั้งที่ได้คุย ได้เห็นรอยยิ้ม
หรือแม้แต่ได้รับข้อความเล็ก ๆ จากเธอ
มันทำให้วันของผมดีขึ้นมากจริง ๆ

ขอบคุณที่เป็นตัวเอง
ขอบคุณที่เข้ามาเป็นความสุขเล็ก ๆ
ในทุก ๆ วันของผม

สุดท้ายนี้...

รักนะ ❤️`;

let opened=false;
let typingTimer=null;

envelope.addEventListener("click",async()=>{
 if(opened)return;
 opened=true;
 envelope.classList.add("open");
 startHearts();

 if(!musicOn){
  try{
   await music.play();
   musicOn=true;
   musicBtn.textContent="♫ Music ON";
  }catch(error){
   musicBtn.textContent="♫ Tap to play";
  }
 }

 setTimeout(()=>{
  screen.classList.add("show");
  let i=0;
  const chars=[...text];

  function type(){
   if(i<chars.length){
    message.textContent+=chars[i++];
    typingTimer=setTimeout(type,32);
   }else{
    finish.style.display="block";
   }
  }
  type();
 },900);
});

/* FINAL SURPRISE */
finish.addEventListener("click",()=>{
 document.getElementById("finalScreen").classList.add("show");
 for(let i=0;i<15;i++)setTimeout(createHeart,i*100);
});

/* CLOSE */
document.getElementById("close").addEventListener("click",()=>{
 screen.classList.remove("show");
 document.getElementById("finalScreen").classList.remove("show");
 clearTimeout(typingTimer);

 setTimeout(()=>{
  envelope.classList.remove("open");
  message.textContent="";
  finish.style.display="none";
  opened=false;
 },500);
});
</script>
</body>
</html>
