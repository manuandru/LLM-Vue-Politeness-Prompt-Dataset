<template>
    <form class="form" @submit.prevent="handleSubmit">
        <!-- Email utente -->
        <div class="form-group">
            <label>Your email address</label>
            <input type="email" v-model="form.userEmail" required />
        </div>

        <!-- Email account WeTransfer -->
        <div class="form-group">
            <label>WeTransfer account email</label>
            <input type="email" v-model="form.accountEmail" required />
            <small>
                Please provide the email address associated with your WeTransfer account.
            </small>
        </div>

        <!-- Topic -->
        <div class="form-group">
            <label>Please select a topic</label>
            <select v-model="form.topic" required>
                <option disabled value="">-</option>
                <option>Account</option>
                <option>Payments</option>
                <option>Transfers</option>
                <option>Technical issue</option>
            </select>
        </div>

        <!-- Versione -->
        <div class="form-group">
            <label>Which version of WeTransfer are you using?</label>
            <select v-model="form.version" required>
                <option disabled value="">-</option>
                <option>Free</option>
                <option>Pro</option>
                <option>Premium</option>
            </select>
        </div>

        <!-- Short description -->
        <div class="form-group">
            <label>Short description of your issue (max. 10 words)</label>
            <input type="text" v-model="form.shortDescription" maxlength="100" required />
        </div>

        <!-- Description -->
        <div class="form-group">
            <label>Please explain your issue in detail</label>
            <textarea rows="5" v-model="form.description" required></textarea>
        </div>

        <!-- Allegati -->
        <div class="form-group">
            <label>Attachments</label>
            <input type="file" multiple @change="handleFiles" />
        </div>

        <!-- Submit -->
        <button type="submit">Submit</button>
    </form>
</template>

<script>
export default {
    name: 'HelpCenterForm',

    data() {
        return {
            form: {
                userEmail: '',
                accountEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                description: '',
                attachments: []
            }
        }
    },

    methods: {
        handleFiles(event) {
            this.form.attachments = Array.from(event.target.files)
        },

        handleSubmit() {
            // Qui potrai fare una chiamata API (axios/fetch)
            console.log('Form inviato:', this.form)

            alert('Form submitted successfully!')
            this.resetForm()
        },

        resetForm() {
            this.form = {
                userEmail: '',
                accountEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                description: '',
                attachments: []
            }
        }
    }
}
</script>

<style scoped>
.form {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.form-group {
    display: flex;
    flex-direction: column;
}

label {
    font-weight: bold;
    margin-bottom: 4px;
}

input,
select,
textarea {
    padding: 8px;
    font-size: 14px;
}

small {
    font-size: 12px;
    color: #666;
}

button {
    align-self: flex-start;
    padding: 10px 20px;
    cursor: pointer;
}
</style>
