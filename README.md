<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hatem Alharbi - Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0a0a0a;
            color: #e5e5e5;
            scroll-behavior: smooth;
            position: relative;
            cursor: url("data:image/svg+xml,%3csvg width='24' height='24' xmlns='http://www.w3.org/2000/svg'%3e%3ccircle cx='12' cy='12' r='8' fill='%233b82f6' opacity='0.9'/%3e%3ccircle cx='12' cy='12' r='4' fill='%23ffffff' opacity='0.8'/%3e%3c/svg%3e"), auto;
        }
        
        [dir="rtl"] {
            font-family: 'Cairo', sans-serif;
        }
        
        body::before {
            content: '';
            position: fixed;
            width: 300px;
            height: 300px;
            background: radial-gradient(circle, rgba(59, 130, 246, 0.4) 0%, rgba(30, 64, 175, 0.3) 20%, rgba(59, 130, 246, 0.15) 40%, rgba(30, 64, 175, 0.08) 60%, transparent 100%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 1;
            transform: translate(-50%, -50%);
            transition: all 0.3s ease;
            opacity: 0;
            box-shadow: 0 0 100px rgba(59, 130, 246, 0.3);
        }
        
        body.mouse-active::before {
            opacity: 1;
        }
        
        a:hover, button:hover, .project-card:hover, .skill-card:hover {
            box-shadow: 0 0 30px rgba(59, 130, 246, 0.5);
            transition: all 0.3s ease;
        }
        
        .section {
            padding: 5rem 0;
        }
        
        .progress-bar {
            height: 6px;
            background-color: #1e40af;
            border-radius: 3px;
            transition: width 1.5s ease-in-out;
        }
        
        .project-card {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .project-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(30, 64, 175, 0.2);
        }
        
        .skill-card {
            transition: transform 0.3s ease;
        }
        
        .skill-card:hover {
            transform: translateY(-5px);
        }
        
        .nav-link {
            position: relative;
            transition: color 0.3s ease;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 3px;
            bottom: -6px;
            left: 50%;
            background: linear-gradient(90deg, #3b82f6, #60a5fa);
            transition: all 0.3s ease;
            border-radius: 2px;
            transform: translateX(-50%);
            box-shadow: 0 2px 10px rgba(59, 130, 246, 0.4);
        }
        
        .nav-link:hover::after {
            width: 100%;
        }
        
        .nav-link.active {
            color: #3b82f6 !important;
        }
        
        .nav-link.active::after {
            width: 100%;
        }
        
        .mobile-nav-link {
            position: relative;
            transition: all 0.3s ease;
        }
        
        .mobile-nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 3px;
            bottom: 5px;
            left: 20px;
            background: linear-gradient(90deg, #3b82f6, #60a5fa);
            transition: all 0.3s ease;
            border-radius: 2px;
        }
        
        [dir="rtl"] .mobile-nav-link::after {
            left: auto;
            right: 20px;
        }
        
        .mobile-nav-link.active {
            background-color: #374151 !important;
            color: #3b82f6 !important;
        }
        
        .mobile-nav-link.active::after {
            width: calc(100% - 40px);
        }
        
        input, textarea {
            background-color: rgba(255, 255, 255, 0.05);
            transition: border-color 0.3s ease;
        }
        
        input:focus, textarea:focus {
            border-color: #3b82f6;
            outline: none;
            box-shadow: 0 0 20px rgba(59, 130, 246, 0.3);
        }
        
        a, button {
            transition: all 0.3s ease;
        }
        
        a:hover, button:hover {
            transform: scale(1.05);
        }
        
        .language-switcher {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 100;
            background: rgba(55, 65, 81, 0.9);
            backdrop-filter: blur(10px);
            border-radius: 10px;
            padding: 10px;
            border: 1px solid rgba(59, 130, 246, 0.3);
        }
        
        [dir="rtl"] .language-switcher {
            right: auto;
            left: 20px;
        }
        
        .lang-btn {
            background: transparent;
            border: 1px solid rgba(59, 130, 246, 0.5);
            color: #9ca3af;
            padding: 8px 16px;
            border-radius: 6px;
            transition: all 0.3s ease;
            margin: 0 2px;
        }
        
        .lang-btn.active {
            background: #3b82f6;
            color: white;
        }
        
        .lang-btn:hover {
            color: #3b82f6;
            transform: scale(1);
        }
    </style>
</head>
<body>
    <!-- Language Switcher -->
    <div class="language-switcher">
        <button class="lang-btn active" onclick="switchLanguage('en')" data-lang="en">EN</button>
        <button class="lang-btn" onclick="switchLanguage('ar')" data-lang="ar">AR</button>
    </div>

    <!-- Navigation -->
    <nav class="fixed w-full bg-gray-900 bg-opacity-90 backdrop-blur-sm z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16">
                <div class="flex items-center">
                    <span class="text-xl font-bold text-blue-400">Hatem Alharbi</span>
                </div>
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#home" class="nav-link text-gray-300 hover:text-white" data-section="home">
                        <span data-en="Home" data-ar="الرئيسية">Home</span>
                    </a>
                    <a href="#skills" class="nav-link text-gray-300 hover:text-white" data-section="skills">
                        <span data-en="Skills" data-ar="المهارات">Skills</span>
                    </a>
                    <a href="#about" class="nav-link text-gray-300 hover:text-white" data-section="about">
                        <span data-en="About" data-ar="نبذة عني">About</span>
                    </a>
                    <a href="#projects" class="nav-link text-gray-300 hover:text-white" data-section="projects">
                        <span data-en="Projects" data-ar="المشاريع">Projects</span>
                    </a>
                    <a href="#contact" class="nav-link text-gray-300 hover:text-white" data-section="contact">
                        <span data-en="Contact" data-ar="اتصل بي">Contact</span>
                    </a>
                </div>
                <div class="md:hidden flex items-center">
                    <button id="menu-btn" class="text-gray-300 hover:text-white focus:outline-none">
                        <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile menu -->
        <div id="mobile-menu" class="md:hidden hidden bg-gray-800">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#home" class="mobile-nav-link block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700" data-section="home">
                    <span data-en="Home" data-ar="الرئيسية">Home</span>
                </a>
                <a href="#skills" class="mobile-nav-link block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700" data-section="skills">
                    <span data-en="Skills" data-ar="المهارات">Skills</span>
                </a>
                <a href="#about" class="mobile-nav-link block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700" data-section="about">
                    <span data-en="About" data-ar="نبذة عني">About</span>
                </a>
                <a href="#projects" class="mobile-nav-link block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700" data-section="projects">
                    <span data-en="Projects" data-ar="المشاريع">Projects</span>
                </a>
                <a href="#contact" class="mobile-nav-link block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700" data-section="contact">
                    <span data-en="Contact" data-ar="اتصل بي">Contact</span>
                </a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="section pt-32 min-h-screen flex items-center bg-gradient-to-b from-gray-900 to-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center">
                <h1 class="text-5xl md:text-7xl font-bold text-white mb-4">
                    <span data-en="Hatem Alharbi" data-ar="حاتم الحربي">Hatem Alharbi</span>
                </h1>
                <h2 class="text-xl md:text-2xl text-blue-400 mb-6">
                    <span data-en="Programmer from Saudi Arabia" data-ar="مبرمج من المملكة العربية السعودية">Programmer from Saudi Arabia</span>
                </h2>
                <p class="text-xl md:text-2xl text-gray-300 mb-8">
                    <span data-en="Frontend & Backend Developer" data-ar="مطور واجهات أمامية وخلفية">Frontend & Backend Developer</span>
                </p>
                <div class="flex justify-center space-x-4">
                    <a href="#contact" class="px-6 py-3 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition duration-300">
                        <span data-en="Contact Me" data-ar="تواصل معي">Contact Me</span>
                    </a>
                    <a href="#projects" class="px-6 py-3 border border-blue-600 text-blue-400 rounded-md hover:bg-blue-900 hover:bg-opacity-30 transition duration-300">
                        <span data-en="View Projects" data-ar="عرض المشاريع">View Projects</span>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="section bg-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-white mb-2">
                    <span data-en="My Skills" data-ar="مهاراتي">My Skills</span>
                </h2>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- HTML -->
                <div class="skill-card bg-gray-700 p-6 rounded-lg shadow-lg">
                    <div class="flex items-center mb-4">
                        <i class="fab fa-html5 text-4xl text-orange-500 mr-4"></i>
                        <h3 class="text-xl font-semibold text-white">HTML</h3>
                    </div>
                    <div class="mb-2 flex justify-between">
                        <span class="text-gray-300" data-en="Proficiency" data-ar="الإتقان">Proficiency</span>
                        <span class="text-blue-400">95%</span>
                    </div>
                    <div class="w-full bg-gray-600 rounded-full h-2">
                        <div class="progress-bar rounded-full" style="width: 0%" data-width="95%"></div>
                    </div>
                </div>
                
                <!-- CSS -->
                <div class="skill-card bg-gray-700 p-6 rounded-lg shadow-lg">
                    <div class="flex items-center mb-4">
                        <i class="fab fa-css3-alt text-4xl text-blue-400 mr-4"></i>
                        <h3 class="text-xl font-semibold text-white">CSS</h3>
                    </div>
                    <div class="mb-2 flex justify-between">
                        <span class="text-gray-300" data-en="Proficiency" data-ar="الإتقان">Proficiency</span>
                        <span class="text-blue-400">90%</span>
                    </div>
                    <div class="w-full bg-gray-600 rounded-full h-2">
                        <div class="progress-bar rounded-full" style="width: 0%" data-width="90%"></div>
                    </div>
                </div>
                
                <!-- JavaScript -->
                <div class="skill-card bg-gray-700 p-6 rounded-lg shadow-lg">
                    <div class="flex items-center mb-4">
                        <i class="fab fa-js text-4xl text-yellow-400 mr-4"></i>
                        <h3 class="text-xl font-semibold text-white">JavaScript</h3>
                    </div>
                    <div class="mb-2 flex justify-between">
                        <span class="text-gray-300" data-en="Proficiency" data-ar="الإتقان">Proficiency</span>
                        <span class="text-blue-400">85%</span>
                    </div>
                    <div class="w-full bg-gray-600 rounded-full h-2">
                        <div class="progress-bar rounded-full" style="width: 0%" data-width="85%"></div>
                    </div>
                </div>
                
                <!-- PHP -->
                <div class="skill-card bg-gray-700 p-6 rounded-lg shadow-lg">
                    <div class="flex items-center mb-4">
                        <i class="fab fa-php text-4xl text-purple-500 mr-4"></i>
                        <h3 class="text-xl font-semibold text-white">PHP</h3>
                    </div>
                    <div class="mb-2 flex justify-between">
                        <span class="text-gray-300" data-en="Proficiency" data-ar="الإتقان">Proficiency</span>
                        <span class="text-blue-400">80%</span>
                    </div>
                    <div class="w-full bg-gray-600 rounded-full h-2">
                        <div class="progress-bar rounded-full" style="width: 0%" data-width="80%"></div>
                    </div>
                </div>
                
                <!-- SQL -->
                <div class="skill-card bg-gray-700 p-6 rounded-lg shadow-lg">
                    <div class="flex items-center mb-4">
                        <i class="fas fa-database text-4xl text-blue-600 mr-4"></i>
                        <h3 class="text-xl font-semibold text-white">SQL</h3>
                    </div>
                    <div class="mb-2 flex justify-between">
                        <span class="text-gray-300" data-en="Proficiency" data-ar="الإتقان">Proficiency</span>
                        <span class="text-blue-400">75%</span>
                    </div>
                    <div class="w-full bg-gray-600 rounded-full h-2">
                        <div class="progress-bar rounded-full" style="width: 0%" data-width="75%"></div>
                    </div>
                </div>
                
                <!-- React -->
                <div class="skill-card bg-gray-700 p-6 rounded-lg shadow-lg">
                    <div class="flex items-center mb-4">
                        <i class="fab fa-react text-4xl text-blue-300 mr-4"></i>
                        <h3 class="text-xl font-semibold text-white">React</h3>
                    </div>
                    <div class="mb-2 flex justify-between">
                        <span class="text-gray-300" data-en="Proficiency" data-ar="الإتقان">Proficiency</span>
                        <span class="text-blue-400">70%</span>
                    </div>
                    <div class="w-full bg-gray-600 rounded-full h-2">
                        <div class="progress-bar rounded-full" style="width: 0%" data-width="70%"></div>
                    </div>
                </div>

                <!-- WordPress -->
                <div class="skill-card bg-gray-700 p-6 rounded-lg shadow-lg">
                    <div class="flex items-center mb-4">
                        <i class="fab fa-wordpress text-4xl text-blue-600 mr-4"></i>
                        <h3 class="text-xl font-semibold text-white">WordPress</h3>
                    </div>
                    <div class="mb-2 flex justify-between">
                        <span class="text-gray-300" data-en="Proficiency" data-ar="الإتقان">Proficiency</span>
                        <span class="text-blue-400">75%</span>
                    </div>
                    <div class="w-full bg-gray-600 rounded-full h-2">
                        <div class="progress-bar rounded-full" style="width: 0%" data-width="75%"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section bg-gray-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0 md:pr-8">
                    <img src="https://via.placeholder.com/500x500" alt="Hatem Alharbi" class="rounded-lg shadow-xl w-full max-w-md mx-auto">
                </div>
                <div class="md:w-1/2">
                    <h2 class="text-3xl font-bold text-white mb-6">
                        <span data-en="About Me" data-ar="نبذة عني">About Me</span>
                    </h2>
                    <div class="w-20 h-1 bg-blue-500 mb-6"></div>
                    <p class="text-gray-300 mb-6 leading-relaxed">
                        <span data-en="I'm Hatem Alharbi, a programmer from Saudi Arabia. I graduated from Umm Al-Qura University with a diploma degree. I'm highly skilled in both frontend and backend development across multiple languages and technologies." data-ar="أنا حاتم الحربي، مبرمج من المملكة العربية السعودية. تخرجت من جامعة أم القرى بدرجة دبلوم. أتمتع بمهارات عالية في تطوير الواجهات الأمامية والخلفية باستخدام لغات وتقنيات متعددة.">I'm Hatem Alharbi, a programmer from Saudi Arabia. I graduated from Umm Al-Qura University with a diploma degree. I'm highly skilled in both frontend and backend development across multiple languages and technologies.</span>
                    </p>
                    <p class="text-gray-300 mb-6 leading-relaxed">
                        <span data-en="With a passion for creating efficient and user-friendly applications, I strive to deliver high-quality code that meets both business requirements and user expectations." data-ar="بشغف لإنشاء تطبيقات فعالة وسهلة الاستخدام، أسعى لتقديم كود عالي الجودة يلبي متطلبات العمل وتوقعات المستخدمين.">With a passion for creating efficient and user-friendly applications, I strive to deliver high-quality code that meets both business requirements and user expectations.</span>
                    </p>
                    <div class="flex flex-wrap gap-4">
                        <div class="bg-gray-800 px-4 py-2 rounded-md">
                            <span class="text-blue-400 font-medium" data-en="Name:" data-ar="الاسم:">Name:</span>
                            <span class="text-gray-300" data-en="Hatem Alharbi" data-ar="حاتم الحربي">Hatem Alharbi</span>
                        </div>
                        <div class="bg-gray-800 px-4 py-2 rounded-md">
                            <span class="text-blue-400 font-medium" data-en="Email:" data-ar="البريد الإلكتروني:">Email:</span>
                            <span class="text-gray-300">hatemhelal233019@gmail.com</span>
                        </div>
                        <div class="bg-gray-800 px-4 py-2 rounded-md">
                            <span class="text-blue-400 font-medium" data-en="From:" data-ar="من:">From:</span>
                            <span class="text-gray-300" data-en="Saudi Arabia" data-ar="المملكة العربية السعودية">Saudi Arabia</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="section bg-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-white mb-2">
                    <span data-en="My Projects" data-ar="مشاريعي">My Projects</span>
                </h2>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Project 1 -->
                <div class="project-card bg-gray-700 rounded-lg overflow-hidden shadow-lg">
                    <div class="h-48 bg-blue-900 flex items-center justify-center">
                        <i class="fas fa-code text-6xl text-blue-400"></i>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">
                            <span data-en="E-Commerce Website" data-ar="موقع تجارة إلكترونية">E-Commerce Website</span>
                        </h3>
                        <p class="text-gray-300 mb-4">
                            <span data-en="A full-featured e-commerce platform with product listings, cart functionality, and secure checkout." data-ar="منصة تجارة إلكترونية متكاملة مع عرض المنتجات وسلة التسوق والدفع الآمن.">A full-featured e-commerce platform with product listings, cart functionality, and secure checkout.</span>
                        </p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-blue-400">HTML, CSS, JavaScript, PHP</span>
                            <a href="#" class="text-blue-400 hover:text-blue-300 transition duration-300">
                                <span data-en="View Project →" data-ar="عرض المشروع ←">View Project →</span>
                            </a>
                        </div>
                    </div>
                </div>
                
                <!-- Project 2 -->
                <div class="project-card bg-gray-700 rounded-lg overflow-hidden shadow-lg">
                    <div class="h-48 bg-blue-900 flex items-center justify-center">
                        <i class="fas fa-mobile-alt text-6xl text-blue-400"></i>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">
                            <span data-en="Mobile App Dashboard" data-ar="لوحة تحكم تطبيق محمول">Mobile App Dashboard</span>
                        </h3>
                        <p class="text-gray-300 mb-4">
                            <span data-en="Analytics dashboard for a mobile application with real-time data visualization." data-ar="لوحة تحكم تحليلية لتطبيق محمول مع عرض البيانات في الوقت الفعلي.">Analytics dashboard for a mobile application with real-time data visualization.</span>
                        </p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-blue-400">React, Node.js, MongoDB</span>
                            <a href="#" class="text-blue-400 hover:text-blue-300 transition duration-300">
                                <span data-en="View Project →" data-ar="عرض المشروع ←">View Project →</span>
                            </a>
                        </div>
                    </div>
                </div>
                
                <!-- Project 3 -->
                <div class="project-card bg-gray-700 rounded-lg overflow-hidden shadow-lg">
                    <div class="h-48 bg-blue-900 flex items-center justify-center">
                        <i class="fas fa-laptop-code text-6xl text-blue-400"></i>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">
                            <span data-en="Portfolio Website" data-ar="موقع معرض أعمال">Portfolio Website</span>
                        </h3>
                        <p class="text-gray-300 mb-4">
                            <span data-en="A responsive portfolio website showcasing creative work and professional skills." data-ar="موقع معرض أعمال متجاوب يعرض الأعمال الإبداعية والمهارات المهنية.">A responsive portfolio website showcasing creative work and professional skills.</span>
                        </p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-blue-400">HTML, CSS, JavaScript</span>
                            <a href="#" class="text-blue-400 hover:text-blue-300 transition duration-300">
                                <span data-en="View Project →" data-ar="عرض المشروع ←">View Project →</span>
                            </a>
                        </div>
                    </div>
                </div>
                
                <!-- Project 4 -->
                <div class="project-card bg-gray-700 rounded-lg overflow-hidden shadow-lg">
                    <div class="h-48 bg-blue-900 flex items-center justify-center">
                        <i class="fas fa-chart-line text-6xl text-blue-400"></i>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">
                            <span data-en="Financial Dashboard" data-ar="لوحة تحكم مالية">Financial Dashboard</span>
                        </h3>
                        <p class="text-gray-300 mb-4">
                            <span data-en="Interactive dashboard for financial data analysis and visualization." data-ar="لوحة تحكم تفاعلية لتحليل وعرض البيانات المالية.">Interactive dashboard for financial data analysis and visualization.</span>
                        </p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-blue-400">JavaScript, D3.js, PHP</span>
                            <a href="#" class="text-blue-400 hover:text-blue-300 transition duration-300">
                                <span data-en="View Project →" data-ar="عرض المشروع ←">View Project →</span>
                            </a>
                        </div>
                    </div>
                </div>
                
                <!-- Project 5 -->
                <div class="project-card bg-gray-700 rounded-lg overflow-hidden shadow-lg">
                    <div class="h-48 bg-blue-900 flex items-center justify-center">
                        <i class="fas fa-blog text-6xl text-blue-400"></i>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">
                            <span data-en="Blog Platform" data-ar="منصة مدونات">Blog Platform</span>
                        </h3>
                        <p class="text-gray-300 mb-4">
                            <span data-en="A content management system for bloggers with rich text editing capabilities." data-ar="نظام إدارة محتوى للمدونين مع إمكانيات تحرير نص متقدمة.">A content management system for bloggers with rich text editing capabilities.</span>
                        </p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-blue-400">PHP, MySQL, JavaScript</span>
                            <a href="#" class="text-blue-400 hover:text-blue-300 transition duration-300">
                                <span data-en="View Project →" data-ar="عرض المشروع ←">View Project →</span>
                            </a>
                        </div>
                    </div>
                </div>
                
                <!-- Project 6 -->
                <div class="project-card bg-gray-700 rounded-lg overflow-hidden shadow-lg">
                    <div class="h-48 bg-blue-900 flex items-center justify-center">
                        <i class="fas fa-tasks text-6xl text-blue-400"></i>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">
                            <span data-en="Task Management App" data-ar="تطبيق إدارة المهام">Task Management App</span>
                        </h3>
                        <p class="text-gray-300 mb-4">
                            <span data-en="A productivity application for managing tasks with team collaboration features." data-ar="تطبيق إنتاجية لإدارة المهام مع ميزات التعاون الجماعي.">A productivity application for managing tasks with team collaboration features.</span>
                        </p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-blue-400">React, Firebase, Redux</span>
                            <a href="#" class="text-blue-400 hover:text-blue-300 transition duration-300">
                                <span data-en="View Project →" data-ar="عرض المشروع ←">View Project →</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section bg-gray-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-white mb-2">
                    <span data-en="Get In Touch" data-ar="تواصل معي">Get In Touch</span>
                </h2>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            
            <div class="flex flex-col md:flex-row gap-12">
                <div class="md:w-1/2">
                    <form class="space-y-6">
                        <div>
                            <label for="name" class="block text-gray-300 mb-2">
                                <span data-en="Your Name" data-ar="اسمك">Your Name</span>
                            </label>
                            <input type="text" id="name" class="w-full px-4 py-3 rounded-md border border-gray-600 focus:border-blue-500 text-white bg-gray-800">
                        </div>
                        <div>
                            <label for="email" class="block text-gray-300 mb-2">
                                <span data-en="Your Email" data-ar="بريدك الإلكتروني">Your Email</span>
                            </label>
                            <input type="email" id="email" class="w-full px-4 py-3 rounded-md border border-gray-600 focus:border-blue-500 text-white bg-gray-800">
                        </div>
                        <div>
                            <label for="message" class="block text-gray-300 mb-2">
                                <span data-en="Your Message" data-ar="رسالتك">Your Message</span>
                            </label>
                            <textarea id="message" rows="5" class="w-full px-4 py-3 rounded-md border border-gray-600 focus:border-blue-500 text-white bg-gray-800"></textarea>
                        </div>
                        <button type="submit" class="px-6 py-3 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition duration-300 w-full">
                            <span data-en="Send Message" data-ar="إرسال الرسالة">Send Message</span>
                        </button>
                    </form>
                </div>
                
                <div class="md:w-1/2">
                    <div class="bg-gray-800 p-8 rounded-lg h-full">
                        <h3 class="text-xl font-semibold text-white mb-6">
                            <span data-en="Contact Information" data-ar="معلومات التواصل">Contact Information</span>
                        </h3>
                        <div class="space-y-6">
                            <div class="flex items-start">
                                <i class="fas fa-map-marker-alt text-blue-400 text-xl mt-1 mr-4"></i>
                                <div>
                                    <h4 class="text-gray-300 font-medium mb-1">
                                        <span data-en="Location" data-ar="الموقع">Location</span>
                                    </h4>
                                    <p class="text-gray-400">
                                        <span data-en="Saudi Arabia" data-ar="المملكة العربية السعودية">Saudi Arabia</span>
                                    </p>
                                </div>
                            </div>
                            <div class="flex items-start">
                                <i class="fas fa-envelope text-blue-400 text-xl mt-1 mr-4"></i>
                                <div>
                                    <h4 class="text-gray-300 font-medium mb-1">
                                        <span data-en="Email" data-ar="البريد الإلكتروني">Email</span>
                                    </h4>
                                    <p class="text-gray-400">hatemhelal233019@gmail.com</p>
                                </div>
                            </div>
                            <div class="flex items-start">
                                <i class="fas fa-phone-alt text-blue-400 text-xl mt-1 mr-4"></i>
                                <div>
                                    <h4 class="text-gray-300 font-medium mb-1">
                                        <span data-en="Phone" data-ar="الهاتف">Phone</span>
                                    </h4>
                                    <p class="text-gray-400">+966 55 477 40 22</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="mt-12">
                            <h4 class="text-gray-300 font-medium mb-4">
                                <span data-en="Connect with me" data-ar="تواصل معي">Connect with me</span>
                            </h4>
                            <div class="flex space-x-4">
                                <a href="#" class="w-10 h-10 rounded-full bg-gray-700 flex items-center justify-center text-blue-400 hover:bg-blue-600 hover:text-white transition duration-300">
                                    <i class="fab fa-github"></i>
                                </a>
                                <a href="#" class="w-10 h-10 rounded-full bg-gray-700 flex items-center justify-center text-blue-400 hover:bg-blue-600 hover:text-white transition duration-300">
                                    <i class="fab fa-linkedin-in"></i>
                                </a>
                                <a href="#" class="w-10 h-10 rounded-full bg-gray-700 flex items-center justify-center text-blue-400 hover:bg-blue-600 hover:text-white transition duration-300">
                                    <i class="fab fa-twitter"></i>
                                </a>
                                <a href="#" class="w-10 h-10 rounded-full bg-gray-700 flex items-center justify-center text-blue-400 hover:bg-blue-600 hover:text-white transition duration-300">
                                    <i class="fab fa-instagram"></i>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 border-t border-gray-800 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-4 md:mb-0">
                    <span class="text-xl font-bold text-blue-400">
                        <span data-en="Hatem Alharbi" data-ar="حاتم الحربي">Hatem Alharbi</span>
                    </span>
                    <p class="text-gray-400 mt-1">
                        <span data-en="Frontend & Backend Developer" data-ar="مطور واجهات أمامية وخلفية">Frontend & Backend Developer</span>
                    </p>
                </div>
                <div class="text-gray-400 text-sm">
                    <span data-en="© 2023 Hatem Alharbi. All rights reserved." data-ar="© 2023 حاتم الحربي. جميع الحقوق محفوظة.">© 2023 Hatem Alharbi. All rights reserved.</span>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Language switching functionality
        let currentLang = 'en';
        
        function switchLanguage(lang) {
            currentLang = lang;
            
            // Update HTML attributes
            document.documentElement.lang = lang;
            document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';
            
            // Update all text elements
            const elements = document.querySelectorAll('[data-en][data-ar]');
            elements.forEach(element => {
                element.textContent = element.getAttribute(`data-${lang}`);
            });
            
            // Update language buttons
            document.querySelectorAll('.lang-btn').forEach(btn => {
                btn.classList.remove('active');
                if (btn.getAttribute('data-lang') === lang) {
                    btn.classList.add('active');
                }
            });
            
            // Update spacing for RTL
            if (lang === 'ar') {
                document.querySelectorAll('.space-x-4, .space-x-8').forEach(el => {
                    el.classList.remove('space-x-4', 'space-x-8');
                    el.classList.add('space-x-reverse', 'space-x-4');
                });
            } else {
                document.querySelectorAll('.space-x-reverse').forEach(el => {
                    el.classList.remove('space-x-reverse');
                });
            }
        }
        
        // Mouse glow effect
        let mouseX = 0;
        let mouseY = 0;
        
        document.addEventListener('mousemove', (e) => {
            mouseX = e.clientX;
            mouseY = e.clientY;
            
            document.body.style.setProperty('--mouse-x', mouseX + 'px');
            document.body.style.setProperty('--mouse-y', mouseY + 'px');
            document.body.classList.add('mouse-active');
        });
        
        const style = document.createElement('style');
        style.textContent = `
            body::before {
                left: var(--mouse-x, 0px);
                top: var(--mouse-y, 0px);
            }
        `;
        document.head.appendChild(style);
        
        // Active section tracking
        function updateActiveSection() {
            const sections = document.querySelectorAll('section[id]');
            const navLinks = document.querySelectorAll('.nav-link[data-section]');
            const mobileNavLinks = document.querySelectorAll('.mobile-nav-link[data-section]');
            
            let currentSection = '';
            
            sections.forEach(section => {
                const rect = section.getBoundingClientRect();
                if (rect.top <= 100 && rect.bottom >= 100) {
                    currentSection = section.id;
                }
            });
            
            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('data-section') === currentSection) {
                    link.classList.add('active');
                }
            });
            
            mobileNavLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('data-section') === currentSection) {
                    link.classList.add('active');
                }
            });
        }
        
        window.addEventListener('scroll', updateActiveSection);
        window.addEventListener('load', updateActiveSection);
        
        // Mobile menu
        document.getElementById('menu-btn').addEventListener('click', function() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        });
        
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', function() {
                document.getElementById('mobile-menu').classList.add('hidden');
            });
        });
        
        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Progress bars animation
        function animateProgressBars() {
            const progressBars = document.querySelectorAll('.progress-bar');
            
            progressBars.forEach(bar => {
                const rect = bar.getBoundingClientRect();
                const isVisible = (rect.top <= window.innerHeight * 0.8) && (rect.bottom >= 0);
                
                if (isVisible && !bar.hasAttribute('data-animated')) {
                    const width = bar.getAttribute('data-width');
                    bar.style.width = width;
                    bar.setAttribute('data-animated', 'true');
                }
            });
        }
        
        window.addEventListener('load', animateProgressBars);
        window.addEventListener('scroll', animateProgressBars);
        
        // Contact form
        const contactForm = document.querySelector('form');
        if (contactForm) {
            contactForm.addEventListener('submit', function(e) {
                e.preventDefault();
                
                const name = document.getElementById('name').value;
                const email = document.getElementById('email').value;
                const message = document.getElementById('message').value;
                
                console.log('Form submitted:', { name, email, message });
                
                const successMessage = currentLang === 'ar' 
                    ? 'شكراً لك على رسالتك! سأتواصل معك قريباً.'
                    : 'Thank you for your message! I will get back to you soon.';
                
                alert(successMessage);
                this.reset();
            });
        }
    </script>
</body>
</html>
