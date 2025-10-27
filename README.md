<!doctype html>
<html lang="ar">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>موقع الألعاب ديالي</title>
  <meta name="description" content="موقع مجاني لتحميل ألعاب أندرويد — أوصاف، صور، وروابط تحميل." />
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#1f6feb;--muted:#94a3b8;color-scheme:dark}
    *{box-sizing:border-box;font-family:Inter, system-ui, Arial, "Noto Naskh Arabic", sans-serif}
    body{margin:0;background:linear-gradient(180deg,#071027 0%,var(--bg) 100%);color:#fff;padding:24px}
    header{display:flex;align-items:center;gap:12px;margin-bottom:18px}
    h1{margin:0;font-size:20px}
    .search{margin-left:auto}
    input[type="search"]{padding:8px 12px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:#fff}
    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}
    .card{background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);padding:12px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)}
    .thumb{width:100%;height:160px;object-fit:cover;border-radius:8px}
    .title{font-weight:700;margin:8px 0 4px}
    .desc{font-size:13px;color:var(--muted);height:36px;overflow:hidden}
    .meta{display:flex;justify-content:space-between;align-items:center;margin-top:10px}
    .btn{padding:8px 10px;border-radius:8px;border:none;background:var(--accent);color:#fff;text-decoration:none}
    .tag{font-size:12px;color:var(--muted)}
    footer{margin-top:24px;color:var(--muted);font-size:13px}
    /* modal */
    .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.6)}
    .modal.open{display:flex}
    .modal-card{background:#071326;padding:18px;border-radius:12px;max-width:720px;width:94%}
    .row{display:flex;gap:12px}
    @media(max-width:600px){.row{flex-direction:column}}
  </style>
</head>
<body>
  <header>
    <img src="https://via.placeholder.com/44x44?text=G" alt="logo" style="border-radius:8px">
    <h1>موقع الألعاب ديالي</h1>
    <div class="search">
      <input id="search" type="search" placeholder="قلب على لعبة..." />
    </div>
  </header>

  <main>
    <section class="grid" id="gamesGrid">
      <!-- بطاقة لعبة نموذجية -->
    </section>
  </main>

  <footer>
    © <span id="year"></span> — موقع مجاني. تأكد من حقوق الألعاب قبل نشر الروابط.
  </footer>

  <!-- Modal -->
  <div id="modal" class="modal" role="dialog" aria-hidden="true">
    <div class="modal-card">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <h3 id="mTitle">Title</h3>
        <button id="closeBtn" class="btn" style="background:transparent;border:1px solid rgba(255,255,255,0.06)">إغلاق</button>
      </div>
      <div class="row" style="margin-top:12px">
        <img id="mThumb" src="" alt="" style="width:180px;height:180px;object-fit:cover;border-radius:8px">
        <div style="flex:1">
          <p id="mDesc" style="color:var(--muted)"></p>
          <p style="margin-top:12px"><strong>الإصدار:</strong> <span id="mVer"></span></p>
          <p><strong>الحجم:</strong> <span id="mSize"></span></p>
          <p style="margin-top:14px">
            <a id="mDownload" class="btn" href="#" target="_blank" rel="noopener">تحميل APK</a>
          </p>
        </div>
      </div>
    </div>
  </div>

  <script>
    document.getElementById('year').innerText = new Date().getFullYear();

    // بيانات اختبارية — عوّضها بالبيانات ديالك
    const games = [
      {
        id:1,
        title:"لعبة مثال 1",
        desc:"وصف قصير على اللعبة، ممتعة ومناسبة للعب.",
        thumb:"https://via.placeholder.com/600x400?text=Game+1",
        download:"https://example.com/game1.apk",
        version:"1.0.2",
        size:"42 MB",
        tags:["سباق","متعة"]
      },
      {
        id:2,
        title:"لعبة مثال 2",
        desc:"وصف ثاني مع ميزات وأسلوب اللعب.",
        thumb:"https://via.placeholder.com/600x400?text=Game+2",
        download:"https://example.com/game2.apk",
        version:"2.3.0",
        size:"128 MB",
        tags:["استراتيجية"]
      }
    ];

    const grid = document.getElementById('gamesGrid');

    function renderList(list){
      grid.innerHTML = '';
      list.forEach(g=>{
        const card = document.createElement('article');
        card.className = 'card';
        card.innerHTML = `
          <img class="thumb" src="${g.thumb}" alt="${g.title}">
          <div class="title">${g.title}</div>
          <div class="desc">${g.desc}</div>
          <div class="meta">
            <div class="tag">${g.tags.join(' • ')}</div>
            <div>
              <a href="${g.download}" target="_blank" class="btn" rel="noopener">تحميل</a>
              <button class="btn" data-id="${g.id}" style="background:transparent;border:1px solid rgba(255,255,255,0.06);margin-left:6px">تفاصيل</button>
            </div>
          </div>
        `;
        grid.appendChild(card);
      });
      // ربط أزرار التفاصيل
      document.querySelectorAll('.card button').forEach(btn=>{
        btn.addEventListener('click',e=>{
          const id = +e.currentTarget.dataset.id;
          openModal(games.find(x=>x.id===id));
        });
      });
    }

    function openModal(item){
      document.getElementById('mTitle').innerText = item.title;
      document.getElementById('mDesc').innerText = item.desc;
      document.getElementById('mThumb').src = item.thumb;
      document.getElementById('mVer').innerText = item.version || '-';
      document.getElementById('mSize').innerText = item.size || '-';
      document.getElementById('mDownload').href = item.download;
      const modal = document.getElementById('modal');
      modal.classList.add('open');
      modal.setAttribute('aria-hidden','false');
    }
    document.getElementById('closeBtn').onclick = ()=>{
      const modal = document.getElementById('modal');
      modal.classList.remove('open');
      modal.setAttribute('aria-hidden','true');
    };
    document.getElementById('modal').addEventListener('click',e=>{
      if(e.target===e.currentTarget) { document.getElementById('closeBtn').click(); }
    });

    // بحث بسيط
    document.getElementById('search').addEventListener('input',e=>{
      const q = e.target.value.trim().toLowerCase();
      if(!q) return renderList(games);
      renderList(games.filter(g => (g.title+g.desc+(g.tags||[]).join(' ')).toLowerCase().includes(q)));
    });

    // initial render
    renderList(games);
  </script>
</body>
</html>
