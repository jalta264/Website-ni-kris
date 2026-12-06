<html lang="en">
<head>
    <base target="_self">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AB English — Language &amp; Technology</title>
    <meta name="description" content="AB English integrates information technology with English language learning, literature, communication, and digital literacy for a modern educational experience.">
    <script src="https://cdn.tailwindcss.com">
    </script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.15.4/css/all.css">
    <style>
        :root {
            --primary: #0f2b4a;
            --primary-light: #1a4a7a;
            --accent: #10b981;
            --accent-light: #34d399;
            --gradient-1: linear-gradient(135deg, #0f2b4a 0%, #1a4a7a 100%);
            --gradient-2: linear-gradient(135deg, #10b981 0%, #34d399 100%);
            --gradient-hero: linear-gradient(135deg, #0c1f33 0%, #0f2b4a 40%, #1a4a7a 100%);
        }
        * {
            font-family: 'Inter', system-ui, sans-serif;
        }
        html {
            scroll-behavior: smooth;
        }
        body {
            background: #f8fafc;
            color: #1e293b;
        }
        .glass {
            background: rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.12);
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            border: 1px solid rgba(255, 255, 255, 0.6);
        }
        .gradient-text {
            background: var(--gradient-2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .gradient-text-blue {
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .hover-lift {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .hover-lift:hover {
            transform: translateY(-6px);
            box-shadow: 0 20px 40px -12px rgba(15, 43, 74, 0.25);
        }
        .section-divider {
            height: 2px;
            background: linear-gradient(90deg, transparent, var(--accent), transparent);
            width: 80px;
            margin: 0 auto;
        }
        .nav-link::after {
            content: '';
            display: block;
            width: 0;
            height: 2px;
            background: var(--accent);
            transition: width 0.3s ease;
            margin-top: 2px;
        }
        .nav-link:hover::after {
            width: 100%;
        }
        .hero-particles {
            position: absolute;
            inset: 0;
            overflow: hidden;
            pointer-events: none;
        }
        .hero-particles span {
            position: absolute;
            display: block;
            width: 6px;
            height: 6px;
            background: rgba(16, 185, 129, 0.25);
            border-radius: 50%;
            animation: float 20s infinite;
        }
        @keyframes float {
            0%,
            100% {
                transform: translateY(0) rotate(0deg);
                opacity: 0.3;
            }
            50% {
                transform: translateY(-80px) rotate(180deg);
                opacity: 0.8;
            }
        }
        .hero-particles span:nth-child(1) {
            left: 10%;
            top: 20%;
            animation-delay: 0s;
            width: 8px;
            height: 8px;
        }
        .hero-particles span:nth-child(2) {
            left: 25%;
            top: 60%;
            animation-delay: 2s;
            width: 5px;
            height: 5px;
        }
        .hero-particles span:nth-child(3) {
            left: 45%;
            top: 10%;
            animation-delay: 4s;
            width: 10px;
            height: 10px;
        }
        .hero-particles span:nth-child(4) {
            left: 65%;
            top: 70%;
            animation-delay: 1s;
            width: 6px;
            height: 6px;
        }
        .hero-particles span:nth-child(5) {
            left: 80%;
            top: 30%;
            animation-delay: 3s;
            width: 7px;
            height: 7px;
        }
        .hero-particles span:nth-child(6) {
            left: 90%;
            top: 80%;
            animation-delay: 5s;
            width: 9px;
            height: 9px;
        }
        .hero-particles span:nth-child(7) {
            left: 35%;
            top: 85%;
            animation-delay: 2.5s;
            width: 4px;
            height: 4px;
        }
        .hero-particles span:nth-child(8) {
            left: 55%;
            top: 40%;
            animation-delay: 4.5s;
            width: 7px;
            height: 7px;
        }
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .animate-fade-in {
            animation: fadeInUp 0.7s ease forwards;
        }
        .animate-fade-in-delay-1 {
            animation: fadeInUp 0.7s ease 0.15s forwards;
            opacity: 0;
        }
        .animate-fade-in-delay-2 {
            animation: fadeInUp 0.7s ease 0.3s forwards;
            opacity: 0;
        }
        .animate-fade-in-delay-3 {
            animation: fadeInUp 0.7s ease 0.45s forwards;
            opacity: 0;
        }
        .stat-number {
            font-variant-numeric: tabular-nums;
        }
        @media (max-width: 640px) {
            .hero-title {
                font-size: 2.25rem !important;
                line-height: 1.2 !important;
            }
        }
        .tool-icon-wrap {
            width: 56px;
            height: 56px;
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: #fff;
            flex-shrink: 0;
        }
        .testimonial-quote {
            position: relative;
        }
        .testimonial-quote::before {
            content: '\201C';
            font-size: 4rem;
            line-height: 1;
            position: absolute;
            top: -0.5rem;
            left: -0.25rem;
            color: rgba(16, 185, 129, 0.15);
            font-family: Georgia, serif;
        }
        .footer-link {
            transition: color 0.2s ease;
        }
        .footer-link:hover {
            color: var(--accent-light);
        }
    </style>
</head>
<body>

    <!-- ===== HEADER / NAV ===== -->
    <header class="fixed top-0 left-0 w-full z-50 glass" role="banner">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-16 md:h-20">
            <!-- Logo -->
            <a href="#hero" class="flex items-center gap-2 group" aria-label="AB English Home">
                <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-emerald-400 to-emerald-600 flex items-center justify-center text-white font-extrabold text-lg shadow-lg transition-transform duration-300 group-hover:scale-110">AB</div>
                <span class="text-lg font-bold text-white hidden sm:block tracking-tight">AB <span class="text-emerald-400">English</span></span>
            </a>

            <!-- Desktop Nav -->
            <nav class="hidden md:flex items-center gap-8" aria-label="Main navigation">
                <ul id="nav-list-desktop" class="flex items-center gap-8 list-none m-0 p-0"></ul>
                <a href="#contact" class="inline-block px-5 py-2.5 rounded-full bg-emerald-500 hover:bg-emerald-400 text-white font-semibold text-sm transition-all duration-300 shadow-lg shadow-emerald-500/25 hover:shadow-emerald-400/40">Get Started</a>
            </nav>

            <!-- Mobile Toggle -->
            <button id="mobile-toggle" class="md:hidden text-white p-2 focus:outline-none focus:ring-2 focus:ring-emerald-400 rounded-lg" aria-label="Toggle navigation menu" aria-expanded="false">
                <i class="fas fa-bars text-xl"></i>
            </button>
        </div>

        <!-- Mobile Nav -->
        <div id="mobile-menu" class="md:hidden hidden px-4 pb-5 pt-2" role="navigation" aria-label="Mobile navigation">
            <ul id="nav-list-mobile" class="flex flex-col gap-3 list-none m-0 p-0"></ul>
            <a href="#contact" class="mt-4 block text-center px-5 py-2.5 rounded-full bg-emerald-500 hover:bg-emerald-400 text-white font-semibold text-sm transition-all">Get Started</a>
        </div>
    </header>

    <!-- ===== MAIN ===== -->
    <main>

        <!-- ===== HERO ===== -->
        <section id="hero" class="relative min-h-screen flex items-center pt-20 md:pt-24 overflow-hidden" style="background:var(--gradient-hero);">
            <div class="hero-particles">
                <span></span><span></span><span></span><span></span>
                <span></span><span></span><span></span><span></span>
            </div>
            <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24 w-full">
                <div class="grid lg:grid-cols-2 gap-12 items-center">
                    <!-- Left -->
                    <div class="text-center lg:text-left">
                        <span class="inline-block px-4 py-1.5 rounded-full bg-emerald-500/15 text-emerald-300 text-sm font-semibold mb-5 border border-emerald-500/20 animate-fade-in">Where Language Meets Technology</span>
                        <h1 class="hero-title text-4xl sm:text-5xl md:text-6xl lg:text-7xl font-extrabold text-white leading-tight tracking-tight animate-fade-in">
                            Master English<br>
                            <span class="gradient-text">Through Innovation</span>
                        </h1>
                        <p class="mt-6 text-lg sm:text-xl text-slate-300 max-w-xl mx-auto lg:mx-0 leading-relaxed animate-fade-in-delay-1">
                            AB English harnesses the power of information technology to transform how you learn, communicate, and connect with the English language — from literature to digital literacy.
                        </p>
                        <div class="mt-8 flex flex-wrap gap-4 justify-center lg:justify-start animate-fade-in-delay-2">
                            <a href="#domains" class="px-7 py-3.5 rounded-full bg-emerald-500 hover:bg-emerald-400 text-white font-semibold shadow-xl shadow-emerald-500/30 transition-all duration-300 hover:shadow-emerald-400/40 hover:-translate-y-0.5">Explore Domains</a>
                            <a href="#tools" class="px-7 py-3.5 rounded-full glass text-white font-semibold border border-white/10 hover:bg-white/10 transition-all duration-300 hover:-translate-y-0.5">View Tools</a>
                        </div>
                        <!-- Stats -->
                        <div id="hero-stats" class="mt-12 flex flex-wrap gap-x-10 gap-y-4 justify-center lg:justify-start animate-fade-in-delay-3"></div>
                    </div>
                    <!-- Right - Visual -->
                    <div class="hidden lg:flex justify-center items-center animate-fade-in-delay-2">
                        <div class="relative w-80 h-80 xl:w-96 xl:h-96">
                            <div class="absolute inset-0 rounded-full bg-gradient-to-br from-emerald-400/20 to-blue-500/20 blur-3xl"></div>
                            <div class="relative z-10 w-full h-full rounded-2xl overflow-hidden shadow-2xl border border-white/5" style="background:linear-gradient(145deg, rgba(255,255,255,0.06), rgba(255,255,255,0.02));">
                                <img src="https://picsum.photos/400/400?random=101" alt="Student engaging with digital English learning tools on a tablet" class="w-full h-full object-cover opacity-90 mix-blend-luminosity" loading="lazy">
                                <div class="absolute inset-0 bg-gradient-to-tr from-emerald-900/40 to-transparent"></div>
                                <!-- Floating badges -->
                                <div class="absolute top-6 left-6 glass-card rounded-xl px-4 py-2 text-xs font-semibold text-slate-800 shadow-lg flex items-center gap-2">
                                    <i class="fas fa-robot text-emerald-500"></i> AI-Powered
                                </div>
                                <div class="absolute bottom-6 right-6 glass-card rounded-xl px-4 py-2 text-xs font-semibold text-slate-800 shadow-lg flex items-center gap-2">
                                    <i class="fas fa-globe text-emerald-500"></i> Global Access
                                </div>
                                <div class="absolute top-1/2 -translate-y-1/2 -right-4 glass-card rounded-xl px-4 py-2 text-xs font-semibold text-slate-800 shadow-lg flex items-center gap-2">
                                    <i class="fas fa-book-open text-emerald-500"></i> 500+ Resources
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            <!-- Scroll indicator -->
            <div class="absolute bottom-6 left-1/2 -translate-x-1/2 text-white/30 text-sm flex flex-col items-center gap-1 animate-bounce">
                <span class="text-xs">Scroll</span>
                <i class="fas fa-chevron-down"></i>
            </div>
        </section>

        <!-- ===== DOMAINS SECTION ===== -->
        <section id="domains" class="py-20 md:py-28 bg-slate-50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-16">
                    <span class="inline-block px-3 py-1 rounded-full bg-emerald-100 text-emerald-700 text-xs font-semibold uppercase tracking-wider">Our Focus Areas</span>
                    <h2 class="mt-4 text-3xl sm:text-4xl md:text-5xl font-extrabold text-slate-900">Four Pillars of <span class="gradient-text">Digital English</span></h2>
                    <div class="section-divider mt-4"></div>
                    <p class="mt-4 text-lg text-slate-500 max-w-2xl mx-auto">Information technology reimagines every facet of English — from the way we learn grammar to how we analyze poetry.</p>
                </div>
                <div id="domain-grid" class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6 lg:gap-8"></div>
            </div>
        </section>

        <!-- ===== HOW IT WORKS ===== -->
        <section id="how-it-works" class="py-20 md:py-28 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-16">
                    <span class="inline-block px-3 py-1 rounded-full bg-indigo-100 text-indigo-700 text-xs font-semibold uppercase tracking-wider">Methodology</span>
                    <h2 class="mt-4 text-3xl sm:text-4xl md:text-5xl font-extrabold text-slate-900">Technology-Infused <span class="gradient-text-blue">Learning Journey</span></h2>
                    <div class="section-divider mt-4" style="background:linear-gradient(90deg, transparent, #1a4a7a, transparent);"></div>
                    <p class="mt-4 text-lg text-slate-500 max-w-2xl mx-auto">A blended approach that combines proven pedagogy with cutting-edge digital tools.</p>
                </div>
                <div id="steps-grid" class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8"></div>
            </div>
        </section>

        <!-- ===== TOOLS & TECHNOLOGIES ===== -->
        <section id="tools" class="py-20 md:py-28 bg-slate-900 text-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-16">
                    <span class="inline-block px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-300 text-xs font-semibold uppercase tracking-wider border border-emerald-500/20">Tech Stack</span>
                    <h2 class="mt-4 text-3xl sm:text-4xl md:text-5xl font-extrabold">Digital Toolkit for <span class="gradient-text">English Mastery</span></h2>
                    <div class="section-divider mt-4"></div>
                    <p class="mt-4 text-lg text-slate-400 max-w-2xl mx-auto">We leverage a suite of modern technologies to create an immersive, data-driven learning experience.</p>
                </div>
                <div id="tools-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
            </div>
        </section>

        <!-- ===== TESTIMONIALS ===== -->
        <section id="testimonials" class="py-20 md:py-28 bg-slate-50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-16">
                    <span class="inline-block px-3 py-1 rounded-full bg-emerald-100 text-emerald-700 text-xs font-semibold uppercase tracking-wider">Testimonials</span>
                    <h2 class="mt-4 text-3xl sm:text-4xl md:text-5xl font-extrabold text-slate-900">What Our <span class="gradient-text">Learners Say</span></h2>
                    <div class="section-divider mt-4"></div>
                    <p class="mt-4 text-lg text-slate-500 max-w-2xl mx-auto">Real stories from students who transformed their English skills through technology.</p>
                </div>
                <div id="testimonial-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8"></div>
            </div>
        </section>

        <!-- ===== CTA / CONTACT ===== -->
        <section id="contact" class="py-20 md:py-28" style="background:var(--gradient-hero);">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <span class="inline-block px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-300 text-xs font-semibold uppercase tracking-wider border border-emerald-500/20">Get in Touch</span>
                <h2 class="mt-4 text-3xl sm:text-4xl md:text-5xl font-extrabold text-white">Ready to Transform Your <span class="gradient-text">English Journey?</span></h2>
                <p class="mt-4 text-lg text-slate-300 max-w-xl mx-auto">Join thousands of learners who are using technology to master English. Start your personalized learning experience today.</p>
                <div class="mt-8 flex flex-wrap gap-4 justify-center">
                    <a href="#" class="px-8 py-4 rounded-full bg-emerald-500 hover:bg-emerald-400 text-white font-semibold text-lg shadow-xl shadow-emerald-500/30 transition-all duration-300 hover:shadow-emerald-400/40 hover:-translate-y-0.5">Start Free Trial</a>
                    <a href="#" class="px-8 py-4 rounded-full glass text-white font-semibold text-lg border border-white/10 hover:bg-white/10 transition-all duration-300 hover:-translate-y-0.5">Schedule a Demo</a>
                </div>
                <!-- Contact Info -->
                <div id="contact-info" class="mt-12 flex flex-wrap justify-center gap-x-12 gap-y-4 text-slate-400 text-sm"></div>
            </div>
        </section>

    </main>

    <!-- ===== FOOTER ===== -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Brand -->
                <div>
                    <div class="flex items-center gap-2 text-white mb-4">
                        <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-emerald-400 to-emerald-600 flex items-center justify-center text-white font-extrabold text-sm">AB</div>
                        <span class="font-bold">AB <span class="text-emerald-400">English</span></span>
                    </div>
                    <p class="text-sm leading-relaxed">Empowering learners worldwide at the intersection of English language and information technology.</p>
                </div>
                <!-- Link columns -->
                <div id="footer-col-1"></div>
                <div id="footer-col-2"></div>
                <div id="footer-col-3"></div>
            </div>
            <div class="mt-10 pt-6 border-t border-slate-800 text-center text-xs text-slate-600">
                &copy; 2025 AB English. All rights reserved. &mdash; Built with <i class="fas fa-heart text-emerald-400"></i> for language &amp; technology.
            </div>
        </div>
    </footer>

    <!-- ===== JAVASCRIPT ===== -->
    <script>
        (function() {
            'use strict';

            // ━━━ DATA LAYER ━━━

            const navItems = [
                { label: 'Home', href: '#hero' },
                { label: 'Domains', href: '#domains' },
                { label: 'How It Works', href: '#how-it-works' },
                { label: 'Tools', href: '#tools' },
                { label: 'Testimonials', href: '#testimonials' },
                { label: 'Contact', href: '#contact' },
            ];

            const heroStats = [
                { figure: '12K+', label: 'Active Learners' },
                { figure: '98%', label: 'Satisfaction Rate' },
                { figure: '50+', label: 'Digital Tools' },
            ];

            const domains = [{
                icon: 'fas fa-language',
                title: 'Language Learning',
                description: 'AI-driven grammar tutors, adaptive vocabulary apps, and speech recognition tools that provide real-time feedback on pronunciation and fluency.',
                color: 'bg-emerald-100 text-emerald-600',
                img: 'https://picsum.photos/600/400?random=1'
            }, {
                icon: 'fas fa-book-open',
                title: 'Literature',
                description: 'Digital archives, interactive e-books, text-mining tools, and collaborative annotation platforms that bring classic and contemporary works to life.',
                color: 'bg-indigo-100 text-indigo-600',
                img: 'https://picsum.photos/600/400?random=2'
            }, {
                icon: 'fas fa-comments',
                title: 'Communication',
                description: 'Real-time collaboration platforms, video conferencing with live captions, and AI-powered writing assistants that refine clarity and tone.',
                color: 'bg-amber-100 text-amber-600',
                img: 'https://picsum.photos/600/400?random=3'
            }, {
                icon: 'fas fa-laptop-code',
                title: 'Digital Literacy',
                description: 'Curriculum that blends critical thinking with digital skills — evaluating online sources, creating multimedia content, and understanding digital ethics.',
                color: 'bg-rose-100 text-rose-600',
                img: 'https://picsum.photos/600/400?random=4'
            }];

            const steps = [{
                icon: 'fas fa-clipboard-list',
                title: 'Assess',
                description: 'AI diagnostics map your current proficiency, learning style, and goals.',
                color: 'bg-emerald-500 text-white',
                step: '01'
            }, {
                icon: 'fas fa-route',
                title: 'Personalize',
                description: 'An adaptive learning path is crafted with curated digital resources and tools.',
                color: 'bg-indigo-500 text-white',
                step: '02'
            }, {
                icon: 'fas fa-hands-practicing',
                title: 'Engage',
                description: 'Interactive lessons, live sessions, and gamified exercises build real-world skills.',
                color: 'bg-amber-500 text-white',
                step: '03'
            }, {
                icon: 'fas fa-chart-line',
                title: 'Evolve',
                description: 'Analytics track progress; the system adapts content to challenge and support you.',
                color: 'bg-rose-500 text-white',
                step: '04'
            }];

            const tools = [{
                icon: 'fas fa-robot',
                title: 'AI Grammar Tutor',
                description: 'Real-time correction and explanation of grammar, syntax, and style using natural language processing.',
                iconBg: 'bg-gradient-to-br from-emerald-400 to-emerald-600'
            }, {
                icon: 'fas fa-microphone-alt',
                title: 'Speech Analyzer',
                description: 'Voice recognition technology that evaluates pronunciation, intonation, and fluency with instant feedback.',
                iconBg: 'bg-gradient-to-br from-blue-400 to-blue-600'
            }, {
                icon: 'fas fa-book-reader',
                title: 'Digital Library',
                description: 'Curated collection of e-books, academic papers, and interactive texts with built-in dictionaries and annotations.',
                iconBg: 'bg-gradient-to-br from-purple-400 to-purple-600'
            }, {
                icon: 'fas fa-video',
                title: 'Virtual Classroom',
                description: 'Live, interactive sessions with breakout rooms, whiteboards, polls, and real-time captioning.',
                iconBg: 'bg-gradient-to-br from-amber-400 to-amber-600'
            }, {
                icon: 'fas fa-pen-fancy',
                title: 'Writing Assistant',
                description: 'AI-powered editor that helps with structure, tone, argumentation, and citation across genres.',
                iconBg: 'bg-gradient-to-br from-rose-400 to-rose-600'
            }, {
                icon: 'fas fa-network-wired',
                title: 'Literary Analytics',
                description: 'Text-mining and visualization tools for exploring themes, patterns, and connections in literature.',
                iconBg: 'bg-gradient-to-br from-indigo-400 to-indigo-600'
            }];

            const testimonials = [{
                quote: 'The AI grammar tutor transformed my writing. I went from hesitant to confident in just three months. The real-time feedback is like having a personal instructor 24/7.',
                name: 'Priya Sharma',
                role: 'English Language Learner, India',
                avatar: 'https://picsum.photos/100/100?random=201',
                rating: 5
            }, {
                quote: 'As a literature student, the digital annotation tools changed how I analyze texts. Collaborating with classmates in real-time on a shared poem is incredible.',
                name: 'James Okonkwo',
                role: 'Literature Major, Nigeria',
                avatar: 'https://picsum.photos/100/100?random=202',
                rating: 5
            }, {
                quote: 'I struggled with public speaking until I used the speech analyzer. It showed me exactly where to improve my pacing and pronunciation. A game-changer.',
                name: 'Yuki Tanaka',
                role: 'Communication Student, Japan',
                avatar: 'https://picsum.photos/100/100?random=203',
                rating: 5
            }];

            const footerColumns = [{
                title: 'Platform',
                links: [
                    { label: 'Courses', href: '#' },
                    { label: 'Pricing', href: '#' },
                    { label: 'FAQs', href: '#' },
                    { label: 'Support', href: '#' },
                ]
            }, {
                title: 'Community',
                links: [
                    { label: 'Blog', href: '#' },
                    { label: 'Forums', href: '#' },
                    { label: 'Webinars', href: '#' },
                    { label: 'Events', href: '#' },
                ]
            }, {
                title: 'Company',
                links: [
                    { label: 'About Us', href: '#' },
                    { label: 'Careers', href: '#' },
                    { label: 'Privacy Policy', href: '#' },
                    { label: 'Terms of Use', href: '#' },
                ]
            }];

            const contactInfo = [
                { icon: 'fas fa-envelope', text: 'hello@abenglish.io' },
                { icon: 'fas fa-phone-alt', text: '+1 (555) 123-4567' },
                { icon: 'fas fa-map-marker-alt', text: 'San Francisco, CA' },
            ];

            // ━━━ RENDER FUNCTIONS ━━━

            function renderNavItems(items) {
                return items.map(i =>
                    `<li><a href="${i.href}" class="nav-link text-slate-300 hover:text-white text-sm font-medium transition-colors">${i.label}</a></li>`
                ).join('');
            }

            function renderHeroStats(items) {
                return items.map(s =>
                    `<div class="text-center lg:text-left">
                        <p class="stat-number text-2xl sm:text-3xl font-extrabold text-white">${s.figure}</p>
                        <p class="text-xs text-slate-400 uppercase tracking-wider mt-0.5">${s.label}</p>
                    </div>`
                ).join('');
            }

            function renderDomains(items) {
                return items.map(d =>
                    `<article class="group glass-card rounded-2xl overflow-hidden shadow-md hover-lift transition-all duration-300 flex flex-col">
                        <div class="relative h-40 sm:h-44 overflow-hidden">
                            <img src="${d.img}" alt="${d.title} — digital tools and learning environment" loading="lazy" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105">
                            <div class="absolute inset-0 bg-gradient-to-t from-slate-900/60 to-transparent"></div>
                            <div class="absolute bottom-3 left-4 flex items-center gap-2">
                                <span class="w-9 h-9 rounded-lg ${d.color} flex items-center justify-center text-sm shadow-lg"><i class="${d.icon}"></i></span>
                                <h3 class="text-white font-bold text-sm drop-shadow-lg">${d.title}</h3>
                            </div>
                        </div>
                        <div class="p-5 flex-1 flex flex-col">
                            <p class="text-slate-600 text-sm leading-relaxed flex-1">${d.description}</p>
                            <a href="#" class="mt-4 inline-flex items-center text-emerald-600 font-semibold text-sm group/link hover:text-emerald-500 transition-colors">
                                Explore More <i class="fas fa-arrow-right ml-2 text-xs transition-transform duration-300 group-hover/link:translate-x-1"></i>
                            </a>
                        </div>
                    </article>`
                ).join('');
            }

            function renderSteps(items) {
                return items.map(s =>
                    `<div class="text-center">
                        <div class="relative mx-auto w-16 h-16 rounded-2xl ${s.color} flex items-center justify-center text-2xl shadow-lg mb-4">
                            <i class="${s.icon}"></i>
                            <span class="absolute -top-2 -right-2 w-6 h-6 rounded-full bg-slate-800 text-white text-[10px] font-bold flex items-center justify-center border-2 border-white">${s.step}</span>
                        </div>
                        <h3 class="text-lg font-bold text-slate-800 mb-2">${s.title}</h3>
                        <p class="text-sm text-slate-500 leading-relaxed">${s.description}</p>
                    </div>`
                ).join('');
            }

            function renderTools(items) {
                return items.map(t =>
                    `<div class="glass border border-white/5 rounded-xl p-6 hover-lift transition-all duration-300 flex gap-5 items-start" style="background:rgba(255,255,255,0.04);">
                        <div class="tool-icon-wrap ${t.iconBg} shadow-lg flex-shrink-0"><i class="${t.icon}"></i></div>
                        <div class="min-w-0">
                            <h3 class="text-white font-bold text-base mb-1">${t.title}</h3>
                            <p class="text-slate-400 text-sm leading-relaxed">${t.description}</p>
                        </div>
                    </div>`
                ).join('');
            }

            function renderTestimonials(items) {
                return items.map(t => {
                    const stars = Array.from({ length: t.rating }, () =>
                        '<i class="fas fa-star text-amber-400 text-xs"></i>'
                    ).join('');
                    return `<article class="glass-card rounded-2xl p-6 shadow-md hover-lift transition-all duration-300 flex flex-col testimonial-quote">
                        <div class="flex items-center gap-1 mb-3">${stars}</div>
                        <p class="text-slate-700 text-sm leading-relaxed italic flex-1">“${t.quote}”</p>
                        <div class="mt-5 flex items-center gap-3 pt-4 border-t border-slate-100">
                            <img src="${t.avatar}" alt="${t.name}" loading="lazy" class="w-10 h-10 rounded-full object-cover shadow-sm">
                            <div>
                                <p class="text-sm font-semibold text-slate-800">${t.name}</p>
                                <p class="text-xs text-slate-500">${t.role}</p>
                            </div>
                        </div>
                    </article>`;
                }).join('');
            }

            function renderFooterCol(col) {
                return `<div>
                    <h4 class="text-white font-semibold text-sm mb-3">${col.title}</h4>
                    <ul class="space-y-2">
                        ${col.links.map(l => `<li><a href="${l.href}" class="footer-link text-sm text-slate-400 hover:text-emerald-300 transition-colors">${l.label}</a></li>`).join('')}
                    </ul>
                </div>`;
            }

            function renderContactInfo(items) {
                return items.map(c =>
                    `<div class="flex items-center gap-2">
                        <i class="${c.icon} text-emerald-400 text-sm"></i>
                        <span>${c.text}</span>
                    </div>`
                ).join('');
            }

            // ━━━ MOUNT ━━━

            document.getElementById('nav-list-desktop').innerHTML = renderNavItems(navItems);
            document.getElementById('nav-list-mobile').innerHTML = renderNavItems(navItems);
            document.getElementById('hero-stats').innerHTML = renderHeroStats(heroStats);
            document.getElementById('domain-grid').innerHTML = renderDomains(domains);
            document.getElementById('steps-grid').innerHTML = renderSteps(steps);
            document.getElementById('tools-grid').innerHTML = renderTools(tools);
            document.getElementById('testimonial-grid').innerHTML = renderTestimonials(testimonials);

            document.getElementById('footer-col-1').innerHTML = renderFooterCol(footerColumns[0]);
            document.getElementById('footer-col-2').innerHTML = renderFooterCol(footerColumns[1]);
            document.getElementById('footer-col-3').innerHTML = renderFooterCol(footerColumns[2]);

            document.getElementById('contact-info').innerHTML = renderContactInfo(contactInfo);

            // ━━━ EVENT DELEGATION ━━━

            document.addEventListener('click', function(e) {
                // Smooth scroll for all anchor links starting with #
                const link = e.target.closest('a[href^="#"]');
                if (link) {
                    e.preventDefault();
                    const target = document.querySelector(link.getAttribute('href'));
                    if (target) {
                        target.scrollIntoView({ behavior: 'smooth' });
                        // Close mobile menu if open
                        const menu = document.getElementById('mobile-menu');
                        const toggle = document.getElementById('mobile-toggle');
                        if (menu && toggle && !menu.classList.contains('hidden')) {
                            menu.classList.add('hidden');
                            toggle.setAttribute('aria-expanded', 'false');
                            toggle.querySelector('i').className = 'fas fa-bars text-xl';
                        }
                    }
                }

                // Handle "Explore More" links that go nowhere
                const explore = e.target.closest('a[href="#"]:not([href^="#domain"]):not([href^="#hero"]):not([href^="#contact"]):not([href^="#tools"]):not([href^="#testimonials"]):not([href^="#how-it-works"])');
                if (explore && explore.getAttribute('href') === '#') {
                    e.preventDefault();
                    // no-op
                }
            });

            // ━━━ MOBILE TOGGLE ━━━

            document.getElementById('mobile-toggle').addEventListener('click', function() {
                const menu = document.getElementById('mobile-menu');
                const expanded = this.getAttribute('aria-expanded') === 'true';
                menu.classList.toggle('hidden');
                this.setAttribute('aria-expanded', !expanded);
                const icon = this.querySelector('i');
                if (menu.classList.contains('hidden')) {
                    icon.className = 'fas fa-bars text-xl';
                } else {
                    icon.className = 'fas fa-times text-xl';
                }
            });

        })();
    </script>

</body>
</html>
