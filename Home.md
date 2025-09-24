Welcome to the JAHNAVI wiki!
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Atlas — Professional Wiki Page</title>
  <meta name="description" content="A clean, modern, and professional single-file wiki page template with inline editing, TOC, search, and version history (localStorage)." />
  <style>
    :root{
      --bg:#0f1724; /* dark navy */
      --card:#0b1220;
      --muted:#94a3b8;
      --accent:#6ee7b7;
      --glass: rgba(255,255,255,0.04);
      --radius:12px;
      --transition:200ms ease;
      --max-width:1100px;
      --content-width:720px;
      color-scheme: dark;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;background:linear-gradient(180deg,var(--bg),#071023);color:#e6eef8}

    .container{max-width:var(--max-width);margin:28px auto;padding:20px;display:grid;grid-template-columns:280px 1fr;gap:20px}

    /* SIDEBAR */
    .sidebar{background:linear-gradient(180deg,var(--card),rgba(11,17,32,0.6));padding:16px;border-radius:var(--radius);backdrop-filter:blur(6px);box-shadow:0 6px 18px rgba(2,6,23,0.6)}
    .brand{display:flex;gap:12px;align-items:center;margin-bottom:12px}
    .logo{width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#60a5fa);display:grid;place-items:center;font-weight:700;color:#021424}
    .site-title{font-weight:700;font-size:14px}
    .site-sub{font-size:12px;color:var(--muted)}

    .search{display:flex;margin:10px 0}
    .search input{flex:1;padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}

    nav.section-list{margin-top:12px}
    nav a{display:block;padding:8px 10px;border-radius:8px;color:var(--muted);text-decoration:none;margin:6px 0}
    nav a:hover{background:var(--glass);color:var(--accent)}

    /* CONTENT */
    .content-card{background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));padding:22px;border-radius:var(--radius);min-height:60vh;box-shadow:0 8px 30px rgba(2,6,23,0.6)}
    header.article-head{display:flex;align-items:flex-start;justify-content:space-between;gap:16px}
    .meta{color:var(--muted);font-size:13px}
    h1{margin:0;font-size:26px}
    .actions{display:flex;gap:8px;align-items:center}

    .btn{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px 12px;border-radius:10px;cursor:pointer;color:var(--muted);font-weight:600}
    .btn:hover{transform:translateY(-2px);border-color:rgba(255,255,255,0.12)}
    .btn.primary{background:linear-gradient(90deg,var(--accent),#60a5fa);color:#021424;border:none}

    .article-body{display:flex;gap:28px;margin-top:16px}
    article{flex:1;max-width:var(--content-width)}
    aside.toc{width:200px;position:sticky;top:28px;background:transparent}
    .toc h3{margin:6px 0;color:var(--muted);font-size:13px}
    .toc ul{list-style:none;padding:0;margin:8px 0}
    .toc a{display:block;padding:6px;border-radius:8px;color:var(--muted);text-decoration:none}

    article .editable{white-space:pre-wrap}
    article p{line-height:1.65;color:#d8e8ff}
    article h2{margin-top:18px}
    .meta-row{display:flex;gap:12px;align-items:center}

    /* history modal */
    .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:linear-gradient(180deg,rgba(2,6,23,0.6),rgba(2,6,23,0.8))}
    .modal.open{display:flex}
    .modal .panel{width:640px;max-width:92%;background:#071225;padding:18px;border-radius:14px}
    .history-item{padding:10px;border-radius:8px;margin:8px 0;background:rgba(255,255,255,0.02);font-size:13px}

    /* responsive */
    @media (max-width:900px){.container{grid-template-columns:1fr; padding:12px}.sidebar{order:2}.toc{display:none}.article-body{flex-direction:column}}

    /* small utility */
    .muted{color:var(--muted)}
    .small{font-size:13px}
    .sep{height:1px;background:rgba(255,255,255,0.03);margin:10px 0;border-radius:2px}
  </style>
</head>
<body>
  <div class="container">
    <aside class="sidebar" role="navigation" aria-label="Sidebar">
      <div class="brand">
        <div class="logo">A</div>
        <div>
          <div class="site-title">Atlas Wiki</div>
          <div class="site-sub">Knowledge. Clean. Trusted.</div>
        </div>
      </div>

      <div class="search"><input id="searchInput" placeholder="Search page..." aria-label="search" /></div>

      <div class="sep"></div>

      <nav class="section-list" id="sectionList">
        <!-- auto-populated links -->
      </nav>

      <div class="sep"></div>
      <div class="small muted">Tips</div>
      <div class="small">Use <strong>Edit</strong> to make c