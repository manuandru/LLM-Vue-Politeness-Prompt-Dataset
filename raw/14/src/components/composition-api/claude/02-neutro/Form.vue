<script setup>
import { ref } from 'vue'

// Dati del form
const email = ref('')
const weTransferEmail = ref('')
const topic = ref('')
const version = ref('')
const shortDescription = ref('')
const detailedDescription = ref('')
const attachments = ref([])

// Opzioni per i dropdown
const topics = [
    'Account issues',
    'Payment problems',
    'Technical support',
    'Feature request',
    'Other'
]

const versions = [
    'Web version',
    'iOS App',
    'Android App',
    'Desktop App'
]

// Gestione file
const fileInput = ref(null)

const handleFileSelect = (event) => {
    const files = Array.from(event.target.files)
    attachments.value = [...attachments.value, ...files]
}

const removeFile = (index) => {
    attachments.value.splice(index, 1)
}

const triggerFileInput = () => {
    fileInput.value.click()
}

// Validazione e invio
const handleSubmit = () => {
    // Validazione base
    if (!email.value || !weTransferEmail.value || !topic.value || !version.value || !shortDescription.value) {
        alert('Please fill in all required fields')
        return
    }

    // Qui andresti a inviare i dati al backend
    console.log({
        email: email.value,
        weTransferEmail: weTransferEmail.value,
        topic: topic.value,
        version: version.value,
        shortDescription: shortDescription.value,
        detailedDescription: detailedDescription.value,
        attachments: attachments.value
    })

    alert('Form submitted successfully!')
}
</script>

<template>
    <div class="help-center">
        <header class="header">
            <div class="logo">
                <span class="we">we</span>
                <span class="about">About us</span>
            </div>
            <h1 class="title">Help Center</h1>
            <div class="header-actions">
                <a href="#" class="contact-link">Contact Support</a>
                <button class="search-btn">🔍</button>
                <span class="help-text">When can we help you with?</span>
            </div>
        </header>

        <form @submit.prevent="handleSubmit" class="form">
            <div class="form-group">
                <label for="email">Your email address</label>
                <input id="email" v-model="email" type="email" required />
            </div>

            <div class="form-group">
                <label for="wetransfer-email">WeTransfer account email</label>
                <input id="wetransfer-email" v-model="weTransferEmail" type="email" required />
                <p class="help-text">
                    Please provide the email address associated with your WeTransfer account.
                    This will enable us to speed up the process of locating your account.
                </p>
            </div>

            <div class="form-group">
                <label for="topic">Please select a topic</label>
                <select id="topic" v-model="topic" required>
                    <option value="" disabled>-</option>
                    <option v-for="t in topics" :key="t" :value="t">{{ t }}</option>
                </select>
            </div>

            <div class="form-group">
                <label for="version">Which version of WeTransfer are you using?</label>
                <select id="version" v-model="version" required>
                    <option value="" disabled>-</option>
                    <option v-for="v in versions" :key="v" :value="v">{{ v }}</option>
                </select>
            </div>

            <div class="form-group">
                <label for="short-description">Short description of your issue (max. 10 words)</label>
                <input id="short-description" v-model="shortDescription" type="text" maxlength="100" required />
            </div>

            <div class="form-group">
                <label for="detailed-description">
                    Please explain your issue or question in detail. Don't forget to add attachments!
                </label>
                <textarea id="detailed-description" v-model="detailedDescription" rows="6"
                    placeholder="If you're reporting an error message, please paste it here."></textarea>
            </div>

            <div class="form-group">
                <label>Attachments</label>
                <div class="attachments-area">
                    <input ref="fileInput" type="file" multiple @change="handleFileSelect" style="display: none" />

                    <div v-if="attachments.length > 0" class="file-list">
                        <div v-for="(file, index) in attachments" :key="index" class="file-item">
                            <span>{{ file.name }}</span>
                            <button type="button" @click="removeFile(index)" class="remove-btn">×</button>
                        </div>
                    </div>

                    <button type="button" @click="triggerFileInput" class="add-file-btn">
                        <span class="link">Add file</span> or drop files here
                    </button>
                </div>
            </div>

            <button type="submit" class="submit-btn">Submit</button>
        </form>
    </div>
</template>

<style scoped>
* {
    box-sizing: border-box;
}

.help-center {
    max-width: 960px;
    margin: 0 auto;
    padding: 20px;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 40px;
    padding-bottom: 20px;
    border-bottom: 1px solid #e0e0e0;
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
}

.we {
    font-size: 24px;
    font-weight: bold;
}

.about {
    font-size: 14px;
    color: #666;
}

.title {
    font-size: 24px;
    font-weight: 600;
    margin: 0;
}

.header-actions {
    display: flex;
    align-items: center;
    gap: 15px;
}

.contact-link {
    color: #0066cc;
    text-decoration: none;
    font-size: 14px;
}

.search-btn {
    background: none;
    border: none;
    font-size: 18px;
    cursor: pointer;
}

.help-text {
    font-size: 14px;
    color: #666;
}

.form {
    max-width: 600px;
    margin: 0 auto;
}

.form-group {
    margin-bottom: 30px;
}

.form-group label {
    display: block;
    margin-bottom: 8px;
    font-size: 14px;
    font-weight: 500;
    color: #333;
}

.form-group input[type="email"],
.form-group input[type="text"],
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 14px;
    font-family: inherit;
    transition: border-color 0.2s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    outline: none;
    border-color: #0066cc;
}

.form-group .help-text {
    margin-top: 8px;
    font-size: 13px;
    color: #666;
    line-height: 1.5;
}

.attachments-area {
    border: 2px dashed #ccc;
    border-radius: 4px;
    padding: 20px;
    text-align: center;
    background-color: #fafafa;
}

.file-list {
    margin-bottom: 15px;
}

.file-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 12px;
    background-color: white;
    border: 1px solid #e0e0e0;
    border-radius: 4px;
    margin-bottom: 8px;
    font-size: 14px;
}

.remove-btn {
    background: none;
    border: none;
    font-size: 24px;
    color: #999;
    cursor: pointer;
    padding: 0;
    width: 24px;
    height: 24px;
    line-height: 1;
}

.remove-btn:hover {
    color: #ff4444;
}

.add-file-btn {
    background: none;
    border: none;
    color: #666;
    cursor: pointer;
    font-size: 14px;
    padding: 10px;
}

.add-file-btn .link {
    color: #0066cc;
    text-decoration: underline;
}

.submit-btn {
    background-color: white;
    color: #333;
    border: 1px solid #333;
    border-radius: 25px;
    padding: 12px 40px;
    font-size: 16px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s;
    display: block;
    margin: 40px auto 0;
}

.submit-btn:hover {
    background-color: #333;
    color: white;
}

.submit-btn:active {
    transform: scale(0.98);
}

select {
    appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg width='12' height='8' viewBox='0 0 12 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M1 1L6 6L11 1' stroke='%23333' stroke-width='2' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 12px center;
    padding-right: 40px;
}
</style>