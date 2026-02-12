<template>
    <section id="contact">
        <div class="container">
            <div class="contact-grid">
                <div class="contact-info">
                    <span class="section-num">ASSISTANCE</span>
                    <h2>Inquire & <br>Experience</h2>
                    <p>Our concierge team is available for private appointments, bespoke commissions, and global
                        shipping inquiries.</p>

                    <div class="info-block">
                        <h4>Global Flagship</h4>
                        <p>12 Bruton Street, Mayfair<br>London W1J 6QA</p>
                    </div>

                    <div class="info-block">
                        <h4>Private Inquiries</h4>
                        <a href="mailto:concierge@materialbitch.com">concierge@materialbitch.com</a><br>
                        <a href="tel:+442079460000">+44 207 946 0000</a>
                    </div>

                    <div class="info-block">
                        <h4>Digital Presence</h4>
                        <p>Open 24/7 Globally</p>
                    </div>
                </div>

                <div class="contact-form">
                    <form id="inquiryForm" @submit.prevent="handleSubmit">
                        <div class="form-row">
                            <div class="form-group">
                                <label>Full Name</label>
                                <input type="text" class="form-control" placeholder="Dominic Saint" v-model="form.name">
                            </div>
                            <div class="form-group">
                                <label>Email Address</label>
                                <input type="email" class="form-control" placeholder="dominic@vogue.com"
                                    v-model="form.email">
                            </div>
                        </div>

                        <div class="form-row">
                            <div class="form-group">
                                <label>Collection Interest</label>
                                <select class="form-control" v-model="form.interest">
                                    <option>Fine Jewelry Collection</option>
                                    <option>The Bespoke Commission</option>
                                    <option>Restoration Services</option>
                                    <option>Press Inquiry</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Nature of Inquiry</label>
                                <input type="text" class="form-control" placeholder="Private Viewing"
                                    v-model="form.nature">
                            </div>
                        </div>

                        <div class="form-group message-group">
                            <label>Personal Message</label>
                            <textarea class="form-control" rows="4"
                                placeholder="How may we assist in your pursuit of brilliant excess?"
                                v-model="form.message"></textarea>
                        </div>

                        <button type="submit" class="btn submit-btn">Submit Inquiry</button>
                    </form>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
    name: '',
    email: '',
    interest: 'Fine Jewelry Collection',
    nature: '',
    message: ''
})

const handleSubmit = () => {
    console.log('Form submitted:', form.value)
    // Handle form submission
}
</script>

<style scoped>
#contact {
    background: var(--bg-dark);
    border-top: 1px solid rgba(255, 255, 255, 0.03);
    padding: 160px 0;
}

.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1.5fr;
    gap: 100px;
    align-items: flex-start;
}

.section-num {
    font-family: 'Outfit';
    font-weight: 200;
    font-size: 0.9rem;
    color: var(--primary);
    margin-bottom: 15px;
    display: block;
    letter-spacing: 0.2em;
}

.contact-info h2 {
    font-size: 4rem;
    margin-bottom: 50px;
}

.contact-info>p {
    margin-bottom: 60px;
    max-width: 400px;
}

.info-block {
    margin-bottom: 45px;
}

.info-block h4 {
    text-transform: uppercase;
    letter-spacing: 0.3em;
    font-size: 0.8rem;
    color: var(--primary);
    margin-bottom: 15px;
}

.info-block p,
.info-block a {
    font-size: 1.1rem;
    font-weight: 200;
    color: var(--text-muted);
}

.contact-form {
    background: var(--bg-accent);
    padding: 80px;
    border: 1px solid var(--border);
}

.form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    margin-bottom: 40px;
}

.form-group {
    position: relative;
}

.form-group label {
    display: block;
    text-transform: uppercase;
    letter-spacing: 0.2em;
    font-size: 0.65rem;
    margin-bottom: 10px;
    color: var(--primary-dark);
}

.form-control {
    width: 100%;
    background: transparent;
    border: none;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    color: #fff;
    padding: 10px 0;
    font-family: inherit;
    font-size: 0.9rem;
    transition: var(--transition);
}

.form-control:focus {
    outline: none;
    border-bottom-color: var(--primary);
}

select.form-control {
    background: var(--bg-accent);
}

.message-group {
    margin-bottom: 60px;
}

.submit-btn {
    width: 100%;
}

@media (max-width: 1024px) {
    .contact-grid {
        grid-template-columns: 1fr;
        gap: 60px;
        text-align: center;
    }

    .contact-info>p {
        margin: 0 auto 60px auto;
    }
}

@media (max-width: 768px) {
    #contact {
        padding: 60px 0;
    }

    .contact-info h2 {
        font-size: 2.4rem;
        margin-bottom: 30px;
    }

    .contact-info>p {
        margin-bottom: 40px;
    }

    .info-block {
        margin-bottom: 30px;
    }

    .form-row {
        grid-template-columns: 1fr;
        gap: 25px;
    }

    .contact-form {
        padding: 30px 20px !important;
    }

    .message-group {
        margin-bottom: 40px;
    }
}
</style>
