<template>
    <div class="help-center-form">
        <h1>Help Center</h1>
        <form @submit.prevent="handleSubmit">

            <div class="field">
                <label>Your email address</label>
                <input type="email" v-model="formData.userEmail" required>
            </div>

            <div class="field">
                <label>WeTransfer account email</label>
                <input type="email" v-model="formData.accountEmail">
                <p class="hint">Please provide the email address associated with your WeTransfer account...</p>
            </div>

            <div class="field">
                <label>Please select a topic</label>
                <select v-model="formData.topic" required>
                    <option value="">-</option>
                    <option value="billing">Billing</option>
                    <option value="technical">Technical Issue</option>
                </select>
            </div>

            <div class="field">
                <label>Which version of WeTransfer are you using?</label>
                <select v-model="formData.version">
                    <option value="">-</option>
                    <option value="free">Free</option>
                    <option value="pro">Pro</option>
                </select>
            </div>

            <div class="field">
                <label>Short description of your issue (max. 10 words)</label>
                <input type="text" v-model="formData.shortDescription" maxlength="100">
            </div>

            <div class="field">
                <label>Please explain your issue in detail.</label>
                <textarea v-model="formData.longDescription" rows="5"></textarea>
                <p class="hint">If you're reporting an error message, please paste it here.</p>
            </div>

            <div class="field">
                <label>Attachments</label>
                <div class="drop-zone" @click="$refs.fileInput.click()">
                    <span>Add file or drop files here</span>
                    <input type="file" ref="fileInput" hidden @change="handleFileUpload">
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
                userEmail: '',
                accountEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                longDescription: '',
                attachment: null
            }
        };
    },
    methods: {
        handleFileUpload(event) {
            this.formData.attachment = event.target.files[0];
        },
        handleSubmit() {
            // Qui gestisci l'invio dei dati (es: axios.post)
            console.log('Dati inviati:', this.formData);
            alert('Modulo inviato correttamente!');
        }
    }
};
</script>

<style scoped>
.help-center-form {
    max-width: 600px;
    margin: auto;
    font-family: sans-serif;
}

.field {
    margin-bottom: 20px;
}

label {
    display: block;
    font-weight: bold;
    margin-bottom: 5px;
}

input,
select,
textarea {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 8px;
    box-sizing: border-box;
}

.hint {
    font-size: 0.85em;
    color: #666;
    margin-top: 5px;
}

.drop-zone {
    border: 2px dashed #ccc;
    padding: 30px;
    text-align: center;
    border-radius: 8px;
    cursor: pointer;
    color: #0052cc;
}

.submit-btn {
    background: #000;
    color: #fff;
    padding: 10px 30px;
    border-radius: 20px;
    border: none;
    cursor: pointer;
}
</style>