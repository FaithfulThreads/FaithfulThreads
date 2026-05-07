<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Faithful Thread — Faith-Inspired Apparel</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --cream: #FAF8F4;
    --warm-white: #F5F2EC;
    --ink: #1A1714;
    --ink-soft: #3D3830;
    --muted: #8A8278;
    --gold: #B8944A;
    --gold-light: #E8D9B8;
    --border: #E2DDD4;
    --serif: 'Cormorant Garamond', Georgia, serif;
    --sans: 'Jost', sans-serif;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--cream);
    color: var(--ink);
    font-family: var(--sans);
    font-weight: 300;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    background: var(--cream);
    border-bottom: 0.5px solid var(--border);
    padding: 0 2rem;
    height: 64px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .nav-logo {
    font-family: var(--serif);
    font-size: 20px;
    font-weight: 500;
    letter-spacing: 0.02em;
    color: var(--ink);
    text-decoration: none;
  }

  .nav-logo span { color: var(--gold); }

  .nav-links {
    display: flex;
    gap: 2rem;
    list-style: none;
  }

  .nav-links a {
    font-size: 13px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--ink-soft);
    text-decoration: none;
    transition: color 0.2s;
  }

  .nav-links a:hover { color: var(--gold); }

  .nav-cta {
    font-size: 12px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--ink);
    border: 0.5px solid var(--ink);
    padding: 8px 20px;
    text-decoration: none;
    transition: all 0.2s;
  }

  .nav-cta:hover {
    background: var(--ink);
    color: var(--cream);
  }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding: 120px 2rem 80px;
    max-width: 1100px;
    margin: 0 auto;
    gap: 4rem;
  }

  .hero-text { flex: 1; }

  .hero-eyebrow {
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .hero-eyebrow::before {
    content: '';
    display: block;
    width: 32px;
    height: 0.5px;
    background: var(--gold);
  }

  .hero h1 {
    font-family: var(--serif);
    font-size: clamp(48px, 6vw, 80px);
    font-weight: 300;
    line-height: 1.1;
    color: var(--ink);
    margin-bottom: 1.5rem;
  }

  .hero h1 em {
    font-style: italic;
    color: var(--gold);
  }

  .hero-sub {
    font-size: 15px;
    color: var(--muted);
    max-width: 420px;
    margin-bottom: 2.5rem;
    line-height: 1.8;
  }

  .hero-actions { display: flex; gap: 1rem; align-items: center; flex-wrap: wrap; }

  .btn-primary {
    font-family: var(--sans);
    font-size: 12px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    background: var(--ink);
    color: var(--cream);
    padding: 14px 32px;
    text-decoration: none;
    transition: background 0.2s;
    display: inline-block;
  }

  .btn-primary:hover { background: var(--ink-soft); }

  .btn-secondary {
    font-size: 12px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted);
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: color 0.2s;
  }

  .btn-secondary:hover { color: var(--ink); }

  .btn-secondary::after { content: '→'; }

  .hero-visual {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .hero-badge {
    width: 320px;
    height: 320px;
    border: 0.5px solid var(--border);
    border-radius: 50%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 2rem;
    position: relative;
    animation: float 6s ease-in-out infinite;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-12px); }
  }

  .hero-badge::before {
    content: '';
    position: absolute;
    inset: 12px;
    border: 0.5px solid var(--gold-light);
    border-radius: 50%;
  }

  .hero-badge-cross {
    font-size: 28px;
    color: var(--gold);
    margin-bottom: 12px;
    line-height: 1;
  }

  .hero-badge-name {
    font-family: var(--serif);
    font-size: 22px;
    font-weight: 500;
    color: var(--ink);
    line-height: 1.2;
    margin-bottom: 8px;
  }

  .hero-badge-tag {
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--muted);
  }

  .hero-scroll {
    position: absolute;
    bottom: 2rem;
    left: 50%;
    transform: translateX(-50%);
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--muted);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    text-decoration: none;
  }

  .hero-scroll::after {
    content: '';
    width: 0.5px;
    height: 40px;
    background: var(--border);
    animation: scrollline 2s ease-in-out infinite;
  }

  @keyframes scrollline {
    0%, 100% { opacity: 0.3; }
    50% { opacity: 1; }
  }

  /* MARQUEE */
  .marquee-wrap {
    border-top: 0.5px solid var(--border);
    border-bottom: 0.5px solid var(--border);
    overflow: hidden;
    padding: 14px 0;
    background: var(--warm-white);
  }

  .marquee-track {
    display: flex;
    gap: 3rem;
    animation: marquee 20s linear infinite;
    white-space: nowrap;
  }

  .marquee-item {
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--muted);
    display: flex;
    align-items: center;
    gap: 1.5rem;
    flex-shrink: 0;
  }

  .marquee-item::after {
    content: '✦';
    color: var(--gold);
    font-size: 8px;
  }

  @keyframes marquee {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }

  /* SECTION BASE */
  section { padding: 6rem 2rem; }
  .section-inner { max-width: 1100px; margin: 0 auto; }

  .section-eyebrow {
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1rem;
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .section-eyebrow::before {
    content: '';
    display: block;
    width: 24px;
    height: 0.5px;
    background: var(--gold);
  }

  .section-title {
    font-family: var(--serif);
    font-size: clamp(32px, 4vw, 52px);
    font-weight: 300;
    line-height: 1.15;
    color: var(--ink);
    margin-bottom: 1rem;
  }

  .section-title em { font-style: italic; color: var(--gold); }

  .section-sub {
    font-size: 14px;
    color: var(--muted);
    max-width: 500px;
    line-height: 1.8;
    margin-bottom: 3rem;
  }

  /* COLLECTIONS */
  .collections { background: var(--cream); }

  .collections-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }

  .collection-card {
    border: 0.5px solid var(--border);
    padding: 2rem;
    position: relative;
    transition: border-color 0.3s;
    cursor: pointer;
    text-decoration: none;
    color: inherit;
    display: block;
  }

  .collection-card:hover { border-color: var(--gold); }

  .collection-card:hover .card-arrow { transform: translateX(4px); }

  .card-icon {
    font-size: 28px;
    margin-bottom: 1.5rem;
    display: block;
  }

  .card-niche {
    font-size: 10px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 0.5rem;
  }

  .card-title {
    font-family: var(--serif);
    font-size: 22px;
    font-weight: 500;
    color: var(--ink);
    margin-bottom: 0.75rem;
    line-height: 1.2;
  }

  .card-desc {
    font-size: 13px;
    color: var(--muted);
    line-height: 1.7;
    margin-bottom: 1.5rem;
  }

  .card-arrow {
    font-size: 13px;
    color: var(--ink);
    letter-spacing: 0.05em;
    transition: transform 0.2s;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .card-arrow::after { content: '→'; }

  .card-count {
    position: absolute;
    top: 1.5rem;
    right: 1.5rem;
    font-size: 10px;
    letter-spacing: 0.1em;
    color: var(--muted);
  }

  /* FEATURED DESIGNS */
  .featured { background: var(--warm-white); }

  .designs-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 1rem;
  }

  .design-card {
    background: var(--cream);
    border: 0.5px solid var(--border);
    overflow: hidden;
    transition: border-color 0.3s;
  }

  .design-card:hover { border-color: var(--gold); }

  .design-preview {
    height: 240px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-bottom: 0.5px solid var(--border);
    padding: 2rem;
    background: white;
  }

  .design-text-preview {
    text-align: center;
    font-family: var(--serif);
  }

  .design-text-preview .big { font-size: 36px; font-weight: 600; color: var(--ink); line-height: 1; }
  .design-text-preview .small { font-size: 11px; letter-spacing: 0.15em; color: var(--muted); margin-top: 8px; text-transform: uppercase; }
  .design-text-preview .italic { font-style: italic; font-size: 18px; color: var(--ink); line-height: 1.3; }
  .design-text-preview .ref { font-size: 10px; letter-spacing: 0.2em; color: var(--gold); margin-top: 6px; text-transform: uppercase; }

  .design-info { padding: 1rem 1.25rem; }

  .design-name {
    font-family: var(--serif);
    font-size: 16px;
    font-weight: 500;
    color: var(--ink);
    margin-bottom: 4px;
  }

  .design-niche {
    font-size: 11px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 12px;
  }

  .design-link {
    font-size: 11px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--ink);
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 6px;
    transition: color 0.2s;
  }

  .design-link:hover { color: var(--gold); }
  .design-link::after { content: '→'; }

  /* ABOUT */
  .about { background: var(--cream); }

  .about-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: center;
  }

  .about-visual {
    border: 0.5px solid var(--border);
    padding: 3rem;
    text-align: center;
    position: relative;
  }

  .about-visual::before {
    content: '';
    position: absolute;
    top: 12px; left: 12px; right: 12px; bottom: 12px;
    border: 0.5px solid var(--gold-light);
    pointer-events: none;
  }

  .about-quote {
    font-family: var(--serif);
    font-size: 28px;
    font-style: italic;
    font-weight: 300;
    color: var(--ink);
    line-height: 1.4;
    margin-bottom: 1rem;
  }

  .about-verse {
    font-size: 11px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--gold);
  }

  .about-body p {
    font-size: 14px;
    color: var(--muted);
    line-height: 1.9;
    margin-bottom: 1.5rem;
  }

  .about-values {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    margin-top: 2rem;
  }

  .value-item {
    padding: 1rem;
    border: 0.5px solid var(--border);
  }

  .value-label {
    font-size: 10px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 4px;
  }

  .value-text {
    font-family: var(--serif);
    font-size: 15px;
    color: var(--ink);
  }

  /* BLOG */
  .blog { background: var(--warm-white); }

  .blog-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }

  .post-card {
    background: var(--cream);
    border: 0.5px solid var(--border);
    padding: 1.75rem;
    transition: border-color 0.3s;
    cursor: pointer;
  }

  .post-card:hover { border-color: var(--gold); }

  .post-tag {
    font-size: 10px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 0.75rem;
  }

  .post-title {
    font-family: var(--serif);
    font-size: 20px;
    font-weight: 500;
    color: var(--ink);
    line-height: 1.3;
    margin-bottom: 0.75rem;
  }

  .post-excerpt {
    font-size: 13px;
    color: var(--muted);
    line-height: 1.7;
    margin-bottom: 1.25rem;
  }

  .post-meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 11px;
    color: var(--muted);
    letter-spacing: 0.05em;
    border-top: 0.5px solid var(--border);
    padding-top: 1rem;
  }

  /* NEWSLETTER */
  .newsletter {
    background: var(--ink);
    padding: 5rem 2rem;
    text-align: center;
  }

  .newsletter-inner { max-width: 560px; margin: 0 auto; }

  .newsletter-eyebrow {
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1rem;
  }

  .newsletter h2 {
    font-family: var(--serif);
    font-size: clamp(28px, 4vw, 44px);
    font-weight: 300;
    color: var(--cream);
    margin-bottom: 1rem;
    line-height: 1.2;
  }

  .newsletter h2 em { font-style: italic; color: var(--gold); }

  .newsletter p {
    font-size: 14px;
    color: var(--muted);
    margin-bottom: 2rem;
    line-height: 1.7;
  }

  .newsletter-form {
    display: flex;
    gap: 0;
    max-width: 420px;
    margin: 0 auto;
  }

  .newsletter-form input {
    flex: 1;
    padding: 14px 18px;
    background: transparent;
    border: 0.5px solid #444;
    color: var(--cream);
    font-family: var(--sans);
    font-size: 13px;
    outline: none;
    transition: border-color 0.2s;
  }

  .newsletter-form input::placeholder { color: #666; }
  .newsletter-form input:focus { border-color: var(--gold); }

  .newsletter-form button {
    padding: 14px 24px;
    background: var(--gold);
    color: var(--ink);
    border: none;
    font-family: var(--sans);
    font-size: 11px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    cursor: pointer;
    transition: background 0.2s;
    white-space: nowrap;
  }

  .newsletter-form button:hover { background: #caa855; }

  /* FOOTER */
  footer {
    background: var(--cream);
    border-top: 0.5px solid var(--border);
    padding: 3rem 2rem;
  }

  .footer-inner {
    max-width: 1100px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 1.5rem;
  }

  .footer-logo {
    font-family: var(--serif);
    font-size: 18px;
    font-weight: 500;
    color: var(--ink);
  }

  .footer-logo span { color: var(--gold); }

  .footer-links {
    display: flex;
    gap: 2rem;
    list-style: none;
    flex-wrap: wrap;
  }

  .footer-links a {
    font-size: 12px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--muted);
    text-decoration: none;
    transition: color 0.2s;
  }

  .footer-links a:hover { color: var(--gold); }

  .footer-copy {
    font-size: 11px;
    color: var(--muted);
    letter-spacing: 0.05em;
  }

  /* ANIMATIONS */
  .fade-up {
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .fade-up.visible {
    opacity: 1;
    transform: translateY(0);
  }

  @media (max-width: 768px) {
    .hero { flex-direction: column; padding-top: 100px; }
    .hero-visual { display: none; }
    .collections-grid { grid-template-columns: 1fr; }
    .about-inner { grid-template-columns: 1fr; gap: 3rem; }
    .blog-grid { grid-template-columns: 1fr; }
    .nav-links { display: none; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">The Faithful <span>Thread</span></a>
  <ul class="nav-links">
    <li><a href="#collections">Collections</a></li>
    <li><a href="#about">Our Story</a></li>
    <li><a href="#blog">Devotional</a></li>
  </ul>
  <a href="https://www.redbubble.com" target="_blank" class="nav-cta">Shop Now</a>
</nav>

<!-- HERO -->
<section style="padding: 0; position: relative;">
  <div class="hero">
    <div class="hero-text fade-up">
      <div class="hero-eyebrow">Faith-inspired apparel</div>
      <h1>Wear what you<br><em>believe.</em></h1>
      <p class="hero-sub">Minimalist designs for Christians who want to carry their faith into every room, every shift, every season of life.</p>
      <div class="hero-actions">
        <a href="https://www.redbubble.com" target="_blank" class="btn-primary">Browse the shop</a>
        <a href="#collections" class="btn-secondary">See collections</a>
      </div>
    </div>
    <div class="hero-visual fade-up" style="transition-delay: 0.2s;">
      <div class="hero-badge">
        <div class="hero-badge-cross">✝</div>
        <div class="hero-badge-name">The Faithful<br>Thread</div>
        <div class="hero-badge-tag">Est. in faith</div>
      </div>
    </div>
  </div>
  <a href="#collections" class="hero-scroll">Scroll</a>
</section>

<!-- MARQUEE -->
<div class="marquee-wrap">
  <div class="marquee-track">
    <span class="marquee-item">Faith over fear</span>
    <span class="marquee-item">Christian gamer</span>
    <span class="marquee-item">Called to teach</span>
    <span class="marquee-item">Eternally redeemed</span>
    <span class="marquee-item">Built on the rock</span>
    <span class="marquee-item">Greater is he</span>
    <span class="marquee-item">Objection overruled</span>
    <span class="marquee-item">Faith over fear</span>
    <span class="marquee-item">Christian gamer</span>
    <span class="marquee-item">Called to teach</span>
    <span class="marquee-item">Eternally redeemed</span>
    <span class="marquee-item">Built on the rock</span>
    <span class="marquee-item">Greater is he</span>
    <span class="marquee-item">Objection overruled</span>
  </div>
</div>

<!-- COLLECTIONS -->
<section class="collections" id="collections">
  <div class="section-inner">
    <div class="section-eyebrow">Collections</div>
    <h2 class="section-title">Designed for your <em>calling.</em></h2>
    <p class="section-sub">Every design lives at the intersection of faith and life — wherever you spend your days.</p>

    <div class="collections-grid">
      <a href="https://www.redbubble.com" target="_blank" class="collection-card fade-up">
        <span class="card-count">3 designs</span>
        <span class="card-icon">✝</span>
        <div class="card-niche">Faith</div>
        <div class="card-title">Scripture & Grace</div>
        <div class="card-desc">Bold and minimalist designs rooted in the Word. Made for everyday wear and quiet declarations of faith.</div>
        <div class="card-arrow">Shop collection</div>
      </a>

      <a href="https://www.redbubble.com" target="_blank" class="collection-card fade-up" style="transition-delay:0.1s">
        <span class="card-count">2 designs</span>
        <span class="card-icon">⚕</span>
        <div class="card-niche">Profession</div>
        <div class="card-title">Called & Chosen</div>
        <div class="card-desc">For the nurse, architect, lawyer, and teacher who shows up every day with faith as their foundation.</div>
        <div class="card-arrow">Shop collection</div>
      </a>

      <a href="https://www.redbubble.com" target="_blank" class="collection-card fade-up" style="transition-delay:0.2s">
        <span class="card-count">2 designs</span>
        <span class="card-icon">⚡</span>
        <div class="card-niche">Faith + Gaming</div>
        <div class="card-title">Gamer & Believer</div>
        <div class="card-desc">For the Christian who games — bold designs that bridge the gap between the controller and the cross.</div>
        <div class="card-arrow">Shop collection</div>
      </a>
    </div>
  </div>
</section>

<!-- FEATURED DESIGNS -->
<section class="featured" id="designs">
  <div class="section-inner">
    <div class="section-eyebrow">Featured designs</div>
    <h2 class="section-title">Our most <em>loved</em> pieces.</h2>
    <p class="section-sub">Each design is a conversation starter, a reminder, and a quiet act of faith.</p>

    <div class="designs-grid">
      <div class="design-card fade-up">
        <div class="design-preview">
          <div class="design-text-preview">
            <div class="big">RESPAWN.</div>
            <div class="big">REPENT.</div>
            <div class="big">REPEAT.</div>
          </div>
        </div>
        <div class="design-info">
          <div class="design-name">Respawn. Repent. Repeat.</div>
          <div class="design-niche">Christian Gaming</div>
          <a href="https://www.redbubble.com" target="_blank" class="design-link">Shop this design</a>
        </div>
      </div>

      <div class="design-card fade-up" style="transition-delay:0.1s">
        <div class="design-preview">
          <div class="design-text-preview">
            <div class="italic">Called to teach.<br>Chosen to serve.</div>
            <div class="ref">Colossians 3:23</div>
          </div>
        </div>
        <div class="design-info">
          <div class="design-name">Called to Teach</div>
          <div class="design-niche">Christian Educator</div>
          <a href="https://www.redbubble.com" target="_blank" class="design-link">Shop this design</a>
        </div>
      </div>

      <div class="design-card fade-up" style="transition-delay:0.2s">
        <div class="design-preview">
          <div class="design-text-preview">
            <div style="font-size:48px;font-weight:900;color:#111;font-family:Georgia,serif;letter-spacing:-2px;line-height:1">ER</div>
            <div class="small">Eternally Redeemed</div>
            <div class="ref" style="margin-top:4px">No co-pay required</div>
          </div>
        </div>
        <div class="design-info">
          <div class="design-name">ER: Eternally Redeemed</div>
          <div class="design-niche">Christian Medical</div>
          <a href="https://www.redbubble.com" target="_blank" class="design-link">Shop this design</a>
        </div>
      </div>

      <div class="design-card fade-up" style="transition-delay:0.3s">
        <div class="design-preview">
          <div class="design-text-preview">
            <div style="font-size:13px;letter-spacing:4px;color:#888;text-transform:uppercase;margin-bottom:6px">Objection</div>
            <div class="big" style="font-size:42px">OVER<br>RULED</div>
            <div class="ref">Romans 8:1</div>
          </div>
        </div>
        <div class="design-info">
          <div class="design-name">Objection Overruled</div>
          <div class="design-niche">Christian Legal</div>
          <a href="https://www.redbubble.com" target="_blank" class="design-link">Shop this design</a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="about" id="about">
  <div class="section-inner">
    <div class="about-inner">
      <div class="about-visual fade-up">
        <div class="about-quote">"Whatever you do, work at it with all your heart."</div>
        <div class="about-verse">Colossians 3:23</div>
      </div>
      <div class="about-body fade-up" style="transition-delay:0.15s">
        <div class="section-eyebrow">Our story</div>
        <h2 class="section-title" style="margin-bottom:1.5rem">Faith woven into <em>everything.</em></h2>
        <p>The Faithful Thread started with a simple belief: the things we wear say something about who we are. We wanted to create designs for Christians who don't leave their faith at the church door — who carry it into the classroom, the hospital, the studio, the game room.</p>
        <p>Every design is rooted in scripture, crafted with care, and made to spark conversations worth having. We're not just making shirts — we're making statements of identity for believers who wear their faith boldly.</p>
        <div class="about-values">
          <div class="value-item">
            <div class="value-label">Our foundation</div>
            <div class="value-text">Scripture-rooted</div>
          </div>
          <div class="value-item">
            <div class="value-label">Our mission</div>
            <div class="value-text">Faith in daily life</div>
          </div>
          <div class="value-item">
            <div class="value-label">Our craft</div>
            <div class="value-text">Minimal & intentional</div>
          </div>
          <div class="value-item">
            <div class="value-label">Our heart</div>
            <div class="value-text">Community & grace</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- BLOG -->
<section class="blog" id="blog">
  <div class="section-inner">
    <div class="section-eyebrow">Devotional</div>
    <h2 class="section-title">Words for the <em>journey.</em></h2>
    <p class="section-sub">Short reflections for believers living out their faith in the everyday.</p>

    <div class="blog-grid">
      <div class="post-card fade-up">
        <div class="post-tag">Faith & Work</div>
        <div class="post-title">Why your job is a calling, not just a career</div>
        <div class="post-excerpt">Colossians 3:23 doesn't make exceptions. Whatever you do — nurse, teacher, coder, architect — you're working for the Lord.</div>
        <div class="post-meta"><span>5 min read</span><span>Read more →</span></div>
      </div>

      <div class="post-card fade-up" style="transition-delay:0.1s">
        <div class="post-tag">Gaming & Grace</div>
        <div class="post-title">Respawn. Repent. Repeat. — The theology of second chances</div>
        <div class="post-excerpt">Every time we fail, grace gives us a new life. In gaming, that's called a respawn. In faith, it's called mercy.</div>
        <div class="post-meta"><span>4 min read</span><span>Read more →</span></div>
      </div>

      <div class="post-card fade-up" style="transition-delay:0.2s">
        <div class="post-tag">Identity</div>
        <div class="post-title">What you wear tells a story — make it a good one</div>
        <div class="post-excerpt">Our clothing is one of the most visible signals we send to the world. What does yours say about where your hope comes from?</div>
        <div class="post-meta"><span>3 min read</span><span>Read more →</span></div>
      </div>
    </div>
  </div>
</section>

<!-- NEWSLETTER -->
<section class="newsletter">
  <div class="newsletter-inner">
    <div class="newsletter-eyebrow">Stay connected</div>
    <h2>New designs, <em>delivered</em> in faith.</h2>
    <p>Join our community for new design drops, devotional content, and early access to collections.</p>
    <form class="newsletter-form" onsubmit="handleSubmit(event)">
      <input type="email" placeholder="Your email address" required>
      <button type="submit">Subscribe</button>
    </form>
    <p id="form-msg" style="margin-top:1rem;font-size:12px;color:var(--gold);min-height:18px"></p>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-logo">The Faithful <span>Thread</span></div>
    <ul class="footer-links">
      <li><a href="#collections">Collections</a></li>
      <li><a href="#about">Our Story</a></li>
      <li><a href="#blog">Devotional</a></li>
      <li><a href="https://www.redbubble.com" target="_blank">Shop on Redbubble</a></li>
    </ul>
    <div class="footer-copy">© 2026 The Faithful Thread</div>
  </div>
</footer>

<script>
document.querySelectorAll('.fade-up').forEach(el => {
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => { if(e.isIntersecting) { e.target.classList.add('visible'); obs.unobserve(e.target); } });
  }, { threshold: 0.1 });
  obs.observe(el);
});

document.querySelectorAll('a[href^="#"]').forEach(a => {
  a.addEventListener('click', e => {
    e.preventDefault();
    const target = document.querySelector(a.getAttribute('href'));
    if(target) target.scrollIntoView({ behavior: 'smooth' });
  });
});

function handleSubmit(e) {
  e.preventDefault();
  document.getElementById('form-msg').textContent = 'Thank you! You\'re now part of The Faithful Thread community.';
  e.target.reset();
}
</script>
</body>
</html>
