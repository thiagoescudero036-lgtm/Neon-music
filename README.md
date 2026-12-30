
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#05070D">
<meta name="description" content="NEON STUDIO: diseño gráfico, diseño web y creatividad digital.">
<title>NEON STUDIO | Diseño digital</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root {
  --bg:#05070D;
  --panel:#0D1422;
  --panel2:#101D31;
  --blue:#168BFF;
  --cyan:#61D5FF;
  --white:#FFFFFF;
  --muted:#A7B9D1;
}

* {
  margin:0;
  padding:0;
  box-sizing:border-box;
  scroll-behavior:smooth;
}

body {
  background:var(--bg);
  color:var(--white);
  font-family:Inter,Arial,sans-serif;
  overflow-x:hidden;
}

a {
  color:inherit;
  text-decoration:none;
}

button {
  font:inherit;
}

.container {
  width:min(1150px,90%);
  margin:auto;
}

.blue {color:var(--blue)}
.cyan {color:var(--cyan)}

section {
  padding:100px 0;
  scroll-margin-top:85px;
}

.section-tag {
  color:var(--cyan);
  font-size:12px;
  letter-spacing:4px;
  text-transform:uppercase;
  margin-bottom:15px;
  font-weight:700;
}

.section-title {
  font-size:clamp(30px,5vw,48px);
  line-height:1.15;
  margin-bottom:18px;
}

.section-description {
  color:var(--muted);
  max-width:620px;
  line-height:1.8;
}

/* NAVBAR */

header {
  position:fixed;
  top:0;
  left:0;
  width:100%;
  z-index:100;
  background:#05070DEB;
  backdrop-filter:blur(18px);
  border-bottom:1px solid #168BFF25;
}

.navbar {
  min-height:76px;
  display:flex;
  align-items:center;
  justify-content:space-between;
}

.logo {
  font-size:22px;
  font-weight:900;
  letter-spacing:1px;
}

.logo span {color:var(--blue)}

.nav-links {
  display:flex;
  align-items:center;
  gap:28px;
}

.nav-links a {
  color:#C8D6E8;
  font-size:13px;
  transition:.3s;
}

.nav-links a:hover {color:var(--cyan)}

.nav-contact {
  background:var(--blue);
  padding:12px 18px;
  border-radius:8px;
  color:white!important;
  font-weight:700;
}

.menu-btn {
  display:none;
  background:none;
  border:1px solid #168BFF66;
  color:white;
  border-radius:8px;
  padding:9px 13px;
  font-size:20px;
}

/* HERO */

.hero {
  min-height:750px;
  padding:130px 0 80px;
  display:flex;
  align-items:center;
  position:relative;
  overflow:hidden;
  background:
    linear-gradient(90deg,#05070D 5%,#05070DDF 48%,#05070D55 100%),
    url("https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1800&q=85") center/cover;
}

.hero::before {
  content:"";
  position:absolute;
  width:420px;
  height:420px;
  background:var(--blue);
  filter:blur(180px);
  opacity:.22;
  right:0;
  top:20%;
}

.hero-content {
  position:relative;
  z-index:2;
  max-width:700px;
}

.hero h1 {
  font-size:clamp(45px,9vw,88px);
  line-height:1;
  font-weight:900;
  letter-spacing:-3px;
  margin:20px 0;
}

.hero h1 span {
  color:var(--blue);
  text-shadow:0 0 35px #168BFF77;
}

.hero p {
  color:#C2D2E8;
  font-size:17px;
  line-height:1.8;
  max-width:520px;
}

.hero-buttons {
  display:flex;
  gap:15px;
  flex-wrap:wrap;
  margin-top:35px;
}

.btn {
  display:inline-flex;
  justify-content:center;
  align-items:center;
  gap:9px;
  padding:15px 22px;
  border-radius:9px;
  font-size:13px;
  font-weight:800;
  transition:.3s;
  cursor:pointer;
}

.btn-primary {
  background:linear-gradient(110deg,#0755D9,#168BFF);
  border:1px solid var(--cyan);
  box-shadow:0 0 25px #168BFF44;
}

.btn-outline {
  border:1px solid #168BFF88;
  background:#0D142299;
}

.btn:hover {
  transform:translateY(-4px);
  box-shadow:0 0 25px #168BFF66;
}

/* ABOUT */

.about-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:55px;
  align-items:center;
}

.about-image {
  position:relative;
}

.about-image img {
  width:100%;
  height:430px;
  object-fit:cover;
  border-radius:18px;
  border:1px solid #168BFF55;
  box-shadow:0 15px 55px #0008;
}

.about-image::after {
  content:"";
  position:absolute;
  inset:15px -15px -15px 15px;
  border:1px solid #168BFF77;
  border-radius:18px;
  z-index:-1;
}

.about-text p {
  color:var(--muted);
  line-height:1.9;
  margin:20px 0;
}

.about-points {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:12px;
  margin-top:25px;
}

.point {
  background:var(--panel);
  padding:15px;
  border-left:3px solid var(--blue);
  border-radius:7px;
  font-size:13px;
}

/* SERVICES */

.services {
  background:linear-gradient(180deg,#080D17,#070B13);
}

.services-heading {
  text-align:center;
  margin-bottom:50px;
}

.services-heading .section-description {
  margin:auto;
}

.services-grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:22px;
}

.service-card {
  background:var(--panel);
  border:1px solid #168BFF30;
  border-radius:15px;
  overflow:hidden;
  transition:.35s;
}

.service-card:hover {
  transform:translateY(-8px);
  border-color:var(--blue);
  box-shadow:0 15px 40px #168BFF18;
}

.service-card img {
  width:100%;
  height:210px;
  object-fit:cover;
  display:block;
}

.service-content {
  padding:24px;
}

.service-content h3 {
  font-size:19px;
  margin-bottom:12px;
}

.service-content p {
  color:var(--muted);
  font-size:13px;
  line-height:1.8;
}

.service-number {
  color:var(--cyan);
  font-size:11px;
  letter-spacing:2px;
  margin-bottom:12px;
}

/* PORTFOLIO */

.portfolio-heading {
  margin-bottom:40px;
  text-align:center;
}

.portfolio-grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}

.portfolio-item {
  position:relative;
  border-radius:14px;
  overflow:hidden;
  min-height:260px;
  border:1px solid #168BFF44;
  background:var(--panel);
}

.portfolio-item img {
  width:100%;
  height:290px;
  object-fit:cover;
  display:block;
  transition:.5s;
}

.portfolio-item:hover img {
  transform:scale(1.08);
}

.portfolio-label {
  position:absolute;
  bottom:0;
  left:0;
  right:0;
  padding:45px 20px 20px;
  background:linear-gradient(transparent,#05070D);
}

.portfolio-label h3 {
  font-size:17px;
}

.portfolio-label p {
  font-size:12px;
  color:var(--cyan);
  margin-top:6px;
}

/* PROCESS */

.process {
  background:#080D17;
}

.process-grid {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
  margin-top:45px;
}

.process-card {
  background:var(--panel);
  border:1px solid #168BFF33;
  padding:25px 20px;
  border-radius:12px;
}

.process-card span {
  color:var(--blue);
  font-size:30px;
  font-weight:900;
}

.process-card h3 {
  margin:15px 0 10px;
  font-size:16px;
}

.process-card p {
  color:var(--muted);
  font-size:13px;
  line-height:1.7;
}

/* CTA */

.cta {
  padding:85px 20px;
  text-align:center;
  background:
    linear-gradient(#05070DDD,#05070DDD),
    url("https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=1600&q=85") center/cover;
  border-top:1px solid #168BFF44;
  border-bottom:1px solid #168BFF44;
}

.cta h2 {
  font-size:clamp(30px,6vw,52px);
  margin:15px 0;
}

.cta p {
  color:var(--muted);
  line-height:1.8;
}

/* CONTACT */

.contact-grid {
  display:grid;
  grid-template-columns:.8fr 1.2fr;
  gap:45px;
  margin-top:40px;
}

.contact-info {
  background:var(--panel);
  padding:30px;
  border-radius:14px;
  border:1px solid #168BFF33;
}

.contact-info img {
  width:100%;
  height:210px;
  object-fit:cover;
  border-radius:10px;
  margin-bottom:22px;
}

.contact-info h3 {
  margin-bottom:12px;
}

.contact-info p {
  color:var(--muted);
  line-height:1.8;
  font-size:14px;
}

.contact-form {
  background:var(--panel);
  padding:30px;
  border:1px solid #168BFF33;
  border-radius:14px;
}

.contact-form label {
  display:block;
  color:#D7E7FA;
  font-size:13px;
  margin:15px 0 8px;
}

.contact-form input,
.contact-form textarea,
.contact-form select {
  width:100%;
  background:#080D17;
  border:1px solid #168BFF55;
  border-radius:8px;
  padding:14px;
  color:white;
  font:inherit;
  outline:none;
}

.contact-form input:focus,
.contact-form textarea:focus,
.contact-form select:focus {
  border-color:var(--cyan);
}

.contact-form textarea {
  min-height:120px;
  resize:vertical;
}

.contact-form .btn {
  width:100%;
  margin-top:20px;
  border:0;
  color:white;
}

/* FOOTER */

footer {
  padding:35px 0;
  border-top:1px solid #168BFF33;
  background:#03050A;
}

.footer-content {
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:20px;
  flex-wrap:wrap;
}

footer p {
  color:#8194AD;
  font-size:12px;
  line-height:1.8;
}

.socials {
  display:flex;
  gap:17px;
  color:var(--cyan);
  font-size:13px;
}

/* ANIMATIONS */

.reveal {
  opacity:0;
  transform:translateY(30px);
  transition:opacity .8s,transform .8s;
}

.reveal.visible {
  opacity:1;
  transform:translateY(0);
}

@media(max-width:850px) {
  .nav-links {
    display:none;
    position:absolute;
    top:76px;
    left:0;
    right:0;
    background:#080D17;
    padding:25px;
    flex-direction:column;
    border-bottom:1px solid #168BFF44;
  }

  .nav-links.open {display:flex}
  .menu-btn {display:block}

  .about-grid,
  .contact-grid {
    grid-template-columns:1fr;
  }

  .services-grid,
  .portfolio-grid {
    grid-template-columns:repeat(2,1fr);
  }

  .process-grid {
    grid-template-columns:repeat(2,1fr);
  }
}

@media(max-width:560px) {
  section {padding:75px 0}
  .hero {min-height:680px}
  .hero h1 {letter-spacing:-2px}
  .hero p {font-size:15px}
  .services-grid,
  .portfolio-grid,
  .process-grid {
    grid-template-columns:1fr;
  }
  .about-image img {height:300px}
  .about-points {grid-template-columns:1fr}
  .contact-form,.contact-info {padding:20px}
  .footer-content {flex-direction:column;text-align:center}
}
</style>
</head>

<body>

<header>
  <div class="container navbar">
    <a href="#inicio" class="logo">NEON <span>STUDIO</span></a>

    <nav class="nav-links" id="navLinks">
      <a href="#inicio">Inicio</a>
      <a href="#nosotros">Nosotros</a>
      <a href="#servicios">Servicios</a>
      <a href="#portfolio">Portfolio</a>
      <a href="#contacto" class="nav-contact">Contacto</a>
    </nav>

    <button class="menu-btn" id="menuBtn" aria-label="Abrir menú">☰</button>
  </div>
</header>

<main>

<!-- INICIO -->

<section class="hero" id="inicio">
  <div class="container hero-content reveal">
    <div class="section-tag">CREATIVIDAD DIGITAL · DISEÑO · TECNOLOGÍA</div>

    <h1>NEON <span>STUDIO</span></h1>

    <h2 style="font-size:clamp(24px,5vw,40px);margin-bottom:20px">
      Ideas que <span class="cyan">brillan.</span>
    </h2>

    <p>
      Diseñamos experiencias digitales que transmiten ideas,
      construyen identidades y hacen que cada proyecto destaque.
    </p>

    <div class="hero-buttons">
      <a href="#servicios" class="btn btn-primary">EXPLORAR SERVICIOS →</a>
      <a href="#contacto" class="btn btn-outline">INICIAR UN PROYECTO</a>
    </div>
  </div>
</section>

<!-- NOSOTROS -->

<section id="nosotros">
  <div class="container about-grid">

    <div class="about-image reveal">
      <img
        src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1000&q=85"
        alt="Espacio de trabajo creativo y tecnológico">
    </div>

    <div class="about-text reveal">
      <div class="section-tag">01 / SOBRE NEON STUDIO</div>

      <h2 class="section-title">
        Creatividad que se convierte en <span class="blue">experiencias.</span>
      </h2>

      <p>
        NEON STUDIO es un proyecto creativo enfocado en el diseño
        gráfico, el desarrollo web y la creación de contenido digital.
      </p>

      <p>
        Nuestro objetivo es transformar ideas en propuestas visuales
        modernas, funcionales y con identidad propia.
      </p>

      <div class="about-points">
        <div class="point">✦ Diseño creativo</div>
        <div class="point">✦ Identidad visual</div>
        <div class="point">✦ Tecnología</div>
        <div class="point">✦ Innovación digital</div>
      </div>
    </div>

  </div>
</section>

<!-- SERVICIOS -->

<section class="services" id="servicios">
  <div class="container">

    <div class="services-heading reveal">
      <div class="section-tag">02 / LO QUE HACEMOS</div>
      <h2 class="section-title">Nuestros <span class="blue">servicios</span></h2>
      <p class="section-description">
        Soluciones creativas para darle identidad, presencia y personalidad
        a tus proyectos digitales.
      </p>
    </div>

    <div class="services-grid">

      <article class="service-card reveal">
        <img src="https://images.unsplash.com/photo-1626785774573-4b799315345d?auto=format&fit=crop&w=800&q=85" alt="Diseño gráfico">
        <div class="service-content">
          <div class="service-number">SERVICIO 01</div>
          <h3>Diseño gráfico</h3>
          <p>Logotipos, flyers, invitaciones, banners, portadas e identidad visual para marcas y proyectos.</p>
        </div>
      </article>

      <article class="service-card reveal">
        <img src="https://images.unsplash.com/photo-1547658719-da2b51169166?auto=format&fit=crop&w=800&q=85" alt="Diseño y desarrollo web">
        <div class="service-content">
          <div class="service-number">SERVICIO 02</div>
          <h3>Diseño web</h3>
          <p>Páginas web, landing pages, interfaces digitales y prototipos para ideas y emprendimientos.</p>
        </div>
      </article>

      <article class="service-card reveal">
        <img src="https://images.unsplash.com/photo-1611162616305-c69b3fa7fbe0?auto=format&fit=crop&w=800&q=85" alt="Redes sociales">
        <div class="service-content">
          <div class="service-number">SERVICIO 03</div>
          <h3>Redes sociales</h3>
          <p>Publicaciones, historias, reels, banners y packs visuales para redes sociales.</p>
        </div>
      </article>

      <article class="service-card reveal">
        <img src="https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=800&q=85" alt="Identidad de marca">
        <div class="service-content">
          <div class="service-number">SERVICIO 04</div>
          <h3>Identidad visual</h3>
          <p>Conceptos visuales, paletas de colores y estilos gráficos para construir una marca coherente.</p>
        </div>
      </article>

      <article class="service-card reveal">
        <img src="https://images.unsplash.com/photo-1559028012-481c04fa702d?auto=format&fit=crop&w=800&q=85" alt="Diseño de aplicaciones">
        <div class="service-content">
          <div class="service-number">SERVICIO 05</div>
          <h3>Diseño UI</h3>
          <p>Diseño de interfaces para aplicaciones y sitios web con una experiencia visual clara.</p>
        </div>
      </article>

      <article class="service-card reveal">
        <img src="https://images.unsplash.com/photo-1553877522-43269d4ea984?auto=format&fit=crop&w=800&q=85" alt="Proyectos digitales">
        <div class="service-content">
          <div class="service-number">SERVICIO 06</div>
          <h3>Proyectos digitales</h3>
          <p>Organización visual y prototipos para convertir conceptos en propuestas digitales.</p>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- PORTFOLIO -->

<section id="portfolio">
  <div class="container">

    <div class="portfolio-heading reveal">
      <div class="section-tag">03 / GALERÍA VISUAL</div>
      <h2 class="section-title">Explorá nuestro <span class="blue">universo.</span></h2>
      <p class="section-description" style="margin:auto">
        Un espacio para mostrar ideas, conceptos y proyectos creativos.
      </p>
    </div>

    <div class="portfolio-grid">

      <article class="portfolio-item reveal">
        <img src="https://images.unsplash.com/photo-1634942536790-2536e7c8f2e4?auto=format&fit=crop&w=800&q=85" alt="Inspiración de diseño gráfico">
        <div class="portfolio-label">
          <h3>Diseño visual</h3>
          <p>CONCEPTOS CREATIVOS</p>
        </div>
      </article>

      <article class="portfolio-item reveal">
        <img src="https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=800&q=85" alt="Diseño tecnológico">
        <div class="portfolio-label">
          <h3>Universo digital</h3>
          <p>TECNOLOGÍA</p>
        </div>
      </article>

      <article class="portfolio-item reveal">
        <img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?auto=format&fit=crop&w=800&q=85" alt="Diseño de identidad">
        <div class="portfolio-label">
          <h3>Identidad de marca</h3>
          <p>BRANDING</p>
        </div>
      </article>

      <article class="portfolio-item reveal">
        <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=800&q=85" alt="Diseño web">
        <div class="portfolio-label">
          <h3>Diseño web</h3>
          <p>EXPERIENCIAS DIGITALES</p>
        </div>
      </article>

      <article class="portfolio-item reveal">
        <img src="https://images.unsplash.com/photo-1559028006-448665bd7c7f?auto=format&fit=crop&w=800&q=85" alt="Diseño creativo">
        <div class="portfolio-label">
          <h3>Creatividad</h3>
          <p>INNOVACIÓN</p>
        </div>
      </article>

      <article class="portfolio-item reveal">
        <img src="https://images.unsplash.com/photo-1558655146-364adaf1fcc9?auto=format&fit=crop&w=800&q=85" alt="Inspiración de diseño">
        <div class="portfolio-label">
          <h3>Diseño gráfico</h3>
          <p>COMUNICACIÓN VISUAL</p>
        </div>
      </article>

    </div>

    <p style="text-align:center;color:#8194AD;font-size:12px;margin-top:25px">
      Las imágenes de esta galería son referencias visuales, no trabajos realizados por NEON STUDIO.
    </p>

  </div>
</section>

<!-- PROCESO -->

<section class="process">
  <div class="container">

    <div class="reveal">
      <div class="section-tag">04 / CÓMO TRABAJAMOS</div>
      <h2 class="section-title">De una idea a un <span class="blue">proyecto.</span></h2>
      <p class="section-description">
        Cada proyecto comienza con una idea y se desarrolla paso a paso.
      </p>
    </div>

    <div class="process-grid">

      <div class="process-card reveal">
        <span>01</span>
        <h3>Nos contás tu idea</h3>
        <p>Conocemos tu proyecto, tus objetivos y lo que necesitás.</p>
      </div>

      <div class="process-card reveal">
        <span>02</span>
        <h3>Planificamos</h3>
        <p>Definimos una propuesta visual y organizamos el trabajo.</p>
      </div>

      <div class="process-card reveal">
        <span>03</span>
        <h3>Diseñamos</h3>
        <p>Desarrollamos la propuesta y revisamos los detalles.</p>
      </div>

      <div class="process-card reveal">
        <span>04</span>
        <h3>Entregamos</h3>
        <p>Compartimos el resultado acordado con vos.</p>
      </div>

    </div>
  </div>
</section>

<!-- LLAMADA A LA ACCIÓN -->

<div class="cta">
  <div class="container reveal">
    <div class="section-tag">TU IDEA PUEDE EMPEZAR HOY</div>
    <h2>¿Tenés un proyecto <span class="cyan">en mente?</span></h2>
    <p>Contanos qué necesitás y empecemos a darle forma.</p>
    <a href="#contacto" class="btn btn-primary" style="margin-top:25px">
      HABLEMOS DE TU PROYECTO →
    </a>
  </div>
</div>

<!-- CONTACTO -->

<section id="contacto">
  <div class="container">

    <div class="reveal">
      <div class="section-tag">05 / CONTACTO</div>
      <h2 class="section-title">Hagamos algo <span class="blue">increíble.</span></h2>
      <p class="section-description">
        Completá el formulario para contarnos qué proyecto tenés en mente.
      </p>
    </div>

    <div class="contact-grid">

      <div class="contact-info reveal">
        <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=900&q=85" alt="Comunicación y trabajo digital">

        <h3>NEON STUDIO</h3>
        <p>
          Ideas que brillan. Diseños que impactan.
          <br><br>
          Diseño gráfico · Diseño web · Creatividad digital.
          <br><br>
          Escribinos y contanos qué querés crear.
        </p>
      </div>

      <form class="contact-form reveal" id="contactForm">

        <h3>Solicitar presupuesto</h3>

        <label for="name">Tu nombre</label>
        <input id="name" type="text" placeholder="Escribí tu nombre" required>

        <label for="email">Tu correo electrónico</label>
        <input id="email" type="email" placeholder="nombre@correo.com" required>

        <label for="service">Servicio que necesitás</label>
        <select id="service" required>
          <option value="">Seleccioná un servicio</option>
          <option>Diseño gráfico</option>
          <option>Diseño web</option>
          <option>Redes sociales</option>
          <option>Identidad visual</option>
          <option>Diseño UI</option>
          <option>Otro</option>
        </select>

        <label for="message">Contanos tu idea</label>
        <textarea id="message" placeholder="Describí brevemente tu proyecto..." required></textarea>

        <button type="submit" class="btn btn-primary">
          CONTINUAR CON SOLICITUD →
        </button>

        <p style="color:#8194AD;font-size:11px;margin-top:14px;line-height:1.6">
          Al continuar, se abrirá el formulario oficial de solicitud de presupuesto.
        </p>

      </form>

    </div>
  </div>
</section>

</main>

<!-- FOOTER -->

<footer>
  <div class="container footer-content">

    <div>
      <a href="#inicio" class="logo">NEON <span>STUDIO</span></a>
      <p>Ideas que brillan. Diseños que impactan.</p>
    </div>

    <div class="socials">
      <a href="#contacto">Contacto</a>
      <a href="#servicios">Servicios</a>
      <a href="#inicio">Inicio ↑</a>
    </div>

    <p>© <span id="year"></span> NEON STUDIO. Todos los derechos reservados.</p>

  </div>
</footer>

<script>
// MENÚ PARA CELULARES

const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", () => {
  navLinks.classList.toggle("open");
  menuBtn.textContent = navLinks.classList.contains("open") ? "✕" : "☰";
});

navLinks.querySelectorAll("a").forEach(link => {
  link.addEventListener("click", () => {
    navLinks.classList.remove("open");
    menuBtn.textContent = "☰";
  });
});

// ANIMACIONES AL DESPLAZARSE

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if(entry.isIntersecting) {
      entry.target.classList.add("visible");
      observer.unobserve(entry.target);
    }
  });
}, {threshold:0.12});

document.querySelectorAll(".reveal").forEach(element => {
  observer.observe(element);
});

// AÑO AUTOMÁTICO

document.getElementById("year").textContent =
  new Date().getFullYear();

// FORMULARIO

const FORM_URL = "https://docs.google.com/forms/d/e/1FAIpQLSdo9IIN2Ob277302lcUeKTPww0VYhT7mLRK2DkMqwXVLtGPMw/viewform?usp=header";

document.getElementById("contactForm").addEventListener("submit", event => {
  event.preventDefault();

  window.open(FORM_URL, "_blank", "noopener");

  alert("Se abrió el formulario oficial de NEON STUDIO. Completalo para enviar tu solicitud.");
});
</script>

</body>
</html>
