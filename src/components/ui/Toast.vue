<template>
    <Transition name="toast">
        <div v-if="visible" class="toast-container">
            <div class="toast-content">
                <div class="toast-icon">
                    <div class="icon-ring"></div>
                    <i class="fas fa-check text-[10px] text-black"></i>
                </div>
                <div class="toast-text">
                    <span class="status text-[9px]">Inventory Update</span>
                    <h4 class="msg text-sm font-serif italic text-white/90">Curated piece added to Acquisitions</h4>
                </div>
            </div>
            <!-- Progress Bar -->
            <div class="progress-bar">
                <div class="progress-fill"></div>
            </div>
        </div>
    </Transition>
</template>

<script setup>
defineProps({
    visible: Boolean
})
</script>

<style scoped>
.toast-container {
    position: fixed;
    top: 100px;
    right: 40px;
    z-index: 5000;
    background: rgba(10, 10, 10, 0.95);
    backdrop-filter: blur(20px);
    border: 1px solid rgba(212, 175, 55, 0.3);
    padding: 20px 30px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6);
    min-width: 320px;
    overflow: hidden;
}

.toast-content {
    display: flex;
    align-items: center;
    gap: 25px;
}

.toast-icon {
    position: relative;
    width: 32px;
    height: 32px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--primary);
    border-radius: 50%;
}

.icon-ring {
    position: absolute;
    inset: -4px;
    border: 1px solid rgba(212, 175, 55, 0.2);
    border-radius: 50%;
    animation: pulse 2s infinite;
}

.toast-text {
    display: flex;
    flex-direction: column;
    gap: 4px;
}

.status {
    text-transform: uppercase;
    letter-spacing: 0.4em;
    color: var(--primary);
    opacity: 0.8;
}

.msg {
    letter-spacing: 0.05em;
}

.progress-bar {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 2px;
    background: rgba(255, 255, 255, 0.05);
}

.progress-fill {
    height: 100%;
    background: var(--primary);
    width: 100%;
    animation: progress 3s linear forwards;
}

/* Animations */
.toast-enter-active,
.toast-leave-active {
    transition: all 0.8s cubic-bezier(0.23, 1, 0.32, 1);
}

.toast-enter-from,
.toast-leave-to {
    opacity: 0;
    transform: translate(-50%, -30%) scale(0.9);
}

@keyframes progress {
    from {
        width: 100%;
    }

    to {
        width: 0%;
    }
}

@keyframes pulse {
    0% {
        transform: scale(1);
        opacity: 0.5;
    }

    50% {
        transform: scale(1.3);
        opacity: 0;
    }

    100% {
        transform: scale(1);
        opacity: 0.5;
    }
}
</style>
