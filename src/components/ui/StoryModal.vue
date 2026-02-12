<template>
    <Transition name="story-modal">
        <div v-if="visible" class="story-modal-overlay" @click.self="$emit('close')">
            <div class="story-modal">
                <button class="close-btn" @click="$emit('close')">&times;</button>

                <div v-if="story" class="story-container">
                    <div class="story-hero">
                        <img :src="story.image" :alt="story.title" class="hero-img">
                        <div class="hero-overlay">
                            <span class="category">{{ story.category }}</span>
                            <h2 class="title">{{ story.title }}</h2>
                            <div class="meta">
                                <span>By Anonymous</span>
                                <span>•</span>
                                <span>February 2026</span>
                            </div>
                        </div>
                    </div>

                    <div class="story-content">
                        <div class="story-inner">
                            <p class="dropcap">T</p>
                            <p>he "Material Bitch" ethos isn't just about the jewelry—it's about the unapologetic
                                acquisition of excellence. In this exclusive entry, we delve into the shadows of our
                                London atelier to reveal the meticulous craft and the raw legacy behind our latest
                                collection.</p>

                            <div class="editorial-row">
                                <div class="editorial-col">
                                    <h3>The Extraction</h3>
                                    <p>Every diamond we audit undergoes a rigorous screening process that rejects 99% of
                                        global supply. We only work with stones that possess a visceral brilliance—what
                                        we call "VVS1+ Aggression." The extraction process is confidential, sourced from
                                        deep-mining sites that provide the raw character needed for our pieces.</p>
                                </div>
                                <div class="editorial-col">
                                    <h3>The Forge</h3>
                                    <p>Our gold isn't just melted; it's forged under extreme pressure to ensure a
                                        molecular density that feels heavier on the skin. This "Liquid Gold" finish is a
                                        proprietary technique that ensures your piece remains untarnished by time or
                                        salt-rimmed cocktails.</p>
                                </div>
                            </div>

                            <blockquote>
                                "Jewelry is the armor of the modern muse. It doesn't just reflect light; it demands it."
                            </blockquote>

                            <p>As we look towards the next era of editorial excellence, the Muse 04 collection stands as
                                a testament to our commitment to the archive. These aren't just accessories; they are
                                artifacts of a lifestyle that refuses to blend into the background.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </Transition>
</template>

<script setup>
defineProps({
    visible: Boolean,
    story: Object
})

defineEmits(['close'])
</script>

<style scoped>
.story-modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.98);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 3000;
}

.story-modal {
    width: 95%;
    max-width: 1200px;
    height: 90vh;
    background: #050505;
    border: 1px solid rgba(255, 255, 255, 0.05);
    position: relative;
    overflow-y: auto;
    scrollbar-width: thin;
    scrollbar-color: var(--primary) transparent;
}

.close-btn {
    position: fixed;
    top: 40px;
    right: 60px;
    background: none;
    border: none;
    color: #fff;
    font-size: 2rem;
    cursor: pointer;
    z-index: 3100;
    opacity: 0.5;
    transition: opacity 0.3s;
}

.close-btn:hover {
    opacity: 1;
}

.story-hero {
    position: relative;
    height: 60vh;
    width: 100%;
    overflow: hidden;
}

.hero-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    opacity: 0.6;
}

.hero-overlay {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 80px 100px;
    background: linear-gradient(to top, #050505, transparent);
}

.category {
    display: block;
    color: var(--primary);
    text-transform: uppercase;
    letter-spacing: 0.4em;
    font-size: 0.8rem;
    margin-bottom: 20px;
}

.title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3rem, 6vw, 5rem);
    color: #fff;
    line-height: 1.1;
    margin-bottom: 25px;
}

.meta {
    display: flex;
    gap: 20px;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.4);
    font-size: 0.7rem;
    letter-spacing: 0.2em;
}

.story-content {
    padding: 100px;
    background: #050505;
}

.story-inner {
    max-width: 800px;
    margin: 0 auto;
}

.story-inner p {
    color: rgba(255, 255, 255, 0.7);
    font-size: 1.25rem;
    line-height: 1.8;
    font-weight: 300;
    margin-bottom: 40px;
}

.dropcap {
    float: left;
    font-family: 'Playfair Display', serif;
    font-size: 6rem;
    line-height: 0.8;
    padding-right: 20px;
    color: var(--primary);
    margin-top: 5px;
}

.editorial-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    margin: 80px 0;
    padding: 60px 0;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.editorial-col h3 {
    color: #fff;
    font-family: 'Playfair Display', serif;
    font-size: 1.5rem;
    margin-bottom: 20px;
}

.editorial-col p {
    font-size: 1rem;
    margin-bottom: 0;
}

blockquote {
    font-family: 'Playfair Display', serif;
    font-size: 2.5rem;
    color: var(--primary);
    font-style: italic;
    text-align: center;
    margin: 100px 0;
    line-height: 1.3;
}

@media (max-width: 1024px) {
    .hero-overlay {
        padding: 60px 40px;
    }

    .story-content {
        padding: 60px 40px;
    }

    .editorial-row {
        grid-template-columns: 1fr;
        gap: 40px;
    }

    blockquote {
        font-size: 1.8rem;
    }
}

.story-modal-enter-active,
.story-modal-leave-active {
    transition: all 0.8s cubic-bezier(0.23, 1, 0.32, 1);
}

.story-modal-enter-from,
.story-modal-leave-to {
    opacity: 0;
    transform: translateY(30px);
}
</style>
