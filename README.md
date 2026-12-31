<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tejaswini J R — AI & Data Science</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --black: #080810;
  --white: #f0ede8;
  --cream: #f7f4ef;
  --gold: #c9a84c;
  --gold-light: #e8c96e;
  --blue: #3b82f6;
  --purple: #7c3aed;
  --green: #10b981;
  --card: rgba(255,255,255,0.04);
  --border: rgba(255,255,255,0.08);
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }

body {
  font-family: 'Outfit', sans-serif;
  background: var(--black);
  color: var(--white);
  overflow-x: hidden;
}

/* ─── NOISE TEXTURE OVERLAY ─── */
body::before {
  content: '';
  position: fixed; inset: 0; z-index: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.03'/%3E%3C/svg%3E");
  pointer-events: none; opacity: 0.4;
}

/* ─── NAV ─── */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 999;
  display: flex; justify-content: space-between; align-items: center;
  padding: 1.4rem 5rem;
  background: rgba(8,8,16,0.7);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
}
.logo {
  font-family: 'Playfair Display', serif;
  font-size: 1.15rem; font-weight: 700;
  letter-spacing: 0.02em;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.nav-links { display: flex; gap: 2.5rem; }
.nav-links a {
  font-size: 0.78rem; font-weight: 500; letter-spacing: 0.08em; text-transform: uppercase;
  color: rgba(240,237,232,0.5); text-decoration: none;
  transition: color 0.25s;
}
.nav-links a:hover { color: var(--gold); }

/* ─── HERO ─── */
.hero {
  position: relative; min-height: 100vh;
  display: flex; flex-direction: column; justify-content: center;
  padding: 0 5rem;
  overflow: hidden;
}
.hero-grid-bg {
  position: absolute; inset: 0;
  background-image:
    linear-gradient(rgba(201,168,76,0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(201,168,76,0.05) 1px, transparent 1px);
  background-size: 60px 60px;
  mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 30%, transparent 100%);
}
.hero-glow {
  position: absolute; width: 800px; height: 800px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(201,168,76,0.08) 0%, transparent 65%);
  top: -200px; right: -200px;
  pointer-events: none;
}
.hero-glow2 {
  position: absolute; width: 500px; height: 500px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(124,58,237,0.06) 0%, transparent 65%);
  bottom: 0; left: 100px;
  pointer-events: none;
}

.hero-content { position: relative; z-index: 1; max-width: 900px; }
.hero-kicker {
  display: flex; align-items: center; gap: 0.75rem;
  margin-bottom: 2rem;
}
.kicker-line { width: 40px; height: 1px; background: var(--gold); }
.kicker-text {
  font-size: 0.72rem; font-weight: 600; letter-spacing: 0.2em; text-transform: uppercase;
  color: var(--gold);
}
.hero-name {
  font-family: 'Playfair Display', serif;
  font-size: clamp(4.5rem, 9vw, 8rem);
  font-weight: 900; line-height: 0.92;
  letter-spacing: -0.02em;
  color: var(--white);
  margin-bottom: 1rem;
}
.hero-name em {
  font-style: italic;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.hero-sub {
  font-size: 1.05rem; font-weight: 300; color: rgba(240,237,232,0.55);
  line-height: 1.7; max-width: 560px;
  margin-bottom: 3rem;
}
.hero-stats {
  display: flex; gap: 3rem; margin-bottom: 3rem; flex-wrap: wrap;
}
.hero-stat-num {
  font-family: 'Playfair Display', serif;
  font-size: 2.2rem; font-weight: 700;
  color: var(--gold); line-height: 1;
  margin-bottom: 0.2rem;
}
.hero-stat-lbl {
  font-size: 0.72rem; font-weight: 400; color: rgba(240,237,232,0.4);
  letter-spacing: 0.05em; text-transform: uppercase;
}
.hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; }

.btn {
  display: inline-flex; align-items: center; gap: 0.5rem;
  padding: 0.85rem 2rem; border-radius: 4px;
  font-family: 'Outfit', sans-serif; font-size: 0.82rem; font-weight: 600;
  letter-spacing: 0.08em; text-transform: uppercase;
  text-decoration: none; border: none; cursor: pointer;
  transition: all 0.25s;
}
.btn-gold {
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: var(--black);
}
.btn-gold:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(201,168,76,0.35); }
.btn-ghost {
  background: transparent; color: var(--white);
  border: 1px solid rgba(240,237,232,0.2);
}
.btn-ghost:hover { border-color: var(--gold); color: var(--gold); }

.hero-contacts {
  position: absolute; right: 5rem; bottom: 4rem; z-index: 1;
  display: flex; flex-direction: column; gap: 0.5rem; align-items: flex-end;
}
.hc-item {
  display: flex; align-items: center; gap: 0.5rem;
  font-size: 0.78rem; color: rgba(240,237,232,0.4);
  text-decoration: none; transition: color 0.2s;
}
.hc-item:hover { color: var(--gold); }
.hc-dot { width: 5px; height: 5px; border-radius: 50%; background: var(--gold); flex-shrink: 0; }

/* ─── SECTION BASE ─── */
section { position: relative; z-index: 1; padding: 7rem 5rem; }
.sec-label {
  display: flex; align-items: center; gap: 0.75rem;
  margin-bottom: 1rem;
}
.sec-label-line { width: 30px; height: 1px; background: var(--gold); }
.sec-label-txt {
  font-size: 0.68rem; font-weight: 600; letter-spacing: 0.2em; text-transform: uppercase;
  color: var(--gold);
}
.sec-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.2rem, 4vw, 3.2rem);
  font-weight: 900; line-height: 1.1; letter-spacing: -0.02em;
  color: var(--white); margin-bottom: 3.5rem;
}
.sec-title em { font-style: italic; color: var(--gold); }

/* ─── ABOUT STRIP ─── */
.about-strip {
  background: linear-gradient(135deg, rgba(201,168,76,0.08), rgba(124,58,237,0.05));
  border-top: 1px solid rgba(201,168,76,0.15);
  border-bottom: 1px solid rgba(201,168,76,0.15);
  padding: 4rem 5rem;
}
.about-inner {
  display: grid; grid-template-columns: 1fr 2fr; gap: 5rem; align-items: center;
}
.about-portrait-wrap {
  position: relative;
}
.about-portrait-box {
  width: 100%; aspect-ratio: 3/4;
  border-radius: 4px; overflow: hidden;
  background: linear-gradient(135deg, #1a1a2e, #16213e);
  border: 1px solid rgba(201,168,76,0.2);
  display: flex; align-items: center; justify-content: center;
  position: relative;
}
.portrait-initial {
  font-family: 'Playfair Display', serif;
  font-size: 6rem; font-weight: 900; font-style: italic;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.portrait-img {
  position: absolute; inset: 0; width: 100%; height: 100%;
  object-fit: cover; object-position: center top;
}
.portrait-corner {
  z-index: 2;
  position: absolute; width: 40px; height: 40px;
  border-color: var(--gold); border-style: solid; border-width: 0;
}
.portrait-corner.tl { top: 12px; left: 12px; border-top-width: 2px; border-left-width: 2px; }
.portrait-corner.br { bottom: 12px; right: 12px; border-bottom-width: 2px; border-right-width: 2px; }

.about-text {}
.about-bio {
  font-size: 1rem; font-weight: 300; line-height: 1.9;
  color: rgba(240,237,232,0.7);
  margin-bottom: 2rem;
}
.about-chips { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 2.5rem; }
.chip {
  padding: 0.4rem 1rem; border-radius: 2px;
  font-size: 0.75rem; font-weight: 500; letter-spacing: 0.05em;
  border: 1px solid rgba(201,168,76,0.25);
  color: rgba(240,237,232,0.6);
  background: rgba(201,168,76,0.05);
}
.edu-row {
  display: flex; flex-direction: column; gap: 0.85rem;
}
.edu-item {
  display: flex; justify-content: space-between; align-items: baseline;
  padding-bottom: 0.85rem;
  border-bottom: 1px solid rgba(255,255,255,0.06);
}
.edu-item:last-child { border-bottom: none; padding-bottom: 0; }
.edu-deg { font-size: 0.88rem; font-weight: 500; }
.edu-sch { font-size: 0.75rem; color: rgba(240,237,232,0.45); margin-top: 0.15rem; }
.edu-score {
  font-family: 'Playfair Display', serif;
  font-size: 1.1rem; color: var(--gold); font-weight: 700; white-space: nowrap;
}

/* ─── SKILLS ─── */
.skills-section { background: rgba(0,0,0,0.3); }
.skills-masonry {
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px;
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 4px; overflow: hidden;
}
.skill-block {
  background: var(--card);
  border: none; padding: 2rem 2rem;
  transition: background 0.3s;
  cursor: default;
}
.skill-block:hover { background: rgba(201,168,76,0.05); }
.skill-block-title {
  font-size: 0.68rem; font-weight: 600; letter-spacing: 0.15em; text-transform: uppercase;
  color: var(--gold); margin-bottom: 1rem;
  display: flex; align-items: center; gap: 0.5rem;
}
.skill-pills { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.pill {
  padding: 0.25rem 0.7rem; border-radius: 2px;
  font-size: 0.73rem; font-weight: 400;
  background: rgba(255,255,255,0.05);
  color: rgba(240,237,232,0.65);
  border: 1px solid rgba(255,255,255,0.07);
  transition: all 0.2s;
}
.skill-block:hover .pill { border-color: rgba(201,168,76,0.2); color: rgba(240,237,232,0.85); }

/* ─── EXPERIENCE ─── */
.exp-section {}
.exp-timeline { display: flex; flex-direction: column; gap: 0; position: relative; }
.exp-timeline::before {
  content: '';
  position: absolute; left: 20px; top: 0; bottom: 0; width: 1px;
  background: linear-gradient(to bottom, var(--gold), rgba(201,168,76,0.1));
}
.exp-item {
  display: grid; grid-template-columns: 60px 1fr; gap: 2rem;
  padding-bottom: 3rem; position: relative;
}
.exp-item:last-child { padding-bottom: 0; }
.exp-dot-wrap { display: flex; justify-content: center; padding-top: 0.2rem; }
.exp-dot {
  width: 12px; height: 12px; border-radius: 50%;
  border: 2px solid var(--gold);
  background: var(--black); flex-shrink: 0;
  position: relative; z-index: 1;
}
.exp-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 4px; padding: 1.75rem 2rem;
  transition: border-color 0.3s, background 0.3s;
}
.exp-card:hover {
  border-color: rgba(201,168,76,0.25);
  background: rgba(201,168,76,0.03);
}
.exp-head { display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 0.4rem; }
.exp-role {
  font-family: 'Playfair Display', serif;
  font-size: 1.05rem; font-weight: 700; font-style: italic;
  color: var(--white);
}
.exp-badge {
  font-size: 0.68rem; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase;
  padding: 0.2rem 0.65rem; border-radius: 2px;
  background: rgba(201,168,76,0.12); color: var(--gold);
  border: 1px solid rgba(201,168,76,0.2);
}
.exp-org { font-size: 0.8rem; color: rgba(240,237,232,0.4); margin-bottom: 1rem; }
.exp-points { display: flex; flex-direction: column; gap: 0.45rem; }
.exp-point {
  font-size: 0.82rem; color: rgba(240,237,232,0.6); line-height: 1.65;
  padding-left: 1.1rem; position: relative;
}
.exp-point::before {
  content: '—';
  position: absolute; left: 0; color: var(--gold); font-size: 0.65rem;
  top: 0.3rem;
}

/* ─── PROJECTS ─── */
.projects-section { background: rgba(0,0,0,0.2); }
.projects-duo {
  display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem;
}
.proj-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 4px; padding: 2.5rem;
  transition: all 0.3s; position: relative; overflow: hidden;
}
.proj-card::before {
  content: '';
  position: absolute; top: 0; left: 0; right: 0; height: 2px;
  background: linear-gradient(90deg, var(--gold), var(--gold-light));
  transform: scaleX(0); transform-origin: left;
  transition: transform 0.4s;
}
.proj-card:hover::before { transform: scaleX(1); }
.proj-card:hover {
  border-color: rgba(201,168,76,0.2);
  transform: translateY(-4px);
  box-shadow: 0 20px 60px rgba(0,0,0,0.3);
}
.proj-num {
  font-family: 'Playfair Display', serif;
  font-size: 3.5rem; font-weight: 900; font-style: italic;
  color: rgba(201,168,76,0.12); line-height: 1;
  margin-bottom: 1rem;
}
.proj-name {
  font-family: 'Playfair Display', serif;
  font-size: 1.3rem; font-weight: 700;
  color: var(--white); margin-bottom: 0.4rem;
}
.proj-context {
  font-size: 0.72rem; font-weight: 500; letter-spacing: 0.1em; text-transform: uppercase;
  color: var(--gold); margin-bottom: 1rem;
}
.proj-desc { font-size: 0.83rem; color: rgba(240,237,232,0.55); line-height: 1.75; margin-bottom: 1.5rem; }
.proj-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.proj-tag {
  padding: 0.2rem 0.6rem; font-size: 0.68rem; border-radius: 2px;
  background: rgba(255,255,255,0.05); color: rgba(240,237,232,0.5);
  border: 1px solid rgba(255,255,255,0.07);
}

.proj-link {
  display: inline-block; margin-top: 1.25rem;
  font-size: 0.72rem; font-weight: 600; letter-spacing: 0.1em; text-transform: uppercase;
  color: var(--gold); text-decoration: none; transition: color 0.2s;
}
.proj-link:hover { color: var(--gold-light); }

/* ─── CERTIFICATIONS ─── */
.certs-section {}
.cert-filter-row {
  display: flex; gap: 0.5rem; flex-wrap: wrap; margin-bottom: 2.5rem;
}
.cf-btn {
  padding: 0.45rem 1.1rem; border-radius: 2px;
  font-family: 'Outfit', sans-serif;
  font-size: 0.72rem; font-weight: 600; letter-spacing: 0.1em; text-transform: uppercase;
  cursor: pointer; border: 1px solid rgba(255,255,255,0.12);
  background: transparent; color: rgba(240,237,232,0.5);
  transition: all 0.2s;
}
.cf-btn.active, .cf-btn:hover {
  background: var(--gold); color: var(--black); border-color: var(--gold);
}

.certs-wall {
  display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 0.75rem;
}
.c-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 3px; padding: 1.1rem 1.25rem;
  display: flex; gap: 1rem; align-items: flex-start;
  transition: all 0.2s;
}
.c-card:hover {
  border-color: rgba(201,168,76,0.3);
  background: rgba(201,168,76,0.04);
  transform: translateX(3px);
}
.c-icon {
  font-size: 1.2rem; flex-shrink: 0;
  width: 36px; height: 36px; border-radius: 3px;
  display: flex; align-items: center; justify-content: center;
}
.c-name {
  font-size: 0.8rem; font-weight: 500; color: rgba(240,237,232,0.85);
  line-height: 1.4; margin-bottom: 0.3rem;
}
.c-issuer { font-size: 0.7rem; color: var(--gold); font-weight: 400; margin-bottom: 0.2rem; }
.c-date { font-size: 0.65rem; color: rgba(240,237,232,0.3); }
.c-badge {
  display: inline-block; font-size: 0.6rem; font-weight: 700;
  letter-spacing: 0.08em; text-transform: uppercase;
  padding: 0.1rem 0.45rem; border-radius: 2px; margin-top: 0.3rem;
}
.cb-course { background: rgba(16,185,129,0.15); color: #34d399; }
.cb-intern { background: rgba(201,168,76,0.15); color: var(--gold); }
.cb-workshop { background: rgba(124,58,237,0.15); color: #a78bfa; }
.c-card[data-hidden] { display: none; }

/* ─── EXTRAS ─── */
.extras-section { background: rgba(0,0,0,0.2); }
.extras-row {
  display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem;
}
.extra-block {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 4px; padding: 2rem;
}
.extra-title {
  font-size: 0.68rem; font-weight: 600; letter-spacing: 0.15em; text-transform: uppercase;
  color: var(--gold); margin-bottom: 1.2rem;
  display: flex; align-items: center; gap: 0.5rem;
}
.extra-item {
  display: flex; align-items: flex-start; gap: 0.75rem;
  padding: 0.65rem 0;
  border-bottom: 1px solid rgba(255,255,255,0.05);
  font-size: 0.82rem; color: rgba(240,237,232,0.6); line-height: 1.5;
}
.extra-item:last-child { border-bottom: none; }
.extra-bullet { color: var(--gold); flex-shrink: 0; font-size: 0.6rem; margin-top: 0.35rem; }

/* ─── FOOTER ─── */
footer {
  position: relative; z-index: 1;
  padding: 4rem 5rem;
  border-top: 1px solid rgba(255,255,255,0.06);
  display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 2rem;
}
.footer-brand .logo { font-size: 1.4rem; }
.footer-brand p { font-size: 0.78rem; color: rgba(240,237,232,0.3); margin-top: 0.4rem; }
.footer-links { display: flex; flex-direction: column; gap: 0.4rem; align-items: flex-end; }
.footer-links a {
  font-size: 0.78rem; color: rgba(240,237,232,0.4);
  text-decoration: none; transition: color 0.2s;
}
.footer-links a:hover { color: var(--gold); }
.footer-copy {
  width: 100%; text-align: center;
  font-size: 0.68rem; color: rgba(240,237,232,0.2);
  padding-top: 2rem; border-top: 1px solid rgba(255,255,255,0.04);
}

/* ─── ANIMATIONS ─── */
.reveal {
  opacity: 0; transform: translateY(40px);
  transition: opacity 0.8s cubic-bezier(.16,1,.3,1), transform 0.8s cubic-bezier(.16,1,.3,1);
}
.reveal.in { opacity: 1; transform: translateY(0); }
.reveal-d1 { transition-delay: 0.1s; }
.reveal-d2 { transition-delay: 0.2s; }
.reveal-d3 { transition-delay: 0.3s; }
.reveal-d4 { transition-delay: 0.4s; }

/* ─── RESPONSIVE ─── */
@media (max-width: 900px) {
  nav { padding: 1.2rem 1.5rem; }
  .nav-links { display: none; }
  section { padding: 5rem 1.5rem; }
  .hero { padding: 0 1.5rem; }
  .hero-stats { gap: 1.5rem; }
  .hero-contacts { position: static; align-items: flex-start; margin-top: 2rem; }
  .about-strip { padding: 4rem 1.5rem; }
  .about-inner { grid-template-columns: 1fr; gap: 2.5rem; }
  .about-portrait-box { max-width: 200px; }
  .skills-masonry { grid-template-columns: 1fr; }
  .projects-duo { grid-template-columns: 1fr; }
  .extras-row { grid-template-columns: 1fr; }
  footer { padding: 3rem 1.5rem; }
  .footer-links { align-items: flex-start; }
}
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">TJR</div>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#experience">Experience</a>
    <a href="#projects">Projects</a>
    <a href="#certifications">Certifications</a>
  </div>
</nav>

<!-- ═══ HERO ═══ -->
<div class="hero" id="top">
  <div class="hero-grid-bg"></div>
  <div class="hero-glow"></div>
  <div class="hero-glow2"></div>

  <div class="hero-content">
    <div class="hero-kicker reveal">
      <div class="kicker-line"></div>
      <div class="kicker-text">AI & Data Science · B.Tech 2024–2028</div>
    </div>
    <h1 class="hero-name reveal reveal-d1">
      Tejaswini<br><em>J R</em>
    </h1>
    <p class="hero-sub reveal reveal-d2">
      AI & Data Science undergraduate at Sree Sastha Institute of Engineering & Technology, Chennai — turning data into practical decisions with Python, SQL, machine learning and Tableau, with a focus on energy efficiency and sustainability.
    </p>
    <div class="hero-stats reveal reveal-d3">
      <div>
        <div class="hero-stat-num">8.06</div>
        <div class="hero-stat-lbl">CGPA</div>
      </div>
      <div>
        <div class="hero-stat-num">10</div>
        <div class="hero-stat-lbl">Internships</div>
      </div>
      <div>
        <div class="hero-stat-num">23</div>
        <div class="hero-stat-lbl">Credentials</div>
      </div>
      <div>
        <div class="hero-stat-num">2028</div>
        <div class="hero-stat-lbl">Graduating</div>
      </div>
    </div>
    <div class="hero-actions reveal reveal-d4">
      <a href="#projects" class="btn btn-gold">View Projects</a>
      <a href="#experience" class="btn btn-ghost">My Experience</a>
    </div>
  </div>

  <div class="hero-contacts">
    <a class="hc-item" href="mailto:jrtm0504@gmail.com">
      <div class="hc-dot"></div> jrtm0504@gmail.com
    </a>
    <a class="hc-item" href="tel:+917010912493">
      <div class="hc-dot"></div> +91 70109 12493
    </a>
    <a class="hc-item" href="https://linkedin.com/in/tejaswini-martin" target="_blank">
      <div class="hc-dot"></div> linkedin.com/in/tejaswini-martin
    </a>
    <a class="hc-item" href="https://github.com/jrtejaswini" target="_blank">
      <div class="hc-dot"></div> github.com/jrtejaswini
    </a>
    <a class="hc-item">
      <div class="hc-dot"></div> Chennai, India
    </a>
  </div>
</div>

<!-- ═══ ABOUT ═══ -->
<div class="about-strip" id="about">
  <div class="about-inner">
    <div class="about-portrait-wrap reveal">
      <div class="about-portrait-box">
        <div class="portrait-corner tl"></div>
        <div class="portrait-corner br"></div>
        <img class="portrait-img" src="data:image/jpeg;base64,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
