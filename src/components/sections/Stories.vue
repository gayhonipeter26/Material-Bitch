<template>
    <section id="stories">
        <div class="container">
            <div class="section-header">
                <span class="section-num">03 / THE STORIES</span>
                <h2>Material Editorial</h2>
            </div>

            <div class="stories-grid">
                <article v-for="story in stories" :key="story.id" class="story-card">
                    <div class="story-img">
                        <img :src="story.image" :alt="story.title" width="600" height="400" loading="lazy">
                        <div class="story-category">{{ story.category }}</div>
                    </div>
                    <div class="story-body">
                        <h3>{{ story.title }}</h3>
                        <a href="javascript:void(0)" @click="$emit('open-story', story)" class="read-more">View Entry <i
                                class="fas fa-arrow-right"></i></a>
                    </div>
                </article>
            </div>
        </div>
    </section>
</template>

<script setup>
import { ref } from 'vue'

defineEmits(['open-story'])

const stories = ref([
    {
        id: 1,
        category: 'Craft',
        title: 'Deep Gold: The Extraction Process',
        image: 'https://images.unsplash.com/photo-1573408301185-9146fe634ad0?w=600&q=80'
    },
    {
        id: 2,
        category: 'Legacy',
        title: 'Archive: The 1920s Noir Era',
        image: 'https://images.unsplash.com/photo-1515562141207-7a88fb7ce338?w=600&q=80'
    },
    {
        id: 3,
        category: 'Icon',
        title: 'Meeting the Muse: Muse 04',
        image: 'https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?w=600&q=80'
    }
])
</script>

<style scoped>
#stories {
    padding: 160px 0;
    background: #000;
}

.stories-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 40px;
}

.story-card {
    background: var(--bg-accent);
    border: 1px solid var(--border);
    transition: var(--transition);
}

.story-card:hover {
    transform: translateY(-10px);
    border-color: var(--primary);
}

.story-img {
    height: 300px;
    overflow: hidden;
    position: relative;
}

.story-img img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.story-category {
    position: absolute;
    top: 20px;
    left: 20px;
    background: var(--primary);
    color: #000;
    padding: 5px 15px;
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
}

.story-body {
    padding: 30px;
}

.story-body h3 {
    font-size: 1.5rem;
    margin-bottom: 20px;
    line-height: 1.3;
}

.read-more {
    font-size: 0.8rem;
    text-transform: uppercase;
    letter-spacing: 0.2em;
    color: var(--primary);
    display: flex;
    align-items: center;
    gap: 10px;
}

@media (max-width: 1024px) {
    .section-header {
        text-align: center;
    }

    .stories-grid {
        grid-template-columns: 1fr;
        gap: 30px;
    }
}

@media (max-width: 768px) {
    #stories {
        padding: 60px 0;
    }

    .story-img {
        height: 200px;
    }

    .story-body {
        padding: 20px;
    }

    .story-body h3 {
        font-size: 1.25rem;
        margin-bottom: 15px;
    }
}
</style>
