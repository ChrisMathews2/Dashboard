# Dashboard
<html data-theme="" lang="en">
<head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1" name="viewport"/>
<title>Kaumatua Energy – Key Documents</title>
<meta content="light dark" name="color-scheme"/>
<style>
    :root {
      --ke-blue:#003D7A;
      --ke-orange:#FF6B35;
      --ke-green:#6BCB77;
      --ke-panel:#0EA5E9; /* flat aqua */
      --ink:#ffffff; --muted:#e0f7ff;
      --line:rgba(255,255,255,.25);
      --bg:#f7f8fb; --card:var(--ke-panel);
      --shadow-sm:0 2px 6px rgba(0,0,0,.15);
      --shadow-md:0 8px 20px rgba(0,0,0,.25);
    }
    [data-theme="dark"] {
      --ink:#ffffff; --muted:#cfefff; --bg:#0b1220;
      --shadow-sm:0 2px 6px rgba(0,0,0,.6); --shadow-md:0 10px 24px rgba(0,0,0,.7);
    }

    html,body{height:100%}
    body {
      margin:0; background:var(--bg);
      font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Arial,sans-serif;
      color:#1f2937;
    }

    /* Wrapper + header controls */
    #keKeyDocsWrapper { padding:22px; }
    #keKeyDocs { max-width:1200px; margin:0 auto; }
    #keKeyDocs * { box-sizing:border-box; }

    .ke-theme-toggle{
      position:fixed; top:10px; right:20px; width:44px; height:44px; z-index:1000;
      display:flex; align-items:center; justify-content:center;
      background:#ffffff; color:#1f2937; border:1px solid rgba(0,0,0,.12);
      border-radius:12px; cursor:pointer; box-shadow:0 2px 6px rgba(0,0,0,.08);
    }

    .ke-controls{
      display:flex; gap:12px; align-items:center; justify-content:space-between;
      flex-wrap:wrap; margin:6px 0 16px;
    }
    .ke-chips{ display:flex; gap:8px; flex-wrap:wrap; }
    .ke-chip{
      padding:8px 12px; border-radius:999px; background:#ffffff; color:#1f2937;
      border:1px solid rgba(0,0,0,.12); cursor:pointer; font-size:.9rem;
    }
    .ke-chip:hover{ border-color:rgba(0,61,122,.35); }
    .ke-active{
      background:rgba(0,61,122,.10); border-color:rgba(0,61,122,.45);
      color:#0f3359; font-weight:600;
    }
    .ke-search{
      width:320px; max-width:100%; padding:12px 14px; background:#ffffff;
      border:1px solid rgba(0,0,0,.12); border-radius:12px; color:#1f2937; outline:none;
    }
    .ke-right-controls{display:flex; gap:8px; align-items:center; flex-wrap:wrap}
    .ke-admin-btn{
      display:inline-flex; align-items:center; gap:6px; padding:9px 12px; border-radius:10px;
      border:1px solid rgba(0,0,0,.12); background:#fff; cursor:pointer;
    }
    .ke-sync{ font-size:.85rem; color:#64748b; }

    /* Grid & cards */
    .ke-grid{ display:grid; grid-template-columns:repeat(auto-fill,minmax(360px,1fr)); gap:22px; }
    .ke-card{
      position:relative; background:var(--ke-panel); border:1px solid var(--line); border-radius:14px;
      padding:20px; box-shadow:var(--shadow-sm); color:var(--ink);
      transition:transform .15s ease, box-shadow .15s ease, border-color .15s ease;
    }
    .ke-card:hover{ transform:translateY(-2px); box-shadow:var(--shadow-md); border-color:rgba(0,0,0,.25); }
    .ke-top{ display:flex; gap:12px; align-items:flex-start; margin-bottom:8px; }
    .ke-icon{
      width:46px; height:46px; border-radius:12px; display:grid; place-items:center;
      font-size:22px; font-weight:bold; background:#ffffff; color:#003D7A;
    }
    .ke-title{ margin:0; font-size:1.05rem; color:var(--ink); padding-right:56px; }
    .ke-desc{ margin:6px 0 10px; color:var(--muted); font-size:.92rem; }
    .ke-links{ display:flex; flex-wrap:wrap; gap:8px; }
    .ke-pill{
      text-decoration:none; display:inline-flex; align-items:center; gap:6px;
      padding:8px 12px; border-radius:20px; font-size:.85rem; color:#fff; background:#003D7A;
    }
    .ke-pill.drive{ background:#2563eb; } .ke-pill.web{ background:#475569; } .ke-pill.orange{ background:var(--ke-orange); color:#3a160a; }
    .ke-tag{
      position:absolute; top:10px; left:10px; font-size:.72rem; padding:4px 10px; border-radius:999px;
      background:rgba(0,61,122,.10); color:#0f3359; border:1px solid rgba(0,61,122,.25); font-weight:600;
    }
    .ke-badge{
      position:absolute; top:10px; right:10px; font-size:.72rem; padding:4px 10px; border-radius:999px;
      background:var(--ke-orange); color:#fff; font-weight:700;
    }

    /* Dialogs */
    dialog#keEditor, dialog#keIO {
      border:none; border-radius:14px; padding:16px; width:min(760px,95vw); color:#111; background:#fff;
      box-shadow:0 20px 40px rgba(0,0,0,.35);
    }
    .ke-form-grid{ display:grid; grid-template-columns:1fr 1fr; gap:10px; }
    .ke-form-grid label{ display:flex; flex-direction:column; gap:6px; font-size:.9rem; }
    .ke-form-grid input, .ke-form-grid select, .ke-form-grid textarea{
      padding:10px 12px; border-radius:10px; border:1px solid rgba(0,0,0,.15); outline:none;
    }
    .ke-links-editor{ margin:12px 0; }
    .ke-links-head{ display:flex; justify-content:space-between; align-items:center; margin-bottom:8px; }
    .ke-link-row{
      display:grid; grid-template-columns:1fr 2fr 1fr auto; gap:8px; margin-bottom:8px; align-items:center;
    }
    .ke-link-row input, .ke-link-row select{ padding:8px 10px; border-radius:8px; border:1px solid rgba(0,0,0,.15); }
    .ke-remove-link{ background:#fee2e2; border:1px solid #fecaca; border-radius:8px; padding:8px 10px; cursor:pointer; }
    .ke-form-actions{ display:flex; gap:8px; justify-content:flex-end; margin-top:8px; }
    .ke-btn{ padding:10px 12px; border-radius:10px; border:1px solid rgba(0,0,0,.15); background:#fff; cursor:pointer; }
    .ke-btn.primary{ background:#003D7A; color:#fff; border-color:#003D7A; }
    .ke-btn.danger{ background:#ef4444; color:#fff; border-color:#ef4444; }

    @media (max-width:680px){
      .ke-grid{ grid-template-columns:1fr; }
      .ke-form-grid{ grid-template-columns:1fr; }
      .ke-link-row{ grid-template-columns:1fr; }
    }
  </style>
<style>
/* === Dual Mode (public vs admin) toggles === */
.ke-admin-btn, .ke-admin-card { display:none !important; }
body.admin-on .ke-admin-btn, body.admin-on .ke-admin-card { display:inline-flex !important; }
body.admin-on .ke-admin-card { display:flex !important; }
</style><style>
/* ===== Dual Mode Core ===== */
:root {
  --ke-toolbar-bg: rgba(0,0,0,0.75);
  --ke-toolbar-text: #fff;
  --ke-toolbar-gap: 8px;
  --ke-toolbar-radius: 12px;
  --ke-toolbar-pad: 10px 12px;
  --ke-z: 2147483000;
}

/* Hide admin-only things unless admin-on */
[data-admin-only], .ke-admin-only { display: none !important; }
body.admin-on [data-admin-only], body.admin-on .ke-admin-only { display: inline-flex !important; }
body.admin-on .ke-admin-only.block { display: block !important; }
body.admin-on .ke-admin-only.flex { display: flex !important; }

/* Make sure legacy classes also work */
.ke-admin-btn, .ke-admin-card { display:none !important; }
body.admin-on .ke-admin-btn, body.admin-on .ke-admin-card { display:inline-flex !important; }
body.admin-on .ke-admin-card { display:flex !important; }

/* Force any known control regions visible in admin */
body.admin-on #keControls,
body.admin-on .ke-controls,
body.admin-on [data-role="ke-controls"] {
  display: flex !important;
  visibility: visible !important;
  opacity: 1 !important;
}

/* Fixed Admin Toolbar */
.ke-admin-toolbar {
  position: fixed;
  top: 12px;
  right: 12px;
  z-index: var(--ke-z);
  display: none;
  gap: var(--ke-toolbar-gap);
  background: var(--ke-toolbar-bg);
  color: var(--ke-toolbar-text);
  padding: var(--ke-toolbar-pad);
  border-radius: var(--ke-toolbar-radius);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  align-items: center;
  font: 500 14px/1.2 system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
}
.ke-admin-toolbar button {
  background: transparent;
  color: var(--ke-toolbar-text);
  border: 1px solid rgba(255,255,255,0.45);
  border-radius: 10px;
  padding: 6px 10px;
  cursor: pointer;
}
.ke-admin-toolbar button:hover {
  background: rgba(255,255,255,0.12);
}
body.admin-on .ke-admin-toolbar { display: flex; }

/* Subtle page offset so toolbar doesn't overlap content titles in admin */
body.admin-on .ke-page-title,
body.admin-on h1:first-of-type {
  padding-right: 240px;
}

/* Accessibility: print view should never show admin-only */
@media print {
  .ke-admin-toolbar,
  [data-admin-only],
  .ke-admin-only { display: none !important; }
}
</style></head>
<body>
<div id="keKeyDocsWrapper">
<button class="ke-theme-toggle" id="keThemeToggle" title="Toggle theme"><span id="keThemeIcon">🌙</span></button>
<section aria-label="Kaumatua Energy Key Documents" id="keKeyDocs">
<div class="ke-controls">
<div aria-label="Filter by category" class="ke-chips" role="tablist">
<button aria-selected="true" class="ke-chip ke-active" data-cat="all" role="tab">All</button>
<button class="ke-chip" data-cat="Governance" role="tab">Governance</button>
<button class="ke-chip" data-cat="Finance" role="tab">Finance</button>
<button class="ke-chip" data-cat="Projects" role="tab">Projects</button>
<button class="ke-chip" data-cat="Legal" role="tab">Legal</button>
<button class="ke-chip" data-cat="External" role="tab">External</button>
</div>
<div class="ke-right-controls">
<input aria-label="Search documents" class="ke-search" id="keSearch" placeholder="Search… (e.g. charter, budget, MOU)"/>
<button class="ke-admin-btn" id="keAddBtn">＋ Add</button>
<button class="ke-admin-btn" id="keExportBtn">Export</button>
<button class="ke-admin-btn" id="keImportBtn">Import</button>
<span class="ke-sync" id="keSync" title="Sync status">• offline</span>
</div>
</div>
<div class="ke-grid" id="keGrid"></div>
</section>
<!-- Editor Modal -->
<dialog id="keEditor">
<form id="keForm" method="dialog">
<h3 id="keFormTitle">Edit Item</h3>
<div class="ke-form-grid">
<label>Title <input name="title" required=""/></label>
<label>Description <textarea name="desc" rows="3"></textarea></label>
<label>Category
            <select name="cat">
<option>Governance</option><option>Finance</option><option>Projects</option><option>Legal</option><option>External</option>
</select>
</label>
<label>Emoji <input name="emoji" placeholder="e.g. 📘"/></label>
<label>Tag (left pill) <input name="tag" placeholder="e.g. Core"/></label>
<label>Badge (right pill) <input name="badge" placeholder="e.g. Updated"/></label>
</div>
<div class="ke-links-editor">
<div class="ke-links-head">
<strong>Links</strong>
<button id="keAddLinkRow" type="button">＋ Add link</button>
</div>
<div id="keLinkRows"></div>
<small>Kinds: <code>primary</code> (🔗), <code>drive</code> (📁), <code>web</code> (🌐)</small>
</div>
<menu class="ke-form-actions">
<button class="ke-btn" value="cancel">Cancel</button>
<div style="flex:1"></div>
<button class="ke-btn" id="keDuplicateBtn" type="button">Duplicate</button>
<button class="ke-btn danger" id="keDeleteBtn" type="button">Delete</button>
<button class="ke-btn primary" type="submit">Save</button>
</menu>
</form>
</dialog>
<!-- Import/Export Modal -->
<dialog id="keIO">
<form method="dialog" style="width:100%">
<h3 id="keIOTitle">Export / Import</h3>
<textarea id="keIOArea" rows="12" style="width:100%;"></textarea>
<menu class="ke-form-actions">
<button class="ke-btn" value="cancel">Close</button>
<button class="ke-btn primary" id="keDoImport">Import JSON</button>
</menu>
</form>
</dialog>
</div>
<script>
  (() => {
    /* ===== Shared JSON (JSONBin) – using your provided Bin ID & Key ===== */
    const JSONBIN_BIN_ID  = '68a01c07d0ea881f405a6c43';
    const JSONBIN_API_KEY = '$2a$10$Sole83F2/0hX3bz8t4O.AepDsXXPDgDCW7aYV70L.0/Ac5Dsb/Z/K';
    const JSONBIN_BASE    = 'https://api.jsonbin.io/v3/b/';
    const READ_URL        = `${JSONBIN_BASE}${JSONBIN_BIN_ID}/latest`;
    const WRITE_URL       = `${JSONBIN_BASE}${JSONBIN_BIN_ID}`;

    /* ===== Local cache + defaults ===== */
    const LS_KEY = 'keKeyDocsItems_standalone_cache_v1';
    const DEFAULT_ITEMS = [
      { title:"Board Charter & Governance Manual", desc:"Roles, delegations, meeting procedures, and decision protocols.", cat:"Governance", emoji:"📘", tag:"Core", badge:"Updated",
        links:[ {label:"Open PDF", url:"#", kind:"primary"}, {label:"Drive Folder", url:"#", kind:"drive"}, {label:"Reference", url:"#", kind:"web"} ] },
      { title:"Directors’ Interests Register", desc:"Disclosures and related-party interests (current year).", cat:"Governance", emoji:"🧾",
        links:[ {label:"Open Sheet", url:"#", kind:"primary"}, {label:"Drive", url:"#", kind:"drive"} ] },
      { title:"Annual Budget & 3-Year Forecast", desc:"Approved budget, rolling 36-month forecast, and assumptions.", cat:"Finance", emoji:"💹", badge:"FY25",
        links:[ {label:"Workbook", url:"#", kind:"primary"}, {label:"Policies", url:"#", kind:"web"} ] }
    ];

    /* ===== State & DOM ===== */
    let items = [];
    let activeCat = 'all';
    const grid = document.getElementById('keGrid');
    const chips = document.querySelectorAll('.ke-chip');
    const search = document.getElementById('keSearch');
    const syncEl = document.getElementById('keSync');

    const editor = document.getElementById('keEditor');
    const form = document.getElementById('keForm');
    const formTitleEl = document.getElementById('keFormTitle');
    const linkRowsEl = document.getElementById('keLinkRows');
    const addLinkRowBtn = document.getElementById('keAddLinkRow');
    const delBtnEl = document.getElementById('keDeleteBtn');
    const dupBtnEl = document.getElementById('keDuplicateBtn');

    const io = document.getElementById('keIO');
    const ioArea = document.getElementById('keIOArea');
    const ioDoImport = document.getElementById('keDoImport');

    let editIndex = null;

    /* ===== Sync helpers ===== */
    function setSync(text, ok){ if(!syncEl) return; syncEl.textContent = text; syncEl.style.color = ok ? '#16a34a' : '#64748b'; }

    async function loadRemote(){
      try{
        setSync('loading…', true);
        const r = await fetch(READ_URL, { headers: { 'X-Master-Key': JSONBIN_API_KEY || undefined }});
        if(!r.ok) throw new Error('Fetch failed');
        const data = await r.json();
        const rec = data.record || data;
        items = Array.isArray(rec.items) ? rec.items : DEFAULT_ITEMS;
        localStorage.setItem(LS_KEY, JSON.stringify(items));
        setSync('online', true);
      }catch(e){
        const cached = localStorage.getItem(LS_KEY);
        items = cached ? JSON.parse(cached) : DEFAULT_ITEMS;
        setSync('offline (cached)', false);
      }
    }

    const saveRemote = debounce(async ()=>{
      localStorage.setItem(LS_KEY, JSON.stringify(items));
      try{
        setSync('saving…', true);
        const r = await fetch(WRITE_URL, {
          method:'PUT',
          headers:{ 'Content-Type':'application/json', 'X-Master-Key': JSONBIN_API_KEY },
          body: JSON.stringify({ items })
        });
        if(!r.ok) throw new Error('save failed');
        setSync('saved', true);
      }catch(_e){ setSync('save failed (local only)', false); }
    }, 600);

    /* ===== Render ===== */
    function render(list){
      grid.innerHTML = list.map((it, idx)=>{
        const pills = (it.links||[]).map(l=>{
          const kindClass = l.kind==='drive' ? 'drive' : (l.kind==='web' ? 'web' : 'orange');
          const ico = l.kind==='drive' ? '📁' : (l.kind==='web' ? '🌐' : '🔗');
          const safeUrl = escapeAttr(l.url||'#');
          return `<a class="ke-pill ${kindClass}" href="${safeUrl}" target="_blank" rel="noopener">${ico} ${escapeHtml(l.label||'Open')}</a>`;
        }).join('');
        return `
          <article class="ke-card" data-index="${idx}" draggable="true" data-cat="${escapeAttr(it.cat)}" data-text="${escapeAttr((it.title+' '+(it.desc||'')).toLowerCase())}">
            ${it.tag ? `<span class="ke-tag">${escapeHtml(it.tag)}</span>` : ''}
            ${it.badge ? `<span class="ke-badge">${escapeHtml(it.badge)}</span>` : ''}
            <div class="ke-top">
              <div class="ke-icon">${escapeHtml(it.emoji||'📄')}</div>
              <div>
                <h3 class="ke-title">${escapeHtml(it.title||'Untitled')}</h3>
                <p class="ke-desc">${escapeHtml(it.desc||'')}</p>
              </div>
            </div>
            <div class="ke-links">${pills}</div>
            <div class="ke-admin-card" style="position:absolute;bottom:10px;right:10px;display:flex;gap:8px;">
              <button class="ke-edit" data-idx="${idx}">Edit</button>
            </div>
          </article>
        `;
      }).join('');
      grid.querySelectorAll('.ke-edit').forEach(btn=>{
        btn.addEventListener('click', ()=>openEditor(parseInt(btn.getAttribute('data-idx'),10)));
      });
      enableDragDrop();
    }

    /* ===== Drag & Drop reorder ===== */
    function enableDragDrop(){
      const cards = grid.querySelectorAll('.ke-card');
      let dragEl = null;
      cards.forEach(card=>{
        card.addEventListener('dragstart', e=>{
          dragEl = card; card.classList.add('dragging'); e.dataTransfer.effectAllowed = 'move';
        });
        card.addEventListener('dragend', ()=>{
          if(dragEl){ dragEl.classList.remove('dragging'); dragEl = null; saveRemote(); }
        });
        card.addEventListener('dragover', e=>{
          e.preventDefault();
          const target = e.target.closest('.ke-card'); if(!target || target===dragEl) return;
          const rect = target.getBoundingClientRect();
          const before = (e.clientY - rect.top) < rect.height/2;
          target.classList.add('ke-dropzone');
          if(before) grid.insertBefore(dragEl, target); else grid.insertBefore(dragEl, target.nextSibling);
        });
        card.addEventListener('dragleave', e=>{
          const t = e.target.closest('.ke-card'); if(t) t.classList.remove('ke-dropzone');
        });
        card.addEventListener('drop', ()=>{
          grid.querySelectorAll('.ke-dropzone').forEach(z=>z.classList.remove('ke-dropzone'));
          const newOrder = [];
          grid.querySelectorAll('.ke-card').forEach(c=>{
            const i = parseInt(c.getAttribute('data-index'),10);
            newOrder.push(items[i]);
          });
          items = newOrder;
          render(items); applyFilters(); saveRemote();
        });
      });
    }

    /* ===== Editor modal ===== */
    function clearLinkRows(){ linkRowsEl.innerHTML=''; }
    function addLinkRow(link){
      const row = document.createElement('div'); row.className = 'ke-link-row';
      row.innerHTML = `
        <input placeholder="Label" value="${escapeAttr(link?.label||'')}">
        <input placeholder="URL" value="${escapeAttr(link?.url||'')}">
        <select>
          <option value="primary"${(link?.kind||'primary')==='primary'?' selected':''}>primary</option>
          <option value="drive"${link?.kind==='drive'?' selected':''}>drive</option>
          <option value="web"${link?.kind==='web'?' selected':''}>web</option>
        </select>
        <button type="button" class="ke-remove-link">Remove</button>
      `;
      row.querySelector('.ke-remove-link').addEventListener('click', ()=>row.remove());
      linkRowsEl.appendChild(row);
    }

    function openEditor(idx){
      editIndex = (idx!=null && !isNaN(idx)) ? idx : null;
      formTitleEl.textContent = editIndex==null ? 'Add Item' : 'Edit Item';
      const it = editIndex==null
        ? {title:'',desc:'',cat:'Governance',emoji:'📄',tag:'',badge:'',links:[]}
        : items[editIndex];
      form.title.value = it.title||'';
      form.desc.value = it.desc||'';
      form.cat.value = it.cat||'Governance';
      form.emoji.value = it.emoji||'📄';
      form.tag.value = it.tag||'';
      form.badge.value = it.badge||'';
      clearLinkRows();
      (it.links||[]).forEach(addLinkRow);
      if(linkRowsEl.children.length===0) addLinkRow({label:'Open', url:'#', kind:'primary'});
      delBtnEl.style.display = editIndex==null ? 'none' : '';
      dupBtnEl.style.display = editIndex==null ? 'none' : '';
      editor.showModal();
    }

    document.getElementById('keAddBtn').addEventListener('click', ()=>openEditor(null));
    addLinkRowBtn.addEventListener('click', ()=>addLinkRow({label:'Open', url:'#', kind:'primary'}));

    delBtnEl.addEventListener('click', ()=>{
      if(editIndex==null) return;
      if(confirm('Delete this item?')){
        items.splice(editIndex,1);
        render(items); applyFilters(); saveRemote();
        editor.close();
      }
    });

    dupBtnEl.addEventListener('click', ()=>{
      if(editIndex==null) return;
      const clone = JSON.parse(JSON.stringify(items[editIndex]));
      clone.title = (clone.title||'Untitled') + ' (Copy)';
      items.splice(editIndex+1,0,clone);
      render(items); applyFilters(); saveRemote();
      editor.close();
    });

    form.addEventListener('submit', (e)=>{
      e.preventDefault();
      const newItem = {
        title: form.title.value.trim(),
        desc: form.desc.value.trim(),
        cat: form.cat.value.trim(),
        emoji: form.emoji.value.trim() || '📄',
        tag: form.tag.value.trim() || undefined,
        badge: form.badge.value.trim() || undefined,
        links: Array.from(linkRowsEl.children).map(row=>{
          const [lLabel, lUrl, lKind] = row.querySelectorAll('input, select');
          return { label: lLabel.value.trim(), url: lUrl.value.trim(), kind: lKind.value.trim()||'primary' };
        }).filter(l=>l.label && l.url)
      };
      if(editIndex==null){ items.push(newItem); }
      else { items[editIndex] = newItem; }
      render(items); applyFilters(); saveRemote();
      editor.close();
    });

    /* ===== Filters & Theme ===== */
    chips.forEach(c=>{
      c.addEventListener('click', ()=>{
        chips.forEach(x=>x.classList.remove('ke-active'));
        c.classList.add('ke-active'); activeCat = c.getAttribute('data-cat'); applyFilters();
      });
    });
    document.getElementById('keSearch').addEventListener('input', debounce(applyFilters, 80));
    document.getElementById('keThemeToggle').addEventListener('click', ()=>{
      const doc = document.documentElement; const icon = document.getElementById('keThemeIcon');
      const dark = !doc.hasAttribute('data-theme');
      if(dark){ doc.setAttribute('data-theme','dark'); icon.textContent='☀️'; }
      else { doc.removeAttribute('data-theme'); icon.textContent='🌙'; }
    });

    function applyFilters(){
      const q = (search.value||'').trim().toLowerCase();
      const cards = grid.querySelectorAll('.ke-card');
      cards.forEach(card=>{
        const catOk = (activeCat==='all') || (card.getAttribute('data-cat')===activeCat);
        const textOk = !q || card.getAttribute('data-text').includes(q);
        card.style.display = (catOk && textOk) ? '' : 'none';
      });
    }

    /* ===== Utils ===== */
    function escapeHtml(s){return (s||'').replace(/[&<>"']/g,m=>({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m]))}
    function escapeAttr(s){return escapeHtml(s).replace(/"/g,'&quot;')}
    function debounce(fn, wait){ let t; return (...args)=>{ clearTimeout(t); t=setTimeout(()=>fn.apply(this,args), wait); }; }

    /* ===== Init ===== */
    loadRemote().then(()=>{ render(items); applyFilters(); });
  })();
  </script>

<div class="ke-admin-toolbar"><button data-action="exit-admin" type="button">Exit Admin</button><button data-action="toggle-admin" type="button">Toggle Admin (Alt+A)</button><button data-action="go-public" type="button">Go Public</button><button data-action="go-admin" type="button">Go Admin</button></div>


<script>
(function(){
  function setQSParam(key, val){
    var url = new URL(location.href);
    if (val === null) url.searchParams.delete(key);
    else url.searchParams.set(key, val);
    history.replaceState(null, "", url.toString());
  }
  function setAdmin(on, persist){
    if (on){ document.body.classList.add('admin-on'); }
    else   { document.body.classList.remove('admin-on'); }
    if (persist){
      try { localStorage.setItem('ke_admin', on ? '1' : '0'); } catch(e){}
    }
    // Apply interactivity to cards (drag / edit availability)
    applyInteractivity(on);
  }
  function initialAdminState(){
    var q = new URLSearchParams(location.search).get('admin');
    if (q === '1') return true;
    if (q === '0') return false;
    try { return localStorage.getItem('ke_admin') === '1'; } catch(e){}
    return false;
  }

  // Dynamically ensure grid interactivity respects admin mode
  var grid = null;
  function applyInteractivity(isAdmin){
    if (!grid) grid = document.getElementById('keGrid');
    if (!grid) return;
    grid.querySelectorAll('.ke-card').forEach(function(card){
      card.setAttribute('draggable', isAdmin ? 'true' : 'false');
    });
  }

  // Observe grid changes so re-renders also update draggable state
  document.addEventListener('DOMContentLoaded', function(){
    grid = document.getElementById('keGrid');
    if (grid){
      var obs = new MutationObserver(function(){ applyInteractivity(ADMIN); });
      obs.observe(grid, { childList: true, subtree: true });
    }
    // Initial pass once content is present
    applyInteractivity(ADMIN);
  });

  // Boot
  var ADMIN = initialAdminState();
  setAdmin(ADMIN, false);

  // Keyboard toggle: Alt+A
  document.addEventListener('keydown', function(e){
    if (e.altKey && (e.key === 'a' || e.key === 'A')){
      ADMIN = !ADMIN;
      setAdmin(ADMIN, true);
      setQSParam('admin', ADMIN ? '1' : null);
      e.preventDefault();
    }
  }, true);

  // Toolbar actions
  function onAction(name, fn){
    var btn = document.querySelector('.ke-admin-toolbar [data-action="'+name+'"]');
    if (btn) btn.addEventListener('click', fn);
  }
  onAction('exit-admin', function(){ ADMIN=false; setAdmin(false,true); setQSParam('admin',null); });
  onAction('toggle-admin', function(){ ADMIN=!ADMIN; setAdmin(ADMIN,true); setQSParam('admin', ADMIN?'1':null); });
  onAction('go-public',   function(){ ADMIN=false; setAdmin(false,true); setQSParam('admin',null); });
  onAction('go-admin',    function(){ ADMIN=true;  setAdmin(true,true);  setQSParam('admin','1'); });
})();
</script>

</body>
</html>
