<template>
    <div class="app-container">
        <!-- Header -->
        <div class="header">
            <div class="logo">
                <div class="logo-icon">we</div>
                <span>About us</span>
            </div>
            <div class="header-links">
                <a href="#" class="header-link">Contact Support</a>
                <a href="#" class="header-link">🔍 When can we help you with?</a>
            </div>
        </div>

        <!-- Page Title -->
        <h1 class="page-title">Help Center</h1>

        <!-- Form Container -->
        <div class="form-container">
            <div @submit.prevent="handleSubmit">
                <!-- Email Address -->
                <div class="form-group">
                    <label class="form-label">Your email address</label>
                    <input type="email" class="form-input" v-model="formData.email" required>
                </div>

                <!-- WeTransfer Account Email -->
                <div class="form-group">
                    <label class="form-label">WeTransfer account email</label>
                    <input type="email" class="form-input" v-model="formData.accountEmail" required>
                    <span class="form-help">
                        Please provide the email address associated with your WeTransfer account.
                        This will enable us to speed up the process of locating your account.
                    </span>
                </div>

                <!-- Topic Selection -->
                <div class="form-group">
                    <label class="form-label">Please select a topic</label>
                    <select class="form-select" v-model="formData.topic" required>
                        <option value="">-</option>
                        <option value="account">Account Issues</option>
                        <option value="transfer">Transfer Problems</option>
                        <option value="billing">Billing & Subscription</option>
                        <option value="technical">Technical Support</option>
                        <option value="feature">Feature Request</option>
                        <option value="other">Other</option>
                    </select>
                </div>

                <!-- Version Selection -->
                <div class="form-group">
                    <label class="form-label">Which version of WeTransfer are you using?</label>
                    <select class="form-select" v-model="formData.version" required>
                        <option value="">-</option>
                        <option value="web">Web Version</option>
                        <option value="desktop">Desktop App</option>
                        <option value="mobile-ios">Mobile App (iOS)</option>
                        <option value="mobile-android">Mobile App (Android)</option>
                    </select>
                </div>

                <!-- Short Description -->
                <div class="form-group">
                    <label class="form-label">Short description of your issue (max. 10 words)</label>
                    <input type="text" class="form-input" v-model="formData.shortDescription" maxlength="100" required>
                </div>

                <!-- Detailed Description -->
                <div class="form-group">
                    <label class="form-label">
                        Please explain your issue or question in detail. Don't forget to add attachments!
                    </label>
                    <textarea class="form-textarea" v-model="formData.detailedDescription"
                        placeholder="If you're reporting an error message, please paste it here." required></textarea>
                </div>

                <!-- File Attachments -->
                <div class="form-group">
                    <label class="form-label">Attachments</label>
                    <div class="file-upload" @click="triggerFileInput" @dragover.prevent @drop.prevent="handleDrop">
                        <input type="file" ref="fileInput" @change="handleFileSelect" multiple style="display: none">
                        <p class="file-upload-text">
                            <a class="file-upload-link">Add file</a> or drop files here
                        </p>
                    </div>

                    <!-- File List -->
                    <div class="file-list" v-if="formData.files.length > 0">
                        <div class="file-item" v-for="(file, index) in formData.files" :key="index">
                            <span class="file-name">{{ file.name }} ({{ formatFileSize(file.size) }})</span>
                            <button type="button" class="file-remove" @click="removeFile(index)">
                                ×
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Submit Button -->
                <div class="submit-container">
                    <button type="button" @click="handleSubmit" class="submit-button">
                        Submit
                    </button>
                </div>

                <!-- Success Message -->
                <div v-if="submitted" class="success-message">
                    ✓ Your request has been submitted successfully! We'll get back to you soon.
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';

// Riferimento all'input file
const fileInput = ref(null);

// Stato del form con tutti i campi
const formData = ref({
    email: '',
    accountEmail: '',
    topic: '',
    version: '',
    shortDescription: '',
    detailedDescription: '',
    files: []
});

// Stato per mostrare il messaggio di conferma
const submitted = ref(false);

/**
 * Apre il selettore di file nativo del browser
 */
const triggerFileInput = () => {
    fileInput.value.click();
};

/**
 * Gestisce la selezione dei file tramite input
 * @param {Event} event - Evento di change dell'input file
 */
const handleFileSelect = (event) => {
    const files = Array.from(event.target.files);
    formData.value.files.push(...files);
};

/**
 * Gestisce il drop dei file nell'area di upload
 * @param {DragEvent} event - Evento di drop
 */
const handleDrop = (event) => {
    const files = Array.from(event.dataTransfer.files);
    formData.value.files.push(...files);
};

/**
 * Rimuove un file dalla lista
 * @param {number} index - Indice del file da rimuovere
 */
const removeFile = (index) => {
    formData.value.files.splice(index, 1);
};

/**
 * Formatta la dimensione del file in formato leggibile
 * @param {number} bytes - Dimensione in bytes
 * @returns {string} Dimensione formattata (es: "2.5 MB")
 */
const formatFileSize = (bytes) => {
    if (bytes === 0) return '0 Bytes';
    const k = 1024;
    const sizes = ['Bytes', 'KB', 'MB', 'GB'];
    const i = Math.floor(Math.log(bytes) / Math.log(k));
    return Math.round(bytes / Math.pow(k, i) * 100) / 100 + ' ' + sizes[i];
};

/**
 * Gestisce l'invio del form
 * Valida i dati, li invia (console.log per ora) e resetta il form
 */
const handleSubmit = () => {
    // Log dei dati del form (qui puoi fare la chiamata API)
    console.log('Form submitted:', formData.value);

    // Mostra il messaggio di conferma
    submitted.value = true;

    // Resetta il form dopo 3 secondi
    setTimeout(() => {
        formData.value = {
            email: '',
            accountEmail: '',
            topic: '',
            version: '',
            shortDescription: '',
            detailedDescription: '',
            files: []
        };
        submitted.value = false;
    }, 3000);
};
</script>

<style scoped>
* {
    box-sizing: border-box;
}

.app-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
    color: #333;
}

/* ========== HEADER ========== */
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 0;
    margin-bottom: 40px;
    border-bottom: 1px solid #e0e0e0;
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: bold;
    font-size: 24px;
}

.logo-icon {
    width: 40px;
    height: 40px;
    background: linear-gradient(135deg, #409eff, #0066cc);
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-weight: bold;
}

.header-links {
    display: flex;
    gap: 20px;
    align-items: center;
}

.header-link {
    color: #666;
    text-decoration: none;
    font-size: 14px;
    transition: color 0.2s;
}

.header-link:hover {
    color: #409eff;
}

/* ========== TITLE ========== */
.page-title {
    text-align: center;
    font-size: 32px;
    font-weight: 600;
    margin-bottom: 40px;
    color: #222;
}

/* ========== FORM CONTAINER ========== */
.form-container {
    background: white;
    border-radius: 12px;
    padding: 40px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

/* ========== FORM GROUPS ========== */
.form-group {
    margin-bottom: 28px;
}

.form-label {
    display: block;
    margin-bottom: 8px;
    font-weight: 500;
    color: #333;
    font-size: 14px;
}

.form-help {
    display: block;
    margin-top: 6px;
    font-size: 13px;
    color: #666;
    line-height: 1.4;
}

/* ========== INPUT FIELDS ========== */
.form-input,
.form-select,
.form-textarea {
    width: 100%;
    padding: 12px 16px;
    border: 1px solid #d0d0d0;
    border-radius: 6px;
    font-size: 14px;
    font-family: inherit;
    transition: border-color 0.2s, box-shadow 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
    outline: none;
    border-color: #409eff;
    box-shadow: 0 0 0 3px rgba(64, 158, 255, 0.1);
}

.form-select {
    appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23333' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 12px center;
    padding-right: 40px;
    cursor: pointer;
}

.form-textarea {
    min-height: 150px;
    resize: vertical;
}

/* ========== FILE UPLOAD ========== */
.file-upload {
    border: 2px dashed #d0d0d0;
    border-radius: 6px;
    padding: 30px;
    text-align: center;
    cursor: pointer;
    transition: border-color 0.2s, background-color 0.2s;
}

.file-upload:hover {
    border-color: #409eff;
    background-color: #f7fbff;
}

.file-upload-text {
    color: #666;
    font-size: 14px;
    margin: 0;
}

.file-upload-link {
    color: #409eff;
    text-decoration: none;
    font-weight: 500;
    cursor: pointer;
}

.file-list {
    margin-top: 12px;
}

.file-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px;
    background-color: #f5f5f5;
    border-radius: 6px;
    margin-top: 8px;
}

.file-name {
    font-size: 13px;
    color: #333;
}

.file-remove {
    background: none;
    border: none;
    color: #ff4444;
    cursor: pointer;
    font-size: 18px;
    padding: 0 5px;
    transition: color 0.2s;
}

.file-remove:hover {
    color: #cc0000;
}

/* ========== SUBMIT BUTTON ========== */
.submit-container {
    margin-top: 40px;
    text-align: center;
}

.submit-button {
    background-color: #409eff;
    color: white;
    border: none;
    border-radius: 25px;
    padding: 14px 50px;
    font-size: 16px;
    font-weight: 500;
    cursor: pointer;
    transition: background-color 0.2s, transform 0.1s;
}

.submit-button:hover {
    background-color: #3a8ee6;
}

.submit-button:active {
    transform: scale(0.98);
}

.submit-button:disabled {
    background-color: #cccccc;
    cursor: not-allowed;
}

/* ========== SUCCESS MESSAGE ========== */
.success-message {
    background-color: #f0f9ff;
    border: 1px solid #409eff;
    border-radius: 8px;
    padding: 20px;
    text-align: center;
    color: #409eff;
    font-weight: 500;
    margin-top: 20px;
}

/* ========== RESPONSIVE ========== */
@media (max-width: 768px) {
    .form-container {
        padding: 24px;
    }

    .page-title {
        font-size: 24px;
    }

    .header {
        flex-direction: column;
        gap: 15px;
    }

    .header-links {
        flex-direction: column;
        gap: 10px;
    }
}
</style>