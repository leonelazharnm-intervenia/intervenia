<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test de Madurez Digital & Optimización IA</title>
    <!-- Tailwind CSS para diseño moderno -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Iconos FontAwesome para botones e indicadores -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap');
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
        }
        .progress-bar {
            transition: width 0.4s ease-in-out;
        }
    </style>
</head>
<body class="bg-slate-900 text-slate-100 min-h-screen flex flex-col justify-between">

    <!-- Header / Navbar -->
    <header class="border-b border-slate-800 bg-slate-950/80 backdrop-blur sticky top-0 z-50">
        <div class="max-w-5xl mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-3">
                <div class="bg-indigo-600 text-white p-2 rounded-lg font-bold text-xl tracking-wider shadow-lg shadow-indigo-500/20">
                    <i class="fa-solid fa-chart-line"></i>
                </div>
                <div>
                    <h1 class="text-lg font-bold text-white leading-tight">Consultoría de Optimización</h1>
                    <p class="text-xs text-indigo-400">Diagnóstico de Madurez Digital & IA</p>
                </div>
            </div>
            <span class="text-xs bg-slate-800 px-3 py-1.5 rounded-full border border-slate-700 text-slate-300 font-medium">
                Evalúa tu Empresa ⚡
            </span>
        </div>
    </header>

    <!-- Main Content -->
    <main class="flex-grow max-w-4xl w-full mx-auto px-4 py-8 flex flex-col justify-center">
        
        <!-- Welcome Screen -->
        <div id="welcome-screen" class="bg-slate-950/40 border border-slate-800 rounded-2xl p-6 md:p-10 shadow-2xl relative overflow-hidden">
            <div class="absolute -top-24 -right-24 w-48 h-48 bg-indigo-600/10 rounded-full blur-3xl"></div>
            <div class="absolute -bottom-24 -left-24 w-48 h-48 bg-emerald-600/10 rounded-full blur-3xl"></div>

            <div class="max-w-2xl">
                <span class="text-xs font-semibold uppercase tracking-wider bg-indigo-500/10 text-indigo-400 px-3 py-1 rounded-full border border-indigo-500/20">
                    Autodiagnóstico Express
                </span>
                <h2 class="text-3xl md:text-4xl font-extrabold text-white mt-4 tracking-tight leading-tight">
                    ¿Qué tan preparada está tu empresa para la era de la Inteligencia Artificial?
                </h2>
                <p class="text-slate-400 mt-4 text-base md:text-lg leading-relaxed">
                    Descubre tu nivel de madurez digital en solo 3 minutos. Identificaremos tus cuellos de botella operativos y te daremos recomendaciones personalizadas sobre automatización, planes de trabajo y software a integrar.
                </p>

                <!-- Formulario de Inicio -->
                <form id="start-form" class="mt-8 space-y-4 max-w-lg" onsubmit="event.preventDefault(); startDiagnostic();">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-2">Nombre completo</label>
                            <input type="text" id="lead-name" required placeholder="Ej. Carlos Pérez" class="w-full bg-slate-900 border border-slate-800 focus:border-indigo-500 rounded-xl px-4 py-3 text-slate-100 placeholder-slate-500 focus:outline-none transition duration-200">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-2">Nombre de la Empresa</label>
                            <input type="text" id="lead-company" required placeholder="Ej. Acma S.A.S" class="w-full bg-slate-900 border border-slate-800 focus:border-indigo-500 rounded-xl px-4 py-3 text-slate-100 placeholder-slate-500 focus:outline-none transition duration-200">
                        </div>
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-2">Correo Electrónico de Contacto</label>
                        <input type="email" id="lead-email" required placeholder="Ej. cperez@empresa.com" class="w-full bg-slate-900 border border-slate-800 focus:border-indigo-500 rounded-xl px-4 py-3 text-slate-100 placeholder-slate-500 focus:outline-none transition duration-200">
                    </div>

                    <button type="submit" class="w-full md:w-auto mt-2 inline-flex items-center justify-center bg-indigo-600 hover:bg-indigo-500 text-white font-semibold px-8 py-4 rounded-xl shadow-lg shadow-indigo-600/20 transition-all duration-200 transform hover:-translate-y-0.5">
                        Iniciar Diagnóstico Gratis
                        <i class="fa-solid fa-arrow-right ml-2.5"></i>
                    </button>
                </form>
            </div>
        </div>

        <!-- Diagnostic Wizard (Preguntas) -->
        <div id="quiz-container" class="hidden bg-slate-950/40 border border-slate-800 rounded-2xl p-6 md:p-10 shadow-2xl relative">
            
            <!-- Progress Header -->
            <div class="flex items-center justify-between mb-6">
                <span id="question-counter" class="text-xs font-bold text-indigo-400 uppercase tracking-widest">Pregunta 1 de 9</span>
                <span id="question-type-badge" class="text-xs bg-slate-800 px-2.5 py-1 rounded-md border border-slate-700 text-slate-400 font-medium">Selección Única</span>
            </div>
            
            <!-- Progress Bar -->
            <div class="w-full bg-slate-900 h-1.5 rounded-full overflow-hidden mb-8">
                <div id="quiz-progress" class="progress-bar bg-gradient-to-r from-indigo-500 to-emerald-500 h-full w-[0%]"></div>
            </div>

            <!-- Question Area -->
            <div id="question-box" class="min-h-[220px]">
                <h3 id="question-title" class="text-xl md:text-2xl font-bold text-white mb-6">Cargando pregunta...</h3>
                
                <!-- Opciones para preguntas tipo Test (A, B, C) -->
                <div id="options-container" class="space-y-3 hidden">
                    <!-- Dinámico -->
                </div>

                <!-- Input para preguntas abiertas -->
                <div id="open-question-container" class="space-y-3 hidden">
                    <textarea id="open-answer-input" rows="5" placeholder="Escribe tu respuesta aquí con el mayor detalle posible para un análisis más completo..." class="w-full bg-slate-900 border border-slate-800 focus:border-indigo-500 rounded-xl p-4 text-slate-100 placeholder-slate-500 focus:outline-none transition duration-200 text-base leading-relaxed"></textarea>
                    <p class="text-xs text-slate-500"><i class="fa-solid fa-circle-info mr-1"></i> Describir detalladamente nos ayuda a proponerte las herramientas y plantillas óptimas.</p>
                </div>
            </div>

            <!-- Navigation Buttons -->
            <div class="mt-8 pt-6 border-t border-slate-800 flex justify-between items-center">
                <button id="btn-prev" onclick="previousQuestion()" class="invisible inline-flex items-center text-sm font-semibold text-slate-400 hover:text-white transition duration-150">
                    <i class="fa-solid fa-arrow-left mr-2"></i> Anterior
                </button>
                
                <button id="btn-next" onclick="nextQuestion()" class="bg-indigo-600 hover:bg-indigo-500 text-white font-semibold px-6 py-3 rounded-xl transition duration-200 inline-flex items-center shadow-lg shadow-indigo-600/10">
                    Siguiente <i class="fa-solid fa-arrow-right ml-2"></i>
                </button>
            </div>
        </div>

        <!-- Results Dashboard -->
        <div id="results-screen" class="hidden bg-slate-950/50 border border-slate-800 rounded-2xl p-6 md:p-10 shadow-2xl relative">
            <div class="text-center max-w-xl mx-auto mb-10">
                <span class="text-xs font-bold uppercase tracking-widest text-emerald-400 bg-emerald-500/10 px-3.5 py-1.5 rounded-full border border-emerald-500/20">
                    Diagnóstico Completado 🎉
                </span>
                <h2 class="text-3xl font-extrabold text-white mt-4">Resultados para <span id="res-company-name" class="text-indigo-400">Tu Empresa</span></h2>
                <p class="text-slate-400 mt-2">Hemos analizado el perfil digital de tu negocio y este es su estado de madurez:</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                
                <!-- Left: Gauge & Level Badge -->
                <div class="lg:col-span-5 bg-slate-900/60 border border-slate-800 rounded-xl p-6 text-center flex flex-col items-center justify-center">
                    <div class="relative w-36 h-36 flex items-center justify-center mb-4">
                        <!-- Circulo exterior -->
                        <div class="absolute inset-0 rounded-full border-4 border-slate-800"></div>
                        <!-- Dinamismo del color del circulo -->
                        <div id="gauge-ring" class="absolute inset-0 rounded-full border-4 border-indigo-500 border-t-transparent animate-pulse"></div>
                        <div class="text-center z-10">
                            <span id="gauge-score" class="text-4xl font-extrabold text-white">12</span>
                            <span class="text-slate-400 text-xs block mt-0.5">Puntos de madurez</span>
                        </div>
                    </div>
                    
                    <h4 class="text-xs font-bold text-slate-400 uppercase tracking-widest">Nivel Diagnosticado:</h4>
                    <p id="level-badge" class="mt-2 text-xl font-extrabold tracking-tight px-4 py-1.5 rounded-lg">Cargando...</p>
                </div>

                <!-- Right: Detailed feedback -->
                <div class="lg:col-span-7 space-y-6">
                    <div>
                        <h3 class="text-lg font-bold text-white flex items-center">
                            <i class="fa-solid fa-circle-check text-emerald-400 mr-2.5"></i>
                            ¿Qué significa este resultado?
                        </h3>
                        <p id="level-description" class="text-slate-300 mt-2 text-sm leading-relaxed">
                            Cargando descripción detallada de tu nivel...
                        </p>
                    </div>

                    <div id="action-bullets" class="bg-slate-900/40 border border-slate-800/80 rounded-xl p-5 space-y-3.5">
                        <h4 class="text-xs font-bold text-indigo-400 uppercase tracking-wider">Plan de Acción Recomendado:</h4>
                        <!-- Dinámico -->
                    </div>
                </div>
            </div>

            <!-- Copyable summary / Next Steps -->
            <div class="mt-10 pt-8 border-t border-slate-800">
                <div class="bg-indigo-950/20 border border-indigo-900/40 rounded-xl p-5 md:p-6 flex flex-col md:flex-row items-center justify-between gap-6">
                    <div class="space-y-1 text-center md:text-left">
                        <h4 class="font-bold text-white text-base">¡Elige cómo enviar tu Diagnóstico!</h4>
                        <p class="text-slate-400 text-xs max-w-lg">Para que pueda analizar en detalle tu caso y estructurar tu formación, ruta de trabajo y software a integrar, envíame tu reporte utilizando uno de los siguientes canales directos:</p>
                    </div>
                    <div class="flex flex-col sm:flex-row gap-3 w-full md:w-auto">
                        <button onclick="sendViaWhatsApp()" class="w-full sm:w-auto inline-flex items-center justify-center bg-emerald-600 hover:bg-emerald-500 text-white font-semibold px-5 py-3 rounded-xl shadow-lg shadow-emerald-600/20 text-sm transition duration-200">
                            <i class="fa-brands fa-whatsapp mr-2 text-base"></i> Enviar por WhatsApp
                        </button>
                        <button onclick="sendViaEmail()" class="w-full sm:w-auto inline-flex items-center justify-center bg-indigo-600 hover:bg-indigo-500 text-white font-semibold px-5 py-3 rounded-xl shadow-lg shadow-indigo-600/20 text-sm transition duration-200">
                            <i class="fa-regular fa-envelope mr-2"></i> Enviar por Correo
                        </button>
                        <button onclick="copyResultsToClipboard()" class="w-full sm:w-auto inline-flex items-center justify-center bg-slate-800 hover:bg-slate-700 text-slate-200 font-semibold px-5 py-3 rounded-xl border border-slate-700 text-sm transition duration-200">
                            <i class="fa-regular fa-copy mr-2"></i> Copiar Texto
                        </button>
                    </div>
                </div>
            </div>
        </div>

    </main>

    <!-- Custom Modal / Notification (No alert) -->
    <div id="custom-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
        <div class="bg-slate-900 border border-slate-800 rounded-2xl max-w-md w-full p-6 shadow-2xl relative">
            <button onclick="closeModal()" class="absolute top-4 right-4 text-slate-500 hover:text-white transition">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
            <div id="modal-icon" class="w-12 h-12 rounded-full flex items-center justify-center text-2xl mx-auto mb-4 bg-indigo-500/10 text-indigo-400">
                <i class="fa-regular fa-bell"></i>
            </div>
            <h3 id="modal-title" class="text-lg font-bold text-white text-center">Título del Modal</h3>
            <p id="modal-message" class="text-sm text-slate-400 text-center mt-2 leading-relaxed">Mensaje del modal.</p>
            <div class="mt-6">
                <button onclick="closeModal()" class="w-full bg-slate-800 hover:bg-slate-700 text-white font-semibold py-2.5 rounded-xl text-sm transition">
                    Entendido
                </button>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="border-t border-slate-800 bg-slate-950 py-6">
        <div class="max-w-5xl mx-auto px-4 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs text-slate-500">
            <p>&copy; 2026 Tu Consultoría Digital. Todos los derechos reservados.</p>
            <div class="flex space-x-4">
                <span class="hover:text-slate-300">Formación en IA</span>
                <span>•</span>
                <span class="hover:text-slate-300">Rutas de Trabajo</span>
                <span>•</span>
                <span class="hover:text-slate-300">Integración de Software</span>
            </div>
        </div>
    </footer>

    <!-- JavaScript Application Logic -->
    <script>
        // ==========================================
        // CONFIGURACIÓN DEL CONSULTOR
        // ==========================================
        const CONFIG_CONSULTOR = {
            email: "leonelazharnm@gmail.com",       // Tu correo real donde quieres recibir diagnósticos
            whatsapp: "573044538846",                // Tu número de WhatsApp (sin '+' ni espacios, ej: 573044538846)
            web3forms_key: "3db923be-6b30-4309-aac6-1a29e1833449"           // Tu clave de acceso de Web3Forms
        };

        // Formulario Lead Data
        let leadData = {
            name: '',
            company: '',
            email: ''
        };

        // Estructura de preguntas
        const questions = [
            {
                id: 1,
                type: 'closed',
                question: '¿Cómo gestionan actualmente la información y el seguimiento de sus clientes?',
                options: [
                    { text: 'Papel, agendas físicas o carpetas locales de Excel (cada persona a su manera).', score: 1 },
                    { text: 'Un CRM básico o plantillas compartidas en la nube (Drive/OneDrive) pero sin automatizar.', score: 2 },
                    { text: 'CRM centralizado conectado con correos, campañas automáticas e informes estructurados.', score: 3 }
                ]
            },
            {
                id: 2,
                type: 'closed',
                question: '¿Qué porcentaje de sus procesos operativos rutinarios está automatizado hoy en día?',
                options: [
                    { text: 'Ninguno. Todo se hace mediante tareas manuales y repetitivas diarias.', score: 1 },
                    { text: 'Algunos procesos aislados (por ejemplo, respuestas automáticas básicas de correo).', score: 2 },
                    { text: 'La mayoría de procesos clave se ejecutan con automatizaciones o integraciones en la nube.', score: 3 }
                ]
            },
            {
                id: 3,
                type: 'closed',
                question: '¿De qué forma se comunica y colabora internamente el equipo de trabajo?',
                options: [
                    { text: 'Exclusivamente por llamadas directas, WhatsApp personal o reuniones de pasillo sin registro.', score: 1 },
                    { text: 'Usamos herramientas de comunicación grupal (Teams/Slack), pero el trabajo sigue disperso en correos.', score: 2 },
                    { text: 'Plataformas de gestión colaborativa organizadas por proyectos con flujos claros de tareas.', score: 3 }
                ]
            },
            {
                id: 4,
                type: 'closed',
                question: '¿Cuál es el nivel actual de capacitación de tu equipo en herramientas digitales modernas e Inteligencia Artificial?',
                options: [
                    { text: 'Nulo o muy bajo. No se usan estas herramientas o existe resistencia al cambio.', score: 1 },
                    { text: 'Medio. Algunos miembros usan herramientas o ChatGPT de manera informal para tareas puntuales.', score: 2 },
                    { text: 'Alto. El equipo tiene mentalidad digital e integra IA habitualmente en su flujo productivo diario.', score: 3 }
                ]
            },
            {
                id: 5,
                type: 'closed',
                question: '¿Cómo toman las decisiones de negocio los líderes de la empresa?',
                options: [
                    { text: 'Basándonos puramente en la intuición, experiencia previa y el día a día operativo.', score: 1 },
                    { text: 'Revisamos reportes manuales que el equipo genera semanal o mensualmente.', score: 2 },
                    { text: 'Analizamos paneles de control (dashboards) en tiempo real con datos integrados.', score: 3 }
                ]
            },
            {
                id: 6,
                type: 'closed',
                question: '¿Han explorado o estructurado alguna política de uso de IA para la productividad corporativa?',
                options: [
                    { text: 'No, no sabemos cómo aplicarlo o nos preocupa la seguridad de los datos.', score: 1 },
                    { text: 'Sí, pero de forma individual por iniciativa propia de cada colaborador, sin lineamientos.', score: 2 },
                    { text: 'Sí, tenemos pautas claras y procesos identificados para potenciar con IA.', score: 3 }
                ]
            },
            {
                id: 7,
                type: 'open',
                question: '¿Cómo se llevan a cabo los procesos más manuales o repetitivos en tu empresa actualmente? Descríbelo brevemente.',
                placeholder: 'Ejemplo: Pasamos facturas a mano de un papel a un Excel y luego lo subimos al sistema contable uno por uno...'
            },
            {
                id: 8,
                type: 'open',
                question: '¿Qué tarea u operación diaria consideras que es la que consume más tiempo de tu equipo?',
                placeholder: 'Ejemplo: La redacción de propuestas comerciales personalizadas o la conciliación de pagos de clientes...'
            },
            {
                id: 9,
                type: 'open',
                question: '¿Cuál consideras que es el principal obstáculo para digitalizar o integrar IA en tu negocio hoy en día?',
                placeholder: 'Ejemplo: Falta de conocimiento técnico del equipo, temor al costo de implementación o no saber por dónde empezar...'
            }
        ];

        let currentQuestionIndex = 0;
        let answers = {}; // Almacena las respuestas seleccionadas o escritas

        // Iniciar diagnóstico
        function startDiagnostic() {
            leadData.name = document.getElementById('lead-name').value.trim();
            leadData.company = document.getElementById('lead-company').value.trim();
            leadData.email = document.getElementById('lead-email').value.trim();

            if (!leadData.name || !leadData.company || !leadData.email) {
                showNotification("Campos incompletos", "Por favor completa tus datos para generar un reporte válido.", "error");
                return;
            }

            document.getElementById('welcome-screen').classList.add('hidden');
            document.getElementById('quiz-container').classList.remove('hidden');
            
            currentQuestionIndex = 0;
            answers = {};
            loadQuestion();
        }

        // Cargar pregunta según índice
        function loadQuestion() {
            const currentQuestion = questions[currentQuestionIndex];
            
            // Actualizar interfaz
            document.getElementById('question-counter').innerText = `Pregunta ${currentQuestionIndex + 1} de ${questions.length}`;
            document.getElementById('question-title').innerText = currentQuestion.question;
            
            // Animación / progreso de la barra
            const progressPercent = ((currentQuestionIndex) / questions.length) * 100;
            document.getElementById('quiz-progress').style.width = `${progressPercent}%`;

            // Configurar tipo de input
            const optionsContainer = document.getElementById('options-container');
            const openQuestionContainer = document.getElementById('open-question-container');
            const typeBadge = document.getElementById('question-type-badge');

            if (currentQuestion.type === 'closed') {
                typeBadge.innerText = "Selección Única";
                typeBadge.className = "text-xs bg-indigo-500/10 px-2.5 py-1 rounded-md border border-indigo-500/20 text-indigo-400 font-medium";
                
                optionsContainer.classList.remove('hidden');
                openQuestionContainer.classList.add('hidden');
                
                // Renderizar opciones cerradas
                optionsContainer.innerHTML = '';
                currentQuestion.options.forEach((opt, idx) => {
                    const optionChar = String.fromCharCode(65 + idx); // A, B, C
                    const isSelected = answers[currentQuestion.id] && answers[currentQuestion.id].text === opt.text;
                    
                    const btn = document.createElement('button');
                    btn.className = `w-full text-left p-4 rounded-xl border transition-all duration-200 flex items-start space-x-3.5 ${
                        isSelected 
                        ? 'bg-indigo-600/20 border-indigo-500 text-white shadow-lg shadow-indigo-500/5' 
                        : 'bg-slate-900/60 border-slate-800 hover:border-slate-700 text-slate-300'
                    }`;
                    btn.onclick = () => selectOption(currentQuestion.id, opt);
                    
                    btn.innerHTML = `
                        <span class="flex-shrink-0 w-6 h-6 rounded-lg ${isSelected ? 'bg-indigo-600 text-white' : 'bg-slate-800 text-slate-400'} flex items-center justify-center font-bold text-xs">
                            ${optionChar}
                        </span>
                        <span class="text-sm font-medium leading-relaxed">${opt.text}</span>
                    `;
                    optionsContainer.appendChild(btn);
                });
            } else {
                typeBadge.innerText = "Pregunta Abierta";
                typeBadge.className = "text-xs bg-emerald-500/10 px-2.5 py-1 rounded-md border border-emerald-500/20 text-emerald-400 font-medium";
                
                optionsContainer.classList.add('hidden');
                openQuestionContainer.classList.remove('hidden');
                
                const input = document.getElementById('open-answer-input');
                input.placeholder = currentQuestion.placeholder;
                input.value = answers[currentQuestion.id] || '';
            }

            // Manejo de visibilidad del botón Anterior
            const btnPrev = document.getElementById('btn-prev');
            if (currentQuestionIndex === 0) {
                btnPrev.classList.add('invisible');
            } else {
                btnPrev.classList.remove('invisible');
            }

            // Cambiar texto de botón Siguiente al final
            const btnNext = document.getElementById('btn-next');
            if (currentQuestionIndex === questions.length - 1) {
                btnNext.innerHTML = `Finalizar Diagnóstico <i class="fa-solid fa-square-check ml-2"></i>`;
                btnNext.className = "bg-emerald-600 hover:bg-emerald-500 text-white font-semibold px-6 py-3 rounded-xl transition duration-200 inline-flex items-center shadow-lg shadow-emerald-600/10";
            } else {
                btnNext.innerHTML = `Siguiente <i class="fa-solid fa-arrow-right ml-2"></i>`;
                btnNext.className = "bg-indigo-600 hover:bg-indigo-500 text-white font-semibold px-6 py-3 rounded-xl transition duration-200 inline-flex items-center shadow-lg shadow-indigo-600/10";
            }
        }

        // Selección de opción de tipo cerrado
        function selectOption(questionId, option) {
            answers[questionId] = option;
            loadQuestion();
        }

        // Ir a pregunta anterior
        function previousQuestion() {
            if (currentQuestionIndex > 0) {
                const currentQuestion = questions[currentQuestionIndex];
                if (currentQuestion.type === 'open') {
                    answers[currentQuestion.id] = document.getElementById('open-answer-input').value.trim();
                }

                currentQuestionIndex--;
                loadQuestion();
            }
        }

        // Siguiente pregunta / Finalizar
        function nextQuestion() {
            const currentQuestion = questions[currentQuestionIndex];

            // Validar si ha respondido
            if (currentQuestion.type === 'closed' && !answers[currentQuestion.id]) {
                showNotification("Respuesta requerida", "Por favor selecciona una de las opciones para continuar.", "info");
                return;
            } else if (currentQuestion.type === 'open') {
                const val = document.getElementById('open-answer-input').value.trim();
                if (!val) {
                    showNotification("Cuéntanos un poco", "Es muy valioso que nos cuentes este detalle operativo para tu plan personalizado de IA.", "info");
                    return;
                }
                answers[currentQuestion.id] = val;
            }

            if (currentQuestionIndex < questions.length - 1) {
                currentQuestionIndex++;
                loadQuestion();
            } else {
                calculateResults();
            }
        }

        // Calcular puntuación y nivel
        function calculateResults() {
            let score = 0;

            questions.forEach(q => {
                if (q.type === 'closed' && answers[q.id]) {
                    score += answers[q.id].score;
                }
            });

            document.getElementById('quiz-container').classList.add('hidden');
            document.getElementById('results-screen').classList.remove('hidden');

            document.getElementById('res-company-name').innerText = leadData.company;
            document.getElementById('gauge-score').innerText = score;

            const levelBadge = document.getElementById('level-badge');
            const levelDescription = document.getElementById('level-description');
            const actionBullets = document.getElementById('action-bullets');
            const gaugeRing = document.getElementById('gauge-ring');

            levelBadge.className = "mt-2 text-xl font-extrabold tracking-tight px-4 py-1.5 rounded-lg";

            if (score <= 9) {
                levelBadge.innerText = "Nivel Bajo: ¡Necesitas integrar tecnología ya!";
                levelBadge.classList.add('bg-red-500/10', 'text-red-400', 'border', 'border-red-500/20');
                gaugeRing.className = "absolute inset-0 rounded-full border-4 border-red-500 border-t-transparent animate-pulse";
                
                levelDescription.innerHTML = `
                    Tu empresa se encuentra en una fase muy temprana de digitalización, donde el esfuerzo manual es el protagonista absoluto. Estás perdiendo competitividad debido a procesos lentos, desconectados y sin soporte de software de automatización. 
                    <br><br>
                    <strong>¿Qué hacemos juntos?</strong> Realizamos un diagnóstico inicial profundo de tus ineficiencias, creamos capacitaciones y formaciones adaptadas a tu equipo en Inteligencia Artificial y te entregamos plantillas y rutas de trabajo rápidas para automatizar tus flujos clave.
                `;

                actionBullets.innerHTML = `
                    <h4 class="text-xs font-bold text-red-400 uppercase tracking-wider">Plan de Acción Recomendado:</h4>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-red-400 mt-1">•</span>
                        <p><strong>Auditoría de Procesos:</strong> Análisis detallado paso a paso para identificar y eliminar tareas que no aportan valor.</p>
                    </div>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-red-400 mt-1">•</span>
                        <p><strong>Formación en IA desde Cero:</strong> Talleres prácticos e interactivos para que tu equipo aprenda a usar Copilots y GPTs de manera segura.</p>
                    </div>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-red-400 mt-1">•</span>
                        <p><strong>Implementación de Plantillas Operativas:</strong> Creación de hojas de trabajo colaborativas y herramientas cloud básicas integradas para ordenar la data.</p>
                    </div>
                `;
            } else if (score >= 10 && score <= 14) {
                levelBadge.innerText = "Nivel Medio: Madurez Digital Moderada";
                levelBadge.classList.add('bg-amber-500/10', 'text-amber-400', 'border', 'border-amber-500/20');
                gaugeRing.className = "absolute inset-0 rounded-full border-4 border-amber-500 border-t-transparent animate-pulse";

                levelDescription.innerHTML = `
                    Tu empresa ya utiliza herramientas digitales para comunicarse y gestionar parcialmente sus procesos. Sin embargo, existe una falta de integración y sistematización. Operan con "islas tecnológicas" que ralentizan el flujo de información y evitan que la Inteligencia Artificial despliegue su máximo potencial.
                    <br><br>
                    <strong>¿Qué hacemos juntos?</strong> Formulamos rutas de optimización robustas, conectamos tus herramientas actuales (CRM, correo, ERP) y preparamos a tu personal con capacitaciones avanzadas en automatización de flujos y generación inteligente de reportes.
                `;

                actionBullets.innerHTML = `
                    <h4 class="text-xs font-bold text-amber-400 uppercase tracking-wider">Plan de Acción Recomendado:</h4>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-amber-400 mt-1">•</span>
                        <p><strong>Sistematización e Integración:</strong> Conexión de herramientas clave mediante automatizaciones para evitar duplicación de datos manuales.</p>
                    </div>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-amber-400 mt-1">•</span>
                        <p><strong>Formación Especializada en IA:</strong> Capacitación para automatizar tareas repetitivas complejas (generación de contenido, atención a leads de primer nivel).</p>
                    </div>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-amber-400 mt-1">•</span>
                        <p><strong>Establecimiento de una Ruta Digital:</strong> Plan claro para escalar hacia la automatización total sin perder el control de la operación.</p>
                    </div>
                `;
            } else {
                levelBadge.innerText = "Nivel Alto: Eficiente pero con brecha de Liderazgo";
                levelBadge.classList.add('bg-emerald-500/10', 'text-emerald-400', 'border', 'border-emerald-500/20');
                gaugeRing.className = "absolute inset-0 rounded-full border-4 border-emerald-500 border-t-transparent animate-pulse";

                levelDescription.innerHTML = `
                    ¡Felicidades! Cuentas con herramientas consolidadas e integras tecnología de forma eficiente en las operaciones rutinarias. Sin embargo, para mantenerte a la vanguardia, es imperativo fortalecer tus habilidades de liderazgo e innovación tecnológica para aprovechar la IA generativa de forma estratégica.
                    <br><br>
                    <strong>¿Qué hacemos juntos?</strong> Te ayudamos a liderar con éxito la transformación profunda, definiendo planes estratégicos de IA a nivel corporativo, capacitando a tus mandos altos y medios en gobierno de datos de IA y estructurando las próximas tecnologías disruptivas para que tu negocio continúe creciendo.
                `;

                actionBullets.innerHTML = `
                    <h4 class="text-xs font-bold text-emerald-400 uppercase tracking-wider">Plan de Acción Recomendado:</h4>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-emerald-400 mt-1">•</span>
                        <p><strong>Capacitación Ejecutiva en IA & Liderazgo:</strong> Formación en estrategia, gobernanza y ética en Inteligencia Artificial aplicada a la toma de decisiones.</p>
                    </div>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-emerald-400 mt-1">•</span>
                        <p><strong>Despliegue de IA a Medida:</strong> Diseño de prototipos avanzados utilizando modelos de lenguaje o integraciones profundas en tus sistemas.</p>
                    </div>
                    <div class="flex items-start space-x-2 text-sm text-slate-300">
                        <span class="text-emerald-400 mt-1">•</span>
                        <p><strong>Estructura de Equipos Ágiles:</strong> Implementación de flujos de trabajo orientados a la mejora continua y automatizaciones complejas.</p>
                    </div>
                `;
            }

            // Enviar datos en segundo plano automáticamente si Web3Forms está configurado
            sendSilentBackgroundData();
        }

        // Generar texto estructurado para el reporte del consultor
        function generateReportText() {
            let score = 0;
            questions.forEach(q => {
                if (q.type === 'closed' && answers[q.id]) {
                    score += answers[q.id].score;
                }
            });

            let level = score <= 9 ? "Bajo: ¡Necesita tecnología YA!" : (score <= 14 ? "Medio: Madurez moderada" : "Alto: Brecha de Liderazgo");

            let report = `=========================================
DIAGNÓSTICO DE MADUREZ DIGITAL & IA
=========================================
CLIENTE: ${leadData.name}
EMPRESA: ${leadData.company}
CORREO: ${leadData.email}
FECHA: ${new Date().toLocaleDateString()}
-----------------------------------------
PUNTUACIÓN CUANTITATIVA: ${score}/18 Puntos
NIVEL DE MADUREZ: ${level}
-----------------------------------------
RESPUESTAS DETALLADAS:
`;
            
            questions.forEach((q, index) => {
                report += `\n${index + 1}. ${q.question}\n`;
                if (q.type === 'closed') {
                    report += `   Respuesta: ${answers[q.id] ? answers[q.id].text : 'No respondida'} (Puntos: ${answers[q.id] ? answers[q.id].score : 0})\n`;
                } else {
                    report += `   Respuesta abierta: ${answers[q.id] || 'No respondida'}\n`;
                }
            });

            report += `\n=========================================
Generado de forma automática por el Asistente de Optimización Digital.`;
            return report;
        }

        // Copiar resultados al portapapeles
        function copyResultsToClipboard() {
            const textToCopy = generateReportText();
            const el = document.createElement('textarea');
            el.value = textToCopy;
            el.setAttribute('readonly', '');
            el.style.position = 'absolute';
            el.style.left = '-9999px';
            document.body.appendChild(el);
            el.select();
            
            try {
                const successful = document.execCommand('copy');
                document.body.removeChild(el);
                if (successful) {
                    showNotification("¡Copiado al Portapapeles!", "El reporte se copió con éxito. Ahora puedes pegarlo y compartirlo con nosotros.", "success");
                } else {
                    showNotification("Error al copiar", "No pudimos copiarlo automáticamente. Inténtalo seleccionando el texto manualmente.", "error");
                }
            } catch (err) {
                document.body.removeChild(el);
                showNotification("Error", "Error técnico al copiar el reporte.", "error");
            }
        }

        // Integración 1: Envío Directo a WhatsApp
        function sendViaWhatsApp() {
            const reportText = generateReportText();
            const intro = `¡Hola! Acabo de completar mi Diagnóstico de Madurez Digital y aquí tienes mis resultados:\n\n`;
            const encodedText = encodeURIComponent(intro + reportText);
            const whatsappUrl = `https://wa.me/${CONFIG_CONSULTOR.whatsapp}?text=${encodedText}`;
            
            window.open(whatsappUrl, '_blank');
        }

        // Integración 2: Envío por correo pre-rellenado (Mailto)
        function sendViaEmail() {
            const reportText = generateReportText();
            const subject = encodeURIComponent(`Diagnóstico de Madurez Digital - ${leadData.company}`);
            const body = encodeURIComponent(reportText);
            const mailtoUrl = `mailto:${CONFIG_CONSULTOR.email}?subject=${subject}&body=${body}`;
            
            window.location.href = mailtoUrl;
        }

        // Integración 3: Envío automático y silencioso por API (Web3Forms)
        function sendSilentBackgroundData() {
            if (!CONFIG_CONSULTOR.web3forms_key) {
                return; // Si no hay Key, no hace nada
            }

            const report = generateReportText();

            fetch('https://api.web3forms.com/submit', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Accept': 'application/json'
                },
                body: JSON.stringify({
                    access_key: CONFIG_CONSULTOR.web3forms_key,
                    subject: `Nuevo Diagnóstico de IA: ${leadData.company} (${leadData.name})`,
                    from_name: "Diagnosticador de Madurez Digital",
                    name: leadData.name,
                    email: leadData.email,
                    company: leadData.company,
                    message: report
                })
            })
            .then(res => res.json())
            .then(data => {
                if(data.success) {
                    console.log("Datos transmitidos exitosamente a través de Web3Forms API.");
                }
            })
            .catch(err => console.log("Error al transmitir datos en segundo plano:", err));
        }

        // Modal Custom Helper
        function showNotification(title, message, type) {
            const modal = document.getElementById('custom-modal');
            const mTitle = document.getElementById('modal-title');
            const mMessage = document.getElementById('modal-message');
            const mIcon = document.getElementById('modal-icon');

            mTitle.innerText = title;
            mMessage.innerText = message;

            mIcon.className = "w-12 h-12 rounded-full flex items-center justify-center text-2xl mx-auto mb-4 ";
            if (type === 'success') {
                mIcon.classList.add('bg-emerald-500/10', 'text-emerald-400');
                mIcon.innerHTML = '<i class="fa-regular fa-circle-check"></i>';
            } else if (type === 'error') {
                mIcon.classList.add('bg-red-500/10', 'text-red-400');
                mIcon.innerHTML = '<i class="fa-solid fa-triangle-exclamation"></i>';
            } else {
                mIcon.classList.add('bg-indigo-500/10', 'text-indigo-400');
                mIcon.innerHTML = '<i class="fa-regular fa-bell"></i>';
            }

            modal.classList.remove('hidden');
        }

        function closeModal() {
            document.getElementById('custom-modal').classList.add('hidden');
        }
    </script>
</body>
</html>
