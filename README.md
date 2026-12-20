# ffx
Panel
<!doctype html><html lang="es"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1"><title>FFX</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:#0a0e14;font-family:system-ui,sans-serif;color:#dfe7f2}
#p{margin:8px;background:rgba(10,14,20,.96);border:1px solid #26313f;border-radius:14px;overflow:hidden}
#h{display:flex;align-items:center;gap:8px;padding:9px;background:linear-gradient(90deg,rgba(255,106,0,.22),transparent);border-bottom:1px solid #1f2937;touch-action:none}
#h b{font-size:11px;letter-spacing:1.4px;color:#fff;flex:1}
#h b span{color:#ff9500}
#h i{font-size:9px;color:#ffb35c;font-style:normal;font-weight:800}
.g{padding:9px}
.t{font-size:8.5px;letter-spacing:1.6px;color:#5f6c80;margin:6px 0 5px}
.r{display:grid;grid-template-columns:1fr 1fr;gap:5px}
button{font:inherit;font-size:11px;font-weight:600;padding:9px 4px;border-radius:8px;background:#121a26;border:1px solid #1f2a3a;color:#93a1b6}
button.on{background:linear-gradient(180deg,rgba(255,140,0,.26),rgba(255,140,0,.1));border-color:#ff8a00;color:#ffc178}
.s{margin:9px 0}
.s label{display:flex;justify-content:space-between;font-size:10px;color:#8b99ae;margin-bottom:6px}
.s b{color:#ffb35c}
input[type=range]{width:100%;accent-color:#ff8a00;height:20px}
#f{display:flex;justify-content:space-between;align-items:center;padding:8px 9px;border-top:1px solid #1a2231}
#f small{font-size:9px;color:#29e07a;letter-spacing:1px}
#f button{padding:6px 12px;font-size:9px;letter-spacing:1px}
</style></head><body>
<div id="p">
 <div id="h"><b>FFX <span>OVERLAY</span></b><i><span id="c">0</span> ON</i></div>
 <div class="g">
  <div class="t">AIM</div>
  <div class="r"><button data-k="aimbot">Aimbot</button><button data-k="aimlock">Aimlock</button>
  <button data-k="aimHead">Aim Head</button><button data-k="wallhack">Wallhack</button></div>
  <div class="s"><label>Aim FOV <b id="vf">60</b></label><input type="range" id="fov" min="20" max="160" value="60"></div>
  <div class="t">VISUAL</div>
  <div class="r"><button data-k="esp">ESP</button><button data-k="espBox">ESP Box</button>
  <button data-k="espLine">ESP Line</button><button data-k="espColor">Color</button></div>
  <div class="s"><label>Distancia ESP <b id="vd">120</b></label><input type="range" id="dist" min="20" max="300" value="120"></div>
  <div class="t">MISC</div>
  <div class="r"><button data-k="noRecoil">No Recoil</button><button data-k="noSpread">No Spread</button>
  <button data-k="magicBullet">Magic Bullet</button><button data-k="speedHack">Speed Hack</button></div>
  <div class="s"><label>Velocidad <b id="vs">1.5x</b></label><input type="range" id="spd" min="10" max="40" value="15"></div>
 </div>
 <div id="f"><small>● LISTO</small><button id="rs">RESET</button></div>
</div>
<script>
const D={aimbot:0,aimlock:0,aimHead:0,wallhack:0,esp:0,espBox:1,espLine:0,noRecoil:0,noSpread:0,magicBullet:0,speedHack:0,fov:60,dist:120,spd:15};
let s={...D};try{s={...D,...JSON.parse(localStorage.getItem('ffx')||'{}')}}catch(e){}
const sv=()=>{try{localStorage.setItem('ffx',JSON.stringify(s))}catch(e){}};
function pt(){
 document.querySelectorAll('button[data-k]').forEach(b=>b.classList.toggle('on',!!s[b.dataset.k]));
 document.getElementById('c').textContent=Object.keys(D).filter(k=>s[k]===1||s[k]===true&&k!=='espBox').length-0;
 ['fov','dist','spd'].forEach(id=>document.getElementById(id).value=s[id]);
 document.getElementById('vf').textContent=s.fov;document.getElementById('vd').textContent=s.dist+'m';
 document.getElementById('vs').textContent=(s.spd/10).toFixed(1)+'x';
}
document.querySelectorAll('button[data-k]').forEach(b=>b.onclick=()=>{const k=b.dataset.k;
 if(k==='espColor')return; s[k]=s[k]?0:1; if(k==='aimlock'&&s.aimlock)s.aimbot=1; pt(); sv();});
fov.oninput=e=>{s.fov=+e.target.value;pt();sv()};
dist.oninput=e=>{s.dist=+e.target.value;pt();sv()};
spd.oninput=e=>{s.spd=+e.target.value;pt();sv()};
rs.onclick=()=>{s={...D};pt();sv()};
let dx=0,dy=0,ox=0,oy=0,dr=0,p=document.getElementById('p');
h.addEventListener('touchstart',e=>{dr=1;ox=e.touches[0].clientX;oy=e.touches[0].clientY;p.style.transition='none'});
h.addEventListener('touchmove',e=>{if(!dr)return;e.preventDefault();
 dx+=e.touches[0].clientX-ox;dy+=e.touches[0].clientY-oy;
 ox=e.touches[0].clientX;oy=e.touches[0].clientY;
 p.style.transform=`translate(${dx}px,${dy}px)`},{passive:false});
h.addEventListener('touchend',()=>dr=0);
pt();
</script></body></html>
