<template>
    <section id="hero" class="hero-classic">
        <!-- Background Layer with Ken Burns Effect -->
        <div class="hero-bg-container">
            <div class="hero-bg-image"></div>
            <div class="hero-overlay"></div>
        </div>

        <!-- Corner Branding Elements -->
        <div class="hero-coords font-mono">
            <span>51.5074° N, 0.1278° W</span>
            <div class="w-12 h-[1px] bg-primary/30"></div>
            <span>London Private Suites</span>
        </div>

        <div class="hero-edition">
            <span class="text-primary tracking-[0.8em] uppercase text-[9px]">Private Edition</span>
            <span class="text-zinc-500 text-[8px] tracking-[0.4em] uppercase">No. 001 - 042</span>
        </div>

        <!-- Main Content -->
        <div class="container relative z-10">
            <div class="hero-content-wrapper">
                <div class="hero-eyebrow-container">
                    <div class="line"></div>
                    <span class="hero-eyebrow">The Material Archive</span>
                </div>

                <h1 class="hero-main-title">
                    <span class="title-line">Defining</span>
                    <span class="title-line italic-serif">Obsession</span>
                </h1>

                <p class="hero-manifesto">
                    A curated selection of architectural fine jewelry, <br />
                    handcrafted for the unapologetic individual.
                </p>

                <div class="hero-action-group">
                    <a href="#collections" class="btn-luxury group">
                        <span class="btn-text">Explore Collection</span>
                        <div class="btn-line"></div>
                    </a>
                    <a href="#bespoke" class="btn-minimal">
                        Private Consultation
                    </a>
                </div>
            </div>
        </div>

        <!-- Bottom Navigation Guide -->
        <div class="hero-guide">
            <div class="mouse-icon">
                <div class="wheel"></div>
            </div>
            <span class="guide-text">Scroll to Discover</span>
        </div>
    </section>
</template>

<style scoped>
.hero-classic {
    height: 100vh;
    width: 100%;
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: center;
    background: #050505;
}

/* Background & Overlays */
.hero-bg-container {
    position: absolute;
    inset: 0;
    z-index: 1;
}

.hero-bg-image {
    width: 100%;
    height: 100%;
    background-image: url('https://images.pexels.com/photos/12865908/pexels-photo-12865908.jpeg?auto=compress&cs=tinysrgb&w=1920');
    background-size: cover;
    background-position: center;
    animation: ken-burns 20s infinite alternate cubic-bezier(0.4, 0, 0.2, 1);
}

.hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(90deg,
            rgba(5, 5, 5, 0.9) 0%,
            rgba(5, 5, 5, 0.7) 20%,
            rgba(5, 5, 5, 0.2) 50%,
            rgba(5, 5, 5, 0.8) 100%);
}

.hero-overlay::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at center, transparent 0%, rgba(0, 0, 0, 0.4) 100%);
}

/* Corner Elements */
.hero-edition {
    position: absolute;
    top: 140px;
    right: 60px;
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 10px;
    z-index: 10;
}

/* Corner Elements */
.hero-coords {
    position: absolute;
    top: 50%;
    right: 60px;
    transform: translateY(-50%) rotate(90deg);
    display: flex;
    align-items: center;
    gap: 20px;
    font-size: 9px;
    letter-spacing: 0.4em;
    color: rgba(255, 255, 255, 0.2);
    z-index: 10;
}

/* Main Content Layout */
.hero-content-wrapper {
    max-width: 800px;
    padding-top: 5vh;
}

.hero-eyebrow-container {
    display: flex;
    align-items: center;
    gap: 20px;
    margin-bottom: 2rem;
}

.hero-eyebrow-container .line {
    width: 40px;
    height: 1px;
    background: var(--primary);
    opacity: 0.5;
}

.hero-eyebrow {
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 1em;
    color: var(--primary);
    font-weight: 00;
}

.hero-main-title {
    font-size: clamp(4rem, 10vw, 8rem);
    line-height: 0.9;
    color: white;
    margin-bottom: 3rem;
    display: flex;
    flex-direction: column;
}

.title-line {
    display: block;
    font-weight: 300;
}

.italic-serif {
    font-family: serif;
    font-style: italic;
    font-weight: 400;
    margin-left: 0.5em;
    color: var(--primary);
    opacity: 0.9;
}

.hero-manifesto {
    font-size: 1.1rem;
    color: #888;
    line-height: 1.8;
    letter-spacing: 0.05em;
    margin-bottom: 4rem;
    font-weight: 300;
}

/* Actions */
.hero-action-group {
    display: flex;
    align-items: center;
    gap: 40px;
    margin-left: 2rem;
}

.btn-luxury {
    position: relative;
    padding: 15px 40px;
    color: white;
    text-transform: uppercase;
    font-size: 11px;
    letter-spacing: 0.5em;
    transition: all 0.5s;
    background: transparent;
    border: 1px solid rgba(255, 255, 255, 0.1);
    overflow: hidden;
}

.btn-luxury:hover {
    border-color: var(--primary);
    transform: translateY(-5px);
}

.btn-luxury .btn-line {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0%;
    height: 1px;
    background: var(--primary);
    transition: all 0.5s ease-in-out;
}

.btn-luxury:hover .btn-line {
    width: 100%;
}

.btn-minimal {
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.3em;
    color: rgba(255, 255, 255, 0.4);
    transition: color 0.3s;
    position: relative;
    padding: 10px 0;
}

.btn-minimal::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 1px;
    background: white;
    transition: width 0.3s;
}

.btn-minimal:hover {
    color: white;
}

.btn-minimal:hover::after {
    width: 30px;
}

/* Guide */
.hero-guide {
    position: absolute;
    bottom: 50px;
    left: 10%;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 15px;
    z-index: 10;
}

.guide-text {
    font-size: 8px;
    text-transform: uppercase;
    letter-spacing: 0.5em;
    color: rgba(255, 255, 255, 0.3);
    writing-mode: vertical-lr;
    margin-top: 10px;
}

.mouse-icon {
    width: 20px;
    height: 35px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 20px;
    position: relative;
}

.wheel {
    width: 2px;
    height: 6px;
    background: var(--primary);
    position: absolute;
    top: 6px;
    left: 50%;
    transform: translateX(-50%);
    border-radius: 2px;
    animation: wheel-spin 2s infinite;
}

/* Animations */
@keyframes ken-burns {
    0% {
        transform: scale(1);
    }

    100% {
        transform: scale(1.15) translate(1%, 2%);
    }
}

@keyframes wheel-spin {
    0% {
        transform: translate(-50%, 0);
        opacity: 1;
    }

    100% {
        transform: translate(-50%, 15px);
        opacity: 0;
    }
}

/* Mobile Adjustments */
@media (max-width: 768px) {
    .hero-classic {
        padding-top: 0;
        justify-content: center;
    }

    .hero-bg-image {
        background-position: center;
    }

    .hero-content-wrapper {
        text-align: center;
        margin: 0 auto;
        padding-top: 0;
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .hero-eyebrow-container {
        justify-content: center;
        margin-bottom: 1rem;
    }

    .hero-main-title {
        font-size: 3.5rem;
        margin-bottom: 2rem;
    }

    .italic-serif {
        margin-left: 0;
    }

    .hero-manifesto {
        margin-bottom: 3rem;
        font-size: 0.95rem;
    }

    .hero-action-group {
        flex-direction: column;
        gap: 20px;
        margin-left: 0;
    }

    .btn-luxury {
        padding: 18px 50px;
        width: 100%;
        max-width: 280px;
    }

    .hero-guide,
    .hero-coords,
    .hero-edition {
        display: none;
    }

    .hero-overlay {
        background: linear-gradient(180deg,
                rgba(5, 5, 5, 0.4) 0%,
                rgba(5, 5, 5, 0.6) 40%,
                rgba(5, 5, 5, 0.95) 100%);
    }
}
</style>
