<template>
    <div class="help-center-container">
        <header>
            <h1>Help Center</h1>
        </header>

        <form @submit.prevent="handleSubmit" class="support-form">
            <div class="field-group">
                <label for="userEmail">Your email address</label>
                <input type="email" id="userEmail" v-model="formData.userEmail" required />
            </div>

            <div class="field-group">
                <label for="accountEmail">WeTransfer account email</label>
                <input type="email" id="accountEmail" v-model="formData.accountEmail" />
                <p class="helper-text">
                    Please provide the email address associated with your WeTransfer account.
                    This will enable us to speed up the process of locating your account.
                </p>
            </div>

            <div class="field-group">
                <label for="topic">Please select a topic</label>
                <select id="topic" v-model="formData.topic" required>
                    <option value="" disabled>-</option>
                    <option value="billing">Billing</option>
                    <option value="technical">Technical Issue</option>
                    <option value="account">Account Access</option>
                </select>
            </div>

            <div class="field-group">
                <label for="version">Which version of WeTransfer are you using?</label>
                <select id="version" v-model="formData.version" required>
                    <option value="" disabled>-</option>
                    <option value="free">Free</option>
                    <option value="pro">Pro</option>
                    <option value="premium">Premium</option>
                </select>
            </div>

            <div class="field-group">
                <label for="shortDesc">Short description of your issue (max. 10 words)</label>
                <input type="text" id="shortDesc" v-model="formData.shortDescription" maxlength="100" />
            </div>

            <div class="field-group">
                <label for="longDesc">Please explain your issue or question in detail.</label>
                <textarea id="longDesc" v-model="formData.longDescription" rows="6"
                    placeholder="If you're reporting an error message, please paste it here."></textarea>
            </div>

            <div class="field-group">
                <label>Attachments</label>
                <div class="upload-box" @dragover.prevent @drop.prevent="handleFileUpload">
                    <p><span class="link-style">Add file</span> or drop files here</p>
                    <input type="file" @change="handleFileUpload" hidden ref="fileInput" />
                </div>
            </div>

            <button type="submit" class="submit-btn">Submit</button>
        </form>
    </div>
</template>

<script>
export default {
    name: 'HelpCenterForm',
    // Utilizzo della Options API
    data() {
        return {
            formData: {
                userEmail: '',
                accountEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                longDescription: '',
                attachments: []
            }
        };
    },
    methods: {
        handleFileUpload(event) {
            const files = event.target.files || event.dataTransfer.files;
            if (files.length > 0) {
                // Aggiunge i file all'array degli allegati
                this.formData.attachments.push(...Array.from(files));
                alert(`${files.length} file caricati correttamente.`);
            }
        },
        handleSubmit() {
            // Logica per l'invio dei dati (es. chiamata API)
            console.log('Dati inviati:', this.formData);
            alert('Richiesta inviata con successo!');

            // Reset del form dopo l'invio
            this.resetForm();
        },
        resetForm() {
            this.formData = {
                userEmail: '',
                accountEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                longDescription: '',
                attachments: []
            };
        }
    }
};
</script>

<style scoped>
.help-center-container {
    max-width: 600px;
    margin: 0 auto;
    font-family: Arial, sans-serif;
    padding: 40px 20px;
}

header h1 {
    text-align: center;
    font-size: 2rem;
    margin-bottom: 40px;
}

.field-group {
    margin-bottom: 25px;
}

label {
    display: block;
    font-weight: bold;
    margin-bottom: 8px;
    font-size: 0.9rem;
}

input[type="email"],
input[type="text"],
select,
textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #000;
    border-radius: 8px;
    font-size: 1rem;
    box-sizing: border-box;
    /* Assicura che il padding non rompa il layout */
}

.helper-text {
    font-size: 0.8rem;
    color: #666;
    margin-top: 6px;
    line-height: 1.4;
}

.upload-box {
    border: 1px solid #000;
    border-radius: 8px;
    padding: 30px;
    text-align: center;
    cursor: pointer;
}

.link-style {
    color: #0000ff;
    text-decoration: underline;
}

.submit-btn {
    background: #fff;
    border: 1px solid #000;
    padding: 10px 30px;
    border-radius: 20px;
    cursor: pointer;
    font-size: 1rem;
    transition: background 0.3s;
}

.submit-btn:hover {
    background: #f0f0f0;
}
</style>