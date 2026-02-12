<template>
    <section id="bespoke">
        <div class="container">
            <div class="bespoke-content">
                <div class="bespoke-text">
                    <div class="artisan-badge">
                        <i class="fas fa-hand-sparkles"></i>
                        The Human Element
                    </div>
                    <span class="section-num">02 / CRAFTSMANSHIP</span>
                    <h2 class="brand-font">The Bespoke Commission</h2>
                    <p>Your legacy, translated into material form. Our Master Jeweler, <strong>Alistair Thorne</strong>,
                        conducts a one-on-one discovery session to understand your aesthetic soul before a single sketch
                        is drawn. No robots, no mass production—just human brilliance.</p>

                    <div class="feature-list">
                        <div class="feature-item">
                            <i class="fas fa-gem"></i>
                            <span>GIA Certified Diamond Auditing</span>
                        </div>
                        <div class="feature-item">
                            <i class="fas fa-pencil-ruler"></i>
                            <span>3D CAD & Wax Prototype Modeling</span>
                        </div>
                        <div class="feature-item">
                            <i class="fas fa-shield-alt"></i>
                            <span>Lifetime Restoration Guarantee</span>
                        </div>
                    </div>

                    <a href="#" class="btn">Book Private Discovery</a>
                </div>
                <div class="bespoke-image"></div>
            </div>
        </div>
    </section>
</template>

<style scoped>
#bespoke {
    background: var(--bg-accent);
    border-top: 1px solid rgba(255, 255, 255, 0.03);
    border-bottom: 1px solid rgba(255, 255, 255, 0.03);
    padding: 160px 0;
}

.bespoke-content {
    display: flex;
    align-items: center;
    gap: 120px;
}

.bespoke-text {
    flex: 1;
}

.artisan-badge {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    padding: 5px 15px;
    border: 1px solid var(--border);
    border-radius: 20px;
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    margin-bottom: 20px;
}

.artisan-badge i {
    color: var(--primary);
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

.bespoke-text h2 {
    font-size: clamp(2.5rem, 6vw, 5rem);
    line-height: 1.1;
    margin-bottom: clamp(20px, 4vw, 40px);
}

.bespoke-text p {
    margin-bottom: 30px;
}

.feature-list {
    margin-bottom: 50px;
}

.feature-item {
    display: flex;
    align-items: center;
    gap: 20px;
    margin-bottom: 25px;
    color: var(--text-muted);
}

.feature-item i {
    color: var(--primary);
    font-size: 0.9rem;
}

.bespoke-image {
    flex: 1;
    min-height: 600px;
    background: url('https://images.unsplash.com/photo-1573408301185-9146fe634ad0?w=800&q=80') center/cover;
    border: 1px solid var(--border);
}

@media (max-width: 1024px) {
    .bespoke-content {
        flex-direction: column-reverse;
        gap: 60px;
    }

    .bespoke-text,
    .bespoke-image {
        width: 100%;
        text-align: center;
    }

    .artisan-badge,
    .feature-item {
        justify-content: center;
    }
}

@media (max-width: 768px) {
    #bespoke {
        padding: 60px 0;
    }

    .bespoke-text h2 {
        font-size: 2.2rem !important;
        margin-bottom: 25px !important;
    }

    .bespoke-image {
        min-height: 300px;
    }

    .feature-list {
        margin-bottom: 30px;
    }

    .feature-item {
        margin-bottom: 15px;
    }

    .btn {
        width: 100%;
    }
}
</style>
