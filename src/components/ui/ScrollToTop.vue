<template>
    <Transition name="fade-slide">
        <button v-if="isVisible" @click="scrollToTop"
            class="scroll-to-top fixed bottom-32 right-10 w-12 h-12 border border-primary/30 bg-black/80 flex items-center justify-center text-primary z-[2400] hover:bg-primary hover:text-black transition-all duration-500 backdrop-blur-md group"
            aria-label="Back to Top">
            <i class="fas fa-arrow-up text-sm group-hover:-translate-y-1 transition-transform duration-500"></i>
        </button>
    </Transition>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isVisible = ref(false)

const checkScroll = () => {
    isVisible.value = window.scrollY > 400
}

const scrollToTop = () => {
    window.scrollTo({
        top: 0,
        behavior: 'smooth'
    })
}

onMounted(() => {
    window.addEventListener('scroll', checkScroll)
})

onUnmounted(() => {
    window.removeEventListener('scroll', checkScroll)
})
</script>

<style scoped>
.fade-slide-enter-active,
.fade-slide-leave-active {
    transition: all 0.6s cubic-bezier(0.23, 1, 0.32, 1);
}

.fade-slide-enter-from,
.fade-slide-leave-to {
    opacity: 0;
    transform: translateY(20px);
}

@media (max-width: 768px) {
    .scroll-to-top {
        width: 40px !important;
        height: 40px !important;
        bottom: 80px !important;
        right: 20px !important;
    }
}
</style>
