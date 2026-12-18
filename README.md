‎<!DOCTYPE html>
‎<html lang="bn">
‎<head>
‎<meta charset="UTF-8">
‎<meta name="viewport" content="width=device-width, initial-scale=1.0">
‎<title>ডাঃ মোঃ আকিমুল ইসলাম মোহন</title>
‎<style>
‎*{box-sizing:border-box;font-family:Arial,sans-serif}
‎body{margin:0;background:#f1f5f9;color:#0f172a}
‎.bar{max-width:210mm;margin:8px auto;padding:10px;background:#fff;border-radius:8px;display:flex;flex-wrap:wrap;gap:6px;justify-content:space-between}
‎button,select,input,textarea{font-size:13.5px;padding:7px 9px;border:1px solid #cbd5e1;border-radius:6px}
‎button{background:#0b5ed7;color:#fff;border:none;font-weight:700;cursor:pointer}
‎button.g{background:#0f766e}button.r{background:#dc2626;padding:3px 7px;font-size:12px}button.s{background:#e2e8f0;color:#0f172a}
‎.sheet{width:210mm;min-height:297mm;margin:0 auto 20px;background:#fff;padding:12mm;display:flex;flex-direction:column;justify-content:space-between}
‎.head{display:flex;justify-content:space-between;border-bottom:3px solid #0b5ed7;padding-bottom:8px}
‎.head h1{margin:0;font-size:20px;color:#0b5ed7}.head p{margin:2px 0;font-size:12px;color:#334155}
‎.badge{background:#ecfdf5;color:#065f46;border:1px solid #a7f3d0;padding:3px 7px;border-radius:5px;font-size:11.5px;font-weight:700;display:inline-block;margin-top:4px}
‎.pbar{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:6px;margin:8px 0;padding:7px;background:#f8fafc;border:1px solid #cbd5e1;border-radius:6px}
‎.pbar input{width:100%;border:none;border-bottom:1px dashed #94a3b8;background:transparent;padding:3px}
‎.body{display:grid;grid-template-columns:34% 66%;gap:12px;flex:1}
‎.left{border-right:1.5px solid #cbd5e1;padding-right:10px}
‎.st{font-size:13px;font-weight:700;color:#0b5ed7;border-bottom:1px solid #e2e8f0;margin:8px 0 4px;padding-bottom:2px}
‎textarea{width:100%;min-height:55px;resize:vertical}
‎table{width:100%;border-collapse:collapse;font-size:12.5px}
‎th,td{border-bottom:1px solid #e2e8f0;padding:5px 4px;text-align:left}
‎th{background:#f1f5f9}
‎.qadd{margin-top:10px;padding:8px;background:#f8fafc;border:1px dashed #94a3b8;border-radius:6px;display:grid;grid-template-columns:2fr 1fr 1fr auto;gap:5px}
‎.foot{border-top:2px solid #0b5ed7;padding-top:6px;display:flex;justify-content:space-between;align-items:flex-end;font-size:11.5px}
‎.sig{border-top:1px solid #000;margin-top:30px;padding-top:3px;font-weight:700;min-width:170px;text-align:center}
‎@media(max-width:768px){.sheet{width:auto;min-height:auto;margin:8px;padding:12px}.head,.body,.foot{display:block}.left{border-right:none;border-bottom:1px solid #cbd5e1;padding-bottom:10px;margin-bottom:10px}.pbar,.qadd{grid-template-columns:1fr 1fr}}
‎@media print{.bar,.qadd,.np{display:none!important}.sheet{width:100%;margin:0;padding:6mm}.head,.foot{display:flex}.body{display:grid;grid-template-columns:34% 66%}.left{border-right:1.5px solid #cbd5e1;border-bottom:none}.pbar{grid-template-columns:2fr 1fr 1fr 1fr}input,textarea{border:none!important;padding:1px}}
‎</style>
‎</head>
‎<body>
‎<div class="bar np">
‎  <div>
‎    <select id="pkg">
‎      <option value="">-- অটো প্যাকেজ --</option>
‎      <option value="sinus">সাইনাস ও নাক বন্ধ</option>
‎      <option value="tonsil">টনসিল ও গলা ব্যথা</option>
‎      <option value="ear">কানের ইনফেকশন / পুঁজ</option>
‎      <option value="vertigo">মাথা ঘোরা (Vertigo)</option>
‎    </select>
‎    <button class="g" onclick="loadPkg()">লোড</button>
‎    <button class="s" onclick="resetAll()">রিসেট</button>
‎  </div>
‎  <button onclick="window.print()">প্রিন্ট / PDF</button>
‎</div>
‎<div class="sheet">
‎  <div>
‎    <div class="head">
‎      <div>
‎        <h1>ডাঃ মোঃ আকিমুল ইসলাম মোহন</h1>
‎        <p><strong>MBBS, BCS (Health), MS (ENT)</strong></p>
‎        <p>নাক-কান-গলা রোগ বিশেষজ্ঞ ও হেড-নেক সার্জন</p>
‎        <p>Rangpur Medical College Hospital</p>
‎        <div class="badge">পপুলার ডায়াগনস্টিক সেন্টার লিঃ, রংপুর — ভবন ৩, রুম ৩০৫</div>
‎      </div>
‎      <div style="text-align:right">
‎        <p><strong>ENT &amp; Head-Neck Surgery</strong></p>
‎        <p>Mobile: 01843786648</p>
‎        <p>WhatsApp: 01921897195</p>
‎        <p>Assistant: 01886786648</p>
‎      </div>
‎    </div>
‎    <div class="pbar">
‎      <input id="pn" placeholder="রোগীর নাম">
‎      <input id="pa" placeholder="বয়স">
‎      <input id="pw" placeholder="ওজন (কেজি)">
‎      <input id="pd" type="date">
‎    </div>
‎    <div class="body">
‎      <div class="left">
‎        <div class="st">মূল সমস্যা (C/C)</div>
‎        <textarea id="cc" placeholder="নাক বন্ধ, সর্দি, গলা ব্যথা..."></textarea>
‎        <div class="st">টেস্ট (Investigations)</div>
‎        <div class="np" style="display:flex;gap:4px;margin-bottom:5px">
‎          <input id="tin" list="tlist" style="flex:1" placeholder="টেস্ট লিখুন বা বাছুন">
‎          <button class="g" onclick="addT()">+</button>
‎        </div>
‎        <datalist id="tlist">
‎          <option value="CBC with ESR"><option value="X-Ray PNS (OM View)"><option value="Nasal Endoscopy"><option value="Pure Tone Audiometry (PTA)"><option value="Tympanometry"><option value="CT Scan of PNS"><option value="USG of Neck">
‎        </datalist>
‎        <div id="tl" style="font-size:12.5px"></div>
‎        <div class="st">পরামর্শ (Advice)</div>
‎        <textarea id="adv" placeholder="গরম পানির ভাপ নিন, ঠান্ডা এড়িয়ে চলুন..."></textarea>
‎        <div class="st">পরবর্তী সাক্ষাৎ</div>
‎        <input id="nv" style="width:100%" placeholder="৭ দিন পর / রিপোর্ট সহ">
‎      </div>
‎      <div>
‎        <div style="font-size:22px;font-weight:800;color:#0f766e">℞</div>
‎        <table>
‎          <thead><tr><th>#</th><th>ওষুধের নাম</th><th>নিয়ম</th><th>দিন</th><th class="np"></th></tr></thead>
‎          <tbody id="mb"></tbody>
‎        </table>
‎        <div class="qadd np">
‎          <input id="mn" list="mlist" placeholder="ওষুধের নাম লিখুন">
‎          <input id="md" list="dlist" placeholder="১+০+১">
‎          <input id="my" placeholder="৭ দিন">
‎          <button onclick="addM()">যোগ</button>
‎        </div>
‎        <datalist id="mlist">
‎          <option value="Tab. Fexofenadine 120mg"><option value="Tab. Bilastine 20mg"><option value="Tab. Montelukast 10mg"><option value="Spray Fluticasone Nasal Spray"><option value="Drops Ciprofloxacin Ear Drops"><option value="Cap. Amoxicillin + Clavulanate 625mg"><option value="Tab. Cefuroxime 500mg"><option value="Tab. Azithromycin 500mg"><option value="Tab. Paracetamol 500mg"><option value="Tab. Betahistine 16mg"><option value="Cap. Esomeprazole 20mg">
‎        </datalist>
‎        <datalist id="dlist">
‎          <option value="১+০+১ (খাবার পর)"><option value="০+০+১ (রাতে)"><option value="১+০+০ (সকালে)"><option value="২ স্প্রে × ২ বার"><option value="৩ ফোঁটা × ৩ বার">
‎        </datalist>
‎      </div>
‎    </div>
‎  </div>
‎  <div class="foot">
‎    <div>চেম্বার: পপুলার ডায়াগনস্টিক সেন্টার লিঃ, রংপুর (ভবন ৩, রুম ৩০৫) • ০১৮৪৩৭৮৬৬৪৮</div>
‎    <div class="sig">ডাঃ মোঃ আকিমুল ইসলাম মোহন</div>
‎  </div>
‎</div>
‎<script>
‎const P={
‎  sinus:{cc:"নাক বন্ধ, সাইনাসের চাপ ও মাথাব্যথা",t:["X-Ray PNS (OM View)","CBC with ESR"],adv:"গরম পানির ভাপ নিন। ঠান্ডা ও ধুলাবালি এড়িয়ে চলুন।",nv:"১৪ দিন পর",m:[["Tab. Fexofenadine 120mg","০+০+১ (রাতে)","১৪ দিন"],["Spray Fluticasone Nasal Spray","২ স্প্রে × ২ বার","১ মাস"],["Tab. Paracetamol 500mg","১+০+১ (প্রয়োজনে)","৫ দিন"]]},
‎  tonsil:{cc:"গলা ব্যথা, ঢোক গিলতে কষ্ট ও জ্বর",t:["CBC with ESR"],adv:"কুসুম গরম লবণ পানিতে গড়গড়া করুন।",nv:"৭ দিন পর",m:[["Cap. Amoxicillin + Clavulanate 625mg","১+০+১ (খাবার পর)","৭ দিন"],["Tab. Paracetamol 500mg","১+০+১ (খাবার পর)","৫ দিন"]]},
‎  ear:{cc:"কানে ব্যথা ও পুঁজ/স্রাব",t:["Pure Tone Audiometry (PTA)","Tympanometry"],adv:"কানে পানি ঢুকতে দেবেন না। কটন বাড ব্যবহার করবেন না।",nv:"৭ দিন পর",m:[["Drops Ciprofloxacin Ear Drops","৩ ফোঁটা × ৩ বার","৭ দিন"],["Tab. Azithromycin 500mg","১+০+০ (খাবার পর)","৫ দিন"]]},
‎  vertigo:{cc:"মাথা ঘোরা ও ভারসাম্যহীনতা",t:["Pure Tone Audiometry (PTA)"],adv:"হঠাৎ উঠে দাঁড়াবেন না।",nv:"১৪ দিন পর",m:[["Tab. Betahistine 16mg","১+০+১ (খাবার পর)","১৪ দিন"]]}
‎};
‎let meds=[],tests=[];
‎document.getElementById("pd").valueAsDate=new Date();
‎function render(){
‎  document.getElementById("mb").innerHTML=meds.map((x,i)=>`<tr><td>${i+1}</td><td><b>${x[0]}</b></td><td>${x[1]}</td><td>${x[2]}</td><td class="np"><button class="r" onclick="meds.splice(${i},1);render()">×</button></td></tr>`).join("");
‎  document.getElementById("tl").innerHTML=tests.map((x,i)=>`<div style="display:flex;justify-content:space-between;padding:2px 0"><span>• ${x}</span><button class="r np" onclick="tests.splice(${i},1);render()">×</button></div>`).join("");
‎}
‎function addM(){
‎  let n=document.getElementById("mn").value.trim();if(!n)return;
‎  meds.push([n,document.getElementById("md").value||"১+০+১ (খাবার পর)",document.getElementById("my").value||"৭ দিন"]);
‎  document.getElementById("mn").value="";document.getElementById("md").value="";document.getElementById("my").value="";render();
‎}
‎function addT(){
‎  let v=document.getElementById("tin").value.trim();if(!v)return;
‎  if(!tests.includes(v))tests.push(v);document.getElementById("tin").value="";render();
‎}
‎function loadPkg(){
‎  let k=document.getElementById("pkg").value;if(!P[k])return;
‎  document.getElementById("cc").value=P[k].cc;document.getElementById("adv").value=P[k].adv;document.getElementById("nv").value=P[k].nv;
‎  tests=[...P[k].t];meds=P[k].m.map(a=>[...a]);render();
‎}
‎function resetAll(){meds=[];tests=[];["pn","pa","pw","cc","adv","nv"].forEach(i=>document.getElementById(i).value="");render();}
‎</script>
‎</body>
‎</html>
‎
