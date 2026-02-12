<template>
    <div class="product-card">
        <div v-if="product.badge" class="badge">{{ product.badge }}</div>
        <div class="product-img">
            <img :src="product.image" :alt="product.title" :style="getImageStyle()" width="400" height="420"
                loading="lazy">
            <div class="product-hover-info">
                <div class="specs">{{ product.specs }}</div>
                <a href="javascript:void(0)" class="btn explore-price-btn" @click="$emit('explore-price', product)"
                    :aria-label="`Explore Price for ${product.title}`">
                    Explore Price
                </a>
            </div>
        </div>
        <div class="product-info">
            <div class="product-meta flex justify-between items-center mb-4">
                <div class="rating flex items-center gap-1">
                    <i v-for="i in 5" :key="i" class="fas fa-star text-[8px]"
                        :class="i <= Math.floor(product.rating) ? 'text-primary' : 'text-zinc-800'"></i>
                    <span class="text-[9px] text-zinc-500 tracking-tighter ml-1">{{ product.rating }}</span>
                </div>
                <div class="availability">
                    <span class="text-[9px] uppercase tracking-[0.2em]"
                        :class="getAvailabilityClass(product.availability)">
                        {{ product.availability }}
                    </span>
                </div>
            </div>
            <h3>{{ product.title }}</h3>
            <p class="price">{{ product.price }}</p>
        </div>
    </div>
</template>

<script setup>
const props = defineProps({
    product: {
        type: Object,
        required: true
    }
})

defineEmits(['explore-price'])

const getImageStyle = () => {
    const styles = {}
    if (props.product.filter) {
        styles.filter = props.product.filter
    }
    if (props.product.transform) {
        styles.transform = props.product.transform
    }
    if (props.product.objectPosition) {
        styles.objectPosition = props.product.objectPosition
    }
    return styles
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
.product-meta {
    border-bottom: 1px solid rgba(255, 255, 255, 0.03);
    padding-bottom: 10px;
}

.product-card {
    position: relative;
    background: var(--bg-accent);
    border: 1px solid rgba(255, 255, 255, 0.02);
    transition: var(--transition);
}

.product-img {
    height: 320px;
    overflow: hidden;
    position: relative;
}

.product-img img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 1.2s cubic-bezier(0.23, 1, 0.32, 1);
}

.badge {
    position: absolute;
    top: 20px;
    right: 20px;
    background: var(--primary);
    color: #000;
    padding: 4px 12px;
    font-size: 0.65rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    font-weight: 600;
    z-index: 10;
}

.product-hover-info {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 30px;
    background: linear-gradient(to top, rgba(0, 0, 0, 0.9), transparent);
    transform: translateY(20px);
    opacity: 0;
    transition: var(--transition);
    z-index: 5;
}

.product-card:hover {
    border-color: var(--border);
}

.product-card:hover .product-img img {
    transform: scale(1.1);
}

.product-card:hover .product-hover-info {
    transform: translateY(0);
    opacity: 1;
}

.product-info {
    padding: 20px 0;
    text-align: left;
}

.product-info h3 {
    font-size: 1.4rem;
    margin-bottom: 5px;
}

.price {
    font-family: 'Outfit';
    font-weight: 200;
    color: var(--text-muted);
    font-size: 1.1rem;
    letter-spacing: 0.4em;
}

.specs {
    margin-bottom: 20px;
    font-size: 0.9rem;
    color: var(--primary);
    text-shadow: 0 2px 10px rgba(0, 0, 0, 0.8);
    font-weight: 400;
    letter-spacing: 0.05em;
}

.explore-price-btn {
    padding: 12px 30px;
    font-size: 0.6rem;
}

@media (max-width: 768px) {
    .product-hover-info {
        opacity: 1 !important;
        transform: translateY(0) !important;
        background: linear-gradient(to top, rgba(0, 0, 0, 0.9), transparent);
        padding: 20px;
    }

    .product-img {
        height: 320px;
    }

    .product-info h3 {
        font-size: 1.2rem;
    }

    .specs {
        font-size: 0.8rem;
        margin-bottom: 15px;
    }

    .explore-price-btn {
        width: 100%;
        text-align: center;
        padding: 15px;
    }
}
</style>
