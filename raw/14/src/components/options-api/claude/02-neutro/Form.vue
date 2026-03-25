<template>
    <div class="help-center-container">
        <header class="header">
            <div class="logo">
                <span class="logo-text">we</span>
                <span class="about-link">About us</span>
            </div>
            <h1 class="title">Help Center</h1>
            <div class="header-right">
                <a href="#" class="contact-link">Contact Support</a>
                <div class="search-box">
                    <span class="search-icon">🔍</span>
                    <input type="text" placeholder="What can we help you with?" class="search-input">
                </div>
            </div>
        </header>

        <main class="form-container">
            <form @submit.prevent="handleSubmit" class="support-form">
                <!-- Email Field -->
                <div class="form-group">
                    <label for="email">Your email address</label>
                    <input type="email" id="email" v-model="formData.email" required class="form-input">
                </div>

                <!-- WeTransfer Account Email -->
                <div class="form-group">
                    <label for="weTransferEmail">WeTransfer account email</label>
                    <input type="email" id="weTransferEmail" v-model="formData.weTransferEmail" required
                        class="form-input">
                    <p class="helper-text">
                        Please provide the email address associated with your WeTransfer account.
                        This will enable us to speed up the process of locating your account.
                    </p>
                </div>

                <!-- Topic Selection -->
                <div class="form-group">
                    <label for="topic">Please select a topic</label>
                    <select id="topic" v-model="formData.topic" required class="form-select">
                        <option value="" disabled>-</option>
                        <option value="account">Account Issues</option>
                        <option value="transfer">Transfer Problems</option>
                        <option value="payment">Payment & Billing</option>
                        <option value="technical">Technical Support</option>
                        <option value="other">Other</option>
                    </select>
                </div>

                <!-- Version Selection -->
                <div class="form-group">
                    <label for="version">Which version of WeTransfer are you using?</label>
                    <select id="version" v-model="formData.version" required class="form-select">
                        <option value="" disabled>-</option>
                        <option value="web">Web Version</option>
                        <option value="desktop">Desktop App</option>
                        <option value="mobile-ios">Mobile - iOS</option>
                        <option value="mobile-android">Mobile - Android</option>
                    </select>
                </div>

                <!-- Short Description -->
                <div class="form-group">
                    <label for="description">Short description of your issue (max. 10 words)</label>
                    <input type="text" id="description" v-model="formData.description" required class="form-input">
                </div>

                <!-- Detailed Explanation -->
                <div class="form-group">
                    <label for="details">
                        Please explain your issue or question in detail. Don't forget to add attachments!
                    </label>
                    <textarea id="details" v-model="formData.details" rows="6" required class="form-textarea"
                        placeholder="If you're reporting an error message, please paste it here."></textarea>
                </div>

                <!-- Attachments -->
                <div class="form-group">
                    <label>Attachments</label>
                    <div class="file-upload-area" @click="triggerFileInput">
                        <input type="file" ref="fileInput" @change="handleFileChange" multiple hidden>
                        <p class="upload-text">
                            <span class="link-text">Add file</span> or drop files here
                        </p>
                    </div>
                    <div v-if="selectedFiles.length > 0" class="file-list">
                        <div v-for="(file, index) in selectedFiles" :key="index" class="file-item">
                            <span>{{ file.name }}</span>
                            <button type="button" @click="removeFile(index)" class="remove-btn">
                                ✕
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Submit Button -->
                <div class="form-actions">
                    <button type="submit" class="submit-btn">Submit</button>
                </div>
            </form>
        </main>
    </div>
</template>

<script>
export default {
    name: 'HelpCenterForm',
    data() {
        return {
            formData: {
                email: '',
                weTransferEmail: '',
                topic: '',
                version: '',
                description: '',
                details: ''
            },
            selectedFiles: []
        }
    },
    methods: {
        handleSubmit() {
            // Validazione lunghezza descrizione (max 10 parole)
            const wordCount = this.formData.description.trim().split(/\s+/).length;
            if (wordCount > 10) {
                alert('The description must not exceed 10 words.');
                return;
            }

            // Raccolta dati del form
            const submissionData = {
                ...this.formData,
                files: this.selectedFiles.map(f => f.name)
            };

            console.log('Form submitted:', submissionData);
            alert('Form submitted successfully!');

            // Reset del form dopo l'invio
            this.resetForm();
        },

        triggerFileInput() {
            this.$refs.fileInput.click();
        },

        handleFileChange(event) {
            const files = Array.from(event.target.files);
            this.selectedFiles.push(...files);
        },

        removeFile(index) {
            this.selectedFiles.splice(index, 1);
        },

        resetForm() {
            this.formData = {
                email: '',
                weTransferEmail: '',
                topic: '',
                version: '',
                description: '',
                details: ''
            };
            this.selectedFiles = [];
            this.$refs.fileInput.value = '';
        }
    }
}
</script>

<style scoped>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.help-center-container {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
    background-color: #f5f5f5;
    min-height: 100vh;
}

.header {
    background-color: white;
    padding: 20px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid #e0e0e0;
}

.logo {
    display: flex;
    align-items: center;
    gap: 20px;
}

.logo-text {
    font-size: 24px;
    font-weight: bold;
}

.about-link {
    color: #666;
    font-size: 14px;
    text-decoration: none;
    cursor: pointer;
}

.title {
    font-size: 24px;
    font-weight: 600;
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
}

.header-right {
    display: flex;
    align-items: center;
    gap: 20px;
}

.contact-link {
    color: #333;
    text-decoration: none;
    font-size: 14px;
}

.search-box {
    display: flex;
    align-items: center;
    gap: 8px;
    border: 1px solid #ddd;
    border-radius: 4px;
    padding: 6px 12px;
    background-color: white;
}

.search-icon {
    font-size: 16px;
}

.search-input {
    border: none;
    outline: none;
    font-size: 14px;
    width: 200px;
}

.form-container {
    max-width: 600px;
    margin: 40px auto;
    padding: 0 20px;
}

.support-form {
    background-color: white;
    padding: 40px;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.form-group {
    margin-bottom: 24px;
}

label {
    display: block;
    margin-bottom: 8px;
    font-size: 14px;
    font-weight: 500;
    color: #333;
}

.form-input,
.form-select,
.form-textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 14px;
    font-family: inherit;
    transition: border-color 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
    outline: none;
    border-color: #409eff;
}

.form-select {
    cursor: pointer;
    appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23333' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 12px center;
    padding-right: 36px;
}

.form-textarea {
    resize: vertical;
    min-height: 120px;
}

.helper-text {
    margin-top: 6px;
    font-size: 12px;
    color: #666;
    line-height: 1.5;
}

.file-upload-area {
    border: 2px dashed #ddd;
    border-radius: 4px;
    padding: 30px;
    text-align: center;
    cursor: pointer;
    transition: border-color 0.2s;
}

.file-upload-area:hover {
    border-color: #409eff;
}

.upload-text {
    font-size: 14px;
    color: #666;
}

.link-text {
    color: #409eff;
    text-decoration: underline;
    cursor: pointer;
}

.file-list {
    margin-top: 12px;
}

.file-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 12px;
    background-color: #f5f5f5;
    border-radius: 4px;
    margin-bottom: 8px;
    font-size: 14px;
}

.remove-btn {
    background: none;
    border: none;
    color: #999;
    font-size: 18px;
    cursor: pointer;
    padding: 0 8px;
    transition: color 0.2s;
}

.remove-btn:hover {
    color: #ff4444;
}

.form-actions {
    margin-top: 32px;
    text-align: left;
}

.submit-btn {
    padding: 12px 40px;
    background-color: #333;
    color: white;
    border: none;
    border-radius: 24px;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    transition: background-color 0.2s;
}

.submit-btn:hover {
    background-color: #555;
}
</style>