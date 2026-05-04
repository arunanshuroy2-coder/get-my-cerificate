<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Certificate of Participation</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300&family=Montserrat:wght@300;400;500&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
  :root {
    --gold: #C9A84C;
    --gold-light: #E8C97A;
    --gold-dark: #9A7530;
    --cream: #FDF8EE;
    --deep: #1A1208;
    --ink: #2C2010;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background: #0e0b06;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-family: 'Montserrat', sans-serif;
    overflow-x: hidden;
  }
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(201,168,76,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(201,168,76,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none;
  }

  /* FORM */
  .form-section {
    position: relative; z-index: 10;
    display: flex; flex-direction: column; align-items: center;
    padding: 20px; width: 100%; max-width: 520px;
    animation: fadeUp 0.8s ease both;
  }
  @keyframes fadeUp { from{opacity:0;transform:translateY(30px)} to{opacity:1;transform:translateY(0)} }
  .form-badge { font-size:10px; font-weight:500; letter-spacing:4px; color:var(--gold); text-transform:uppercase; margin-bottom:12px; opacity:.8; }
  .form-title { font-family:'Playfair Display',serif; font-size:clamp(28px,6vw,44px); color:var(--cream); text-align:center; line-height:1.2; margin-bottom:6px; }
  .form-title span { color:var(--gold); font-style:italic; }
  .form-subtitle { font-family:'Cormorant Garamond',serif; font-size:16px; color:rgba(253,248,238,.5); text-align:center; margin-bottom:36px; font-style:italic; }
  .input-group { position:relative; width:100%; margin-bottom:16px; }
  .input-group label { display:block; font-size:10px; font-weight:500; letter-spacing:3px; color:var(--gold); text-transform:uppercase; margin-bottom:8px; }
  .input-group input {
    width:100%; padding:16px 20px;
    background:rgba(201,168,76,.05); border:1px solid rgba(201,168,76,.2); border-radius:2px;
    color:var(--cream); font-family:'Cormorant Garamond',serif; font-size:20px; font-weight:300; letter-spacing:1px;
    outline:none; transition:all .3s ease;
  }
  .input-group input::placeholder { color:rgba(253,248,238,.2); font-style:italic; }
  .input-group input:focus { border-color:var(--gold); background:rgba(201,168,76,.08); box-shadow:0 0 0 1px rgba(201,168,76,.3); }
  .input-group input.error { border-color:#e05a5a !important; }
  .divider-line { width:100%; display:flex; align-items:center; gap:12px; margin:8px 0 24px; }
  .divider-line::before,.divider-line::after { content:''; flex:1; height:1px; background:linear-gradient(90deg,transparent,rgba(201,168,76,.3),transparent); }
  .divider-dot { width:4px; height:4px; background:var(--gold); border-radius:50%; opacity:.6; }
  .generate-btn {
    width:100%; padding:18px;
    background:linear-gradient(135deg,var(--gold-dark),var(--gold),var(--gold-light),var(--gold)); background-size:300% 300%;
    border:none; border-radius:2px; color:var(--deep);
    font-family:'Montserrat',sans-serif; font-size:11px; font-weight:500; letter-spacing:4px; text-transform:uppercase;
    cursor:pointer; transition:all .4s ease; animation:shimmer 4s ease infinite;
  }
  @keyframes shimmer { 0%,100%{background-position:0% 50%} 50%{background-position:100% 50%} }
  .generate-btn:hover { transform:translateY(-2px); box-shadow:0 8px 32px rgba(201,168,76,.4); letter-spacing:5px; }
  .generate-btn:active { transform:translateY(0); }

  /* OVERLAY */
  #cert-overlay {
    display:none; position:fixed; inset:0;
    background:rgba(10,8,3,.92); z-index:100;
    align-items:center; justify-content:center;
    padding:20px; overflow-y:auto;
  }
  #cert-overlay.active { display:flex; animation:fadeIn .3s ease both; }
  @keyframes fadeIn { from{opacity:0} to{opacity:1} }
  .cert-wrapper { display:flex; flex-direction:column; align-items:center; gap:22px; animation:scaleIn .5s cubic-bezier(.34,1.56,.64,1) both; }
  @keyframes scaleIn { from{opacity:0;transform:scale(.85)} to{opacity:1;transform:scale(1)} }

  /* CERTIFICATE */
  #certificate {
    width:820px; max-width:calc(100vw - 40px);
    aspect-ratio:1.414/1;
    background:var(--cream); position:relative; overflow:hidden;
    box-shadow:0 40px 120px rgba(0,0,0,.8), 0 0 0 1px rgba(201,168,76,.3);
  }
  #certificate::before {
    content:''; position:absolute; inset:0; pointer-events:none; z-index:1;
    background:
      radial-gradient(ellipse at 20% 20%,rgba(201,168,76,.07) 0%,transparent 60%),
      radial-gradient(ellipse at 80% 80%,rgba(201,168,76,.07) 0%,transparent 60%);
  }
  .cert-border-outer { position:absolute; inset:16px; border:2px solid var(--gold); z-index:2; }
  .cert-border-inner { position:absolute; inset:23px; border:1px solid rgba(201,168,76,.35); z-index:2; }
  .corner { position:absolute; width:52px; height:52px; z-index:3; }
  .corner svg { width:100%; height:100%; }
  .corner-tl { top:10px; left:10px; }
  .corner-tr { top:10px; right:10px; transform:scaleX(-1); }
  .corner-bl { bottom:10px; left:10px; transform:scaleY(-1); }
  .corner-br { bottom:10px; right:10px; transform:scale(-1,-1); }
  .cert-watermark { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; z-index:3; opacity:.045; pointer-events:none; }
  .cert-watermark svg { width:55%; height:55%; }
  .cert-content { position:relative; z-index:4; display:flex; flex-direction:column; align-items:center; justify-content:center; height:100%; padding:48px 72px 36px; text-align:center; }
  .cert-top-ornament { display:flex; align-items:center; gap:10px; margin-bottom:4px; }
  .cert-top-ornament .line { width:70px; height:1px; background:linear-gradient(90deg,transparent,var(--gold)); }
  .cert-top-ornament .line.r { background:linear-gradient(90deg,var(--gold),transparent); }
  .cert-top-ornament span { font-family:'Cormorant Garamond',serif; font-size:11px; letter-spacing:5px; color:var(--gold-dark); text-transform:uppercase; }
  .cert-org { font-size:9px; font-weight:500; letter-spacing:4px; color:var(--gold-dark); text-transform:uppercase; opacity:.8; margin-bottom:10px; }
  .cert-title { font-family:'Playfair Display',serif; font-size:clamp(24px,4.8vw,40px); color:var(--ink); font-weight:700; letter-spacing:3px; text-transform:uppercase; line-height:1.1; margin-bottom:2px; }
  .cert-of { font-family:'Cormorant Garamond',serif; font-size:clamp(14px,2.6vw,20px); color:var(--gold-dark); font-style:italic; letter-spacing:5px; margin-bottom:14px; }
  .cert-divider { display:flex; align-items:center; gap:10px; margin-bottom:12px; width:65%; }
  .cert-divider::before { content:''; flex:1; height:1px; background:linear-gradient(90deg,transparent,var(--gold-dark)); }
  .cert-divider::after  { content:''; flex:1; height:1px; background:linear-gradient(90deg,var(--gold-dark),transparent); }
  .cert-divider-diamond { width:6px; height:6px; background:var(--gold); transform:rotate(45deg); }
  .cert-presented { font-family:'Cormorant Garamond',serif; font-size:clamp(11px,2vw,15px); color:#6b5b35; letter-spacing:2px; font-style:italic; margin-bottom:8px; }
  .cert-name { font-family:'Playfair Display',serif; font-size:clamp(24px,5.5vw,50px); color:var(--ink); font-weight:400; font-style:italic; letter-spacing:2px; line-height:1.2; margin-bottom:6px; }
  .cert-name::after { content:''; display:block; width:80%; height:1px; background:linear-gradient(90deg,transparent,var(--gold),transparent); margin:6px auto 0; }
  .cert-reg { font-size:9px; font-weight:400; letter-spacing:3px; color:var(--gold-dark); text-transform:uppercase; margin-bottom:12px; opacity:.7; min-height:14px; }
  .cert-body { font-family:'Cormorant Garamond',serif; font-size:clamp(11px,1.8vw,14px); color:#5a4a28; line-height:1.7; max-width:78%; margin-bottom:16px; }
  .cert-footer { display:flex; justify-content:space-between; align-items:flex-end; width:100%; padding:0 16px; margin-top:auto; }
  .cert-sig-block { display:flex; flex-direction:column; align-items:center; gap:4px; }
  .cert-sig-line { width:110px; height:1px; background:var(--gold-dark); opacity:.6; }
  .cert-sig-label { font-size:7.5px; letter-spacing:2px; color:#8b7340; text-transform:uppercase; font-family:'Montserrat',sans-serif; }
  .cert-date-val { font-family:'Cormorant Garamond',serif; font-size:13px; color:#7a6535; font-style:italic; }
  .cert-seal { width:76px; height:76px; }
  .cert-seal svg { width:100%; height:100%; }

  /* DOWNLOAD BUTTONS */
  .cert-actions { display:flex; gap:12px; flex-wrap:wrap; justify-content:center; }
  .btn-action {
    padding:13px 22px; border:1px solid rgba(201,168,76,.4); background:transparent;
    color:var(--cream); font-family:'Montserrat',sans-serif; font-size:10px; font-weight:500;
    letter-spacing:2.5px; text-transform:uppercase; cursor:pointer; transition:all .3s ease;
    border-radius:2px; display:flex; align-items:center; gap:7px;
  }
  .btn-action:hover { background:rgba(201,168,76,.1); border-color:var(--gold); color:var(--gold-light); }
  .btn-action:disabled { opacity:.5; cursor:not-allowed; }

  .btn-pdf { background:linear-gradient(135deg,var(--gold-dark),var(--gold)); border-color:transparent; color:var(--deep); }
  .btn-pdf:hover { background:linear-gradient(135deg,var(--gold),var(--gold-light)); color:var(--deep); }

  .btn-png { background:linear-gradient(135deg,#1a3a6b,#2563eb); border-color:#3b82f6; }
  .btn-png:hover { background:linear-gradient(135deg,#2563eb,#60a5fa); color:#fff; border-color:#60a5fa; }

  .spinner { display:none; width:13px; height:13px; border:2px solid rgba(255,255,255,.3); border-top-color:#fff; border-radius:50%; animation:spin .7s linear infinite; }
  .btn-pdf .spinner { border-color:rgba(26,18,8,.3); border-top-color:var(--deep); }
  @keyframes spin { to{transform:rotate(360deg)} }

  #toast {
    position:fixed; bottom:30px; left:50%;
    transform:translateX(-50%) translateY(80px);
    background:rgba(20,16,5,.96); border:1px solid var(--gold);
    color:var(--cream); font-family:'Montserrat',sans-serif; font-size:11px; letter-spacing:2px;
    padding:13px 26px; border-radius:2px; z-index:999;
    transition:transform .4s cubic-bezier(.34,1.56,.64,1);
    pointer-events:none; white-space:nowrap;
  }
  #toast.show { transform:translateX(-50%) translateY(0); }

  @media (max-width:540px) {
    .cert-content { padding:28px 28px 22px; }
    .cert-footer { padding:0; gap:4px; }
    .cert-seal { width:54px; height:54px; }
    .cert-actions { gap:8px; }
    .btn-action { padding:11px 14px; font-size:9px; letter-spacing:1.5px; }
  }
</style>
</head>
<body>

<section class="form-section">
  <p class="form-badge">✦ Official Recognition ✦</p>
  <h1 class="form-title">Get Your <span>Certificate</span></h1>
  <p class="form-subtitle">Enter your details to receive your certificate of participation</p>

  <div class="input-group">
    <label for="name-input">Full Name <span style="color:#e05a5a">*</span></label>
    <input type="text" id="name-input" placeholder="e.g. Alexandra Thornton" autocomplete="off"/>
  </div>
  <div class="input-group">
    <label for="reg-input">Registration Number <span style="opacity:.45;font-size:9px">(optional)</span></label>
    <input type="text" id="reg-input" placeholder="e.g. REG-2024-0042" autocomplete="off"/>
  </div>
  <div class="input-group">
    <label for="event-input">Event / Programme Name</label>
    <input type="text" id="event-input" placeholder="e.g. International Science Conference" autocomplete="off"/>
  </div>

  <div class="divider-line"><div class="divider-dot"></div></div>
  <button class="generate-btn" onclick="generateCertificate()">✦ &nbsp; Generate Certificate &nbsp; ✦</button>
</section>

<!-- OVERLAY -->
<div id="cert-overlay">
  <div class="cert-wrapper">

    <div id="certificate">
      <div class="cert-watermark">
        <svg viewBox="0 0 200 200" fill="none" xmlns="http://www.w3.org/2000/svg">
          <circle cx="100" cy="100" r="90" stroke="#9A7530" stroke-width="2"/>
          <circle cx="100" cy="100" r="75" stroke="#9A7530" stroke-width="1"/>
          <text x="100" y="94" font-family="serif" font-size="18" text-anchor="middle" fill="#9A7530" font-style="italic">Certificate</text>
          <text x="100" y="116" font-family="serif" font-size="12" text-anchor="middle" fill="#9A7530" letter-spacing="3">of Participation</text>
          <line x1="30" y1="100" x2="68" y2="100" stroke="#9A7530" stroke-width="1"/>
          <line x1="132" y1="100" x2="170" y2="100" stroke="#9A7530" stroke-width="1"/>
        </svg>
      </div>

      <div class="cert-border-outer"></div>
      <div class="cert-border-inner"></div>

      <div class="corner corner-tl"><svg viewBox="0 0 50 50" fill="none"><path d="M5 45 L5 5 L45 5" stroke="#C9A84C" stroke-width="1.5"/><path d="M5 5 L18 18" stroke="#C9A84C" stroke-width="1"/><circle cx="5" cy="5" r="3" fill="#C9A84C"/><circle cx="45" cy="5" r="2" fill="none" stroke="#C9A84C"/><circle cx="5" cy="45" r="2" fill="none" stroke="#C9A84C"/></svg></div>
      <div class="corner corner-tr"><svg viewBox="0 0 50 50" fill="none"><path d="M5 45 L5 5 L45 5" stroke="#C9A84C" stroke-width="1.5"/><path d="M5 5 L18 18" stroke="#C9A84C" stroke-width="1"/><circle cx="5" cy="5" r="3" fill="#C9A84C"/><circle cx="45" cy="5" r="2" fill="none" stroke="#C9A84C"/><circle cx="5" cy="45" r="2" fill="none" stroke="#C9A84C"/></svg></div>
      <div class="corner corner-bl"><svg viewBox="0 0 50 50" fill="none"><path d="M5 45 L5 5 L45 5" stroke="#C9A84C" stroke-width="1.5"/><path d="M5 5 L18 18" stroke="#C9A84C" stroke-width="1"/><circle cx="5" cy="5" r="3" fill="#C9A84C"/><circle cx="45" cy="5" r="2" fill="none" stroke="#C9A84C"/><circle cx="5" cy="45" r="2" fill="none" stroke="#C9A84C"/></svg></div>
      <div class="corner corner-br"><svg viewBox="0 0 50 50" fill="none"><path d="M5 45 L5 5 L45 5" stroke="#C9A84C" stroke-width="1.5"/><path d="M5 5 L18 18" stroke="#C9A84C" stroke-width="1"/><circle cx="5" cy="5" r="3" fill="#C9A84C"/><circle cx="45" cy="5" r="2" fill="none" stroke="#C9A84C"/><circle cx="5" cy="45" r="2" fill="none" stroke="#C9A84C"/></svg></div>

      <div class="cert-content">
        <div class="cert-top-ornament">
          <span class="line"></span><span>✦</span><span class="line r"></span>
        </div>
        <p class="cert-org" id="cert-org-name">THE PROGRAMME</p>
        <h2 class="cert-title">Certificate</h2>
        <p class="cert-of">of Participation</p>
        <div class="cert-divider"><div class="cert-divider-diamond"></div></div>
        <p class="cert-presented">This certificate is proudly presented to</p>
        <div class="cert-name" id="cert-display-name">Participant Name</div>
        <div class="cert-reg" id="cert-display-reg"></div>
        <p class="cert-body" id="cert-body-text">in recognition of their valuable participation and outstanding contribution to the programme.</p>

        <div class="cert-footer">
          <div class="cert-sig-block">
            <div class="cert-sig-line"></div>
            <div class="cert-sig-label">Authorised Signatory</div>
          </div>
          <div class="cert-seal">
            <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
              <circle cx="50" cy="50" r="46" fill="none" stroke="#C9A84C" stroke-width="1.5"/>
              <circle cx="50" cy="50" r="38" fill="none" stroke="#C9A84C" stroke-width="0.8"/>
              <polygon points="50,14 53,38 64,26 55,46 80,42 60,54 78,68 56,60 62,86 50,68 38,86 44,60 22,68 40,54 20,42 45,46 36,26 47,38" fill="#C9A84C" opacity="0.65"/>
              <circle cx="50" cy="50" r="12" fill="none" stroke="#C9A84C" stroke-width="1"/>
              <text x="50" y="54" font-family="serif" font-size="7" text-anchor="middle" fill="#9A7530" font-style="italic">Certified</text>
            </svg>
          </div>
          <div class="cert-sig-block">
            <div class="cert-date-val" id="cert-date-display"></div>
            <div class="cert-sig-label">Date of Issue</div>
          </div>
        </div>
      </div>
    </div>

    <!-- ACTION BUTTONS -->
    <div class="cert-actions">
      <button class="btn-action btn-pdf" id="btn-pdf" onclick="downloadPDF()">
        <span id="pdf-icon">⬇</span>
        <span id="pdf-spinner" class="spinner"></span>
        <span id="pdf-label">Download PDF</span>
      </button>

      <button class="btn-action btn-png" id="btn-png" onclick="downloadPNG()">
        <span id="png-icon">🖼</span>
        <span id="png-spinner" class="spinner"></span>
        <span id="png-label">Download PNG</span>
      </button>

      <button class="btn-action" onclick="printCertificate()" style="border-color:rgba(201,168,76,.4)">⎙ Print</button>
      <button class="btn-action" onclick="closeCertificate()" style="border-color:rgba(255,255,255,.15)">✕ Close</button>
    </div>

  </div>
</div>

<div id="toast"></div>

<script>
  function ord(d){if(d>3&&d<21)return d+'th';switch(d%10){case 1:return d+'st';case 2:return d+'nd';case 3:return d+'rd';default:return d+'th';}}
  function fmtDate(dt){const m=['January','February','March','April','May','June','July','August','September','October','November','December'];return ord(dt.getDate())+' '+m[dt.getMonth()]+' '+dt.getFullYear();}

  let toastTimer;
  function showToast(msg,ms=3200){
    clearTimeout(toastTimer);
    const t=document.getElementById('toast');
    t.textContent=msg; t.classList.add('show');
    toastTimer=setTimeout(()=>t.classList.remove('show'),ms);
  }

  function setBtnState(id,iconId,spinnerId,labelId,loading,newLabel){
    document.getElementById(id).disabled=loading;
    document.getElementById(iconId).style.display=loading?'none':'inline';
    document.getElementById(spinnerId).style.display=loading?'inline-block':'none';
    if(newLabel) document.getElementById(labelId).textContent=newLabel;
  }

  function generateCertificate(){
    const nameEl=document.getElementById('name-input');
    const name=nameEl.value.trim();
    if(!name){
      nameEl.classList.add('error'); nameEl.focus();
      setTimeout(()=>nameEl.classList.remove('error'),2000);
      showToast('⚠  Please enter your full name'); return;
    }
    const reg=document.getElementById('reg-input').value.trim();
    const event=document.getElementById('event-input').value.trim();
    document.getElementById('cert-display-name').textContent=name;
    document.getElementById('cert-display-reg').textContent=reg?'Registration No. '+reg:'';
    document.getElementById('cert-org-name').textContent=event?event.toUpperCase():'THE PROGRAMME';
    const ev=event||'the programme';
    document.getElementById('cert-body-text').textContent=
      `in recognition of their valuable participation and outstanding contribution to "${ev}". This achievement is a testament to their commitment and dedication.`;
    document.getElementById('cert-date-display').textContent=fmtDate(new Date());
    document.getElementById('cert-overlay').classList.add('active');
    document.body.style.overflow='hidden';
  }

  function closeCertificate(){
    document.getElementById('cert-overlay').classList.remove('active');
    document.body.style.overflow='';
  }

  function renderCanvas(scale=3){
    return html2canvas(document.getElementById('certificate'),{
      scale, useCORS:true, allowTaint:true,
      backgroundColor:'#FDF8EE', logging:false, removeContainer:true
    });
  }

  async function downloadPDF(){
    setBtnState('btn-pdf','pdf-icon','pdf-spinner','pdf-label',true,'Generating…');
    try{
      const canvas=await renderCanvas(3);
      const imgData=canvas.toDataURL('image/jpeg',0.97);
      const {jsPDF}=window.jspdf;
      const pdf=new jsPDF({orientation:'landscape',unit:'mm',format:'a4'});
      const W=pdf.internal.pageSize.getWidth(), H=pdf.internal.pageSize.getHeight();
      pdf.addImage(imgData,'JPEG',0,0,W,H);
      const n=document.getElementById('cert-display-name').textContent.replace(/\s+/g,'_');
      pdf.save('Certificate_'+n+'.pdf');
      showToast('✓  PDF downloaded successfully!');
    }catch(e){
      console.error(e);
      showToast('✗  PDF failed — try PNG instead.');
    }finally{
      setBtnState('btn-pdf','pdf-icon','pdf-spinner','pdf-label',false,'Download PDF');
    }
  }

  async function downloadPNG(){
    setBtnState('btn-png','png-icon','png-spinner','png-label',true,'Generating…');
    try{
      const canvas=await renderCanvas(3);
      const n=document.getElementById('cert-display-name').textContent.replace(/\s+/g,'_');
      const a=document.createElement('a');
      a.download='Certificate_'+n+'.png';
      a.href=canvas.toDataURL('image/png');
      document.body.appendChild(a); a.click(); document.body.removeChild(a);
      showToast('✓  PNG downloaded successfully!');
    }catch(e){
      console.error(e);
      showToast('✗  PNG generation failed.');
    }finally{
      setBtnState('btn-png','png-icon','png-spinner','png-label',false,'Download PNG');
    }
  }

  async function printCertificate(){
    showToast('⏳  Preparing print…');
    const canvas=await renderCanvas(2);
    const win=window.open('','_blank');
    win.document.write(`<html><head><title>Certificate</title>
      <style>*{margin:0;padding:0}body{display:flex;align-items:center;justify-content:center;min-height:100vh;background:#fff}img{width:100%;max-width:100%}@page{size:A4 landscape;margin:0}@media print{img{width:100vw}}</style></head>
      <body><img src="${canvas.toDataURL('image/png')}" onload="window.print();setTimeout(()=>window.close(),500)"/></body></html>`);
    win.document.close();
  }

  document.addEventListener('keydown',e=>{
    if(e.key==='Enter'&&!document.getElementById('cert-overlay').classList.contains('active')) generateCertificate();
    if(e.key==='Escape') closeCertificate();
  });
</script>
</body>
</html>

  
