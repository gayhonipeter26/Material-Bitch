<template>
    <div class="price-modal" :class="{ visible: visible }">
        <button class="close-modal" @click="$emit('close')">&times;</button>

        <div v-if="product" class="modal-grid">
            <div class="modal-image">
                <img :src="product.image" :alt="product.title" class="grayscale-[20%]">
            </div>

            <div class="modal-info">
                <span class="text-primary tracking-[0.3em] text-xs uppercase mb-8 block">Confidential Inquiry</span>
                <h2 class="text-4xl font-serif mb-6">{{ product.title }}</h2>

                <div class="flex items-center gap-8 mb-12">
                    <div class="flex items-center gap-3">
                        <div class="flex items-center gap-1.5">
                            <i v-for="i in 5" :key="i" class="fas fa-star text-[10px]"
                                :class="i <= Math.floor(product.rating) ? 'text-primary' : 'text-zinc-800'"></i>
                        </div>
                        <span class="text-xs text-zinc-400 tracking-wider font-light">{{ product.rating }} / 5.0</span>
                    </div>
                    <div class="w-[1px] h-4 bg-zinc-800"></div>
                    <span class="text-[10px] uppercase tracking-[0.4em]"
                        :class="getAvailabilityClass(product.availability)">
                        {{ product.availability }}
                    </span>
                </div>

                <div class="Specs-list mb-16 text-zinc-400 font-light italic text-lg">
                    {{ product.specs }}
                </div>

                <div class="price-breakdown mb-16 bg-white/[0.02] p-12 border border-white/5">
                    <div class="breakdown-item flex justify-between mb-8 pb-8 border-b border-white/5">
                        <span class="text-zinc-500 uppercase text-[10px] tracking-[0.2em]">Raw Material (Metal)</span>
                        <span class="font-light tracking-widest">{{ formatPrice(rawTotal * 0.3) }}</span>
                    </div>
                    <div class="breakdown-item flex justify-between mb-8 pb-8 border-b border-white/5">
                        <span class="text-zinc-500 uppercase text-[10px] tracking-[0.2em]">Gemstones & Sourcing</span>
                        <span class="font-light tracking-widest">{{ formatPrice(rawTotal * 0.55) }}</span>
                    </div>
                    <div class="breakdown-item flex justify-between mb-10">
                        <span class="text-zinc-500 uppercase text-[10px] tracking-[0.2em]">Artisan Labor & Studio</span>
                        <span class="font-light tracking-widest">{{ formatPrice(rawTotal * 0.15) }}</span>
                    </div>
                    <div class="text-center pt-12 border-t border-primary/10">
                        <p class="text-[10px] uppercase tracking-[0.6em] text-primary mb-6">Total Investment</p>
                        <p class="text-4xl font-serif text-white tracking-[0.2em]">{{ product.price }}</p>
                    </div>
                </div>

                <div class="flex flex-col gap-4">
                    <button class="btn w-full py-6 text-sm tracking-[0.4em]" @click="$emit('add-to-cart', product)">Add
                        to Bag</button>
                    <button
                        class="btn w-full py-5 text-[10px] tracking-[0.3em] bg-transparent border border-white/10 opacity-60 hover:opacity-100"
                        @click="$emit('acquire')">Enquire for Custom Piece</button>
                </div>
                <p
                    class="text-center mt-10 text-[10px] text-zinc-600 uppercase tracking-[0.2em] leading-loose opacity-60">
                    Invoiced in GBP / USD / EUR / AED. <br /> Private insurance & GIA Certification Included.
                </p>
            </div>
        </div>
    </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    visible: Boolean,
    product: Object
})

defineEmits(['close', 'acquire'])

const rawTotal = computed(() => {
    if (!props.product) return 0
    return parseInt(props.product.price.replace(/[$,]/g, ''))
})

const formatPrice = (value) => {
    return '$' + Math.round(value).toLocaleString()
}

const getAvailabilityClass = (status) => {
    switch (status) {
        case 'In Stock': return 'text-primary'
        case 'Limited': return 'text-amber-500'
        case 'Archived': return 'text-zinc-600'
        case 'Coming Soon': return 'text-blue-400'
        case 'Member Only': return 'text-purple-400'
        default: return 'text-zinc-500'
    }
}
</script>

<style scoped>
.price-modal {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -40%);
    width: 95%;
    max-width: 1000px;
    background: linear-gradient(135deg, rgba(15, 15, 15, 0.9) 0%, rgba(5, 5, 5, 0.95) 100%);
    backdrop-filter: blur(40px) saturate(180%);
    -webkit-backdrop-filter: blur(40px) saturate(180%);
    z-index: 2500;
    padding: 60px 80px;
    opacity: 0;
    visibility: hidden;
    transition: all 0.8s cubic-bezier(0.77, 0, 0.175, 1);
    border: 1px solid rgba(255, 255, 255, 0.1);
    box-shadow:
        0 50px 100px -20px rgba(0, 0, 0, 0.9),
        inset 0 1px 1px rgba(255, 255, 255, 0.05);
}

.price-modal::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at top left, rgba(255, 255, 255, 0.03) 0%, transparent 50%);
    pointer-events: none;
}

.price-modal.visible {
    opacity: 1;
    visibility: visible;
    transform: translate(-50%, -50%);
}

.close-modal {
    position: absolute;
    top: 35px;
    right: 35px;
    background: none;
    border: none;
    color: #fff;
    font-size: 1.5rem;
    cursor: pointer;
    opacity: 0.3;
    transition: opacity 0.3s;
}

.close-modal:hover {
    opacity: 1;
}

.modal-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
}

.modal-image {
    height: 600px;
    overflow: hidden;
}

.modal-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border: 1px solid rgba(255, 255, 255, 0.03);
}

@media (max-width: 1024px) {
    .price-modal {
        padding: 50px;
    }

    .modal-grid {
        gap: 50px;
    }

    .modal-image {
        height: 500px;
    }
}

@media (max-width: 768px) {
    .price-modal {
        padding: 20px;
        height: auto;
        width: 90%;
        max-height: 90vh;
        overflow-y: auto;
        scrollbar-width: none;
        /* Hide for Firefox */
        -ms-overflow-style: none;
        /* Hide for IE/Edge */
        top: 50% !important;
        left: 50% !important;
        transform: translate(-50%, -45%) scale(0.95) !important;
        border-radius: 20px;
        border: 1px solid rgba(255, 255, 255, 0.1);
    }

    .price-modal::-webkit-scrollbar {
        display: none;
        /* Hide for Chrome/Safari */
    }

    .price-modal.visible {
        transform: translate(-50%, -50%) scale(1) !important;
    }

    .close-modal {
        top: 15px !important;
        right: 15px !important;
        z-index: 100 !important;
        font-size: 1.6rem !important;
    }

    .modal-grid {
        grid-template-columns: 1fr;
        gap: 15px;
        margin-top: 10px;
    }

    .modal-image {
        height: 180px;
        margin: 0 -15px;
    }

    .modal-info h2 {
        font-size: 1.8rem;
        margin-bottom: 15px !important;
    }

    .modal-info span.text-primary {
        display: none !important;
    }

    .modal-info>span,
    .modal-info>.flex,
    .modal-info>.Specs-list {
        margin-bottom: 12px !important;
    }

    .Specs-list {
        font-size: 0.9rem !important;
    }

    .price-breakdown {
        padding: 12px 10px;
        margin-bottom: 20px !important;
    }

    .breakdown-item {
        margin-bottom: 8px !important;
        padding-bottom: 8px !important;
    }

    .price-breakdown p.text-6xl {
        font-size: 2rem;
    }

    .btn {
        padding-top: 12px !important;
        padding-bottom: 12px !important;
        font-size: 0.7rem !important;
    }
}
</style>
