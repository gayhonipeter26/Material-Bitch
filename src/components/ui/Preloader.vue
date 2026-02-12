<template>
    <div id="preloader">
        <div class="loader-logo brand-font">Material Bitch</div>
        <div class="loader-bar">
            <div class="loader-progress"></div>
        </div>
    </div>
</template>

<style scoped>
#preloader {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: var(--bg-dark);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    z-index: 10000;
}

.loader-logo {
    font-size: 3rem;
    color: var(--primary);
    margin-bottom: 30px;
    animation: logoPulse 2s infinite ease-in-out;
}

.loader-bar {
    width: 250px;
    height: 1px;
    background: rgba(212, 175, 55, 0.1);
    position: relative;
    overflow: hidden;
}

.loader-progress {
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: var(--primary);
    animation: progressMove 2.5s infinite linear;
}

@keyframes logoPulse {

    0%,
    100% {
        opacity: 0.5;
        transform: scale(0.98);
    }

    50% {
        opacity: 1;
        transform: scale(1);
    }
}

@keyframes progressMove {
    0% {
        left: -100%;
    }

    50% {
        left: 0;
    }

    100% {
        left: 100%;
    }
}
</style>
