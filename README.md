<!DOCTYPE html><html lang="id"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Laporan Collection</title>
<style>
*{box-sizing:border-box}body{font-family:system-ui,sans-serif;margin:0;background:#f1f5f9;color:#0f172a}
header{background:#0f4c81;color:#fff;padding:12px 16px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px}
main{max-width:1000px;margin:auto;padding:12px}.card{background:#fff;border-radius:10px;padding:14px;margin-bottom:12px;box-shadow:0 1px 3px #0002}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}label{font-size:12px;color:#475569;display:block;margin-top:8px}
input,select{width:100%;padding:8px;border:1px solid #cbd5e1;border-radius:6px;font-size:15px}
button{padding:8px 12px;border:0;border-radius:6px;background:#0f4c81;color:#fff;cursor:pointer;font-size:14px}
button.g{background:#64748b}button.r{background:#dc2626}button.ok{background:#16a34a}button.t{background:#1e3a5f}button.on{background:#f59e0b;color:#000}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:0 12px}
table{width:100%;border-collapse:collapse;font-size:13px}td,th{border-bottom:1px solid #e2e8f0;padding:6px;text-align:right}td:first-child,th:first-child,td:nth-child(2),th:nth-child(2){text-align:left}
tfoot td{font-weight:700;background:#e0f2fe}pre{white-space:pre-wrap;background:#f8fafc;padding:10px;border-radius:6px;font-size:13px}
#modal{display:none;position:fixed;inset:0;background:#0008;align-items:center;justify-content:center;z-index:9}#modal .card{width:95%;max-width:620px;max-height:90vh;overflow:auto}
.ro{background:#f1f5f9;font-weight:700}.hide{display:none}
#login{max-width:340px;margin:12vh auto}
</style></head><body>

<div id="login" class="card"><h2 style="margin-top:0">🔐 Masuk Aplikasi</h2>
<label>Password</label><input type="password" id="pw" onkeydown="if(event.key==='Enter')doLogin()">
<div class="row" style="margin-top:12px"><button onclick="doLogin()">Masuk</button></div>
<small id="lerr" style="color:#dc2626"></small></div>

<div id="app" class="hide">
<header><b id="ttl">📊 Laporan Collection</b>
<div class="row"><button class="t" id="tabD" onclick="tab('D')">📈 Dashboard Supervisor</button><button class="t" id="tabI" onclick="tab('I')">📝 Input Salesman</button>
<button class="g" id="btnSet" onclick="openSet()">⚙️ Setting</button><button class="r" onclick="logout()">Keluar</button></div></header>
<main>
<div class="card"><div class="row">
<button class="g" onclick="shift(-1)">◀ Sebelumnya</button><input type="date" id="tgl" style="width:auto" onchange="loadDate()">
<button class="g" onclick="shift(1)">Berikutnya ▶</button><button class="g" onclick="today()">Hari ini</button></div>
<div id="hdr" style="margin-top:8px;font-weight:600"></div></div>

<section id="vI"><div class="card"><h3 style="margin:0 0 4px">Input Laporan Collection Salesman</h3>
<div class="grid"><div><label>Salesman</label><select id="sales" onchange="loadForm()"></select></div>
<div><label>Label hasil (mis. 7 Slm)</label><input id="lbl" value="7 Slm"></div></div>
<div class="grid">
<div><label>Giro (Rp)</label><input data-k="giro" inputmode="numeric"></div>
<div><label>Jumlah lembar giro</label><input data-k="lbr" inputmode="numeric"></div>
<div><label>Transfer (Rp)</label><input data-k="transfer" inputmode="numeric"></div>
<div><label>Tunai - MB (Rp)</label><input data-k="mb" inputmode="numeric"></div>
<div><label>Tunai - Non MB (Rp)</label><input data-k="nonmb" inputmode="numeric"></div>
<div><label>Setor Mandiri (Rp)</label><input data-k="mandiri" inputmode="numeric"></div>
<div><label>Setor BCA (Rp)</label><input data-k="bca" inputmode="numeric"></div>
<div><label>Setor BRI Link (Rp)</label><input data-k="bri" inputmode="numeric"></div>
<div><label>Total Collection (otomatis)</label><input id="o_total" class="ro" readonly></div>
<div><label>Tunai (otomatis)</label><input id="o_tunai" class="ro" readonly></div>
<div><label>Sisa ke SPO (otomatis)</label><input id="o_sisa" class="ro" readonly></div></div>
<div class="row" style="margin-top:12px"><button class="ok" onclick="save()">💾 Simpan</button><button class="r" onclick="delRep()">Hapus laporan ini</button></div></div></section>

<section id="vD"><div class="card"><h3 style="margin:0 0 6px">Rekap & TOTAL Semua Salesman</h3><div style="overflow:auto"><table id="tbl"></table></div></div>
<div class="card"><h3 style="margin:0 0 6px">Teks Laporan</h3>
<div class="row"><label style="margin:0">Kepada</label><input id="to" value="Pak Ardan" style="width:140px"><label style="margin:0">Cc</label><input id="cc" value="Pak Garuda" style="width:140px">
<select id="pick" style="width:auto" onchange="makeText()"></select><button onclick="copyT()">📋 Salin</button></div><pre id="txt"></pre></div>
<div class="card"><div class="row"><button class="g" onclick="exp()">⬇ Backup data</button><label style="margin:0">Restore: <input type="file" accept=".json" onchange="imp(this)"></label></div>
<small>Data tersimpan di browser perangkat ini. Backup secara berkala.</small></div></section>
</main></div>

<div id="askm" style="display:none;position:fixed;inset:0;background:#0008;align-items:center;justify-content:center;z-index:99"><div class="card" style="width:92%;max-width:340px"><h3 style="margin-top:0">🔒 Khusus Supervisor</h3><label>Password Supervisor</label><input type="password" id="apw" onkeydown="if(event.key==='Enter')askOk()"><small id="aerr" style="color:#dc2626"></small><div class="row" style="margin-top:12px"><button onclick="askOk()">Buka</button><button class="g" onclick="askNo()">Batal</button></div></div></div>
<div id="modal"><div class="card"><h3 style="margin-top:0">Setting</h3>
<b>Password Khusus Supervisor (buka Dashboard &amp; Setting)</b><div class="row" style="margin:6px 0 14px"><input id="spw" style="flex:1"><button class="ok" onclick="saveSpw()">Simpan</button></div><b>Salesman</b>
<div class="row" style="margin-top:6px"><input id="nk" placeholder="Kode" style="width:90px"><input id="nn" placeholder="Nama salesman" style="flex:1"><button class="ok" onclick="addS()">Tambah</button></div>
<table id="stbl" style="margin:8px 0 16px"></table>
<b>Password Masuk Aplikasi</b>
<div class="row" style="margin-top:6px"><input id="pl" placeholder="Nama/label" style="width:130px"><input id="pp" placeholder="Password" style="width:120px">
<select id="pr" style="width:auto" onchange="pcode()"><option value="sup">Supervisor</option><option value="sls">Salesman</option></select><select id="pc" style="width:auto" class="hide"></select><button class="ok" onclick="addP()">Tambah</button></div>
<small>Supervisor: akses dashboard, input &amp; setting. Salesman: hanya input laporan miliknya.</small>
<table id="ptbl" style="margin-top:8px"></table>
<button class="g" style="margin-top:12px" onclick="closeSet()">Tutup</button></div></div>

<script>
const K=['giro','lbr','transfer','mb','nonmb','mandiri','bca','bri'];
let S=JSON.parse(localStorage.getItem('sales')||'null')||[{k:'SS01',n:'Agus Prayudi'}];
let R=JSON.parse(localStorage.getItem('rep')||'{}');
let P=JSON.parse(localStorage.getItem('pws')||'null')||[{l:'Supervisor',p:'admin123',r:'sup',c:''}];
let U=null,UNL=false,SPW=localStorage.getItem('supw')||'admin123',CB=null;
const $=id=>document.getElementById(id),fmt=n=>'Rp '+Math.round(n).toLocaleString('id-ID'),num=v=>parseInt(String(v||'').replace(/\D/g,''))||0;
const sv=()=>{localStorage.setItem('sales',JSON.stringify(S));localStorage.setItem('rep',JSON.stringify(R));localStorage.setItem('pws',JSON.stringify(P))};
const esc=s=>String(s).replace(/"/g,'&quot;');
const hari=['Minggu','Senin','Selasa','Rabu','Kamis','Jumat','Sabtu'],bln=['Januari','Februari','Maret','April','Mei','Juni','Juli','Agustus','September','Oktober','November','Desember'];
function tglTxt(s){const d=new Date(s+'T00:00:00');return `${hari[d.getDay()]}/${d.getDate()} ${bln[d.getMonth()]} ${d.getFullYear()}`}
function iso(d){return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')}

function doLogin(){const u=P.find(x=>x.p===$('pw').value);if(!u){$('lerr').textContent='Password salah';return}
U=u;sessionStorage.setItem('u',JSON.stringify(u));$('lerr').textContent='';$('pw').value='';start()}
function logout(){U=null;UNL=false;sessionStorage.removeItem('u');$('app').classList.add('hide');$('login').classList.remove('hide')}
function start(){$('login').classList.add('hide');$('app').classList.remove('hide');const sup=U.r==='sup';
['tabD','tabI','btnSet'].forEach(i=>$(i).classList.toggle('hide',!sup));
$('ttl').textContent=sup?'📊 Supervisor – Laporan Collection':'📝 Input Collection – '+U.l;
if(!$('tgl').value)$('tgl').value=iso(new Date());tab('I');loadDate()}
function ask(cb){CB=cb;$('apw').value='';$('aerr').textContent='';$('askm').style.display='flex';setTimeout(()=>$('apw').focus(),50)}
function askOk(){if($('apw').value===SPW){UNL=true;$('askm').style.display='none';const f=CB;CB=null;f&&f()}else $('aerr').textContent='Password Supervisor salah'}
function askNo(){$('askm').style.display='none';CB=null}
function tab(t){if(U.r!=='sup')t='I';if(t==='D'&&!UNL)return ask(()=>tab('D'));$('vD').classList.toggle('hide',t!=='D');$('vI').classList.toggle('hide',t!=='I');
$('tabD').classList.toggle('on',t==='D');$('tabI').classList.toggle('on',t==='I')}
function today(){$('tgl').value=iso(new Date());loadDate()}
function shift(n){const d=new Date($('tgl').value+'T00:00:00');d.setDate(d.getDate()+n);$('tgl').value=iso(d);loadDate()}
function calc(r){const tunai=r.mb+r.nonmb,total=r.giro+r.transfer+tunai,setor=r.mandiri+r.bca+r.bri,sisa=tunai-setor;return{tunai,total,setor,sisa,pct:total?sisa/total*100:0}}
function cur(){const r={};document.querySelectorAll('[data-k]').forEach(i=>r[i.dataset.k]=num(i.value));return r}
document.addEventListener('input',e=>{if(e.target.dataset&&e.target.dataset.k){const i=e.target;i.value=num(i.value)?num(i.value).toLocaleString('id-ID'):(i.value?'0':'');recalc()}});
function recalc(){const c=calc(cur());$('o_total').value=fmt(c.total);$('o_tunai').value=fmt(c.tunai);$('o_sisa').value=fmt(c.sisa)+' ('+c.pct.toFixed(2).replace('.',',')+'%)'}
function fillSel(){const list=U&&U.r==='sls'?S.filter(s=>s.k===U.c):S;const v=$('sales').value;
$('sales').innerHTML=list.map(s=>`<option value="${esc(s.k)}">${s.k} - ${s.n}</option>`).join('');if(list.some(s=>s.k==v))$('sales').value=v}
function loadForm(){const d=$('tgl').value,r=(R[d]||{})[$('sales').value];document.querySelectorAll('[data-k]').forEach(i=>{const v=r?r[i.dataset.k]:0;i.value=v?v.toLocaleString('id-ID'):''});if(r&&r.lbl)$('lbl').value=r.lbl;recalc()}
function loadDate(){$('hdr').textContent='H/T : '+tglTxt($('tgl').value);fillSel();loadForm();rekap()}
function save(){const d=$('tgl').value;if(!$('sales').value)return alert('Salesman belum dipilih');R[d]=R[d]||{};R[d][$('sales').value]={...cur(),lbl:$('lbl').value};sv();rekap();alert('Tersimpan')}
function delRep(){const d=$('tgl').value;if(R[d]&&R[d][$('sales').value]&&confirm('Hapus laporan ini?')){delete R[d][$('sales').value];sv();loadForm();rekap()}}
function sum(d){const t={};K.forEach(k=>t[k]=0);Object.values(R[d]||{}).forEach(r=>K.forEach(k=>t[k]+=r[k]||0));return t}
function rekap(){const d=$('tgl').value,rows=R[d]||{};let h='<tr><th>Kode</th><th>Salesman</th><th>Total</th><th>Giro</th><th>Transfer</th><th>Tunai</th><th>Setor</th><th>Sisa SPO</th><th>%</th></tr>';
S.forEach(s=>{const r=rows[s.k];if(!r)return;const c=calc(r);h+=`<tr><td>${s.k}</td><td>${s.n}</td><td>${fmt(c.total)}</td><td>${fmt(r.giro)}</td><td>${fmt(r.transfer)}</td><td>${fmt(c.tunai)}</td><td>${fmt(c.setor)}</td><td>${fmt(c.sisa)}</td><td>${c.pct.toFixed(2)}%</td></tr>`});
const t=sum(d),c=calc(t);h+=`<tfoot><tr><td colspan=2>TOTAL</td><td>${fmt(c.total)}</td><td>${fmt(t.giro)}</td><td>${fmt(t.transfer)}</td><td>${fmt(c.tunai)}</td><td>${fmt(c.setor)}</td><td>${fmt(c.sisa)}</td><td>${c.pct.toFixed(2)}%</td></tr></tfoot>`;$('tbl').innerHTML=h;
const pv=$('pick').value;$('pick').innerHTML='<option value="ALL">TOTAL semua salesman</option>'+S.filter(s=>rows[s.k]).map(s=>`<option value="${esc(s.k)}">${s.k} - ${s.n}</option>`).join('');if([...$('pick').options].some(o=>o.value==pv))$('pick').value=pv;makeText()}
function makeText(){const d=$('tgl').value;let r,name,lbl='7 Slm';const p=$('pick').value||'ALL';
if(p==='ALL'){r=sum(d);name='TOTAL SEMUA SALESMAN'}else{r=(R[d]||{})[p];if(!r){$('txt').textContent='';return}name='SS '+S.find(s=>s.k==p).n;lbl=r.lbl||lbl}
const c=calc(r),f=fmt;
$('txt').textContent=`H/T : ${tglTxt(d)}\n\nDear ${$('to').value}\nCc ${$('cc').value}\n\nBerikut hasil collection ${name}\n\nHasil Collection ${lbl} : ${f(c.total)}\nGiro           : ${f(r.giro)} (${r.lbr||0} lbr)\nTransfer       : ${f(r.transfer)}\n\nTunai          : ${f(c.tunai)}\nMB             : ${f(r.mb)}\nNon MB         : ${f(r.nonmb)}\n\nSetor Mandiri  : ${f(r.mandiri)}\nSetor BCA      : ${f(r.bca)}\nSetor BRI Link : ${f(r.bri)}\nSisa ke SPO    : ${f(c.sisa)} (${c.pct.toFixed(2).replace('.',',')}%)\n\nTerima kasih`}
['to','cc'].forEach(i=>$(i).addEventListener('input',makeText));
function copyT(){navigator.clipboard.writeText($('txt').textContent).then(()=>alert('Tersalin'))}

function openSet(){if(!UNL)return ask(openSet);$('spw').value=SPW;$('modal').style.display='flex';rs();rp();pcode()}
function closeSet(){$('modal').style.display='none';fillSel();loadForm();rekap()}
function rs(){$('stbl').innerHTML='<tr><th>Kode</th><th>Nama</th><th></th></tr>'+S.map((s,i)=>`<tr><td><input value="${esc(s.k)}" onchange="editK(${i},this.value)"></td><td><input value="${esc(s.n)}" onchange="S[${i}].n=this.value;sv()"></td><td><button class="r" onclick="delS(${i})">Hapus</button></td></tr>`).join('')}
function editK(i,v){v=v.trim();if(!v||S.some((s,j)=>j!=i&&s.k==v)){alert('Kode kosong/sudah ada');rs();return}const o=S[i].k;S[i].k=v;Object.values(R).forEach(d=>{if(d[o]){d[v]=d[o];delete d[o]}});P.forEach(p=>{if(p.c==o)p.c=v});sv();rp();pcode()}
function addS(){const k=$('nk').value.trim(),n=$('nn').value.trim();if(!k||!n)return alert('Isi kode & nama');if(S.some(s=>s.k==k))return alert('Kode sudah ada');S.push({k,n});sv();$('nk').value=$('nn').value='';rs();pcode();rp()}
function delS(i){if(confirm('Hapus salesman '+S[i].n+'?')){S.splice(i,1);sv();rs();pcode();rp()}}
function saveSpw(){const v=$('spw').value.trim();if(!v)return alert('Tidak boleh kosong');SPW=v;localStorage.setItem('supw',v);alert('Password Supervisor diubah')}
function pcode(){const sl=$('pr').value==='sls';$('pc').classList.toggle('hide',!sl);$('pc').innerHTML=S.map(s=>`<option value="${esc(s.k)}">${s.k} - ${s.n}</option>`).join('')}
function opts(sel){return S.map(s=>`<option value="${esc(s.k)}" ${s.k==sel?'selected':''}>${s.k} - ${s.n}</option>`).join('')}
function rp(){$('ptbl').innerHTML='<tr><th>Label</th><th>Password</th><th>Role</th><th></th></tr>'+P.map((p,i)=>`<tr><td><input value="${esc(p.l)}" onchange="P[${i}].l=this.value;sv()"></td><td><input value="${esc(p.p)}" onchange="editPw(${i},this.value)"></td>
<td style="text-align:left"><select onchange="P[${i}].r=this.value;if(this.value=='sls'&&!P[${i}].c)P[${i}].c=(S[0]||{}).k||'';sv();rp()"><option value="sup" ${p.r=='sup'?'selected':''}>Supervisor</option><option value="sls" ${p.r=='sls'?'selected':''}>Salesman</option></select>
${p.r=='sls'?`<select onchange="P[${i}].c=this.value;sv()">${opts(p.c)}</select>`:''}</td><td><button class="r" onclick="delP(${i})">Hapus</button></td></tr>`).join('')}
function dupPw(v,i){return P.some((p,j)=>j!=i&&p.p===v)}
function editPw(i,v){v=v.trim();if(!v||dupPw(v,i)){alert('Password kosong/sudah dipakai');rp();return}P[i].p=v;sv()}
function addP(){const l=$('pl').value.trim(),p=$('pp').value.trim(),r=$('pr').value;if(!l||!p)return alert('Isi label & password');if(dupPw(p,-1))return alert('Password sudah dipakai');
if(r==='sls'&&!$('pc').value)return alert('Tambah salesman dulu');P.push({l,p,r,c:r==='sls'?$('pc').value:''});sv();$('pl').value=$('pp').value='';rp()}
function delP(i){if(P[i].r==='sup'&&P.filter(x=>x.r==='sup').length<2)return alert('Minimal harus ada 1 password Supervisor');if(confirm('Hapus password '+P[i].l+'?')){P.splice(i,1);sv();rp()}}
function exp(){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify({S,R,P})]));a.download='backup-collection.json';a.click()}
function imp(el){const f=el.files[0];if(!f)return;f.text().then(t=>{const j=JSON.parse(t);S=j.S;R=j.R;if(j.P)P=j.P;sv();loadDate()})}
document.addEventListener('DOMContentLoaded',()=>{});const su=sessionStorage.getItem('u');if(su){const x=JSON.parse(su);U=P.find(p=>p.p===x.p);if(U)start()}
</script></body></html>
