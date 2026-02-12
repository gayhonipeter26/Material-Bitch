<template>
    <nav id="navbar" :class="{ scrolled: isScrolled }">
        <div class="container">
            <a href="#" class="logo brand-font">Material Bitch</a>

            <ul class="nav-links" :class="{ active: mobileMenuOpen }">
                <li><a href="#hero" @click="closeMenu">Home</a></li>
                <li><a href="#collections" @click="closeMenu">Fine Jewelry</a></li>
                <li><a href="#bespoke" @click="closeMenu">Bespoke</a></li>
                <li><a href="#stories" @click="closeMenu">Editorial</a></li>
                <li><a href="#club" @click="closeMenu">The Club</a></li>
                <li><a href="#contact" @click="closeMenu">Contact</a></li>
            </ul>

            <div class="nav-icons-wrapper">
                <div class="nav-icons" v-if="!mobileMenuOpen">
                    <div class="icon-group">
                        <button aria-label="Search Collections" class="lux-icon-btn" @click="$emit('open-search')">
                            <i class="fas fa-search"></i>
                        </button>
                        <button aria-label="Client Account" class="lux-icon-btn" @click="$emit('open-auth')">
                            <i class="far fa-user"></i>
                        </button>
                    </div>

                    <div class="nav-divider"></div>

                    <div class="cart-icon-wrapper" role="button" aria-label="Open Shopping Bag"
                        @click="$emit('open-cart')">
                        <div class="cart-icon-visual">
                            <i class="fas fa-shopping-bag"></i>
                            <span v-if="cartCount > 0" class="cart-count-premium">{{ cartCount }}</span>
                        </div>
                    </div>
                </div>

                <!-- This hamburger is now positioned after the nav-icons within the wrapper -->
                <div class="hamburger" :class="{ active: mobileMenuOpen }" @click="toggleMenu">
                    <span></span>
                    <span></span>
                    <span></span>
                </div>
            </div>

        </div>
    </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
    cartCount: {
        type: Number,
        default: 0
    }
})

defineEmits(['open-cart', 'toggle-menu', 'open-auth', 'open-search'])

const isScrolled = ref(false)
const mobileMenuOpen = ref(false)

const handleScroll = () => {
    isScrolled.value = window.scrollY > 50
}

const toggleMenu = () => {
    mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMenu = () => {
    mobileMenuOpen.value = false
}

onMounted(() => {
    window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
nav {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 1000;
    padding: 30px 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.03);
    transition: var(--transition);
}

nav.scrolled {
    padding: 15px 0;
    background: var(--glass);
    backdrop-filter: blur(15px);
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

nav .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 2.4rem;
    font-weight: 500;
    color: var(--primary);
    text-transform: uppercase;
}

.nav-links {
    display: flex;
    gap: 35px;
}

.nav-icons-wrapper {
    display: flex;
    align-items: center;
    gap: 15px;
}

.hamburger {
    display: none;
    flex-direction: column;
    gap: 5px;
    cursor: pointer;
    z-index: 2000;
}

.hamburger span {
    display: block;
    width: 20px;
    height: 1px;
    background: var(--text-light);
    transition: var(--transition);
}

.hamburger.active span:nth-child(1) {
    transform: translateY(7px) rotate(45deg);
}

.hamburger.active span:nth-child(2) {
    opacity: 0;
}

.hamburger.active span:nth-child(3) {
    transform: translateY(-7px) rotate(-45deg);
}

.nav-links a {
    font-weight: 200;
    letter-spacing: 0.25em;
    font-size: 0.8rem;
    text-transform: uppercase;
    position: relative;
    padding: 10px 0;
}

.nav-links a::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 1px;
    background: var(--primary);
    transition: var(--transition);
}

.nav-links a:hover::after {
    width: 100%;
}

.nav-icons {
    display: flex;
    align-items: center;
    gap: 25px;
}

.icon-group {
    display: flex;
    gap: 20px;
}

.lux-icon-btn {
    background: none;
    border: none;
    color: rgba(255, 255, 255, 0.4);
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
    padding: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.lux-icon-btn:hover {
    color: var(--primary);
    transform: translateY(-2px);
}

.nav-divider {
    width: 1px;
    height: 20px;
    background: rgba(212, 175, 55, 0.15);
}

.cart-icon-wrapper {
    cursor: pointer;
    padding: 10px;
    transition: all 0.4s;
}

.cart-icon-visual {
    position: relative;
    font-size: 1.1rem;
    color: white;
}

.cart-icon-wrapper:hover .cart-icon-visual {
    color: var(--primary);
}

.cart-count-premium {
    position: absolute;
    top: -8px;
    right: -12px;
    font-size: 8px;
    background: var(--primary);
    color: black;
    width: 16px;
    height: 16px;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    font-weight: 600;
    box-shadow: 0 4px 10px rgba(212, 175, 55, 0.3);
    border: 2px solid var(--bg-dark);
}

@media (max-width: 768px) {
    nav {
        padding: 8px 0;
    }

    .logo {
        font-size: 1.1rem;
    }

    .nav-icons {
        gap: 8px;
    }

    .lux-icon-btn {
        padding: 4px;
        font-size: 0.9rem;
    }

    .cart-icon-visual {
        font-size: 1rem;
    }

    .nav-divider {
        display: none;
    }

    .nav-icons {
        gap: 10px;
    }

    .lux-icon-btn {
        padding: 5px;
    }

    .hamburger {
        display: flex;
    }

    .nav-links {
        position: fixed;
        top: 0;
        right: -100%;
        width: 100%;
        height: 100vh;
        background: rgba(5, 5, 5, 0.98);
        backdrop-filter: blur(25px);
        flex-direction: column;
        justify-content: center;
        align-items: center;
        transition: 0.8s cubic-bezier(0.77, 0, 0.175, 1);
        font-size: 1.2rem;
        z-index: 1500;
        gap: 40px;
    }

    .nav-links a {
        font-size: 1.2rem;
        letter-spacing: 0.4em;
    }

    .nav-links.active {
        right: 0;
    }
}
</style>
