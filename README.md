<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Stitch & Style Academy</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #f5f0e8;
    --warm-white: #faf8f4;
    --deep: #1a1208;
    --gold: #c9a84c;
    --rust: #b85c38;
    --sage: #7a8c6e;
    --light-sage: #e8ede3;
    --border: rgba(26,18,8,0.12);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--warm-white);
    color: var(--deep);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1.4rem 4vw;
    background: rgba(250,248,244,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
  }

  .nav-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: 0.02em;
    color: var(--deep);
    text-decoration: none;
  }

  .nav-logo span { color: var(--gold); }

  .nav-links {
    display: flex;
    gap: 2.5rem;
    list-style: none;
  }

  .nav-links a {
    font-size: 0.82rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--deep);
    text-decoration: none;
    opacity: 0.65;
    transition: opacity 0.2s;
  }

  .nav-links a:hover { opacity: 1; }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    padding-top: 72px;
  }

  .hero-left {
    background: var(--deep);
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 8vw 6vw 8vw 8vw;
    position: relative;
    overflow: hidden;
  }

  .hero-left::before {
    content: '';
    position: absolute;
    inset: 0;
    background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c9a84c' fill-opacity='0.04'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
  }

  .hero-tag {
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.2s forwards;
  }

  .hero-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3rem, 5vw, 4.5rem);
    font-weight: 300;
    line-height: 1.08;
    color: var(--cream);
    margin-bottom: 1.8rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.4s forwards;
  }

  .hero-title em {
    font-style: italic;
    color: var(--gold);
  }

  .hero-desc {
    font-size: 0.95rem;
    line-height: 1.7;
    color: rgba(245,240,232,0.6);
    max-width: 400px;
    margin-bottom: 2.5rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.6s forwards;
  }

  .hero-btns {
    display: flex;
    gap: 1rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.8s forwards;
  }

  .btn-primary {
    padding: 0.9rem 2rem;
    background: var(--gold);
    color: var(--deep);
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    font-weight: 500;
    border: none;
    cursor: pointer;
    text-decoration: none;
    transition: transform 0.2s, box-shadow 0.2s;
    display: inline-block;
  }

  .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(201,168,76,0.35);
  }

  .btn-outline {
    padding: 0.9rem 2rem;
    background: transparent;
    color: var(--cream);
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    font-weight: 400;
    border: 1px solid rgba(245,240,232,0.3);
    cursor: pointer;
    text-decoration: none;
    transition: border-color 0.2s, color 0.2s;
    display: inline-block;
  }

  .btn-outline:hover {
    border-color: var(--gold);
    color: var(--gold);
  }

  .hero-right {
    background: var(--light-sage);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 6vw;
    position: relative;
    overflow: hidden;
  }

  .hero-graphic {
    width: 100%;
    max-width: 380px;
    aspect-ratio: 1;
    position: relative;
    opacity: 0;
    animation: fadeIn 1.2s 0.5s forwards;
  }

  .hero-graphic svg {
    width: 100%;
    height: 100%;
  }

  /* ── ABOUT ── */
  .about {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0;
  }

  .about-text {
    padding: 8vw;
    background: var(--warm-white);
  }

  .section-label {
    font-size: 0.72rem;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: var(--rust);
    margin-bottom: 1.2rem;
  }

  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.2rem, 3.5vw, 3rem);
    font-weight: 400;
    line-height: 1.15;
    margin-bottom: 1.6rem;
  }

  .section-title em { font-style: italic; color: var(--sage); }

  .section-body {
    font-size: 0.95rem;
    line-height: 1.8;
    color: rgba(26,18,8,0.65);
    max-width: 480px;
  }

  .mission-vision {
    padding: 8vw;
    background: var(--cream);
    display: flex;
    flex-direction: column;
    gap: 3rem;
  }

  .mv-card {
    border-left: 2px solid var(--gold);
    padding-left: 1.5rem;
  }

  .mv-card h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.4rem;
    font-weight: 600;
    margin-bottom: 0.7rem;
  }

  .mv-card p {
    font-size: 0.9rem;
    line-height: 1.75;
    color: rgba(26,18,8,0.65);
  }

  /* ── SERVICES ── */
  .services {
    padding: 8vw;
    background: var(--deep);
    position: relative;
    overflow: hidden;
  }

  .services::before {
    content: 'SERVICES';
    position: absolute;
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(8rem, 18vw, 16rem);
    font-weight: 600;
    color: rgba(255,255,255,0.025);
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    white-space: nowrap;
    pointer-events: none;
  }

  .services .section-label { color: var(--gold); }
  .services .section-title { color: var(--cream); }
  .services .section-title em { color: var(--gold); }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5px;
    margin-top: 4rem;
    background: rgba(255,255,255,0.08);
  }

  .service-card {
    background: var(--deep);
    padding: 2.5rem 2rem;
    position: relative;
    transition: background 0.3s;
    cursor: default;
  }

  .service-card:hover {
    background: rgba(201,168,76,0.08);
  }

  .service-number {
    font-family: 'Cormorant Garamond', serif;
    font-size: 3.5rem;
    font-weight: 300;
    color: rgba(201,168,76,0.18);
    line-height: 1;
    margin-bottom: 1rem;
  }

  .service-icon {
    font-size: 1.6rem;
    margin-bottom: 1rem;
  }

  .service-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.35rem;
    font-weight: 600;
    color: var(--cream);
    margin-bottom: 0.6rem;
  }

  .service-desc {
    font-size: 0.82rem;
    line-height: 1.7;
    color: rgba(245,240,232,0.45);
  }

  .service-line {
    position: absolute;
    bottom: 0; left: 0;
    height: 2px;
    width: 0;
    background: var(--gold);
    transition: width 0.4s;
  }

  .service-card:hover .service-line { width: 100%; }

  /* ── PARTNERSHIP ── */
  .partnership {
    display: grid;
    grid-template-columns: 1fr 1fr;
  }

  .partner-block {
    padding: 7vw;
    background: var(--light-sage);
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .partner-stats {
    padding: 7vw;
    background: var(--rust);
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
    align-content: center;
  }

  .stat {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
  }

  .stat-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.5rem, 4vw, 3.5rem);
    font-weight: 300;
    color: var(--cream);
    line-height: 1;
  }

  .stat-label {
    font-size: 0.75rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: rgba(245,240,232,0.65);
  }

  /* ── CTA ── */
  .cta {
    padding: 10vw 8vw;
    text-align: center;
    background: var(--warm-white);
    position: relative;
    overflow: hidden;
  }

  .cta::after {
    content: '';
    position: absolute;
    width: 600px;
    height: 600px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(201,168,76,0.07) 0%, transparent 70%);
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    pointer-events: none;
  }

  .cta .section-title {
    max-width: 600px;
    margin: 0 auto 1.5rem;
  }

  .cta .section-body {
    max-width: 500px;
    margin: 0 auto 2.5rem;
  }

  /* ── FOOTER ── */
  footer {
    background: var(--deep);
    padding: 4rem 8vw;
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    gap: 4rem;
    border-top: 1px solid rgba(255,255,255,0.06);
  }

  .footer-brand .nav-logo { font-size: 1.8rem; display: block; margin-bottom: 1rem; color: var(--cream); }
  .footer-brand p { font-size: 0.85rem; line-height: 1.7; color: rgba(245,240,232,0.4); max-width: 280px; }

  .footer-col h4 {
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.2rem;
  }

  .footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 0.6rem; }
  .footer-col ul li a {
    font-size: 0.85rem;
    color: rgba(245,240,232,0.45);
    text-decoration: none;
    transition: color 0.2s;
  }
  .footer-col ul li a:hover { color: var(--cream); }

  .footer-bottom {
    background: var(--deep);
    padding: 1.2rem 8vw;
    border-top: 1px solid rgba(255,255,255,0.06);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .footer-bottom p {
    font-size: 0.75rem;
    color: rgba(245,240,232,0.25);
    letter-spacing: 0.05em;
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to   { opacity: 1; }
  }

  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 768px) {
    .hero, .about, .partnership { grid-template-columns: 1fr; }
    .hero-right { display: none; }
    .services-grid { grid-template-columns: 1fr; }
    footer { grid-template-columns: 1fr; gap: 2.5rem; }
    .partner-stats { grid-template-columns: 1fr 1fr; }
    .nav-links { display: none; }
    .footer-bottom { flex-direction: column; gap: 0.5rem; text-align: center; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">Stitch <span>&</span> Style</a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#enroll">Enroll</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <p class="hero-tag">Educational & Vocational Training</p>
    <h1 class="hero-title">
      Where <em>craft</em><br>meets career
    </h1>
    <p class="hero-desc">
      A premier textile training academy offering hands-on certificate courses, workshops, and professional skill programs in fashion and fabric arts.
    </p>
    <div class="hero-btns">
      <a href="#services" class="btn-primary">Explore Courses</a>
      <a href="#enroll" class="btn-outline">Enroll Now</a>
    </div>
  </div>
  <div class="hero-right">
    <div class="hero-graphic">
      <svg viewBox="0 0 400 400" fill="none" xmlns="http://www.w3.org/2000/svg">
        <!-- Decorative textile/sewing motif -->
        <circle cx="200" cy="200" r="160" stroke="#c9a84c" stroke-width="0.8" stroke-dasharray="4 6" opacity="0.3"/>
        <circle cx="200" cy="200" r="120" stroke="#7a8c6e" stroke-width="0.8" opacity="0.2"/>
        <!-- Needle -->
        <line x1="200" y1="60" x2="200" y2="340" stroke="#c9a84c" stroke-width="1.5" opacity="0.6"/>
        <ellipse cx="200" cy="68" rx="6" ry="10" stroke="#c9a84c" stroke-width="1.2" fill="none" opacity="0.7"/>
        <!-- Thread wave -->
        <path d="M 80 200 Q 120 160 160 200 Q 200 240 240 200 Q 280 160 320 200" stroke="#7a8c6e" stroke-width="1.5" fill="none" opacity="0.5"/>
        <path d="M 80 220 Q 120 180 160 220 Q 200 260 240 220 Q 280 180 320 220" stroke="#c9a84c" stroke-width="1" fill="none" opacity="0.35"/>
        <!-- Spool circles -->
        <circle cx="200" cy="200" r="28" stroke="#1a1208" stroke-width="1.5" fill="#f5f0e8" opacity="0.9"/>
        <circle cx="200" cy="200" r="12" fill="#c9a84c" opacity="0.8"/>
        <!-- Corner ornaments -->
        <path d="M 50 50 L 80 50 M 50 50 L 50 80" stroke="#c9a84c" stroke-width="1.2" opacity="0.4"/>
        <path d="M 350 50 L 320 50 M 350 50 L 350 80" stroke="#c9a84c" stroke-width="1.2" opacity="0.4"/>
        <path d="M 50 350 L 80 350 M 50 350 L 50 320" stroke="#c9a84c" stroke-width="1.2" opacity="0.4"/>
        <path d="M 350 350 L 320 350 M 350 350 L 350 320" stroke="#c9a84c" stroke-width="1.2" opacity="0.4"/>
        <!-- Small dots -->
        <circle cx="200" cy="100" r="3" fill="#c9a84c" opacity="0.5"/>
        <circle cx="200" cy="300" r="3" fill="#c9a84c" opacity="0.5"/>
        <circle cx="100" cy="200" r="3" fill="#7a8c6e" opacity="0.5"/>
        <circle cx="300" cy="200" r="3" fill="#7a8c6e" opacity="0.5"/>
      </svg>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="about" id="about">
  <div class="about-text reveal">
    <p class="section-label">Who We Are</p>
    <h2 class="section-title">A Partnership <em>Built</em><br>on Craftsmanship</h2>
    <p class="section-body">
      Stitch & Style Academy is a partnership-based educational institution dedicated to empowering individuals through vocational training in textile arts. We believe that skilled hands build confident futures — and we're here to guide every stitch of that journey.
      <br><br>
      From beginners discovering their passion to professionals sharpening their skills, our programs are designed to deliver real-world results in a supportive, creative environment.
    </p>
  </div>
  <div class="mission-vision reveal">
    <div class="mv-card">
      <h3>Our Mission</h3>
      <p>To cultivate creative, skilled, and employment-ready individuals through quality vocational education in textile design and garment construction.</p>
    </div>
    <div class="mv-card">
      <h3>Our Vision</h3>
      <p>To be recognized as the premier training institute in the region — a hub where artistry, technique, and ambition converge to shape the future of textile craftsmanship.</p>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="services" id="services">
  <p class="section-label">What We Offer</p>
  <h2 class="section-title">Our <em>Courses</em> & Programs</h2>

  <div class="services-grid">
    <div class="service-card reveal">
      <div class="service-number">01</div>
      <div class="service-icon">🎓</div>
      <h3 class="service-name">Certificate Courses</h3>
      <p class="service-desc">Earn a recognized certification in textile arts and garment making upon successful completion of our structured programs.</p>
      <div class="service-line"></div>
    </div>
    <div class="service-card reveal">
      <div class="service-number">02</div>
      <div class="service-icon">🧵</div>
      <h3 class="service-name">Workshops</h3>
      <p class="service-desc">Focused, hands-on sessions covering specific techniques — ideal for quick skill-building or exploring a new area of textile work.</p>
      <div class="service-line"></div>
    </div>
    <div class="service-card reveal">
      <div class="service-number">03</div>
      <div class="service-icon">✂️</div>
      <h3 class="service-name">Textile Design</h3>
      <p class="service-desc">Learn the principles of textile aesthetics, color theory, and design application for fashion and home decor.</p>
      <div class="service-line"></div>
    </div>
    <div class="service-card reveal">
      <div class="service-number">04</div>
      <div class="service-icon">🪡</div>
      <h3 class="service-name">Fabric Selection</h3>
      <p class="service-desc">Develop expert knowledge in fabric types, qualities, and selection strategies for different garment requirements.</p>
      <div class="service-line"></div>
    </div>
    <div class="service-card reveal">
      <div class="service-number">05</div>
      <div class="service-icon">📐</div>
      <h3 class="service-name">Pattern Making</h3>
      <p class="service-desc">Master the technical craft of drafting and grading patterns to bring clothing designs to life with precision.</p>
      <div class="service-line"></div>
    </div>
    <div class="service-card reveal">
      <div class="service-number">06</div>
      <div class="service-icon">🧶</div>
      <h3 class="service-name">Stitching</h3>
      <p class="service-desc">From basic seams to advanced finishing techniques — build a solid foundation in professional garment stitching.</p>
      <div class="service-line"></div>
    </div>
  </div>
</section>

<!-- PARTNERSHIP / STATS -->
<section class="partnership" id="enroll">
  <div class="partner-block reveal">
    <p class="section-label">Business Structure</p>
    <h2 class="section-title">A <em>Partnership</em><br>of Expertise</h2>
    <p class="section-body" style="margin-bottom: 2rem;">
      Our academy is built on the foundation of a shared vision — combining expertise in education, design, and vocational training to create a truly holistic learning experience.
    </p>
    <a href="#contact" class="btn-primary" style="width: fit-content;">Get In Touch</a>
  </div>
  <div class="partner-stats reveal">
    <div class="stat">
      <span class="stat-num">6+</span>
      <span class="stat-label">Programs Offered</span>
    </div>
    <div class="stat">
      <span class="stat-num">100%</span>
      <span class="stat-label">Hands-On Learning</span>
    </div>
    <div class="stat">
      <span class="stat-num">2</span>
      <span class="stat-label">Expert Partners</span>
    </div>
    <div class="stat">
      <span class="stat-num">∞</span>
      <span class="stat-label">Creative Potential</span>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta" id="contact">
  <p class="section-label reveal">Start Today</p>
  <h2 class="section-title reveal">Ready to <em>begin</em><br>your journey?</h2>
  <p class="section-body reveal">
    Enroll in one of our programs and take the first step toward a confident, creative, and skilled future in textile arts.
  </p>
  <a href="mailto:info@stitchandstyle.com" class="btn-primary reveal">Contact Us to Enroll</a>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-brand">
    <span class="nav-logo">Stitch <span style="color:var(--gold)">&</span> Style</span>
    <p>An educational and vocational training academy dedicated to the art and craft of textile design and garment making.</p>
  </div>
  <div class="footer-col">
    <h4>Programs</h4>
    <ul>
      <li><a href="#">Certificate Courses</a></li>
      <li><a href="#">Workshops</a></li>
      <li><a href="#">Textile Design</a></li>
      <li><a href="#">Pattern Making</a></li>
      <li><a href="#">Stitching</a></li>
    </ul>
  </div>
  <div class="footer-col">
    <h4>Academy</h4>
    <ul>
      <li><a href="#about">About Us</a></li>
      <li><a href="#services">Our Services</a></li>
      <li><a href="#enroll">Enroll</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </div>
</footer>
<div class="footer-bottom">
  <p>© 2025 Stitch & Style Academy. All rights reserved.</p>
  <p>Educational · Vocational · Partnership</p>
</div>

<script>
  // Scroll reveal
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
      }
    });
  }, { threshold: 0.12 });

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>

</body>
</html>
