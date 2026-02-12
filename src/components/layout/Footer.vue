<template>
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-about">
                    <div class="footer-logo brand-font">Material Bitch</div>
                    <p>Unapologetic. Excessive. Heirloom Quality. We don't make jewelry for the masses—we craft legacies
                        for the few who know their worth.</p>
                    <div class="social-icons">
                        <a href="#" aria-label="Follow us on Instagram"><i class="fab fa-instagram"></i></a>
                        <a href="#" aria-label="Follow us on Twitter"><i class="fab fa-twitter"></i></a>
                        <a href="#" aria-label="Follow us on TikTok"><i class="fab fa-tiktok"></i></a>
                    </div>
                </div>

                <div class="footer-links">
                    <h4>Boutique</h4>
                    <ul>
                        <li><a href="#">Rings & Bands</a></li>
                        <li><a href="#">Necklaces</a></li>
                        <li><a href="#">The Watch Vault</a></li>
                        <li><a href="#">Haute Horology</a></li>
                    </ul>
                </div>

                <div class="footer-links">
                    <h4>House Services</h4>
                    <ul>
                        <li><a href="#">Private Viewing</a></li>
                        <li><a href="#">Bespoke Design</a></li>
                        <li><a href="#">Restoration</a></li>
                        <li><a href="#">Resale Archive</a></li>
                    </ul>
                </div>

                <div class="footer-links">
                    <h4>Inquiries</h4>
                    <ul>
                        <li><a href="#">The Concierge</a></li>
                        <li><a href="#">Press Kit</a></li>
                        <li><a href="#">Sustainability Report</a></li>
                        <li><a href="#">Global Shipping</a></li>
                    </ul>
                </div>
            </div>

            <div class="footer-bottom">
                <div class="copyright">
                    &copy; 2026 Material Bitch International. All Rights Reserved.
                </div>
                <div class="payment-icons">
                    <i class="fab fa-cc-amex"></i>
                    <i class="fab fa-cc-visa"></i>
                    <i class="fab fa-cc-mastercard"></i>
                    <i class="fab fa-cc-apple-pay"></i>
                </div>
            </div>
        </div>
    </footer>
</template>

<style scoped>
footer {
    padding: 150px 0 60px;
    background: #050505;
}

.footer-grid {
    display: grid;
    grid-template-columns: 1.5fr 1fr 1fr 1fr;
    gap: 80px;
    margin-bottom: 100px;
}

.footer-logo {
    font-size: 3rem;
    color: var(--primary);
    margin-bottom: 30px;
}

.footer-about p {
    margin-bottom: 30px;
}

.social-icons {
    display: flex;
    gap: 20px;
    font-size: 1.2rem;
    color: var(--primary);
}

.footer-links h4 {
    text-transform: uppercase;
    letter-spacing: 0.2em;
    font-size: 0.9rem;
    margin-bottom: 35px;
    color: #fff;
}

.footer-links li {
    margin-bottom: 20px;
}

.footer-links a {
    color: var(--text-muted);
    font-weight: 200;
    font-size: 0.9rem;
}

.footer-links a:hover {
    color: var(--primary);
    padding-left: 10px;
}

.footer-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 60px;
    border-top: 1px solid rgba(255, 255, 255, 0.03);
}

.payment-icons {
    display: flex;
    gap: 25px;
    font-size: 1.4rem;
    color: rgba(255, 255, 255, 0.2);
}

@media (max-width: 768px) {
    footer {
        padding: 100px 0 40px;
    }

    .footer-grid {
        grid-template-columns: 1fr !important;
        gap: 40px;
        text-align: center;
    }

    .footer-about {
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .social-icons {
        justify-content: center;
    }

    .footer-bottom {
        flex-direction: column;
        gap: 20px;
        text-align: center;
    }
}
</style>
