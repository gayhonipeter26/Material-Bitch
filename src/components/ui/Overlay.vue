<template>
    <div class="overlay" :class="{ visible: visible }" @click="$emit('click')"></div>
</template>

<script setup>
defineProps({
    visible: Boolean
})

defineEmits(['click'])
</script>

<style scoped>
.overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.85);
    z-index: 1500;
    opacity: 0;
    visibility: hidden;
    transition: 0.6s;
}

.overlay.visible {
    opacity: 1;
    visibility: visible;
}
</style>
