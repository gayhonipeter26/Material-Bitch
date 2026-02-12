<template>
    <section class="manifesto-section">
        <div class="container manifesto-container">
            <span class="section-num">THE VISIONARY</span>
            <h2 class="brand-font">A Note from the Founder</h2>
            <p class="manifesto-text">
                "Material Bitch was never about the jewelry. It was about the audacity to exist loudly. We don't just
                set diamonds; we set benchmarks for how a modern icon should present themselves to the world. Every
                piece you see here has passed through my hands, and every story told here is a piece of my soul. Welcome
                to a world where being 'extra' is the bare minimum."
            </p>
            <div class="signature">Material Bitch</div>
            <p class="founder-title">Founder & Creative Director</p>
        </div>
    </section>
</template>

<style scoped>
.manifesto-section {
    background: var(--bg-accent);
    border-top: 1px solid rgba(255, 255, 255, 0.03);
    padding: 160px 0;
}

.manifesto-container {
    max-width: 900px !important;
    text-align: center;
}

.section-num {
    font-family: 'Outfit';
    font-weight: 200;
    font-size: 0.9rem;
    color: var(--primary);
    margin-bottom: 15px;
    display: block;
    letter-spacing: 0.2em;
}

.manifesto-section h2 {
    font-size: clamp(2rem, 5vw, 3.5rem);
    margin-bottom: 30px;
}

.manifesto-text {
    font-size: clamp(1.1rem, 3vw, 1.4rem);
    color: #dfdfdf;
    font-family: 'Cormorant Garamond', serif;
    line-height: 1.5;
    margin-bottom: 40px;
    font-style: italic;
}

.signature {
    font-family: 'Mrs Saint Delafield', cursive;
    font-size: 3.5rem;
    color: var(--primary);
    margin-top: 20px;
}

.founder-title {
    text-transform: uppercase;
    font-size: 0.7rem;
    letter-spacing: 0.3em;
    color: var(--text-muted);
    margin-top: 10px;
}

@media (max-width: 768px) {
    .manifesto-section {
        padding: 60px 0;
    }

    .manifesto-section h2 {
        margin-bottom: 20px;
    }

    .manifesto-text {
        font-size: 1.25rem;
        margin-bottom: 25px;
    }
}

@media (max-width: 480px) {
    .signature {
        font-size: 2.5rem !important;
    }
}
</style>
