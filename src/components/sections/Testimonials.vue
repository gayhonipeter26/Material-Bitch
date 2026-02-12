<template>
    <section id="testimonials">
        <div class="container">
            <div class="testimonial-content">
                <i class="fas fa-quote-left quote-icon"></i>
                <p class="quote-text italic">
                    "Material Bitch represents the final frontier of unapologetic luxury. They don't just sell jewelry;
                    they sell a legacy that breathes with you."
                </p>
                <div class="author">
                    <span class="author-name">Dominic Saint</span>
                    <span class="author-title">Editor-in-Chief, VOGUE International</span>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
#testimonials {
    padding: 160px 0;
    background: var(--bg-dark);
    text-align: center;
}

.testimonial-content {
    max-width: 1000px;
    margin: 0 auto;
}

.quote-icon {
    font-size: 3rem;
    color: var(--primary);
    opacity: 0.3;
    margin-bottom: 40px;
}

.quote-text {
    font-size: clamp(1.5rem, 4vw, 3rem);
    line-height: 1.3;
    margin-bottom: 50px;
    font-weight: 300;
}

.author {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.author-name {
    font-size: 1.2rem;
    text-transform: uppercase;
    letter-spacing: 0.3em;
    color: var(--primary);
}

.author-title {
    font-size: 0.8rem;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.2em;
}

@media (max-width: 768px) {
    #testimonials {
        padding: 60px 0;
    }

    .quote-icon {
        font-size: 2rem;
        margin-bottom: 25px;
    }

    .quote-text {
        font-size: 1.6rem;
        margin-bottom: 30px;
    }

    .author-name {
        font-size: 1rem;
    }
}
</style>
