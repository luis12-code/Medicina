<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Atención médica profesional, cercana y de calidad. Agenda tu cita en línea.">
  <title>Clínica Vida Sana | Atención médica</title>
  <style>
    :root{--primary:#187c78;--primary-dark:#105d5a;--mint:#eaf6f3;--ink:#203333;--muted:#647574;--white:#fff;--line:#dce9e6;--shadow:0 14px 40px rgba(25,75,70,.10)}
    *{box-sizing:border-box;scroll-behavior:smooth}
    body{margin:0;font-family:Arial,Helvetica,sans-serif;color:var(--ink);line-height:1.6;background:#fbfdfc}
    a{color:inherit;text-decoration:none}
    .container{width:min(1120px,92%);margin:auto}
    header{position:sticky;top:0;z-index:10;background:rgba(255,255,255,.96);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
    .nav{min-height:74px;display:flex;align-items:center;justify-content:space-between;gap:20px}
    .brand{font-size:1.25rem;font-weight:800;color:var(--primary-dark)}
    .brand span{color:#79aaa2}
    nav{display:flex;gap:20px;align-items:center;flex-wrap:wrap}
    nav a{font-size:.9rem;font-weight:700;color:#45605d}
    nav a:hover{color:var(--primary)}
    .btn{display:inline-block;border:0;border-radius:999px;padding:12px 22px;background:var(--primary);color:white;font-weight:700;cursor:pointer;transition:.2s}
    .btn:hover{background:var(--primary-dark);transform:translateY(-1px)}
    .hero{background:linear-gradient(100deg,rgba(12,55,53,.78),rgba(12,55,53,.25)),url('https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&w=1800&q=85') center/cover;min-height:560px;display:flex;align-items:center;color:white}
    .hero-content{max-width:650px;padding:75px 0}
    .eyebrow{font-size:.8rem;text-transform:uppercase;letter-spacing:2px;font-weight:800;color:#bce8df}
    h1{font-size:clamp(2.5rem,6vw,4.5rem);line-height:1.08;margin:14px 0 20px}
    .hero p{font-size:1.12rem;max-width:570px;color:#eef8f5}
    section{padding:78px 0}
    .section-head{text-align:center;max-width:700px;margin:0 auto 38px}
    .section-head h2{font-size:clamp(1.8rem,4vw,2.6rem);margin:0 0 10px;color:var(--primary-dark)}
    .section-head p,.muted{color:var(--muted)}
    .two-col{display:grid;grid-template-columns:1fr 1fr;gap:42px;align-items:center}
    .photo{width:100%;height:360px;object-fit:cover;border-radius:22px;box-shadow:var(--shadow)}
    .soft{background:var(--mint)}
    .cards{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
    .card{background:white;padding:26px;border:1px solid var(--line);border-radius:18px;box-shadow:var(--shadow)}
    .card .symbol{font-size:1.8rem}
    .card h3{margin:10px 0 6px;color:var(--primary-dark)}
    .specialty{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
    .specialty article{padding:22px;background:white;border-radius:16px;border-left:4px solid var(--primary);box-shadow:var(--shadow)}
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
    .gallery img{width:100%;height:230px;object-fit:cover;border-radius:16px}
    .profile{display:flex;gap:24px;align-items:center}
    .profile img{width:190px;height:220px;object-fit:cover;border-radius:18px}
    .socials{display:flex;gap:12px;flex-wrap:wrap;margin-top:18px}
    .socials a{background:var(--mint);color:var(--primary-dark);font-weight:700;padding:10px 16px;border-radius:999px}
    .location{display:grid;grid-template-columns:1fr 1fr;gap:28px;align-items:stretch}
    .map-placeholder{min-height:300px;border-radius:18px;background:linear-gradient(135deg,#d9efea,#f2f8f6);display:grid;place-items:center;text-align:center;padding:25px;color:var(--primary-dark)}
    form{background:white;border:1px solid var(--line);padding:28px;border-radius:20px;box-shadow:var(--shadow)}
    .form-grid{display:grid;grid-template-columns:1fr 1fr;gap:15px}
    label{display:block;font-weight:700;font-size:.9rem;margin-bottom:6px}
    input,select,textarea{width:100%;padding:12px;border:1px solid #cbdcd8;border-radius:10px;font:inherit;background:#fff;color:var(--ink)}
    textarea{resize:vertical;min-height:95px}
    .field{margin-bottom:15px}
    .full{grid-column:1/-1}
    .notice{font-size:.82rem;color:var(--muted);margin-top:12px}
    #confirmation{display:none;margin-top:15px;padding:12px;border-radius:10px;background:var(--mint);color:var(--primary-dark);font-weight:700}
    footer{background:#123e3c;color:#e7f4f1;padding:35px 0;text-align:center}
    footer p{margin:5px}
    @media(max-width:800px){.nav{padding:14px 0;align-items:flex-start;flex-direction:column}nav{gap:12px}.two-col,.location{grid-template-columns:1fr}.cards{grid-template-columns:1fr 1fr}.hero{min-height:480px}.profile{align-items:flex-start}}
    @media(max-width:560px){section{padding:58px 0}.cards,.specialty,.gallery,.form-grid{grid-template-columns:1fr}.gallery img{height:210px}.profile{flex-direction:column}.profile img{width:100%;height:260px}.hero{min-height:440px}}
  </style>
</head>
<body>
<header>
  <div class="container nav">
    <a class="brand" href="#inicio">CLÍNICA <span>Fernandes</span></a>
    <nav aria-label="Navegación principal">
      <a href="#inicio">Inicio</a><a href="#que-es">¿Qué es?</a><a href="#servicios">Servicios</a>
      <a href="#especialidad">Especialidad</a><a href="#galeria">Galería</a><a href="#nosotros">Nosotros</a>
      <a href="#ubicacion">Ubicación</a><a class="btn" href="#agenda">Agendar cita</a>
    </nav>
  </div>
</header>

<main>
  <section class="hero" id="inicio">
    <div class="container hero-content">
      <div class="eyebrow">Tu salud es nuestra prioridad</div>
      <h1>Bienvenidos a Clínica Vida Sana</h1>
      <p>Atención médica profesional, humana y cercana. Estamos aquí para acompañarte en el cuidado de tu salud y la de tu familia.</p>
      <a class="btn" href="#agenda">Solicitar una cita</a>
    </div>
  </section>

  <section id="que-es">
    <div class="container two-col">
      <div>
        <div class="eyebrow" style="color:var(--primary)">Conócenos</div>
        <h2>¿Qué es nuestra práctica médica?</h2>
        <p>Somos un espacio dedicado a brindar servicios de salud con responsabilidad, respeto y calidad. Nuestro objetivo es escuchar a cada paciente, orientar su atención y ofrecer un ambiente cómodo y confiable.</p>
        <p class="muted">La información de esta plantilla debe adaptarse a los servicios y credenciales reales del consultorio.</p>
      </div>
      <img class="photo" src="https://images.unsplash.com/photo-1559839734-2b71ea197ec2?auto=format&fit=crop&w=1000&q=85" alt="Profesional de salud en consulta">
    </div>
  </section>

  <section class="soft">
    <div class="container">
      <div class="section-head"><h2>¿Para qué sirve?</h2><p>Te ayudamos a cuidar tu bienestar mediante orientación, prevención, evaluación y seguimiento médico.</p></div>
      <div class="cards">
        <article class="card"><div class="symbol">🩺</div><h3>Prevención</h3><p class="muted">Controles y orientación para promover hábitos saludables y detectar riesgos oportunamente.</p></article>
        <article class="card"><div class="symbol">❤️</div><h3>Atención</h3><p class="muted">Evaluación de tus necesidades de salud y orientación sobre los siguientes pasos.</p></article>
        <article class="card"><div class="symbol">📋</div><h3>Seguimiento</h3><p class="muted">Acompañamiento de acuerdo con las indicaciones del profesional de salud.</p></article>
      </div>
    </div>
  </section>

  <section id="servicios">
    <div class="container">
      <div class="section-head"><h2>Oferta de servicios</h2><p>Atención pensada para las necesidades de cada paciente.</p></div>
      <div class="cards">
        <article class="card"><div class="symbol">👩‍⚕️</div><h3>Consulta general</h3><p class="muted">Evaluación médica general y orientación inicial.</p></article>
        <article class="card"><div class="symbol">🔬</div><h3>Especialidades</h3><p class="muted">[Añadir especialidades disponibles en el consultorio].</p></article>
        <article class="card"><div class="symbol">🧪</div><h3>Diagnóstico</h3><p class="muted">[Añadir procedimientos o pruebas que realmente se realizan].</p></article>
      </div>
    </div>
  </section>

  <section class="soft" id="especialidad">
    <div class="container two-col">
      <div>
        <div class="eyebrow" style="color:var(--primary)">Atención especializada</div>
        <h2>De nuestra especialidad</h2>
        <p>En <strong>[Nombre de la especialidad]</strong> brindamos atención enfocada en [describir brevemente el área médica, los pacientes atendidos y los servicios principales].</p>
        <p class="muted">Incluye aquí la formación, experiencia y enfoque profesional verificables.</p>
      </div>
      <div class="specialty">
        <article><h3>Experiencia</h3><p class="muted">[Años de experiencia o práctica profesional].</p></article>
        <article><h3>Formación</h3><p class="muted">[Universidad, títulos y cursos relevantes].</p></article>
        <article><h3>Enfoque</h3><p class="muted">Atención respetuosa y centrada en el paciente.</p></article>
        <article><h3>Compromiso</h3><p class="muted">Información clara y seguimiento responsable.</p></article>
      </div>
    </div>
  </section>

  <section id="galeria">
    <div class="container">
      <div class="section-head"><h2>Galería</h2><p>Conoce nuestros espacios y actividades informativas.</p></div>
      <div class="gallery">
        <img src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=700&q=85" alt="Ambiente de consultorio">
        <img src="https://images.unsplash.com/photo-1579684385127-1ef15d508118?auto=format&fit=crop&w=700&q=85" alt="Profesional de salud trabajando">
        <img src="https://images.unsplash.com/photo-1584982751601-97dcc096659c?auto=format&fit=crop&w=700&q=85" alt="Equipo médico">
      </div>
      <p class="notice">Reemplaza estas imágenes de ejemplo por fotografías propias autorizadas. No publiques imágenes de pacientes sin su consentimiento.</p>
    </div>
  </section>

  <section class="soft" id="nosotros">
    <div class="container">
      <div class="section-head"><h2>Sobre nosotros</h2><p>Conoce quiénes somos y qué nos inspira a cuidar de tu salud.</p></div>
      <div class="profile">
        <img src="https://images.unsplash.com/photo-1612349317150-e413f6a5b16d?auto=format&fit=crop&w=600&q=85" alt="Retrato de profesional médico">
        <div>
          <h3>[Nombre del médico o responsable]</h3>
          <p><strong>[Título y especialidad]</strong></p>
          <p class="muted">[Escribe una breve reseña de la historia del consultorio, formación académica, experiencia, certificaciones y motivación profesional. Incluye únicamente credenciales reales.]</p>
          <div class="socials">
            <a href="https://www.tiktok.com/" target="_blank" rel="noopener">TikTok</a>
            <a href="https://www.instagram.com/" target="_blank" rel="noopener">Instagram</a>
            <a href="https://www.facebook.com/" target="_blank" rel="noopener">Facebook</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="ubicacion">
    <div class="container">
      <div class="section-head"><h2>¿Dónde estamos?</h2><p>Visítanos o contáctanos para recibir indicaciones.</p></div>
      <div class="location">
        <div>
          <h3>Dirección del consultorio</h3>
          <p class="muted">[Calle, número, zona, ciudad y referencias].</p>
          <p><strong>Teléfono:</strong> [Número de contacto]</p>
          <p><strong>Horario:</strong> [Días y horarios de atención]</p>
          <a class="btn" href="https://www.google.com/maps" target="_blank" rel="noopener">Abrir Google Maps</a>
        </div>
        <div class="map-placeholder"><div><div style="font-size:2.5rem">📍</div><strong>Mapa de ubicación</strong><p>Agrega aquí el mapa de Google Maps con la dirección exacta del consultorio.</p></div></div>
      </div>
    </div>
  </section>

  <section class="soft" id="agenda">
    <div class="container">
      <div class="section-head"><h2>Agenda tu ficha médica</h2><p>Completa tus datos y solicita una fecha para tu consulta.</p></div>
      <form id="appointmentForm">
        <div class="form-grid">
          <div class="field"><label for="nombre">Nombre completo</label><input id="nombre" name="nombre" required placeholder="Tu nombre"></div>
          <div class="field"><label for="telefono">Teléfono</label><input id="telefono" name="telefono" type="tel" required placeholder="Tu número de contacto"></div>
          <div class="field"><label for="servicio">Servicio</label><select id="servicio" name="servicio" required><option value="">Selecciona un servicio</option><option>Consulta general</option><option>Especialidad</option><option>Procedimiento diagnóstico</option></select></div>
          <div class="field"><label for="fecha">Fecha solicitada</label><input id="fecha" name="fecha" type="date" required></div>
          <div class="field full"><label for="mensaje">Motivo de consulta (opcional)</label><textarea id="mensaje" name="mensaje" placeholder="Escribe un breve motivo. Evita incluir información médica sensible."></textarea></div>
        </div>
        <button class="btn" type="submit">Enviar solicitud</button>
        <div id="confirmation" role="status"></div>
        <p class="notice">Aviso: esta es una demostración visual. El formulario no guarda ni envía citas a una clínica. Para recibir reservas reales, debe conectarse a un correo, WhatsApp o sistema de agenda con almacenamiento seguro. La solicitud no confirma la cita hasta que el consultorio la responda.</p>
      </form>
    </div>
  </section>
</main>

<footer>
  <div class="container">
    <strong>CLÍNICA VIDA SANA</strong>
    <p>Atención profesional, cercana y responsable.</p>
    <p>© <span id="year"></span> Clínica Vida Sana. Todos los derechos reservados.</p>
  </div>
</footer>
<script>
  document.getElementById('year').textContent = new Date().getFullYear();
  const dateInput = document.getElementById('fecha');
  const today = new Date();
  dateInput.min = new Date(today.getTime() - today.getTimezoneOffset()*60000).toISOString().slice(0,10);
  document.getElementById('appointmentForm').addEventListener('submit', function(e){
    e.preventDefault();
    const name = document.getElementById('nombre').value.trim();
    const date = document.getElementById('fecha').value;
    const service = document.getElementById('servicio').value;
    const confirmation = document.getElementById('confirmation');
    confirmation.style.display = 'block';
    confirmation.textContent = `Gracias, ${name}. Tu solicitud de ${service.toLowerCase()} para el ${date} quedó validada en esta demostración. Recuerda: la cita aún no fue enviada ni confirmada por el consultorio.`;
    this.reset();
  });
</script>
</body>
</html>
