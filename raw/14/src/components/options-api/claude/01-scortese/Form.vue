<template>
    <div class="help-center">
        <header class="header">
            <div class="logo">we</div>
            <nav>
                <a href="#" class="nav-link">About us</a>
                <a href="#" class="nav-link">Contact Support</a>
                <a href="#" class="search-link">🔍 When can we help you with?</a>
            </nav>
        </header>

        <h1 class="title">Help Center</h1>

        <form @submit.prevent="handleSubmit" class="form">
            <div class="form-group">
                <label for="email">Your email address</label>
                <input id="email" v-model="formData.email" type="email" required />
            </div>

            <div class="form-group">
                <label for="accountEmail">WeTransfer account email</label>
                <input id="accountEmail" v-model="formData.accountEmail" type="email" required />
                <p class="help-text">
                    Please provide the email address associated with your WeTransfer account.
                    This will enable us to speed up the process of locating your account.
                </p>
            </div>

            <div class="form-group">
                <label for="topic">Please select a topic</label>
                <select id="topic" v-model="formData.topic" required>
                    <option value="" disabled>-</option>
                    <option value="account">Account Issues</option>
                    <option value="transfer">Transfer Problems</option>
                    <option value="billing">Billing Questions</option>
                    <option value="technical">Technical Support</option>
                    <option value="other">Other</option>
                </select>
            </div>

            <div class="form-group">
                <label for="version">Which version of WeTransfer are you using?</label>
                <select id="version" v-model="formData.version" required>
                    <option value="" disabled>-</option>
                    <option value="free">Free</option>
                    <option value="plus">Plus</option>
                    <option value="pro">Pro</option>
                </select>
            </div>

            <div class="form-group">
                <label for="shortDescription">Short description of your issue (max. 10 words)</label>
                <input id="shortDescription" v-model="formData.shortDescription" type="text" maxlength="100" required />
            </div>

            <div class="form-group">
                <label for="description">
                    Please explain your issue or question in detail. Don't forget to add attachments!
                </label>
                <textarea id="description" v-model="formData.description" rows="6"
                    placeholder="If you're reporting an error message, please paste it here." required></textarea>
            </div>

            <div class="form-group">
                <label for="attachments">Attachments</label>
                <div class="file-upload">
                    <input id="attachments" type="file" multiple @change="handleFileChange" ref="fileInput"
                        style="display: none" />
                    <div class="file-upload-area" @click="$refs.fileInput.click()">
                        <span class="file-link" @click.stop="$refs.fileInput.click()">Add file</span>
                        <span> or drop files here</span>
                    </div>
                    <div v-if="selectedFiles.length > 0" class="file-list">
                        <div v-for="(file, index) in selectedFiles" :key="index" class="file-item">
                            {{ file.name }} ({{ formatFileSize(file.size) }})
                            <button type="button" @click="removeFile(index)" class="remove-btn">×</button>
                        </div>
                    </div>
                </div>
            </div>

            <button type="submit" class="submit-btn">Submit</button>
        </form>
    </div>
</template>

<script>
export default {
    name: 'HelpCenterForm',
    data() {
        return {
            formData: {
                email: '',
                accountEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                description: ''
            },
            selectedFiles: []
        };
    },
    methods: {
        handleFileChange(event) {
            const files = Array.from(event.target.files);
            this.selectedFiles = [...this.selectedFiles, ...files];
        },
        removeFile(index) {
            this.selectedFiles.splice(index, 1);
        },
        formatFileSize(bytes) {
            if (bytes === 0) return '0 Bytes';
            const k = 1024;
            const sizes = ['Bytes', 'KB', 'MB', 'GB'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return Math.round(bytes / Math.pow(k, i) * 100) / 100 + ' ' + sizes[i];
        },
        handleSubmit() {
            console.log('Form submitted:', this.formData);
            console.log('Files:', this.selectedFiles);
            alert('Form inviato con successo!');
        }
    }
};
</script>

<style scoped>
* {
    box-sizing: border-box;
}

.help-center {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 40px;
}

.logo {
    font-weight: bold;
    font-size: 24px;
}

nav {
    display: flex;
    gap: 20px;
    align-items: center;
}

.nav-link,
.search-link {
    text-decoration: none;
    color: #333;
    font-size: 14px;
}

.title {
    text-align: center;
    font-size: 32px;
    margin-bottom: 40px;
}

.form {
    max-width: 600px;
    margin: 0 auto;
}

.form-group {
    margin-bottom: 24px;
}

label {
    display: block;
    margin-bottom: 8px;
    font-size: 14px;
    font-weight: 500;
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
}

input:focus,
select:focus,
textarea:focus {
    outline: none;
    border-color: #409eff;
}

.help-text {
    font-size: 12px;
    color: #666;
    margin-top: 6px;
    line-height: 1.4;
}

textarea {
    resize: vertical;
}

.file-upload-area {
    border: 1px solid #ccc;
    border-radius: 4px;
    padding: 40px;
    text-align: center;
    cursor: pointer;
    font-size: 14px;
    color: #666;
}

.file-upload-area:hover {
    background-color: #f9f9f9;
}

.file-link {
    color: #409eff;
    cursor: pointer;
    text-decoration: underline;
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
    font-size: 13px;
}

.remove-btn {
    background: none;
    border: none;
    font-size: 20px;
    cursor: pointer;
    color: #999;
    padding: 0;
    width: 24px;
    height: 24px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.remove-btn:hover {
    color: #333;
}

.submit-btn {
    background-color: white;
    color: black;
    border: 2px solid black;
    border-radius: 24px;
    padding: 12px 40px;
    font-size: 16px;
    cursor: pointer;
    display: block;
    margin: 40px auto 0;
    font-weight: 500;
}

.submit-btn:hover {
    background-color: black;
    color: white;
}
</style>