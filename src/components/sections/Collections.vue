<template>
    <section id="collections">
        <div class="container">
            <div class="section-header">
                <div class="flex flex-col md:flex-row justify-between items-start md:items-end gap-10">
                    <div>
                        <span class="section-num">01 / COLLECTIONS</span>
                        <h2 class="reveal-text">Curated Selection</h2>
                        <div class="collection-intro">
                            <p>Hand-crafted in our underground London atelier. Each stone is audited for "Material
                                Bitch" grade
                                brilliance—nothing less than VVS1 Clarity and D-Color diamonds.</p>
                        </div>
                    </div>

                    <a href="javascript:void(0)" @click="$emit('open-auth')" class="explore-more-btn group">
                        <span
                            class="text-[10px] uppercase tracking-[0.5em] text-primary mb-3 block opacity-70 group-hover:opacity-100 transition-opacity">Private
                            Collection</span>
                        <div class="flex items-center gap-6">
                            <span class="text-xs uppercase tracking-[0.3em] text-white">Explore Archive</span>
                            <div
                                class="w-12 h-12 rounded-full border border-primary/30 flex items-center justify-center group-hover:bg-primary group-hover:border-primary transition-all duration-500">
                                <i
                                    class="fas fa-arrow-right text-[10px] text-primary group-hover:text-black transition-colors"></i>
                            </div>
                        </div>
                    </a>
                </div>
            </div>

            <!-- Row 1 Carousel -->
            <div class="carousel-container mb-24" @mouseenter="pauseAutoscroll" @mouseleave="resumeAutoscroll">
                <div class="carousel-header mb-8">
                    <h3 class="text-2xl font-serif text-white/90">Signature Pieces</h3>
                </div>
                <div class="carousel-wrapper relative">
                    <button @click="scroll('row1', 'left')" class="nav-btn nav-btn-left"
                        :class="{ disabled: !canScrollLeft.row1 }">
                        <i class="fas fa-chevron-left text-sm"></i>
                    </button>
                    <div class="carousel-row" ref="row1" @scroll="updateScrollState('row1')">
                        <ProductCard v-for="product in row1Products" :key="product.id" :product="product"
                            class="carousel-item" @explore-price="handleExplorePrice" />
                    </div>
                    <button @click="scroll('row1', 'right')" class="nav-btn nav-btn-right"
                        :class="{ disabled: !canScrollRight.row1 }">
                        <i class="fas fa-chevron-right text-sm"></i>
                    </button>
                </div>
            </div>

            <!-- Row 2 Carousel -->
            <div class="carousel-container" @mouseenter="pauseAutoscroll" @mouseleave="resumeAutoscroll">
                <div class="carousel-header mb-8">
                    <h3 class="text-2xl font-serif text-white/90">Limited Edition</h3>
                </div>
                <div class="carousel-wrapper relative">
                    <button @click="scroll('row2', 'left')" class="nav-btn nav-btn-left"
                        :class="{ disabled: !canScrollLeft.row2 }">
                        <i class="fas fa-chevron-left text-sm"></i>
                    </button>
                    <div class="carousel-row" ref="row2" @scroll="updateScrollState('row2')">
                        <ProductCard v-for="product in row2Products" :key="product.id" :product="product"
                            class="carousel-item" @explore-price="handleExplorePrice" />
                    </div>
                    <button @click="scroll('row2', 'right')" class="nav-btn nav-btn-right"
                        :class="{ disabled: !canScrollRight.row2 }">
                        <i class="fas fa-chevron-right text-sm"></i>
                    </button>
                </div>
            </div>

        </div>
    </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import ProductCard from './ProductCard.vue'

const emit = defineEmits(['explore-price', 'open-auth'])

const products = ref([
    {
        id: 1,
        title: 'Architectural Band',
        price: '$14,250',
        image: 'https://images.unsplash.com/photo-1605100804763-247f67b3557e?w=400&q=80',
        badge: 'Limited',
        specs: '18K White Gold | 2.5ct Pear Cut',
        rating: 4.9,
        availability: 'Limited'
    },
    {
        id: 2,
        title: 'Empress Choker',
        price: '$28,800',
        image: 'https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?w=400&q=80',
        specs: 'Platinum | 12ct Radiant Diamonds',
        rating: 5.0,
        availability: 'In Stock'
    },
    {
        id: 3,
        title: 'Midnight Drops',
        price: '$5,900',
        image: 'https://images.unsplash.com/photo-1535632066927-ab7c9ab60908?w=400&q=80',
        specs: '18K Yellow Gold | Baroque Pearls',
        rating: 4.8,
        availability: 'In Stock'
    },
    {
        id: 4,
        title: 'Vogue Medallion',
        price: '$9,100',
        image: 'https://images.unsplash.com/photo-1611591437281-460bfbe1220a?w=400&q=80',
        specs: '24K Rose Gold | Sunburst Diamonds',
        rating: 4.7,
        availability: 'In Stock'
    },
    {
        id: 5,
        title: 'Infinity Band',
        price: '$6,700',
        image: 'https://images.unsplash.com/photo-1603561591411-07134e71a2a9?w=400&q=80',
        badge: 'New',
        specs: 'Champagne Gold | Micro-pavé',
        filter: 'hue-rotate(45deg)',
        rating: 4.9,
        availability: 'Limited'
    },
    {
        id: 6,
        title: 'Gallery Pendant',
        price: '$15,400',
        image: 'https://images.unsplash.com/photo-1515562141207-7a88fb7ce338?w=400&q=80',
        specs: 'Platinum | Single Solitaire',
        rating: 5.0,
        availability: 'In Stock'
    },
    {
        id: 7,
        title: 'Elysian Hoops',
        price: '$4,200',
        image: 'https://images.unsplash.com/photo-1617038260897-41a1f14a8ca0?w=400&q=80',
        specs: 'Bespoke Gold | Hand-Inlaid',
        objectPosition: 'top',
        rating: 4.6,
        availability: 'Archived'
    },
    {
        id: 8,
        title: 'Exhibition Tiara',
        price: '$45,000',
        image: 'https://images.unsplash.com/photo-1601121141461-9d6647bca1ed?w=400&q=80',
        specs: 'Archive Batch | Diamond Encrusted',
        filter: 'brightness(1.2)',
        rating: 5.0,
        availability: 'Coming Soon'
    },
    {
        id: 9,
        title: 'Artisan Cuff',
        price: '$12,000',
        image: 'https://images.unsplash.com/photo-1617038260897-41a1f14a8ca0?w=400&q=80',
        badge: 'Rare',
        specs: 'Hand-forged Gold | Signature Style',
        rating: 4.9,
        availability: 'Limited'
    },
    {
        id: 10,
        title: 'Halo Solitaire',
        price: '$22,500',
        image: 'https://images.unsplash.com/photo-1605100804763-247f67b3557e?w=400&q=80',
        specs: 'Platinum | Oval Cut Diamond',
        transform: 'scale(1.2)',
        rating: 5.0,
        availability: 'In Stock'
    },
    {
        id: 11,
        title: 'Crystal Choker',
        price: '$8,200',
        image: 'https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?w=400&q=80',
        specs: 'Rose Tinted Diamonds | Custom Link',
        filter: 'sepia(0.3)',
        rating: 4.7,
        availability: 'In Stock'
    },
    {
        id: 12,
        title: 'Pearl Essence',
        price: '$3,800',
        image: 'https://images.unsplash.com/photo-1535632066927-ab7c9ab60908?w=400&q=80',
        specs: 'South Sea Pearl | Diamond Cap',
        filter: 'contrast(1.2)',
        rating: 4.8,
        availability: 'Limited'
    },
    {
        id: 13,
        title: 'Aura Amulet',
        price: '$18,600',
        image: 'https://images.unsplash.com/photo-1611591437281-460bfbe1220a?w=400&q=80',
        specs: 'Noir Edition | Carbon & Gold',
        filter: 'grayscale(1)',
        rating: 5.0,
        availability: 'In Stock'
    },
    {
        id: 14,
        title: 'Craftsman Band',
        price: '$5,400',
        image: 'https://images.unsplash.com/photo-1617038260897-41a1f14a8ca0?w=400&q=80',
        specs: 'Shadow Gold | Unique Texture',
        filter: 'brightness(0.8)',
        rating: 4.5,
        availability: 'In Stock'
    },
    {
        id: 15,
        title: 'Artifact Piece',
        price: '$31,000',
        image: 'https://images.unsplash.com/photo-1601121141461-9d6647bca1ed?w=400&q=80',
        badge: 'Museum',
        specs: 'Replica Batch | Master Craft',
        objectPosition: 'bottom',
        rating: 5.0,
        availability: 'Member Only'
    },
    {
        id: 16,
        title: 'Baguette Band',
        price: '$7,800',
        image: 'https://images.unsplash.com/photo-1605100804763-247f67b3557e?w=400&q=80',
        specs: 'Cool Platinum | Baguette Cut',
        filter: 'saturate(0.5)',
        rating: 4.6,
        availability: 'In Stock'
    },
    {
        id: 17,
        title: '24K Anchor Chain',
        price: '$19,900',
        image: 'https://images.unsplash.com/photo-1599643478518-a784e5dc4c8f?w=400&q=80',
        specs: 'Classic 24K | Heavy Link',
        filter: 'contrast(0.8)',
        rating: 5.0,
        availability: 'Limited'
    },
    {
        id: 18,
        title: 'Stellar Studs',
        price: '$11,500',
        image: 'https://images.unsplash.com/photo-1535632066927-ab7c9ab60908?w=400&q=80',
        specs: 'Frozen Diamonds | 2ct Each',
        filter: 'hue-rotate(-30deg)',
        rating: 4.9,
        availability: 'In Stock'
    },
    {
        id: 19,
        title: 'Soleil Choker',
        price: '$25,400',
        image: 'https://images.unsplash.com/photo-1611591437281-460bfbe1220a?w=400&q=80',
        specs: 'Yellow Radiance | Radiant Halo',
        filter: 'brightness(1.3) contrast(1.1)',
        rating: 5.0,
        availability: 'Limited'
    },
    {
        id: 20,
        title: 'Elite Carbon Cuff',
        price: '$16,700',
        image: 'https://images.unsplash.com/photo-1617038260897-41a1f14a8ca0?w=400&q=80',
        badge: 'Elite',
        specs: 'Matte Gold & Tech-Fiber',
        filter: 'invert(0.05)',
        rating: 4.8,
        availability: 'Coming Soon'
    }
])

const row1Products = computed(() => products.value.slice(0, 10))
const row2Products = computed(() => products.value.slice(10, 20))

const row1 = ref(null)
const row2 = ref(null)

const canScrollLeft = ref({ row1: false, row2: false })
const canScrollRight = ref({ row1: true, row2: true })

const scroll = (refName, direction) => {
    const el = refName === 'row1' ? row1.value : row2.value
    if (!el) return

    const scrollAmount = direction === 'left' ? -el.offsetWidth * 0.8 : el.offsetWidth * 0.8
    el.scrollBy({ left: scrollAmount, behavior: 'smooth' })
}

const updateScrollState = (refName) => {
    const el = refName === 'row1' ? row1.value : row2.value
    if (!el) return

    canScrollLeft.value[refName] = el.scrollLeft > 10
    canScrollRight.value[refName] = el.scrollLeft < (el.scrollWidth - el.offsetWidth - 10)
}

onMounted(() => {
    updateScrollState('row1')
    updateScrollState('row2')
    startAutoscroll()
})

// Autoscroll Logic
let autoscrollTimer = null
const isHovering = ref(false)

const startAutoscroll = () => {
    autoscrollTimer = setInterval(() => {
        if (!isHovering.value) {
            ['row1', 'row2'].forEach(row => {
                const el = row === 'row1' ? row1.value : row2.value
                if (!el) return

                const maxScroll = el.scrollWidth - el.offsetWidth
                if (el.scrollLeft >= maxScroll - 10) {
                    el.scrollTo({ left: 0, behavior: 'smooth' })
                } else {
                    scroll(row, 'right')
                }
            })
        }
    }, 4000)
}

const pauseAutoscroll = () => {
    isHovering.value = true
}

const resumeAutoscroll = () => {
    isHovering.value = false
}

const handleExplorePrice = (product) => {
    emit('explore-price', product)
}
</script>

<style scoped>
section {
    padding: 80px 0;
    background: #000;
}

.section-header {
    margin-bottom: 40px;
}

.section-num {
    font-family: 'Outfit';
    font-weight: 200;
    font-size: 0.8rem;
    color: var(--primary);
    margin-bottom: 10px;
    display: block;
    letter-spacing: 0.2em;
}

.section-header h2 {
    font-size: clamp(2.5rem, 6vw, 3.5rem);
    margin-bottom: 15px;
    line-height: 1.1;
    color: #fff;
}

.collection-intro p {
    color: var(--text-muted);
    max-width: 600px;
    font-size: 1rem;
    font-weight: 300;
}

.carousel-row {
    display: flex;
    gap: 20px;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    scrollbar-width: none;
    -ms-overflow-style: none;
    padding-bottom: 10px;
    scroll-behavior: smooth;
}

.carousel-row::-webkit-scrollbar {
    display: none;
}

.carousel-item {
    flex: 0 0 calc(20% - 16px);
    scroll-snap-align: start;
}

.nav-btn {
    position: absolute;
    top: 35%;
    transform: translateY(-50%);
    width: 50px;
    height: 50px;
    border: 1px solid rgba(212, 175, 55, 0.3);
    background: rgba(0, 0, 0, 0.6);
    backdrop-filter: blur(8px);
    color: var(--primary);
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.6s cubic-bezier(0.23, 1, 0.32, 1);
    z-index: 50;
    opacity: 0;
}

.nav-btn-left {
    left: -15px;
}

.nav-btn-right {
    right: -15px;
}

.carousel-wrapper:hover .nav-btn-left:not(.disabled) {
    opacity: 1;
    left: -25px;
}

.carousel-wrapper:hover .nav-btn-right:not(.disabled) {
    opacity: 1;
    right: -25px;
}

.nav-btn:hover:not(.disabled) {
    background: var(--primary);
    color: #000;
    border-color: var(--primary);
}

.nav-btn.disabled {
    opacity: 0 !important;
    pointer-events: none;
}

@media (max-width: 1600px) {
    .carousel-item {
        flex: 0 0 calc(25% - 15px);
    }
}

@media (max-width: 1024px) {
    .nav-btn {
        opacity: 0.6;
        width: 40px;
        height: 40px;
    }

    .nav-btn-left {
        left: 5px;
    }

    .nav-btn-right {
        right: 5px;
    }

    .carousel-item {
        flex: 0 0 calc(50% - 15px);
    }
}

@media (max-width: 768px) {
    section {
        padding: 60px 0;
    }

    .nav-btn {
        top: 40%;
        opacity: 1;
        background: rgba(0, 0, 0, 0.8);
        border-color: rgba(212, 175, 55, 0.5);
    }

    .carousel-item {
        flex: 0 0 calc(75% - 10px);
        margin-right: 15px;
    }

    .carousel-row {
        gap: 0;
        padding-left: 15px;
    }
}
</style>
