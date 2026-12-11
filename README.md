
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Atención médica profesional, cercana y de calidad. Agenda tu cita en línea.">
  <title>Clínica Fernández | Atención médica</title>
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
    <a class="brand" href="#inicio">CLÍNICA <span>FERNÁNDEZ</span></a>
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
      <h1>Bienvenidos a Clínica Fernández</h1>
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
        <article class="card"><div class="symbol">👩‍⚕️</div><h3>Consulta general</h3><p class="muted"> Atención primaria integral para adultos y familias, enfocada en el control preventivo y manejo de afecciones comunes.</p></article>
        <article class="card"><div class="symbol">🔬</div><h3>Especialidades</h3><p class="muted">  Atención especializada de alta precisión Cirugía cardiovascular</p></article>
        <article class="card"><div class="symbol">🧪</div><h3>Diagnóstico</h3><p class="muted">Estudios ambulatorios rápidos y seguros realizados directamente en nuestro consultorio para resultados inmediatos.</p></article>
      </div>
    </div>
  </section>

  <section class="soft" id="especialidad">
    <div class="container two-col">
      <div>
        <div class="eyebrow" style="color:var(--primary)">Especialidad médica</div>
        <h2>Cirugía cardiovascular</h2>
        <p>La cirugía cardiovascular es el área de la medicina dedicada a la evaluación y al tratamiento quirúrgico de determinadas enfermedades del corazón y de los grandes vasos sanguíneos.</p>
        <p>Su atención requiere una valoración médica individualizada, estudios especializados y un seguimiento coordinado antes y después de cada procedimiento.</p>
        <p class="muted">La indicación de una cirugía depende del diagnóstico y de la evaluación realizada por el equipo médico especialista.</p>
      </div>
      <div class="specialty">
        <article><h3>Evaluación cardiovascular</h3><p class="muted">Valoración clínica y orientación sobre los estudios necesarios según cada caso.</p></article>
        <article><h3>Enfermedades del corazón</h3><p class="muted">Información y orientación sobre afecciones cardíacas que pueden requerir valoración quirúrgica.</p></article>
        <article><h3>Cirugía de grandes vasos</h3><p class="muted">Atención especializada de determinadas enfermedades de la aorta y otros vasos principales.</p></article>
        <article><h3>Seguimiento médico</h3><p class="muted">Control y acompañamiento clínico de acuerdo con las indicaciones del equipo tratante.</p></article>
      </div>
    </div>
  </section>
<section id="galeria">
  <div class="container">
    <div class="section-head">
      <h2>Galería</h2>
      <p>Conoce nuestros espacios y actividades informativas.</p>
    </div>
    <div class="gallery">
    <img src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=700&q=85" alt="Ambiente de consultorio">
    <img src="https://images.unsplash.com/photo-1579684385127-1ef15d508118?auto=format&fit=crop&w=700&q=85" alt="Profesional de salud trabajando">
    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRhUbPed5acruEp6L0BweWGWaV5YMLcEUTaw6Z_EQ-sdJUPxoKNasPw_Y9e&s=10" alt="Equipo médico">
    <iframe
        src="https://www.youtube.com/embed/988wyM_POWc"
        title="Video informativo"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        allowfullscreen>
    </iframe>
    <img src="https://media.istockphoto.com/id/2191192404/es/foto/vestidos-con-equipo-de-protecci%C3%B3n-completo-diversos-cirujanos-y-enfermeras-se-coordinan-como.jpg?s=612x612&w=0&k=20&c=J59_M-2YZL8ZgjGaLZsv6qNwrUV6oH92Al2E4tZ5j-Q=" alt="Equipo médico">
    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRdp27rPmwmeDCZSelyqn8QHdfg6Y4G4X057YS0hO50t0lrGwNc7ePFgKdz&s=10" alt="Equipo médico">

</div>
    <p class="notice">.</p>

  </div>
</section>
  <section class="soft" id="nosotros">
    <div class="container">
      <div class="section-head"><h2>Sobre nosotros</h2><p>Conoce quiénes somos y qué nos inspira a cuidar de tu salud.</p></div>
      <div class="profile">
        <img src="https://png.pngtree.com/png-vector/20250621/ourmid/pngtree-cute-cartoon-of-a-female-doctor-in-lab-coat-with-stethoscope-png-image_16568073.png?auto=format&fit=crop&w=600&q=85" alt="Retrato de profesional médico">
        <div>
          <h3>Dra. Delina Fernandez Choque</h3>
          <p><strong>Área de interés: Cirugía cardiovascular</strong></p>
          <p class="muted">Perfil profesional dedicado al área cardiovascular..</p>
          <p><strong>Formacion Academica</strong></p>
          <p class="muted">
Doctora en Medicina y Cirugía – Universidad Mayor (Graduado con Honores). Especialidad en Medicina Clínica y Diagnóstico..</p>
          <p><strong>Experiencia Clinica</strong></p>
          <p class="muted">Más de 12 años de experiencia en consulta externa, atención hospitalaria y manejo de enfermedades crónicas..</p>
          <p><strong>Credenciales y Menbresias</strong></p>
          <p class="muted">Colegio Médico Nacional • Sociedad de Medicina Interna • </p>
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
          <p class="muted">Calle Venezuela, German Urquidi 00725.</p>
          <p><strong>Teléfono:</strong> +59167523211</p>
          <p><strong>Horario:</strong> Lunes a Viernes: 08:30 – 12:30 y 15:00 – 19:30</p>
          <a class="btn" href="https://www.google.com/maps" target="_blank" rel="noopener">Abrir Google Maps</a>
        </div>

  <div class="lg:col-span-7 rounded-3xl overflow-hidden shadow-sm border border-slate-200 min-h-[340px] relative bg-slate-200">
                    <iframe 
                        title="Mapa de ubicación de la clínica"
                        class="w-full h-full min-h-[340px] border-0"
                        loading="lazy"
                        src="https://www.openstreetmap.org/export/embed.html?bbox=-66.1700%2C-17.4000%2C-66.1300%2C-17.3700&amp;layer=mapnik&amp;marker=-17.385611%2C-66.148611">
                    </iframe>
                    <div class="absolute bottom-3 left-3 bg-white/95 backdrop-blur px-3.5 py-2 rounded-xl shadow text-xs font-semibold text-slate-700 flex items-center gap-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-medical-600"></span>
    <div class="absolute bottom-3 left-3 bg-white/95 backdrop-blur px-3.5 py-2 rounded-xl shadow text-xs font-semibold text-slate-700 flex items-center gap-2">
        <span class="w-2.5 h-2.5 rounded-full bg-medical-600"></span>
        <span>Consultorio Médico • Acceso con Ascensor</span>
    </div>
</div> 
      </div>
    </div>
  </section>
<!-- ==================== AGENDA DE FICHAS AUTOMÁTICO ==================== -->
<section class="soft" id="agenda">

  <style>
    .agenda-badge {
      display: inline-block;
      padding: 7px 15px;
      border-radius: 30px;
      background: #e0f2fe;
      color: #0369a1;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 1px;
      margin-bottom: 15px;
    }

    .agenda-card {
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      background: white;
      border-radius: 25px;
      overflow: hidden;
      border: 1px solid #e2e8f0;
      box-shadow: 0 15px 40px rgba(15,23,42,.08);
    }

    .agenda-form {
      padding: 35px;
    }

    .agenda-form h3 {
      font-size: 20px;
      margin-bottom: 25px;
      padding-bottom: 15px;
      border-bottom: 1px solid #e2e8f0;
      color: #0f172a;
    }

    .agenda-form .form-grid {
      display: grid;
      grid-template-columns: repeat(2,1fr);
      gap: 18px;
    }

    .agenda-form .field.full {
      grid-column: 1 / -1;
    }

    .agenda-form .field label {
      display: block;
      font-size: 12px;
      font-weight: 700;
      margin-bottom: 8px;
      color: #334155;
    }

    .agenda-form input,
    .agenda-form select,
    .agenda-form textarea {
      width: 100%;
      padding: 13px 14px;
      border: 1px solid #cbd5e1;
      border-radius: 11px;
      background: white;
      font: inherit;
      font-size: 14px;
      outline: none;
      transition: .2s;
      box-sizing: border-box;
    }

    .agenda-form input:focus,
    .agenda-form select:focus,
    .agenda-form textarea:focus {
      border-color: #0891b2;
      box-shadow: 0 0 0 3px rgba(8,145,178,.12);
    }

    .agenda-submit {
      width: 100%;
      margin-top: 22px;
      padding: 15px;
      justify-content: center;
      font-weight: 800;
      cursor: pointer;
    }

    .ticket-panel {
      background: #0f172a;
      color: white;
      padding: 35px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .ticket-label {
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 1px;
      color: #67e8f9;
    }

    .ticket-panel h3 {
      font-size: 22px;
      margin: 8px 0 20px;
    }

    .ticket-placeholder {
      padding: 30px 20px;
      text-align: center;
      border: 1px dashed rgba(255,255,255,.3);
      border-radius: 18px;
      background: rgba(255,255,255,.04);
    }

    .ticket-icon {
      font-size: 35px;
      margin-bottom: 15px;
    }

    .ticket-placeholder p {
      font-size: 13px;
      color: #cbd5e1;
      line-height: 1.7;
    }

    .ticket-result {
      background: white;
      color: #0f172a;
      border-radius: 18px;
      padding: 22px;
      margin: 15px 0;
    }

    .ticket-result[hidden] {
      display: none !important;
    }

    .ticket-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 15px;
      border-bottom: 1px dashed #cbd5e1;
    }

    .ticket-header span {
      color: #0891b2;
      font-size: 10px;
      font-weight: 800;
    }

    .ticket-header h2 {
      font-size: 27px;
      margin-top: 5px;
    }

    .ticket-check {
      background: #cffafe;
      color: #0e7490;
      width: 40px;
      height: 40px;
      display: grid;
      place-items: center;
      border-radius: 12px;
      font-size: 22px;
    }

    .ticket-details {
      display: grid;
      gap: 13px;
      padding: 18px 0;
    }

    .ticket-details div {
      display: flex;
      justify-content: space-between;
      gap: 10px;
      font-size: 12px;
    }

    .ticket-details span {
      color: #64748b;
    }

    .ticket-details strong {
      text-align: right;
      overflow-wrap: anywhere;
    }

    .copy-ticket {
      width: 100%;
      background: #0f172a;
      color: white;
      border: none;
      padding: 12px;
      border-radius: 10px;
      font-weight: 700;
      cursor: pointer;
    }

    .copy-feedback {
      text-align: center;
      color: #059669;
      font-size: 12px;
      margin-top: 12px;
    }

    .ticket-footer {
      border-top: 1px solid rgba(255,255,255,.15);
      padding-top: 18px;
      margin-top: 20px;
    }

    .ticket-footer p {
      font-size: 11px;
      color: #94a3b8;
      margin: 7px 0;
    }

    @media(max-width:800px) {
      .agenda-card {
        grid-template-columns: 1fr;
      }
    }

    @media(max-width:500px) {
      .agenda-form,
      .ticket-panel {
        padding: 22px;
      }

      .agenda-form .form-grid {
        grid-template-columns: 1fr;
      }

      .agenda-form .field.full {
        grid-column: auto;
      }
    }
  </style>

  <div class="container">
    <div class="section-head">
      <span class="agenda-badge"></span>
      <h2>Agenda de Fichas Automático</h2>
      <p>Selecciona el servicio, elige la fecha y hora de tu preferencia y obtén tu <strong>ficha digital de atención al instante</strong>.</p>
    </div>
    <div class="agenda-card">
      <!-- FORMULARIO -->
      <form id="appointmentForm" class="agenda-form">
        <h3>1. Completa los datos de tu cita</h3>
        <div class="form-grid">
          <div class="field">
            <label for="nombre">Nombre completo *</label>
            <input id="nombre" name="nombre" required placeholder="Ej. María Gómez">
          </div>
          <div class="field">
            <label for="telefono">Teléfono / WhatsApp *</label>
            <input id="telefono" name="telefono" type="tel" required placeholder="Ej. +591 70000000">
          </div>
          <div class="field full">
            <label for="servicio">Servicio / Especialidad *</label>
            <select id="servicio" name="servicio" required>
              <option value="">Selecciona un servicio</option>
              <option>Consulta Médica General</option>
              <option>Consulta de Especialidad</option>
              <option>Procedimiento Diagnóstico</option>
              <option>Chequeo Preventivo Completo</option>
            </select>
          </div>
          <div class="field">
            <label for="fecha">Fecha deseada *</label>
            <input id="fecha" name="fecha" type="date" required>
          </div>
          <div class="field">
            <label for="hora">Horario disponible *</label>
            <select id="hora" name="hora" required>
              <option value="">Selecciona un horario</option>
              <option>09:00 AM (Turno Mañana)</option>
              <option>10:30 AM (Turno Mañana)</option>
              <option>11:30 AM (Turno Mañana)</option>
              <option>03:30 PM (Turno Tarde)</option>
              <option>05:00 PM (Turno Tarde)</option>
              <option>06:30 PM (Turno Tarde)</option>
            </select>
          </div>
          <div class="field full">
            <label for="mensaje">Motivo de consulta (opcional)</label>
            <textarea id="mensaje" name="mensaje" rows="3" placeholder="Escribe un breve motivo de consulta..."></textarea>
          </div>
        </div>
        <button class="btn agenda-submit" type="submit">
          🎟 Generar Ficha Automática
        </button>
        <div id="confirmation" role="status"></div>
      </form>
      <!-- COMPROBANTE DIGITAL -->
      <div class="ticket-panel">
        <div>
          <span class="ticket-label">COMPROBANTE DIGITAL</span>
          <h3>Tu Ficha de Atención</h3>
          <div id="ticket-placeholder" class="ticket-placeholder">
            <div class="ticket-icon">🧾</div>
            <p>Completa el formulario para emitir automáticamente tu número de ficha y código de reserva.</p>
          </div>
          <div id="ticket-result" class="ticket-result" hidden>
            <div class="ticket-header">
              <div>
                <span>FICHA GENERADA</span>
                <h2 id="ticket-code">F-001</h2>
              </div>
              <div class="ticket-check">✓</div>
            </div>
            <div class="ticket-details">
              <div><span>Paciente:</span><strong id="ticket-name">-</strong></div>
              <div><span>Servicio:</span><strong id="ticket-service">-</strong></div>
              <div><span>Fecha:</span><strong id="ticket-date">-</strong></div>
              <div><span>Horario:</span><strong id="ticket-time">-</strong></div>
              <div><span>Contacto:</span><strong id="ticket-phone">-</strong></div>
            </div>
            <button type="button" id="copyTicket" class="copy-ticket">
              📋 Copiar Ficha
            </button>
            <p id="copy-feedback" class="copy-feedback" hidden>
              ¡Datos de la ficha copiados!
            </p>
          </div>
        </div>
        <div class="ticket-footer">
          <p>ⓘ Presenta tu código 10 minutos antes de tu hora.</p>
          <p>🔒 Tus datos son confidenciales y de uso médico.</p>
        </div>
      </div>
    </div>
  </div>

  <script>
    (function() {

      const appointmentForm = document.getElementById("appointmentForm");
      const ticketPlaceholder = document.getElementById("ticket-placeholder");
      const ticketResult = document.getElementById("ticket-result");

      let ticketCounter = Number(localStorage.getItem("ticketCounter") || 0);

      const fechaInput = document.getElementById("fecha");

      const today = new Date();
      const localToday = new Date(
        today.getTime() - today.getTimezoneOffset() * 60000
      ).toISOString().split("T")[0];

      fechaInput.min = localToday;

      let generatedTicket = null;

      appointmentForm.addEventListener("submit", function(e) {
        e.preventDefault();

        if (!appointmentForm.reportValidity()) return;

        const nombre = document.getElementById("nombre").value.trim();
        const telefono = document.getElementById("telefono").value.trim();
        const servicio = document.getElementById("servicio").value;
        const fecha = document.getElementById("fecha").value;
        const hora = document.getElementById("hora").value;
        const mensaje = document.getElementById("mensaje").value.trim();

        if (fecha < localToday) {
          alert("Selecciona una fecha válida.");
          return;
        }

        ticketCounter++;
        localStorage.setItem("ticketCounter", ticketCounter);

        const codigo = "F-" + String(ticketCounter).padStart(3, "0");

        generatedTicket = {
          codigo,
          nombre,
          telefono,
          servicio,
          fecha,
          hora,
          mensaje
        };

        document.getElementById("ticket-code").textContent = codigo;
        document.getElementById("ticket-name").textContent = nombre;
        document.getElementById("ticket-service").textContent = servicio;
        document.getElementById("ticket-date").textContent = fecha;
        document.getElementById("ticket-time").textContent = hora;
        document.getElementById("ticket-phone").textContent = telefono;

        ticketPlaceholder.hidden = true;
        ticketResult.hidden = false;

        document.getElementById("confirmation").textContent =
          "¡Ficha generada correctamente!";

        document.getElementById("copy-feedback").hidden = true;

        appointmentForm.reset();

        ticketResult.scrollIntoView({
          behavior: "smooth",
          block: "nearest"
        });
      });

      document.getElementById("copyTicket").addEventListener("click", async function() {

        if (!generatedTicket) return;

        const t = generatedTicket;

        const contenido =
`FICHA DE ATENCIÓN: ${t.codigo}
Paciente: ${t.nombre}
Teléfono: ${t.telefono}
Servicio: ${t.servicio}
Fecha: ${t.fecha}
Horario: ${t.hora}`;

        try {
          await navigator.clipboard.writeText(contenido);
          document.getElementById("copy-feedback").hidden = false;
        } catch (error) {
          alert("No se pudo copiar. Intenta desde una conexión segura HTTPS.");
        }

      });

    })();
  </script>

</section>

</main>

<footer>
  <div class="container">
    <strong>CLÍNICA FERNANDEZ</strong>
    <p>Atención profesional, cercana y responsable.</p>
    <p>© <span id="year"></span> Clínica Fernandez. Todos los derechos reservados.</p>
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
