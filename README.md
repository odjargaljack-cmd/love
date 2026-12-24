# love
for us
<!doctype html>
<html lang="mn"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Сарнайн баглаа</title>
<style>
:root{box-sizing:border-box;color-scheme:dark;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);--bg:#000;--panel:#17181c;--ink:#e8e8ea;--dim:#666a73;--kw:#d9a25f}
html,body{height:100%;margin:0;background:var(--bg)}
body{display:flex;flex-direction:column;align-items:center;font:13px/1.6 ui-monospace,Menlo,monospace;color:var(--ink)}
canvas{flex:1;min-height:0;width:100%;max-width:600px}
.ed{width:calc(100% - 20px);max-width:580px;height:150px;background:var(--panel);border-radius:14px;margin-bottom:10px;overflow:hidden}
.bar{padding:6px 12px;border-bottom:1px solid #25262b;text-align:center;position:relative}
.bar i{position:absolute;left:12px;top:11px;width:10px;height:10px;border-radius:50%;background:#ff5f57;box-shadow:16px 0 #febc2e,32px 0 #28c840}
pre{margin:8px 12px;font:inherit;white-space:pre-wrap}b{color:var(--kw);font-weight:400}
.m{font-family:Georgia,serif;text-align:center;max-width:560px;padding:0 20px;animation:in 2s 3s both}h1.m{font-size:30px;font-weight:400;color:#ff6b78;margin:12px 0 0}p.m{font-size:16px;line-height:1.5;margin:0 0 12px}@keyframes in{from{opacity:0;transform:translateY(8px)}}
.ed{flex:none}
</style></head><body>
<h1 class="m">Дэлгэрдалайд</h1>
<canvas id="c"></canvas>
<p class="m">Хамтдаа 3 жилийг өнгөрүүлсэн байна. Энэ хугацаанд муудаж сайндах үе байсныг хамтдаа даван туулжээ. Хайртай шүү ❤️</p>
<div class="ed"><div class="bar"><i></i>rose_day.py</div><pre id="code"></pre></div>
<script>
const c=document.getElementById('c'),x=c.getContext('2d'),R=Math.random,TAU=6.283;
const P=[],sprites={},CH='@#B8WM0o*+:';
function sprite(col){const k=col+CH[R()*CH.length|0];if(!sprites[k]){const s=document.createElement('canvas');s.width=s.height=16;const g=s.getContext('2d');g.font='bold 15px monospace';g.textAlign='center';g.textBaseline='middle';g.fillStyle=col;g.fillText(k.slice(-1),8,8);sprites[k]=s}return sprites[k]}
function add(px,py,pz,col,size,delay){P.push({x:px,y:py,z:pz,s:sprite(col),size,d:delay+R()*.8,sx:(R()-.5)*3,sy:(R()-.5)*3,sz:(R()-.5)*3})}
const reds=['#e3163f','#c70d2c','#f0283a','#b80f45','#d91f24'];
/* сарнайнууд: бөмбөгөр дээр жигд байрлуулна */
const N=22;
for(let i=0;i<N;i++){
  const h=1-i/N*.72,a=i*2.39996,r=Math.sqrt(1-h*h);
  const n=[Math.cos(a)*r,h,Math.sin(a)*r];
  let u=[-Math.sin(a),0,Math.cos(a)];
  const v=[n[1]*u[2]-n[2]*u[1],n[2]*u[0]-n[0]*u[2],n[0]*u[1]-n[1]*u[0]];
  const base=reds[i%reds.length];
  for(let j=0;j<330;j++){
    const q=j/330,th=q*TAU*4.5+R()*.5,rr=.03+q*.23+(R()-.5)*.015;
    const lift=.12-q*q*.14,cu=Math.cos(th)*rr,cv=Math.sin(th)*rr;
    const edge=(th/TAU*1.6)%1;
    const col=edge<.22?'#ff6b78':edge>.75?'#7d0620':base;
    const p=k=>n[k]*(.82+lift)+u[k]*cu+v[k]*cv;
    add(p(0)*.95,-p(1)*.72+.02,p(2)*.95,col,.042,1.2+i*.04);
  }
}
/* боодол, уяа, доод хэсэг */
const silver=['#fffaf0','#d9d0c3','#a99f93','#efe6d8'];
for(let i=0;i
