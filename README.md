<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cœurs Solidaires — ONG caritative</title>
<meta name="description" content="ONG caritative qui accompagne les familles démunies en Côte d'Ivoire grâce à des donateurs institutionnels et individuels du monde entier.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,500;9..144,600;9..144,700&family=Manrope:wght@400;500;600;700;800&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --indigo: #14213D;
    --indigo-deep: #0D1830;
    --ivory: #FAF3E4;
    --mango: #F2994A;
    --hibiscus: #E63950;
    --ndop: #1E8A5F;
    --sunflower: #F4B942;
    --ink: #1A1A1A;
    --radius: 14px;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'Manrope',sans-serif;
    background:var(--ivory);
    color:var(--indigo-deep);
    line-height:1.55;
    overflow-x:hidden;
  }
  h1,h2,h3{font-family:'Fraunces',serif;letter-spacing:-0.01em;}
  a{text-decoration:none;color:inherit;}
  img{max-width:100%;display:block;}
  .eyebrow{
    font-family:'IBM Plex Mono',monospace;
    text-transform:uppercase;
    letter-spacing:.12em;
    font-size:.72rem;
    font-weight:500;
    opacity:.75;
  }
  .container{max-width:1140px;margin:0 auto;padding:0 24px;}
  .btn{
    display:inline-flex;align-items:center;gap:8px;
    padding:14px 26px;border-radius:999px;
    font-weight:700;font-size:.95rem;
    border:2px solid transparent;
    cursor:pointer;transition:transform .18s ease, box-shadow .18s ease;
  }
  .btn:focus-visible{outline:3px solid var(--sunflower);outline-offset:3px;}
  .btn:hover{transform:translateY(-2px);}
  .btn-primary{background:var(--hibiscus);color:#fff;box-shadow:0 8px 20px rgba(230,57,80,.35);}
  .btn-primary:hover{box-shadow:0 12px 26px rgba(230,57,80,.45);}
  .btn-outline{background:transparent;border-color:var(--ivory);color:var(--ivory);}
  .btn-dark-outline{background:transparent;border-color:var(--indigo);color:var(--indigo);}

  /* ---- Pagne signature pattern (wax-print border) ---- */
  .pagne-strip{
    height:22px;width:100%;
    background:
      linear-gradient(135deg, var(--mango) 25%, transparent 25%) 0 0/22px 22px,
      linear-gradient(225deg, var(--hibiscus) 25%, transparent 25%) 0 0/22px 22px,
      linear-gradient(315deg, var(--ndop) 25%, transparent 25%) 0 0/22px 22px,
      linear-gradient(45deg, var(--sunflower) 25%, transparent 25%) 0 0/22px 22px;
    background-color:var(--indigo);
  }

  /* ---- Nav ---- */
  header{
    position:sticky;top:0;z-index:50;
    background:rgba(250,243,228,.92);
    backdrop-filter:blur(6px);
    border-bottom:1px solid rgba(20,33,61,.08);
  }
  nav{
    display:flex;align-items:center;justify-content:space-between;
    padding:16px 24px;max-width:1140px;margin:0 auto;
  }
  .logo{
    font-family:'Fraunces',serif;font-weight:700;font-size:1.3rem;
    display:flex;align-items:center;gap:10px;color:var(--indigo);
  }
  .logo-mark{
    width:34px;height:34px;border-radius:50%;
    background:conic-gradient(var(--mango),var(--hibiscus),var(--ndop),var(--sunflower),var(--mango));
    flex-shrink:0;
  }
  .nav-links{display:flex;gap:28px;align-items:center;}
  .nav-links a{font-weight:600;font-size:.92rem;opacity:.85;}
  .nav-links a:hover{opacity:1;color:var(--hibiscus);}
  .lang-switch{
    font-family:'IBM Plex Mono',monospace;font-size:.75rem;
    border:1px solid rgba(20,33,61,.25);border-radius:999px;
    padding:5px 12px;display:flex;gap:6px;
  }
  .lang-switch span{cursor:pointer;opacity:.5;}
  .lang-switch span.active{opacity:1;font-weight:600;color:var(--hibiscus);}
  .burger{display:none;background:none;border:none;font-size:1.4rem;cursor:pointer;color:var(--indigo);}

  @media(max-width:840px){
    .nav-links{
      position:fixed;top:70px;left:0;right:0;
      background:var(--ivory);flex-direction:column;
      padding:24px;gap:18px;
      transform:translateY(-140%);transition:transform .3s ease;
      border-bottom:1px solid rgba(20,33,61,.1);
    }
    .nav-links.open{transform:translateY(0);}
    .burger{display:block;}
  }

  /* ---- Hero ---- */
  .hero{
    background:var(--indigo);
    color:var(--ivory);
    padding:80px 0 96px;
    position:relative;
    overflow:hidden;
  }
  .hero::after{
    content:"";position:absolute;inset:0;
    background:radial-gradient(circle at 82% 20%, rgba(244,185,66,.16), transparent 55%),
               radial-gradient(circle at 10% 90%, rgba(230,57,80,.14), transparent 50%);
    pointer-events:none;
  }
  .hero-inner{
    display:grid;grid-template-columns:1.2fr .8fr;gap:56px;align-items:center;
    position:relative;z-index:1;
  }
  .hero h1{font-size:clamp(2.2rem,4.6vw,3.4rem);font-weight:600;line-height:1.08;margin:14px 0 20px;}
  .hero h1 em{font-style:normal;color:var(--sunflower);}
  .hero p{font-size:1.08rem;opacity:.88;max-width:46ch;margin-bottom:32px;}
  .hero-actions{display:flex;gap:14px;flex-wrap:wrap;}
  .hero-stats{
    display:flex;gap:32px;margin-top:48px;flex-wrap:wrap;
  }
  .hero-stats div strong{
    display:block;font-family:'Fraunces',serif;font-size:2rem;color:var(--sunflower);
  }
  .hero-stats div span{font-size:.8rem;opacity:.75;}
  .hero-visual{
    position:relative;aspect-ratio:4/5;border-radius:24px;overflow:hidden;
    background:linear-gradient(160deg,var(--mango),var(--hibiscus) 55%,var(--indigo-deep));
    display:flex;align-items:center;justify-content:center;
    box-shadow:0 30px 60px rgba(0,0,0,.35);
  }
  .hero-visual .badge{
    position:absolute;top:18px;left:18px;
    background:var(--ivory);color:var(--indigo);
    font-family:'IBM Plex Mono',monospace;font-size:.7rem;font-weight:600;
    padding:8px 14px;border-radius:999px;
    display:flex;align-items:center;gap:6px;
  }
  .hero-visual .badge::before{
    content:"";width:7px;height:7px;border-radius:50%;background:var(--hibiscus);
    box-shadow:0 0 0 4px rgba(230,57,80,.25);
  }
  .hero-visual-caption{
    position:absolute;bottom:0;left:0;right:0;
    background:linear-gradient(0deg, rgba(13,24,48,.85), transparent);
    padding:60px 20px 18px;color:#fff;font-size:.85rem;
  }
  @media(max-width:900px){
    .hero-inner{grid-template-columns:1fr;}
    .hero-visual{order:-1;aspect-ratio:16/9;}
  }

  /* ---- Section basics ---- */
  section{padding:88px 0;}
  .section-head{max-width:640px;margin-bottom:48px;}
  .section-head h2{font-size:clamp(1.7rem,3vw,2.3rem);font-weight:600;margin-top:10px;}
  .section-head p{opacity:.75;margin-top:12px;}

  /* ---- Campaign spotlight ---- */
  .campaign{background:var(--indigo);color:var(--ivory);}
  .campaign-card{
    background:var(--indigo-deep);
    border-radius:20px;padding:40px;
    display:grid;grid-template-columns:1fr 1fr;gap:40px;
    border:1px solid rgba(250,243,228,.1);
  }
  .campaign-card h3{font-size:1.6rem;font-weight:600;margin:10px 0 14px;}
  .campaign-card p{opacity:.8;}
  .progress-wrap{margin-top:26px;}
  .progress-track{
    height:12px;border-radius:999px;background:rgba(250,243,228,.15);overflow:hidden;
  }
  .progress-fill{
    height:100%;border-radius:999px;width:64%;
    background:linear-gradient(90deg,var(--sunflower),var(--mango));
  }
  .progress-meta{display:flex;justify-content:space-between;margin-top:10px;font-size:.85rem;opacity:.8;}
  .campaign-list{list-style:none;margin-top:20px;display:flex;flex-direction:column;gap:12px;}
  .campaign-list li{display:flex;gap:10px;font-size:.92rem;opacity:.9;}
  .campaign-list li::before{content:"◆";color:var(--sunflower);font-size:.7rem;margin-top:5px;}
  @media(max-width:760px){.campaign-card{grid-template-columns:1fr;}}

  /* ---- Activities gallery ---- */
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:24px;}
  .activity-card{
    border-radius:var(--radius);overflow:hidden;
    background:#fff;border:1px solid rgba(20,33,61,.08);
    transition:transform .25s ease, box-shadow .25s ease;
  }
  .activity-card:hover{transform:translateY(-6px);box-shadow:0 18px 34px rgba(20,33,61,.12);}
  .activity-photo{
    aspect-ratio:4/3;position:relative;
    display:flex;align-items:flex-end;
    color:#fff;padding:16px;
  }
  .activity-photo span.tag{
    position:absolute;top:14px;left:14px;
    font-family:'IBM Plex Mono',monospace;font-size:.68rem;
    background:rgba(13,24,48,.55);padding:5px 10px;border-radius:999px;
  }
  .activity-photo h4{font-family:'Fraunces',serif;font-size:1.15rem;font-weight:600;position:relative;z-index:1;}
  .activity-photo::after{
    content:"";position:absolute;inset:0;
    background:linear-gradient(0deg, rgba(13,24,48,.75), transparent 60%);
  }
  .activity-body{padding:16px 18px 20px;}
  .activity-body p{font-size:.88rem;opacity:.75;}
  .photo-note{
    margin-top:8px;font-size:.72rem;font-family:'IBM Plex Mono',monospace;opacity:.55;
  }

  /* ---- Donate section ---- */
  .donate-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:22px;}
  .donate-card{
    background:#fff;border-radius:var(--radius);padding:28px 24px;
    border:1px solid rgba(20,33,61,.08);
    display:flex;flex-direction:column;gap:10px;
  }
  .donate-card .icon{
    width:44px;height:44px;border-radius:12px;
    display:flex;align-items:center;justify-content:center;
    font-size:1.3rem;color:#fff;
  }
  .donate-card h3{font-size:1.15rem;font-weight:600;}
  .donate-card p{font-size:.87rem;opacity:.72;}
  .donate-card .placeholder{
    font-family:'IBM Plex Mono',monospace;font-size:.78rem;
    background:rgba(20,33,61,.05);padding:10px 12px;border-radius:8px;
    color:var(--indigo);
  }

  /* ---- Partners ---- */
  .partners-strip{
    display:flex;flex-wrap:wrap;gap:18px;justify-content:space-between;align-items:center;
  }
  .partner-pill{
    flex:1;min-width:140px;text-align:center;
    padding:20px 14px;border-radius:12px;
    background:rgba(20,33,61,.04);
    font-family:'IBM Plex Mono',monospace;font-size:.78rem;font-weight:500;opacity:.7;
  }

  /* ---- Contact ---- */
  .contact{background:var(--indigo);color:var(--ivory);}
  .contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:56px;}
  .contact-grid form{display:flex;flex-direction:column;gap:14px;}
  .contact-grid input, .contact-grid textarea{
    background:rgba(250,243,228,.08);border:1px solid rgba(250,243,228,.2);
    border-radius:10px;padding:14px;color:var(--ivory);font-family:'Manrope',sans-serif;font-size:.92rem;
  }
  .contact-grid input::placeholder,.contact-grid textarea::placeholder{color:rgba(250,243,228,.5);}
  .contact-grid input:focus,.contact-grid textarea:focus{outline:2px solid var(--sunflower);}
  .contact-side{display:flex;flex-direction:column;gap:22px;}
  .contact-line{display:flex;gap:14px;align-items:flex-start;}
  .contact-line .dot{
    width:38px;height:38px;border-radius:10px;flex-shrink:0;
    display:flex;align-items:center;justify-content:center;font-size:1.1rem;
    background:rgba(250,243,228,.1);
  }
  .contact-line strong{display:block;font-size:.92rem;}
  .contact-line span{font-size:.85rem;opacity:.75;}
  .whatsapp-btn{
    background:var(--ndop);color:#fff;justify-content:center;
  }
  @media(max-width:840px){.contact-grid{grid-template-columns:1fr;}}

  footer{background:var(--indigo-deep);color:rgba(250,243,228,.65);padding:36px 0;}
  .footer-inner{display:flex;justify-content:space-between;flex-wrap:wrap;gap:14px;font-size:.82rem;}
  .footer-inner a{opacity:.8;}
  .footer-inner a:hover{opacity:1;color:var(--sunflower);}

  [data-reveal]{opacity:0;transform:translateY(18px);transition:opacity .6s ease, transform .6s ease;}
  [data-reveal].in{opacity:1;transform:translateY(0);}
  @media(prefers-reduced-motion:reduce){
    [data-reveal]{transition:none;opacity:1;transform:none;}
    .activity-card:hover, .btn:hover{transform:none;}
  }
</style>
</head>
<body>

<header>
  <nav>
    <div class="logo"><span class="logo-mark"></span>Cœurs Solidaires</div>
    <div class="nav-links" id="navLinks">
      <a href="#activites">Nos activités</a>
      <a href="#campagne">Campagne en cours</a>
      <a href="#don">Faire un don</a>
      <a href="#partenaires">Partenaires</a>
      <a href="#contact">Contact</a>
      <div class="lang-switch"><span class="active">FR</span><span>EN</span></div>
    </div>
    <button class="burger" id="burgerBtn" aria-label="Ouvrir le menu">☰</button>
  </nav>
</header>

<div class="pagne-strip"></div>

<section class="hero">
  <div class="container hero-inner">
    <div>
      <p class="eyebrow">ONG — Solidarité &amp; entraide, Côte d'Ivoire</p>
      <h1>Chaque fin d'année,<br>une famille retrouve <em>l'espoir</em>.</h1>
      <p>Nous relions donateurs institutionnels et individuels, en Côte d'Ivoire comme à l'international, pour offrir vivres, kits scolaires et soutien direct aux familles démunies.</p>
      <div class="hero-actions">
        <a href="#don" class="btn btn-primary">Faire un don maintenant →</a>
        <a href="#activites" class="btn btn-outline">Voir nos actions</a>
      </div>
      <div class="hero-stats">
        <div><strong>1 240+</strong><span>Familles soutenues</span></div>
        <div><strong>18</strong><span>Actions menées</span></div>
        <div><strong>7</strong><span>Pays des donateurs</span></div>
      </div>
    </div>
    <div class="hero-visual">
      <span class="badge">Campagne active</span>
      <div class="hero-visual-caption">
        <strong>Distribution de fin d'année 2026</strong><br>
        <span style="opacity:.8">📷 Remplacez ce bloc par une photo de votre dernière distribution</span>
      </div>
    </div>
  </div>
</section>

<div class="pagne-strip"></div>

<!-- CAMPAGNE EN COURS -->
<section class="campaign" id="campagne">
  <div class="container">
    <div class="section-head" data-reveal>
      <p class="eyebrow" style="color:var(--sunflower)">En ce moment</p>
      <h2>Campagne de fin d'année 2026</h2>
      <p>Chaque décembre, nous organisons notre plus grande collecte pour offrir vivres, vêtements et fournitures scolaires aux familles les plus vulnérables d'Abidjan et de l'intérieur du pays.</p>
    </div>
    <div class="campaign-card" data-reveal>
      <div>
        <p class="eyebrow" style="color:var(--sunflower)">Objectif de collecte</p>
        <h3>8 500 000 FCFA pour 300 familles</h3>
        <p>Les fonds couvrent kits alimentaires, kits d'hygiène et fournitures scolaires pour la rentrée de janvier.</p>
        <div class="progress-wrap">
          <div class="progress-track"><div class="progress-fill"></div></div>
          <div class="progress-meta"><span>5 440 000 FCFA collectés</span><span>64%</span></div>
        </div>
        <a href="#don" class="btn btn-primary" style="margin-top:24px;">Contribuer à cette campagne</a>
      </div>
      <div>
        <p class="eyebrow" style="color:var(--sunflower)">Ce que couvre votre don</p>
        <ul class="campaign-list">
          <li>Kits alimentaires (riz, huile, produits de première nécessité)</li>
          <li>Kits scolaires pour la rentrée de janvier</li>
          <li>Produits d'hygiène et de première nécessité</li>
          <li>Frais de transport et logistique de distribution</li>
          <li>Suivi et accompagnement des familles identifiées</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ACTIVITÉS RÉALISÉES -->
<section id="activites">
  <div class="container">
    <div class="section-head" data-reveal>
      <p class="eyebrow" style="color:var(--hibiscus)">Nos actions</p>
      <h2>Des activités menées sur le terrain</h2>
      <p>Un aperçu des actions déjà réalisées avec nos partenaires et donateurs. Remplacez chaque bloc-photo par vos propres images.</p>
    </div>
    <div class="grid">

      <div class="activity-card" data-reveal>
        <div class="activity-photo" style="background:linear-gradient(160deg,var(--mango),var(--hibiscus));">
          <span class="tag">Décembre 2025</span>
          <h4>Distribution de vivres</h4>
        </div>
        <div class="activity-body">
          <p>320 familles bénéficiaires à Abobo et Yopougon, en partenariat avec 3 entreprises locales.</p>
          <p class="photo-note">📷 zone photo — remplacer par une image réelle</p>
        </div>
      </div>

      <div class="activity-card" data-reveal>
        <div class="activity-photo" style="background:linear-gradient(160deg,var(--ndop),var(--indigo));">
          <span class="tag">Septembre 2025</span>
          <h4>Kits de rentrée scolaire</h4>
        </div>
        <div class="activity-body">
          <p>450 kits distribués aux enfants des familles suivies par nos travailleurs sociaux.</p>
          <p class="photo-note">📷 zone photo — remplacer par une image réelle</p>
        </div>
      </div>

      <div class="activity-card" data-reveal>
        <div class="activity-photo" style="background:linear-gradient(160deg,var(--sunflower),var(--mango));">
          <span class="tag">Mars 2026</span>
          <h4>Kits d'hygiène &amp; santé</h4>
        </div>
        <div class="activity-body">
          <p>Distribution de kits sanitaires en collaboration avec un donateur institutionnel international.</p>
          <p class="photo-note">📷 zone photo — remplacer par une image réelle</p>
        </div>
      </div>

      <div class="activity-card" data-reveal>
        <div class="activity-photo" style="background:linear-gradient(160deg,var(--hibiscus),var(--indigo));">
          <span class="tag">Juin 2025</span>
          <h4>Soutien aux mères isolées</h4>
        </div>
        <div class="activity-body">
          <p>Accompagnement financier ponctuel et mise en relation avec des activités génératrices de revenus.</p>
          <p class="photo-note">📷 zone photo — remplacer par une image réelle</p>
        </div>
      </div>

      <div class="activity-card" data-reveal>
        <div class="activity-photo" style="background:linear-gradient(160deg,var(--indigo),var(--ndop));">
          <span class="tag">Décembre 2024</span>
          <h4>Grande collecte de fin d'année</h4>
        </div>
        <div class="activity-body">
          <p>Première édition de la campagne annuelle, 210 familles soutenues sur 4 communes.</p>
          <p class="photo-note">📷 zone photo — remplacer par une image réelle</p>
        </div>
      </div>

      <div class="activity-card" data-reveal>
        <div class="activity-photo" style="background:linear-gradient(160deg,var(--mango),var(--sunflower));">
          <span class="tag">Octobre 2024</span>
          <h4>Visite &amp; recensement des familles</h4>
        </div>
        <div class="activity-body">
          <p>Identification des familles prioritaires avec les chefs de quartier et travailleurs sociaux.</p>
          <p class="photo-note">📷 zone photo — remplacer par une image réelle</p>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- FAIRE UN DON -->
<section id="don" style="background:rgba(20,33,61,.03);">
  <div class="container">
    <div class="section-head" data-reveal>
      <p class="eyebrow" style="color:var(--hibiscus)">Faire un don</p>
      <h2>Plusieurs moyens de soutenir nos actions</h2>
      <p>Choisissez le mode qui vous convient — donateurs en Côte d'Ivoire comme à l'international.</p>
    </div>
    <div class="donate-grid">

      <div class="donate-card" data-reveal>
        <div class="icon" style="background:var(--mango);">📱</div>
        <h3>Mobile Money</h3>
        <p>Orange Money, MTN Money, Wave — pour les donateurs en Côte d'Ivoire.</p>
        <div class="placeholder">Numéro : +225 XX XX XX XX XX<br>Nom : [À compléter]</div>
      </div>

      <div class="donate-card" data-reveal>
        <div class="icon" style="background:var(--ndop);">🏦</div>
        <h3>Virement bancaire</h3>
        <p>Pour les dons institutionnels et les transferts nationaux.</p>
        <div class="placeholder">IBAN : CI00 XXXX XXXX XXXX<br>Banque : [À compléter]</div>
      </div>

      <div class="donate-card" data-reveal>
        <div class="icon" style="background:var(--indigo);">🌍</div>
        <h3>Virement international</h3>
        <p>PayPal, Wise ou virement SWIFT pour les donateurs hors Côte d'Ivoire.</p>
        <div class="placeholder">SWIFT/BIC : [À compléter]<br>PayPal : don@[votre-ong].org</div>
      </div>

      <div class="donate-card" data-reveal>
        <div class="icon" style="background:var(--hibiscus);">💬</div>
        <h3>Contact direct</h3>
        <p>Pour un don en nature, un partenariat institutionnel ou une question.</p>
        <a href="https://wa.me/225XXXXXXXXX" class="btn whatsapp-btn" style="margin-top:6px;">Écrire sur WhatsApp</a>
      </div>

    </div>
  </div>
</section>

<!-- PARTENAIRES -->
<section id="partenaires">
  <div class="container">
    <div class="section-head" data-reveal>
      <p class="eyebrow" style="color:var(--ndop)">Ils nous font confiance</p>
      <h2>Donateurs institutionnels &amp; partenaires</h2>
    </div>
    <div class="partners-strip" data-reveal>
      <div class="partner-pill">Entreprise A</div>
      <div class="partner-pill">Fondation B</div>
      <div class="partner-pill">Institution C</div>
      <div class="partner-pill">Diaspora Ivoirienne — France</div>
      <div class="partner-pill">Partenaire international D</div>
    </div>
  </div>
</section>

<div class="pagne-strip"></div>

<!-- CONTACT -->
<section class="contact" id="contact">
  <div class="container contact-grid">
    <div data-reveal>
      <p class="eyebrow" style="color:var(--sunflower)">Contact</p>
      <h2 style="font-size:1.8rem;margin:10px 0 22px;">Parlons de votre soutien</h2>
      <form onsubmit="event.preventDefault(); window.location.href='mailto:contact@coeurs-solidaires.org?subject=Message depuis le site';">
        <input type="text" placeholder="Votre nom" required>
        <input type="email" placeholder="Votre e-mail" required>
        <textarea rows="4" placeholder="Votre message"></textarea>
        <button type="submit" class="btn btn-primary">Envoyer le message</button>
      </form>
    </div>
    <div class="contact-side" data-reveal>
      <div class="contact-line">
        <div class="dot">📍</div>
        <div><strong>Adresse</strong><br><span>Abidjan, Côte d'Ivoire — [quartier à compléter]</span></div>
      </div>
      <div class="contact-line">
        <div class="dot">✉️</div>
        <div><strong>E-mail</strong><br><span>contact@coeurs-solidaires.org</span></div>
      </div>
      <div class="contact-line">
        <div class="dot">📞</div>
        <div><strong>Téléphone / WhatsApp</strong><br><span>+225 XX XX XX XX XX</span></div>
      </div>
      <div class="contact-line">
        <div class="dot">🌐</div>
        <div><strong>Donateurs internationaux</strong><br><span>Site disponible en français et anglais — écrivez-nous dans votre langue.</span></div>
      </div>
      <a href="https://wa.me/225XXXXXXXXX" class="btn whatsapp-btn" style="margin-top:6px;">Discuter sur WhatsApp</a>
    </div>
  </div>
</section>

<footer>
  <div class="container footer-inner">
    <span>© 2026 Cœurs Solidaires — ONG caritative. Tous droits réservés.</span>
    <div style="display:flex;gap:18px;">
      <a href="#">Facebook</a>
      <a href="#">Instagram</a>
      <a href="#">LinkedIn</a>
    </div>
  </div>
</footer>

<script>
  const burger = document.getElementById('burgerBtn');
  const links = document.getElementById('navLinks');
  burger.addEventListener('click', () => links.classList.toggle('open'));
  links.querySelectorAll('a').forEach(a => a.addEventListener('click', () => links.classList.remove('open')));

  const io = new IntersectionObserver(entries => {
    entries.forEach(e => { if(e.isIntersecting){ e.target.classList.add('in'); io.unobserve(e.target); } });
  }, {threshold:.15});
  document.querySelectorAll('[data-reveal]').forEach(el => io.observe(el));
</script>

</body>
</html>
