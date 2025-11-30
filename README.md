<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Centro Cultural Horizonte Novo — Quatis (RJ)</title>
  <meta name="description" content="Centro Cultural Horizonte Novo — promoção de cultura, oficinas e inclusão digital em Quatis (RJ)." />
  <meta name="theme-color" content="#1b4b84" />
  <link rel="icon" href="data:;base64,iVBORw0KGgo=" />
  <style>
    :root{--primary:#1b4b84;--accent:#f6b042;--muted:#6b7280;--bg:#f5f7fb}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Segoe UI,Arial,sans-serif;margin:0;background:var(--bg);color:#0f1724}
    a{color:inherit}
    header{background:linear-gradient(90deg,var(--primary),#133a6a);color:white;padding:28px 20px}
    .container{max-width:1100px;margin:0 auto;padding:20px}
    .brand{display:flex;align-items:center;gap:14px}
    .logo{width:64px;height:64px;border-radius:10px;background:white;color:var(--primary);display:flex;align-items:center;justify-content:center;font-weight:800}
    nav{display:flex;gap:14px;align-items:center;margin-top:12px;flex-wrap:wrap}
    nav a{color:rgba(255,255,255,0.95);text-decoration:none;padding:8px 12px;border-radius:8px;font-weight:600}
    nav a:hover{background:rgba(255,255,255,0.06)}
    .hero{display:grid;grid-template-columns:1fr 380px;gap:28px;align-items:start;margin-top:18px}
    .card{background:white;border-radius:12px;padding:18px;box-shadow:0 6px 20px rgba(2,6,23,0.06)}
    h1{margin:0;font-size:28px}
    p.lead{color:var(--muted);margin:12px 0}
    .cta{display:inline-block;background:var(--accent);color:#082432;padding:10px 14px;border-radius:10px;font-weight:700;text-decoration:none}
    .grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:12px}
    .muted{color:var(--muted)}
    .section{margin-top:28px}
    .events .event{display:flex;gap:12px;align-items:center;padding:10px;border-radius:10px;border:1px solid rgba(16,24,40,0.03)}
    .event .date{min-width:84px;text-align:center;background:linear-gradient(180deg,rgba(27,75,132,0.06),transparent);padding:8px;border-radius:8px;font-weight:700}
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
    .gallery img{width:100%;height:150px;object-fit:cover;border-radius:8px}
    footer{margin-top:28px;padding:20px;background:#0f1724;color:#cbd5e1;text-align:center}
    /* responsive */
    @media(max-width:980px){.hero{grid-template-columns:1fr}.grid3{grid-template-columns:repeat(2,1fr)}.gallery{grid-template-columns:repeat(2,1fr)}}
    @media(max-width:600px){.grid3{grid-template-columns:1fr}.gallery{grid-template-columns:1fr}}
    /* modal */
    .modal-backdrop{position:fixed;inset:0;background:rgba(2,6,23,0.6);display:none;align-items:center;justify-content:center;padding:20px}
    .modal{background:white;border-radius:10px;max-width:860px;width:100%;padding:18px;max-height:90vh;overflow:auto}
    .close{background:transparent;border:none;font-size:18px;cursor:pointer}
    /* simple animations */
    .fade-in{animation:fadeIn .28s ease both}
    @keyframes fadeIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}
    /* small helpers */
    .link-btn{background:transparent;border:1px solid rgba(16,24,40,0.06);padding:8px 12px;border-radius:8px;cursor:pointer}
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="brand">
        <div class="logo">H</div>
        <div>
          <div style="font-weight:800">Centro Cultural Horizonte Novo</div>
          <div class="muted" style="font-size:13px">Secretaria Municipal de Cultura — Quatis (RJ)</div>
        </div>
      </div>
      <nav style="margin-top:12px">
        <a href="#home" data-nav>Início</a>
        <a href="#about" data-nav>Quem somos</a>
        <a href="#programs" data-nav>Projetos</a>
        <a href="#agenda" data-nav>Agenda</a>
        <a href="#team" data-nav>Equipe</a>
        <a href="#gallery" data-nav>Galeria</a>
        <a href="#contact" data-nav>Contato</a>
      </nav>
    </div>
  </header>

  <main class="container" id="main">
    <!-- HOME -->
    <section id="home" class="hero card fade-in">
      <div>
        <h1>Conectando Quatis à cultura local</h1>
        <p class="lead">O Centro Cultural Horizonte Novo promove oficinas, mostras, cursos e ações que valorizam a identidade cultural do município, com foco em inclusão social e desenvolvimento comunitário.</p>
        <div style="display:flex;gap:10px;align-items:center;flex-wrap:wrap">
          <a class="cta" href="#programs" data-nav>Conheça nossos projetos</a>
          <button class="link-btn" id="open-brochure">Baixar brochure (PDF)</button>
        </div>

        <div class="grid3" style="margin-top:18px">
          <div class="card">
            <h3>Missão</h3>
            <p class="muted">Promover acesso à cultura e à educação artística, fortalecendo a identidade local e fomentando a criatividade.</p>
          </div>
          <div class="card">
            <h3>Visão</h3>
            <p class="muted">Ser referência regional em práticas culturais participativas e formação artística comunitária.</p>
          </div>
          <div class="card">
            <h3>Valores</h3>
            <p class="muted">Inclusão, diversidade, participação e sustentabilidade cultural.</p>
          </div>
        </div>
      </div>

      <aside style="width:360px;flex-shrink:0">
        <div class="card">
          <h4 style="margin:0">Próximos eventos</h4>
          <div id="events-list" style="margin-top:12px"></div>
          <div style="margin-top:12px;display:flex;gap:8px"><button class="link-btn" id="view-all">Ver agenda completa</button><button class="link-btn" id="donate-btn">Como apoiar</button></div>
        </div>
      </aside>
    </section>

    <!-- ABOUT (page-like section) -->
    <section id="about" class="section card fade-in">
      <h2>Quem somos</h2>
      <p class="muted">Fundado em 2014 e ampliado em 2021, o Centro Cultural Horizonte Novo atua como ponto de encontro para artistas, estudantes e público em geral de Quatis e região. Conduzimos programas de formação, mostras culturais, ações educativas e parcerias com escolas e associações locais.</p>
      <p class="muted">Endereço: Rua Dr. Joaquim Nabuco, 220 — Centro, Quatis (RJ). Telefone: (24) 99999-9999 — E-mail: cultura@quatis.rj.gov.br</p>
      <div style="margin-top:12px">
        <button class="link-btn" data-open="history">Histórico da instituição</button>
        <button class="link-btn" data-open="structure">Nossa estrutura</button>
      </div>
    </section>

    <!-- PROGRAMS -->
    <section id="programs" class="section card fade-in">
      <h2>Projetos e Oficinas</h2>
      <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:12px;margin-top:12px">
        <article class="card">
          <h3>Jovem Digital</h3>
          <p class="muted">Oficinas de inclusão digital com foco em ferramentas básicas, segurança online e produção de conteúdo.</p>
          <p><button class="link-btn" data-open="jovem-digital">Saiba mais</button></p>
        </article>
        <article class="card">
          <h3>Oficina de Música</h3>
          <p class="muted">Aulas de violão, percussão e canto para diferentes idades; culminância com apresentação mensal.</p>
          <p><button class="link-btn" data-open="musica">Saiba mais</button></p>
        </article>
        <article class="card">
          <h3>Artesanato e Economia Criativa</h3>
          <p class="muted">Ateliês que fortalecem a economia local por meio de técnicas tradicionais e design local.</p>
          <p><button class="link-btn" data-open="artesanato">Saiba mais</button></p>
        </article>
        <article class="card">
          <h3>Cine Comunidade</h3>
          <p class="muted">Sessões de cinema com debates e exibição de filmes regionais e nacionais.</p>
          <p><button class="link-btn" data-open="cine">Saiba mais</button></p>
        </article>
      </div>
    </section>

    <!-- AGENDA (separate page feel) -->
    <section id="agenda" class="section card fade-in">
      <h2>Agenda Cultural</h2>
      <div class="events" id="agenda-list" style="margin-top:12px"></div>
    </section>

    <!-- TEAM -->
    <section id="team" class="section card fade-in">
      <h2>Equipe</h2>
      <div style="display:flex;gap:12px;flex-wrap:wrap">
        <div class="card" style="min-width:220px">
          <strong>Diretora cultural</strong>
          <p class="muted">Sônia Mara Albuquerque</p>
        </div>
        <div class="card" style="min-width:220px">
          <strong>Coordenador de oficinas</strong>
          <p class="muted">Marcos Vinícius</p>
        </div>
        <div class="card" style="min-width:220px">
          <strong>Responsável de comunicação</strong>
          <p class="muted">Ana Paula Correia</p>
        </div>
      </div>
    </section>

    <!-- GALLERY -->
    <section id="gallery" class="section card fade-in">
      <h2>Galeria</h2>
      <div class="gallery" id="gallery-grid">
        <img src="https://images.unsplash.com/photo-1529101091764-c3526daf38fe?w=800&q=60&auto=format&fit=crop" alt="Oficina cultural">
        <img src="https://images.unsplash.com/photo-1506784983877-45594efa4cbe?w=800&q=60&auto=format&fit=crop" alt="Evento comunitário">
        <img src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac?w=800&q=60&auto=format&fit=crop" alt="Artesanato">
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="section card fade-in">
      <h2>Contato e Apoio</h2>
      <p class="muted">Rua Dr. Joaquim Nabuco, 220 — Centro, Quatis (RJ)</p>
      <p class="muted">Telefone: (24) 99999-9999 — E-mail: cultura@quatis.rj.gov.br</p>
      <p class="muted">Se deseja apoiar, entre em contato. Recebemos doações de materiais, patrocínios locais e parcerias com escolas.</p>
      <div style="margin-top:12px"><button class="cta" id="volunteer">Quero ser voluntário</button></div>
    </section>

    <footer>
      <div class="muted">Centro Cultural Horizonte Novo — Quatis (RJ) • Projeto de Extensão — Engenharia de Software (2025)</div>
    </footer>
  </main>

  <!-- Modal container (single modal used to show details pages) -->
  <div id="modal" class="modal-backdrop" aria-hidden="true">
    <div class="modal" role="dialog" aria-modal="true">
      <div style="display:flex;justify-content:space-between;align-items:center"><h3 id="modal-title">Detalhes</h3><button class="close" id="modal-close">✕</button></div>
      <div id="modal-body" style="margin-top:12px" tabindex="0"></div>
    </div>
  </div>

  <script>
    /* --- Data (edit as needed) --- */
    const events = [
      {id:1,date:'05/08/2025',title:'Abertura da Mostra de Artes Locais',desc:'Exposição dos trabalhos produzidos nas oficinas de artesanato e pintura.'},
      {id:2,date:'12/08/2025',title:'Oficina de Violão Popular - Turma Iniciante',desc:'Aulas semanais com culminância em recital.'},
      {id:3,date:'20/08/2025',title:'Cine Comunidade: Mostra Regional',desc:'Sessão gratuita seguida de debate.'}
    ];

    const details = {
      'history':{
        title:'Histórico',
        content:`<p class="muted">O Centro Cultural Horizonte Novo foi concebido como iniciativa da Secretaria Municipal de Cultura para fortalecer a produção cultural local. Inaugurado em 2014, passou por reformas em 2021 com recurso municipal e pequenos editais estaduais. Desde então, mantém atividades regulares e parcerias com escolas e associações da região.</p>`
      },
      'structure':{
        title:'Nossa Estrutura',
        content:`<ul class="muted"><li>Auditório para 80 pessoas</li><li>Sala de oficinas equipadas</li><li>Laboratório de informática (10 computadores)</li><li>Espaço expositivo e biblioteca comunitária</li></ul>`
      },
      'jovem-digital':{
        title:'Jovem Digital',
        content:`<p class="muted">Programa de inclusão digital que oferece noções de informática básica, navegação segura, ferramentas de produtividade e introdução à produção de conteúdo digital.</p><p class="muted">Carga horária: 40 horas (módulos de 4 horas semanais). Público-alvo: jovens de 14 a 24 anos.</p>`
      },
      'musica':{title:'Oficina de Música',content:'<p class="muted">Aulas de violão, canto e percussão com professores locais. Objetivo: formar pequenos grupos e organizar apresentações públicas.</p>'},
      'artesanato':{title:'Artesanato e Economia Criativa',content:'<p class="muted">Ateliê focado em técnicas locais, apoio de comercialização em feiras e orientações para microempreendedores.</p>'},
      'cine':{title:'Cine Comunidade',content:'<p class="muted">Exibição mensal de filmes seguida de debate e oficina de crítica audiovisual para jovens.</p>'}
    };

    /* --- Render events --- */
    function renderEvents(){
      const el = document.getElementById('events-list');
      const ag = document.getElementById('agenda-list');
      el.innerHTML=''; ag.innerHTML='';
      events.slice(0,3).forEach(ev=>{
        const div = document.createElement('div'); div.className='event';
        div.innerHTML = `<div class="date">${ev.date}</div><div><strong>${ev.title}</strong><div class="muted">${ev.desc}</div></div>`;
        el.appendChild(div);
      });
      events.forEach(ev=>{
        const div = document.createElement('div'); div.className='event';
        div.innerHTML = `<div class="date">${ev.date}</div><div><strong>${ev.title}</strong><div class="muted">${ev.desc}</div></div>`;
        ag.appendChild(div);
      });
    }

    /* --- Modal / details --- */
    const modal = document.getElementById('modal');
    const modalBody = document.getElementById('modal-body');
    const modalTitle = document.getElementById('modal-title');
    function openModal(key){
      const info = details[key];
      if(!info) return;
      modalTitle.textContent = info.title;
      modalBody.innerHTML = info.content + '<div style="margin-top:12px"><button class="cta" onclick="closeModal()">Fechar</button></div>';
      modal.style.display='flex'; modal.setAttribute('aria-hidden','false');
      document.getElementById('modal-close').focus();
    }
    function closeModal(){ modal.style.display='none'; modal.setAttribute('aria-hidden','true'); }
    document.getElementById('modal-close').addEventListener('click',closeModal);
    modal.addEventListener('click',e=>{ if(e.target===modal) closeModal(); });

    document.querySelectorAll('[data-open]').forEach(btn=>btn.addEventListener('click',e=>{ openModal(e.currentTarget.dataset.open); }));

    document.getElementById('open-brochure').addEventListener('click',()=>{
      // generate a simple brochure on the fly (opens a printable page)
      const w = window.open('', '_blank');
      w.document.write(`<html><head><title>Brochure - Centro Cultural</title></head><body><h2>Centro Cultural Horizonte Novo</h2><p>Projeto de Extensão - Quatis (RJ)</p><p>Missão, projetos e contato: cultura@quatis.rj.gov.br</p></body></html>`);
      w.document.close();
    });

    document.getElementById('view-all').addEventListener('click',()=>{ location.hash='#agenda'; window.scrollTo({top:0,behavior:'smooth'}); });
    document.getElementById('donate-btn').addEventListener('click',()=>{ openModal('jovem-digital'); });
    document.getElementById('volunteer').addEventListener('click',()=>{ openModal('jovem-digital'); });

    /* smooth nav */
    document.querySelectorAll('[data-nav]').forEach(a=>a.addEventListener('click',e=>{ e.preventDefault(); const id = e.currentTarget.getAttribute('href').replace('#',''); document.getElementById(id).scrollIntoView({behavior:'smooth'}); history.replaceState(null,null,'#'+id); }));

    /* keyboard accessibility for modal */
    document.addEventListener('keydown',e=>{ if(e.key==='Escape') closeModal(); });

    /* initial render */
    renderEvents();

    /* deep-linking: if url has hash, scroll to it */
    if(location.hash){ const id = location.hash.replace('#',''); const el = document.getElementById(id); if(el) setTimeout(()=>el.scrollIntoView(),300); }
  </script>
</body>
</html>
