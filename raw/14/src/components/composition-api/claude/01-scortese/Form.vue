<script setup>
import { ref } from 'vue';

const email = ref('');
const weTransferEmail = ref('');
const topic = ref('');
const version = ref('');
const shortDescription = ref('');
const detailedDescription = ref('');
const attachments = ref([]);

const topics = [
    'Technical Issue',
    'Account Problem',
    'Payment Issue',
    'Feature Request',
    'Other'
];

const versions = [
    'Web Version',
    'iOS App',
    'Android App',
    'Desktop App'
];

const handleFileChange = (event) => {
    attachments.value = Array.from(event.target.files);
};

const handleSubmit = () => {
    const formData = {
        email: email.value,
        weTransferEmail: weTransferEmail.value,
        topic: topic.value,
        version: version.value,
        shortDescription: shortDescription.value,
        detailedDescription: detailedDescription.value,
        attachments: attachments.value
    };

    console.log('Form submitted:', formData);
    alert('Form submitted successfully!');
};
</script>

<template>
    <div class="container">
        <header class="header">
            <div class="logo">we</div>
            <a href="#" class="about-link">About us</a>
        </header>

        <div class="help-center">
            <h1>Help Center</h1>

            <form @submit.prevent="handleSubmit" class="form">
                <div class="form-group">
                    <label for="email">Your email address</label>
                    <input type="email" id="email" v-model="email" required />
                </div>

                <div class="form-group">
                    <label for="wetransfer-email">WeTransfer account email</label>
                    <input type="email" id="wetransfer-email" v-model="weTransferEmail" required />
                    <p class="help-text">
                        Please provide the email address associated with your WeTransfer account.
                        This will enable us to speed up the process of locating your account.
                    </p>
                </div>

                <div class="form-group">
                    <label for="topic">Please select a topic</label>
                    <select id="topic" v-model="topic" required>
                        <option value="" disabled selected>-</option>
                        <option v-for="t in topics" :key="t" :value="t">{{ t }}</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="version">Which version of WeTransfer are you using?</label>
                    <select id="version" v-model="version" required>
                        <option value="" disabled selected>-</option>
                        <option v-for="v in versions" :key="v" :value="v">{{ v }}</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="short-desc">Short description of your issue (max. 10 words)</label>
                    <input type="text" id="short-desc" v-model="shortDescription" maxlength="100" required />
                </div>

                <div class="form-group">
                    <label for="detailed-desc">
                        Please explain your issue or question in detail. Don't forget to add attachments!
                    </label>
                    <textarea id="detailed-desc" v-model="detailedDescription" rows="6"
                        placeholder="If you're reporting an error message, please paste it here." required></textarea>
                </div>

                <div class="form-group">
                    <label for="attachments">Attachments</label>
                    <div class="file-input">
                        <input type="file" id="attachments" @change="handleFileChange" multiple hidden />
                        <label for="attachments" class="file-label">
                            <span class="file-link">Add file</span> or drop files here
                        </label>
                    </div>
                    <div v-if="attachments.length > 0" class="file-list">
                        <p v-for="(file, index) in attachments" :key="index" class="file-name">
                            {{ file.name }}
                        </p>
                    </div>
                </div>

                <button type="submit" class="submit-btn">Submit</button>
            </form>
        </div>

        <div class="top-right-links">
            <a href="#" class="link">Contact Support</a>
            <a href="#" class="link">🔍 When can we help you with?</a>
        </div>
    </div>
</template>

<style scoped>
* {
    box-sizing: border-box;
}

.container {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
    background-color: #fff;
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 40px;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    background-color: #000;
    color: #fff;
    padding: 8px 16px;
    border-radius: 4px;
}

.about-link {
    color: #000;
    text-decoration: none;
    font-size: 14px;
}

.about-link:hover {
    text-decoration: underline;
}

.help-center {
    max-width: 600px;
    margin: 0 auto;
}

h1 {
    text-align: center;
    font-size: 28px;
    margin-bottom: 40px;
    font-weight: 600;
}

.form {
    display: flex;
    flex-direction: column;
    gap: 24px;
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

label {
    font-size: 14px;
    font-weight: 500;
    color: #333;
}

input[type="email"],
input[type="text"],
select,
textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 14px;
    font-family: inherit;
    transition: border-color 0.2s;
}

input:focus,
select:focus,
textarea:focus {
    outline: none;
    border-color: #4a90e2;
}

select {
    appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg width='12' height='8' viewBox='0 0 12 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M1 1L6 6L11 1' stroke='%23333' stroke-width='2' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 12px center;
    padding-right: 40px;
}

textarea {
    resize: vertical;
    min-height: 120px;
}

.help-text {
    font-size: 12px;
    color: #666;
    margin: 0;
    line-height: 1.5;
}

.file-input {
    border: 2px dashed #ccc;
    border-radius: 4px;
    padding: 30px;
    text-align: center;
    transition: border-color 0.2s;
}

.file-input:hover {
    border-color: #4a90e2;
}

.file-label {
    cursor: pointer;
    font-size: 14px;
    color: #666;
}

.file-link {
    color: #4a90e2;
    text-decoration: underline;
}

.file-list {
    margin-top: 12px;
}

.file-name {
    font-size: 13px;
    color: #333;
    margin: 4px 0;
}

.submit-btn {
    align-self: flex-start;
    padding: 12px 32px;
    background-color: #fff;
    color: #000;
    border: 2px solid #000;
    border-radius: 24px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
}

.submit-btn:hover {
    background-color: #000;
    color: #fff;
}

.top-right-links {
    position: fixed;
    top: 20px;
    right: 20px;
    display: flex;
    gap: 20px;
    font-size: 13px;
}

.link {
    color: #000;
    text-decoration: none;
}

.link:hover {
    text-decoration: underline;
}

@media (max-width: 768px) {
    .top-right-links {
        position: static;
        margin-top: 40px;
        justify-content: center;
    }
}
</style>