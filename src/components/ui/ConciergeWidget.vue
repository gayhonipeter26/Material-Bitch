<template>
    <div>
        <div id="concierge-btn" role="button" aria-label="Open Private Concierge Chat" @click="toggleWidget">
            <i class="fas fa-comment-dots"></i>
        </div>

        <div class="concierge-widget" :class="{ open: isOpen }" id="conciergeWidget">
            <div class="concierge-header">
                <div class="concierge-avatar">
                    <i class="fas fa-crown"></i>
                </div>
                <div>
                    <h4>Private Concierge</h4>
                    <div class="status">
                        <span class="status-dot"></span>
                        Online now
                    </div>
                </div>
            </div>
            <div class="concierge-messages" id="conciergeMsgs" ref="messagesContainer">
                <div class="msg bot">
                    Greetings. I am your personal guide to the Material Bitch collections. How may I assist your pursuit
                    of brilliance today?
                </div>
                <div v-for="(msg, index) in messages" :key="index" :class="['msg', msg.type]">
                    {{ msg.text }}
                </div>
            </div>
            <div class="concierge-input">
                <label for="concierge-msg-input" class="sr-only">Type your message</label>
                <input type="text" id="concierge-msg-input" placeholder="Type your message..." v-model="currentMessage"
                    @keyup.enter="sendMessage">
                <i class="fas fa-paper-plane" role="button" aria-label="Send Message" @click="sendMessage"></i>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const isOpen = ref(false)
const currentMessage = ref('')
const messages = ref([])

const toggleWidget = () => {
    isOpen.value = !isOpen.value
}

const sendMessage = () => {
    if (currentMessage.value.trim()) {
        messages.value.push({
            type: 'user',
            text: currentMessage.value
        })
        currentMessage.value = ''
    }
}
</script>

<style scoped>
#concierge-btn {
    position: fixed;
    bottom: 40px;
    right: 40px;
    width: 60px;
    height: 60px;
    background: var(--primary);
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 900;
    box-shadow: 0 10px 30px rgba(212, 175, 55, 0.4);
    animation: float 4s ease-in-out infinite;
    cursor: pointer;
}

#concierge-btn i {
    color: #000;
    font-size: 1.2rem;
}

@keyframes float {

    0%,
    100% {
        transform: translateY(0);
    }

    50% {
        transform: translateY(-15px);
    }
}

.concierge-widget {
    position: fixed;
    bottom: 110px;
    right: 40px;
    width: 380px;
    height: 500px;
    background: var(--bg-card);
    border: 1px solid var(--border);
    z-index: 2500;
    display: flex;
    flex-direction: column;
    transform: translateY(20px);
    opacity: 0;
    visibility: hidden;
    transition: var(--transition);
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
}

.concierge-widget.open {
    transform: translateY(0);
    opacity: 1;
    visibility: visible;
}

.concierge-header {
    padding: 30px;
    background: var(--bg-accent);
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    display: flex;
    align-items: center;
    gap: 15px;
}

.concierge-avatar {
    width: 45px;
    height: 45px;
    border-radius: 50%;
    background: var(--primary);
    display: flex;
    justify-content: center;
    align-items: center;
    color: #000;
}

.concierge-header h4 {
    font-size: 0.9rem;
    margin: 0;
}

.status {
    font-size: 0.65rem;
    color: var(--primary);
    display: flex;
    align-items: center;
    gap: 5px;
}

.status-dot {
    width: 6px;
    height: 6px;
    background: #00ff00;
    border-radius: 50%;
}

.concierge-messages {
    flex: 1;
    padding: 30px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.msg {
    max-width: 80%;
    padding: 15px;
    font-size: 0.85rem;
    line-height: 1.4;
}

.msg.bot {
    background: rgba(255, 255, 255, 0.03);
    align-self: flex-start;
    border-left: 2px solid var(--primary);
}

.msg.user {
    background: var(--primary);
    color: #000;
    align-self: flex-end;
}

.concierge-input {
    padding: 20px 30px;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
    display: flex;
    gap: 15px;
}

.sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border-width: 0;
}

.concierge-input input {
    background: transparent;
    border: none;
    color: #fff;
    flex: 1;
    outline: none;
    font-size: 0.8rem;
}

.concierge-input i {
    color: var(--primary);
    cursor: pointer;
}

@media (max-width: 768px) {
    #concierge-btn {
        width: 45px;
        height: 45px;
        bottom: 20px;
        right: 20px;
    }

    #concierge-btn i {
        font-size: 1rem;
    }

    .concierge-widget {
        width: 90% !important;
        right: 5% !important;
        bottom: 75px !important;
    }
}
</style>
