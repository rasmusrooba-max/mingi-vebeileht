<!DOCTYPE html>
<html lang="et">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Paide Masinatehase Spordihall</title>
  <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;900&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --black:      #0A0A0F;
      --dark:       #111118;
      --dark-mid:   #17171F;
      --panel:      #1E1E28;
      --blue-deep:  #1048A0;
      --blue:       #1565C0;
      --blue-light: #42A5F5;
      --blue-pale:  #90CAF9;
      --white:      #F0F0F5;
      --grey:       #9090A0;
      --grey-light: #C8C8D8;
      --rule:       rgba(66,165,245,0.18);
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--black);
      color: var(--white);
      font-family: 'Inter', sans-serif;
      font-size: 16px;
      line-height: 1.6;
      overflow-x: hidden;
    }

    /* ── NAV ── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 0 5vw;
      height: 64px;
      background: rgba(10,10,15,0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--rule);
    }
    .nav-logo {
      font-family: 'Barlow Condensed', sans-serif;
      font-weight: 900;
      font-size: 1.15rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--white);
      text-decoration: none;
      line-height: 1.1;
    }
    .nav-logo span { color: var(--blue-light); }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      font-size: 0.78rem; font-weight: 500; letter-spacing: 0.12em;
      text-transform: uppercase; color: var(--grey-light);
      text-decoration: none; transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--blue-light); }
    .nav-cta {
      background: var(--blue); color: #fff;
      padding: 0.45rem 1.2rem;
      font-size: 0.75rem; font-weight: 600; letter-spacing: 0.1em;
      text-transform: uppercase; text-decoration: none;
      border: none; cursor: pointer;
      transition: background 0.2s;
    }
    .nav-cta:hover { background: var(--blue-light); color: var(--black); }
    .nav-mobile-toggle { display: none; flex-direction: column; gap: 5px; cursor: pointer; background: none; border: none; }
    .nav-mobile-toggle span { width: 24px; height: 2px; background: var(--white); display: block; }

    /* ── HERO ── */
    #hero {
      position: relative; min-height: 100vh;
      display: flex; align-items: flex-end;
      padding: 0 5vw 8vh;
      overflow: hidden;
      background: var(--black);
    }
    .hero-bg {
      position: absolute; inset: 0;
      background:
        linear-gradient(135deg, rgba(16,72,160,0.35) 0%, transparent 55%),
        linear-gradient(to bottom, transparent 40%, rgba(10,10,15,0.95) 100%);
      z-index: 1;
    }
    /* Diagonal industrial stripe — the signature element */
    .hero-stripe {
      position: absolute; top: 0; right: -10vw; width: 55vw; height: 100%;
      background: linear-gradient(135deg, transparent 49.5%, rgba(21,101,192,0.12) 49.5%);
      border-left: 2px solid rgba(66,165,245,0.25);
      transform: skewX(-6deg);
      z-index: 1;
    }
    .hero-stripe-inner {
      position: absolute; top: 0; right: 8vw; width: 55vw; height: 100%;
      background: linear-gradient(135deg, transparent 49.5%, rgba(21,101,192,0.06) 49.5%);
      border-left: 1px solid rgba(66,165,245,0.12);
      transform: skewX(-6deg);
      z-index: 1;
    }
    .hero-grid-lines {
      position: absolute; inset: 0; z-index: 1;
      background-image:
        repeating-linear-gradient(0deg, transparent, transparent 79px, rgba(66,165,245,0.04) 80px),
        repeating-linear-gradient(90deg, transparent, transparent 79px, rgba(66,165,245,0.04) 80px);
    }
    .hero-content { position: relative; z-index: 2; max-width: 820px; }
    .hero-eyebrow {
      display: inline-block;
      font-size: 0.72rem; font-weight: 600; letter-spacing: 0.2em;
      text-transform: uppercase; color: var(--blue-light);
      border-left: 3px solid var(--blue-light);
      padding-left: 0.75rem;
      margin-bottom: 1.5rem;
    }
    .hero-title {
      font-family: 'Barlow Condensed', sans-serif;
      font-weight: 900;
      font-size: clamp(3.5rem, 10vw, 8rem);
      line-height: 0.92;
      text-transform: uppercase;
      letter-spacing: -0.01em;
      margin-bottom: 1.5rem;
    }
    .hero-title .line-blue { color: var(--blue-light); }
    .hero-title .line-outline {
      -webkit-text-stroke: 2px var(--blue-deep);
      color: transparent;
    }
    .hero-sub {
      font-size: 1.05rem; font-weight: 300; color: var(--grey-light);
      max-width: 480px; margin-bottom: 2.5rem; line-height: 1.7;
    }
    .hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; }
    .btn-primary {
      background: var(--blue); color: #fff;
      padding: 0.85rem 2.2rem;
      font-size: 0.82rem; font-weight: 600; letter-spacing: 0.12em;
      text-transform: uppercase; text-decoration: none;
      transition: background 0.2s, transform 0.15s;
      display: inline-block;
    }
    .btn-primary:hover { background: var(--blue-light); color: var(--black); transform: translateY(-2px); }
    .btn-secondary {
      border: 1px solid rgba(66,165,245,0.4); color: var(--blue-pale);
      padding: 0.85rem 2.2rem;
      font-size: 0.82rem; font-weight: 500; letter-spacing: 0.12em;
      text-transform: uppercase; text-decoration: none;
      transition: border-color 0.2s, color 0.2s;
      display: inline-block;
    }
    .btn-secondary:hover { border-color: var(--blue-light); color: var(--white); }
    .hero-stats {
      position: absolute; bottom: 8vh; right: 5vw; z-index: 2;
      display: flex; gap: 3rem;
    }
    .hero-stat { text-align: right; }
    .hero-stat .num {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 2.8rem; font-weight: 900; line-height: 1;
      color: var(--blue-light);
    }
    .hero-stat .label {
      font-size: 0.7rem; font-weight: 500; letter-spacing: 0.15em;
      text-transform: uppercase; color: var(--grey);
    }

    /* ── SECTIONS GENERAL ── */
    section { padding: 6rem 5vw; }
    .section-label {
      font-size: 0.68rem; font-weight: 600; letter-spacing: 0.25em;
      text-transform: uppercase; color: var(--blue-light);
      margin-bottom: 0.6rem;
    }
    .section-title {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: clamp(2rem, 5vw, 3.4rem);
      font-weight: 900; text-transform: uppercase;
      line-height: 1; margin-bottom: 1rem;
    }
    .section-sub {
      font-size: 0.95rem; color: var(--grey-light); max-width: 520px;
      margin-bottom: 3rem; line-height: 1.7;
    }

    /* ── FACILITIES ── */
    #rajatised { background: var(--dark); }
    .facilities-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1px;
      background: var(--rule);
      border: 1px solid var(--rule);
    }
    .facility-card {
      background: var(--dark-mid);
      padding: 2.2rem 2rem;
      transition: background 0.2s;
      position: relative; overflow: hidden;
    }
    .facility-card::before {
      content: '';
      position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: var(--blue);
      transform: scaleX(0); transform-origin: left;
      transition: transform 0.3s;
    }
    .facility-card:hover { background: var(--panel); }
    .facility-card:hover::before { transform: scaleX(1); }
    .facility-icon {
      font-size: 2rem; margin-bottom: 1rem;
      display: block;
    }
    .facility-card h3 {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.25rem; font-weight: 700; text-transform: uppercase;
      letter-spacing: 0.05em; margin-bottom: 0.5rem;
    }
    .facility-card p { font-size: 0.88rem; color: var(--grey); line-height: 1.6; }
    .facility-badge {
      display: inline-block; margin-top: 1rem;
      font-size: 0.65rem; font-weight: 600; letter-spacing: 0.15em;
      text-transform: uppercase; color: var(--blue-light);
      border: 1px solid rgba(66,165,245,0.3);
      padding: 0.2rem 0.6rem;
    }

    /* ── SCHEDULE ── */
    #tunniplaan { background: var(--black); }
    .schedule-tabs {
      display: flex; gap: 0; margin-bottom: 2rem;
      border-bottom: 1px solid var(--rule);
    }
    .tab-btn {
      font-size: 0.78rem; font-weight: 600; letter-spacing: 0.12em;
      text-transform: uppercase; color: var(--grey);
      padding: 0.75rem 1.5rem;
      background: none; border: none; cursor: pointer;
      border-bottom: 2px solid transparent;
      margin-bottom: -1px; transition: color 0.2s, border-color 0.2s;
    }
    .tab-btn.active { color: var(--blue-light); border-bottom-color: var(--blue-light); }
    .tab-btn:hover { color: var(--white); }
    .schedule-table { width: 100%; border-collapse: collapse; }
    .schedule-table th {
      font-size: 0.68rem; font-weight: 600; letter-spacing: 0.18em;
      text-transform: uppercase; color: var(--grey);
      padding: 0.75rem 1rem; text-align: left;
      border-bottom: 1px solid var(--rule);
    }
    .schedule-table td {
      padding: 1rem; border-bottom: 1px solid rgba(66,165,245,0.07);
      font-size: 0.9rem; vertical-align: middle;
    }
    .schedule-table tr:hover td { background: var(--dark-mid); }
    .time-cell {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.05rem; font-weight: 700; color: var(--blue-light);
      white-space: nowrap;
    }
    .tag {
      display: inline-block; font-size: 0.62rem; font-weight: 600;
      letter-spacing: 0.12em; text-transform: uppercase;
      padding: 0.2rem 0.55rem;
    }
    .tag-avatud { background: rgba(21,101,192,0.25); color: var(--blue-pale); }
    .tag-sport  { background: rgba(66,165,245,0.15); color: var(--blue-light); }
    .tag-trenn  { background: rgba(144,202,249,0.12); color: #90CAF9; }
    .schedule-panel { display: none; }
    .schedule-panel.active { display: block; }

    /* ── SPORT TYPES ── */
    #spordialad { background: var(--dark); }
    .sports-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1px;
      background: var(--rule);
      border: 1px solid var(--rule);
    }
    .sport-item {
      background: var(--dark-mid);
      padding: 1.6rem 1.5rem;
      display: flex; align-items: center; gap: 1rem;
      transition: background 0.2s;
      cursor: default;
    }
    .sport-item:hover { background: var(--panel); }
    .sport-num {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.6rem; font-weight: 900; color: var(--blue-deep);
      line-height: 1; min-width: 2rem;
    }
    .sport-name {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.1rem; font-weight: 700; text-transform: uppercase;
      letter-spacing: 0.05em;
    }
    .sport-sub { font-size: 0.75rem; color: var(--grey); }

    /* ── RENTAL ── */
    #rent { background: var(--black); }
    .rent-grid {
      display: grid; grid-template-columns: 1fr 1fr; gap: 2rem;
    }
    .rent-card {
      border: 1px solid var(--rule); padding: 2.5rem 2rem;
      position: relative; overflow: hidden;
    }
    .rent-card .price {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 3rem; font-weight: 900; color: var(--blue-light);
      line-height: 1; margin-bottom: 0.25rem;
    }
    .rent-card .price sup {
      font-size: 1.2rem; vertical-align: super;
    }
    .rent-card .period {
      font-size: 0.75rem; color: var(--grey); letter-spacing: 0.1em;
      text-transform: uppercase; margin-bottom: 1.2rem;
    }
    .rent-card h3 {
      font-family: 'Barlow Condensed', sans-serif;
      font-size: 1.4rem; font-weight: 700; text-transform: uppercase;
      margin-bottom: 0.5rem;
    }
    .rent-card ul { list-style: none; margin-bottom: 1.5rem; }
    .rent-card ul li {
      font-size: 0.85rem; color: var(--grey-light);
      padding: 0.35rem 0; border-bottom: 1px solid rgba(66,165,245,0.07);
      display: flex; align-items: center; gap: 0.5rem;
    }
    .rent-card ul li::before { content: '—'; color: var(--blue); font-size: 0.7rem; }
    .rent-card.featured {
      border-color: rgba(21,101,192,0.5);
      background: linear-gradient(160deg, rgba(21,101,192,0.08) 0%, transparent 60%);
    }

    /* ── CONTACT ── */
    #kontakt {
      background: var(--dark);
      display: grid; grid-template-columns: 1fr 1fr; gap: 4rem;
      align-items: start;
    }
    .contact-info .item {
      margin-bottom: 2rem;
    }
    .contact-info .item-label {
      font-size: 0.68rem; font-weight: 600; letter-spacing: 0.2em;
      text-transform: uppercase; color: var(--blue);
      margin-bottom: 0.4rem;
    }
    .contact-info .item-val {
      font-size: 1rem; color: var(--white); line-height: 1.5;
    }
    .contact-info a { color: var(--blue-pale); text-decoration: none; }
    .contact-info a:hover { color: var(--blue-light); }
    .contact-form { display: flex; flex-direction: column; gap: 1rem; }
    .contact-form input,
    .contact-form textarea {
      background: var(--dark-mid); border: 1px solid var(--rule);
      color: var(--white); padding: 0.85rem 1rem;
      font-size: 0.9rem; font-family: 'Inter', sans-serif;
      outline: none; transition: border-color 0.2s;
      width: 100%; resize: vertical;
    }
    .contact-form input:focus,
    .contact-form textarea:focus { border-color: var(--blue); }
    .contact-form input::placeholder,
    .contact-form textarea::placeholder { color: var(--grey); }
    .contact-form textarea { min-height: 120px; }
    .contact-form button {
      background: var(--blue); color: #fff; border: none;
      padding: 0.9rem 2rem; cursor: pointer;
      font-size: 0.8rem; font-weight: 600; letter-spacing: 0.12em;
      text-transform: uppercase; font-family: 'Inter', sans-serif;
      align-self: flex-start; transition: background 0.2s;
    }
    .contact-form button:hover { background: var(--blue-light); color: var(--black); }

    /* ── FOOTER ── */
    footer {
      background: #06060A;
      padding: 2.5rem 5vw;
      display: flex; align-items: center; justify-content: space-between;
      border-top: 1px solid var(--rule);
      flex-wrap: wrap; gap: 1rem;
    }
    .footer-logo {
      font-family: 'Barlow Condensed', sans-serif;
      font-weight: 900; font-size: 1rem; letter-spacing: 0.08em;
      text-transform: uppercase; color: var(--grey);
    }
    .footer-logo span { color: var(--blue); }
    footer p { font-size: 0.75rem; color: var(--grey); }
    .footer-links { display: flex; gap: 1.5rem; }
    .footer-links a {
      font-size: 0.72rem; color: var(--grey); text-decoration: none;
      letter-spacing: 0.1em; text-transform: uppercase;
      transition: color 0.2s;
    }
    .footer-links a:hover { color: var(--blue-light); }

    /* ── RESPONSIVE ── */
    @media (max-width: 768px) {
      .nav-links, .nav-cta { display: none; }
      .nav-mobile-toggle { display: flex; }
      .hero-stats { display: none; }
      .hero-title { font-size: 3.5rem; }
      .rent-grid { grid-template-columns: 1fr; }
      #kontakt { grid-template-columns: 1fr; gap: 2rem; }
      .schedule-tabs { overflow-x: auto; }
      section { padding: 4rem 5vw; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { transition: none !important; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#hero" class="nav-logo">Paide <span>Spordihall</span></a>
  <ul class="nav-links">
    <li><a href="#rajatised">Rajatised</a></li>
    <li><a href="#tunniplaan">Tunniplaan</a></li>
    <li><a href="#spordialad">Spordialad</a></li>
    <li><a href="#rent">Rentimine</a></li>
    <li><a href="#kontakt">Kontakt</a></li>
  </ul>
  <a href="#kontakt" class="nav-cta">Broneeri</a>
  <button class="nav-mobile-toggle" aria-label="Menüü">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-stripe"></div>
  <div class="hero-stripe-inner"></div>
  <div class="hero-grid-lines"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">Paide Masinatehase Spordihall</div>
    <h1 class="hero-title">
      <span class="line-blue">Sport.</span><br>
      <span>Tervis.</span><br>
      <span class="line-outline">Kogukond.</span>
    </h1>
    <p class="hero-sub">
      Kaasaegne spordikeskus Paide südames — avar saal, professionaalne varustus ja ajakava kõigile.
    </p>
    <div class="hero-actions">
      <a href="#tunniplaan" class="btn-primary">Vaata tunniplaan</a>
      <a href="#rent" class="btn-secondary">Ruumide rentimine</a>
    </div>
  </div>
  <div class="hero-stats">
    <div class="hero-stat">
      <div class="num">1200<span style="font-size:1.8rem">m²</span></div>
      <div class="label">Spordiala pind</div>
    </div>
    <div class="hero-stat">
      <div class="num">6+</div>
      <div class="label">Spordialad</div>
    </div>
    <div class="hero-stat">
      <div class="num">7/7</div>
      <div class="label">Avatud igal nädalal</div>
    </div>
  </div>
</section>

<!-- FACILITIES -->
<section id="rajatised">
  <div class="section-label">Rajatised</div>
  <h2 class="section-title">Mida pakume</h2>
  <p class="section-sub">Kõik spordivajadusteks ühes kohas — alates riietusruumidest kuni professionaalse spordisaalini.</p>
  <div class="facilities-grid">
    <div class="facility-card">
      <span class="facility-icon">🏀</span>
      <h3>Suur spordisaal</h3>
      <p>Mitmeotstarbeline saal korvpalli, võrkpalli, sulgpalli ja teiste spordialade jaoks. Kõrgus 8 m.</p>
      <span class="facility-badge">800 m²</span>
    </div>
    <div class="facility-card">
      <span class="facility-icon">🏋️</span>
      <h3>Jõusaal</h3>
      <p>Täielik varustus jõutreeninguks — kangi alused, masinad, kardio seadmed ja venitusala.</p>
      <span class="facility-badge">Kuni 30 inimest</span>
    </div>
    <div class="facility-card">
      <span class="facility-icon">🤸</span>
      <h3>Aeroobikaruum</h3>
      <p>Peegliga kaetud saal rühmatreeninguteks, võimlemiseks, joogaks ja tantsutundideks.</p>
      <span class="facility-badge">Peegelruum</span>
    </div>
    <div class="facility-card">
      <span class="facility-icon">🚿</span>
      <h3>Riietusruumid & dušid</h3>
      <p>Eraldi riietusruumid meestele ja naistele, turvalised kapid ning kaasaegsed dušikabiinid.</p>
      <span class="facility-badge">Turvaline</span>
    </div>
    <div class="facility-card">
      <span class="facility-icon">☕</span>
      <h3>Kohvik & puhkeala</h3>
      <p>Väike kohvik tervislike snäkkide ja jookidega. Sobilik perekondadele ja meeskondadele.</p>
      <span class="facility-badge">Avatud treeningutel</span>
    </div>
    <div class="facility-card">
      <span class="facility-icon">♿</span>
      <h3>Ligipääsetavus</h3>
      <p>Saal on täielikult ligipääsetav ratastoolikasutajatele ning liikumispuudega inimestele.</p>
      <span class="facility-badge">Universaaldisain</span>
    </div>
  </div>
</section>

<!-- SCHEDULE -->
<section id="tunniplaan">
  <div class="section-label">Lahtiolekuajad</div>
  <h2 class="section-title">Tunniplaan</h2>
  <p class="section-sub">Regulaarne tunniplaan igaks nädalaks. Grupitreeningutele registreerimine on soovitatav.</p>

  <div class="schedule-tabs">
    <button class="tab-btn active" onclick="showTab('esmaspaev', this)">Esmaspäev</button>
    <button class="tab-btn" onclick="showTab('teisipäev', this)">Teisipäev</button>
    <button class="tab-btn" onclick="showTab('kolmapaev', this)">Kolmapäev</button>
    <button class="tab-btn" onclick="showTab('neljapaev', this)">Neljapäev</button>
    <button class="tab-btn" onclick="showTab('reede', this)">Reede</button>
    <button class="tab-btn" onclick="showTab('nadalavahetus', this)">Nädalavahetus</button>
  </div>

  <div id="esmaspaev" class="schedule-panel active">
    <table class="schedule-table">
      <thead><tr><th>Aeg</th><th>Tegevus</th><th>Koht</th><th>Tüüp</th></tr></thead>
      <tbody>
        <tr><td class="time-cell">07:00–09:00</td><td>Vabatreening</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
        <tr><td class="time-cell">09:30–10:30</td><td>Hommikuvõimlemine (50+)</td><td>Aeroobikaruum</td><td><span class="tag tag-trenn">Grupp</span></td></tr>
        <tr><td class="time-cell">12:00–13:00</td><td>Lõunajooks & jõusaal</td><td>Jõusaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
        <tr><td class="time-cell">16:30–18:00</td><td>Korvpall (noored)</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
        <tr><td class="time-cell">18:15–19:15</td><td>Jooga</td><td>Aeroobikaruum</td><td><span class="tag tag-trenn">Grupp</span></td></tr>
        <tr><td class="time-cell">19:30–21:00</td><td>Täiskasvanute korvpall</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
      </tbody>
    </table>
  </div>
  <div id="teisipäev" class="schedule-panel">
    <table class="schedule-table">
      <thead><tr><th>Aeg</th><th>Tegevus</th><th>Koht</th><th>Tüüp</th></tr></thead>
      <tbody>
        <tr><td class="time-cell">07:00–09:00</td><td>Vabatreening</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
        <tr><td class="time-cell">10:00–11:00</td><td>Kehaline kasvatus (koolid)</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
        <tr><td class="time-cell">17:00–18:00</td><td>Zumba</td><td>Aeroobikaruum</td><td><span class="tag tag-trenn">Grupp</span></td></tr>
        <tr><td class="time-cell">18:00–20:00</td><td>Võrkpall</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
        <tr><td class="time-cell">20:00–21:30</td><td>Sulgpall (vabad väljakud)</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
      </tbody>
    </table>
  </div>
  <div id="kolmapaev" class="schedule-panel">
    <table class="schedule-table">
      <thead><tr><th>Aeg</th><th>Tegevus</th><th>Koht</th><th>Tüüp</th></tr></thead>
      <tbody>
        <tr><td class="time-cell">07:00–09:00</td><td>Vabatreening</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
        <tr><td class="time-cell">09:30–10:30</td><td>Pilatese algajatele</td><td>Aeroobikaruum</td><td><span class="tag tag-trenn">Grupp</span></td></tr>
        <tr><td class="time-cell">16:00–18:00</td><td>Laste jalgpall (sisehallis)</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
        <tr><td class="time-cell">18:30–20:00</td><td>Täiskasvanute jalgpall</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
        <tr><td class="time-cell">20:00–21:30</td><td>Jõusaal vabatreening</td><td>Jõusaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
      </tbody>
    </table>
  </div>
  <div id="neljapaev" class="schedule-panel">
    <table class="schedule-table">
      <thead><tr><th>Aeg</th><th>Tegevus</th><th>Koht</th><th>Tüüp</th></tr></thead>
      <tbody>
        <tr><td class="time-cell">07:00–09:00</td><td>Vabatreening</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
        <tr><td class="time-cell">10:00–11:30</td><td>Kehaline (koolid)</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
        <tr><td class="time-cell">17:30–18:30</td><td>Body pump</td><td>Aeroobikaruum</td><td><span class="tag tag-trenn">Grupp</span></td></tr>
        <tr><td class="time-cell">19:00–21:00</td><td>Korvpall (täiskasvanud)</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
      </tbody>
    </table>
  </div>
  <div id="reede" class="schedule-panel">
    <table class="schedule-table">
      <thead><tr><th>Aeg</th><th>Tegevus</th><th>Koht</th><th>Tüüp</th></tr></thead>
      <tbody>
        <tr><td class="time-cell">07:00–09:00</td><td>Vabatreening</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
        <tr><td class="time-cell">16:00–17:30</td><td>Laste sulgpall</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
        <tr><td class="time-cell">18:00–19:00</td><td>Jooga & lõõgastus</td><td>Aeroobikaruum</td><td><span class="tag tag-trenn">Grupp</span></td></tr>
        <tr><td class="time-cell">19:30–21:30</td><td>Vabatreening (suur saal)</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
      </tbody>
    </table>
  </div>
  <div id="nadalavahetus" class="schedule-panel">
    <table class="schedule-table">
      <thead><tr><th>Aeg</th><th>Tegevus</th><th>Koht</th><th>Tüüp</th></tr></thead>
      <tbody>
        <tr><td class="time-cell">09:00–12:00</td><td>Lahtine spordisaal (laup.)</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
        <tr><td class="time-cell">10:00–11:00</td><td>Lastejooga (laup.)</td><td>Aeroobikaruum</td><td><span class="tag tag-trenn">Grupp</span></td></tr>
        <tr><td class="time-cell">13:00–15:00</td><td>Korvpall, vabad mängud (laup.)</td><td>Spordisaal</td><td><span class="tag tag-sport">Sport</span></td></tr>
        <tr><td class="time-cell">10:00–14:00</td><td>Pühapäev — vabatreening</td><td>Spordisaal</td><td><span class="tag tag-avatud">Avatud</span></td></tr>
      </tbody>
    </table>
  </div>
</section>

<!-- SPORT TYPES -->
<section id="spordialad">
  <div class="section-label">Spordialad</div>
  <h2 class="section-title">Mida saab harrastada</h2>
  <p class="section-sub">Meie saal toetab laia valikut spordialasid ja rühmatreeninguid kõigile vanuserühmadele.</p>
  <div class="sports-list">
    <div class="sport-item"><span class="sport-num">01</span><div><div class="sport-name">Korvpall</div><div class="sport-sub">Noored & täiskasvanud</div></div></div>
    <div class="sport-item"><span class="sport-num">02</span><div><div class="sport-name">Võrkpall</div><div class="sport-sub">Harrastus & võistlused</div></div></div>
    <div class="sport-item"><span class="sport-num">03</span><div><div class="sport-name">Sulgpall</div><div class="sport-sub">4 väljakut</div></div></div>
    <div class="sport-item"><span class="sport-num">04</span><div><div class="sport-name">Jalgpall</div><div class="sport-sub">Sisejalgpall (5×5)</div></div></div>
    <div class="sport-item"><span class="sport-num">05</span><div><div class="sport-name">Jooga & pilates</div><div class="sport-sub">Regulaarsed rühmatunnid</div></div></div>
    <div class="sport-item"><span class="sport-num">06</span><div><div class="sport-name">Jõutreening</div><div class="sport-sub">Täisvarustusega jõusaal</div></div></div>
    <div class="sport-item"><span class="sport-num">07</span><div><div class="sport-name">Tantsimine & zumba</div><div class="sport-sub">Kõigile tasemetele</div></div></div>
    <div class="sport-item"><span class="sport-num">08</span><div><div class="sport-name">Koolide kehaline</div><div class="sport-sub">Regulaarsed koolibroneeringud</div></div></div>
  </div>
</section>

<!-- RENTAL -->
<section id="rent">
  <div class="section-label">Rentimine</div>
  <h2 class="section-title">Ruumide rentimine</h2>
  <p class="section-sub">Broneeri saal oma treeninggrupi, ettevõtte ürituse või turniiri jaoks.</p>
  <div class="rent-grid">
    <div class="rent-card featured">
      <div class="price"><sup>€</sup>25</div>
      <div class="period">tund · suur spordisaal</div>
      <h3>Spordisaal</h3>
      <ul>
        <li>Kuni 60 osalejat</li>
        <li>Korvpallikorvidega</li>
        <li>Võrkpalli võrk kaasas</li>
        <li>Riietusruumid kaasas</li>
        <li>Parkimine tasuta</li>
      </ul>
      <a href="#kontakt" class="btn-primary">Broneeri koht</a>
    </div>
    <div class="rent-card">
      <div class="price"><sup>€</sup>15</div>
      <div class="period">tund · aeroobikaruum</div>
      <h3>Aeroobikaruum</h3>
      <ul>
        <li>Kuni 25 osalejat</li>
        <li>Peegelruum olemas</li>
        <li>Helikõlarid kaasas</li>
        <li>Sobib tantsule, joogale</li>
        <li>Mattid ja varustus kohal</li>
      </ul>
      <a href="#kontakt" class="btn-secondary">Broneeri koht</a>
    </div>
    <div class="rent-card">
      <div class="price"><sup>€</sup>10</div>
      <div class="period">tund · isiku · jõusaal</div>
      <h3>Jõusaal (isiklik treener)</h3>
      <ul>
        <li>Personaaltreening</li>
        <li>Kõik masinad kaasas</li>
        <li>Saadaval hommikutel</li>
        <li>Personaaltreeneriga +15€/h</li>
      </ul>
      <a href="#kontakt" class="btn-secondary">Küsi lisa</a>
    </div>
    <div class="rent-card">
      <div class="price"><sup>€</sup>200</div>
      <div class="period">päev · turniir / üritus</div>
      <h3>Kogu hall (üritused)</h3>
      <ul>
        <li>Kogu kompleksi kasutus</li>
        <li>Sobib turniiriks, ürituseks</li>
        <li>Kuni 150 külalist</li>
        <li>Hind sisaldab lisatuge</li>
        <li>Küsige pakkumist</li>
      </ul>
      <a href="#kontakt" class="btn-primary">Küsi pakkumist</a>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="kontakt">
  <div>
    <div class="section-label">Võtke ühendust</div>
    <h2 class="section-title">Kontakt</h2>
    <div class="contact-info" style="margin-top:2rem">
      <div class="item">
        <div class="item-label">Aadress</div>
        <div class="item-val">Paide Masinatehase Spordihall<br>Paide, Järvamaa, Eesti</div>
      </div>
      <div class="item">
        <div class="item-label">Telefon</div>
        <div class="item-val"><a href="tel:+3725551234">+372 555 1234</a></div>
      </div>
      <div class="item">
        <div class="item-label">E-post</div>
        <div class="item-val"><a href="mailto:info@paidespordihall.ee">info@paidespordihall.ee</a></div>
      </div>
      <div class="item">
        <div class="item-label">Lahtiolekuajad</div>
        <div class="item-val">
          E–R: 07:00–22:00<br>
          L: 09:00–18:00<br>
          P: 10:00–16:00
        </div>
      </div>
    </div>
  </div>
  <div>
    <p class="section-sub">Saatke meile sõnum broneeringu, küsimuse või koostöö kohta.</p>
    <form class="contact-form" onsubmit="handleSubmit(event)">
      <input type="text" placeholder="Teie nimi" required />
      <input type="email" placeholder="E-posti aadress" required />
      <input type="text" placeholder="Teema (nt Rentimine, Tunniplaan...)" />
      <textarea placeholder="Teie sõnum..."></textarea>
      <button type="submit">Saada sõnum →</button>
    </form>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">Paide <span>Spordihall</span></div>
  <p>© 2025 Paide Masinatehase Spordihall. Kõik õigused kaitstud.</p>
  <div class="footer-links">
    <a href="#rajatised">Rajatised</a>
    <a href="#tunniplaan">Tunniplaan</a>
    <a href="#kontakt">Kontakt</a>
  </div>
</footer>

<script>
  function showTab(id, btn) {
    document.querySelectorAll('.schedule-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    btn.classList.add('active');
  }

  function handleSubmit(e) {
    e.preventDefault();
    const btn = e.target.querySelector('button');
    btn.textContent = 'Saadetud ✓';
    btn.style.background = '#1565C0';
    setTimeout(() => { btn.textContent = 'Saada sõnum →'; e.target.reset(); }, 3000);
  }

  // Smooth nav highlight on scroll
  const sections = document.querySelectorAll('section[id]');
  const navLinks = document.querySelectorAll('.nav-links a');
  window.addEventListener('scroll', () => {
    let cur = '';
    sections.forEach(s => { if (window.scrollY >= s.offsetTop - 100) cur = s.id; });
    navLinks.forEach(a => {
      a.style.color = a.getAttribute('href') === '#' + cur ? 'var(--blue-light)' : '';
    });
  });
</script>
</body>
</html>
