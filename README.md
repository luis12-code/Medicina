<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Clínica Salud Integral | Atención Médica Profesional</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome para iconos médicos y redes sociales -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        medical: {
                            50: '#f0fdfa',
                            100: '#ccfbf1',
                            200: '#99f6e4',
                            500: '#14b8a6',
                            600: '#0d9488',
                            700: '#0f766e',
                            800: '#115e59',
                            900: '#134e4a',
                        },
                        skysoft: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            600: '#0284c7',
                            900: '#0c4a6e',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-700 font-sans antialiased selection:bg-medical-100 selection:text-medical-900">
    <!-- ==================== 1. NAVEGACIÓN SUPERIOR FIJA ==================== -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm transition-all">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Logo de la práctica -->
                <a href="#inicio" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-medical-500 to-skysoft-600 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
                        <i class="fa-solid fa-heart-pulse text-xl"></i>
                    </div>
                    <div>
                        <span class="font-heading font-bold text-lg sm:text-xl text-slate-800 block leading-tight">Salud Integral</span>
                        <span class="text-xs text-medical-600 font-medium block">Centro Médico Especializado</span>
                    </div>
                </a>
                <!-- Menú Desktop -->
                <nav class="hidden lg:flex items-center gap-6 text-sm font-medium text-slate-600">
                    <a href="#inicio" class="hover:text-medical-600 transition-colors">Inicio</a>
                    <a href="#que-es" class="hover:text-medical-600 transition-colors">¿Qué es?</a>
                    <a href="#para-que-sirve" class="hover:text-medical-600 transition-colors">¿Para qué sirve?</a>
                    <a href="#servicios" class="hover:text-medical-600 transition-colors">Servicios</a>
                    <a href="#especialidad" class="hover:text-medical-600 transition-colors">Especialidad</a>
                    <a href="#galeria" class="hover:text-medical-600 transition-colors">Galería</a>
                    <a href="#ubicacion" class="hover:text-medical-600 transition-colors">Ubicación</a>
                    <a href="#sobre-nosotros" class="hover:text-medical-600 transition-colors">Sobre Nosotros</a>
                </nav>
                <!-- Botón CTA Desktop & Botón Menú Móvil -->
                <div class="flex items-center gap-3">
                    <a href="#agenda" class="hidden sm:inline-flex items-center gap-2 bg-medical-600 hover:bg-medical-700 text-white text-sm font-semibold px-5 py-2.5 rounded-xl shadow-sm hover:shadow transition-all">
                        <i class="fa-regular fa-calendar-check"></i>
                        <span>Agendar Ficha</span>
                    </a>
                    <button id="mobile-menu-btn" aria-label="Abrir menú" class="lg:hidden p-2.5 rounded-xl text-slate-600 hover:bg-slate-100 focus:outline-none">
                        <i class="fa-solid fa-bars text-xl"></i>
                    </button>
                </div>
            </div>
        </div>
        <!-- Menú Desplegable Móvil -->
        <div id="mobile-menu" class="hidden lg:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-2 shadow-lg">
            <a href="#inicio" class="mobile-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-medical-50 hover:text-medical-700">Inicio</a>
            <a href="#que-es" class="mobile-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-medical-50 hover:text-medical-700">¿Qué es?</a>
            <a href="#para-que-sirve" class="mobile-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-medical-50 hover:text-medical-700">¿Para qué sirve?</a>
            <a href="#servicios" class="mobile-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-medical-50 hover:text-medical-700">Oferta de Servicios</a>
            <a href="#especialidad" class="mobile-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-medical-50 hover:text-medical-700">De tu Especialidad</a>
            <a href="#galeria" class="mobile-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-medical-50 hover:text-medical-700">Galería</a>
            <a href="#ubicacion" class="mobile-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-medical-50 hover:text-medical-700">Ubicación</a>
            <a href="#sobre-nosotros" class="mobile-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-medical-50 hover:text-medical-700">Sobre Nosotros</a>
            <div class="pt-2">
                <a href="#agenda" class="mobile-link w-full flex justify-center items-center gap-2 bg-medical-600 text-white font-semibold px-5 py-3 rounded-xl shadow">
                    <i class="fa-regular fa-calendar-check"></i>
                    <span>Agenda de Fichas Automático</span>
                </a>
            </div>
        </div>
    </header>
    <!-- ==================== 2. INICIO (HERO SECTION) ==================== -->
    <section id="inicio" class="pt-28 pb-16 md:pt-36 md:pb-24 bg-gradient-to-br from-skysoft-50 via-white to-medical-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <!-- Texto Principal -->
                <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                    <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-medical-100/80 text-medical-800 text-xs sm:text-sm font-semibold">
                        <span class="w-2 h-2 rounded-full bg-medical-600 animate-pulse"></span>
                        <span>Atención Médica Humana y Especializada</span>
                    </div>
                    <h1 class="font-heading font-extrabold text-3xl sm:text-4xl md:text-5xl text-slate-900 leading-tight">
                        Bienvenidos a <span class="text-transparent bg-clip-text bg-gradient-to-r from-medical-600 to-skysoft-600">[Clínica Salud Integral]</span>
                    </h1>
                    <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl mx-auto lg:mx-0">
                        Comprometidos con tu bienestar y el de tu familia. Ofrecemos atención médica personalizada, diagnósticos precisos y un acompañamiento cálido donde cada paciente es nuestra máxima prioridad.
                    </p>
                    <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start pt-2">
                        <a href="#agenda" class="inline-flex items-center justify-center gap-2.5 bg-medical-600 hover:bg-medical-700 text-white font-semibold px-7 py-4 rounded-2xl shadow-lg shadow-medical-600/20 hover:-translate-y-0.5 transition-all">
                            <i class="fa-solid fa-ticket"></i>
                            <span>Sacar Ficha en Línea</span>
                        </a>
                        <a href="#servicios" class="inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-50 text-slate-700 font-semibold px-7 py-4 rounded-2xl border border-slate-200 shadow-sm transition-all">
                            <span>Conocer Servicios</span>
                            <i class="fa-solid fa-arrow-down text-sm text-medical-600"></i>
                        </a>
                    </div>
                    <!-- Indicadores rápidos de confianza -->
                    <div class="grid grid-cols-3 gap-4 pt-6 border-t border-slate-200/70 max-w-lg mx-auto lg:mx-0">
                        <div>
                            <p class="font-heading font-bold text-2xl text-slate-900">+12</p>
                            <p class="text-xs text-slate-500">Años de experiencia</p>
                        </div>
                        <div>
                            <p class="font-heading font-bold text-2xl text-medical-600">100%</p>
                            <p class="text-xs text-slate-500">Atención personalizada</p>
                        </div>
                        <div>
                            <p class="font-heading font-bold text-2xl text-slate-900">24/7</p>
                            <p class="text-xs text-slate-500">Reserva de fichas</p>
                        </div>
                    </div>
                </div>
                <!-- Imagen / Ilustración Hero -->
                <div class="lg:col-span-5 relative">
                    <div class="relative rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-white">
                        <img 
                            src="https://images.unsplash.com/photo-1631217868264-e5b90bb7e133?auto=format&fit=crop&w=800&q=80" 
                            alt="Consulta médica amigable y profesional" 
                            class="w-full h-[360px] sm:h-[420px] object-cover"
                            onerror="this.src='https://placehold.co/800x600/e0f2fe/0f766e?text=Clinica+Salud+Integral'">
                        <!-- Tarjeta flotante informativa -->
                        <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-md p-4 rounded-2xl shadow-lg border border-slate-100 flex items-center gap-4">
                            <div class="w-12 h-12 rounded-xl bg-medical-100 text-medical-700 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-user-doctor text-xl"></i>
                            </div>
                            <div>
                                <p class="font-heading font-bold text-sm text-slate-900">Consulta sin largas esperas</p>
                                <p class="text-xs text-slate-500">Programa tu ficha automática en menos de 1 minuto.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 3. ¿QUÉ ES? ==================== -->
    <section id="que-es" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <div class="order-2 lg:order-1">
                    <div class="grid grid-cols-2 gap-4">
                        <img 
                            src="https://images.unsplash.com/photo-1579684385127-1ef15d508118?auto=format&fit=crop&w=600&q=80" 
                            alt="Equipo médico moderno" 
                            class="rounded-2xl shadow-md w-full h-56 object-cover"
                            onerror="this.src='https://placehold.co/600x400/ccfbf1/0f766e?text=Atencion+Cercana'">
                        <img 
                            src="https://images.unsplash.com/photo-1581056771107-24ca5f033842?auto=format&fit=crop&w=600&q=80" 
                            alt="Cuidado al paciente" 
                            class="rounded-2xl shadow-md w-full h-56 object-cover mt-6"
                            onerror="this.src='https://placehold.co/600x400/e0f2fe/0284c7?text=Tecnologia+Medica'">
                    </div>
                </div>
                <div class="order-1 lg:order-2 space-y-5">
                    <span class="text-medical-600 font-semibold text-sm uppercase tracking-wider">Conoce nuestra práctica</span>
                    <h2 class="font-heading font-bold text-3xl sm:text-4xl text-slate-900">¿Qué es nuestra práctica médica?</h2>
                    <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                        Somos un espacio de salud diseñado para brindar <strong>atención médica integral, ética y accesible</strong> a nuestra comunidad. Combinamos la calidez humana de la consulta tradicional con herramientas modernas de diagnóstico y gestión.
                    </p>
                    <p class="text-slate-600 leading-relaxed">
                        Entendemos que acudir al médico puede generar inquietud; por ello, cada paciente recibe una escucha activa, explicaciones claras sin tecnicismos innecesarios y un seguimiento continuo de su evolución.
                    </p>
                    <ul class="space-y-3 pt-2">
                        <li class="flex items-center gap-3 text-slate-700 font-medium">
                            <span class="w-6 h-6 rounded-full bg-medical-100 text-medical-700 flex items-center justify-center text-xs"><i class="fa-solid fa-check"></i></span>
                            <span>Entorno cómodo, limpio y pensado para tu tranquilidad.</span>
                        </li>
                        <li class="flex items-center gap-3 text-slate-700 font-medium">
                            <span class="w-6 h-6 rounded-full bg-medical-100 text-medical-700 flex items-center justify-center text-xs"><i class="fa-solid fa-check"></i></span>
                            <span>Protocolos médicos basados en evidencia científica actualizada.</span>
                        </li>
                        <li class="flex items-center gap-3 text-slate-700 font-medium">
                            <span class="w-6 h-6 rounded-full bg-medical-100 text-medical-700 flex items-center justify-center text-xs"><i class="fa-solid fa-check"></i></span>
                            <span>Compromiso real con la salud preventiva de nuestra comunidad.</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 4. ¿PARA QUÉ SIRVE? ==================== -->
    <section id="para-que-sirve" class="py-20 bg-slate-50 border-y border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-14 space-y-3">
                <span class="text-medical-600 font-semibold text-sm uppercase tracking-wider">Beneficios para tu salud</span>
                <h2 class="font-heading font-bold text-3xl sm:text-4xl text-slate-900">¿Para qué sirve acudir a nuestra consulta?</h2>
                <p class="text-slate-600 text-base sm:text-lg">
                    Nuestro enfoque no solo trata síntomas, sino que busca mejorar tu calidad de vida a corto y largo plazo mediante pilares fundamentales.
                </p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Tarjeta 1 -->
                <div class="bg-white p-7 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md hover:-translate-y-1 transition-all">
                    <div class="w-14 h-14 rounded-2xl bg-medical-50 text-medical-600 flex items-center justify-center text-2xl mb-5">
                        <i class="fa-solid fa-shield-heart"></i>
                    </div>
                    <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">Prevención Oportuna</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Identificamos factores de riesgo antes de que se conviertan en enfermedades crónicas mediante chequeos periódicos.
                    </p>
                </div>
                <!-- Tarjeta 2 -->
                <div class="bg-white p-7 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md hover:-translate-y-1 transition-all">
                    <div class="w-14 h-14 rounded-2xl bg-skysoft-50 text-skysoft-600 flex items-center justify-center text-2xl mb-5">
                        <i class="fa-solid fa-magnifying-glass-chart"></i>
                    </div>
                    <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">Diagnóstico Certero</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Evaluación clínica minuciosa apoyada en estudios diagnósticos para darte respuestas claras y confiables.
                    </p>
                </div>
                <!-- Tarjeta 3 -->
                <div class="bg-white p-7 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md hover:-translate-y-1 transition-all">
                    <div class="w-14 h-14 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center text-2xl mb-5">
                        <i class="fa-solid fa-notes-medical"></i>
                    </div>
                    <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">Tratamiento a Medida</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Planes terapéuticos personalizados adaptados a tu estilo de vida, edad y necesidades específicas.
                    </p>
                </div>
                <!-- Tarjeta 4 -->
                <div class="bg-white p-7 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md hover:-translate-y-1 transition-all">
                    <div class="w-14 h-14 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center text-2xl mb-5">
                        <i class="fa-solid fa-hand-holding-heart"></i>
                    </div>
                    <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">Bienestar Integral</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Acompañamiento continuo y educación en hábitos saludables para mantener tu equilibrio físico y emocional.
                    </p>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 5. OFERTA DE SERVICIOS ==================== -->
    <section id="servicios" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-14 space-y-3">
                <span class="text-medical-600 font-semibold text-sm uppercase tracking-wider">Portafolio Médico</span>
                <h2 class="font-heading font-bold text-3xl sm:text-4xl text-slate-900">Oferta de Servicios</h2>
                <p class="text-slate-600 text-base sm:text-lg">
                    Soluciones médicas completas organizadas en tres áreas principales de atención para cuidar cada etapa de tu salud.
                </p>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Categoría 1: Consultas Médicas Generales -->
                <div class="bg-slate-50 rounded-3xl p-8 border border-slate-200/80 flex flex-col justify-between hover:border-medical-300 transition-all">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-medical-600 text-white flex items-center justify-center text-2xl mb-6 shadow-md shadow-medical-600/20">
                            <i class="fa-solid fa-stethoscope"></i>
                        </div>
                        <h3 class="font-heading font-bold text-xl text-slate-900 mb-3">Consultas Médicas Generales</h3>
                        <p class="text-sm text-slate-600 mb-6">
                            Atención primaria integral para adultos y familias, enfocada en el control preventivo y manejo de afecciones comunes.
                        </p>
                        <ul class="space-y-3 text-sm text-slate-700 mb-8">
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-medical-600 mt-0.5"></i>
                                <span>Chequeo médico preventivo anual</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-medical-600 mt-0.5"></i>
                                <span>Control de hipertensión y diabetes</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-medical-600 mt-0.5"></i>
                                <span>Atención de infecciones respiratorias y digestivas</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-medical-600 mt-0.5"></i>
                                <span>Certificados médicos y valoración preoperatoria</span>
                            </li>
                        </ul>
                    </div>
                    <a href="#agenda" onclick="preselectService('Consulta Médica General')" class="w-full text-center py-3 px-4 rounded-xl bg-white border border-slate-200 text-medical-700 font-semibold text-sm hover:bg-medical-600 hover:text-white hover:border-medical-600 transition-colors">
                        Agendar Consulta General
                    </a>
                </div>
                <!-- Categoría 2: Especialidades -->
                <div class="bg-gradient-to-b from-medical-50/70 to-white rounded-3xl p-8 border-2 border-medical-500/30 shadow-lg flex flex-col justify-between relative">
                    <span class="absolute top-5 right-5 bg-medical-100 text-medical-800 text-xs font-bold px-3 py-1 rounded-full">Destacado</span>
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-skysoft-600 text-white flex items-center justify-center text-2xl mb-6 shadow-md shadow-skysoft-600/20">
                            <i class="fa-solid fa-user-nurse"></i>
                        </div>
                        <h3 class="font-heading font-bold text-xl text-slate-900 mb-3">Especialidades Médicas</h3>
                        <p class="text-sm text-slate-600 mb-6">
                            Atención especializada de alta precisión *(personalizable según tu área médica principal)*:
                        </p>
                        <ul class="space-y-3 text-sm text-slate-700 mb-8">
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-skysoft-600 mt-0.5"></i>
                                <span><strong>Medicina Interna:</strong> Manejo integral del paciente adulto.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-skysoft-600 mt-0.5"></i>
                                <span><strong>Cardiología Preventiva:</strong> Evaluación de riesgo cardiovascular.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-skysoft-600 mt-0.5"></i>
                                <span><strong>Endocrinología y Metabolismo:</strong> Tiroides y control metabólico.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-skysoft-600 mt-0.5"></i>
                                <span><strong>Nutrición Clínica:</strong> Planes alimenticios terapéuticos.</span>
                            </li>
                        </ul>
                    </div>
                    <a href="#agenda" onclick="preselectService('Consulta de Especialidad')" class="w-full text-center py-3 px-4 rounded-xl bg-medical-600 text-white font-semibold text-sm hover:bg-medical-700 shadow-sm transition-colors">
                        Agendar Especialidad
                    </a>
                </div>
                <!-- Categoría 3: Procedimientos Diagnósticos -->
                <div class="bg-slate-50 rounded-3xl p-8 border border-slate-200/80 flex flex-col justify-between hover:border-medical-300 transition-all">
                    <div>
                        <div class="w-14 h-14 rounded-2xl bg-teal-700 text-white flex items-center justify-center text-2xl mb-6 shadow-md">
                            <i class="fa-solid fa-microscope"></i>
                        </div>
                        <h3 class="font-heading font-bold text-xl text-slate-900 mb-3">Procedimientos Diagnósticos</h3>
                        <p class="text-sm text-slate-600 mb-6">
                            Estudios ambulatorios rápidos y seguros realizados directamente en nuestro consultorio para resultados inmediatos.
                        </p>
                        <ul class="space-y-3 text-sm text-slate-700 mb-8">
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-teal-700 mt-0.5"></i>
                                <span>Electrocardiograma (ECG) en reposo</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-teal-700 mt-0.5"></i>
                                <span>Ecografía diagnóstica general</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-teal-700 mt-0.5"></i>
                                <span>Monitoreo ambulatorio de presión arterial (MAPA)</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-teal-700 mt-0.5"></i>
                                <span>Toma de muestras y pruebas rápidas de laboratorio</span>
                            </li>
                        </ul>
                    </div>
                    <a href="#agenda" onclick="preselectService('Procedimiento Diagnóstico')" class="w-full text-center py-3 px-4 rounded-xl bg-white border border-slate-200 text-medical-700 font-semibold text-sm hover:bg-medical-600 hover:text-white hover:border-medical-600 transition-colors">
                        Agendar Procedimiento
                    </a>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 6. DE TU ESPECIALIDAD ==================== -->
    <section id="especialidad" class="py-20 bg-gradient-to-br from-slate-900 via-skysoft-900 to-medical-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <div class="lg:col-span-7 space-y-6">
                    <span class="inline-block px-3.5 py-1 rounded-full bg-medical-500/20 border border-medical-400/30 text-medical-200 text-xs font-semibold uppercase tracking-wider">
                        Excelencia Académica y Clínica
                    </span>
                    <h2 class="font-heading font-bold text-3xl sm:text-4xl text-white">
                        De tu Especialidad: Experiencia respaldada por formación continua
                    </h2>
                    <p class="text-slate-300 leading-relaxed text-base sm:text-lg">
                        Nuestra práctica se distingue por una sólida preparación clínica en <strong>Medicina Interna y Atención Integral</strong>, enfocada en resolver casos complejos y acompañar patologías crónicas con rigor científico y empatía.
                    </p>      
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                        <div class="bg-white/10 backdrop-blur-sm p-5 rounded-2xl border border-white/10">
                            <div class="flex items-center gap-3 mb-2">
                                <i class="fa-solid fa-graduation-cap text-medical-300 text-xl"></i>
                                <h3 class="font-heading font-bold text-white">Formación de Posgrado</h3>
                            </div>
                            <p class="text-sm text-slate-300">
                                Especialización hospitalaria con rotación en diagnóstico clínico y manejo integral del paciente.
                            </p>
                        </div>
                        <div class="bg-white/10 backdrop-blur-sm p-5 rounded-2xl border border-white/10">
                            <div class="flex items-center gap-3 mb-2">
                                <i class="fa-solid fa-award text-medical-300 text-xl"></i>
                                <h3 class="font-heading font-bold text-white">Certificación Vigente</h3>
                            </div>
                            <p class="text-sm text-slate-300">
                                Miembro activo de sociedades médicas nacionales e internacionales con actualización anual.
                            </p>
                        </div>
                    </div>
                </div>
                <div class="lg:col-span-5">
                    <div class="bg-white/10 backdrop-blur-md rounded-3xl p-8 border border-white/15 space-y-6">
                        <h3 class="font-heading font-bold text-xl text-white border-b border-white/15 pb-4">
                            Áreas de Enfoque Especializado
                        </h3>
                        <div class="space-y-4">
                            <div>
                                <div class="flex justify-between text-sm font-medium mb-1.5">
                                    <span>Diagnóstico Clínico Integral</span>
                                    <span class="text-medical-300">Especialidad Principal</span>
                                </div>
                                <div class="w-full bg-white/10 rounded-full h-2">
                                    <div class="bg-medical-400 h-2 rounded-full" style="width: 98%"></div>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between text-sm font-medium mb-1.5">
                                    <span>Control Metabólico y Cardiovascular</span>
                                    <span class="text-medical-300">Alta Experiencia</span>
                                </div>
                                <div class="w-full bg-white/10 rounded-full h-2">
                                    <div class="bg-sky-400 h-2 rounded-full" style="width: 95%"></div>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between text-sm font-medium mb-1.5">
                                    <span>Medicina Preventiva y Longevidad</span>
                                    <span class="text-medical-300">Enfoque Continuo</span>
                                </div>
                                <div class="w-full bg-white/10 rounded-full h-2">
                                    <div class="bg-emerald-400 h-2 rounded-full" style="width: 92%"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 7. GALERÍA (FOTOS / VÍDEOS / ARTÍCULOS) ==================== -->
    <section id="galeria" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-10 space-y-3">
                <span class="text-medical-600 font-semibold text-sm uppercase tracking-wider">Recursos y Multimedia</span>
                <h2 class="font-heading font-bold text-3xl sm:text-4xl text-slate-900">Galería de Procedimientos y Educación</h2>
                <p class="text-slate-600">
                    Explora nuestras instalaciones, vídeos educativos sobre procedimientos y artículos informativos para cuidar tu salud.
                </p>
            </div>
            <!-- Pestañas de filtro -->
            <div class="flex flex-wrap justify-center gap-2 sm:gap-3 mb-10">
                <button onclick="filterGallery('all', this)" class="gallery-tab active bg-medical-600 text-white px-5 py-2.5 rounded-xl text-sm font-semibold shadow-sm transition-all">
                    Todos
                </button>
                <button onclick="filterGallery('fotos', this)" class="gallery-tab bg-white text-slate-600 hover:bg-slate-100 px-5 py-2.5 rounded-xl text-sm font-semibold border border-slate-200 transition-all">
                    <i class="fa-regular fa-image mr-1.5"></i> Fotos
                </button>
                <button onclick="filterGallery('videos', this)" class="gallery-tab bg-white text-slate-600 hover:bg-slate-100 px-5 py-2.5 rounded-xl text-sm font-semibold border border-slate-200 transition-all">
                    <i class="fa-solid fa-play mr-1.5"></i> Vídeos
                </button>
                <button onclick="filterGallery('articulos', this)" class="gallery-tab bg-white text-slate-600 hover:bg-slate-100 px-5 py-2.5 rounded-xl text-sm font-semibold border border-slate-200 transition-all">
                    <i class="fa-regular fa-newspaper mr-1.5"></i> Artículos
                </button>
            </div>
            <!-- Grid de Elementos -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8" id="gallery-grid">
                <!-- Item 1: Foto -->
                <div class="gallery-item bg-white rounded-2xl overflow-hidden shadow-sm border border-slate-200/70 group" data-category="fotos">
                    <div class="relative h-56 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1519494026892-80bbd2d6fd0d?auto=format&fit=crop&w=700&q=80" alt="Consultorio médico moderno" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://placehold.co/700x450/ccfbf1/0f766e?text=Instalaciones+Clinica'">
                        <span class="absolute top-3 left-3 bg-white/90 backdrop-blur text-slate-800 text-xs font-bold px-3 py-1 rounded-full">
                            <i class="fa-regular fa-image text-medical-600 mr-1"></i> Foto
                        </span>
                    </div>
                    <div class="p-6">
                        <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">Nuestras Instalaciones</h3>
                        <p class="text-sm text-slate-600">Ambientes climatizados, accesibles y equipados para brindarte una experiencia cómoda y segura.</p>
                    </div>
                </div>
                <!-- Item 2: Vídeo -->
                <div class="gallery-item bg-white rounded-2xl overflow-hidden shadow-sm border border-slate-200/70 group" data-category="videos">
                    <div class="relative h-56 overflow-hidden cursor-pointer" onclick="openModal('video', '¿Cómo se realiza un Electrocardiograma?', 'En este vídeo explicamos paso a paso cómo realizamos un electrocardiograma en consulta: es un estudio rápido, indoloro y fundamental para evaluar la salud de tu corazón en menos de 10 minutos.')">
                        <img src="https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=700&q=80" alt="Vídeo explicativo procedimiento" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://placehold.co/700x450/e0f2fe/0284c7?text=Video+Procedimiento'">
                        <div class="absolute inset-0 bg-slate-900/35 flex items-center justify-center group-hover:bg-slate-900/45 transition-colors">
                            <div class="w-14 h-14 rounded-full bg-white text-medical-600 flex items-center justify-center shadow-lg group-hover:scale-110 transition-transform">
                                <i class="fa-solid fa-play text-xl ml-1"></i>
                            </div>
                        </div>
                        <span class="absolute top-3 left-3 bg-skysoft-600 text-white text-xs font-bold px-3 py-1 rounded-full">
                            <i class="fa-solid fa-video mr-1"></i> Vídeo (02:45)
                        </span>
                    </div>
                    <div class="p-6">
                        <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">¿Cómo es un Chequeo Cardiológico?</h3>
                        <p class="text-sm text-slate-600 mb-4">Conoce el paso a paso de nuestros estudios diagnósticos no invasivos en consultorio.</p>
                        <button onclick="openModal('video', '¿Cómo se realiza un Electrocardiograma?', 'En este vídeo explicamos paso a paso cómo realizamos un electrocardiograma en consulta: es un estudio rápido, indoloro y fundamental para evaluar la salud de tu corazón en menos de 10 minutos.')" class="text-sm font-semibold text-medical-600 hover:text-medical-700 inline-flex items-center gap-1">
                            <span>Ver vídeo explicativo</span>
                            <i class="fa-solid fa-arrow-right text-xs"></i>
                        </button>
                    </div>
                </div>
                <!-- Item 3: Artículo -->
                <div class="gallery-item bg-white rounded-2xl overflow-hidden shadow-sm border border-slate-200/70 group" data-category="articulos">
                    <div class="relative h-56 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1505751172876-fa1923c5c528?auto=format&fit=crop&w=700&q=80" alt="Artículo prevención salud" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://placehold.co/700x450/f0fdfa/0f766e?text=Articulo+Medico'">
                        <span class="absolute top-3 left-3 bg-emerald-600 text-white text-xs font-bold px-3 py-1 rounded-full">
                            <i class="fa-regular fa-newspaper mr-1"></i> Artículo
                        </span>
                    </div>
                    <div class="p-6">
                        <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">5 Hábitos para Prevenir la Hipertensión</h3>
                        <p class="text-sm text-slate-600 mb-4">Guía práctica sobre alimentación equilibrada, control de estrés y actividad física recomendada.</p>
                        <button onclick="openModal('articulo', '5 Hábitos para Prevenir la Hipertensión', '1. Reduce el consumo excesivo de sodio procesado.\n2. Realiza al menos 30 minutos de caminata diaria.\n3. Mantén un descanso reparador de 7 a 8 horas.\n4. Controla tu presión arterial periódicamente.\n5. Acude a tu chequeo preventivo anual para ajustar hábitos a tiempo.')" class="text-sm font-semibold text-medical-600 hover:text-medical-700 inline-flex items-center gap-1">
                            <span>Leer artículo completo</span>
                            <i class="fa-solid fa-arrow-right text-xs"></i>
                        </button>
                    </div>
                </div>
                <!-- Item 4: Foto -->
                <div class="gallery-item bg-white rounded-2xl overflow-hidden shadow-sm border border-slate-200/70 group" data-category="fotos">
                    <div class="relative h-56 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1584982751601-97dcc096659c?auto=format&fit=crop&w=700&q=80" alt="Equipamiento diagnóstico" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://placehold.co/700x450/ccfbf1/0f766e?text=Equipamiento+Diagnostico'">
                        <span class="absolute top-3 left-3 bg-white/90 backdrop-blur text-slate-800 text-xs font-bold px-3 py-1 rounded-full">
                            <i class="fa-regular fa-image text-medical-600 mr-1"></i> Foto
                        </span>
                    </div>
                    <div class="p-6">
                        <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">Tecnología de Diagnóstico</h3>
                        <p class="text-sm text-slate-600">Equipos calibrados de última generación para mediciones exactas durante tu evaluación.</p>
                    </div>
                </div>
                <!-- Item 5: Vídeo -->
                <div class="gallery-item bg-white rounded-2xl overflow-hidden shadow-sm border border-slate-200/70 group" data-category="videos">
                    <div class="relative h-56 overflow-hidden cursor-pointer" onclick="openModal('video', 'Preparación para tus Exámenes de Laboratorio', 'Te explicamos cuántas horas de ayuno necesitas, qué medicamentos debes comentar antes de tu toma de muestra y cómo interpretar tus resultados junto a tu médico.')">
                        <img src="https://images.unsplash.com/photo-1579154204601-01588f351e67?auto=format&fit=crop&w=700&q=80" alt="Vídeo laboratorio" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://placehold.co/700x450/e0f2fe/0284c7?text=Video+Laboratorio'">
                        <div class="absolute inset-0 bg-slate-900/35 flex items-center justify-center group-hover:bg-slate-900/45 transition-colors">
                            <div class="w-14 h-14 rounded-full bg-white text-medical-600 flex items-center justify-center shadow-lg group-hover:scale-110 transition-transform">
                                <i class="fa-solid fa-play text-xl ml-1"></i>
                            </div>
                        </div>
                        <span class="absolute top-3 left-3 bg-skysoft-600 text-white text-xs font-bold px-3 py-1 rounded-full">
                            <i class="fa-solid fa-video mr-1"></i> Vídeo (03:15)
                        </span>
                    </div>
                    <div class="p-6">
                        <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">Preparación para Estudios Clínicos</h3>
                        <p class="text-sm text-slate-600 mb-4">Recomendaciones sencillas antes de asistir a tu procedimiento diagnóstico.</p>
                        <button onclick="openModal('video', 'Preparación para tus Exámenes de Laboratorio', 'Te explicamos cuántas horas de ayuno necesitas, qué medicamentos debes comentar antes de tu toma de muestra y cómo interpretar tus resultados junto a tu médico.')" class="text-sm font-semibold text-medical-600 hover:text-medical-700 inline-flex items-center gap-1">
                            <span>Ver vídeo explicativo</span>
                            <i class="fa-solid fa-arrow-right text-xs"></i>
                        </button>
                    </div>
                </div>
                <!-- Item 6: Artículo -->
                <div class="gallery-item bg-white rounded-2xl overflow-hidden shadow-sm border border-slate-200/70 group" data-category="articulos">
                    <div class="relative h-56 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1532938911079-1b06ac7ceec7?auto=format&fit=crop&w=700&q=80" alt="Artículo chequeo anual" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" onerror="this.src='https://placehold.co/700x450/f0fdfa/0f766e?text=Articulo+Preventivo'">
                        <span class="absolute top-3 left-3 bg-emerald-600 text-white text-xs font-bold px-3 py-1 rounded-full">
                            <i class="fa-regular fa-newspaper mr-1"></i> Artículo
                        </span>
                    </div>
                    <div class="p-6">
                        <h3 class="font-heading font-bold text-lg text-slate-900 mb-2">Importancia del Chequeo Médico Anual</h3>
                        <p class="text-sm text-slate-600 mb-4">Descubre qué exámenes básicos se recomiendan según tu edad y antecedentes familiares.</p>
                        <button onclick="openModal('articulo', 'Importancia del Chequeo Médico Anual', 'Realizar una evaluación médica una vez al año permite detectar alteraciones silenciosas como colesterol elevado, resistencia a la insulina o deficiencias vitamínicas antes de presentar síntomas. Agenda tu control preventivo hoy mismo.')" class="text-sm font-semibold text-medical-600 hover:text-medical-700 inline-flex items-center gap-1">
                            <span>Leer artículo completo</span>
                            <i class="fa-solid fa-arrow-right text-xs"></i>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 8. SOBRE NOSOTROS & CURRÍCULO PERSONAL ==================== -->
    <section id="sobre-nosotros" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">  
                <!-- Historia y Motivación -->
                <div class="lg:col-span-6 space-y-6">
                    <span class="text-medical-600 font-semibold text-sm uppercase tracking-wider">Nuestra Identidad</span>
                    <h2 class="font-heading font-bold text-3xl sm:text-4xl text-slate-900">Sobre Nosotros</h2>
                    <p class="text-slate-600 leading-relaxed text-base sm:text-lg">
                        <strong>[Nombre de la Práctica]</strong> nació con una visión clara: transformar la experiencia de ir al médico en un encuentro humano, cercano y resolutivo.
                    </p>
                    <p class="text-slate-600 leading-relaxed">
                        Tras años de labor hospitalaria, comprendimos que los pacientes necesitan tiempo para ser escuchados y un espacio donde se sientan acompañados en cada etapa de su recuperación. Nuestra mayor motivación es ver a cada paciente recuperar su tranquilidad y calidad de vida.
                    </p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                        <div class="p-5 rounded-2xl bg-medical-50/70 border border-medical-100">
                            <h4 class="font-heading font-bold text-medical-900 mb-1.5 flex items-center gap-2">
                                <i class="fa-solid fa-bullseye text-medical-600"></i> Misión
                            </h4>
                            <p class="text-sm text-slate-600">Brindar atención médica ética, cálida y actualizada, priorizando la prevención y el bienestar integral.</p>
                        </div>
                        <div class="p-5 rounded-2xl bg-skysoft-50/70 border border-skysoft-100">
                            <h4 class="font-heading font-bold text-skysoft-900 mb-1.5 flex items-center gap-2">
                                <i class="fa-solid fa-eye text-skysoft-600"></i> Visión
                            </h4>
                            <p class="text-sm text-slate-600">Ser el centro médico de referencia y confianza para las familias de nuestra comunidad.</p>
                        </div>
                    </div>
                </div>
                <!-- Currículo Personal del Médico -->
                <div class="lg:col-span-6">
                    <div class="bg-slate-50 rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm">
                        <div class="flex flex-col sm:flex-row items-center sm:items-start gap-6 pb-6 border-b border-slate-200">
                            <img 
                                src="https://images.unsplash.com/photo-1612349317150-e413f6a5b16d?auto=format&fit=crop&w=400&q=80" 
                                alt="Foto del Doctor Especialista" 
                                class="w-28 h-28 rounded-2xl object-cover shadow-md border-2 border-white shrink-0"
                                onerror="this.src='https://placehold.co/300x300/ccfbf1/0f766e?text=Dr.+Especialista'">
                            <div class="text-center sm:text-left">
                                <span class="inline-block bg-medical-100 text-medical-800 text-xs font-bold px-3 py-1 rounded-full mb-2">
                                    Currículo Profesional
                                </span>
                                <h3 class="font-heading font-bold text-2xl text-slate-900">Dr. [Nombre y Apellido]</h3>
                                <p class="text-medical-700 font-medium text-sm">Médico Cirujano • Especialista en Medicina Interna</p>
                                <p class="text-xs text-slate-500 mt-1">Matrícula Profesional N.º [00000-M]</p>
                            </div>
                        </div>
                        <div class="space-y-4 pt-6 text-sm">
                            <div class="flex items-start gap-3">
                                <div class="w-8 h-8 rounded-lg bg-white border border-slate-200 text-medical-600 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-university"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold text-slate-900">Formación Académica</h4>
                                    <p class="text-slate-600">Doctor en Medicina y Cirugía – Universidad Mayor (Graduado con Honores). Especialidad en Medicina Clínica y Diagnóstico.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-3">
                                <div class="w-8 h-8 rounded-lg bg-white border border-slate-200 text-skysoft-600 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-hospital"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold text-slate-900">Experiencia Clínica</h4>
                                    <p class="text-slate-600">Más de 12 años de experiencia en consulta externa, atención hospitalaria y manejo de enfermedades crónicas.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-3">
                                <div class="w-8 h-8 rounded-lg bg-white border border-slate-200 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                                    <i class="fa-solid fa-certificate"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold text-slate-900">Credenciales y Membresías</h4>
                                    <p class="text-slate-600">Colegio Médico Nacional • Sociedad de Medicina Interna • Diplomado en Ecografía Diagnóstica.</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 9. UBICACIÓN ==================== -->
    <section id="ubicacion" class="py-20 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-12 space-y-3">
                <span class="text-medical-600 font-semibold text-sm uppercase tracking-wider">Encuéntranos fácilmente</span>
                <h2 class="font-heading font-bold text-3xl sm:text-4xl text-slate-900">Ubicación de la Consulta</h2>
                <p class="text-slate-600">Estamos ubicados en una zona céntrica, segura y de fácil acceso para tu comodidad.</p>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
                <!-- Información de Dirección e Instrucciones -->
                <div class="lg:col-span-5 bg-white p-8 rounded-3xl shadow-sm border border-slate-200/80 flex flex-col justify-between space-y-6">
                    <div class="space-y-5">
                        <div class="flex items-start gap-4">
                            <div class="w-11 h-11 rounded-xl bg-medical-100 text-medical-700 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-location-dot text-lg"></i>
                            </div>
                            <div>
                                <h3 class="font-heading font-bold text-slate-900">Dirección Exacta</h3>
                                <p class="text-sm text-slate-600 mt-1">Av. Principal #450, Edificio Centro Médico Torre Salud, Piso 3, Consultorio 302.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-4">
                            <div class="w-11 h-11 rounded-xl bg-skysoft-100 text-skysoft-700 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-route text-lg"></i>
                            </div>
                            <div>
                                <h3 class="font-heading font-bold text-slate-900">Instrucciones para llegar</h3>
                                <p class="text-sm text-slate-600 mt-1">A dos cuadras de la Plaza Central, frente al Parque de la Salud. Contamos con ascensor y parqueo disponible para pacientes.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-4">
                            <div class="w-11 h-11 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                                <i class="fa-regular fa-clock text-lg"></i>
                            </div>
                            <div>
                                <h3 class="font-heading font-bold text-slate-900">Horarios de Atención</h3>
                                <p class="text-sm text-slate-600 mt-1">Lunes a Viernes: 08:30 – 12:30 y 15:00 – 19:30</p>
                                <p class="text-sm text-slate-600">Sábados: 09:00 – 13:00</p>
                            </div>
                        </div>
                    </div>
                    <div class="pt-4 border-t border-slate-100 flex flex-wrap gap-3">
                        <a href="https://www.openstreetmap.org" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold py-3 px-4 rounded-xl transition-colors">
                            <i class="fa-solid fa-diamond-turn-right"></i>
                            <span>Cómo llegar en Mapa</span>
                        </a>
                    </div>
                </div>
                <!-- Mapa Interactivo Estilizado (OpenStreetMap) -->
                <div class="lg:col-span-7 rounded-3xl overflow-hidden shadow-sm border border-slate-200 min-h-[340px] relative bg-slate-200">
                    <iframe 
                        title="Mapa de ubicación de la clínica"
                        class="w-full h-full min-h-[340px] border-0"
                        loading="lazy"
                        src="https://www.openstreetmap.org/export/embed.html?bbox=-68.1400%2C-16.5100%2C-68.1150%2C-16.4920&amp;layer=mapnik&amp;marker=-16.5000%2C-68.1275">
                    </iframe>
                    <div class="absolute bottom-3 left-3 bg-white/95 backdrop-blur px-3.5 py-2 rounded-xl shadow text-xs font-semibold text-slate-700 flex items-center gap-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-medical-600"></span>
                        <span>Consultorio Médico • Acceso con Ascensor</span>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 10. AGENDA DE FICHAS AUTOMÁTICO ==================== -->
    <section id="agenda" class="py-20 bg-gradient-to-b from-white to-medical-50/60">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
                <span class="inline-flex items-center gap-1.5 px-3.5 py-1 rounded-full bg-medical-100 text-medical-800 text-xs font-bold uppercase tracking-wider">
                    <i class="fa-solid fa-bolt"></i> Sistema Automatizado
                </span>
                <h2 class="font-heading font-bold text-3xl sm:text-4xl text-slate-900">Agenda de Fichas Automático</h2>
                <p class="text-slate-600">
                    Selecciona el servicio, elige la fecha y hora de tu preferencia y obtén tu <strong>ficha digital de atención al instante</strong> sin llamadas ni filas.
                </p>
            </div>
            <div class="bg-white rounded-3xl shadow-xl shadow-slate-200/60 border border-slate-200/80 overflow-hidden">
                <div class="grid grid-cols-1 lg:grid-cols-12">  
                    <!-- Formulario de Reserva -->
                    <form id="booking-form" class="lg:col-span-7 p-6 sm:p-10 space-y-5">
                        <h3 class="font-heading font-bold text-xl text-slate-900 border-b border-slate-100 pb-3">
                            1. Completa los datos de tu cita
                        </h3>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="patient-name" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1.5">Nombre Completo *</label>
                                <input type="text" id="patient-name" required placeholder="Ej. María Gómez" class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-medical-500 focus:border-transparent">
                            </div>
                            <div>
                                <label for="patient-phone" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1.5">Teléfono / WhatsApp *</label>
                                <input type="tel" id="patient-phone" required placeholder="Ej. +591 70000000" class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-medical-500 focus:border-transparent">
                            </div>
                        </div>
                        <div>
                            <label for="service-select" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1.5">Servicio / Especialidad *</label>
                            <select id="service-select" required class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-medical-500">
                                <option value="Consulta Médica General">Consulta Médica General</option>
                                <option value="Consulta de Especialidad">Consulta de Especialidad (Medicina Interna)</option>
                                <option value="Procedimiento Diagnóstico">Procedimiento Diagnóstico (ECG / Ecografía)</option>
                                <option value="Chequeo Preventivo Completo">Chequeo Preventivo Completo</option>
                            </select>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="appointment-date" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1.5">Fecha deseada *</label>
                                <input type="date" id="appointment-date" required class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-medical-500">
                            </div>
                            <div>
                                <label for="appointment-time" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1.5">Horario disponible *</label>
                                <select id="appointment-time" required class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-medical-500">
                                    <option value="09:00 AM">09:00 AM (Turno Mañana)</option>
                                    <option value="10:30 AM">10:30 AM (Turno Mañana)</option>
                                    <option value="11:30 AM">11:30 AM (Turno Mañana)</option>
                                    <option value="03:30 PM">03:30 PM (Turno Tarde)</option>
                                    <option value="05:00 PM">05:00 PM (Turno Tarde)</option>
                                    <option value="06:30 PM">06:30 PM (Turno Tarde)</option>
                                </select>
                            </div>
                        </div>
                        <div>
                            <label for="patient-notes" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1.5">Motivo breve de consulta (Opcional)</label>
                            <textarea id="patient-notes" rows="2" placeholder="Ej. Control de rutina, dolor de cabeza, revisión de exámenes..." class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-medical-500"></textarea>
                        </div>
                        <button type="submit" class="w-full bg-medical-600 hover:bg-medical-700 text-white font-bold py-4 px-6 rounded-xl shadow-lg shadow-medical-600/20 flex items-center justify-center gap-2 transition-all">
                            <i class="fa-solid fa-ticket"></i>
                            <span>Generar Ficha Automática</span>
                        </button>
                    </form>
                    <!-- Panel Derecho: Vista Previa / Ticket Generado -->
                    <div class="lg:col-span-5 bg-slate-900 text-white p-6 sm:p-10 flex flex-col justify-between">
                        <div>
                            <span class="text-xs font-semibold uppercase tracking-wider text-medical-300">Comprobante Digital</span>
                            <h3 class="font-heading font-bold text-xl mt-1 mb-4">Tu Ficha de Atención</h3> 
                            <!-- Estado inicial antes de generar -->
                            <div id="ticket-placeholder" class="bg-white/5 border border-dashed border-white/20 rounded-2xl p-6 text-center space-y-3 my-4">
                                <div class="w-12 h-12 rounded-full bg-medical-500/20 text-medical-300 flex items-center justify-center mx-auto text-xl">
                                    <i class="fa-solid fa-receipt"></i>
                                </div>
                                <p class="text-sm text-slate-300">
                                    Completa el formulario para emitir automáticamente tu número de ficha y código de reserva.
                                </p>
                            </div>
                            <!-- Ticket Generado (Oculto inicialmente) -->
                            <div id="ticket-result" class="hidden bg-white text-slate-800 rounded-2xl p-6 shadow-xl space-y-4 my-2 relative overflow-hidden">
                                <div class="flex justify-between items-center border-b border-dashed border-slate-300 pb-3">
                                    <div>
                                        <span class="text-[11px] uppercase font-bold text-medical-600 block">Ficha Confirmada</span>
                                        <span id="ticket-code" class="font-heading font-extrabold text-2xl text-slate-900">F-104</span>
                                    </div>
                                    <div class="w-10 h-10 rounded-xl bg-medical-100 text-medical-700 flex items-center justify-center">
                                        <i class="fa-solid fa-check text-lg"></i>
                                    </div>
                                </div>
                                <div class="space-y-2 text-xs">
                                    <div class="flex justify-between">
                                        <span class="text-slate-500">Paciente:</span>
                                        <span id="ticket-name" class="font-bold text-slate-900 text-right">-</span>
                                    </div>
                                    <div class="flex justify-between">
                                        <span class="text-slate-500">Servicio:</span>
                                        <span id="ticket-service" class="font-semibold text-medical-700 text-right">-</span>
                                    </div>
                                    <div class="flex justify-between">
                                        <span class="text-slate-500">Fecha y Hora:</span>
                                        <span id="ticket-datetime" class="font-bold text-slate-900 text-right">-</span>
                                    </div>
                                    <div class="flex justify-between">
                                        <span class="text-slate-500">Contacto:</span>
                                        <span id="ticket-phone" class="font-medium text-slate-700 text-right">-</span>
                                    </div>
                                </div>
                                <div class="pt-3 border-t border-slate-100 flex gap-2">
                                    <button type="button" onclick="copyTicket()" class="flex-1 bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold py-2.5 px-3 rounded-xl flex items-center justify-center gap-1.5 transition-colors">
                                        <i class="fa-regular fa-copy"></i>
                                        <span>Copiar Ficha</span>
                                    </button>
                                </div>
                                <p id="copy-feedback" class="hidden text-center text-[11px] font-semibold text-emerald-600">
                                    ¡Datos de la ficha copiados al portapapeles!
                                </p>
                            </div>
                        </div>
                        <div class="text-xs text-slate-400 space-y-1.5 pt-4 border-t border-white/10">
                            <p><i class="fa-solid fa-circle-info text-medical-400 mr-1"></i> Presenta tu código 10 minutos antes de tu hora.</p>
                            <p><i class="fa-solid fa-shield-halved text-medical-400 mr-1"></i> Tus datos son confidenciales y de uso médico.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <!-- ==================== 11. REDES SOCIALES Y PIE DE PÁGINA ==================== -->
    <footer class="bg-slate-950 text-slate-300 pt-16 pb-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-slate-800">  
                <!-- Marca -->
                <div class="space-y-4">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-medical-600 flex items-center justify-center text-white">
                            <i class="fa-solid fa-heart-pulse text-xl"></i>
                        </div>
                        <span class="font-heading font-bold text-xl text-white">Salud Integral</span>
                    </div>
                    <p class="text-sm text-slate-400 leading-relaxed">
                        Atención médica profesional, humana y preventiva. Tu salud y tranquilidad en manos de especialistas comprometidos.
                    </p>
                </div>
                <!-- Enlaces Rápidos -->
                <div>
                    <h4 class="font-heading font-bold text-white mb-4">Navegación</h4>
                    <ul class="space-y-2.5 text-sm text-slate-400">
                        <li><a href="#inicio" class="hover:text-medical-400 transition-colors">Inicio</a></li>
                        <li><a href="#que-es" class="hover:text-medical-400 transition-colors">¿Qué es?</a></li>
                        <li><a href="#servicios" class="hover:text-medical-400 transition-colors">Oferta de Servicios</a></li>
                        <li><a href="#galeria" class="hover:text-medical-400 transition-colors">Galería de Procedimientos</a></li>
                        <li><a href="#agenda" class="hover:text-medical-400 transition-colors">Agenda de Fichas</a></li>
                    </ul>
                </div>
                <!-- Contacto -->
                <div>
                    <h4 class="font-heading font-bold text-white mb-4">Contacto Directo</h4>
                    <ul class="space-y-3 text-sm text-slate-400">
                        <li class="flex items-center gap-2.5">
                            <i class="fa-solid fa-phone text-medical-500"></i>
                            <span>+591 (2) 245-6789</span>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i class="fa-brands fa-whatsapp text-medical-500 text-base"></i>
                            <span>+591 700-12345</span>
                        </li>
                        <li class="flex items-center gap-2.5">
                            <i class="fa-regular fa-envelope text-medical-500"></i>
                            <span>contacto@clinicasaludintegral.com</span>
                        </li>
                    </ul>
                </div>
                <!-- Redes Sociales Funcionales -->
                <div>
                    <h4 class="font-heading font-bold text-white mb-4">Síguenos en Redes</h4>
                    <p class="text-sm text-slate-400 mb-4">Consejos médicos diarios, vídeos educativos y novedades de nuestra consulta:</p>
                    <div class="flex items-center gap-3">
                        <!-- TikTok -->
                        <a href="https://www.tiktok.com" target="_blank" rel="noopener noreferrer" aria-label="TikTok" class="w-11 h-11 rounded-xl bg-slate-900 border border-slate-800 hover:bg-black hover:border-slate-600 text-white flex items-center justify-center transition-all hover:-translate-y-1">
                            <i class="fa-brands fa-tiktok text-lg"></i>
                        </a>
                        <!-- Instagram -->
                        <a href="https://www.instagram.com" target="_blank" rel="noopener noreferrer" aria-label="Instagram" class="w-11 h-11 rounded-xl bg-slate-900 border border-slate-800 hover:bg-gradient-to-tr hover:from-amber-500 hover:via-pink-600 hover:to-purple-600 hover:border-transparent text-white flex items-center justify-center transition-all hover:-translate-y-1">
                            <i class="fa-brands fa-instagram text-xl"></i>
                        </a>
                        <!-- Facebook -->
                        <a href="https://www.facebook.com" target="_blank" rel="noopener noreferrer" aria-label="Facebook" class="w-11 h-11 rounded-xl bg-slate-900 border border-slate-800 hover:bg-blue-600 hover:border-transparent text-white flex items-center justify-center transition-all hover:-translate-y-1">
                            <i class="fa-brands fa-facebook-f text-lg"></i>
                        </a>
                    </div>
                </div>
            </div>
            <div class="pt-8 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-slate-500">
                <p>&copy; <span id="current-year"></span> [Nombre de la Práctica]. Todos los derechos reservados.</p>
                <p>Información educativa. No reemplaza una consulta médica de urgencia.</p>
            </div>
        </div>
    </footer>
    <!-- ==================== MODAL PARA VÍDEOS Y ARTÍCULOS DE GALERÍA ==================== -->
    <div id="content-modal" class="fixed inset-0 z-50 hidden bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl relative animate-fade-in">
            <button onclick="closeModal()" aria-label="Cerrar ventana" class="absolute top-5 right-5 w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center transition-colors">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="modal-badge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-medical-100 text-medical-800 text-xs font-bold mb-3">
                Recurso Médico
            </div>
            <h3 id="modal-title" class="font-heading font-bold text-2xl text-slate-900 mb-4">Título</h3>
            <div id="modal-video-preview" class="hidden mb-4 rounded-2xl bg-slate-900 aspect-video flex flex-col items-center justify-center text-white p-6 text-center">
                <div class="w-14 h-14 rounded-full bg-medical-500 text-white flex items-center justify-center mb-3 animate-pulse">
                    <i class="fa-solid fa-play text-xl ml-1"></i>
                </div>
                <p class="text-sm font-medium text-slate-200">Reproduciendo cápsula educativa del consultorio</p>
            </div>
            <p id="modal-body" class="text-slate-600 text-sm sm:text-base leading-relaxed whitespace-pre-line mb-6"></p>
            <div class="flex justify-end gap-3">
                <button onclick="closeModal()" class="px-5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition-colors">
                    Cerrar
                </button>
                <a href="#agenda" onclick="closeModal()" class="px-5 py-2.5 rounded-xl bg-medical-600 hover:bg-medical-700 text-white font-semibold text-sm transition-colors">
                    Agendar Consulta
                </a>
            </div>
        </div>
    </div>
    <!-- ==================== SCRIPTS INTERACTIVOS ==================== -->
    <script>
        // 1. Año actual en el footer y fecha mínima en el selector de citas
        document.getElementById('current-year').textContent = new Date().getFullYear();
        const dateInput = document.getElementById('appointment-date');
        const today = new Date().toISOString().split('T')[0];
        dateInput.setAttribute('min', today);
        dateInput.value = today;
        // 2. Menú móvil desplegable
        const mobileBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        document.querySelectorAll('.mobile-link').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });
        // 3. Filtro de Galería (Todos, Fotos, Vídeos, Artículos)
        function filterGallery(category, btnElement) {
            // Actualizar estilos de pestañas
            document.querySelectorAll('.gallery-tab').forEach(tab => {
                tab.classList.remove('bg-medical-600', 'text-white', 'shadow-sm');
                tab.classList.add('bg-white', 'text-slate-600', 'border', 'border-slate-200');
            });
            btnElement.classList.remove('bg-white', 'text-slate-600', 'border', 'border-slate-200');
            btnElement.classList.add('bg-medical-600', 'text-white', 'shadow-sm');
            // Mostrar u ocultar tarjetas
            document.querySelectorAll('.gallery-item').forEach(item => {
                if (category === 'all' || item.getAttribute('data-category') === category) {
                    item.classList.remove('hidden');
                } else {
                    item.classList.add('hidden');
                }
            });
        }
        // 4. Modal para Vídeos y Artículos
        function openModal(type, title, bodyText) {
            const modal = document.getElementById('content-modal');
            const badge = document.getElementById('modal-badge');
            const videoPreview = document.getElementById('modal-video-preview');   
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-body').textContent = bodyText;
            if (type === 'video') {
                badge.innerHTML = '<i class="fa-solid fa-video mr-1"></i> Vídeo Informativo';
                videoPreview.classList.remove('hidden');
            } else {
                badge.innerHTML = '<i class="fa-regular fa-newspaper mr-1"></i> Artículo de Salud';
                videoPreview.classList.add('hidden');
            }
            modal.classList.remove('hidden');
        }
        function closeModal() {
            document.getElementById('content-modal').classList.add('hidden');
        }
        // 5. Preseleccionar servicio desde tarjetas de Servicios
        function preselectService(serviceName) {
            const select = document.getElementById('service-select');
            for (let i = 0; i < select.options.length; i++) {
                if (select.options[i].value === serviceName) {
                    select.selectedIndex = i;
                    break;
                }
            }
        }
        // 6. Sistema de Agenda de Fichas Automático
        let ticketCounter = Math.floor(100 + Math.random() * 90);
        let lastGeneratedTicketText = "";
        document.getElementById('booking-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('patient-name').value.trim();
            const phone = document.getElementById('patient-phone').value.trim();
            const service = document.getElementById('service-select').value;
            const dateVal = document.getElementById('appointment-date').value;
            const timeVal = document.getElementById('appointment-time').value;
            ticketCounter++;
            const code = `F-${ticketCounter}`;
            // Formatear fecha legible
            const [year, month, day] = dateVal.split('-');
            const formattedDate = `${day}/${month}/${year} • ${timeVal}`;
            document.getElementById('ticket-code').textContent = code;
            document.getElementById('ticket-name').textContent = name;
            document.getElementById('ticket-service').textContent = service;
            document.getElementById('ticket-datetime').textContent = formattedDate;
            document.getElementById('ticket-phone').textContent = phone;
            lastGeneratedTicketText = `FICHA MÉDICA ${code}\nPaciente: ${name}\nServicio: ${service}\nFecha y Hora: ${formattedDate}\nTel: ${phone}`;
            document.getElementById('ticket-placeholder').classList.add('hidden');
            document.getElementById('ticket-result').classList.remove('hidden');
            document.getElementById('copy-feedback').classList.add('hidden');
        });
        // Copiar ficha al portapapeles de forma compatible con iframes
        function copyTicket() {
            if (!lastGeneratedTicketText) return;
            const tempInput = document.createElement('textarea');
            tempInput.value = lastGeneratedTicketText;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            const feedback = document.getElementById('copy-feedback');
            feedback.classList.remove('hidden');
            setTimeout(() => feedback.classList.add('hidden'), 3000);
        }
    </script>
</body>
</html>
