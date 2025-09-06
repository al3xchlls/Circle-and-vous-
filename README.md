<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Circle and Vous — Beauté & Soins</title>
  <style>
    body { margin:0; font-family:'Segoe UI', sans-serif; line-height:1.6; background:#fff; color:#333; }
    header { background:#f8cdda; background:linear-gradient(135deg,#f8cdda 0%,#1d2b64 100%); color:#fff; padding:1rem 2rem; display:flex; justify-content:space-between; align-items:center; position:sticky; top:0; }
    header h1 { margin:0; font-size:1.5rem; }
    nav a { color:#fff; text-decoration:none; margin-left:1rem; font-weight:500; }
    nav a:hover { text-decoration:underline; }
    .hero { padding:4rem 2rem; text-align:center; background:#faf6f9; }
    .hero h2 { font-size:2rem; margin-bottom:1rem; color:#b23a48; }
    .hero p { max-width:600px; margin:0 auto 1.5rem; }
    .btn { background:#b23a48; color:#fff; padding:.8rem 1.5rem; border-radius:30px; text-decoration:none; font-weight:600; }
    .btn:hover { background:#8f2d39; }
    .section { padding:4rem 2rem; text-align:center; }
    .section h2 { color:#b23a48; margin-bottom:1rem; }
    .grid { display:grid; gap:2rem; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); margin-top:2rem; }
    .card { background:#fff; border:1px solid #eee; border-radius:12px; padding:1.5rem; box-shadow:0 4px 10px rgba(0,0,0,0.05); }
    .card img { width:100%; border-radius:12px; margin-bottom:1rem; }
    .contact { background:#faf6f9; }
    .contact p { margin-bottom:1rem; }
    footer { background:#1d2b64; color:#fff; text-align:center; padding:1.5rem; }
  </style>
</head>
<body>
  <header>
    <h1>Circle and Vous</h1>
    <nav>
      <a href="#produits">Produits</a>
      <a href="#soins">Soins</a>
      <a href="#rdv">Rendez-vous</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h2>La beauté au naturel</h2>
    <p>Huiles, soins des ongles, vernis et rituels bien-être. Offrez-vous l’élégance et la sérénité avec <strong>Circle and Vous</strong>.</p>
    <a href="#rdv" class="btn">Prendre rendez-vous</a>
  </section>

  <section id="produits" class="section">
    <h2>Nos Produits</h2>
    <div class="grid">
      <div class="card">
        <img src="https://images.unsplash.com/photo-1598514982537-27df0da86d36?w=600" alt="Huile de soin" />
        <h3>Huiles naturelles</h3>
        <p>Des huiles nourrissantes pour hydrater et sublimer vos mains.</p>
      </div>
      <div class="card">
        <img src="https://images.unsplash.com/photo-1508747703725-719777637510?w=600" alt="Vernis" />
        <h3>Vernis colorés</h3>
        <p>Une collection tendance pour révéler votre style unique.</p>
      </div>
      <div class="card">
        <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=600" alt="Soins des ongles" />
        <h3>Soins des ongles</h3>
        <p>Des soins réparateurs pour des ongles forts et éclatants.</p>
      </div>
    </div>
  </section>

  <section id="soins" class="section">
    <h2>Nos Soins</h2>
    <p>Offrez-vous une pause bien-être avec nos soins sur mesure : manucure, massage des mains, rituels aux huiles essentielles.</p>
  </section>

  <section id="rdv" class="section contact">
    <h2>Prendre Rendez-vous</h2>
    <p>📞 Appelez-nous directement : <a href="tel:+33612345678">06 12 34 56 78</a></p>
    <p>Ou venez sur place dans notre institut — nous serons ravis de vous accueillir.</p>
    <a href="tel:+33612345678" class="btn">Appeler maintenant</a>
  </section>

  <section id="contact" class="section">
    <h2>Contact</h2>
    <p>Email : <a href="mailto:contact@circleandvous.com">contact@circleandvous.com</a></p>
    <p>Adresse : 123 Rue de la Beauté, Paris</p>
  </section>

  <footer>
    <p>© 2025 Circle and Vous — Beauté & Soins</p>
  </footer>
</body>
</html>
