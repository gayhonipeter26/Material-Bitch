<template>
    <div :class="[
        'cart-sidebar fixed top-0 right-0 h-screen z-[3000] flex flex-col transition-all duration-[1.2s] slide-cubic',
        visible ? 'translate-x-0' : 'translate-x-full'
    ]">
        <!-- Glass Overlay Background -->
        <div class="absolute inset-0 bg-[#050505]/95 backdrop-blur-3xl -z-10"></div>

        <!-- Header -->
        <div class="px-8 py-16 flex flex-col items-center border-b border-white/[0.03] relative">
            <button @click="$emit('close')"
                class="absolute top-10 right-10 close-trigger text-white/20 hover:text-primary transition-all duration-500 text-3xl font-thin">
                &times;
            </button>
            <div class="flex flex-col items-center gap-6">
                <h2 class="text-3xl md:text-4xl font-serif text-primary tracking-[0.4em] uppercase text-center">
                    Acquisitions</h2>
                <div class="flex items-center gap-5">
                    <div class="w-10 h-[1px] bg-primary/20"></div>
                    <span class="text-[9px] uppercase tracking-[0.8em] text-primary/80 font-light">Status: Active</span>
                    <div class="w-10 h-[1px] bg-primary/20"></div>
                </div>
            </div>
        </div>

        <!-- Items Area -->
        <div class="flex-1 overflow-y-auto px-8 md:px-12 py-8">
            <div v-if="cartItems.length === 0" class="h-full flex flex-col items-center justify-center">
                <div class="empty-state text-center space-y-10">
                    <div class="icon-container relative flex justify-center">
                        <i class="fas fa-shopping-bag text-5xl md:text-6xl text-white/[0.02]"></i>
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="w-8 h-[1px] bg-primary/10"></div>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <p class="text-zinc-500 font-light tracking-[0.3em] text-[9px] uppercase">Your bag is currently
                            vacant</p>
                        <div class="h-[1px] w-6 bg-zinc-900 mx-auto"></div>
                    </div>

                    <button @click="$emit('close')"
                        class="discover-btn text-primary text-[9px] uppercase tracking-[0.5em] py-3.5 px-8 border border-primary/10 hover:bg-primary hover:text-black transition-all duration-700">
                        Discover Pieces
                    </button>
                </div>
            </div>

            <!-- Cart Items List -->
            <div v-else class="space-y-10">
                <div v-for="item in cartItems" :key="item.id"
                    class="cart-item border-b border-white/[0.03] pb-10 flex gap-8">
                    <div class="item-img w-32 h-40 overflow-hidden border border-white/5">
                        <img :src="item.image" :alt="item.title" class="w-full h-full object-cover grayscale-[20%]">
                    </div>
                    <div class="item-info flex-1 flex flex-col justify-between py-2">
                        <div class="space-y-2">
                            <span class="text-[8px] uppercase tracking-[0.4em] text-primary">{{ item.availability
                                }}</span>
                            <h3 class="text-lg font-serif text-white tracking-wider">{{ item.title }}</h3>
                            <p class="text-[10px] text-zinc-500 uppercase tracking-widest">{{ item.specs }}</p>
                        </div>
                        <div class="flex justify-between items-end">
                            <div class="quantity-control flex items-center gap-4">
                                <button @click="$emit('update-quantity', { productId: item.id, delta: -1 })"
                                    class="q-btn" :disabled="item.quantity <= 1">-</button>
                                <span class="text-xs text-white font-light min-w-[20px] text-center">{{ item.quantity
                                    }}</span>
                                <button @click="$emit('update-quantity', { productId: item.id, delta: 1 })"
                                    class="q-btn">+</button>
                            </div>
                            <div class="flex flex-col items-end gap-3">
                                <span class="text-white font-light tracking-widest">{{ item.price }}</span>
                                <button @click="$emit('remove', item.id)"
                                    class="text-[8px] uppercase tracking-[0.2em] text-zinc-600 hover:text-amber-700 transition-colors">
                                    [ Remove Piece ]
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <div class="p-8 md:p-12 bg-black/40 border-t border-white/[0.03] space-y-10 md:space-y-12">
            <div class="price-summary space-y-6 md:space-y-8">
                <div class="flex justify-between items-center text-[9px] tracking-[0.4em] uppercase font-light">
                    <span class="text-zinc-500">Net Value</span>
                    <span class="text-white">{{ formatPrice(subtotal) }}</span>
                </div>
                <div class="flex justify-between items-center text-[9px] tracking-[0.4em] uppercase font-light">
                    <span class="text-zinc-500">Shipping</span>
                    <span class="text-primary italic font-serif lowercase tracking-normal text-xs">complimentary</span>
                </div>

                <div class="pt-6 md:pt-8 border-t border-white/[0.03] flex justify-between items-baseline">
                    <span class="text-[9px] uppercase tracking-[0.5em] text-primary">Subtotal</span>
                    <span class="text-3xl md:text-4xl font-serif text-white tracking-widest">{{ formatPrice(subtotal)
                        }}</span>
                </div>
            </div>

            <div class="cta-area space-y-8">
                <button :disabled="cartItems.length === 0"
                    class="acquire-btn-premium relative w-full py-7 overflow-hidden transition-all duration-700 group"
                    :class="cartItems.length === 0 ? 'opacity-20 cursor-not-allowed grayscale' : 'cursor-pointer'"
                    @click="$emit('finalize')">
                    <!-- Animated Background Layer -->
                    <div
                        class="absolute inset-0 bg-primary translate-y-full group-hover:translate-y-0 transition-transform duration-700 ease-in-out">
                    </div>

                    <!-- Button Label -->
                    <span
                        class="relative z-10 text-[10px] md:text-[11px] font-medium tracking-[0.8em] uppercase transition-colors duration-500"
                        :class="cartItems.length === 0 ? 'text-zinc-500' : 'text-primary group-hover:text-black'">
                        Finalize Acquisition
                    </span>

                    <!-- Border Glow -->
                    <div
                        class="absolute inset-0 border border-primary/20 group-hover:border-primary transition-colors duration-700">
                    </div>
                    <div
                        class="absolute bottom-0 left-0 w-full h-[1px] bg-primary scale-x-0 group-hover:scale-x-100 transition-transform duration-1000 origin-left">
                    </div>
                </button>
                <p
                    class="text-[8px] md:text-[9px] text-zinc-600 uppercase tracking-[0.3em] text-center leading-loose opacity-60">
                    Secure checkout via Encrypted Gateway. <br /> Private Global Delivery Included.
                </p>
            </div>
        </div>
    </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    visible: Boolean,
    cartItems: {
        type: Array,
        default: () => []
    }
})

defineEmits(['close', 'remove', 'update-quantity', 'finalize'])

const subtotal = computed(() => {
    return props.cartItems.reduce((acc, item) => {
        const price = parseInt(item.price.replace(/[$,]/g, ''))
        return acc + (price * item.quantity)
    }, 0)
})

const formatPrice = (value) => {
    return '$' + Math.round(value).toLocaleString()
}
</script>

<style scoped>
.cart-sidebar {
    width: 600px;
    background: linear-gradient(135deg, rgba(10, 10, 10, 0.85) 0%, rgba(5, 5, 5, 0.95) 100%);
    backdrop-filter: blur(50px) saturate(200%);
    -webkit-backdrop-filter: blur(50px) saturate(200%);
    border-left: 1px solid rgba(255, 255, 255, 0.1);
    box-shadow: -50px 0 100px rgba(0, 0, 0, 0.9);
}

.quantity-control {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.05);
    padding: 5px 15px;
}

.q-btn {
    background: none;
    border: none;
    color: var(--primary);
    font-size: 1.1rem;
    cursor: pointer;
    opacity: 0.5;
    transition: opacity 0.3s;
    width: 20px;
    height: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.q-btn:hover:not(:disabled) {
    opacity: 1;
}

.q-btn:disabled {
    color: #333;
    cursor: not-allowed;
}

.cart-sidebar::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at top right, rgba(255, 255, 255, 0.03) 0%, transparent 60%);
    pointer-events: none;
    z-index: -1;
}

@media (max-width: 768px) {
    .cart-sidebar {
        width: 100%;
    }
}

.slide-cubic {
    transition-timing-function: cubic-bezier(0.77, 0, 0.175, 1);
}

.close-trigger {
    transform: scaleY(0.8);
}

.discover-btn {
    box-shadow: 0 10px 30px rgba(212, 175, 55, 0.05);
}

.acquire-btn-premium {
    background: rgba(212, 175, 55, 0.03);
}

.acquire-btn-premium:hover:not(:disabled) {
    box-shadow: 0 15px 40px rgba(212, 175, 55, 0.15);
}

.acquire-btn {
    transition: all 0.5s ease;
}

.empty-state {
    animation: fadeIn 1.5s ease;
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}
</style>
