<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>RobloxVerse - Mega Enciclopedia Final (2004–2026)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Outfit:wght@700;800;900&display=swap" rel="stylesheet" />
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background: radial-gradient(circle at top right, #1e1b4b 0%, #090d1f 45%, #05070f 100%);
            color: #e2e8f0;
            min-height: 100vh;
            overflow-x: hidden;
        }
        .font-display {
            font-family: 'Outfit', sans-serif;
        }
        .glass-card {
            background: rgba(15, 23, 42, 0.72);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
        }
        .btn-purple {
            background: linear-gradient(135deg, #7c3aed, #2563eb);
            color: #fff;
            box-shadow: 0 4px 18px rgba(124, 58, 237, 0.35);
        }
        .btn-purple:hover {
            filter: brightness(1.1);
        }
        .btn-ghost {
            background: rgba(255, 255, 255, 0.06);
            color: #e2e8f0;
            border: 1px solid rgba(255, 255, 255, 0.12);
        }
        .btn-ghost:hover {
            background: rgba(255, 255, 255, 0.14);
        }
        /* Tarjetas 3D Flip */
        .flip-card {
            perspective: 1000px;
            height: 185px;
            cursor: pointer;
        }
        .flip-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.6s;
            transform-style: preserve-3d;
        }
        .flip-card.flipped .flip-inner {
            transform: rotateY(180deg);
        }
        .flip-face {
            position: absolute;
            inset: 0;
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
            border-radius: 1.5rem;
        }
        .flip-back {
            transform: rotateY(180deg);
        }
        /* Barra de progreso de lectura */
        #scroll-progress {
            position: fixed;
            top: 0;
            left: 0;
            height: 3px;
            width: 0%;
            background: linear-gradient(90deg, #22d3ee, #a855f7, #ec4899);
            z-index: 60;
            transition: width 0.08s linear;
        }
    </style>
</head>
<body class="selection:bg-cyan-500/30 selection:text-cyan-200">
    <div id="scroll-progress"></div>

    <!-- Navbar -->
    <header class="sticky top-0 z-40 border-b border-white/10 bg-[#05070f]/80 backdrop-blur-xl">
        <div class="max-w-7xl mx-auto px-4 py-3 flex flex-col md:flex-row items-center justify-between gap-2">
            <a href="#inicio" class="font-display font-black text-xl tracking-tight text-white flex items-center gap-2">
                <span class="w-7 h-7 rounded-lg bg-gradient-to-br from-cyan-400 to-purple-600 inline-flex items-center justify-center text-xs font-black text-slate-950">R</span>
                Roblox<span class="text-cyan-400">Verse</span>
            </a>
            <nav class="flex flex-wrap items-center justify-center gap-1 sm:gap-1.5 max-w-full">
                <a href="#inicio" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Inicio</a>
                <a href="#historia" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Historia</a>
                <a href="#juegos" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Juegos</a>
                <a href="#avatares" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Avatares</a>
                <a href="#curiosidades" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Curiosidades</a>
                <a href="#calculadora" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Calculadora</a>
                <a href="#minijuegos" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Minijuegos</a>
                <a href="#trivia" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Trivia</a>
                <a href="#glosario" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Glosario</a>
                <a href="#estudio" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Estudio</a>
                <a href="#seguridad" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Seguridad</a>
                <a href="#creadores" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-200 hover:bg-white/10 hover:text-cyan-300 transition whitespace-nowrap">Creadores</a>
            </nav>
        </div>
    </header>

    <!-- Hero -->
    <section id="inicio" class="max-w-6xl mx-auto px-4 sm:px-6 pt-14 pb-12 text-center">
        <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-500/15 border border-cyan-400/30 text-cyan-300 text-xs font-bold uppercase tracking-wider">
            Enciclopedia Interactiva • Edición 2026
        </span>
        <h1 class="mt-5 font-display font-black text-4xl sm:text-6xl text-white leading-tight">
            Todo el universo de <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-purple-400 to-pink-400">Roblox</span> en un solo lugar
        </h1>
        <p class="mt-4 max-w-2xl mx-auto text-slate-300 text-sm sm:text-base">
            Recorre su historia desde 2004 hasta 2026, explora los 10 juegos más icónicos, calcula Robux, prueba minijuegos y desafía tu conocimiento en la trivia aleatoria.
        </p>
        <div class="mt-8 flex flex-wrap justify-center gap-3">
            <a href="#juegos" class="btn-purple px-6 py-3 rounded-2xl text-sm font-bold transition hover:scale-[1.03]">Explorar Juegos</a>
            <a href="#minijuegos" class="btn-ghost px-6 py-3 rounded-2xl text-sm font-bold transition">Jugar Minijuegos</a>
            <a href="#trivia" class="btn-ghost px-6 py-3 rounded-2xl text-sm font-bold transition">Jugar Trivia</a>
        </div>
        <div class="mt-10 grid grid-cols-2 sm:grid-cols-4 gap-3 max-w-3xl mx-auto">
            <div class="glass-card rounded-2xl p-3 border border-white/10">
                <div class="font-display font-black text-xl text-cyan-300">2006–2026</div>
                <div class="text-[11px] text-slate-400">20 años de historia</div>
            </div>
            <div class="glass-card rounded-2xl p-3 border border-white/10">
                <div class="font-display font-black text-xl text-purple-300">10</div>
                <div class="text-[11px] text-slate-400">Juegos icónicos</div>
            </div>
            <div class="glass-card rounded-2xl p-3 border border-white/10">
                <div class="font-display font-black text-xl text-emerald-300">3</div>
                <div class="text-[11px] text-slate-400">Minijuegos activos</div>
            </div>
            <div class="glass-card rounded-2xl p-3 border border-white/10">
                <div class="font-display font-black text-xl text-amber-300">15</div>
                <div class="text-[11px] text-slate-400">Preguntas de trivia</div>
            </div>
        </div>
    </section>

    <!-- 1. Línea de Tiempo (2004 - 2026) -->
    <section id="historia" class="max-w-5xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Línea de Tiempo (2004–2026)</h2>
            <p class="text-slate-400 text-sm mt-2">Desde DynaBlocks y Roblox Beta hasta la era moderna de 2026.</p>
        </div>
        <div class="flex flex-wrap justify-center gap-2 mb-6">
            <button data-era="todas" class="era-filter btn-purple px-3.5 py-1.5 rounded-xl text-xs font-bold">Todas (2004–2026)</button>
            <button data-era="clasica" class="era-filter btn-ghost px-3.5 py-1.5 rounded-xl text-xs font-bold">2004–2011 Orígenes</button>
            <button data-era="expansion" class="era-filter btn-ghost px-3.5 py-1.5 rounded-xl text-xs font-bold">2012–2018 Expansión</button>
            <button data-era="moderna" class="era-filter btn-ghost px-3.5 py-1.5 rounded-xl text-xs font-bold">2019–2026 Moderna</button>
        </div>
        <div id="timeline-items" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- 2. Juegos Icónicos -->
    <section id="juegos" class="max-w-6xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Juegos Icónicos</h2>
            <p class="text-slate-400 text-sm mt-2">Haz clic en cualquier juego para ver su ficha completa y consejo pro.</p>
        </div>
        <div class="flex flex-col sm:flex-row items-center justify-between gap-3 mb-6">
            <div class="flex flex-wrap justify-center gap-2">
                <button data-filter="todos" class="g-filter btn-purple px-3.5 py-1.5 rounded-xl text-xs font-bold">Todos</button>
                <button data-filter="pvp" class="g-filter btn-ghost px-3.5 py-1.5 rounded-xl text-xs font-bold">Acción / PvP</button>
                <button data-filter="roleplay" class="g-filter btn-ghost px-3.5 py-1.5 rounded-xl text-xs font-bold">Roleplay</button>
                <button data-filter="terror" class="g-filter btn-ghost px-3.5 py-1.5 rounded-xl text-xs font-bold">Terror</button>
                <button data-filter="clasicos" class="g-filter btn-ghost px-3.5 py-1.5 rounded-xl text-xs font-bold">Clásicos</button>
            </div>
            <input id="game-search" type="text" placeholder="Buscar juego..." class="w-full sm:w-64 px-4 py-2 rounded-xl bg-white/5 border border-white/10 text-sm text-white placeholder:text-slate-400 focus:outline-none focus:border-cyan-400" />
        </div>
        <div id="games-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
    </section>

    <!-- 2.5 Evolución de Avatares -->
    <section id="avatares" class="max-w-6xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Evolución de Avatares</h2>
            <p class="text-slate-400 text-sm mt-2">De los bloques clásicos de 2006 a la personalización moderna.</p>
        </div>
        <div id="avatars-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5"></div>
    </section>

    <!-- 3. Curiosidades 3D -->
    <section id="curiosidades" class="max-w-6xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Curiosidades 3D</h2>
            <p class="text-slate-400 text-sm mt-2">Haz clic en cualquier tarjeta para girarla y descubrir el dato oculto.</p>
        </div>
        <div id="facts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
    </section>

    <!-- 4. Calculadora de Robux -->
    <section id="calculadora" class="max-w-3xl mx-auto px-4 sm:px-6 py-14">
        <div class="glass-card rounded-3xl p-6 sm:p-8 border border-white/10">
            <div class="text-center mb-6">
                <h2 class="font-display font-black text-3xl text-white">Calculadora de Robux</h2>
                <p class="text-slate-400 text-sm mt-1">Estima el valor aproximado en USD, COP y DevEx.</p>
            </div>
            <div class="flex flex-col sm:flex-row gap-3 items-center justify-center">
                <input id="robux-input" type="number" min="0" value="1000" class="w-full sm:w-56 px-4 py-3 rounded-2xl bg-black/40 border border-white/15 text-center font-display font-black text-2xl text-cyan-300 focus:outline-none focus:border-cyan-400" />
                <div class="flex flex-wrap justify-center gap-2">
                    <button data-rbx="400" class="rbx-preset btn-ghost px-3 py-2 rounded-xl text-xs font-bold">400</button>
                    <button data-rbx="800" class="rbx-preset btn-ghost px-3 py-2 rounded-xl text-xs font-bold">800</button>
                    <button data-rbx="1700" class="rbx-preset btn-ghost px-3 py-2 rounded-xl text-xs font-bold">1,700</button>
                    <button data-rbx="4500" class="rbx-preset btn-ghost px-3 py-2 rounded-xl text-xs font-bold">4,500</button>
                </div>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mt-6">
                <div class="rounded-2xl bg-white/5 p-4 text-center border border-white/10">
                    <div class="text-[11px] uppercase tracking-wider text-slate-400">Valor USD</div>
                    <div id="calc-usd" class="font-display font-black text-2xl text-cyan-300 mt-1">$12.50</div>
                </div>
                <div class="rounded-2xl bg-white/5 p-4 text-center border border-white/10">
                    <div class="text-[11px] uppercase tracking-wider text-slate-400">Valor COP (aprox)</div>
                    <div id="calc-cop" class="font-display font-black text-2xl text-emerald-300 mt-1">$52,500</div>
                </div>
                <div class="rounded-2xl bg-white/5 p-4 text-center border border-white/10">
                    <div class="text-[11px] uppercase tracking-wider text-slate-400">DevEx USD</div>
                    <div id="calc-devex" class="font-display font-black text-2xl text-purple-300 mt-1">$3.50</div>
                </div>
            </div>
        </div>
    </section>

    <!-- 4.5 Minijuegos Interactivos -->
    <section id="minijuegos" class="max-w-6xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Minijuegos Interactivos</h2>
            <p class="text-slate-400 text-sm mt-2">Prueba tus reflejos o crea tu próximo nombre épico de Roblox.</p>
        </div>
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <!-- CPS Test -->
            <div class="glass-card rounded-3xl p-6 border border-cyan-500/30 flex flex-col">
                <h3 class="font-display font-bold text-xl text-white mb-1">⚡ Test de Clics (CPS)</h3>
                <p class="text-xs text-slate-400 mb-4">Haz tantos clics como puedas en 5 segundos.</p>
                <div class="grid grid-cols-3 gap-2 text-center mb-4">
                    <div class="rounded-xl bg-white/5 p-2.5"><div class="text-[10px] text-slate-400">Tiempo</div><div id="cps-time" class="font-display font-black text-lg text-cyan-300">5.0s</div></div>
                    <div class="rounded-xl bg-white/5 p-2.5"><div class="text-[10px] text-slate-400">Clics</div><div id="cps-count" class="font-display font-black text-lg text-white">0</div></div>
                    <div class="rounded-xl bg-white/5 p-2.5"><div class="text-[10px] text-slate-400">Récord CPS</div><div id="cps-best" class="font-display font-black text-lg text-emerald-300">0.0</div></div>
                </div>
                <button id="cps-btn" class="w-full py-10 rounded-2xl bg-gradient-to-br from-cyan-500/30 to-purple-600/30 border-2 border-dashed border-cyan-400/60 hover:border-cyan-300 active:scale-[0.98] transition font-display font-black text-xl text-white select-none">
                    ¡HAZ CLIC PARA EMPEZAR!
                </button>
                <div class="mt-3 flex items-center justify-between text-xs text-slate-300">
                    <span id="cps-result">Listo para jugar</span>
                    <button id="cps-reset" class="text-cyan-300 hover:underline font-semibold">Reiniciar</button>
                </div>
            </div>

            <!-- Generador de Nombres -->
            <div class="glass-card rounded-3xl p-6 border border-purple-500/30 flex flex-col">
                <h3 class="font-display font-bold text-xl text-white mb-1">🎲 Generador de Nombres</h3>
                <p class="text-xs text-slate-400 mb-4">Elige un estilo y genera tu próximo usuario.</p>
                <div class="flex flex-wrap gap-2 mb-4">
                    <button data-style="pvp" class="name-style btn-purple px-3 py-1.5 rounded-lg text-xs font-bold">Pro / PvP</button>
                    <button data-style="aesthetic" class="name-style btn-ghost px-3 py-1.5 rounded-lg text-xs font-bold">Aesthetic</button>
                    <button data-style="clasico" class="name-style btn-ghost px-3 py-1.5 rounded-lg text-xs font-bold">Clásico</button>
                    <button data-style="oscuro" class="name-style btn-ghost px-3 py-1.5 rounded-lg text-xs font-bold">Oscuro</button>
                </div>
                <div class="flex-1 rounded-2xl bg-black/40 border border-white/10 p-5 flex flex-col items-center justify-center text-center min-h-[120px]">
                    <div id="generated-name" class="font-display font-black text-2xl sm:text-3xl text-cyan-300 break-all">ShadowBlox_99</div>
                    <span id="copy-feedback" class="text-[11px] text-emerald-400 mt-1 h-4"></span>
                </div>
                <div class="mt-4 flex gap-3">
                    <button id="gen-name-btn" class="flex-1 btn-purple py-2.5 rounded-xl text-xs font-bold">Generar Nombre</button>
                    <button id="copy-name-btn" class="btn-ghost px-4 py-2.5 rounded-xl text-xs font-bold">Copiar</button>
                </div>
            </div>

            <!-- Test de Reflejos -->
            <div class="glass-card rounded-3xl p-6 border border-emerald-500/30 flex flex-col">
                <h3 class="font-display font-bold text-xl text-white mb-1">🎯 Test de Reflejos</h3>
                <p class="text-xs text-slate-400 mb-4">Haz clic apenas la caja cambie a verde.</p>
                <button id="react-box" class="flex-1 min-h-[160px] w-full rounded-2xl bg-slate-800 border-2 border-white/15 flex flex-col items-center justify-center text-center p-4 transition select-none">
                    <span id="react-title" class="font-display font-black text-xl text-white">Clic para empezar</span>
                    <span id="react-sub" class="text-xs text-slate-300 mt-1">Espera el color verde</span>
                </button>
                <div class="mt-3 flex items-center justify-between text-xs text-slate-300">
                    <span>Último: <strong id="react-last" class="text-emerald-300">—</strong></span>
                    <span>Récord: <strong id="react-best" class="text-cyan-300">—</strong></span>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. Trivia Aleatoria -->
    <section id="trivia" class="max-w-3xl mx-auto px-4 sm:px-6 py-14">
        <div class="glass-card rounded-3xl p-6 sm:p-8 border border-white/10">
            <div class="flex items-center justify-between mb-4">
                <h2 class="font-display font-black text-2xl sm:text-3xl text-white">Trivia Roblox</h2>
                <span id="trivia-progress" class="px-3 py-1 rounded-full bg-purple-500/20 text-purple-300 text-xs font-bold">1 / 7</span>
            </div>
            <div id="trivia-game">
                <p id="trivia-question" class="text-base sm:text-lg font-semibold text-white mb-5"></p>
                <div id="trivia-options" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                <div class="mt-5 flex items-center justify-between">
                    <span id="trivia-score" class="text-xs text-slate-300 font-semibold">Puntos: 0</span>
                    <button id="trivia-next" class="hidden btn-purple px-5 py-2 rounded-xl text-xs font-bold">Siguiente →</button>
                </div>
            </div>
            <div id="trivia-end" class="hidden text-center py-6">
                <div class="text-5xl mb-3">🏆</div>
                <h3 class="font-display font-black text-2xl text-white">¡Trivia Completada!</h3>
                <p id="trivia-final-text" class="text-slate-300 text-sm mt-2"></p>
                <button id="trivia-restart" class="mt-5 btn-purple px-6 py-2.5 rounded-xl text-sm font-bold">Jugar de nuevo</button>
            </div>
        </div>
    </section>

    <!-- 5.5 Glosario Gamer Roblox -->
    <section id="glosario" class="max-w-6xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Glosario Gamer de Roblox</h2>
            <p class="text-slate-400 text-sm mt-2">Aprende el significado de las palabras más usadas en la comunidad.</p>
        </div>
        <div class="max-w-md mx-auto mb-6">
            <input id="glossary-search" type="text" placeholder="Buscar término (ej: Obby, AFK, Godly)..." class="w-full px-4 py-2.5 rounded-xl bg-white/5 border border-white/10 text-sm text-white placeholder:text-slate-400 focus:outline-none focus:border-cyan-400" />
        </div>
        <div id="glossary-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
    </section>

    <!-- 5.55 Guía Rápida de Creación y Plataformas -->
    <section id="estudio" class="max-w-6xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Cómo Funciona por Dentro</h2>
            <p class="text-slate-400 text-sm mt-2">Explicación sencilla de las herramientas, monedas y dispositivos de Roblox.</p>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
            <div class="glass-card rounded-3xl p-6 border border-cyan-500/25">
                <div class="text-3xl mb-2">💻</div>
                <h3 class="font-display font-bold text-lg text-white">Roblox Studio y Luau</h3>
                <p class="text-xs text-slate-300 mt-2 leading-relaxed">
                    Es el programa gratuito donde se crean los mapas. Usa <strong>Luau</strong> (un lenguaje basado en Lua) para programar puertas, enemigos, tiendas y sistemas de puntos.
                </p>
            </div>
            <div class="glass-card rounded-3xl p-6 border border-purple-500/25">
                <div class="text-3xl mb-2">🎟️</div>
                <h3 class="font-display font-bold text-lg text-white">Pases, UGC y Economía</h3>
                <p class="text-xs text-slate-300 mt-2 leading-relaxed">
                    Los creadores pueden vender <strong>Gamepasses</strong> (ventajas dentro de un juego) y accesorios <strong>UGC</strong>. Los ingresos calificados pueden cambiarse por dinero real mediante <strong>DevEx</strong>.
                </p>
            </div>
            <div class="glass-card rounded-3xl p-6 border border-emerald-500/25">
                <div class="text-3xl mb-2">📱</div>
                <h3 class="font-display font-bold text-lg text-white">Juego Cruzado (Cross-Play)</h3>
                <p class="text-xs text-slate-300 mt-2 leading-relaxed">
                    Puedes empezar una partida en PC, seguir en celular o tablet y jugar en consola manteniendo tu misma cuenta, avatar y progreso guardado en la nube.
                </p>
            </div>
        </div>
        <!-- Ejemplo práctico de código en Luau (Roblox Studio) -->
        <div class="mt-6 glass-card rounded-3xl p-5 sm:p-6 border border-cyan-500/30">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <div>
                    <span class="px-2.5 py-0.5 rounded-full bg-cyan-500/20 text-cyan-300 text-[10px] font-bold uppercase tracking-wider">Ejemplo Luau / Lua</span>
                    <h3 class="font-display font-bold text-lg text-white mt-1">Bloque que da monedas al tocarlo</h3>
                </div>
                <button id="copy-lua-btn" class="btn-ghost px-3.5 py-1.5 rounded-xl text-xs font-bold">Copiar código</button>
            </div>
            <pre class="rounded-2xl bg-black/50 border border-white/10 p-4 overflow-x-auto text-xs sm:text-sm text-cyan-200 font-mono leading-relaxed"><code id="lua-code-sample">-- Script dentro de una Part en Roblox Studio
local bloque = script.Parent
local debounce = false

bloque.Touched:Connect(function(hit)
    if debounce then return end
    local jugador = game.Players:GetPlayerFromCharacter(hit.Parent)
    if jugador then
        debounce = true
        -- Suma 10 monedas si existe leaderstats
        local stats = jugador:FindFirstChild("leaderstats")
        if stats and stats:FindFirstChild("Monedas") then
            stats.Monedas.Value += 10
        end
        print(jugador.Name .. " tocó el bloque y ganó monedas!")
        task.wait(2) -- Espera 2 segundos antes de reactivar
        debounce = false
    end
end)</code></pre>
            <p id="lua-copy-feedback" class="text-[11px] text-emerald-400 mt-2 h-4"></p>
        </div>
    </section>

    <!-- 5.6 Guía de Seguridad Anti-Estafas -->
    <section id="seguridad" class="max-w-6xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Guía de Seguridad Anti-Estafas</h2>
            <p class="text-slate-400 text-sm mt-2">Protege tu cuenta, tus Robux y tus objetos en todo momento.</p>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
            <div class="glass-card rounded-3xl p-6 border border-rose-500/30">
                <div class="text-3xl mb-2">🚫</div>
                <h3 class="font-display font-bold text-lg text-white">Cero "Robux Gratis"</h3>
                <p class="text-xs text-slate-300 mt-2 leading-relaxed">Ninguna página ni video externo regala Robux. Nunca ingreses tu contraseña fuera de <strong>roblox.com</strong>.</p>
            </div>
            <div class="glass-card rounded-3xl p-6 border border-amber-500/30">
                <div class="text-3xl mb-2">🤝</div>
                <h3 class="font-display font-bold text-lg text-white">Evita el Trust Trade</h3>
                <p class="text-xs text-slate-300 mt-2 leading-relaxed">Si alguien te pide entregar tu mascota o cuchillo primero "para confiar", es estafa segura. Usa solo la ventana oficial de intercambio.</p>
            </div>
            <div class="glass-card rounded-3xl p-6 border border-emerald-500/30">
                <div class="text-3xl mb-2">🔐</div>
                <h3 class="font-display font-bold text-lg text-white">Activa el 2FA</h3>
                <p class="text-xs text-slate-300 mt-2 leading-relaxed">En la configuración de seguridad activa la verificación en dos pasos y un PIN de cuenta para bloquear cambios no autorizados.</p>
            </div>
        </div>
    </section>

    <!-- 6. Creadores Legendarios -->
    <section id="creadores" class="max-w-6xl mx-auto px-4 sm:px-6 py-14">
        <div class="text-center mb-8">
            <h2 class="font-display font-black text-3xl sm:text-4xl text-white">Creadores Legendarios</h2>
            <p class="text-slate-400 text-sm mt-2">Las mentes detrás de los juegos más icónicos de la historia de Roblox.</p>
        </div>
        <div id="creators-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
    </section>

    <!-- Footer -->
    <footer class="border-t border-white/10 mt-10 py-8 px-4 text-center bg-black/30">
        <div class="font-display font-black text-lg text-white">Roblox<span class="text-cyan-400">Verse</span></div>
        <p class="text-xs text-slate-400 mt-1">Enciclopedia interactiva hecha por fans • Edición 2006–2026</p>
        <div class="mt-3 flex flex-wrap justify-center gap-3 text-[11px] text-slate-400">
            <a href="#inicio" class="hover:text-cyan-300">Inicio</a>
            <a href="#historia" class="hover:text-cyan-300">Historia</a>
            <a href="#juegos" class="hover:text-cyan-300">Juegos</a>
            <a href="#minijuegos" class="hover:text-cyan-300">Minijuegos</a>
            <a href="#trivia" class="hover:text-cyan-300">Trivia</a>
            <a href="#glosario" class="hover:text-cyan-300">Glosario</a>
            <a href="#estudio" class="hover:text-cyan-300">Estudio</a>
            <a href="#seguridad" class="hover:text-cyan-300">Seguridad</a>
        </div>
    </footer>

    <!-- Botón volver arriba -->
    <button id="back-to-top" onclick="window.scrollTo({top:0,behavior:'smooth'})" class="hidden fixed bottom-5 right-5 z-40 w-11 h-11 rounded-full btn-purple items-center justify-center text-lg font-bold shadow-xl" aria-label="Volver arriba">↑</button>

    <!-- Modal de Juego -->
    <div id="game-modal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="glass-card w-full max-w-lg rounded-3xl overflow-hidden border border-white/15 shadow-2xl">
            <div id="modal-cover" class="h-44 relative flex flex-col items-center justify-center"></div>
            <div class="p-6">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                    <span id="modal-genre" class="px-3 py-1 rounded-full text-xs font-bold uppercase"></span>
                    <span id="modal-stats" class="text-xs font-bold text-cyan-300"></span>
                </div>
                <h3 id="modal-title" class="font-display font-black text-2xl text-white"></h3>
                <p id="modal-desc" class="text-xs sm:text-sm text-slate-300 mt-2 leading-relaxed"></p>
                <div class="grid grid-cols-3 gap-2 mt-4 text-center">
                    <div class="rounded-xl bg-white/5 p-2"><div class="text-[10px] text-slate-400">Año</div><div id="modal-year" class="text-xs font-bold text-white"></div></div>
                    <div class="rounded-xl bg-white/5 p-2"><div class="text-[10px] text-slate-400">Dificultad</div><div id="modal-difficulty" class="text-xs font-bold text-white"></div></div>
                    <div class="rounded-xl bg-white/5 p-2"><div class="text-[10px] text-slate-400">Modo</div><div id="modal-mode" class="text-xs font-bold text-white"></div></div>
                </div>
                <div id="modal-mechanics" class="flex flex-wrap gap-2 mt-4"></div>
                <div class="mt-4 rounded-2xl bg-cyan-500/10 border border-cyan-400/25 p-3">
                    <div class="text-[10px] font-bold uppercase text-cyan-300">Consejo Pro</div>
                    <p id="modal-tip" class="text-xs text-slate-200 mt-1"></p>
                </div>
                <div class="mt-5 flex justify-end gap-2">
                    <button id="close-game-modal" class="btn-ghost px-4 py-2 rounded-xl text-xs font-bold">Cerrar</button>
                    <button id="modal-ok-btn" class="btn-purple px-5 py-2 rounded-xl text-xs font-bold">¡Entendido!</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // ====== 0. EFECTOS DE SONIDO (Web Audio API) ======
        let audioCtx = null;
        function playSound(type) {
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === 'suspended') audioCtx.resume();
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                const now = audioCtx.currentTime;
                if (type === 'win') {
                    osc.frequency.setValueAtTime(523, now);
                    osc.frequency.setValueAtTime(659, now + 0.08);
                    osc.frequency.setValueAtTime(784, now + 0.16);
                    gain.gain.setValueAtTime(0.06, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
                    osc.start(now);
                    osc.stop(now + 0.25);
                } else {
                    osc.frequency.setValueAtTime(600, now);
                    gain.gain.setValueAtTime(0.04, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
                    osc.start(now);
                    osc.stop(now + 0.06);
                }
            } catch (e) {}
        }
        // ====== 1. LÍNEA DE TIEMPO (2004 - 2026) ======
        const timelineData = [
            {
                year: "2004", era: "clasica", title: "Nace DynaBlocks", tag: "Origen", icon: "🧱", placeId: null, color: "from-purple-700 to-indigo-900",
                svg: `<svg viewBox="0 0 320 140" class="w-full h-full object-cover" xmlns="http://www.w3.org/2000/svg"><rect width="320" height="140" fill="#1e1b4b"/><g transform="translate(95,28)"><rect x="0" y="38" width="52" height="32" rx="4" fill="#ef4444"/><rect x="8" y="30" width="12" height="8" rx="2" fill="#f87171"/><rect x="32" y="30" width="12" height="8" rx="2" fill="#f87171"/><rect x="56" y="38" width="52" height="32" rx="4" fill="#3b82f6"/><rect x="64" y="30" width="12" height="8" rx="2" fill="#60a5fa"/><rect x="88" y="30" width="12" height="8" rx="2" fill="#60a5fa"/><rect x="28" y="6" width="52" height="32" rx="4" fill="#facc15"/><rect x="36" y="-2" width="12" height="8" rx="2" fill="#fde047"/><rect x="60" y="-2" width="12" height="8" rx="2" fill="#fde047"/></g><text x="160" y="122" text-anchor="middle" fill="#e2e8f0" font-family="monospace" font-weight="900" font-size="16" letter-spacing="2">DYNABLOCKS 2004</text></svg>`,
                desc: "David Baszucki y Erik Cassel crean DynaBlocks, el primer prototipo en bloques con físicas donde nació la idea de Roblox."
            },
            {
                year: "2005", era: "clasica", title: "GoBlocks y Roblox Beta", tag: "Beta", icon: "🛠️", placeId: null, color: "from-blue-700 to-slate-900",
                svg: `<svg viewBox="0 0 320 140" class="w-full h-full object-cover" xmlns="http://www.w3.org/2000/svg"><rect width="320" height="140" fill="#0f172a"/><rect x="44" y="18" width="232" height="104" rx="8" fill="#1e293b" stroke="#64748b" stroke-width="2"/><rect x="44" y="18" width="232" height="22" rx="6" fill="#2563eb"/><circle cx="58" cy="29" r="3.5" fill="#fca5a5"/><circle cx="70" cy="29" r="3.5" fill="#fde047"/><circle cx="82" cy="29" r="3.5" fill="#86efac"/><text x="160" y="72" text-anchor="middle" fill="#f8fafc" font-family="sans-serif" font-weight="900" font-size="22" letter-spacing="1">ROBLOX</text><rect x="118" y="82" width="84" height="20" rx="4" fill="#dc2626"/><text x="160" y="96" text-anchor="middle" fill="#ffffff" font-family="monospace" font-weight="700" font-size="11">BETA 2005</text></svg>`,
                desc: "Tras probar el nombre GoBlocks, pasa a llamarse oficialmente Roblox en su fase Beta cerrada con los primeros testers y mapas."
            },
            {
                year: "2006", era: "clasica", title: "Lanzamiento Oficial de Roblox", tag: "Lanzamiento", icon: "🚀", placeId: null, color: "from-cyan-700 to-blue-900",
                svg: `<svg viewBox="0 0 320 140" class="w-full h-full object-cover" xmlns="http://www.w3.org/2000/svg"><rect width="320" height="140" fill="#0c4a6e"/><g transform="translate(132,18)"><rect x="14" y="4" width="28" height="28" rx="4" fill="#facc15"/><rect x="6" y="34" width="44" height="36" rx="4" fill="#2563eb"/><rect x="10" y="72" width="16" height="22" rx="2" fill="#22c55e"/><rect x="30" y="72" width="16" height="22" rx="2" fill="#22c55e"/><circle cx="23" cy="15" r="2" fill="#0f172a"/><circle cx="33" cy="15" r="2" fill="#0f172a"/><path d="M22 22 Q28 27 34 22" stroke="#0f172a" stroke-width="2" fill="none"/></g><text x="160" y="128" text-anchor="middle" fill="#e0f2fe" font-family="monospace" font-weight="800" font-size="12">1 SEP 2006 • LANZAMIENTO</text></svg>`,
                desc: "El 1 de septiembre de 2006 Roblox abre sus puertas al público con su primer catálogo y mundos creados por la comunidad."
            },
            {
                year: "2007", era: "clasica", title: "Economía Clásica: Tix y Robux", tag: "Economía", icon: "🎟️", placeId: null, color: "from-amber-600 to-orange-900",
                svg: `<svg viewBox="0 0 320 140" class="w-full h-full object-cover" xmlns="http://www.w3.org/2000/svg"><rect width="320" height="140" fill="#451a03"/><g transform="translate(46,36) rotate(-8)"><rect width="108" height="62" rx="8" fill="#f59e0b" stroke="#fef3c7" stroke-width="3"/><text x="54" y="40" text-anchor="middle" fill="#451a03" font-family="sans-serif" font-weight="900" font-size="24">TIX</text></g><g transform="translate(166,30) rotate(6)"><rect width="108" height="62" rx="8" fill="#10b981" stroke="#d1fae5" stroke-width="3"/><text x="54" y="40" text-anchor="middle" fill="#064e3b" font-family="sans-serif" font-weight="900" font-size="22">ROBUX</text></g></svg>`,
                desc: "Llegan los Tickets (Tix) diarios gratis y los Robux para comprar ropa, sombreros y pases de juego."
            },
            { year: "2008", era: "clasica", title: "Nacen los Clásicos Eternos", tag: "Clásico", icon: "🌪️", placeId: 189707, color: "from-emerald-500 to-teal-700", desc: "Se estrenan juegos legendarios como Natural Disaster Survival y Work at a Pizza Place, además de los Guests." },
            { year: "2014", era: "expansion", title: "Boom de Minijuegos y MM2", tag: "Viral", icon: "🗡️", placeId: 142823291, color: "from-rose-600 to-red-800", desc: "Murder Mystery 2 populariza el misterio y el intercambio; crece la comunidad de creadores y el cabello Bacon." },
            { year: "2016", era: "expansion", title: "Adiós a los Tix y Llega R15", tag: "Cambio", icon: "💸", placeId: 192800, color: "from-slate-600 to-purple-800", desc: "Roblox unifica su moneda eliminando los Tix y presenta avatares más articulados para animaciones modernas." },
            { year: "2017–2018", era: "expansion", title: "Adiós Guests y Nace Tower of Hell", tag: "Evolución", icon: "🗼", placeId: 1962086868, color: "from-indigo-600 to-cyan-700", desc: "Se retiran los Guests por seguridad y los obbies competitivos sin checkpoints ganan millones de jugadores." },
            { year: "2019–2020", era: "moderna", title: "Adopt Me!, Blox Fruits y Brookhaven", tag: "Récord", icon: "🏡", placeId: 4924922222, color: "from-pink-500 to-purple-700", desc: "El roleplay, las mascotas y los RPG marítimos disparan la audiencia global a niveles históricos." },
            { year: "2021", era: "moderna", title: "El Gran Apagón de Octubre", tag: "Historia", icon: "⚠️", placeId: 2753915549, color: "from-red-600 to-slate-800", desc: "Una caída técnica de casi 3 días deja una lección clave sobre infraestructura y servidores en la nube." },
            { year: "2022–2023", era: "moderna", title: "Terror Moderno con DOORS", tag: "Terror", icon: "🚪", placeId: 6516141723, color: "from-amber-700 to-stone-900", desc: "Experiencias con mejor iluminación, audio espacial y mecánicas de sigilo elevan el estándar de calidad." },
            { year: "2024–2026", era: "moderna", title: "Era Competitiva, UGC y Rivals", tag: "Actual", icon: "⚔️", placeId: 17625359962, color: "from-cyan-500 to-violet-700", desc: "Duelos rápidos como Roblox Rivals, eventos globales y herramientas de creación consolidan los 20 años de la plataforma." }
        ];
        const timelineBox = document.getElementById('timeline-items');
        let currentEraFilter = 'todas';
        function renderTimeline() {
            if (!timelineBox) return;
            const list = timelineData.filter(t => currentEraFilter === 'todas' || t.era === currentEraFilter);
            timelineBox.innerHTML = list.map(t => `
                <article class="glass-card rounded-3xl overflow-hidden border border-white/10 hover:border-cyan-400/40 transition flex flex-col">
                    <div class="h-36 relative bg-gradient-to-br ${t.color} flex flex-col items-center justify-center overflow-hidden">
                        ${t.svg ? t.svg : `<span class="text-5xl drop-shadow">${t.icon}</span><span class="font-display font-black text-white/90 text-xs tracking-widest mt-1">${t.year}</span>`}
                        ${t.placeId ? `<img data-place-id="${t.placeId}" alt="${t.title}" class="rbx-live-thumb absolute inset-0 w-full h-full object-cover opacity-0 transition-opacity duration-500" onload="this.classList.remove('opacity-0')" onerror="this.remove()" />` : ''}
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-black/55 backdrop-blur-md text-[10px] font-bold uppercase text-cyan-300">${t.year}</span>
                        <span class="absolute top-3 right-3 px-2.5 py-1 rounded-full bg-black/55 backdrop-blur-md text-[10px] font-bold uppercase text-white">${t.tag}</span>
                    </div>
                    <div class="p-5 flex-1">
                        <h3 class="font-display font-bold text-lg text-white">${t.title}</h3>
                        <p class="text-xs text-slate-300 mt-1.5 leading-relaxed">${t.desc}</p>
                    </div>
                </article>
            `).join('');
            if (typeof loadLiveRobloxThumbs === 'function') loadLiveRobloxThumbs();
        }
        document.querySelectorAll('.era-filter').forEach(btn => {
            btn.addEventListener('click', () => {
                currentEraFilter = btn.dataset.era;
                document.querySelectorAll('.era-filter').forEach(b => {
                    b.classList.remove('btn-purple');
                    b.classList.add('btn-ghost');
                });
                btn.classList.remove('btn-ghost');
                btn.classList.add('btn-purple');
                renderTimeline();
                playSound('click');
            });
        });
        renderTimeline();

        // ====== 2. JUEGOS ICÓNICOS ======
        const gamesData = [
            { id: 'brookhaven', placeId: 4924922222, title: 'Brookhaven RP', category: 'roleplay', genre: 'Roleplay', year: '2020', difficulty: 'Fácil', mode: 'Multijugador', stats: '90B+ visitas', icon: '🏡', grad: 'from-sky-500 to-blue-700', badge: 'bg-sky-500/20 text-sky-300', desc: 'El rey del roleplay en Roblox. Vive en casas modernas, conduce autos, explora secretos ocultos y rolea con amigos.', mechanics: ['Casas gratis', 'Vehículos', 'Secretos'], tip: 'Explora los túneles debajo de la ciudad y la caja fuerte del banco para encontrar salas secretas.' },
            { id: 'bloxfruits', placeId: 2753915549, title: 'Blox Fruits', category: 'pvp', genre: 'Acción / RPG', year: '2019', difficulty: 'Media', mode: 'PvP / PvE', stats: '66B+ visitas', icon: '🔥', grad: 'from-orange-500 to-red-700', badge: 'bg-orange-500/20 text-orange-300', desc: 'Conviértete en un maestro espadachín o usuario de frutas poderosas mientras navegas por los mares y derrotas jefes.', mechanics: ['Frutas', 'Raids', 'Trading'], tip: 'En el Primer Mar prioriza frutas Logia como Light o Magma para farmear sin recibir daño.' },
            { id: 'adoptme', placeId: 920587237, title: 'Adopt Me!', category: 'roleplay', genre: 'Mascotas / RP', year: '2017', difficulty: 'Fácil', mode: 'Social', stats: '44B+ visitas', icon: '🐶', grad: 'from-pink-500 to-purple-700', badge: 'bg-pink-500/20 text-pink-300', desc: 'Adopta y cría cientos de mascotas, hazlas Neon o Mega Neon y decora tu casa en la isla de la adopción.', mechanics: ['Mascotas', 'Huevos', 'Trading'], tip: 'Nunca hagas trust trade y revisa siempre dos veces la ventana de intercambio.' },
            { id: 'mm2', placeId: 142823291, title: 'Murder Mystery 2', category: 'pvp', genre: 'Deducción / PvP', year: '2014', difficulty: 'Media', mode: 'Multijugador', stats: '32B+ visitas', icon: '🗡️', grad: 'from-rose-600 to-red-900', badge: 'bg-rose-500/20 text-rose-300', desc: 'Sé Inocente, Sheriff o Asesino en partidas rápidas llenas de tensión y colecciona cuchillos Godly.', mechanics: ['Roles', 'Cuchillos', 'Eventos'], tip: 'Usa auriculares para escuchar los pasos y el sonido del cuchillo antes de que te sorprendan.' },
            { id: 'doors', placeId: 6516141723, title: 'DOORS', category: 'terror', genre: 'Terror', year: '2022', difficulty: 'Alta', mode: 'Co-op', stats: '6B+ visitas', icon: '🚪', grad: 'from-amber-700 to-stone-900', badge: 'bg-amber-500/20 text-amber-300', desc: 'Sobrevive a un hotel embrujado abriendo 100 puertas mientras esquivas entidades como Rush, Ambush, Seek y Figure.', mechanics: ['Sigilo', 'Puzzles', 'Audio'], tip: 'Si las luces parpadean, busca un armario de inmediato: viene Rush o Ambush.' },
            { id: 'toh', placeId: 1962086868, title: 'Tower of Hell', category: 'clasicos', genre: 'Obby / Parkour', year: '2018', difficulty: 'Alta', mode: 'Multijugador', stats: '29B+ visitas', icon: '🗼', grad: 'from-emerald-500 to-teal-700', badge: 'bg-emerald-500/20 text-emerald-300', desc: 'Sube torres aleatorias sin checkpoints antes de que se acabe el tiempo. Precisión pura en cada salto.', mechanics: ['Sin checkpoints', 'Mutadores', 'Parkour'], tip: 'Mantén la cámara alta en saltos curvos y no te apresures cuando el reloj esté bajo.' },
            { id: 'rivals', placeId: 17625359962, title: 'Roblox Rivals', category: 'pvp', genre: 'Shooter PvP', year: '2024', difficulty: 'Media-Alta', mode: '1v1 / Equipos', stats: '19B+ visitas', icon: '🔫', grad: 'from-cyan-500 to-indigo-700', badge: 'bg-cyan-500/20 text-cyan-300', desc: 'El shooter competitivo favorito de la nueva era: duelos rápidos 1v1 a 5v5, movimiento ágil y armas desbloqueables.', mechanics: ['Duelos', 'Rankeds', 'Movimiento'], tip: 'Combina saltos laterales con la guadaña o katana para sorprender al rival.' },
            { id: 'nds', placeId: 189707, title: 'Natural Disaster Survival', category: 'clasicos', genre: 'Clásico / Supervivencia', year: '2008', difficulty: 'Media', mode: 'Multijugador', stats: '4B+ visitas', icon: '🌪️', grad: 'from-teal-500 to-cyan-800', badge: 'bg-teal-500/20 text-teal-300', desc: 'Un clásico eterno donde debes sobrevivir a tornados, tsunamis, terremotos, meteoritos y más en una isla.', mechanics: ['Desastres', 'Físicas', 'Clásico'], tip: 'Ante un tsunami sube a la cima más alta; ante un terremoto quédate en campo abierto.' },
            { id: 'piggy', placeId: 4623386862, title: 'Piggy', category: 'terror', genre: 'Terror / Escape', year: '2020', difficulty: 'Media', mode: 'Co-op / PvP', stats: '13B+ visitas', icon: '🐷', grad: 'from-purple-600 to-fuchsia-900', badge: 'bg-purple-500/20 text-purple-300', desc: 'Encuentra llaves, desbloquea puertas y descubre la historia detrás de la infección antes de que Piggy te atrape.', mechanics: ['Historia', 'Capítulos', 'Escape'], tip: 'Memoriza el color de cada llave y coordina con tu equipo para escapar rápido.' },
            { id: 'pizza', placeId: 192800, title: 'Work at a Pizza Place', category: 'clasicos', genre: 'Clásico / Trabajo', year: '2008', difficulty: 'Fácil', mode: 'Co-op', stats: '5B+ visitas', icon: '🍕', grad: 'from-amber-500 to-red-600', badge: 'bg-amber-500/20 text-amber-300', desc: 'Trabaja como cajero, cocinero, empacador o repartidor para mantener la pizzería funcionando y decorar tu casa.', mechanics: ['Trabajos', 'Cocina', 'Clásico'], tip: 'Si faltan repartidores, toma el auto de entrega para ganar dinero extra rápido.' }
        ];

        const gamesGrid = document.getElementById('games-grid');
        const gameSearch = document.getElementById('game-search');
        let currentGameFilter = 'todos';

        async function loadLiveRobloxThumbs() {
            const imgs = document.querySelectorAll('.rbx-live-thumb[data-place-id]');
            if (!imgs.length) return;
            const ids = [...new Set([...imgs].map(img => img.dataset.placeId))].join(',');
            const url = `https://thumbnails.roproxy.com/v1/places/gameicons?placeIds=${ids}&returnPolicy=PlaceHolder&size=512x512&format=Png&isCircular=false`;
            try {
                const res = await fetch(url);
                if (!res.ok) return;
                const data = await res.json();
                const map = {};
                (data.data || []).forEach(item => {
                    if (item.targetId && item.imageUrl) map[String(item.targetId)] = item.imageUrl;
                });
                imgs.forEach(img => {
                    const realUrl = map[img.dataset.placeId];
                    if (realUrl) img.src = realUrl;
                });
            } catch (e) {}
        }

        function renderGames() {
            if (!gamesGrid) return;
            const q = (gameSearch?.value || '').trim().toLowerCase();
            const list = gamesData.filter(g => {
                const matchCat = currentGameFilter === 'todos' || g.category === currentGameFilter;
                const matchQ = !q || g.title.toLowerCase().includes(q) || g.genre.toLowerCase().includes(q);
                return matchCat && matchQ;
            });
            gamesGrid.innerHTML = list.map(g => `
                <article data-game-id="${g.id}" class="game-card glass-card rounded-3xl overflow-hidden border border-white/10 hover:border-cyan-400/50 transition cursor-pointer flex flex-col">
                    <div class="h-44 relative bg-gradient-to-br ${g.grad} flex flex-col items-center justify-center overflow-hidden">
                        <span class="text-6xl drop-shadow">${g.icon}</span>
                        <span class="text-xs font-bold text-white/90 mt-2 tracking-wide">${g.title}</span>
                        <img data-place-id="${g.placeId}" alt="${g.title}" class="rbx-live-thumb absolute inset-0 w-full h-full object-cover opacity-0 transition-opacity duration-500" onload="this.classList.remove('opacity-0')" onerror="this.remove()" />
                        <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full text-[10px] font-bold uppercase backdrop-blur-md bg-black/50 text-white">${g.genre}</span>
                        <span class="absolute bottom-3 right-3 px-2.5 py-1 rounded-full text-[10px] font-bold backdrop-blur-md bg-black/50 text-cyan-300">${g.stats}</span>
                    </div>
                    <div class="p-5 flex-1 flex flex-col">
                        <div class="flex items-center justify-between gap-2">
                            <h3 class="font-display font-bold text-lg text-white">${g.title}</h3>
                            <span class="text-[11px] font-semibold text-slate-400">${g.year}</span>
                        </div>
                        <p class="text-xs text-slate-300 mt-1.5 flex-1">${g.desc}</p>
                        <div class="mt-4 text-xs font-bold text-cyan-300">Ver ficha + Consejo Pro →</div>
                    </div>
                </article>
            `).join('');

            gamesGrid.querySelectorAll('.game-card').forEach(card => {
                card.addEventListener('click', () => {
                    const g = gamesData.find(x => x.id === card.dataset.gameId);
                    if (!g) return;
                    playSound('click');
                    const modal = document.getElementById('game-modal');
                    const cover = document.getElementById('modal-cover');
                    if (cover) {
                        cover.className = `h-44 relative bg-gradient-to-br ${g.grad} flex flex-col items-center justify-center overflow-hidden`;
                        cover.innerHTML = `<span class="text-6xl drop-shadow">${g.icon}</span><span class="text-sm font-bold text-white/90 mt-2">${g.title}</span><img data-place-id="${g.placeId}" alt="${g.title}" class="rbx-live-thumb absolute inset-0 w-full h-full object-cover opacity-0 transition-opacity duration-500" onload="this.classList.remove('opacity-0')" onerror="this.remove()" />`;
                        loadLiveRobloxThumbs();
                    }
                    document.getElementById('modal-genre').className = `px-3 py-1 rounded-full text-xs font-bold uppercase ${g.badge}`;
                    document.getElementById('modal-genre').textContent = g.genre;
                    document.getElementById('modal-year').textContent = g.year;
                    document.getElementById('modal-difficulty').textContent = g.difficulty;
                    document.getElementById('modal-mode').textContent = g.mode;
                    document.getElementById('modal-title').textContent = g.title;
                    document.getElementById('modal-desc').textContent = g.desc;
                    document.getElementById('modal-tip').textContent = g.tip;
                    document.getElementById('modal-stats').textContent = g.stats;
                    document.getElementById('modal-mechanics').innerHTML = g.mechanics.map(m => `<span class="px-2.5 py-1 rounded-lg bg-white/10 text-[11px] font-semibold text-slate-200">${m}</span>`).join('');
                    modal?.classList.remove('hidden');
                });
            });
            loadLiveRobloxThumbs();
        }

        document.querySelectorAll('.g-filter').forEach(btn => {
            btn.addEventListener('click', () => {
                currentGameFilter = btn.dataset.filter;
                document.querySelectorAll('.g-filter').forEach(b => {
                    b.classList.remove('btn-purple');
                    b.classList.add('btn-ghost');
                });
                btn.classList.remove('btn-ghost');
                btn.classList.add('btn-purple');
                renderGames();
            });
        });
        gameSearch?.addEventListener('input', renderGames);
        document.getElementById('close-game-modal')?.addEventListener('click', () => document.getElementById('game-modal')?.classList.add('hidden'));
        document.getElementById('modal-ok-btn')?.addEventListener('click', () => document.getElementById('game-modal')?.classList.add('hidden'));
        renderGames();

        // ====== 2.5 EVOLUCIÓN DE AVATARES ======
        const avatarsData = [
            { era: '2006', name: 'Noob Clásico', icon: '🟡', color: 'from-yellow-400 to-blue-600', desc: 'Cabeza amarilla, torso azul y piernas verdes. El ícono eterno de Roblox en sus inicios.' },
            { era: '2008', name: 'Guest', icon: '👤', color: 'from-slate-600 to-red-700', desc: 'Jugadores sin cuenta que usaban gorra negra y camiseta gris. Eliminados en 2017.' },
            { era: '2014', name: 'Bacon Hair', icon: '🥓', color: 'from-amber-700 to-slate-800', desc: 'El avatar gratuito más famoso y querido, conocido por su peinado castaño "tocino".' },
            { era: '2016–2026', name: 'R15 y Rthro', icon: '🤖', color: 'from-cyan-500 to-purple-700', desc: 'Avatares con 15 articulaciones, animaciones fluidas y capas de ropa 3D realistas.' }
        ];
        const avatarsGrid = document.getElementById('avatars-grid');
        if (avatarsGrid) {
            avatarsGrid.innerHTML = avatarsData.map(a => `
                <div class="glass-card rounded-3xl overflow-hidden border border-white/10 hover:border-cyan-400/40 transition">
                    <div class="h-28 bg-gradient-to-br ${a.color} flex flex-col items-center justify-center">
                        <span class="text-5xl drop-shadow">${a.icon}</span>
                    </div>
                    <div class="p-4">
                        <span class="text-[10px] font-bold uppercase tracking-wider text-cyan-300">${a.era}</span>
                        <h3 class="font-display font-bold text-lg text-white mt-0.5">${a.name}</h3>
                        <p class="text-xs text-slate-300 mt-1">${a.desc}</p>
                    </div>
                </div>
            `).join('');
        }

        // ====== 3. CURIOSIDADES 3D ======
        const factsData = [
            { icon: '🧱', front: '¿Cómo se llamó primero?', back: 'En 2004 nació como DynaBlocks antes de llamarse Roblox en 2005.' },
            { icon: '🎟️', front: '¿Qué eran los Tix?', back: 'Tickets diarios gratis eliminados en 2016 para unificar la economía en Robux.' },
            { icon: '💀', front: 'El sonido "OOF"', back: 'El clásico sonido de muerte se usó por más de 15 años antes de ser reemplazado en 2022.' },
            { icon: '⚠️', front: 'El Gran Apagón', back: 'En octubre de 2021 Roblox estuvo caído casi 3 días seguidos.' },
            { icon: '🏡', front: 'Récord de Roleplay', back: 'Brookhaven RP superó decenas de miles de millones de visitas siendo gratuito y simple.' },
            { icon: '🍕', front: 'Clásico de 2008', back: 'Work at a Pizza Place lleva activo desde 2008 recibiendo actualizaciones.' }
        ];
        const factsGrid = document.getElementById('facts-grid');
        if (factsGrid) {
            factsGrid.innerHTML = factsData.map(f => `
                <div class="flip-card" onclick="this.classList.toggle('flipped')">
                    <div class="flip-inner">
                        <div class="flip-face glass-card border border-white/10 p-5 flex flex-col items-center justify-center text-center">
                            <span class="text-4xl mb-2">${f.icon}</span>
                            <h3 class="font-display font-bold text-base text-white">${f.front}</h3>
                            <span class="text-[10px] text-cyan-300 mt-2 font-semibold">Clic para girar →</span>
                        </div>
                        <div class="flip-face flip-back bg-gradient-to-br from-purple-700/90 to-cyan-700/90 border border-cyan-400/40 p-5 flex items-center justify-center text-center">
                            <p class="text-xs sm:text-sm text-white font-medium">${f.back}</p>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // ====== 4. CALCULADORA DE ROBUX ======
        const rbxInput = document.getElementById('robux-input');
        function updateCalc() {
            const val = Math.max(0, Number(rbxInput?.value || 0));
            const usd = val * 0.0125;
            const cop = Math.round(usd * 4200);
            const devex = val * 0.0035;
            const elUsd = document.getElementById('calc-usd');
            const elCop = document.getElementById('calc-cop');
            const elDev = document.getElementById('calc-devex');
            if (elUsd) elUsd.textContent = `$${usd.toFixed(2)}`;
            if (elCop) elCop.textContent = `$${cop.toLocaleString('es-CO')}`;
            if (elDev) elDev.textContent = `$${devex.toFixed(2)}`;
        }
        rbxInput?.addEventListener('input', updateCalc);
        document.querySelectorAll('.rbx-preset').forEach(b => {
            b.addEventListener('click', () => {
                if (rbxInput) rbxInput.value = b.dataset.rbx;
                updateCalc();
                playSound('click');
            });
        });
        updateCalc();

        // ====== 4.5 MINIJUEGOS (CPS + GENERADOR DE NOMBRES) ======
        let cpsRunning = false, cpsClicks = 0, cpsTimeLeft = 5.0, cpsTimer = null, cpsBest = 0;
        const cpsBtn = document.getElementById('cps-btn');
        const cpsTimeEl = document.getElementById('cps-time');
        const cpsCountEl = document.getElementById('cps-count');
        const cpsBestEl = document.getElementById('cps-best');
        const cpsResultEl = document.getElementById('cps-result');

        function resetCps() {
            clearInterval(cpsTimer);
            cpsRunning = false;
            cpsClicks = 0;
            cpsTimeLeft = 5.0;
            if (cpsTimeEl) cpsTimeEl.textContent = '5.0s';
            if (cpsCountEl) cpsCountEl.textContent = '0';
            if (cpsBtn) {
                cpsBtn.disabled = false;
                cpsBtn.textContent = '¡HAZ CLIC PARA EMPEZAR!';
            }
            if (cpsResultEl) cpsResultEl.textContent = 'Listo para jugar';
        }

        cpsBtn?.addEventListener('click', () => {
            if (!cpsRunning) {
                cpsRunning = true;
                cpsClicks = 0;
                cpsTimeLeft = 5.0;
                cpsBtn.textContent = '¡CLIQUEA RÁPIDO!';
                cpsTimer = setInterval(() => {
                    cpsTimeLeft = Math.max(0, cpsTimeLeft - 0.1);
                    if (cpsTimeEl) cpsTimeEl.textContent = `${cpsTimeLeft.toFixed(1)}s`;
                    if (cpsTimeLeft <= 0) {
                        clearInterval(cpsTimer);
                        cpsRunning = false;
                        const score = cpsClicks / 5;
                        if (score > cpsBest) {
                            cpsBest = score;
                            if (cpsBestEl) cpsBestEl.textContent = cpsBest.toFixed(1);
                        }
                        cpsBtn.textContent = `¡${score.toFixed(1)} CPS! (Clic para reintentar)`;
                        if (cpsResultEl) cpsResultEl.textContent = `Lograste ${cpsClicks} clics en 5s (${score.toFixed(1)} CPS)`;
                        playSound('win');
                    }
                }, 100);
            }
            if (cpsRunning) {
                cpsClicks++;
                if (cpsCountEl) cpsCountEl.textContent = String(cpsClicks);
                playSound('click');
            }
        });
        document.getElementById('cps-reset')?.addEventListener('click', resetCps);

        const namePools = {
            pvp: ['Shadow', 'Vortex', 'Blox', 'Nova', 'Apex', 'Zero', 'Hyper', 'Sniper', 'Blade', 'Storm'],
            aesthetic: ['Luna', 'Misty', 'Cloud', 'Velvet', 'Soft', 'Petal', 'Starry', 'Aura', 'Dream', 'Peach'],
            clasico: ['Noob', 'Builder', 'Epic', 'Cool', 'Block', 'Mega', 'Guest', 'Super', 'Dino', 'Pizza'],
            oscuro: ['Phantom', 'Grim', 'Void', 'Obsidian', 'Night', 'Crypt', 'Reaper', 'Shade', 'Abyss', 'Hex']
        };
        const nameSuffixes = ['_YT', '_Pro', '99', 'X', '_PvP', '2026', 'HD', 'RBX', '_GG', '404'];
        let currentNameStyle = 'pvp';

        function generateName() {
            const pool = namePools[currentNameStyle] || namePools.pvp;
            const a = pool[Math.floor(Math.random() * pool.length)];
            const b = pool[Math.floor(Math.random() * pool.length)];
            const s = nameSuffixes[Math.floor(Math.random() * nameSuffixes.length)];
            const el = document.getElementById('generated-name');
            if (el) el.textContent = `${a}${b}${s}`;
            const fb = document.getElementById('copy-feedback');
            if (fb) fb.textContent = '';
            playSound('click');
        }

        document.querySelectorAll('.name-style').forEach(btn => {
            btn.addEventListener('click', () => {
                currentNameStyle = btn.dataset.style;
                document.querySelectorAll('.name-style').forEach(b => {
                    b.classList.remove('btn-purple');
                    b.classList.add('btn-ghost');
                });
                btn.classList.remove('btn-ghost');
                btn.classList.add('btn-purple');
                generateName();
            });
        });
        document.getElementById('gen-name-btn')?.addEventListener('click', generateName);
        document.getElementById('copy-name-btn')?.addEventListener('click', () => {
            const text = document.getElementById('generated-name')?.textContent || '';
            const temp = document.createElement('textarea');
            temp.value = text;
            document.body.appendChild(temp);
            temp.select();
            try { document.execCommand('copy'); } catch (e) {}
            document.body.removeChild(temp);
            const fb = document.getElementById('copy-feedback');
            if (fb) fb.textContent = '¡Copiado al portapapeles!';
            playSound('win');
        });

        // Test de Reflejos (ms)
        let reactState = 'idle', reactTimeout = null, reactStart = 0, reactBest = null;
        const reactBox = document.getElementById('react-box');
        const reactTitle = document.getElementById('react-title');
        const reactSub = document.getElementById('react-sub');
        const reactLast = document.getElementById('react-last');
        const reactBestEl = document.getElementById('react-best');

        reactBox?.addEventListener('click', () => {
            if (reactState === 'idle' || reactState === 'result') {
                reactState = 'waiting';
                reactBox.className = 'flex-1 min-h-[160px] w-full rounded-2xl bg-rose-700 border-2 border-rose-400 flex flex-col items-center justify-center text-center p-4 transition select-none';
                reactTitle.textContent = 'Espera el verde...';
                reactSub.textContent = 'No hagas clic todavía';
                const delay = 1500 + Math.random() * 2500;
                reactTimeout = setTimeout(() => {
                    reactState = 'ready';
                    reactStart = performance.now();
                    reactBox.className = 'flex-1 min-h-[160px] w-full rounded-2xl bg-emerald-600 border-2 border-emerald-300 flex flex-col items-center justify-center text-center p-4 transition select-none';
                    reactTitle.textContent = '¡AHORA!';
                    reactSub.textContent = '¡Haz clic rápido!';
                }, delay);
            } else if (reactState === 'waiting') {
                clearTimeout(reactTimeout);
                reactState = 'result';
                reactBox.className = 'flex-1 min-h-[160px] w-full rounded-2xl bg-amber-700 border-2 border-amber-400 flex flex-col items-center justify-center text-center p-4 transition select-none';
                reactTitle.textContent = '¡Muy pronto!';
                reactSub.textContent = 'Clic para intentar de nuevo';
                playSound('click');
            } else if (reactState === 'ready') {
                const ms = Math.round(performance.now() - reactStart);
                reactState = 'result';
                reactBox.className = 'flex-1 min-h-[160px] w-full rounded-2xl bg-slate-800 border-2 border-cyan-400 flex flex-col items-center justify-center text-center p-4 transition select-none';
                reactTitle.textContent = `${ms} ms`;
                reactSub.textContent = 'Clic para volver a intentar';
                if (reactLast) reactLast.textContent = `${ms} ms`;
                if (reactBest === null || ms < reactBest) {
                    reactBest = ms;
                    if (reactBestEl) reactBestEl.textContent = `${ms} ms`;
                }
                playSound('win');
            }
        });

        // ====== 5. TRIVIA ALEATORIA (15 PREGUNTAS, 7 POR PARTIDA) ======
        const triviaBank = [
            { q: "¿Cuál fue el primer nombre de Roblox en 2004?", opts: ["DynaBlocks", "BlockWorld", "RoBuilder", "MegaBlocks"], a: 0 },
            { q: "¿En qué año se lanzó oficialmente Roblox?", opts: ["2004", "2006", "2008", "2010"], a: 1 },
            { q: "¿En qué año se eliminaron los Tix?", opts: ["2014", "2015", "2016", "2018"], a: 2 },
            { q: "¿Quién creó Murder Mystery 2?", opts: ["LSPLASH", "Nikilis", "Stickmasterluke", "Wolfpaq"], a: 1 },
            { q: "¿Qué debes hacer en DOORS si las luces parpadean?", opts: ["Correr al techo", "Mirar al suelo", "Esconderte en un armario", "Apagar el audio"], a: 2 },
            { q: "¿En qué año ocurrió el Gran Apagón de casi 3 días?", opts: ["2019", "2020", "2021", "2022"], a: 2 },
            { q: "¿Cuál de estos juegos es un clásico de 2008?", opts: ["Natural Disaster Survival", "DOORS", "Roblox Rivals", "Brookhaven RP"], a: 0 },
            { q: "¿Qué caracteriza a Tower of Hell?", opts: ["Tiene checkpoints", "No tiene checkpoints", "Es por turnos", "Es de coches"], a: 1 },
            { q: "¿Qué juego es famoso por sus frutas y mares?", opts: ["Piggy", "Adopt Me!", "Blox Fruits", "Brookhaven RP"], a: 2 },
            { q: "¿Qué tipo de juego es Roblox Rivals?", opts: ["Roleplay", "Shooter PvP", "Granja", "Simulador de pizza"], a: 1 },
            { q: "¿Quién creó Natural Disaster Survival?", opts: ["Stickmasterluke", "Dued1", "MiniToon", "Wolfpaq"], a: 0 },
            { q: "¿Quién creó Work at a Pizza Place?", opts: ["Nikilis", "Dued1", "LSPLASH", "Alexnewtron"], a: 1 },
            { q: "¿Qué color de torso tenía el Noob clásico?", opts: ["Rojo", "Verde", "Azul", "Morado"], a: 2 },
            { q: "¿En qué año fueron eliminados los Guests?", opts: ["2015", "2017", "2019", "2021"], a: 1 },
            { q: "¿Qué significan las siglas DevEx?", opts: ["Developer Experience", "Developer Exchange", "Device Export", "Dev Extra"], a: 1 }
        ];
        let triviaSet = [], triviaIdx = 0, triviaScore = 0, answered = false;
        const nextBtn = document.getElementById('trivia-next');
        const restartBtn = document.getElementById('trivia-restart');

        function startTrivia() {
            triviaSet = [...triviaBank].sort(() => Math.random() - 0.5).slice(0, 7);
            triviaIdx = 0;
            triviaScore = 0;
            document.getElementById('trivia-game')?.classList.remove('hidden');
            document.getElementById('trivia-end')?.classList.add('hidden');
            showTriviaQuestion();
        }

        function showTriviaQuestion() {
            if (triviaIdx >= triviaSet.length) {
                document.getElementById('trivia-game')?.classList.add('hidden');
                document.getElementById('trivia-end')?.classList.remove('hidden');
                document.getElementById('trivia-final-text').textContent = `Obtuviste ${triviaScore} de ${triviaSet.length} respuestas correctas.`;
                playSound('win');
                return;
            }
            answered = false;
            nextBtn?.classList.add('hidden');
            const item = triviaSet[triviaIdx];
            document.getElementById('trivia-progress').textContent = `${triviaIdx + 1} / ${triviaSet.length}`;
            document.getElementById('trivia-question').textContent = item.q;
            document.getElementById('trivia-score').textContent = `Puntos: ${triviaScore}`;
            const box = document.getElementById('trivia-options');
            box.innerHTML = item.opts.map((opt, i) => `
                <button data-idx="${i}" class="trivia-opt btn-ghost p-3.5 rounded-2xl text-sm font-semibold text-left transition">${opt}</button>
            `).join('');
            box.querySelectorAll('.trivia-opt').forEach(btn => {
                btn.addEventListener('click', () => {
                    if (answered) return;
                    answered = true;
                    const chosen = Number(btn.dataset.idx);
                    if (chosen === item.a) {
                        triviaScore++;
                        btn.classList.add('!bg-emerald-600', '!border-emerald-400', '!text-white');
                        playSound('win');
                    } else {
                        btn.classList.add('!bg-rose-600', '!border-rose-400', '!text-white');
                        box.querySelector(`[data-idx="${item.a}"]`)?.classList.add('!bg-emerald-600', '!border-emerald-400', '!text-white');
                        playSound('click');
                    }
                    document.getElementById('trivia-score').textContent = `Puntos: ${triviaScore}`;
                    nextBtn?.classList.remove('hidden');
                });
            });
        }
        nextBtn?.addEventListener('click', () => { triviaIdx++; showTriviaQuestion(); });
        restartBtn?.addEventListener('click', startTrivia);
        startTrivia();

        // ====== 5.5 GLOSARIO GAMER ======
        const glossaryData = [
            { term: 'Obby', def: 'Abreviatura de Obstacle Course: mapa de saltos y parkour.' },
            { term: 'Noob', def: 'Jugador principiante o el clásico avatar amarillo, azul y verde.' },
            { term: 'AFK', def: 'Away From Keyboard: cuando un jugador está quieto sin moverse.' },
            { term: 'Godly', def: 'Rareza muy alta de cuchillos y armas en Murder Mystery 2.' },
            { term: 'Grinding', def: 'Farmear niveles, monedas o ítems durante bastante tiempo.' },
            { term: 'Trust Trade', def: 'Intercambio engañoso basado en confiar; úsalo como señal de estafa.' },
            { term: 'DevEx', def: 'Programa oficial para cambiar Robux ganados por dinero real.' },
            { term: 'Tix', def: 'Antigua moneda gratuita diaria de Roblox eliminada en 2016.' },
            { term: 'Lag / Ping', def: 'Retraso entre tu acción y la respuesta del servidor.' },
            { term: 'Server Hop', def: 'Cambiar de servidor para buscar otro mapa, evento o amigos.' },
            { term: 'UGC', def: 'User Generated Content: ropa y accesorios creados por la comunidad.' },
            { term: 'Gamepass', def: 'Pase permanente que desbloquea mejoras o roles en un juego.' }
        ];
        const glossaryGrid = document.getElementById('glossary-grid');
        const glossarySearch = document.getElementById('glossary-search');
        function renderGlossary() {
            if (!glossaryGrid) return;
            const q = (glossarySearch?.value || '').trim().toLowerCase();
            const list = glossaryData.filter(item => !q || item.term.toLowerCase().includes(q) || item.def.toLowerCase().includes(q));
            glossaryGrid.innerHTML = list.map(item => `
                <div class="glass-card rounded-2xl p-4 border border-white/10 hover:border-cyan-400/40 transition">
                    <h3 class="font-display font-bold text-base text-cyan-300">${item.term}</h3>
                    <p class="text-xs text-slate-300 mt-1">${item.def}</p>
                </div>
            `).join('');
        }
        glossarySearch?.addEventListener('input', renderGlossary);
        renderGlossary();

        // Barra de progreso de lectura + botón volver arriba
        const scrollBar = document.getElementById('scroll-progress');
        const backTop = document.getElementById('back-to-top');
        window.addEventListener('scroll', () => {
            const doc = document.documentElement;
            const total = doc.scrollHeight - doc.clientHeight;
            const pct = total > 0 ? (doc.scrollTop / total) * 100 : 0;
            if (scrollBar) scrollBar.style.width = `${pct}%`;
            if (backTop) {
                if (doc.scrollTop > 400) {
                    backTop.classList.remove('hidden');
                    backTop.classList.add('flex');
                } else {
                    backTop.classList.add('hidden');
                    backTop.classList.remove('flex');
                }
            }
        });

        // Botón para copiar el ejemplo de Luau
        document.getElementById('copy-lua-btn')?.addEventListener('click', () => {
            const code = document.getElementById('lua-code-sample')?.textContent || '';
            const temp = document.createElement('textarea');
            temp.value = code;
            document.body.appendChild(temp);
            temp.select();
            try { document.execCommand('copy'); } catch (e) {}
            document.body.removeChild(temp);
            const fb = document.getElementById('lua-copy-feedback');
            if (fb) fb.textContent = '¡Código Luau copiado al portapapeles!';
            playSound('win');
        });

        // ====== 6. CREADORES LEGENDARIOS ======
        const creatorsData = [
            { name: 'Stickmasterluke', game: 'Natural Disaster Survival', icon: '🌪️', desc: 'Creador de uno de los juegos de supervivencia más antiguos y queridos de Roblox.' },
            { name: 'Nikilis', game: 'Murder Mystery 2', icon: '🗡️', desc: 'Leyenda del género de deducción e intercambio de ítems desde 2014.' },
            { name: 'Wolfpaq', game: 'Brookhaven RP', icon: '🏡', desc: 'Mente detrás del rey absoluto del roleplay en la plataforma.' },
            { name: 'LSPLASH', game: 'DOORS', icon: '🚪', desc: 'Revolucionó el terror en Roblox con diseño sonoro y generación procedural.' },
            { name: 'MiniToon', game: 'Piggy', icon: '🐷', desc: 'Transformó una idea de escape en una saga con historia y millones de fans.' },
            { name: 'Dued1', game: 'Work at a Pizza Place', icon: '🍕', desc: 'Pionero que mantiene viva su pizzería clásica desde el año 2008.' }
        ];
        const creatorsGrid = document.getElementById('creators-grid');
        if (creatorsGrid) {
            creatorsGrid.innerHTML = creatorsData.map(c => `
                <div class="glass-card rounded-3xl p-5 border border-white/10 hover:border-purple-400/50 transition flex items-start gap-4">
                    <span class="w-12 h-12 rounded-2xl bg-gradient-to-br from-purple-600/40 to-cyan-500/40 border border-white/15 flex items-center justify-center text-2xl shrink-0">${c.icon}</span>
                    <div>
                        <h3 class="font-display font-bold text-lg text-white">${c.name}</h3>
                        <span class="text-[11px] font-semibold text-cyan-300">${c.game}</span>
                        <p class="text-xs text-slate-300 mt-1">${c.desc}</p>
                    </div>
                </div>
            `).join('');
        }
    </script>
</body>
</html>
