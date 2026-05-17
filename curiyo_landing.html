<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Curiyo — The AI Co-pilot for Homeschool Families</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --teal: #00BFA6;
    --teal-dark: #009688;
    --yellow: #FFD93D;
    --coral: #FF6B6B;
    --navy: #1A1A2E;
    --navy-soft: #2D2D44;
    --white: #F9F9F9;
    --muted: #6B7280;
  }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--white);
    color: var(--navy);
    overflow-x: hidden;
  }

  nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.25rem 2rem;
    position: fixed;
    top: 0; left: 0; right: 0;
    background: rgba(249,249,249,0.92);
    backdrop-filter: blur(8px);
    z-index: 100;
    border-bottom: 1px solid rgba(0,191,166,0.12);
  }

  .logo {
    font-family: 'Fraunces', serif;
    font-size: 1.5rem;
    font-weight: 600;
    color: var(--teal);
    letter-spacing: -0.02em;
  }

  .nav-cta {
    background: var(--navy);
    color: var(--white);
    border: none;
    padding: 0.5rem 1.25rem;
    border-radius: 100px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.875rem;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.2s;
    text-decoration: none;
  }
  .nav-cta:hover { background: var(--navy-soft); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 8rem 2rem 4rem;
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    top: -200px; left: 50%;
    transform: translateX(-50%);
    width: 800px; height: 800px;
    background: radial-gradient(circle, rgba(0,191,166,0.08) 0%, transparent 70%);
    pointer-events: none;
  }

  .badge {
    display: inline-block;
    background: rgba(0,191,166,0.1);
    color: var(--teal-dark);
    border: 1px solid rgba(0,191,166,0.25);
    padding: 0.35rem 1rem;
    border-radius: 100px;
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.03em;
    margin-bottom: 2rem;
    animation: fadeUp 0.6s ease both;
  }

  .hero h1 {
    font-family: 'Fraunces', serif;
    font-size: clamp(2.5rem, 6vw, 4.5rem);
    font-weight: 600;
    line-height: 1.1;
    letter-spacing: -0.03em;
    max-width: 800px;
    margin-bottom: 1.5rem;
    animation: fadeUp 0.6s ease 0.1s both;
  }

  .hero h1 em {
    font-style: italic;
    color: var(--teal);
  }

  .hero p {
    font-size: 1.15rem;
    color: var(--muted);
    max-width: 520px;
    line-height: 1.65;
    margin-bottom: 2.5rem;
    animation: fadeUp 0.6s ease 0.2s both;
  }

  .waitlist-form {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
    justify-content: center;
    animation: fadeUp 0.6s ease 0.3s both;
    margin-bottom: 1rem;
  }

  .waitlist-form input {
    padding: 0.8rem 1.25rem;
    border: 1.5px solid rgba(26,26,46,0.15);
    border-radius: 100px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem;
    width: 280px;
    outline: none;
    background: #fff;
    color: var(--navy);
    transition: border-color 0.2s;
  }
  .waitlist-form input:focus { border-color: var(--teal); }
  .waitlist-form input::placeholder { color: #aaa; }

  .btn-primary {
    padding: 0.8rem 1.75rem;
    background: var(--teal);
    color: #fff;
    border: none;
    border-radius: 100px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.2s, transform 0.1s;
  }
  .btn-primary:hover { background: var(--teal-dark); transform: translateY(-1px); }
  .btn-primary:active { transform: translateY(0); }

  .success-msg {
    display: none;
    color: var(--teal-dark);
    font-size: 0.9rem;
    font-weight: 500;
    margin-top: 0.5rem;
  }

  .social-proof {
    font-size: 0.82rem;
    color: var(--muted);
    margin-top: 1rem;
    animation: fadeUp 0.6s ease 0.4s both;
  }

  /* PAIN SECTION */
  .pain {
    padding: 5rem 2rem;
    background: var(--navy);
    color: #fff;
    text-align: center;
  }

  .pain h2 {
    font-family: 'Fraunces', serif;
    font-size: clamp(1.75rem, 4vw, 2.75rem);
    font-weight: 600;
    line-height: 1.2;
    max-width: 620px;
    margin: 0 auto 1.25rem;
  }

  .pain h2 em { font-style: italic; color: var(--yellow); }

  .pain p {
    color: rgba(255,255,255,0.6);
    font-size: 1.05rem;
    max-width: 480px;
    margin: 0 auto;
    line-height: 1.65;
  }

  /* FEATURES */
  .features {
    padding: 5rem 2rem;
    max-width: 1100px;
    margin: 0 auto;
  }

  .features-label {
    text-align: center;
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.1em;
    color: var(--teal);
    text-transform: uppercase;
    margin-bottom: 1rem;
  }

  .features h2 {
    font-family: 'Fraunces', serif;
    font-size: clamp(1.75rem, 3.5vw, 2.5rem);
    font-weight: 600;
    text-align: center;
    margin-bottom: 3rem;
    letter-spacing: -0.02em;
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.5rem;
  }

  .card {
    background: #fff;
    border: 1px solid rgba(26,26,46,0.08);
    border-radius: 20px;
    padding: 2rem;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .card:hover { transform: translateY(-4px); box-shadow: 0 12px 40px rgba(0,191,166,0.08); }

  .card-icon {
    width: 48px; height: 48px;
    border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.4rem;
    margin-bottom: 1.25rem;
  }

  .icon-teal { background: rgba(0,191,166,0.1); }
  .icon-yellow { background: rgba(255,217,61,0.15); }
  .icon-coral { background: rgba(255,107,107,0.1); }

  .card h3 {
    font-family: 'Fraunces', serif;
    font-size: 1.15rem;
    font-weight: 600;
    margin-bottom: 0.6rem;
    letter-spacing: -0.01em;
  }

  .card p {
    font-size: 0.9rem;
    color: var(--muted);
    line-height: 1.6;
  }

  /* QUOTE */
  .quote-section {
    padding: 5rem 2rem;
    background: linear-gradient(135deg, rgba(0,191,166,0.05) 0%, rgba(255,217,61,0.05) 100%);
    text-align: center;
  }

  blockquote {
    font-family: 'Fraunces', serif;
    font-size: clamp(1.3rem, 3vw, 2rem);
    font-style: italic;
    max-width: 680px;
    margin: 0 auto 1.25rem;
    line-height: 1.4;
    color: var(--navy);
  }

  .quote-attr {
    font-size: 0.85rem;
    color: var(--muted);
  }

  /* CTA BOTTOM */
  .cta-bottom {
    padding: 5rem 2rem;
    text-align: center;
    background: var(--navy);
    color: #fff;
  }

  .cta-bottom h2 {
    font-family: 'Fraunces', serif;
    font-size: clamp(1.75rem, 4vw, 2.75rem);
    font-weight: 600;
    max-width: 560px;
    margin: 0 auto 1rem;
    line-height: 1.2;
  }

  .cta-bottom p {
    color: rgba(255,255,255,0.55);
    margin-bottom: 2rem;
    font-size: 1rem;
  }

  .waitlist-form-2 {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
    justify-content: center;
  }

  .waitlist-form-2 input {
    padding: 0.8rem 1.25rem;
    border: 1.5px solid rgba(255,255,255,0.2);
    border-radius: 100px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem;
    width: 280px;
    outline: none;
    background: rgba(255,255,255,0.07);
    color: #fff;
    transition: border-color 0.2s;
  }
  .waitlist-form-2 input::placeholder { color: rgba(255,255,255,0.35); }
  .waitlist-form-2 input:focus { border-color: var(--teal); }

  .btn-yellow {
    padding: 0.8rem 1.75rem;
    background: var(--yellow);
    color: var(--navy);
    border: none;
    border-radius: 100px;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem;
    font-weight: 500;
    cursor: pointer;
    transition: opacity 0.2s, transform 0.1s;
  }
  .btn-yellow:hover { opacity: 0.9; transform: translateY(-1px); }

  footer {
    text-align: center;
    padding: 1.5rem;
    font-size: 0.8rem;
    color: var(--muted);
    background: var(--white);
    border-top: 1px solid rgba(26,26,46,0.06);
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @media (max-width: 600px) {
    .waitlist-form input, .waitlist-form-2 input { width: 100%; }
    .waitlist-form, .waitlist-form-2 { flex-direction: column; align-items: center; }
    .btn-primary, .btn-yellow { width: 100%; max-width: 320px; }
  }
</style>
</head>
<body>

<nav>
  <div class="logo">Curiyo</div>
  <a href="#waitlist" class="nav-cta">Join waitlist</a>
</nav>

<section class="hero">
  <div class="badge">🌱 Built for homeschool families</div>
  <h1>Homeschooling is beautiful.<br><em>The admin chaos isn't.</em></h1>
  <p>Curiyo is the AI co-pilot for homeschool parents — handling planning, scheduling, and admin so you can focus on the joy of learning.</p>
  <div class="waitlist-form" id="waitlist">
    <input type="email" id="email1" placeholder="Enter your email address" />
    <button class="btn-primary" onclick="handleSignup('email1','success1')">Get Early Access</button>
  </div>
  <p class="success-msg" id="success1">🎉 You're on the list! We'll be in touch.</p>
  <p class="social-proof">Join 50+ homeschool families already on the waitlist</p>
</section>

<section class="pain">
  <h2>Parents are <em>drowning.</em><br>Not in content — in decisions.</h2>
  <p>Curriculum research. Scheduling chaos. State compliance. Multi-child management. All on your shoulders, every single day. Curiyo handles the hard parts.</p>
</section>

<section class="features">
  <p class="features-label">What Curiyo does</p>
  <h2>Everything the parent needs.<br>Nothing they don't.</h2>
  <div class="cards">
    <div class="card">
      <div class="card-icon icon-teal">🧠</div>
      <h3>AI Co-pilot</h3>
      <p>Handles your planning, scheduling, and curriculum decisions — so you stop drowning in choices and start enjoying the journey.</p>
    </div>
    <div class="card">
      <div class="card-icon icon-yellow">🚀</div>
      <h3>Real-World Challenges</h3>
      <p>Age-appropriate, hands-on projects that make kids come alive. Not worksheets. Real skills, real curiosity, real results.</p>
    </div>
    <div class="card">
      <div class="card-icon icon-coral">🤝</div>
      <h3>A Real Community</h3>
      <p>Not just another Facebook group. Deep connections with families who get it — locally and globally.</p>
    </div>
  </div>
</section>

<section class="quote-section">
  <blockquote>"Help me pick curriculum, map out my year, assess my child — and do it for multiple kids."</blockquote>
  <p class="quote-attr">— A homeschool mom we talked to. This is exactly what Curiyo builds.</p>
</section>

<section class="cta-bottom">
  <h2>Be the first to know when we launch.</h2>
  <p>No spam. Just updates that matter.</p>
  <div class="waitlist-form-2">
    <input type="email" id="email2" placeholder="Enter your email address" />
    <button class="btn-yellow" onclick="handleSignup('email2','success2')">Join the Waitlist</button>
  </div>
  <p class="success-msg" id="success2" style="color: var(--teal); margin-top: 0.75rem;">🎉 You're on the list!</p>
</section>

<footer>
  Made with 💙 for homeschool families · <a href="mailto:curiyo.edu@gmail.com" style="color: var(--teal); text-decoration: none;">hello@curiyo.com</a>
</footer>

<script>
  function handleSignup(inputId, successId) {
    const email = document.getElementById(inputId).value;
    if (!email || !email.includes('@')) {
      document.getElementById(inputId).style.borderColor = '#FF6B6B';
      return;
    }
    document.getElementById(inputId).style.display = 'none';
    document.querySelector(`#${inputId}`).parentElement.querySelector('button').style.display = 'none';
    document.getElementById(successId).style.display = 'block';
  }

  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      e.preventDefault();
      document.querySelector(a.getAttribute('href'))?.scrollIntoView({ behavior: 'smooth' });
    });
  });
</script>

</body>
</html>
