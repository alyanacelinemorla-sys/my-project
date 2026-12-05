<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Haira — Interactive Blooming Flower</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Elegant serif and script fonts for Haira -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700&family=Cormorant+Garamond:ital,wght@0,500;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
    
    <style>
        /* Custom CSS Variables for Dynamic Color Themes */
        :root {
            --bg-top: #090612;
            --bg-bottom: #190d26;
            --petal-outer-1: #9d174d;
            --petal-outer-2: #f43f5e;
            --petal-mid-1: #e11d48;
            --petal-mid-2: #fda4af;
            --petal-inner-1: #fb7185;
            --petal-inner-2: #ffe4e6;
            --core-glow: #fde047;
            --core-center: #fef08a;
            --petal-shadow: rgba(244, 63, 94, 0.45);
            --stem-color-1: #064e3b;
            --stem-color-2: #10b981;
            --sway-duration: 5s;
            --sway-angle: 3.5deg;
            --bloom-scale: 1;
        }

        /* Theme: Moonlight Lavender */
        [data-theme="lavender"] {
            --bg-top: #070919;
            --bg-bottom: #151436;
            --petal-outer-1: #4c1d95;
            --petal-outer-2: #8b5cf6;
            --petal-mid-1: #6d28d9;
            --petal-mid-2: #c4b5fd;
            --petal-inner-1: #a78bfa;
            --petal-inner-2: #ede9fe;
            --core-glow: #38bdf8;
            --core-center: #e0f2fe;
            --petal-shadow: rgba(139, 92, 246, 0.5);
            --stem-color-1: #0f3d3e;
            --stem-color-2: #2dd4bf;
        }

        /* Theme: Golden Sunburst */
        [data-theme="sunburst"] {
            --bg-top: #120905;
            --bg-bottom: #261409;
            --petal-outer-1: #9a3412;
            --petal-outer-2: #f97316;
            --petal-mid-1: #ea580c;
            --petal-mid-2: #fed7aa;
            --petal-inner-1: #fb923c;
            --petal-inner-2: #fff7ed;
            --core-glow: #fef08a;
            --core-center: #ffffff;
            --petal-shadow: rgba(249, 115, 22, 0.5);
            --stem-color-1: #14532d;
            --stem-color-2: #4ade80;
        }

        /* Theme: Emerald Aurora */
        [data-theme="aurora"] {
            --bg-top: #041014;
            --bg-bottom: #0b252c;
            --petal-outer-1: #0f766e;
            --petal-outer-2: #14b8a6;
            --petal-mid-1: #0d9488;
            --petal-mid-2: #99f6e4;
            --petal-inner-1: #2dd4bf;
            --petal-inner-2: #f0fdfa;
            --core-glow: #f472b6;
            --core-center: #fce7f3;
            --petal-shadow: rgba(20, 184, 166, 0.45);
            --stem-color-1: #064e3b;
            --stem-color-2: #34d399;
        }

        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            margin: 0;
            padding: 0;
            min-height: 100vh;
            background: radial-gradient(circle at 50% 35%, var(--bg-bottom) 0%, var(--bg-top) 85%);
            color: #f8fafc;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow: hidden;
            transition: background 1.2s ease;
        }

        /* Ambient Starry/Twilight Dust */
        .ambient-glow {
            position: fixed;
            top: 38%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 340px;
            height: 340px;
            background: radial-gradient(circle, var(--petal-shadow) 0%, transparent 70%);
            filter: blur(45px);
            pointer-events: none;
            z-index: 1;
            transition: background 1s ease;
            animation: pulseAura 4s ease-in-out infinite alternate;
        }

        @keyframes pulseAura {
            0% { transform: translate(-50%, -50%) scale(0.92); opacity: 0.7; }
            100% { transform: translate(-50%, -50%) scale(1.12); opacity: 1; }
        }

        /* Flower Stage & Swaying Mechanics */
        .flower-stage {
            position: relative;
            width: 100%;
            height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 10;
            padding-bottom: 6rem;
        }

        .plant-assembly {
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            transform-origin: bottom center;
            animation: gentleSway var(--sway-duration) ease-in-out infinite;
            cursor: pointer;
        }

        @keyframes gentleSway {
            0%, 100% { transform: rotate(calc(var(--sway-angle) * -1)); }
            50% { transform: rotate(var(--sway-angle)); }
        }

        /* Layered Flower Head */
        .bloom-container {
            position: relative;
            width: 260px;
            height: 260px;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 20;
            transition: transform 0.85s cubic-bezier(0.34, 1.56, 0.64, 1);
            transform: scale(var(--bloom-scale));
        }

        @media (min-width: 640px) {
            .bloom-container {
                width: 320px;
                height: 320px;
            }
        }

        .bloom-container.is-closed {
            transform: scale(0.42);
        }

        .petal-layer {
            position: absolute;
            inset: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 1s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .bloom-container.is-closed .layer-outer {
            transform: rotate(-25deg) scale(0.75);
        }
        .bloom-container.is-closed .layer-mid {
            transform: rotate(20deg) scale(0.8);
        }

        /* Individual CSS Petals */
        .petal {
            position: absolute;
            bottom: 50%;
            left: 50%;
            transform-origin: bottom center;
            border-radius: 50% 50% 42% 42% / 75% 75% 25% 25%;
            transition: background 0.9s ease, box-shadow 0.9s ease, transform 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        /* Outer Layer (8 Petals) */
        .layer-outer .petal {
            width: 78px;
            height: 128px;
            margin-left: -39px;
            background: linear-gradient(to top, var(--petal-outer-1) 0%, var(--petal-outer-2) 85%, #ffffff 130%);
            box-shadow: 0 -4px 20px var(--petal-shadow), inset 0 2px 10px rgba(255, 255, 255, 0.35);
            transform: rotate(var(--rot)) translateY(-8px);
        }

        /* Middle Layer (8 Petals offset) */
        .layer-mid .petal {
            width: 66px;
            height: 106px;
            margin-left: -33px;
            background: linear-gradient(to top, var(--petal-mid-1) 0%, var(--petal-mid-2) 92%);
            box-shadow: 0 -2px 16px rgba(0, 0, 0, 0.35), inset 0 2px 12px rgba(255, 255, 255, 0.5);
            transform: rotate(var(--rot)) translateY(-4px);
        }

        /* Inner Layer (6 Petals) */
        .layer-inner .petal {
            width: 52px;
            height: 82px;
            margin-left: -26px;
            background: linear-gradient(to top, var(--petal-inner-1) 0%, var(--petal-inner-2) 95%);
            box-shadow: 0 0 14px rgba(0, 0, 0, 0.3), inset 0 2px 8px rgba(255, 255, 255, 0.7);
            transform: rotate(var(--rot)) translateY(0px);
        }

        @media (min-width: 640px) {
            .layer-outer .petal { width: 92px; height: 152px; margin-left: -46px; }
            .layer-mid .petal { width: 78px; height: 126px; margin-left: -39px; }
            .layer-inner .petal { width: 62px; height: 96px; margin-left: -31px; }
        }

        /* Flower Center / Medallion displaying "Haira" */
        .flower-core {
            position: relative;
            z-index: 30;
            width: 96px;
            height: 96px;
            border-radius: 50%;
            background: radial-gradient(circle at 35% 35%, var(--core-center) 0%, var(--core-glow) 55%, var(--petal-outer-1) 100%);
            box-shadow: 
                0 0 25px var(--core-glow),
                0 0 50px var(--petal-shadow),
                inset 0 0 15px rgba(255, 255, 255, 0.85);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border: 2px solid rgba(255, 255, 255, 0.65);
            transition: all 0.8s ease;
        }

        @media (min-width: 640px) {
            .flower-core {
                width: 112px;
                height: 112px;
            }
        }

        /* Stamen Ring Dots around the Core */
        .stamen-ring {
            position: absolute;
            inset: -10px;
            border-radius: 50%;
            border: 2px dotted rgba(255, 255, 255, 0.75);
            animation: spinSlow 24s linear infinite;
            pointer-events: none;
        }

        @keyframes spinSlow {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .core-name {
            font-family: 'Cinzel Decorative', serif;
            font-size: 1.25rem;
            font-weight: 700;
            letter-spacing: 0.04em;
            color: #1e1b2e;
            text-shadow: 0 1px 0 rgba(255, 255, 255, 0.8);
            line-height: 1;
        }

        @media (min-width: 640px) {
            .core-name {
                font-size: 1.45rem;
            }
        }

        /* Stem and Botanical Leaves */
        .stem-assembly {
            position: relative;
            width: 12px;
            height: 185px;
            margin-top: -28px;
            z-index: 5;
            background: linear-gradient(90deg, var(--stem-color-1), var(--stem-color-2), var(--stem-color-1));
            border-radius: 0 0 12px 12px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
            transition: background 1s ease;
        }

        @media (min-width: 640px) {
            .stem-assembly {
                height: 215px;
            }
        }

        .leaf {
            position: absolute;
            width: 78px;
            height: 36px;
            background: linear-gradient(135deg, var(--stem-color-2) 0%, var(--stem-color-1) 90%);
            box-shadow: inset 0 2px 8px rgba(255, 255, 255, 0.25), 0 6px 14px rgba(0, 0, 0, 0.4);
            transition: background 1s ease;
        }

        /* Leaf Vein */
        .leaf::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 10%;
            right: 10%;
            height: 1.5px;
            background: rgba(255, 255, 255, 0.28);
            border-radius: 2px;
        }

        .leaf-left {
            top: 52px;
            right: 10px;
            border-radius: 75% 0 75% 0;
            transform-origin: right center;
            animation: leafBreezeLeft var(--sway-duration) ease-in-out infinite;
        }

        .leaf-right {
            top: 96px;
            left: 10px;
            border-radius: 0 75% 0 75%;
            transform-origin: left center;
            animation: leafBreezeRight var(--sway-duration) ease-in-out infinite;
        }

        @keyframes leafBreezeLeft {
            0%, 100% { transform: rotate(-16deg); }
            50% { transform: rotate(-26deg); }
        }

        @keyframes leafBreezeRight {
            0%, 100% { transform: rotate(16deg); }
            50% { transform: rotate(26deg); }
        }

        /* Artistic Ribbon Banner Beneath the Bloom */
        .ribbon-banner {
            position: relative;
            z-index: 25;
            margin-top: -12px;
            padding: 0.65rem 2.4rem;
            background: linear-gradient(90deg, rgba(15, 23, 42, 0.2), rgba(255, 255, 255, 0.12), rgba(15, 23, 42, 0.2));
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border-top: 1px solid rgba(255, 255, 255, 0.25);
            border-bottom: 1px solid rgba(255, 255, 255, 0.25);
            border-radius: 9999px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4), 0 0 20px var(--petal-shadow);
            text-align: center;
            transition: box-shadow 1s ease;
        }

        .ribbon-title {
            font-family: 'Cormorant Garamond', serif;
            font-size: 2.1rem;
            font-weight: 700;
            font-style: italic;
            letter-spacing: 0.12em;
            background: linear-gradient(to right, #ffffff, var(--petal-inner-2), var(--core-glow), #ffffff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            line-height: 1.1;
            filter: drop-shadow(0 2px 8px rgba(0, 0, 0, 0.6));
        }

        .ribbon-subtitle {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 0.28em;
            color: rgba(255, 255, 255, 0.72);
            margin-top: 2px;
        }

        /* Canvas for Fireflies & Scattered Petals */
        #particle-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 15;
        }

        /* Glassmorphic Control Dock */
        .control-dock {
            background: rgba(15, 15, 28, 0.68);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.14);
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.55);
        }

        /* Keepsake Friendship Message Card */
        .friendship-card {
            background: linear-gradient(145deg, rgba(255, 255, 255, 0.10), rgba(15, 23, 42, 0.55));
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.18);
            box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45), 0 0 24px var(--petal-shadow);
            transition: all 0.5s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .friendship-card.is-minimized {
            max-height: 52px;
            overflow: hidden;
        }

        .friendship-quote {
            font-family: 'Cormorant Garamond', serif;
        }
    </style>
</head>
<body data-theme="rose">

    <!-- Ambient Radial Aura -->
    <div class="ambient-glow"></div>

    <!-- Interactive Firefly & Petal Scatter Canvas -->
    <canvas id="particle-canvas"></canvas>

    <!-- Top Minimal Header / Instruction Badge -->
    <header class="fixed top-4 inset-x-0 z-30 flex justify-center px-4 pointer-events-none">
        <div class="px-4 py-1.5 rounded-full bg-white/5 border border-white/10 backdrop-blur-md text-xs sm:text-sm text-white/80 tracking-wide shadow-lg flex items-center gap-2">
            <span class="inline-block w-2 h-2 rounded-full bg-amber-300 animate-ping"></span>
            <span>Tap the flower or anywhere in the night sky to scatter glowing petals</span>
        </div>
    </header>

    <!-- Main Botanical Stage -->
    <main class="flower-stage overflow-y-auto pt-14 pb-28 px-4" id="interactive-stage">
        <div class="plant-assembly" id="plant-assembly" title="Click to toggle bloom or scatter petals">
            
            <!-- Multi-Layered Flower Bloom -->
            <div class="bloom-container" id="bloom-container">
                <!-- Outer Layer (8 Petals) -->
                <div class="petal-layer layer-outer" id="layer-outer"></div>
                <!-- Middle Layer (8 Petals) -->
                <div class="petal-layer layer-mid" id="layer-mid"></div>
                <!-- Inner Layer (6 Petals) -->
                <div class="petal-layer layer-inner" id="layer-inner"></div>

                <!-- Glowing Center Medallion with "Haira" -->
                <div class="flower-core" id="flower-core">
                    <div class="stamen-ring"></div>
                    <span class="core-name">Haira</span>
                </div>
            </div>

            <!-- Stem & Leaves -->
            <div class="stem-assembly">
                <div class="leaf leaf-left"></div>
                <div class="leaf leaf-right"></div>
            </div>

            <!-- Artistic Ribbon Banner Beneath the Bloom -->
            <div class="ribbon-banner">
                <div class="ribbon-title">Haira</div>
                <div class="ribbon-subtitle">Years of True Friendship</div>
            </div>
        <!-- Heartfelt English Friendship Dedication Card -->
        <section id="friendship-card" class="friendship-card mt-5 max-w-md w-full rounded-2xl p-4 sm:p-5 text-center relative z-25" aria-label="Friendship Dedication for Haira">
            <div class="flex items-center justify-between gap-2 mb-2">
                <span class="inline-flex items-center gap-1.5 text-[11px] uppercase tracking-[0.2em] text-amber-200/90 font-medium">
                    <svg class="w-3.5 h-3.5 text-amber-300" fill="currentColor" viewBox="0 0 20 20">
                        <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"></path>
                    </svg>
                    For All Our Years of Friendship
                </span>
                <button id="btn-toggle-note" type="button" class="text-xs px-2.5 py-1 rounded-full bg-white/10 hover:bg-white/20 text-white/80 transition cursor-pointer">
                    Hide Note
                </button>
            </div>

            <div id="friendship-card-body" class="space-y-2.5 transition-opacity duration-300">
                <p class="friendship-quote text-lg sm:text-xl italic font-semibold text-white/95 leading-snug">
                    "Thank you for years of laughter, and always having my back. Just like this flower that continues to bloom, our friendship only grows stronger and more meaningful with every passing year."
                </p>
                <p class="text-xs sm:text-sm text-white/80 leading-relaxed font-normal">
                    I'm so grateful to have a true friend like you, Haira.
                </p>
                <p class="text-xs italic text-amber-200/80 pt-1">
                    — Always grateful for you
                </p>
            </div>
        </section>
    </main>

    <!-- Interactive Control Panel -->
    <footer class="fixed bottom-4 inset-x-0 z-30 flex justify-center px-3 sm:px-6">
        <div class="control-dock rounded-2xl p-3 sm:px-5 sm:py-3.5 max-w-2xl w-full flex flex-col sm:flex-row items-center justify-between gap-3">
            
            <!-- Action Buttons: Bloom Toggle & Scatter Burst -->
            <div class="flex items-center gap-2 w-full sm:w-auto justify-center">
                <button id="btn-bloom" type="button" class="flex-1 sm:flex-initial px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/20 active:scale-95 text-xs sm:text-sm font-medium text-white border border-white/15 transition flex items-center justify-center gap-1.5 cursor-pointer">
                    <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path>
                    </svg>
                    <span id="bloom-label">Fold Bloom</span>
                </button>

                <button id="btn-scatter" type="button" class="flex-1 sm:flex-initial px-3.5 py-2 rounded-xl bg-gradient-to-r from-rose-500/80 to-amber-500/80 hover:from-rose-500 hover:to-amber-500 active:scale-95 text-xs sm:text-sm font-semibold text-white shadow-md transition flex items-center justify-center gap-1.5 cursor-pointer">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"></path>
                    </svg>
                    <span>Scatter Petals</span>
                </button>
            </div>

            <!-- Theme Selector Swatches -->
            <div class="flex items-center gap-2.5" aria-label="Color Themes">
                <span class="text-xs text-white/60 hidden md:inline">Theme:</span>
                <button type="button" data-theme-btn="rose" title="Sunset Rose" class="theme-swatch w-7 h-7 rounded-full bg-gradient-to-tr from-rose-700 to-pink-300 ring-2 ring-white scale-110 transition cursor-pointer"></button>
                <button type="button" data-theme-btn="lavender" title="Moonlight Lavender" class="theme-swatch w-7 h-7 rounded-full bg-gradient-to-tr from-violet-800 to-indigo-300 opacity-75 hover:opacity-100 transition cursor-pointer"></button>
                <button type="button" data-theme-btn="sunburst" title="Golden Sunburst" class="theme-swatch w-7 h-7 rounded-full bg-gradient-to-tr from-orange-700 to-amber-200 opacity-75 hover:opacity-100 transition cursor-pointer"></button>
                <button type="button" data-theme-btn="aurora" title="Emerald Aurora" class="theme-swatch w-7 h-7 rounded-full bg-gradient-to-tr from-teal-800 to-emerald-200 opacity-75 hover:opacity-100 transition cursor-pointer"></button>
            </div>

            <!-- Breeze Speed Slider -->
            <div class="flex items-center gap-2 w-full sm:w-auto justify-center">
                <svg class="w-4 h-4 text-white/70 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5a2 2 0 112 2H3m15 4a2 2 0 112 2H3m11 4a2 2 0 102 2H3"></path>
                </svg>
                <label for="breeze-slider" class="text-xs text-white/70">Breeze</label>
                <input id="breeze-slider" type="range" min="0" max="100" value="45" class="w-24 sm:w-20 accent-amber-300 cursor-pointer">
            </div>

        </div>
    </footer>

    <script>
        (function () {
            'use strict';

            // 1. Dynamically Generate Layered CSS Petals
            function buildFlowerPetals() {
                const layers = [
                    { id: 'layer-outer', count: 8, offsetAngle: 0 },
                    { id: 'layer-mid', count: 8, offsetAngle: 22.5 },
                    { id: 'layer-inner', count: 6, offsetAngle: 15 }
                ];

                layers.forEach(layer => {
                    const container = document.getElementById(layer.id);
                    if (!container) return;
                    container.innerHTML = '';

                    const step = 360 / layer.count;
                    for (let i = 0; i < layer.count; i++) {
                        const petal = document.createElement('div');
                        petal.className = 'petal';
                        const angle = i * step + layer.offsetAngle;
                        petal.style.setProperty('--rot', `${angle}deg`);
                        container.appendChild(petal);
                    }
                });
            }

            buildFlowerPetals();

            // 2. Theme Management & Palette Colors for Canvas Particles
            const themePalettes = {
                rose: ['#f43f5e', '#fda4af', '#fde047', '#fb7185'],
                lavender: ['#8b5cf6', '#c4b5fd', '#38bdf8', '#a78bfa'],
                sunburst: ['#f97316', '#fed7aa', '#fef08a', '#fb923c'],
                aurora: ['#14b8a6', '#99f6e4', '#f472b6', '#2dd4bf']
            };

            let currentTheme = 'rose';
            const themeButtons = document.querySelectorAll('.theme-swatch');

            themeButtons.forEach(btn => {
                btn.addEventListener('click', (e) => {
                    e.stopPropagation();
                    const selected = btn.getAttribute('data-theme-btn');
                    if (!selected || !themePalettes[selected]) return;

                    currentTheme = selected;
                    document.body.setAttribute('data-theme', selected);

                    // Update active swatch indicator
                    themeButtons.forEach(b => {
                        b.classList.remove('ring-2', 'ring-white', 'scale-110');
                        b.classList.add('opacity-75');
                    });
                    btn.classList.add('ring-2', 'ring-white', 'scale-110');
                    btn.classList.remove('opacity-75');

                    // Burst celebratory sparkles from the flower center
                    const coreRect = document.getElementById('flower-core').getBoundingClientRect();
                    spawnPetalBurst(coreRect.left + coreRect.width / 2, coreRect.top + coreRect.height / 2, 18);
                });
            });

            // 3. Bloom / Fold Toggle Interaction
            const bloomContainer = document.getElementById('bloom-container');
            const btnBloom = document.getElementById('btn-bloom');
            const bloomLabel = document.getElementById('bloom-label');
            let isBloomed = true;

            function toggleBloom() {
                isBloomed = !isBloomed;
                if (isBloomed) {
                    bloomContainer.classList.remove('is-closed');
                    bloomLabel.textContent = 'Fold Bloom';
                    const rect = document.getElementById('flower-core').getBoundingClientRect();
                    spawnPetalBurst(rect.left + rect.width / 2, rect.top + rect.height / 2, 22);
                } else {
                    bloomContainer.classList.add('is-closed');
                    bloomLabel.textContent = 'Open Bloom';
                }
            }

            btnBloom.addEventListener('click', (e) => {
                e.stopPropagation();
                toggleBloom();
            });

            // Clicking directly on the flower toggles bloom & scatters petals
            document.getElementById('plant-assembly').addEventListener('click', (e) => {
                e.stopPropagation();
                toggleBloom();
                spawnPetalBurst(e.clientX, e.clientY, 16);
            });

            // 4. Breeze Slider Control
            const breezeSlider = document.getElementById('breeze-slider');
            breezeSlider.addEventListener('input', (e) => {
                const val = Number(e.target.value); // 0 to 100
                if (val === 0) {
                    document.documentElement.style.setProperty('--sway-angle', '0deg');
                } else {
                    const angle = (0.8 + (val / 100) * 7.5).toFixed(2);
                    const duration = (8.5 - (val / 100) * 6.2).toFixed(2);
                    document.documentElement.style.setProperty('--sway-angle', `${angle}deg`);
                    document.documentElement.style.setProperty('--sway-duration', `${duration}s`);
                }
            });

            // 5. Canvas Particle System (Fireflies + Interactive Glowing Petals)
            const canvas = document.getElementById('particle-canvas');
            const ctx = canvas.getContext('2d');
            let width = 0;
            let height = 0;

            function resizeCanvas() {
                width = canvas.width = window.innerWidth;
                height = canvas.height = window.innerHeight;
            }
            window.addEventListener('resize', resizeCanvas);
            resizeCanvas();

            const fireflies = [];
            const floatingPetals = [];

            // Initialize ambient fireflies
            const FIREFLY_COUNT = 42;
            for (let i = 0; i < FIREFLY_COUNT; i++) {
                fireflies.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    radius: Math.random() * 2.2 + 1,
                    vx: (Math.random() - 0.5) * 0.45,
                    vy: (Math.random() - 0.5) * 0.45 - 0.15,
                    phase: Math.random() * Math.PI * 2,
                    speed: 0.02 + Math.random() * 0.03
                });
            }

            // Spawn scattered glowing petals on click/tap
            function spawnPetalBurst(originX, originY, count = 18) {
                const palette = themePalettes[currentTheme];
                for (let i = 0; i < count; i++) {
                    const angle = Math.random() * Math.PI * 2;
                    const speed = 1.5 + Math.random() * 4.5;
                    floatingPetals.push({
                        x: originX,
                        y: originY,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed - 1.5,
                        size: 7 + Math.random() * 8,
                        rotation: Math.random() * Math.PI * 2,
                        vRot: (Math.random() - 0.5) * 0.08,
                        swayOffset: Math.random() * 100,
                        alpha: 1,
                        decay: 0.004 + Math.random() * 0.004,
                        color: palette[Math.floor(Math.random() * palette.length)]
                    });
                }
            }

            // Scatter button trigger
            document.getElementById('btn-scatter').addEventListener('click', (e) => {
                e.stopPropagation();
                const coreRect = document.getElementById('flower-core').getBoundingClientRect();
                spawnPetalBurst(coreRect.left + coreRect.width / 2, coreRect.top + coreRect.height / 2, 32);
            });

            // Tap anywhere on the background stage to scatter petals
            document.getElementById('interactive-stage').addEventListener('click', (e) => {
                spawnPetalBurst(e.clientX, e.clientY, 14);
            });

            // Friendship Card Toggle & Click Sparkle
            const friendshipCard = document.getElementById('friendship-card');
            const friendshipBody = document.getElementById('friendship-card-body');
            const btnToggleNote = document.getElementById('btn-toggle-note');
            let isNoteOpen = true;

            friendshipCard.addEventListener('click', (e) => {
                e.stopPropagation();
                spawnPetalBurst(e.clientX, e.clientY, 10);
            });

            btnToggleNote.addEventListener('click', (e) => {
                e.stopPropagation();
                isNoteOpen = !isNoteOpen;
                if (isNoteOpen) {
                    friendshipCard.classList.remove('is-minimized');
                    friendshipBody.classList.remove('opacity-0');
                    btnToggleNote.textContent = 'Hide Note';
                } else {
                    friendshipCard.classList.add('is-minimized');
                    friendshipBody.classList.add('opacity-0');
                    btnToggleNote.textContent = 'Read Note';
                }
            });

            // Animation Loop
            function animateParticles() {
                ctx.clearRect(0, 0, width, height);
                const palette = themePalettes[currentTheme];

                // Draw & update fireflies
                for (let i = 0; i < fireflies.length; i++) {
                    const f = fireflies[i];
                    f.x += f.vx;
                    f.y += f.vy;
                    f.phase += f.speed;

                    if (f.x < -20) f.x = width + 20;
                    if (f.x > width + 20) f.x = -20;
                    if (f.y < -20) f.y = height + 20;
                    if (f.y > height + 20) f.y = -20;

                    const glowAlpha = 0.25 + ((Math.sin(f.phase) + 1) / 2) * 0.75;

                    ctx.save();
                    ctx.beginPath();
                    ctx.arc(f.x, f.y, f.radius * 3, 0, Math.PI * 2);
                    ctx.fillStyle = palette[2];
                    ctx.globalAlpha = glowAlpha * 0.22;
                    ctx.fill();

                    ctx.beginPath();
                    ctx.arc(f.x, f.y, f.radius, 0, Math.PI * 2);
                    ctx.fillStyle = '#ffffff';
                    ctx.globalAlpha = glowAlpha;
                    ctx.fill();
                    ctx.restore();
                }

                // Draw & update scattered glowing petals
                for (let i = floatingPetals.length - 1; i >= 0; i--) {
                    const p = floatingPetals[i];
                    p.vx *= 0.98;
                    p.vy = p.vy * 0.97 + 0.035; // gentle gravity
                    p.x += p.vx + Math.sin(Date.now() * 0.003 + p.swayOffset) * 0.6;
                    p.y += p.vy;
                    p.rotation += p.vRot;
                    p.alpha -= p.decay;

                    if (p.alpha <= 0 || p.y > height + 40) {
                        floatingPetals.splice(i, 1);
                        continue;
                    }

                    ctx.save();
                    ctx.translate(p.x, p.y);
                    ctx.rotate(p.rotation);
                    ctx.globalAlpha = Math.max(0, p.alpha);
                    ctx.shadowBlur = 12;
                    ctx.shadowColor = p.color;
                    ctx.fillStyle = p.color;

                    // Draw teardrop petal silhouette
                    ctx.beginPath();
                    ctx.moveTo(0, -p.size);
                    ctx.bezierCurveTo(p.size * 0.8, -p.size * 0.3, p.size * 0.6, p.size * 0.8, 0, p.size);
                    ctx.bezierCurveTo(-p.size * 0.6, p.size * 0.8, -p.size * 0.8, -p.size * 0.3, 0, -p.size);
                    ctx.fill();
                    ctx.restore();
                }

                requestAnimationFrame(animateParticles);
            }

            // Start animation loop once loaded
            window.addEventListener('load', () => {
                animateParticles();
                // Gentle welcome burst around Haira
                setTimeout(() => {
                    const coreRect = document.getElementById('flower-core').getBoundingClientRect();
                    spawnPetalBurst(coreRect.left + coreRect.width / 2, coreRect.top + coreRect.height / 2, 20);
                }, 400);
            });
        })();
    </script>
</body>
</html>
