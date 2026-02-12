<template>
    <section id="club">
        <div class="container club-content">
            <div class="club-text">
                <span class="section-num">MEMBERSHIP</span>
                <h2 class="brand-font">Join The Unapologetic</h2>
                <p>Become a part of the internal circle. Receive priority access to new drops, archive sales, and
                    private exhibition invitations.</p>

                <ul class="benefits-list">
                    <li>
                        <i class="fas fa-star"></i>
                        <span>First-look priority on All Drops</span>
                    </li>
                    <li>
                        <i class="fas fa-star"></i>
                        <span>Quarterly Print Journal "Material"</span>
                    </li>
                    <li>
                        <i class="fas fa-star"></i>
                        <span>Member-only Archive Access</span>
                    </li>
                </ul>

                <form class="club-form" @submit.prevent="handleSubmit">
                    <div class="form-group">
                        <input type="email" id="club-email" class="form-control" placeholder="YOUR EMAIL ADDRESS"
                            v-model="email">
                    </div>
                    <button type="submit" class="btn" aria-label="Apply for The Club Membership">
                        Apply Now
                    </button>
                </form>
            </div>
            <div class="club-image">
                <img src="https://images.unsplash.com/photo-1610492421943-24bc68846995?w=1600&q=80"
                    alt="Exclusive Membership Rewards" class="main-membership-img" loading="lazy">
            </div>
        </div>
    </section>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('')

const handleSubmit = () => {
    console.log('Club application submitted:', email.value)
    // Handle form submission
}
</script>

<style scoped>
#club {
    background: #000;
    padding: 160px 0;
}

.club-content {
    display: flex;
    align-items: center;
    gap: 120px;
}

.club-text {
    flex: 0 0 45%;
}

.section-num {
    font-family: 'Outfit';
    font-weight: 200;
    font-size: 0.8rem;
    color: var(--primary);
    margin-bottom: 20px;
    display: block;
    letter-spacing: 0.4em;
}

.club-text h2 {
    font-size: clamp(3rem, 6vw, 5.5rem);
    margin-bottom: 30px;
    line-height: 1.1;
}

.club-text>p {
    color: var(--text-muted);
    font-size: 1.1rem;
    margin-bottom: 50px;
    font-weight: 300;
    line-height: 1.8;
}

.benefits-list {
    margin-bottom: 60px;
}

.benefits-list li {
    margin-bottom: 20px;
    display: flex;
    align-items: center;
    gap: 20px;
}

.benefits-list span {
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.2em;
    font-weight: 300;
    color: #fff;
}

.benefits-list i {
    color: var(--primary);
    font-size: 0.6rem;
}

.club-form {
    display: flex;
    gap: 20px;
    margin-top: 20px;
}

.form-group {
    flex: 1;
    position: relative;
}

.form-control {
    width: 100%;
    background: transparent;
    border: none;
    border-bottom: 1px solid rgba(212, 175, 55, 0.2);
    color: #fff;
    padding: 15px 0;
    font-family: inherit;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    transition: var(--transition);
}

.form-control:focus {
    outline: none;
    border-bottom-color: var(--primary);
}

.club-form .btn {
    padding: 15px 50px;
    font-size: 0.7rem;
    letter-spacing: 0.3em;
}

.club-image {
    flex: 1;
    min-height: 750px;
    overflow: hidden;
    position: relative;
    border: 1px solid rgba(212, 175, 55, 0.2);
    box-shadow: 0 0 50px rgba(0, 0, 0, 0.5);
}

.main-membership-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    opacity: 1 !important;
    display: block !important;
    transition: transform 15s ease;
}

.club-image:hover .main-membership-img {
    transform: scale(1.1);
}

@media (max-width: 1200px) {
    .club-content {
        gap: 60px;
    }
}

@media (max-width: 992px) {
    .club-content {
        flex-direction: column-reverse;
        text-align: center;
    }

    .club-text {
        flex: 1;
        width: 100%;
    }

    .benefits-list li {
        justify-content: center;
    }

    .club-image {
        height: 450px;
        width: 100%;
    }
}

@media (max-width: 768px) {
    #club {
        padding: 60px 0;
    }

    .club-text h2 {
        margin-bottom: 20px;
    }

    .club-text>p {
        margin-bottom: 30px;
    }

    .benefits-list {
        margin-bottom: 40px;
    }

    .club-form {
        flex-direction: column;
        gap: 20px;
    }

    .club-form .btn {
        width: 100%;
    }
}
</style>
