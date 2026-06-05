<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Password Strength Analyzer</title>
<link href="https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.3.2/css/bootstrap.min.css" rel="stylesheet"/>
<style>
body{background:#0a0a0f;color:#e0e0f0;font-family:'Segoe UI',sans-serif;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:2rem 1rem;}
body::before{content:'';position:fixed;inset:0;background-image:linear-gradient(rgba(0,255,224,.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,255,224,.03) 1px,transparent 1px);background-size:40px 40px;pointer-events:none;}
.card{background:#111118;border:1px solid #1e1e2e;border-radius:12px;padding:2rem;max-width:620px;width:100%;position:relative;}
.card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,transparent,#00ffe0,transparent);}
h1{font-size:2rem;font-weight:800;letter-spacing:-.02em;} h1 span{color:#00ffe0;}
.sub{color:#4a4a6a;font-size:.82rem;font-family:monospace;margin-bottom:1.5rem;}
label{font-family:monospace;font-size:.72rem;letter-spacing:.15em;color:#00ffe0;text-transform:uppercase;}
.pw-wrap{position:relative;}
input[type=password],input[type=text]{width:100%;background:#0d0d14;border:1px solid #1e1e2e;border-radius:8px;padding:.8rem 3rem .8rem 1rem;color:#e0e0f0;font-family:monospace;font-size:1rem;outline:none;transition:border-color .2s;}
input:focus{border-color:#00ffe0;box-shadow:0 0 0 3px rgba(0,255,224,.08);}
.eye{position:absolute;right:.75rem;top:50%;transform:translateY(-50%);background:none;border:none;color:#4a4a6a;cursor:pointer;font-size:1.1rem;}
.eye:hover{color:#00ffe0;}
.bar-track{height:6px;background:#1a1a2e;border-radius:3px;margin-top:1rem;overflow:hidden;}
.bar-fill{height:100%;border-radius:3px;width:0;transition:width .5s ease,background .3s;}
.meta{display:flex;justify-content:space-between;margin-top:.4rem;font-family:monospace;font-size:.75rem;}
#strengthLabel{font-weight:700;text-transform:uppercase;letter-spacing:.1em;}
#strengthScore{color:#4a4a6a;}
.checks{display:grid;grid-template-columns:1fr 1fr;gap:.5rem;margin-top:1rem;}
.chk{display:flex;align-items:center;gap:.5rem;background:#0d0d14;border:1px solid #1e1e2e;border-radius:6px;padding:.5rem .7rem;font-family:monospace;font-size:.75rem;color:#4a4a6a;transition:all .2s;}
.chk.pass{border-color:rgba(0,229,160,.3);color:#00e5a0;}
.dot{width:7px;height:7px;border-radius:50%;background:#4a4a6a;flex-shrink:0;transition:background .2s;}
.chk.pass .dot{background:#00e5a0;box-shadow:0 0 6px #00e5a0;}
.stats{display:flex;gap:.6rem;margin-top:1rem;}
.stat{flex:1;background:#0d0d14;border:1px solid #1e1e2e;border-radius:8px;padding:.7rem;text-align:center;}
.stat-val{font-family:monospace;font-size:1.3rem;font-weight:700;color:#00ffe0;display:block;}
.stat-key{font-family:monospace;font-size:.62rem;letter-spacing:.1em;color:#4a4a6a;text-transform:uppercase;}
.sec-title{font-family:monospace;font-size:.7rem;letter-spacing:.2em;text-transform:uppercase;margin-bottom:.6rem;display:flex;align-items:center;gap:.5rem;}
.sec-title::after{content:'';flex:1;height:1px;background:#1e1e2e;}
.sugg-item{display:flex;gap:.5rem;font-family:monospace;font-size:.76rem;color:#8888aa;padding:.35rem 0;border-bottom:1px solid #14141f;}
.sugg-item:last-child{border:none;}
.arrow{color:#ff2d78;flex-shrink:0;}
.gen-box{background:#0d0d14;border:1px solid #1e1e2e;border-radius:8px;padding:1rem;margin-top:1rem;}
.gen-item{display:flex;justify-content:space-between;align-items:center;background:#111118;border:1px solid #1e1e2e;border-radius:6px;padding:.45rem .75rem;cursor:pointer;transition:border-color .2s;margin-bottom:.4rem;}
.gen-item:last-child{margin:0;}
.gen-item:hover{border-color:#ffe600;}
.gen-item span{font-family:monospace;font-size:.8rem;word-break:break-all;}
.gen-item .hint{font-size:.62rem;color:#4a4a6a;flex-shrink:0;margin-left:.5rem;font-family:monospace;}
.gen-item:hover .hint{color:#ffe600;}
.hist-item{display:flex;justify-content:space-between;align-items:center;background:#0d0d14;border:1px solid #1e1e2e;border-radius:6px;padding:.4rem .7rem;margin-bottom:.35rem;font-family:monospace;font-size:.74rem;}
.badge{font-size:.62rem;padding:.12rem .45rem;border-radius:3px;text-transform:uppercase;font-weight:700;}
.bw{background:rgba(255,45,120,.15);color:#ff2d78;}
.bf{background:rgba(255,140,0,.15);color:#ff8c00;}
.bg2{background:rgba(255,230,0,.15);color:#ffe600;}
.bs{background:rgba(0,229,160,.15);color:#00e5a0;}
.bv{background:rgba(0,255,224,.15);color:#00ffe0;}
.warn{display:none;align-items:center;gap:.5rem;background:rgba(255,45,120,.1);border:1px solid rgba(255,45,120,.3);border-radius:6px;padding:.55rem .8rem;font-family:monospace;font-size:.76rem;color:#ff2d78;margin-top:.6rem;}
.warn.on{display:flex;}
.clr-btn{background:none;border:1px solid #1e1e2e;color:#4a4a6a;border-radius:5px;font-family:monospace;font-size:.65rem;letter-spacing:.1em;padding:.25rem .6rem;cursor:pointer;text-transform:uppercase;transition:all .2s;}
.clr-btn:hover{border-color:#ff2d78;color:#ff2d78;}
.toast{position:fixed;bottom:2rem;left:50%;transform:translateX(-50%) translateY(20px);background:#00ffe0;color:#000;font-family:monospace;font-size:.78rem;padding:.45rem 1.1rem;border-radius:4px;opacity:0;pointer-events:none;transition:opacity .3s,transform .3s;z-index:999;}
.toast.on{opacity:1;transform:translateX(-50%) translateY(0);}
</style>
</head>
<body>
<div class="card">
  <h1>Password <span>Strength</span></h1>
  <p class="sub">// Evaluate · Strengthen · Protect</p>
  <label>Enter Password</label>
  <div class="pw-wrap">
    <input id="pwInput" type="password" placeholder="Type your password..." autocomplete="off" spellcheck="false"/>
    <button class="eye" id="eyeBtn">👁</button>
  </div>
  <div class="warn" id="reuseWarn">⚠ Password used before — choose a different one.</div>
  <div class="bar-track"><div class="bar-fill" id="bar"></div></div>
  <div class="meta"><span id="strengthLabel">—</span><span id="strengthScore"></span></div>
  <div class="checks">
    <div class="chk" id="c-len"><span class="dot"></span>Min 8 chars</div>
    <div class="chk" id="c-up"><span class="dot"></span>Uppercase letter</div>
    <div class="chk" id="c-lo"><span class="dot"></span>Lowercase letter</div>
    <div class="chk" id="c-num"><span class="dot"></span>Number</div>
    <div class="chk" id="c-sym"><span class="dot"></span>Special character</div>
    <div class="chk" id="c-long"><span class="dot"></span>12+ characters</div>
  </div>
  <div class="stats">
    <div class="stat"><span class="stat-val" id="sLen">0</span><span class="stat-key">Length</span></div>
    <div class="stat"><span class="stat-val" id="sEnt">0</span><span class="stat-key">Entropy (bits)</span></div>
    <div class="stat"><span class="stat-val" id="sCrack">—</span><span class="stat-key">Crack Time</span></div>
  </div>
  <div style="margin-top:1rem">
    <div class="sec-title" style="color:#ff2d78">Suggestions</div>
    <div id="suggList"></div>
  </div>
  <div class="gen-box">
    <div style="font-family:monospace;font-size:.7rem;letter-spacing:.15em;color:#ffe600;text-transform:uppercase;margin-bottom:.6rem;">⚡ Strong Password Suggestions</div>
    <div id="genList"></div>
  </div>
  <div id="histSection" style="display:none;margin-top:1rem">
    <div class="sec-title" style="color:#00ffe0;justify-content:space-between">
      <span style="display:flex;align-items:center;gap:.5rem">Recent <span style="flex:1;height:1px;background:#1e1e2e;display:inline-block;width:30px"></span></span>
      <button class="clr-btn" onclick="clearHist()">Clear</button>
    </div>
    <div id="histList"></div>
  </div>
</div>
<div class="toast" id="toast"></div>

<script>
const COMMON=new Set(['password','123456','password1','qwerty','letmein','abc123','monkey','master','dragon','admin','root','iloveyou','welcome','login','shadow','sunshine','football','superman','batman','pass','test','hello','1234567','12345678','password123','123456789']);
let history=JSON.parse(localStorage.getItem('pw_hist')||'[]');

async function sha256(s){const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(s));return Array.from(new Uint8Array(b)).map(x=>x.toString(16).padStart(2,'0')).join('');}
function entropy(p){let pool=0;if(/[a-z]/.test(p))pool+=26;if(/[A-Z]/.test(p))pool+=26;if(/[0-9]/.test(p))pool+=10;if(/[^a-zA-Z0-9]/.test(p))pool+=32;return pool?Math.floor(p.length*Math.log2(pool)):0;}
function crackTime(e){const s=Math.pow(2,e)/1e10;if(s<1)return'<1s';if(s<60)return Math.round(s)+'s';if(s<3600)return Math.round(s/60)+'m';if(s<86400)return Math.round(s/3600)+'h';if(s<31536000)return Math.round(s/86400)+'d';if(s<3.154e9)return Math.round(s/31536000)+'yr';return'>10Kyr';}
function score(p){if(!p)return{sc:0,lv:'—',cl:'#4a4a6a',pct:0,sugg:[],chk:{}};
  let sc=0,sugg=[];
  const chk={len:p.length>=8,up:/[A-Z]/.test(p),lo:/[a-z]/.test(p),num:/[0-9]/.test(p),sym:/[^a-zA-Z0-9]/.test(p),long:p.length>=12};
  if(chk.len)sc+=20;if(chk.up)sc+=15;if(chk.lo)sc+=15;if(chk.num)sc+=15;if(chk.sym)sc+=20;if(chk.long)sc+=15;if(p.length>=16)sc=Math.min(100,sc+10);
  if(COMMON.has(p.toLowerCase()))sc=Math.min(sc,10);
  if(/(.)\1{2,}/.test(p)){sc-=10;sugg.push('Avoid repeating characters');}
  if(!chk.len)sugg.push('Use at least 8 characters');
  if(!chk.up)sugg.push('Add uppercase letters (A–Z)');
  if(!chk.lo)sugg.push('Add lowercase letters (a–z)');
  if(!chk.num)sugg.push('Include at least one number');
  if(!chk.sym)sugg.push('Use special characters (!@#$%)');
  if(!chk.long)sugg.push('Aim for 12+ characters');
  if(COMMON.has(p.toLowerCase()))sugg.push('This is a commonly known password!');
  sc=Math.max(0,Math.min(100,sc));
  let lv,cl;
  if(sc<20){lv='Very Weak';cl='#ff2d78';}else if(sc<40){lv='Weak';cl='#ff2d78';}else if(sc<60){lv='Fair';cl='#ff8c00';}else if(sc<80){lv='Strong';cl='#00e5a0';}else{lv='Very Strong';cl='#00ffe0';}
  return{sc,lv,cl,pct:sc,sugg,chk};
}
function genPw(len=16){const l='abcdefghijkmnpqrstuvwxyz',u='ABCDEFGHJKLMNPQRSTUVWXYZ',n='23456789',s='!@#$%^&*-_=+?',a=l+u+n+s;let p=l[~~(Math.random()*l.length)]+u[~~(Math.random()*u.length)]+n[~~(Math.random()*n.length)]+s[~~(Math.random()*s.length)];for(let i=4;i<len;i++)p+=a[~~(Math.random()*a.length)];return p.split('').sort(()=>Math.random()-.5).join('');}
function toast(m){const t=document.getElementById('toast');t.textContent=m;t.classList.add('on');setTimeout(()=>t.classList.remove('on'),2000);}
function badge(sc){if(sc<20)return['VW','bw'];if(sc<40)return['Weak','bw'];if(sc<60)return['Fair','bf'];if(sc<80)return['Strong','bs'];return['V.Strong','bv'];}
function renderHist(){const s=document.getElementById('histSection'),l=document.getElementById('histList');l.innerHTML='';if(!history.length){s.style.display='none';return;}s.style.display='block';[...history].reverse().slice(0,5).forEach(i=>{const[lb,cl]=badge(i.sc),d=document.createElement('div');d.className='hist-item';d.innerHTML=`<span style="font-family:monospace;color:#4a4a6a;letter-spacing:.15em">${i.pw[0]+'•'.repeat(Math.max(0,i.pw.length-2))+i.pw.slice(-1)}</span><span class="badge ${cl}">${lb}</span>`;l.appendChild(d);});}
function renderGen(){const c=document.getElementById('genList');c.innerHTML='';for(let i=0;i<3;i++){const p=genPw(16+i*2),d=document.createElement('div');d.className='gen-item';d.innerHTML=`<span>${p}</span><span class="hint">copy</span>`;d.onclick=()=>{navigator.clipboard.writeText(p);toast('Copied!');};c.appendChild(d);}}

async function update(p){
  const r=score(p),e=p?entropy(p):0;
  document.getElementById('bar').style.cssText=`width:${r.pct}%;background:${r.cl}`;
  document.getElementById('strengthLabel').style.color=r.cl;
  document.getElementById('strengthLabel').textContent=r.lv;
  document.getElementById('strengthScore').textContent=p?`Score: ${r.sc}/100`:'';
  document.getElementById('sLen').textContent=p.length;
  document.getElementById('sEnt').textContent=e;
  document.getElementById('sCrack').textContent=p?crackTime(e):'—';
  [['len','c-len'],['up','c-up'],['lo','c-lo'],['num','c-num'],['sym','c-sym'],['long','c-long']].forEach(([k,id])=>{document.getElementById(id).classList.toggle('pass',!!(r.chk&&r.chk[k]));});
  const sl=document.getElementById('suggList');sl.innerHTML='';
  if(r.sugg.length)r.sugg.forEach(s=>{const d=document.createElement('div');d.className='sugg-item';d.innerHTML=`<span class="arrow">→</span><span>${s}</span>`;sl.appendChild(d);});
  else if(p)sl.innerHTML='<div class="sugg-item"><span class="arrow" style="color:#00e5a0">✓</span><span style="color:#00e5a0">Excellent! No improvements needed.</span></div>';
  if(p){const h=await sha256(p);document.getElementById('reuseWarn').classList.toggle('on',history.some(i=>i.hash===h));}
  else document.getElementById('reuseWarn').classList.remove('on');
}

let saveT;
document.getElementById('pwInput').addEventListener('input',function(){
  update(this.value);
  clearTimeout(saveT);
  if(this.value.length>=3)saveT=setTimeout(async()=>{
    const h=await sha256(this.value);
    if(!history.some(i=>i.hash===h)){history.push({hash:h,pw:this.value,sc:score(this.value).sc});if(history.length>20)history.shift();localStorage.setItem('pw_hist',JSON.stringify(history));renderHist();}
  },1500);
});
document.getElementById('eyeBtn').addEventListener('click',function(){
  const i=document.getElementById('pwInput');i.type=i.type==='password'?'text':'password';this.textContent=i.type==='password'?'👁':'🙈';
});
function clearHist(){history=[];localStorage.removeItem('pw_hist');renderHist();toast('History cleared');}

renderGen();renderHist();update('');
</script>
</body>
</html>
