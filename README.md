<!doctype html>
<html lang="uz">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>furqatli_bro — Kontakt karta</title>
<style>
  :root{
    --bg: #0b0f14;
    --card: #0f1720;
    --muted: #97a0ad;
    --accent: #0ea5ff;
    --glass: rgba(255,255,255,0.03);
    --radius: 16px;
  }
  *{box-sizing:border-box}
  html,body{height:100%}
  body{
    margin:0;
    font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background: linear-gradient(180deg,#03060a 0%, #071021 100%);
    display:flex;
    align-items:center;
    justify-content:center;
    color:#e6eef8;
    padding:20px;
  }

  .card{
    width:340px;
    background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    border-radius:var(--radius);
    padding:22px;
    box-shadow: 0 12px 40px rgba(2,6,23,0.65);
    border: 1px solid rgba(255,255,255,0.03);
    text-align:center;
  }

  .avatar{
    width:124px;
    height:124px;
    margin:0 auto 12px;
    border-radius:50%;
    overflow:hidden;
    border:3px solid rgba(255,255,255,0.04);
    display:block;
    background:var(--glass);
  }
  .avatar img{
    width:100%;
    height:100%;
    object-fit:cover;
    display:block;
  }

  .handle{
    font-size:18px;
    font-weight:700;
    margin:8px 0 4px;
  }
  .desc{
    font-size:13px;
    color:var(--muted);
    margin-bottom:14px;
  }

  .row{
    display:flex;
    justify-content:center;
    gap:14px;
    margin-top:6px;
  }

  .btn{
    width:52px;
    height:52px;
    border-radius:12px;
    display:inline-flex;
    align-items:center;
    justify-content:center;
    background:rgba(255,255,255,0.02);
    border:1px solid rgba(255,255,255,0.02);
    cursor:pointer;
    transition: transform .14s ease, background .12s ease;
    text-decoration:none;
    color:inherit;
  }
  .btn:hover{ transform:translateY(-6px); background:rgba(255,255,255,0.03) }
  .btn:active{ transform:scale(.98) }

  .label{
    margin-top:12px;
    font-size:13px;
    color:var(--muted);
  }

  /* phone popup inside toast */
  #toast{
    position:fixed;
    left:50%;
    transform:translateX(-50%);
    bottom:26px;
    z-index:9999;
    display:none;
    min-width:240px;
    background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    padding:10px;
    border-radius:12px;
    border:1px solid rgba(255,255,255,0.03);
    box-shadow:0 10px 30px rgba(2,6,23,0.6);
    color:var(--muted);
  }

  .phone-row{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:10px;
  }
  .phone-text{ font-weight:700; color:var(--accent) }
  .small{ font-size:12px; color:var(--muted) }

  .action{
    background:transparent;
    border:none;
    color:var(--accent);
    font-weight:700;
    cursor:pointer;
    padding:6px 8px;
    border-radius:8px;
  }

  /* responsive */
  @media (max-width:380px){
    .card{ width:92% }
  }
</style>
</head>
<body>

<div class="card" role="region" aria-label="Kontakt karta — furqatli_bro">
  <a class="avatar" id="avatarLink" href="https://instagram.com/furqatli_bro" target="_blank" rel="noopener noreferrer" title="Instagram profiliga o'tish">
    <!-- Rasm nomi: photo_2025-11-08_18-13-44.jpg (yoki profile.jpg) -->
    <img id="avatarImg" src="photo_2025-11-08_18-13-44.jpg" alt="furqatli_bro profili" onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 120 120%22><rect width=%22100%25%22 height=%22100%25%22 fill=%22%230b1220%22/><text x=%2250%25%22 y=%2250%25%22 fill=%22%2394a3b8%22 font-size=%2214%22 font-family=%22Arial%22 dy=%22.35em%22 text-anchor=%22middle%22>Profil rasm</text></svg>';">
  </a>

  <div class="handle">@furqatli_bro</div>
  <div class="desc">Instagram · Telegram · Telefon</div>

  <div class="row" role="group" aria-label="Ijtimoiy tugmalar">
    <!-- Instagram -->
    <a class="btn" href="https://instagram.com/furqatli_bro" target="_blank" rel="noopener noreferrer" title="Instagram" aria-label="Instagram">
      <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <rect x="3" y="3" width="18" height="18" rx="5"></rect>
        <path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z"></path>
        <line x1="17.5" y1="6.5" x2="17.5" y2="6.5"></line>
      </svg>
    </a>

    <!-- Telegram -->
    <a class="btn" href="https://t.me/furqatli_bro" target="_blank" rel="noopener noreferrer" title="Telegram" aria-label="Telegram">
      <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M22 2L11 13"></path>
        <path d="M22 2L15 22l-4-9-9-4 20-7z"></path>
      </svg>
    </a>

    <!-- Phone -->
    <button class="btn" id="phoneBtn" title="Telefon raqam" aria-label="Telefon">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.86 19.86 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.86 19.86 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.12 1.21.38 2.4.76 3.53a2 2 0 0 1-.45 2.11L8.09 11.91a16 16 0 0 0 6 6l2.55-2.24a2 2 0 0 1 2.11-.45c1.13.38 2.32.64 3.53.76A2 2 0 0 1 22 16.92z"></path>
      </svg>
    </button>
  </div>

  <div class="label">Rasmni bosish → Instagram profilga ochish</div>
</div>

<!-- Toast / phone popup -->
<div id="toast" role="status" aria-live="polite"></div>

<script>
  (function(){
    // --- konfiguratsiya ---
    const PHONE_DISPLAY = "+998 33 999 2011";   // foydalanuvchiga ko'rsatish
    const PHONE_TEL = "+998339992011";         // tel: link ichida bo'shliq yo'q
    // -----------------------

    const phoneBtn = document.getElementById('phoneBtn');
    const toast = document.getElementById('toast');

    function showToastElement(elHtml, timeout=6000){
      toast.innerHTML = '';
      toast.style.display = 'block';
      toast.appendChild(elHtml);
      clearTimeout(toast._t);
      toast._t = setTimeout(()=> {
        toast.style.display = 'none';
        toast.innerHTML = '';
      }, timeout);
    }

    phoneBtn.addEventListener('click', ()=>{
      // yaratamiz popup elementni
      const wrap = document.createElement('div');
      wrap.className = 'phone-row';
      wrap.innerHTML = `
        <div style="text-align:left">
          <div class="phone-text">${PHONE_DISPLAY}</div>
          <div class="small">Qo'ng'iroq yoki nusxa olish</div>
        </div>
        <div style="display:flex;flex-direction:column;gap:8px;align-items:flex-end">
          <a class="action" href="tel:${PHONE_TEL}" title="Qo'ng'iroq qilish">Call</a>
          <button class="action" id="copyBtn" title="Nusxa olish">Copy</button>
        </div>
      `;
      showToastElement(wrap, 8000);

      // nusxa olish
      const copyBtn = document.getElementById('copyBtn');
      copyBtn.addEventListener('click', async ()=>{
        try {
          await navigator.clipboard.writeText(PHONE_DISPLAY);
          // kichik muvaffaqiyat xabari
          const ok = document.createElement('div');
          ok.textContent = "Raqam nusxalandi!";
          ok.style.fontWeight = "700";
          ok.style.color = "var(--accent)";
          toast.innerHTML = '';
          toast.appendChild(ok);
          clearTimeout(toast._t);
          toast._t = setTimeout(()=> { toast.style.display='none'; toast.innerHTML=''; }, 2000);
        } catch(e){
          // fallback
          prompt("Raqamni nusxa olish uchun Ctrl+C ni bosing:", PHONE_DISPLAY);
        }
      });
    });

    // Esc bilan yopish
    document.addEventListener('keydown', function(e){
      if(e.key === 'Escape'){
        toast.style.display = 'none';
        toast.innerHTML = '';
      }
    });

    // Accessibility: agar avatar bosilsa, yangi oynada Instagramga ochilsin (anchor allaqachon berdi)
    // (Qo'shimcha) agar rasm yuklanmasa; hint berish
    const avatarImg = document.getElementById('avatarImg');
    avatarImg.addEventListener('error', ()=>{
      avatarImg.alt = "Profil rasm yuklanmadi";
    });
  })();
</script>

</body>
</html>
