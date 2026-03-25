<script setup>
import { reactive, ref } from 'vue';

// Stato del form
const formData = reactive({
    username: '',
    email: '',
    message: ''
});

// Stati della UI
const isLoading = ref(false);
const feedback = ref(null);

const handleSubmit = async () => {
    isLoading.value = true;
    feedback.value = null;

    try {
        // Simulazione chiamata API
        await new Promise(resolve => setTimeout(resolve, 1500));

        console.log('Dati inviati:', formData);
        feedback.value = { type: 'success', text: 'Inviato con successo!' };

        // Reset form
        Object.assign(formData, { username: '', email: '', message: '' });
    } catch (error) {
        feedback.value = { type: 'error', text: 'Errore durante l\'invio.' };
    } finally {
        isLoading.value = false;
    }
};
</script>

<template>
    <div class="form-container">
        <form @submit.prevent="handleSubmit">
            <div>
                <label>Nome Utente:</label>
                <input v-model="formData.username" type="text" required placeholder="Inserisci il nome">
            </div>

            <div>
                <label>Email:</label>
                <input v-model="formData.email" type="email" required placeholder="email@esempio.com">
            </div>

            <div>
                <label>Messaggio:</label>
                <textarea v-model="formData.message" placeholder="Scrivi qui..."></textarea>
            </div>

            <button type="submit" :disabled="isLoading">
                {{ isLoading ? 'Invio in corso...' : 'Invia' }}
            </button>

            <p v-if="feedback" :class="feedback.type">{{ feedback.text }}</p>
        </form>
    </div>
</template>

<style scoped>
.form-container {
    max-width: 400px;
    margin: auto;
}

div {
    margin-bottom: 1rem;
}

label {
    display: block;
    font-weight: bold;
}

input,
textarea {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
}

button {
    padding: 10px 20px;
    cursor: pointer;
}

button:disabled {
    background: #ccc;
}

.success {
    color: green;
}

.error {
    color: red;
}
</style>