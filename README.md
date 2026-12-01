# 00
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#fff8f5">
<title>生日刮刮乐</title>
<style>
*{box-sizing:border-box}
body{
margin:0;
min-height:100vh;
background:radial-gradient(circle at top,#fff 0,#fff8f5 58%,#fce9e6 100%);
font-family:-apple-system,BlinkMacSystemFont,"PingFang SC",sans-serif;
color:#74574f;
display:flex;
justify-content:center;
padding:30px 16px 40px
}
.wrap{width:min(100%,720px);text-align:center}
.tag{font-size:12px;letter-spacing:3px;color:#c18d87;margin:8px 0 12px}
.title{font-family:Georgia,serif;font-size:clamp(28px,7vw,42px);font-weight:600;margin:0 0 8px;color:#89665d}
.sub{font-size:14px;color:#ad8a82;margin:0 0 22px}
.card{
position:relative;
width:100%;
aspect-ratio:4/3;
overflow:hidden;
border-radius:18px;
box-shadow:0 12px 35px #8f625022;
background:#fff;
border:5px solid #fff
}
.card img,.card canvas{
position:absolute;
inset:0;
width:100%;
height:100%;
display:block
}
.card img{object-fit:contain;background:#fff}
.card canvas{
touch-action:none;
cursor:crosshair;
will-change:contents;
-webkit-user-select:none;
user-select:none
}
.hint{margin:18px 0 14px;font-size:15px;color:#9c756c}
.hint span{color:#c57f86}
.actions{display:flex;justify-content:center;gap:10px}
.btn{
border:1px solid #e8c6c2;
background:#fff9f7;
color:#9b6c68;
border-radius:999px;
padding:11px 23px;
font-size:14px;
font-weight:600
}
.btn:active{transform:scale(.97)}
.foot{font-size:11px;color:#c5a49d;margin-top:22px}
</style>
</head>
<body>
<main class="wrap">
<div class="tag">A LITTLE SURPRISE FOR YOU</div>
<h1 class="title">Scratch to Reveal ♡</h1>
<p class="sub">刮开这份生日祝福，看看藏着什么惊喜</p>
<section class="card" id="card">
<img id="prize" alt="隐藏的礼品卡">
<canvas id="scratchCanvas"></canvas>
</section>
<div class="hint">👆手指/鼠标<span>刮开涂层</span>查看生日惊喜</div>
<div class="actions">
<button class="btn" id="resetBtn">重新刮开</button>
</div>
<div class="foot">Happy Birthday · 生日刮刮乐</div>
</main>

<script>
const card = document.getElementById('card');
const canvas = document.getElementById('scratchCanvas');
const ctx = canvas.getContext('2d');
const prizeImg = document.getElementById('prize');
const resetBtn = document.getElementById('resetBtn');

// 这里修改为你的生日祝福图片地址
prizeImg.src = "https://picsum.photos/id/237/800/600";

let isDrawing = false;

function resizeCanvas(){
  const w = card.offsetWidth;
  const h = card.offsetHeight;
  canvas.width = w;
  canvas.height = h;
  // 刮刮灰色涂层
  ctx.fillStyle="#c9b2af";
  ctx.fillRect(0,0,w,h);
}

// 刮除绘制
function scratch(x,y){
  ctx.globalCompositeOperation = 'destination-out';
  ctx.beginPath();
  ctx.arc(x,y,35,0,Math.PI*2);
  ctx.fill();
}

// 鼠标
canvas.addEventListener('mousedown',e=>{
  isDrawing=true;
  const rect=canvas.getBoundingClientRect();
  scratch(e.clientX - rect.left, e.clientY - rect.top);
})
canvas.addEventListener('mousemove',e=>{
  if(!isDrawing) return;
  const rect=canvas.getBoundingClientRect();
  scratch(e.clientX - rect.left, e.clientY - rect.top);
})
window.addEventListener('mouseup',()=>isDrawing=false);

// 触摸手机
canvas.addEventListener('touchstart',e=>{
  isDrawing=true;
  const rect=canvas.getBoundingClientRect();
  const t = e.touches[0];
  scratch(t.clientX - rect.left, t.clientY - rect.top);
  e.preventDefault();
})
canvas.addEventListener('touchmove',e=>{
  if(!isDrawing) return;
  const rect=canvas.getBoundingClientRect();
  const t = e.touches[0];
  scratch(t.clientX - rect.left, t.clientY - rect.top);
  e.preventDefault();
})
canvas.addEventListener('touchend',()=>isDrawing=false);

//重置按钮
resetBtn.onclick = resizeCanvas;

window.addEventListener('load',resizeCanvas);
window.addEventListener('resize',resizeCanvas);
</script>
</body>
</html>