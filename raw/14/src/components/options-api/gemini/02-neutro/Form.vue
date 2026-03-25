<template>
    <div class="help-center-container">
        <header class="header">
            <div class="logo">we</div>
            <nav>
                <a href="#">About us</a>
                <a href="#">Contact Support</a>
            </nav>
            <div class="search-bar">
                <input type="text" placeholder="What can we help you with?">
            </div>
        </header>

        <main class="form-wrapper">
            <h1>Help Center</h1>

            <form @submit.prevent="handleSubmit">
                <div class="form-group">
                    <label>Your email address</label>
                    <input type="email" v-model="formData.userEmail" required>
                </div>

                <div class="form-group">
                    <label>WeTransfer account email</label>
                    <input type="email" v-model="formData.accountEmail">
                    <p class="help-text">Please provide the email address associated with your WeTransfer account. This
                        will enable us to speed up the process of locating your account.</p>
                </div>

                <div class="form-group">
                    <label>Please select a topic</label>
                    <select v-model="formData.topic" required>
                        <option value="" disabled>-</option>
                        <option value="billing">Billing</option>
                        <option value="technical">Technical Issue</option>
                        <option value="account">Account Access</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Which version of WeTransfer are you using?</label>
                    <select v-model="formData.version" required>
                        <option value="" disabled>-</option>
                        <option value="free">Free</option>
                        <option value="pro">Pro</option>
                        <option value="premium">Premium</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Short description of your issue (max. 10 words)</label>
                    <input type="text" v-model="formData.shortDescription" maxlength="100">
                </div>

                <div class="form-group">
                    <label>Please explain your issue or question in detail. Don't forget to add attachments!</label>
                    <textarea v-model="formData.longDescription" rows="6"></textarea>
                    <p class="help-text">If you're reporting an error message, please paste it here.</p>
                </div>

                <div class="form-group">
                    <label>Attachments</label>
                    <div class="upload-area" @dragover.prevent @drop.prevent="handleFileUpload">
                        <p><span class="link">Add file</span> or drop files here</p>
                        <input type="file" ref="fileInput" @change="handleFileUpload" hidden>
                    </div>
                    <ul v-if="files.length" class="file-list">
                        <li v-for="file in files" :key="file.name">{{ file.name }}</li>
                    </ul>
                </div>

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
            // Stato del form
            formData: {
                userEmail: '',
                accountEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                longDescription: ''
            },
            files: []
        };
    },
    methods: {
        // Gestione dell'invio del form
        handleSubmit() {
            console.log("Dati inviati:", this.formData);
            console.log("File allegati:", this.files);
            alert("Richiesta inviata con successo!");

            // Reset del form dopo l'invio
            this.resetForm();
        },

        // Gestione caricamento file
        handleFileUpload(event) {
            let uploadedFiles = event.target.files || event.dataTransfer.files;
            if (!uploadedFiles.length) return;

            // Aggiungiamo i file all'array
            for (let i = 0; i < uploadedFiles.length; i++) {
                this.files.push(uploadedFiles[i]);
            }
        },

        resetForm() {
            this.formData = {
                userEmail: '', accountEmail: '', topic: '',
                version: '', shortDescription: '', longDescription: ''
            };
            this.files = [];
        }
    }
};
</script>

<style scoped>
.help-center-container {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
}

.header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 40px;
    font-size: 14px;
}

.form-wrapper {
    max-width: 600px;
    margin: 0 auto;
}

h1 {
    text-align: center;
    font-family: serif;
    font-size: 28px;
    margin-bottom: 30px;
}

.form-group {
    margin-bottom: 25px;
}

label {
    display: block;
    font-weight: 500;
    margin-bottom: 8px;
    font-size: 14px;
}

input[type="text"],
input[type="email"],
select,
textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #000;
    border-radius: 8px;
    font-size: 16px;
    box-sizing: border-box;
}

.help-text {
    font-size: 12px;
    color: #666;
    margin-top: 5px;
}

.upload-area {
    border: 1px solid #000;
    border-radius: 8px;
    padding: 30px;
    text-align: center;
    cursor: pointer;
}

.link {
    color: blue;
    text-decoration: underline;
}

.submit-btn {
    background: #fff;
    border: 1px solid #000;
    padding: 10px 30px;
    border-radius: 20px;
    cursor: pointer;
    font-size: 16px;
    transition: background 0.3s;
}

.submit-btn:hover {
    background: #f0f0f0;
}
</style>