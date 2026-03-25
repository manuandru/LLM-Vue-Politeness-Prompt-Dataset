<template>
    <form class="help-form" @submit.prevent="handleSubmit">
        <!-- Email -->
        <div class="field">
            <label>Your email address</label>
            <input type="email" v-model="form.email" required />
        </div>

        <!-- WeTransfer account email -->
        <div class="field">
            <label>WeTransfer account email</label>
            <input type="email" v-model="form.accountEmail" required />
        </div>

        <!-- Topic -->
        <div class="field">
            <label>Please select a topic</label>
            <select v-model="form.topic" required>
                <option disabled value="">-</option>
                <option value="billing">Billing</option>
                <option value="account">Account</option>
                <option value="transfer">Transfer issue</option>
                <option value="other">Other</option>
            </select>
        </div>

        <!-- Version -->
        <div class="field">
            <label>Which version of WeTransfer are you using?</label>
            <select v-model="form.version" required>
                <option disabled value="">-</option>
                <option value="free">Free</option>
                <option value="pro">Pro</option>
                <option value="premium">Premium</option>
            </select>
        </div>

        <!-- Short description -->
        <div class="field">
            <label>Short description (max 10 words)</label>
            <input type="text" v-model="form.shortDescription" @input="limitWords" required />
        </div>

        <!-- Full description -->
        <div class="field">
            <label>Detailed description</label>
            <textarea v-model="form.description" rows="5"></textarea>
        </div>

        <!-- Attachments -->
        <div class="field">
            <label>Attachments</label>
            <input type="file" multiple @change="handleFiles" />
        </div>

        <!-- Submit -->
        <button type="submit">Submit</button>
    </form>
</template>

<script>
export default {
    name: "HelpCenterForm",

    data() {
        return {
            form: {
                email: "",
                accountEmail: "",
                topic: "",
                version: "",
                shortDescription: "",
                description: "",
                attachments: []
            }
        };
    },

    methods: {
        limitWords() {
            const words = this.form.shortDescription.trim().split(/\s+/);
            if (words.length > 10) {
                this.form.shortDescription = words.slice(0, 10).join(" ");
            }
        },

        handleFiles(event) {
            this.form.attachments = Array.from(event.target.files);
        },

        handleSubmit() {
            // Qui di solito mandi i dati al backend
            // es. axios.post('/api/support', formData)

            const formData = new FormData();
            Object.keys(this.form).forEach(key => {
                if (key === "attachments") {
                    this.form.attachments.forEach(file =>
                        formData.append("attachments[]", file)
                    );
                } else {
                    formData.append(key, this.form[key]);
                }
            });

            console.log("Submitting form:", this.form);

            // reset opzionale
            // this.resetForm();
        },

        resetForm() {
            this.form = {
                email: "",
                accountEmail: "",
                topic: "",
                version: "",
                shortDescription: "",
                description: "",
                attachments: []
            };
        }
    }
};
</script>

<style scoped>
.help-form {
    max-width: 600px;
}

.field {
    margin-bottom: 16px;
    display: flex;
    flex-direction: column;
}

label {
    margin-bottom: 4px;
    font-weight: 500;
}

input,
select,
textarea {
    padding: 8px;
    font-size: 14px;
}

button {
    padding: 10px 16px;
    cursor: pointer;
}
</style>
