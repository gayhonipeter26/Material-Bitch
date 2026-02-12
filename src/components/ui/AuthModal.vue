<template>
    <Transition name="modal">
        <div v-if="visible" class="auth-modal-overlay" @click.self="$emit('close')">
            <div class="auth-modal">
                <button class="close-btn" @click="$emit('close')">&times;</button>

                <div class="auth-content">
                    <div class="mb-14 text-center">
                        <span class="text-[9px] uppercase tracking-[1em] text-primary block mb-6">Secure Login</span>
                        <div class="flex items-center justify-center gap-4">
                            <div class="w-8 h-[1px] bg-white/5"></div>
                            <div class="w-2 h-2 rounded-full border border-primary/40"></div>
                            <div class="w-8 h-[1px] bg-white/5"></div>
                        </div>
                    </div>

                    <div class="brand-font text-3xl text-primary mb-2 text-center">Material Bitch</div>
                    <h2 class="text-xl font-light text-white tracking-[0.2em] uppercase mb-8 text-center">The Inner
                        Circle</h2>
                    <p class="text-zinc-500 text-sm font-light text-center mb-10 leading-relaxed">
                        Access our private archives and receive priority notifications.
                    </p>

                    <div class="space-y-4">
                        <button class="auth-btn group">
                            <i class="fab fa-google text-lg"></i>
                            <span>Continue with Google</span>
                            <div class="hover-bg"></div>
                        </button>

                        <button class="auth-btn group">
                            <i class="fab fa-apple text-xl"></i>
                            <span>Continue with Apple</span>
                            <div class="hover-bg"></div>
                        </button>
                    </div>

                    <div class="mt-12 text-center">
                        <p class="text-[10px] text-zinc-600 uppercase tracking-widest leading-loose">
                            By continuing, you agree to the <br /> Terms of Service & Privacy Policy.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </Transition>
</template>

<script setup>
defineProps({
    visible: Boolean
})

defineEmits(['close'])
</script>

<style scoped>
.auth-modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.9);
    backdrop-filter: blur(10px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 3000;
}

.auth-modal {
    background: linear-gradient(135deg, rgba(20, 20, 20, 0.8) 0%, rgba(10, 10, 10, 0.9) 100%);
    backdrop-filter: blur(30px) saturate(180%);
    -webkit-backdrop-filter: blur(30px) saturate(180%);
    border: 1px solid rgba(212, 175, 55, 0.3);
    width: 90%;
    max-width: 450px;
    padding: 60px 40px;
    position: relative;
    box-shadow:
        0 40px 80px rgba(0, 0, 0, 0.8),
        inset 0 1px 0 rgba(255, 255, 255, 0.05);
}

.auth-modal::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(255, 255, 255, 0.05) 0%, transparent 40%);
    pointer-events: none;
}

.close-btn {
    position: absolute;
    top: 20px;
    right: 20px;
    background: none;
    border: none;
    color: #fff;
    font-size: 1.5rem;
    cursor: pointer;
    opacity: 0.5;
    transition: opacity 0.3s;
}

.close-btn:hover {
    opacity: 1;
}

.auth-btn {
    width: 100%;
    padding: 16px;
    background: transparent;
    border: 1px solid rgba(255, 255, 255, 0.05);
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 15px;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    position: relative;
    overflow: hidden;
    transition: all 0.5s;
}

.auth-btn .hover-bg {
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: white;
    transition: all 0.5s cubic-bezier(0.77, 0, 0.175, 1);
    z-index: -1;
}

.auth-btn:hover {
    color: #000;
    border-color: white;
}

.auth-btn:hover .hover-bg {
    left: 0;
}

.modal-enter-active,
.modal-leave-active {
    transition: all 0.6s cubic-bezier(0.23, 1, 0.32, 1);
}

.modal-enter-from,
.modal-leave-to {
    opacity: 0;
    transform: scale(0.95);
}

@media (max-width: 768px) {
    .auth-modal {
        padding: 40px 30px;
        width: 100% !important;
        height: 100vh !important;
        max-width: 100% !important;
        display: flex;
        flex-direction: column;
        justify-content: center;
        border: none;
        box-shadow: none;
    }

    .auth-btn {
        padding: 14px;
        font-size: 0.75rem;
    }
}
</style>
