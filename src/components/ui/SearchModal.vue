<template>
    <Transition name="search">
        <div v-if="visible" class="search-overlay" @click.self="$emit('close')">
            <button class="close-btn" @click="$emit('close')">&times;</button>

            <div class="search-container container">
                <div class="search-header">
                    <span class="text-[9px] uppercase tracking-[1em] text-primary block mb-6">Discovery Archive</span>
                    <div class="relative w-full">
                        <input ref="searchInput" type="text" v-model="query"
                            placeholder="SEARCH PIECES, COLLECTIONS, ARCHIVES..." class="search-input"
                            @keyup.enter="handleSearch" />
                        <div class="input-line"></div>
                    </div>
                </div>

                <div class="suggestions-grid" v-if="!query">
                    <div class="suggestion-col">
                        <h4 class="title">Quick Reference</h4>
                        <ul>
                            <li><button @click="query = 'Engagement Rings'">Engagement Rings</button></li>
                            <li><button @click="query = 'Bespoke Chokers'">Bespoke Chokers</button></li>
                            <li><button @click="query = 'Diamond Studs'">Diamond Studs</button></li>
                            <li><button @click="query = '24K Gold Bands'">24K Gold Bands</button></li>
                        </ul>
                    </div>
                    <div class="suggestion-col">
                        <h4 class="title">Current Collections</h4>
                        <ul>
                            <li><button @click="query = 'Autumn / Winter 2026'">Autumn / Winter 2026</button></li>
                            <li><button @click="query = 'The Inner Circle'">The Inner Circle</button></li>
                            <li><button @click="query = 'Private Archive'">Private Archive</button></li>
                        </ul>
                    </div>
                </div>

                <!-- Featured Results Preview -->
                <div v-if="query" class="results-preview">
                    <p class="text-[10px] text-zinc-500 uppercase tracking-[0.3em] mb-10">Matching Archives for "{{
                        query }}"</p>
                    <div class="flex items-center justify-center p-20 border border-white/5 bg-white/[0.02]">
                        <p class="text-zinc-600 font-serif italic text-lg tracking-widest">Awaiting Secure Database
                            Fetch...</p>
                    </div>
                </div>
            </div>
        </div>
    </Transition>
</template>

<script setup>
import { ref, watch, nextTick } from 'vue'

const props = defineProps({
    visible: Boolean
})

defineEmits(['close'])

const query = ref('')
const searchInput = ref(null)

watch(() => props.visible, (newVal) => {
    if (newVal) {
        nextTick(() => {
            searchInput.value?.focus()
        })
    } else {
        query.value = ''
    }
})

const handleSearch = () => {
    console.log('Searching for:', query.value)
}
</script>

<style scoped>
.search-overlay {
    position: fixed;
    inset: 0;
    background: rgba(5, 5, 5, 0.98);
    backdrop-filter: blur(30px);
    z-index: 2000;
    display: flex;
    align-items: flex-start;
    padding-top: 15vh;
}

.search-container {
    width: 100%;
    max-width: 1000px !important;
    margin: 0 auto;
}

.close-btn {
    position: absolute;
    top: 40px;
    right: 50px;
    background: none;
    border: none;
    color: white;
    font-size: 2.5rem;
    font-weight: 200;
    cursor: pointer;
    transition: opacity 0.3s;
}

.close-btn:hover {
    opacity: 0.5;
}

.search-input {
    width: 100%;
    background: none;
    border: none;
    color: white;
    font-size: 2.5rem;
    font-family: 'Cormorant Garamond', serif;
    font-weight: 300;
    letter-spacing: 0.1em;
    padding: 20px 0;
    outline: none;
    text-transform: uppercase;
}

.search-input::placeholder {
    color: rgba(255, 255, 255, 0.1);
}

.input-line {
    width: 100%;
    height: 1px;
    background: linear-gradient(90deg, var(--primary) 0%, transparent 100%);
    opacity: 0.3;
}

.suggestions-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 80px;
    margin-top: 80px;
}

.suggestion-col .title {
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.5em;
    color: var(--primary);
    margin-bottom: 30px;
    opacity: 0.6;
}

.suggestion-col ul {
    list-style: none;
    padding: 0;
}

.suggestion-col li {
    margin-bottom: 20px;
}

.suggestion-col button {
    background: none;
    border: none;
    color: #888;
    font-size: 1.1rem;
    font-family: inherit;
    font-weight: 200;
    letter-spacing: 0.1em;
    cursor: pointer;
    transition: all 0.4s;
}

.suggestion-col button:hover {
    color: white;
    padding-left: 10px;
}

.results-preview {
    margin-top: 80px;
}

/* Animations */
.search-enter-active,
.search-leave-active {
    transition: all 0.8s cubic-bezier(0.23, 1, 0.32, 1);
}

.search-enter-from,
.search-leave-to {
    opacity: 0;
    transform: translateY(-20px);
}

@media (max-width: 768px) {
    .search-overlay {
        padding-top: 10vh;
    }

    .search-input {
        font-size: 1.2rem;
    }

    .suggestions-grid {
        grid-template-columns: 1fr;
        gap: 40px;
        margin-top: 50px;
    }

    .close-btn {
        top: 20px;
        right: 30px;
        font-size: 2rem;
    }
}
</style>
