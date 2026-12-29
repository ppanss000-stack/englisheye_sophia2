[벽돌게임 만들기.html](https://github.com/user-attachments/files/36949980/default.html)
# englisheye_sophia2<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>벽돌게임 만들기</title>
<meta name="claude:search" content="벽돌깨기(블록 깨기) 게임을 직접 만들어 플레이하는 앱입니다. 칸을 칠해 벽돌을 배치하고 공 속도와 받침대 길이를 고른 뒤 바로 게임을 합니다. Breakout 방식의 레벨 에디터입니다.">
<style>
:root{box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);--bg:#eef1fb;--ink:#1c2250;--card:#fff;--line:#c5cbe8;color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#141834;--ink:#eef0ff;--card:#20264c;--line:#434b85;color-scheme:dark}}
:root[data-theme=dark]{--bg:#141834;--ink:#eef0ff;--card:#20264c;--line:#434b85;color-scheme:dark}
*{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'Jua',system-ui,sans-serif}
main{max-width:440px;margin:auto;padding:16px}
h1{font-size:2rem;margin:0 0 12px}
.row{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0;align-items:center}
button,select{font:inherit;color:var(--ink);background:var(--card);border:2px solid var(--line);border-radius:8px;padding:8px 12px;cursor:pointer}
button[aria-pressed=true]{border-color:var(--ink);box-shadow:0 3px 0 var(--ink)}
button.go{width:100%;background:#ffd23f;color:#1c2250;border-color:#1c2250;font-size:1.3rem}
#grid{padding:0 10px;display:grid;grid-template-columns:repeat(8,1fr);gap:4px;touch-action:none}
#grid div{height:24px;transform:translateX(-18%);border-radius:4px;border:2px dashed var(--line);cursor:pointer}
#grid div:nth-child(16n+9),#grid div:nth-child(16n+10),#grid div:nth-child(16n+11),#grid div:nth-child(16n+12),#grid div:nth-child(16n+13),#grid div:nth-child(16n+14),#grid div:nth-child(16n+15),#grid div:nth-child(16n){transform:translateX(18%)}
#grid div.on{border:0;box-shadow:inset 0 -4px 0 #0003}
canvas{width:100%;background:#1c2250;border-radius:10px;touch-action:none;display:block}
[hidden]{display:none!important}
</style>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Jua&display=swap">
</head>
<body>
<main>
<h1>벽돌게임 만들기</h1>
<section id="edit">
<div>색을 고르고 칸을 눌러 벽돌을 놓으세요.</div>
<div class="row" id="brushes"></div>
<div id="grid"></div>
<div class="row"><button id="rand">무작위</button><button id="heart">하트</button><button id="clear">모두 지우기</button></div>
<div class="row">
<label>공 속도 <select id="speed"><option value="4">느림</option><option value="5.5" selected>보통</option><option value="7">빠름</option></select></label>
</div>
<button class="go" id="play">게임 시작</button>
</section>
<section id="game" hidden>
<canvas id="cv" width="400" height="520" aria-label="벽돌깨기 게임 화면"></canvas>
<p>맞히고 싶은 곳을 누르면 공이 그곳으로 날아갑니다. 방향키로 조준하고 스페이스로 던질 수도 있습니다.</p>
<div class="row"><button id="retry">다시 하기</button><button id="back">벽돌 고치기</button></div>
</section>
</main>
<script>
const $=id=>document.getElementById(id),COL=['','#b5503a','#7a3427','#85847e'],NAME=['지우개','붉은 벽돌 (1번)','구운 벽돌 (2번)','돌벽돌 (3번)'],W=8,H=8;
function brick(x,y,w,h,m,dmg){x.fillStyle=COL[m];x.fillRect(0,0,w,h);
for(let i=0;i<w*h/7;i++){x.fillStyle=['#0004','#fff3','#3a150c55'][i%3];x.fillRect((i*37.7+i*i*.13)%w,(i*17.3+i*i*.07)%h,1+i%2,1+i%2)}
x.fillStyle='#fff5';x.fillRect(0,0,w,2);x.fillRect(0,0,2,h);x.fillStyle='#0006';x.fillRect(0,h-3,w,3);x.fillRect(w-2,0,2,h);
x.strokeStyle='#1a0d08';x.lineWidth=1.3;for(let n=0;n<dmg;n++){const a=w*(n?.68:.34);x.beginPath();x.moveTo(a,0);x.lineTo(a-5,h*.35);x.lineTo(a+4,h*.6);x.lineTo(a-2,h);x.moveTo(a+4,h*.6);x.lineTo(a+11,h*.75);x.stroke()}}
const TEX=COL.map((v,m)=>{if(!m)return'';const e=document.createElement('canvas');e.width=45;e.height=22;brick(e.getContext('2d'),45,22,m,0);return e.toDataURL()});
let cells=Array(W*H).fill(0).map((_,i)=>i<16?2:i<32?1:0),brush=1,down=false;
try{const s=JSON.parse(localStorage.getItem('bricks'));if(s&&s.length===W*H)cells=s}catch(e){}
function draw(){[...$('grid').children].forEach((d,i)=>{d.className=cells[i]?'on':'';d.style.background=cells[i]?'url('+TEX[cells[i]]+') center/100% 100%':''});try{localStorage.setItem('bricks',JSON.stringify(cells))}catch(e){}$('play').disabled=!cells.some(v=>v)}
NAME.forEach((n,i)=>{const b=document.createElement('button');b.textContent=n;if(i)b.style.borderBottom='6px solid '+COL[i];b.setAttribute('aria-pressed',i===brush);b.onclick=()=>{brush=i;[...$('brushes').children].forEach((x,j)=>x.setAttribute('aria-pressed',j===i))};$('brushes').append(b)});
cells.forEach((_,i)=>{const d=document.createElement('div');d.dataset.i=i;d.tabIndex=0;d.setAttribute('role','button');d.setAttribute('aria-label',(Math.floor(i/W)+1)+'줄 '+(i%W+1)+'칸');d.onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();cells[i]=brush;draw()}};$('grid').append(d)});
function paint(e){const d=document.elementFromPoint(e.clientX,e.clientY);if(d&&d.dataset.i){cells[d.dataset.i]=brush;draw()}}
$('grid').onpointerdown=e=>{down=true;paint(e)};
$('grid').onpointermove=e=>{if(down)paint(e)};
addEventListener('pointerup',()=>down=false);addEventListener('pointercancel',()=>down=false);
$('clear').onclick=()=>{cells.fill(0);draw()};
$('rand').onclick=()=>{cells=cells.map((_,i)=>i<48&&Math.random()<.65?1+Math.floor(Math.random()*3):0);draw()};
$('heart').onclick=()=>{cells=['01100110','11111111','11111111','11111111','01111110','00111100','00011000','00000000'].join('').split('').map(v=>v*3);draw()};
const cv=$('cv'),c=cv.getContext('2d');let g,raf,last=0;
function start(){cancelAnimationFrame(raf);
g={shots:0,state:'ready',speed:$('speed').value*2,aim:{x:200,y:150},bits:[],ball:{x:200,y:495},
b:cells.map((v,i)=>({x:4+(i%W)*46+(Math.floor(i/W)%2)*23,y:40+Math.floor(i/W)*24,m:v,hp:v})).filter(b=>b.hp)};last=performance.now();raf=requestAnimationFrame(loop)}
function shoot(){if(g.state!=='ready')return;const p=g.ball,dx=g.aim.x-200,dy=g.aim.y-495,d=Math.hypot(dx,dy)||1;Object.assign(p,{x:200,y:495,vx:dx/d*g.speed,vy:dy/d*g.speed,left:d});g.shots++;g.state='fly'}
function hit(){const p=g.ball,b=g.b.find(b=>p.x>b.x-4&&p.x<b.x+49&&p.y>b.y-3&&p.y<b.y+25);
if(b){b.hp--;for(let i=0;i<(b.hp?6:18);i++)g.bits.push({x:p.x,y:p.y,vx:Math.random()*6-3,vy:Math.random()*-5,s:2+Math.random()*4,c:COL[b.m]});if(!b.hp)g.b.splice(g.b.indexOf(b),1)}
p.vx*=.15;p.vy=-2;g.state='fall'}
function step(k){const p=g.ball;
if(g.state==='fly'){const d=Math.min(g.speed*k,p.left);p.x+=p.vx*d/g.speed;p.y+=p.vy*d/g.speed;p.left-=d;if(p.left<=0)hit()}
else if(g.state==='fall'){p.vy+=.7*k;p.x+=p.vx*k;p.y+=p.vy*k;if(p.y>530){p.x=200;p.y=495;g.state=g.b.length?'ready':'win'}}
for(const q of g.bits){q.vy+=.35*k;q.x+=q.vx*k;q.y+=q.vy*k}g.bits=g.bits.filter(q=>q.y<530)}
function loop(t){let k=Math.min(3,(t-last)/16.67);last=t;while(k>0){step(Math.min(1,k));k--}
c.clearRect(0,0,400,520);for(const b of g.b){c.save();c.translate(b.x,b.y);brick(c,45,22,b.m,b.m-b.hp);c.restore()}
for(const q of g.bits){c.fillStyle=q.c;c.fillRect(q.x,q.y,q.s,q.s)}
const a=g.aim;c.strokeStyle='#ffd23f';c.lineWidth=2;c.beginPath();c.arc(a.x,a.y,10,0,7);c.moveTo(a.x-15,a.y);c.lineTo(a.x+15,a.y);c.moveTo(a.x,a.y-15);c.lineTo(a.x,a.y+15);c.stroke();
const p=g.ball,f=c.createRadialGradient(p.x-3,p.y-3,1,p.x,p.y,9);f.addColorStop(0,'#fff');f.addColorStop(1,'#6f7585');c.fillStyle=f;c.beginPath();c.arc(p.x,p.y,9,0,7);c.fill();
c.fillStyle='#fff';c.font='18px Jua,sans-serif';c.textAlign='left';c.fillText('던진 횟수 '+g.shots,10,24);c.textAlign='right';c.fillText('남은 벽돌 '+g.b.length,390,24);
if(g.state==='win'){c.textAlign='center';c.font='32px Jua,sans-serif';c.fillText('모두 깼어요!',200,320)}
raf=requestAnimationFrame(loop)}
function point(e){const r=cv.getBoundingClientRect();if(g.state==='ready')g.aim={x:(e.clientX-r.left)*400/r.width,y:Math.min(470,(e.clientY-r.top)*520/r.height)}}
cv.onpointermove=point;cv.onpointerdown=e=>{point(e);shoot()};
addEventListener('keydown',e=>{if($('game').hidden||!/^Arrow| /.test(e.key))return;e.preventDefault();const a=g.aim;if(e.key===' ')return shoot();
a.x=Math.max(8,Math.min(392,a.x+({ArrowLeft:-12,ArrowRight:12}[e.key]||0)));a.y=Math.max(30,Math.min(470,a.y+({ArrowUp:-12,ArrowDown:12}[e.key]||0)))});
$('play').onclick=()=>{$('edit').hidden=true;$('game').hidden=false;start();scrollTo(0,0)};
$('retry').onclick=e=>{e.target.blur();start()};
$('back').onclick=()=>{cancelAnimationFrame(raf);$('game').hidden=true;$('edit').hidden=false};
draw();
</script>
</body>
</html>
