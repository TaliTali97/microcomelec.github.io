# microcomelec.github.io
cyber y detalles azucena 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portafolio Creativo - Santa Ana</title>
    
    <!-- Importamos Tailwind CSS para un diseño rápido, responsivo y moderno -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Importamos una tipografía limpia y moderna de Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    
    <!-- Configuración personalizada de Tailwind y estilos CSS adicionales -->
    <style>
        /* Aplicamos la tipografía a toda la página */
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #f9fafb; /* Color de fondo minimalista (gris muy claro) */
            color: #1f2937;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
        }

        /* Clases para las animaciones al hacer scroll */
        .anim-fade-up {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease-out, transform 0.8s ease-out;
        }
        
        .anim-fade-up.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Estilo para asegurar que ocupe todo el ancho en Blogger */
        .blogger-full-width-container {
            width: 100%;
            max-width: 100vw;
            box-sizing: border-box;
        }

        /* Scroll suave al hacer clic en los enlaces de navegación */
        html {
            scroll-behavior: smooth;
        }
    </style>
</head>
<body>

<div class="blogger-full-width-container">

    <!-- ================= NAVEGACIÓN (HEADER) ================= -->
    <header class="fixed w-full bg-white/90 backdrop-blur-md shadow-sm z-50 top-0 left-0 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- LOGO O NOMBRE DE LA TIENDA -->
                <div class="flex-shrink-0 flex items-center cursor-pointer" onclick="window.scrollTo(0,0)">
                    <span class="font-bold text-2xl tracking-tight text-gray-800">Cyber y Detalles <span class="text-blue-600">Azucena</span></span>
                </div>
                
                <!-- MENÚ DE ESCRITORIO -->
                <nav class="hidden md:flex space-x-8">
                    <a href="#servicios" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Servicios</a>
                    <a href="#portafolio" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Portafolio</a>
                    <a href="#insumos" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Insumos DIY</a>
                    <a href="#cotizador" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Cotizar</a>
                    <a href="#contacto" class="text-gray-600 hover:text-blue-600 font-medium transition-colors">Contacto</a>
                </nav>

                <!-- BOTÓN MENÚ MÓVIL (Hamburguesa) -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" class="text-gray-600 hover:text-gray-900 focus:outline-none p-2">
                        <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- MENÚ MÓVIL (Desplegable) -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-gray-100">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#servicios" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-gray-50">Servicios</a>
                <a href="#portafolio" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-gray-50">Portafolio</a>
                <a href="#insumos" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-gray-50">Insumos DIY</a>
                <a href="#cotizador" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-gray-50">Cotizar</a>
                <a href="#contacto" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-blue-600 hover:bg-gray-50">Contacto</a>
            </div>
        </div>
    </header>

    <!-- ================= SECCIÓN HERO (Lo primero que ve el usuario) ================= -->
    <section class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
            <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold tracking-tight text-gray-900 mb-6 anim-fade-up">
                Materializamos tus ideas en <br class="hidden md:block" />
                <span class="text-blue-600">Santa Ana</span>
            </h1>
            <p class="mt-4 max-w-2xl text-lg md:text-xl text-gray-500 mx-auto mb-10 anim-fade-up" style="transition-delay: 100ms;">
                Especialistas en cortes láser MDF, vectores, papelería creativa, publicidad y suministros DIY. Diseños únicos con acabados profesionales.
            </p>
            <div class="flex justify-center gap-4 anim-fade-up" style="transition-delay: 200ms;">
                <a href="#portafolio" class="px-8 py-3 md:py-4 border border-transparent text-base md:text-lg font-medium rounded-full text-white bg-blue-600 hover:bg-blue-700 shadow-lg hover:shadow-xl transition-all duration-300 transform hover:-translate-y-1">
                    Ver Trabajos
                </a>
                <a href="#cotizador" class="px-8 py-3 md:py-4 border-2 border-gray-200 text-base md:text-lg font-medium rounded-full text-gray-700 bg-white hover:bg-gray-50 hover:border-gray-300 transition-all duration-300">
                    Cotizar Ahora
                </a>
            </div>
        </div>
        
        <!-- Círculo decorativo de fondo -->
        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-[800px] h-[800px] bg-blue-50 rounded-full blur-3xl -z-10 opacity-50 pointer-events-none"></div>
    </section>

    <!-- ================= SECCIÓN SERVICIOS ================= -->
    <section id="servicios" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 anim-fade-up">
                <h2 class="text-3xl font-bold text-gray-900 mb-4">Nuestro Abanico de Servicios</h2>
                <div class="w-24 h-1 bg-blue-600 mx-auto rounded-full"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Servicio 1 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow duration-300 anim-fade-up" style="transition-delay: 100ms;">
                    <div class="w-14 h-14 bg-blue-100 rounded-2xl flex items-center justify-center mb-6 text-blue-600">
                        <!-- Icono SVG -->
                        <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.121 14.121L19 19m-7-7l7-7m-7 7l-2.879 2.879M12 12L9.121 9.121m0 5.758a3 3 0 10-4.243-4.243 3 3 0 004.243 4.243z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Cortes en MDF</h3>
                    <p class="text-gray-500 text-sm">Vectores precisos, letreros, cajitas y detalles personalizados cortados a láser con la máxima calidad.</p>
                </div>

                <!-- Servicio 2 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow duration-300 anim-fade-up" style="transition-delay: 200ms;">
                    <div class="w-14 h-14 bg-pink-100 rounded-2xl flex items-center justify-center mb-6 text-pink-500">
                        <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Papelería Creativa</h3>
                    <p class="text-gray-500 text-sm">Invitaciones, toppers, empaques y souvenirs diseñados especialmente para tus eventos memorables.</p>
                </div>

                <!-- Servicio 3 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow duration-300 anim-fade-up" style="transition-delay: 300ms;">
                    <div class="w-14 h-14 bg-yellow-100 rounded-2xl flex items-center justify-center mb-6 text-yellow-600">
                        <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Publicidad</h3>
                    <p class="text-gray-500 text-sm">Destaca tu negocio con material publicitario físico, letreros y artículos promocionales de alto impacto.</p>
                </div>

                <!-- Servicio 4 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow duration-300 anim-fade-up" style="transition-delay: 400ms;">
                    <div class="w-14 h-14 bg-green-100 rounded-2xl flex items-center justify-center mb-6 text-green-600">
                        <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-3">Insumos y DIY</h3>
                    <p class="text-gray-500 text-sm">Venta de materiales, componentes electrónicos para proyectos escolares o de afición (DIY) y herramientas.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ================= SECCIÓN PORTAFOLIO ================= -->
    <section id="portafolio" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 anim-fade-up">
                <h2 class="text-3xl font-bold text-gray-900 mb-4">Trabajos Realizados</h2>
                <p class="text-gray-500 max-w-2xl mx-auto mb-6">Un vistazo a los pedidos y proyectos que hemos entregado con orgullo a nuestros clientes.</p>
                <div class="w-24 h-1 bg-blue-600 mx-auto rounded-full"></div>
            </div>

            <!-- Galería Grid -->
            <!-- COMENTARIO: Cambia la URL dentro de "src" de cada imagen por el enlace de tu propia foto -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                
                <!-- Item Portafolio 1 -->
                <div class="group relative rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 anim-fade-up">
                    <img src="https://images.unsplash.com/photo-1611162617474-5b21e879e113?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Corte MDF" class="w-full h-64 object-cover transform group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <h4 class="text-white font-bold text-lg">Letrero Corpóreo en MDF</h4>
                        <p class="text-gray-200 text-sm">Corte láser y pintura acrílica</p>
                    </div>
                </div>

                <!-- Item Portafolio 2 -->
                <div class="group relative rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 anim-fade-up" style="transition-delay: 100ms;">
                    <img src="https://images.unsplash.com/photo-1596461404969-9ae70f2830c1?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Papelería Creativa" class="w-full h-64 object-cover transform group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <h4 class="text-white font-bold text-lg">Cajas Personalizadas</h4>
                        <p class="text-gray-200 text-sm">Papelería creativa para cumpleaños</p>
                    </div>
                </div>

                <!-- Item Portafolio 3 -->
                <div class="group relative rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 anim-fade-up" style="transition-delay: 200ms;">
                    <img src="https://images.unsplash.com/photo-1628126235206-5260b9ea6441?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Souvenirs" class="w-full h-64 object-cover transform group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <h4 class="text-white font-bold text-lg">Souvenirs para Bodas</h4>
                        <p class="text-gray-200 text-sm">Detalles grabados a láser</p>
                    </div>
                </div>

                <!-- Item Portafolio 4 -->
                <div class="group relative rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 anim-fade-up">
                    <img src="https://images.unsplash.com/photo-1542744173-8e7e53415bb0?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Publicidad" class="w-full h-64 object-cover transform group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <h4 class="text-white font-bold text-lg">Material Publicitario</h4>
                        <p class="text-gray-200 text-sm">Impresión y diseño corporativo</p>
                    </div>
                </div>

                <!-- Item Portafolio 5 -->
                <div class="group relative rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 anim-fade-up" style="transition-delay: 100ms;">
                    <img src="https://images.unsplash.com/photo-1605806616949-1e87b487bc2a?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Toppers" class="w-full h-64 object-cover transform group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <h4 class="text-white font-bold text-lg">Toppers para Pasteles</h4>
                        <p class="text-gray-200 text-sm">Corte en acrílico y MDF</p>
                    </div>
                </div>

                <!-- Item Portafolio 6 -->
                <div class="group relative rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 anim-fade-up" style="transition-delay: 200ms;">
                    <img src="https://images.unsplash.com/photo-1517077304055-6e89abbf09b0?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Electrónica DIY" class="w-full h-64 object-cover transform group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <h4 class="text-white font-bold text-lg">Proyectos DIY</h4>
                        <p class="text-gray-200 text-sm">Insumos y electrónica básica</p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ================= SECCIÓN INSUMOS (DIY) ================= -->
    <section id="insumos" class="py-20 bg-blue-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center gap-12">
            <div class="md:w-1/2 anim-fade-up">
                <!-- COMENTARIO: Cambia la imagen del producto aquí -->
                <img src="https://images.unsplash.com/photo-1586075010923-2dd4570fb338?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Insumos Papelería" class="rounded-3xl shadow-xl w-full object-cover h-[400px]">
            </div>
            <div class="md:w-1/2 anim-fade-up" style="transition-delay: 200ms;">
                <h2 class="text-3xl font-bold text-gray-900 mb-6">Insumos de Papelería y Electrónica DIY</h2>
                <p class="text-gray-600 mb-6 leading-relaxed">
                    No solo creamos, también te damos las herramientas para que tú lo hagas. En nuestra tienda en Santa Ana encontrarás una amplia variedad de materiales:
                </p>
                        <section id="portafolio" class="py-20 bg-white">
                  <div class="container mx-auto px-4">
                    <div class="text-center mb-16 anim-fade-up">
                      <h2 class="text-3xl font-bold text-gray-900 mb-4">Trabajos Realizados</h2>
                      …
                    </div>
                
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                        …items…
                    </div>
                  </div>
                </section>        <ul class="space-y-4 mb-8">
                    <li class="flex items-center text-gray-700">
                        <svg class="w-6 h-6 text-blue-500 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                        Cartulinas especiales y papeles texturizados.
                    </li>
                    <li class="flex items-center text-gray-700">
                        <svg class="w-6 h-6 text-blue-500 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                        Láminas de MDF y Acrílico en varios grosores.
                    </li>
                    <li class="flex items-center text-gray-700">
                        <svg class="w-6 h-6 text-blue-500 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
                        Componentes electrónicos básicos (LEDs, motores, cables) para proyectos escolares.
                    </li>
                </ul>
                <a href="#contacto" class="inline-block bg-white text-blue-600 font-semibold px-6 py-3 rounded-full shadow-md hover:shadow-lg transition-shadow border border-blue-100">
                    Consultar Disponibilidad
                </a>
            </div>
        </div>        <section id="portafolio" class="py-20 bg-white">
          <div class="container mx-auto px-4">
            <div class="text-center mb-16 anim-fade-up">
              <h2 class="text-3xl font-bold text-gray-900 mb-4">Trabajos Realizados</h2>
              …
            </div>
        
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                …items…
            </div>
          </div>
        </section>
    </section>

    <!-- ================= SECCIÓN COTIZADOR (Interactivo) ================= -->
    <section id="cotizador" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-gray-50 rounded-[2.5rem] p-8 md:p-12 shadow-inner anim-fade-up">
                <div class="text-center mb-10">
                    <h2 class="text-3xl font-bold text-gray-900 mb-4">Calculadora de Presupuestos</h2>
                    <p class="text-gray-500">Cotiza tu trabajo en segundos. Selecciona tus opciones para ver un precio estimado (El precio final puede variar según la complejidad).</p>
                </div>

                <!-- Formulario interactivo -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
                    <!-- Selección de Servicio -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Tipo de Trabajo</label>
                        <select id="calc-servicio" class="w-full bg-white border border-gray-200 text-gray-700 py-3 px-4 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all">
                            <option value="0">Selecciona una opción...</option>
                            <option value="15">Corte MDF (Letrero/Caja)</option>
                            <option value="25">Corte Acrílico</option>
                            <option value="10">Papelería Creativa (Kit Básico)</option>
                            <option value="20">Material Publicitario</option>
                        </select>
                    </div>

                    <!-- Selección de Tamaño -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Tamaño / Cantidad</label>
                        <select id="calc-tamano" class="w-full bg-white border border-gray-200 text-gray-700 py-3 px-4 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all">
                            <option value="1">Pequeño / Pocas unidades (x1)</option>
                            <option value="1.5">Mediano / Varias unidades (x1.5)</option>
                            <option value="2.5">Grande / Por Mayor (x2.5)</option>
                        </select>
                    </div>
                </div>

                <div class="text-center">
                    <button onclick="calcularCotizacion()" class="bg-blue-600 text-white font-bold py-4 px-10 rounded-full hover:bg-blue-700 transition-colors shadow-lg transform hover:scale-105 duration-200">
                        Calcular Estimado
                    </button>
                </div>

                <!-- Resultado de la cotización -->
                <div id="resultado-cotizacion" class="mt-8 hidden p-6 bg-blue-100 rounded-2xl text-center border border-blue-200 transform transition-all duration-300">
                    <p class="text-blue-800 text-sm mb-1">Precio Estimado:</p>
                    <p class="text-4xl font-bold text-blue-900" id="precio-mostrado">$0.00</p>
                    <p class="text-xs text-blue-600 mt-2">*Este es un valor de referencia. Contáctanos para un presupuesto exacto.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ================= PIE DE PÁGINA (CONTACTO Y REDES) ================= -->
    <footer id="contacto" class="bg-gray-900 text-white pt-16 pb-8 rounded-t-[3rem]">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-12 mb-12">
                
                <!-- Info -->
                <div class="anim-fade-up">
                    <span class="font-bold text-2xl tracking-tight text-white mb-4 block">Cyber y Detalles <span class="text-blue-400">Azucena</span></span>
                    <p class="text-gray-400 mb-6 text-sm">
                        Transformamos tus ideas en productos tangibles con la mejor calidad en cortes y diseño en Santa Ana.
                    </p>
                </div>

                <!-- Contacto -->
                <div class="anim-fade-up" style="transition-delay: 100ms;">
                    <h4 class="text-lg font-bold mb-4">Contáctanos</h4>
                    <ul class="space-y-3 text-gray-400 text-sm">
                        <li class="flex items-center">
                            <svg class="w-5 h-5 mr-3 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                            Santa Ana Calle Gran Colombia entre 9 de Julio y Bolivar.
                        </li>
                        <li class="flex items-center">
                            <svg class="w-5 h-5 mr-3 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path></svg>
                            <!-- COMENTARIO: Cambia el número -->
                            +5593 987 81 3760
                        </li>
                        <li class="flex items-center">
                            <svg class="w-5 h-5 mr-3 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
                            microcomelec@gmail.com
                        </li>
                    </ul>
                </div>

                <!-- Redes Sociales -->
                <div class="anim-fade-up" style="transition-delay: 200ms;">
                    <h4 class="text-lg font-bold mb-4">Síguenos</h4>
                    <div class="flex space-x-4">
                        <!-- Facebook -->
                        <a href="https://www.facebook.com/share/1azQPDACw7/" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-blue-500 transition-colors">
                            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.469h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.469h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
                        </a>
                        <!-- Instagram -->
                        <a href="https://www.instagram.com/microcomelec?igsh=MTUyYmM5OWpqb2Zt" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-pink-500 transition-colors">
                            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
                        </a>
                        <!-- WhatsApp -->
                        <!-- COMENTARIO: Cambia el número de teléfono en el href -->
                        <a href="https://wa.me/message/STWH64X2A2UPF1" target="_blank" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-green-500 transition-colors">
                            <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448l-6.305 1.654zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.434 9.889-9.885.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.149-.669.149-.198.297-.768.967-.941 1.165-.173.198-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.5-.669-.51l-.57-.01c-.198 0-.52.074-.792.347-.272.297-1.04 1.016-1.04 2.479 0 1.463 1.065 2.876 1.213 3.074.149.198 2.095 3.2 5.076 4.487.709.306 1.263.489 1.694.626.712.226 1.36.194 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414z"/></svg>
                        </a>
                    </div>
                </div>
            </div>
            <div class="border-t border-gray-800 mt-8 pt-8 text-center text-sm text-gray-500">
                <p>&copy; 2026 Cyber y Detalles Azucena. Todos los derechos reservados.</p>
            </div>
        </div>
    </footer>

</div> <!-- Fin del contenedor principal -->

<!-- ================= SCRIPTS JAVASCRIPT ================= -->
<script>
    // 1. Menú Móvil (Hamburguesa)
    const btn = document.getElementById('mobile-menu-btn');
    const menu = document.getElementById('mobile-menu');

    btn.addEventListener('click', () => {
        menu.classList.toggle('hidden');
    });

    // Cerrar el menú móvil al hacer clic en un enlace
    const mobileLinks = menu.querySelectorAll('a');
    mobileLinks.forEach(link => {
        link.addEventListener('click', () => {
            menu.classList.add('hidden');
        });
    });

    // 2. Animaciones al hacer Scroll (Intersection Observer)
    const observerOptions = {
        root: null,
        rootMargin: '0px',
        threshold: 0.1
    };

    const observer = new IntersectionObserver((entries, observer) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('visible');
                // Dejar de observar una vez que se muestra para mejor rendimiento
                observer.unobserve(entry.target);
            }
        });
    }, observerOptions);

    // Seleccionar todos los elementos con la clase anim-fade-up
    document.querySelectorAll('.anim-fade-up').forEach((elem) => {
        observer.observe(elem);
    });

    // 3. Calculadora de Cotización Interactiva
    function calcularCotizacion() {
        const servicio = parseFloat(document.getElementById('calc-servicio').value);
        const tamano = parseFloat(document.getElementById('calc-tamano').value);
        const cajaResultado = document.getElementById('resultado-cotizacion');
        const precioMostrado = document.getElementById('precio-mostrado');

        // Validar que se haya seleccionado un servicio
        if (servicio === 0) {
            // Animación de error simple (agitar caja)
            const selectServicio = document.getElementById('calc-servicio');
            selectServicio.classList.add('border-red-500');
            setTimeout(() => selectServicio.classList.remove('border-red-500'), 1000);
            return;
        }

        // Lógica de cálculo básica (Precio base * Multiplicador de tamaño)
        const total = servicio * tamano;

        // Mostrar el resultado con un rango para ser profesionales (ej. +/- 15%)
        const min = (total * 0.85).toFixed(2);
        const max = (total * 1.15).toFixed(2);

        precioMostrado.innerText = `$${min} - $${max}`;
        
        // Mostrar la caja con animación
        cajaResultado.classList.remove('hidden');
        cajaResultado.classList.add('scale-100');
    }
</script>

</body>
</html>
