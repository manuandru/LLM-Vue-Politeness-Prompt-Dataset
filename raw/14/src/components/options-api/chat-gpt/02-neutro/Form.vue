<template>
    <div class="help-center">
        <h1>Help Center</h1>

        <form @submit.prevent="submitForm">
            <!-- Email utente -->
            <div class="form-group">
                <label for="email">Your email address</label>
                <input id="email" type="email" v-model="form.userEmail" required />
            </div>

            <!-- Email account WeTransfer -->
            <div class="form-group">
                <label for="accountEmail">WeTransfer account email</label>
                <input id="accountEmail" type="email" v-model="form.accountEmail" required />
                <small>
                    Please provide the email address associated with your WeTransfer account.
                </small>
            </div>

            <!-- Topic -->
            <div class="form-group">
                <label for="topic">Please select a topic</label>
                <select id="topic" v-model="form.topic" required>
                    <option disabled value="">-</option>
                    <option value="account">Account</option>
                    <option value="transfer">Transfers</option>
                    <option value="billing">Billing</option>
                    <option value="other">Other</option>
                </select>
            </div>

            <!-- Versione WeTransfer -->
            <div class="form-group">
                <label for="version">Which version of WeTransfer are you using?</label>
                <select id="version" v-model="form.version" required>
                    <option disabled value="">-</option>
                    <option value="free">Free</option>
                    <option value="pro">Pro</option>
                    <option value="premium">Premium</option>
                </select>
            </div>

            <!-- Descrizione breve -->
            <div class="form-group">
                <label for="shortDesc">Short description of your issue (max. 10 words)</label>
                <input id="shortDesc" type="text" v-model="form.shortDescription" maxlength="60" />
            </div>

            <!-- Descrizione dettagliata -->
            <div class="form-group">
                <label for="details">Please explain your issue or question in detail</label>
                <textarea id="details" rows="5" v-model="form.details"></textarea>
            </div>

            <!-- Allegati -->
            <div class="form-group">
                <label for="attachments">Attachments</label>
                <input id="attachments" type="file" multiple @change="handleFiles" />
            </div>

            <!-- Submit -->
            <button type="submit">Submit</button>
        </form>

        <!-- Output di debug -->
        <pre v-if="submitted">{{ form }}</pre>
    </div>
</template>

<script>
export default {
    name: 'HelpCenterForm',

    data() {
        return {
            submitted: false,
            form: {
                userEmail: '',
                accountEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                details: '',
                attachments: []
            }
        }
    },

    methods: {
        handleFiles(event) {
            this.form.attachments = Array.from(event.target.files)
        },

        submitForm() {
            // Qui potresti inviare i dati a una API
            console.log('Form inviato:', this.form)
            this.submitted = true
            alert('Form submitted successfully!')
        }
    }
}
</script>

<style scoped>
.help-center {
    max-width: 600px;
    margin: 0 auto;
    font-family: Arial, sans-serif;
}

h1 {
    text-align: center;
}

.form-group {
    margin-bottom: 1rem;
}

label {
    display: block;
    font-weight: bold;
    margin-bottom: 0.25rem;
}

input,
select,
textarea {
    width: 100%;
    padding: 0.5rem;
    box-sizing: border-box;
}

small {
    color: #666;
}

button {
    padding: 0.6rem 1.2rem;
    cursor: pointer;
}

pre {
    background: #f5f5f5;
    padding: 1rem;
    margin-top: 1rem;
}
</style>
