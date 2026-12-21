<!doctype html>
<html lang="ky">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Kyrgyz Clothing Store Simulator</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#101820;color:#fff;font-family:system-ui,Arial;overflow:hidden;touch-action:none}
#top{height:54px;background:#172733;display:flex;align-items:center;justify-content:space-between;padding:0 12px;font-weight:700}
#stats{font-size:13px;color:#dce8ed}#game{display:block;width:100vw;height:calc(100dvh - 54px - 116px);background:#c8b99e}
#bottom{height:116px;background:#172733;display:flex;align-items:center;justify-content:space-around;padding:8px;gap:8px}
button{border:0;border-radius:13px;padding:12px 14px;background:#e2a84b;color:#18232a;font-weight:800;font-size:14px;min-width:78px}
#move{width:104px;height:88px;border-radius:18px;background:#263d4b;display:grid;place-items:center;color:#dce8ed;font-size:12px}
#hint{position:absolute;top:62px;left:8px;right:8px;text-align:center;font-size:12px;color:#15232a;background:#fff9;padding:6px;border-radius:8px;pointer-events:none}
#toast{position:absolute;top:100px;left:50%;transform:translateX(-50%);background:#13242ddd;padding:9px 14px;border-radius:12px;display:none;font-weight:700}
</style>
</head>
<body>
<div id="top"><span>👕 КИЙИМ ДҮКӨНҮ</span><span id="stats">💰 5000 сом · 📦 8 даана</span></div>
<div id="hint">Көк оюнчуңду текчеге же кардарга жакындат. «Аракет» бас.</div>
<canvas id="game"></canvas><div id="toast"></div>
<div id="bottom">
<div id="move">◀︎ ЖҮРҮҮ ▶︎</div>
<button id="act">Аракет</button>
<button id="restock">📦 Товар</button>
<button id="price">Баасы: 500</button>
</div>
<script>
const c=document.getElementById('game'),ctx=c.getContext('2d');
let W,H,scale=1;function resize(){W=c.clientWidth;H=c.clientHeight;c.width=W*devicePixelRatio;c.height=H*devicePixelRatio;ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);scale=Math.min(W/390,H/520)}window.addEventListener('resize',resize);resize();
let player={x:190,y:365},money=500,stock=8,price=500,sold=0,customers=[],toastTimer;
function say(t){let e=document.getElementById('toast');e.textContent=t;e.style.display='block';clearTimeout(toastTimer);toastTimer=setTimeout(()=>e.style.display='none',1700)}
function stats(){document.getElementById('stats').textContent=`💰 ${money} сом · 📦 ${stock} даана · 🛍️ ${sold} сатылды`}
function spawn(){if(customers.length<3)customers.push({x:55+Math.random()*280,y:115,goal:Math.random()<.7?'rack':'player',wait:0,color:['#b94b43','#497e9a','#8a6aa5'][Math.floor(Math.random()*3)]})}
setInterval(spawn,4500);spawn();
function rect(x,y,w,h,col){ctx.fillStyle=col;ctx.fillRect(x,y,w,h)}
function text(t,x,y,size=13,col='#24323a'){ctx.fillStyle=col;ctx.font=`bold ${size}px system-ui`;ctx.textAlign='center';ctx.fillText(t,x,y)}
function draw(){
ctx.clearRect(0,0,W,H);let sx=W/390,sy=H/520;ctx.save();ctx.scale(sx,sy);
rect(0,0,390,520,'#c9b99d');rect(8,8,374,504,'#dfd2ba'); 
// floor tiles
ctx.strokeStyle='#c4b69d';ctx.lineWidth=1;for(let x=15;x<390;x+=45){ctx.beginPath();ctx.moveTo(x,8);ctx.lineTo(x,512);ctx.stroke()}for(let y=15;y<520;y+=45){ctx.beginPath();ctx.moveTo(8,y);ctx.lineTo(382,y);ctx.stroke()}
// walls and window
rect(8,8,374,20,'#735442');rect(8,28,20,484,'#8b674f');rect(362,28,20,484,'#8b674f');rect(48,35,105,40,'#a9d7e3');rect(165,35,70,40,'#a9d7e3');text('KYRGYZ BOUTIQUE',195,22,12,'#fff');
// racks
for(let i=0;i<3;i++){let x=45+i*112;rect(x,125,82,13,'#55463b');rect(x+5,138,5,58,'#55463b');rect(x+72,138,5,58,'#55463b');for(let j=0;j<4;j++){let xx=x+12+j*15;ctx.strokeStyle='#3c4850';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(xx,140);ctx.lineTo(xx+5,146);ctx.lineTo(xx+10,140);ctx.stroke();rect(xx+1,147,10,30,['#d65a50','#e1bd5b','#517f9d','#8a6aa5'][(i+j)%4]);}}
text('КИЙИМ ТЕКЧЕЛЕРИ',195,207,11);
// counter
rect(275,300,85,48,'#805b42');rect(282,289,71,14,'#c69b6b');rect(304,278,28,12,'#344a55');text('КАССА',317,366,11);
// entrance
rect(155,475,80,28,'#6b8d79');text('КИРЕ БЕРИШ',195,496,11,'#fff');
// customers
customers.forEach(a=>{ctx.fillStyle=a.color;ctx.beginPath();ctx.arc(a.x,a.y,10,0,Math.PI*2);ctx.fill();rect(a.x-8,a.y+8,16,17,a.color);text('🙂',a.x,a.y+4,12);});
// player
ctx.fillStyle='#176fbd';ctx.beginPath();ctx.arc(player.x,player.y,12,0,Math.PI*2);ctx.fill();text('СЕН',player.x,player.y+27,10,'#164e7c');
ctx.restore();
requestAnimationFrame(draw);
}
draw();
let moving={x:0,y:0},keys={};function move(){player.x=Math.max(35,Math.min(350,player.x+moving.x*2.7));player.y=Math.max(90,Math.min(465,player.y+moving.y*2.7));}
document.getElementById('move').addEventListener('touchstart',e=>{e.preventDefault();let t=e.touches[0],r=e.currentTarget.getBoundingClientRect();moving.x=(t.clientX-r.left<r.width/2)?-1:1;moving.y=(t.clientY-r.top<r.height/2)?-1:1},{passive:false});
document.getElementById('move').addEventListener('touchmove',e=>{e.preventDefault();let t=e.touches[0],r=e.currentTarget.getBoundingClientRect();moving.x=(t.clientX-r.left-r.width/2)/(r.width/2);moving.y=(t.clientY-r.top-r.height/2)/(r.height/2);moving.x=Math.max(-1,Math.min(1,moving.x));moving.y=Math.max(-1,Math.min(1,moving.y))},{passive:false});
['touchend','touchcancel','mouseup'].forEach(ev=>document.getElementById('move').addEventListener(ev,()=>moving={x:0,y:0}));
document.getElementById('act').onclick=()=>{
let rackDist=Math.hypot(player.x-85,player.y-160),cashDist=Math.hypot(player.x-315,player.y-315);
let near=customers.find(a=>Math.hypot(player.x-a.x,player.y-a.y)<55);
if(near){if(stock>0){stock--;money+=price;sold++;customers=customers.filter(a=>a!==near);say('Сатылды! +'+price+' сом');}else say('Кийим түгөндү! Товар ал.');}
else if(cashDist<85){say('Касса даяр. Кардарды жакындат!');}
else if(rackDist<95){say('Текчедеги кийимдер: '+stock+' даана');}
else say('Текчеге же кардарга жакында!');
stats();
};
document.getElementById('restock').onclick=()=>{if(money>=1200){money-=1200;stock+=10;say('10 даана кийим алдың!');}else say('Товар алууга акча жетпейт.');stats()};
document.getElementById('price').onclick=()=>{price=price===500?650:price===650?800:500;document.getElementById('price').textContent='Баасы: '+price; say('Жаңы баа: '+price+' сом')};
setInterval(()=>{move()},25);
</script>
</body></html>
