 SPA is designed as a single-page scrolling portfolio. It starts with a strong Hero section highlighting key achievements. A sticky navigation bar allows quick access to thematic sections: a professional summary, an interactive timeline for experience (details collapse/expand on click), a visual skills dashboard with charts, and simple sections for education and languages. This structure was chosen to provide a quick, scannable overview for busy recruiters, while allowing them to drill down into details interactively, which is more engaging than a static document. -->
    <!-- Visualization & Content Choices: 
        - Experience -> Goal: Organize chronological data -> Presentation: Interactive vertical timeline (HTML/Tailwind) -> Interaction: Click to expand/collapse details (JS) -> Justification: Prevents information overload, allows user-controlled exploration.
        - Methodologies -> Goal: Compare proficiency -> Presentation: Radar Chart (Chart.js) -> Interaction: Hover tooltips -> Justification: Shows multi-variable strengths in a single, easy-to-grasp visual.
        - Tools -> Goal: Inform on technical skills -> Presentation: Horizontal Bar Chart (Chart.js) -> Interaction: Hover tooltips -> Justification: Clearly compares proficiency across different tools.
        - Certifications -> Goal: Organize credentials -> Presentation: Grid card layout (HTML/Tailwind) -> Interaction: None -> Justification: Clean, modern, and scannable presentation.
        - Languages -> Goal: Inform on proficiency -> Presentation: List with visual progress bars (HTML/Tailwind) -> Interaction: None -> Justification: Simple and immediate visual feedback.
    -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .chart-container {
            position: relative;
            margin: auto;
            height: 350px;
            width: 100%;
            max-width: 500px;
        }
        .timeline-item:last-child .timeline-line {<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CV Interactivo - Mario Amaya</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Calm Professional Blue -->
    <!-- Application Structure Plan: The
            display: none;
        }
        .nav-link-active {
            color: #2563eb; /* text-blue-600 */
            font-weight: 600;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-700">

    <header id="header" class="bg-slate-50/80 backdrop-blur-lg sticky top-0 z-50">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold text-slate-800">
                Mario Amaya
            </div>
            <div class="hidden md:flex space-x-8">
                <a href="#resumen" class="nav-link text-slate-600 hover:text-blue-600 transition-colors">Resumen</a>
                <a href="#experiencia" class="nav-link text-slate-600 hover:text-blue-600 transition-colors">Experiencia</a>
                <a href="#habilidades" class="nav-link text-slate-600 hover:text-blue-600 transition-colors">Habilidades</a>
                <a href="#educacion" class="nav-link text-slate-600 hover:text-blue-600 transition-colors">Educación</a>
            </div>
            <a href="mailto:gabriel_gabrieel@hotmail.com" class="hidden md:block bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition-colors">Contactar</a>
        </nav>
    </header>

    <main class="container mx-auto px-6">
        <section id="hero" class="text-center py-20 md:py-32">
            <h1 class="text-4xl md:text-6xl font-bold text-slate-800 mb-4">Agility Master & Delivery Lead</h1>
            <p class="text-lg md:text-xl text-slate-600 max-w-3xl mx-auto mb-8">Experto en la gestión y entrega de proyectos digitales complejos, transformando equipos y optimizando el valor de negocio.</p>
            <div class="flex flex-col md:flex-row justify-center items-center gap-8 mb-12">
                <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200 text-center">
                    <p class="text-3xl font-bold text-blue-600">25%</p>
                    <p class="text-slate-500">Reducción de Lead Time</p>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200 text-center">
                    <p class="text-3xl font-bold text-blue-600">25%</p>
                    <p class="text-slate-500">Incremento de Velocidad</p>
                </div>
            </div>
            <div class="flex justify-center space-x-4">
                <a href="https://www.linkedin.com/in/mario-amaya-ba5210ab" target="_blank" class="bg-slate-200 text-slate-700 px-6 py-3 rounded-lg hover:bg-slate-300 transition-colors font-semibold">LinkedIn</a>
                <a href="mailto:gabriel_gabrieel@hotmail.com" class="bg-blue-600 text-white px-6 py-3 rounded-lg hover:bg-blue-700 transition-colors font-semibold">Envíame un email</a>
            </div>
        </section>

        <section id="resumen" class="py-20 scroll-mt-20">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-slate-800">Resumen Profesional</h2>
                <p class="text-slate-500 mt-2">Mi enfoque y filosofía de trabajo.</p>
            </div>
            <div class="max-w-4xl mx-auto bg-white p-8 rounded-xl shadow-sm border border-slate-200">
                <p class="text-lg text-slate-600 leading-relaxed">
                    Agility Master con más de 6 años de experiencia en la gestión exitosa de la entrega de proyectos y productos digitales complejos. Experto en la implementación de Scrum, Kanban y SAFe, con un dominio avanzado de métricas y herramientas como EazyBI. Mi enfoque se centra en la optimización de procesos de extremo a extremo, la gestión de riesgos y la comunicación estratégica con stakeholders. Logros clave incluyen la **reducción del Lead Time de funcionalidades en un 25%** y un **incremento en la velocidad del equipo del 25%** en un trimestre. Mi pasión es liderar y coordinar equipos multidisciplinarios para alcanzar los objetivos de negocio.
                </p>
            </div>
        </section>

        <section id="experiencia" class="py-20 scroll-mt-20">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-slate-800">Experiencia Profesional</h2>
                <p class="text-slate-500 mt-2">Un recorrido por mi trayectoria. Haz clic en cada puesto para ver los detalles.</p>
            </div>
            <div class="max-w-4xl mx-auto">
                <div class="relative">
                    <!-- Timeline Items -->
                    <div class="timeline-item mb-8">
                        <div class="flex items-center mb-2">
                            <div class="w-8 h-8 bg-blue-600 rounded-full flex items-center justify-center text-white font-bold z-10">1</div>
                            <div class="flex-grow border-t-2 border-slate-200 ml-4"></div>
                        </div>
                        <div class="ml-4 pl-8 border-l-2 border-slate-200 timeline-line pb-8">
                            <div class="experience-header cursor-pointer">
                                <p class="text-xs text-slate-500">Ene 2025 – Presente</p>
                                <h3 class="text-xl font-semibold text-slate-800">Agile Coach</h3>
                                <p class="text-md text-slate-600">Sngular</p>
                            </div>
                            <div class="experience-details hidden mt-4 space-y-2 text-slate-600">
                                <p>• **Gestión Estratégica:** Definí y optimicé flujos de trabajo de extremo a extremo para mejorar la predictibilidad y la entrega de valor.</p>
                                <p>• **Coordinación de Programas:** Conduje ceremonias de PI Planning para alinear a múltiples equipos con los objetivos estratégicos.</p>
                                <p>• **Informes y Métricas:** Implementé y di seguimiento a métricas clave (lead time, cycle time) utilizando EazyBI.</p>
                                <p>• **Control y Herramientas:** Administré expertamente la arquitectura de Jira, creando flujos de trabajo complejos y automatizaciones.</p>
                                <p>• **Rol de Release Controller:** Coordiné y aseguré la correcta integración y despliegue de las nuevas versiones.</p>
                            </div>
                        </div>
                    </div>

                    <div class="timeline-item mb-8">
                        <div class="flex items-center mb-2">
                            <div class="w-8 h-8 bg-blue-600 rounded-full flex items-center justify-center text-white font-bold z-10">2</div>
                            <div class="flex-grow border-t-2 border-slate-200 ml-4"></div>
                        </div>
                        <div class="ml-4 pl-8 border-l-2 border-slate-200 timeline-line pb-8">
                            <div class="experience-header cursor-pointer">
                                <p class="text-xs text-slate-500">Ene 2023 – Sep 2024</p>
                                <h3 class="text-xl font-semibold text-slate-800">Agility Master / Delivery Lead</h3>
                                <p class="text-md text-slate-600">Apply Digital</p>
                            </div>
                            <div class="experience-details hidden mt-4 space-y-2 text-slate-600">
                                <p>• **Liderazgo de la Entrega:** Encabecé la adopción de prácticas ágiles, identificando y resolviendo anti-patrones.</p>
                                <p>• **Planificación y Coordinación:** Desempeñé un papel fundamental como Coordinador de Planificación del PI.</p>
                                <p>• **Gestión de Proyectos:** Definí el plan de proyecto, delineando el alcance, los hitos clave y los entregables.</p>
                                <p>• **Integración de Clientes:** Asistí activamente en la integración de nuevos clientes y en el inicio de proyectos.</p>
                            </div>
                        </div>
                    </div>

                    <div class="timeline-item mb-8">
                        <div class="flex items-center mb-2">
                            <div class="w-8 h-8 bg-blue-600 rounded-full flex items-center justify-center text-white font-bold z-10">3</div>
                            <div class="flex-grow border-t-2 border-slate-200 ml-4"></div>
                        </div>
                        <div class="ml-4 pl-8 border-l-2 border-slate-200 timeline-line pb-8">
                           <div class="experience-header cursor-pointer">
                                <p class="text-xs text-slate-500">Feb 2021 – Dic 2022</p>
                                <h3 class="text-xl font-semibold text-slate-800">Delivery Lead / RTE</h3>
                                <p class="text-md text-slate-600">Octobot</p>
                            </div>
                            <div class="experience-details hidden mt-4 space-y-2 text-slate-600">
                                <p>• **Mejora Continua:** Desafié los procesos existentes para mejorar la calidad, la predictibilidad y la velocidad de entrega.</p>
                                <p>• **Coordinación de Programas:** Facilité reuniones a nivel de programa (Scrum de Scrums, demos, PI Planning, etc.).</p>
                                <p>• **Gestión de Dependencias:** Realicé una evaluación constante y gestioné dependencias para abordar proactivamente los riesgos.</p>
                                <p>• **Soporte y Orientación:** Ayudé al Product Manager a gestionar los objetivos del Producto y guié al equipo en la estimación.</p>
                            </div>
                        </div>
                    </div>

                    <div class="timeline-item mb-8">
                        <div class="flex items-center mb-2">
                            <div class="w-8 h-8 bg-blue-600 rounded-full flex items-center justify-center text-white font-bold z-10">4</div>
                            <div class="flex-grow border-t-2 border-slate-200 ml-4"></div>
                        </div>
                        <div class="ml-4 pl-8 border-l-2 border-slate-200 timeline-line pb-8">
                           <div class="experience-header cursor-pointer">
                                <p class="text-xs text-slate-500">Ene 2019 – Ene 2021</p>
                                <h3 class="text-xl font-semibold text-slate-800">Scrum Master / Agile Coach</h3>
                                <p class="text-md text-slate-600">Walmart</p>
                            </div>
                            <div class="experience-details hidden mt-4 space-y-2 text-slate-600">
                                <p>• **Gestión de Proyectos:** Manejé con éxito proyectos ágiles desde su inicio hasta su entrega.</p>
                                <p>• **Visibilidad y Control:** Administré Jira e implementé métricas para monitorear la velocidad y previsibilidad del equipo.</p>
                                <p>• **Gestión de Impedimentos:** Solventé proactivamente los problemas que obstaculizaban el cumplimiento de los Sprints.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="habilidades" class="py-20 bg-white scroll-mt-20 -mx-6 px-6">
            <div class="container mx-auto">
                <div class="text-center mb-16">
                    <h2 class="text-3xl font-bold text-slate-800">Habilidades y Certificaciones</h2>
                    <p class="text-slate-500 mt-2">Mis competencias y herramientas de trabajo.</p>
                </div>
                <div class="grid md:grid-cols-2 gap-16 items-center">
                    <div>
                        <h3 class="text-2xl font-semibold text-slate-800 mb-4 text-center">Metodologías y Marcos de Trabajo</h3>
                        <div class="chart-container">
                            <canvas id="frameworksChart"></canvas>
                        </div>
                    </div>
                    <div>
                        <h3 class="text-2xl font-semibold text-slate-800 mb-4 text-center">Herramientas de Gestión</h3>
                        <div class="chart-container" style="height: 300px;">
                            <canvas id="toolsChart"></canvas>
                        </div>
                    </div>
                </div>
                <div class="mt-20">
                    <h3 class="text-2xl font-semibold text-slate-800 mb-8 text-center">Certificaciones Profesionales</h3>
                    <div class="grid sm:grid-cols-2 md:grid-cols-4 gap-6 text-center">
                        <div class="bg-slate-50 p-6 rounded-lg border border-slate-200">
                            <h4 class="font-bold text-blue-600">Scrum Master</h4>
                            <p class="text-sm text-slate-500">CSM (Scrum.inc), CertiProf</p>
                        </div>
                        <div class="bg-slate-50 p-6 rounded-lg border border-slate-200">
                            <h4 class="font-bold text-blue-600">Atlassian</h4>
                            <p class="text-sm text-slate-500">Jira Software & Confluence</p>
                        </div>
                        <div class="bg-slate-50 p-6 rounded-lg border border-slate-200">
                            <h4 class="font-bold text-blue-600">Agile Coach</h4>
                            <p class="text-sm text-slate-500">Certificación Profesional</p>
                        </div>
                        <div class="bg-slate-50 p-6 rounded-lg border border-slate-200">
                            <h4 class="font-bold text-blue-600">Project Management</h4>
                            <p class="text-sm text-slate-500">Certificación Profesional</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="educacion" class="py-20 scroll-mt-20">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-slate-800">Educación e Idiomas</h2>
                <p class="text-slate-500 mt-2">Mi formación académica y mis competencias lingüísticas.</p>
            </div>
            <div class="grid md:grid-cols-2 gap-12 max-w-5xl mx-auto">
                <div>
                    <h3 class="text-xl font-semibold text-slate-800 mb-6">Formación Académica</h3>
                    <div class="space-y-6">
                        <div class="bg-white p-4 rounded-lg shadow-sm border border-slate-200">
                            <p class="font-bold">Business Administration and Management</p>
                            <p class="text-sm text-slate-500">Universidad de Palermo (2020)</p>
                        </div>
                        <div class="bg-white p-4 rounded-lg shadow-sm border border-slate-200">
                            <p class="font-bold">English School, Empresa/Comercio</p>
                            <p class="text-sm text-slate-500">Georgia Institute of Technology (2019)</p>
                        </div>
                        <div class="bg-white p-4 rounded-lg shadow-sm border border-slate-200">
                            <p class="font-bold">Idiomas Modernos, Traducción IT</p>
                            <p class="text-sm text-slate-500">Américo Vespucio (2014)</p>
                        </div>
                    </div>
                </div>
                <div>
                    <h3 class="text-xl font-semibold text-slate-800 mb-6">Idiomas</h3>
                    <div class="space-y-4">
                        <div>
                            <p class="font-semibold mb-1">Español <span class="text-sm text-slate-500 float-right">Nativo</span></p>
                            <div class="w-full bg-slate-200 rounded-full h-2.5"><div class="bg-blue-600 h-2.5 rounded-full" style="width: 100%"></div></div>
                        </div>
                        <div>
                            <p class="font-semibold mb-1">Inglés <span class="text-sm text-slate-500 float-right">Bilingüe</span></p>
                            <div class="w-full bg-slate-200 rounded-full h-2.5"><div class="bg-blue-600 h-2.5 rounded-full" style="width: 95%"></div></div>
                        </div>
                        <div>
                            <p class="font-semibold mb-1">Portugués <span class="text-sm text-slate-500 float-right">Profesional</span></p>
                            <div class="w-full bg-slate-200 rounded-full h-2.5"><div class="bg-blue-600 h-2.5 rounded-full" style="width: 85%"></div></div>
                        </div>
                        <div>
                            <p class="font-semibold mb-1">Francés <span class="text-sm text-slate-500 float-right">Limitado</span></p>
                            <div class="w-full bg-slate-200 rounded-full h-2.5"><div class="bg-blue-500 h-2.5 rounded-full" style="width: 40%"></div></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-slate-800 text-slate-300 mt-20">
        <div class="container mx-auto px-6 py-8 text-center">
            <h3 class="text-2xl font-bold text-white mb-4">¿Hablamos?</h3>
            <p class="mb-6">Estoy disponible para nuevos desafíos y oportunidades.</p>
            <a href="mailto:gabriel_gabrieel@hotmail.com" class="bg-blue-600 text-white px-8 py-3 rounded-lg hover:bg-blue-700 transition-colors font-semibold">Contactar Ahora</a>
            <div class="mt-8 border-t border-slate-700 pt-6 text-sm">
                <p>&copy; 2025 Mario Amaya. Todos los derechos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function () {
            // Interactive Experience Timeline
            const experienceHeaders = document.querySelectorAll('.experience-header');
            experienceHeaders.forEach(header => {
                header.addEventListener('click', () => {
                    const details = header.nextElementSibling;
                    details.classList.toggle('hidden');
                });
            });

            // Navigation scroll highlighting
            const sections = document.querySelectorAll('section');
            const navLinks = document.querySelectorAll('.nav-link');
            
            window.addEventListener('scroll', () => {
                let current = '';
                sections.forEach(section => {
                    const sectionTop = section.offsetTop;
                    if (pageYOffset >= sectionTop - 60) {
                        current = section.getAttribute('id');
                    }
                });

                navLinks.forEach(link => {
                    link.classList.remove('nav-link-active');
                    if (link.getAttribute('href').includes(current)) {
                        link.classList.add('nav-link-active');
                    }
                });
            });

            // Chart.js Initializations
            const chartLabelColor = '#334155'; // text-slate-700
            const chartGridColor = '#e2e8f0'; // border-slate-200

            // Frameworks Radar Chart
            const frameworksCtx = document.getElementById('frameworksChart').getContext('2d');
            new Chart(frameworksCtx, {
                type: 'radar',
                data: {
                    labels: ['Scrum', 'Kanban', 'SAFe', 'Management 3.0', 'OKRs', 'Design Thinking'],
                    datasets: [{
                        label: 'Dominio de Metodologías',
                        data: [5, 5, 4, 4, 4, 3], // Proficiency out of 5
                        backgroundColor: 'rgba(37, 99, 235, 0.2)',
                        borderColor: 'rgba(37, 99, 235, 1)',
                        pointBackgroundColor: 'rgba(37, 99, 235, 1)',
                        pointBorderColor: '#fff',
                        pointHoverBackgroundColor: '#fff',
                        pointHoverBorderColor: 'rgba(37, 99, 235, 1)'
                    }]
                },
                options: {
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            angleLines: { color: chartGridColor },
                            grid: { color: chartGridColor },
                            pointLabels: { color: chartLabelColor, font: { size: 14 } },
                            ticks: {
                                color: chartLabelColor,
                                backdropColor: 'rgba(255, 255, 255, 0.75)',
                                stepSize: 1,
                                max: 5,
                                min: 0
                            }
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        }
                    }
                }
            });

            // Tools Bar Chart
            const toolsCtx = document.getElementById('toolsChart').getContext('2d');
            new Chart(toolsCtx, {
                type: 'bar',
                data: {
                    labels: ['Jira & Confluence', 'EazyBI', 'Azure DevOps', 'Miro & Mural', 'SharePoint'],
                    datasets: [{
                        label: 'Dominio de Herramientas',
                        data: [95, 85, 80, 90, 75], // Proficiency in %
                        backgroundColor: [
                            'rgba(59, 130, 246, 0.7)',
                            'rgba(99, 102, 241, 0.7)',
                            'rgba(139, 92, 246, 0.7)',
                            'rgba(234, 179, 8, 0.7)',
                            'rgba(16, 185, 129, 0.7)'
                        ],
                        borderColor: [
                            'rgba(59, 130, 246, 1)',
                            'rgba(99, 102, 241, 1)',
                            'rgba(139, 92, 246, 1)',
                            'rgba(234, 179, 8, 1)',
                            'rgba(16, 185, 129, 1)'
                        ],
                        borderWidth: 1
                    }]
                },
                options: {
                    indexAxis: 'y',
                    maintainAspectRatio: false,
                    scales: {
                        x: {
                            beginAtZero: true,
                            max: 100,
                            grid: { color: chartGridColor },
                            ticks: { color: chartLabelColor }
                        },
                        y: {
                           grid: { display: false },
                           ticks: { color: chartLabelColor, font: { size: 14 } }
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return context.label + ': ' + context.parsed.x + '%';
                                }
                            }
                        }
                    }
                }
            });
        });
    </script>
</body>
</html>
