<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pasteur Samuel KONHI – Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600;700&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;}
body{font-family:'DM Sans',sans-serif;background:#F7F4EF;color:#1A1814;min-height:100vh;overflow-x:hidden;}
nav{display:flex;justify-content:space-between;align-items:center;padding:1.25rem 2.5rem;background:#F7F4EF;border-bottom:1px solid #E2DDD5;position:sticky;top:0;z-index:50;}
.nav-logo{font-family:'Cormorant Garamond',serif;font-size:1.2rem;font-weight:700;color:#B8860B;letter-spacing:0.03em;}
.nav-links{display:flex;gap:2rem;list-style:none;}
.nav-links a{font-size:0.8rem;letter-spacing:0.12em;text-transform:uppercase;color:#6B6760;text-decoration:none;transition:color 0.2s;}
.nav-links a:hover{color:#B8860B;}
.hero{display:grid;grid-template-columns:1fr 380px;min-height:88vh;overflow:hidden;}
.hero-left{padding:5rem 3rem 5rem 2.5rem;display:flex;flex-direction:column;justify-content:center;border-right:1px solid #E2DDD5;}
.label{font-size:0.7rem;letter-spacing:0.25em;text-transform:uppercase;color:#B8860B;margin-bottom:1.5rem;display:flex;align-items:center;gap:0.75rem;}
.label::after{content:'';flex:1;max-width:60px;height:1px;background:#B8860B;}
.hero-name{font-family:'Cormorant Garamond',serif;font-size:clamp(2.2rem,5vw,4.2rem);font-weight:700;line-height:1.05;color:#1A1814;margin-bottom:0.4rem;}
.hero-name em{font-style:normal;color:#B8860B;}
.hero-title{font-family:'Cormorant Garamond',serif;font-size:1.15rem;font-weight:400;color:#6B6760;margin-bottom:0.4rem;letter-spacing:0.04em;}
.hero-spec{font-size:0.82rem;color:#9A9690;margin-bottom:2.5rem;font-style:italic;}
.pills{display:flex;flex-wrap:wrap;gap:0.5rem;margin-bottom:3rem;}
.pill{padding:0.4rem 1rem;font-size:0.72rem;font-weight:500;letter-spacing:0.06em;border-radius:2px;border:1px solid;}
.pill-a{border-color:#378ADD;color:#185FA5;background:#E6F1FB;}
.pill-b{border-color:#1D9E75;color:#0F6E56;background:#E1F5EE;}
.pill-c{border-color:#D85A30;color:#993C1D;background:#FAECE7;}
.pill-d{border-color:#7F77DD;color:#3C3489;background:#EEEDFE;}
.pill-e{border-color:#BA7517;color:#854F0B;background:#FAEEDA;}
.cta{display:flex;gap:1rem;align-items:center;}
.btn-gold{padding:0.9rem 2.2rem;background:#B8860B;color:#fff;font-family:'DM Sans',sans-serif;font-size:0.8rem;font-weight:500;letter-spacing:0.1em;text-transform:uppercase;border:none;border-radius:2px;cursor:pointer;text-decoration:none;transition:background 0.2s,transform 0.2s;display:inline-block;}
.btn-gold:hover{background:#9A7009;transform:translateY(-1px);}
.btn-ghost{font-size:0.8rem;color:#6B6760;text-decoration:none;letter-spacing:0.06em;border-bottom:1px solid #6B6760;padding-bottom:1px;transition:color 0.2s;}
.btn-ghost:hover{color:#B8860B;border-color:#B8860B;}
.hero-right{background:#1A1814;display:flex;flex-direction:column;justify-content:center;align-items:center;padding:3rem 2rem;gap:2.5rem;position:relative;overflow:hidden;}
.hero-right::before{content:'PSK';font-family:'Cormorant Garamond',serif;font-size:14rem;font-weight:700;color:rgba(184,134,11,0.06);position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);line-height:1;pointer-events:none;user-select:none;}
.stat{text-align:center;z-index:1;border-top:1px solid rgba(255,255,255,0.08);width:100%;padding-top:2rem;}
.stat:first-child{border-top:none;padding-top:0;}
.stat-num{font-family:'Cormorant Garamond',serif;font-size:3.5rem;font-weight:700;color:#B8860B;display:block;line-height:1;margin-bottom:0.3rem;}
.stat-label{font-size:0.72rem;letter-spacing:0.15em;text-transform:uppercase;color:rgba(255,255,255,0.4);}
.about{border-top:1px solid #E2DDD5;border-bottom:1px solid #E2DDD5;padding:4rem 2.5rem;display:grid;grid-template-columns:280px 1fr;gap:4rem;align-items:start;background:#fff;}
.about-title{font-family:'Cormorant Garamond',serif;font-size:2.2rem;font-weight:700;color:#1A1814;line-height:1.2;}
.about-title span{color:#B8860B;}
.about-body{font-size:0.95rem;line-height:1.85;color:#4A4845;}
.about-body strong{color:#1A1814;font-weight:500;}
.skills{padding:5rem 2.5rem;background:#F7F4EF;}
.section-header{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:3rem;border-bottom:1px solid #E2DDD5;padding-bottom:1.5rem;}
.section-title{font-family:'Cormorant Garamond',serif;font-size:2.5rem;font-weight:700;color:#1A1814;}
.section-count{font-size:0.7rem;letter-spacing:0.2em;text-transform:uppercase;color:#B8860B;}
.skills-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:#E2DDD5;border:1px solid #E2DDD5;}
.skill{background:#fff;padding:2rem;transition:background 0.2s;}
.skill:hover{background:#FFFDF8;}
.skill-num{font-family:'Cormorant Garamond',serif;font-size:1rem;color:#B8860B;margin-bottom:0.75rem;font-weight:600;}
.skill-name{font-size:1rem;font-weight:500;color:#1A1814;margin-bottom:0.5rem;}
.skill-desc{font-size:0.82rem;color:#6B6760;line-height:1.7;margin-bottom:1rem;}
.dots{display:flex;gap:4px;}
.dot{width:6px;height:6px;border-radius:50%;background:#E2DDD5;}
.dot.on{background:#B8860B;}
.projects{padding:5rem 2.5rem;background:#1A1814;}
.projects .section-title{color:#F7F4EF;}
.projects .section-header{border-color:rgba(255,255,255,0.1);}
.proj-grid{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem;}
.proj{border:1px solid rgba(255,255,255,0.08);border-radius:4px;padding:2rem;transition:border-color 0.2s,transform 0.2s;}
.proj:hover{border-color:rgba(184,134,11,0.4);transform:translateY(-2px);}
.proj-tag{font-size:0.65rem;letter-spacing:0.15em;text-transform:uppercase;color:#B8860B;margin-bottom:1rem;display:flex;align-items:center;gap:0.5rem;}
.proj-tag::before{content:'';display:inline-block;width:20px;height:1px;background:#B8860B;}
.proj-title{font-family:'Cormorant Garamond',serif;font-size:1.5rem;font-weight:700;color:#F7F4EF;margin-bottom:0.75rem;line-height:1.2;}
.proj-desc{font-size:0.83rem;color:rgba(247,244,239,0.5);line-height:1.75;margin-bottom:1.25rem;}
.tags{display:flex;flex-wrap:wrap;gap:0.4rem;}
.tag{font-size:0.65rem;padding:0.2rem 0.6rem;border:1px solid rgba(255,255,255,0.12);color:rgba(255,255,255,0.45);border-radius:2px;letter-spacing:0.05em;}
.contact{padding:5rem 2.5rem;background:#F7F4EF;display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:start;}
.contact-left h2{font-family:'Cormorant Garamond',serif;font-size:3rem;font-weight:700;color:#1A1814;line-height:1.1;margin-bottom:1.5rem;}
.contact-left h2 em{font-style:normal;color:#B8860B;}
.contact-left p{font-size:0.9rem;color:#6B6760;line-height:1.8;margin-bottom:2.5rem;}
.c-item{display:flex;align-items:center;gap:1rem;padding:1rem 0;border-top:1px solid #E2DDD5;color:#4A4845;font-size:0.85rem;}
.c-item:last-child{border-bottom:1px solid #E2DDD5;}
.c-icon{width:36px;height:36px;border-radius:50%;background:#B8860B;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.c-icon svg{width:14px;height:14px;fill:#fff;}
form{display:flex;flex-direction:column;gap:1rem;}
form input,form textarea{width:100%;padding:0.85rem 1rem;background:#fff;border:1px solid #E2DDD5;border-radius:2px;font-family:'DM Sans',sans-serif;font-size:0.85rem;color:#1A1814;outline:none;transition:border-color 0.2s;}
form input:focus,form textarea:focus{border-color:#B8860B;}
form textarea{min-height:120px;resize:vertical;}
form input::placeholder,form textarea::placeholder{color:#B4B2A9;}
footer{background:#1A1814;padding:2rem 2.5rem;display:flex;justify-content:space-between;align-items:center;}
.footer-brand{font-family:'Cormorant Garamond',serif;font-size:1rem;color:#B8860B;font-weight:700;}
.footer-copy{font-size:0.75rem;color:rgba(255,255,255,0.3);letter-spacing:0.08em;}
.reveal{opacity:0;transform:translateY(25px);transition:opacity 0.7s ease,transform 0.7s ease;}
.reveal.visible{opacity:1;transform:translateY(0);}
@media(max-width:768px){
  nav{padding:1rem 1.5rem;}
  .nav-links{display:none;}
  .hero{grid-template-columns:1fr;}
  .hero-right{display:none;}
  .hero-left{padding:4rem 1.5rem;}
  .about{grid-template-columns:1fr;padding:3rem 1.5rem;gap:2rem;}
  .skills{padding:3rem 1.5rem;}
  .skills-grid{grid-template-columns:1fr;}
  .projects{padding:3rem 1.5rem;}
  .proj-grid{grid-template-columns:1fr;}
  .contact{grid-template-columns:1fr;padding:3rem 1.5rem;gap:3rem;}
  footer{flex-direction:column;gap:1rem;text-align:center;padding:1.5rem;}
}
</style>
</head>
<body>

<nav>
  <div class="nav-logo">Pasteur Samuel KONHI</div>
  <ul class="nav-links">
    <li><a href="#about">À propos</a></li>
    <li><a href="#skills">Compétences</a></li>
    <li><a href="#projects">Projets</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<div class="hero">
  <div class="hero-left">
    <p class="label">Abidjan, Côte d'Ivoire</p>
    <h1 class="hero-name">Pasteur Samuel<br><em>KONHI</em></h1>
    <p class="hero-title">Pasteur · Consultant · Professeur de SES</p>
    <p class="hero-spec">Ministère pastoral · Logiciels de gestion VBA/Excel · Sciences Économiques et Sociales</p>
    <div class="pills">
      <span class="pill pill-c">Pasteur &amp; Prédicateur</span>
      <span class="pill pill-a">Logiciels de gestion VBA</span>
      <span class="pill pill-e">Consultant SAGE</span>
      <span class="pill pill-d">Professeur de SES</span>
    </div>
    <div class="cta">
      <a href="#projects" class="btn-gold">Voir mes projets</a>
      <a href="#contact" class="btn-ghost">Me contacter</a>
    </div>
  </div>
  <div class="hero-right">
    <div class="stat">
      <span class="stat-num">10+</span>
      <span class="stat-label">Années d'expérience</span>
    </div>
    <div class="stat">
      <span class="stat-num">3</span>
      <span class="stat-label">Vocations maîtrisées</span>
    </div>
    <div class="stat">
      <span class="stat-num">∞</span>
      <span class="stat-label">Passion &amp; engagement</span>
    </div>
  </div>
</div>

<div class="about reveal" id="about">
  <div>
    <h2 class="about-title">Servir,<br><span>former &amp; créer</span></h2>
  </div>
  <div class="about-body">
    Pasteur engagé, je place ma foi au cœur de tout ce que j'entreprends. Je suis également <strong>Consultant en logiciels de gestion VBA/Excel</strong> — concevant des solutions métier sur mesure pour les entreprises ivoiriennes — et <strong>Professeur de Sciences Économiques et Sociales</strong> au secondaire. Trois vocations complémentaires, une seule exigence : <strong>l'excellence au service des autres</strong>.
  </div>
</div>

<div class="skills" id="skills">
  <div class="section-header reveal">
    <h2 class="section-title">Compétences</h2>
    <span class="section-count">06 domaines</span>
  </div>
  <div class="skills-grid">
    <div class="skill reveal">
      <div class="skill-num">01</div>
      <div class="skill-name">Pasteur &amp; Prédicateur</div>
      <div class="skill-desc">Enseignement biblique structuré, production de contenu vidéo pastoral, prédication et accompagnement spirituel des communautés.</div>
      <div class="dots"><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span></div>
    </div>
    <div class="skill reveal" style="transition-delay:0.1s">
      <div class="skill-num">02</div>
      <div class="skill-name">Développement VBA / Excel</div>
      <div class="skill-desc">Logiciels de gestion complets : caisse, stocks, facturation, paie, RH — interfaces UserForm professionnelles et export PDF.</div>
      <div class="dots"><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span></div>
    </div>
    <div class="skill reveal" style="transition-delay:0.2s">
      <div class="skill-num">03</div>
      <div class="skill-name">Consultant SAGE</div>
      <div class="skill-desc">Paramétrage SAGE Paie V7, génération de fichiers ASC, traitement des variables de paie en contexte ivoirien (FCFA).</div>
      <div class="dots"><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot"></span></div>
    </div>
    <div class="skill reveal" style="transition-delay:0.1s">
      <div class="skill-num">04</div>
      <div class="skill-name">Professeur de SES</div>
      <div class="skill-desc">Enseignement des Sciences Économiques et Sociales au secondaire. Cours, exercices, corrections et accompagnement pédagogique.</div>
      <div class="dots"><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span></div>
    </div>
    <div class="skill reveal" style="transition-delay:0.2s">
      <div class="skill-num">05</div>
      <div class="skill-name">Automatisation bureautique</div>
      <div class="skill-desc">Rapports PDF automatiques, import/export de données, tableaux de bord dynamiques et macros avancées.</div>
      <div class="dots"><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span></div>
    </div>
    <div class="skill reveal" style="transition-delay:0.3s">
      <div class="skill-num">06</div>
      <div class="skill-name">Gestion de projet</div>
      <div class="skill-desc">Pilotage de projets logiciels de A à Z : spécification, développement, tests, déploiement et formation des utilisateurs.</div>
      <div class="dots"><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot on"></span><span class="dot"></span></div>
    </div>
  </div>
</div>

<div class="projects" id="projects">
  <div class="section-header reveal">
    <h2 class="section-title">Projets phares</h2>
    <span class="section-count" style="color:rgba(255,255,255,0.35);">04 réalisations</span>
  </div>
  <div class="proj-grid">
    <div class="proj reveal">
      <div class="proj-tag">Pastoral · Vidéo</div>
      <div class="proj-title">Série "Les Mystères de la Pâque"</div>
      <div class="proj-desc">Enseignement biblique en vidéo autour d'Exode 12, Ésaïe 53 et Matthieu 26. Script, prompteur et production complète.</div>
      <div class="tags"><span class="tag">Exégèse</span><span class="tag">Production vidéo</span><span class="tag">Script</span></div>
    </div>
    <div class="proj reveal" style="transition-delay:0.15s">
      <div class="proj-tag">VBA · Excel · Caisse</div>
      <div class="proj-title">CAISSE APP — GIMAC SARL</div>
      <div class="proj-desc">Logiciel de point de vente complet pour la gestion du ciment : caisse temps réel, scan code-barres, sélection clients et factures PDF.</div>
      <div class="tags"><span class="tag">UserForms</span><span class="tag">PDF Export</span><span class="tag">Barcode</span><span class="tag">Timer</span></div>
    </div>
    <div class="proj reveal" style="transition-delay:0.3s">
      <div class="proj-tag">SAGE · Paie · RH</div>
      <div class="proj-title">Automatisation SAGE Paie V7</div>
      <div class="proj-desc">Outil VBA de génération automatique de fichiers ASC : heures sup, primes, absences et avances. Adapté au contexte ivoirien.</div>
      <div class="tags"><span class="tag">SAGE V7</span><span class="tag">Import ASC</span><span class="tag">Excel VBA</span></div>
    </div>
    <div class="proj reveal" style="transition-delay:0.45s">
      <div class="proj-tag">SES · Pédagogie</div>
      <div class="proj-title">Cours SES — Seconde &amp; Première STMG</div>
      <div class="proj-desc">10 dossiers pédagogiques complets : cours structurés, exercices corrigés, sociologie de la socialisation et gestion des risques.</div>
      <div class="tags"><span class="tag">Économie</span><span class="tag">Sociologie</span><span class="tag">STMG</span><span class="tag">Seconde</span></div>
    </div>
  </div>
</div>

<div class="contact reveal" id="contact">
  <div class="contact-left">
    <h2>Travaillons<br><em>ensemble</em></h2>
    <p>Besoin d'un logiciel de gestion sur mesure, d'un conseil SAGE, d'un cours de SES ou d'un accompagnement pastoral ? Je suis à votre écoute.</p>
    <div class="c-item">
      <div class="c-icon"><svg viewBox="0 0 24 24"><path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4-8 5-8-5V6l8 5 8-5v2z"/></svg></div>
      <span>franckguihikonhi@gmail.com</span>
    </div>
    <div class="c-item">
      <div class="c-icon"><svg viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5S10.62 6.5 12 6.5s2.5 1.12 2.5 2.5S13.38 11.5 12 11.5z"/></svg></div>
      <span>Abidjan, Côte d'Ivoire</span>
    </div>
    <div class="c-item">
      <div class="c-icon"><svg viewBox="0 0 24 24"><path d="M12 12c2.7 0 4.8-2.1 4.8-4.8S14.7 2.4 12 2.4 7.2 4.5 7.2 7.2 9.3 12 12 12zm0 2.4c-3.2 0-9.6 1.6-9.6 4.8v2.4h19.2v-2.4c0-3.2-6.4-4.8-9.6-4.8z"/></svg></div>
      <span>Pasteur · Consultant · Professeur SES</span>
    </div>
  </div>
  <div>
    <form onsubmit="return false;">
      <input type="text" placeholder="Votre nom complet">
      <input type="email" placeholder="Votre adresse email">
      <input type="text" placeholder="Objet : Accompagnement pastoral, Logiciel VBA, Cours SES…">
      <textarea placeholder="Décrivez votre besoin en quelques lignes…"></textarea>
      <button type="submit" class="btn-gold" style="align-self:flex-start;">Envoyer le message</button>
    </form>
  </div>
</div>

<footer>
  <div class="footer-brand">Pasteur Samuel KONHI</div>
  <div class="footer-copy">© 2026 · Pasteur · Consultant · Professeur SES · Abidjan</div>
</footer>

<script>
const reveals = document.querySelectorAll('.reveal');
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('visible'); });
}, { threshold: 0.1 });
reveals.forEach(el => observer.observe(el));
</script>

</body>
</html># mon-portfolio
c'est mon portfolio
