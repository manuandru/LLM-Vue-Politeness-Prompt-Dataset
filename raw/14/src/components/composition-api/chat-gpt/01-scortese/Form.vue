<script setup>
import { ref } from 'vue'

/* Stato del form */
const form = ref({
    email: '',
    wetransferEmail: '',
    topic: '',
    version: '',
    shortDescription: '',
    description: '',
    attachments: []
})

/* Select options */
const topics = [
    'Account',
    'Upload',
    'Download',
    'Billing',
    'Other'
]

const versions = [
    'Free',
    'Pro',
    'Premium'
]

/* Gestione file */
function handleFiles(event) {
    form.value.attachments = Array.from(event.target.files)
}

/* Submit */
function submitForm() {
    console.log('Form inviato:', form.value)

    const data = new FormData()
    Object.entries(form.value).forEach(([key, value]) => {
        if (key === 'attachments') {
            value.forEach(file => data.append('attachments[]', file))
        } else {
            data.append(key, value)
        }
    })
}
</script>

<template>
    <form class="form" @submit.prevent="submitForm">

        <label>
            Your email address
            <input v-model="form.email" type="email" required />
        </label>

        <label>
            WeTransfer account email
            <input v-model="form.wetransferEmail" type="email" />
        </label>

        <label>
            Please select a topic
            <select v-model="form.topic" required>
                <option value="">-</option>
                <option v-for="t in topics" :key="t" :value="t">
                    {{ t }}
                </option>
            </select>
        </label>

        <label>
            Which version of WeTransfer are you using?
            <select v-model="form.version" required>
                <option value="">-</option>
                <option v-for="v in versions" :key="v" :value="v">
                    {{ v }}
                </option>
            </select>
        </label>

        <label>
            Short description (max 10 words)
            <input v-model="form.shortDescription" type="text" maxlength="100" />
        </label>

        <label>
            Describe your issue
            <textarea v-model="form.description" rows="5" />
        </label>

        <label>
            Attachments
            <input type="file" multiple @change="handleFiles" />
        </label>

        <button type="submit">Submit</button>
    </form>
</template>

<style scoped>
.form {
    max-width: 600px;
    margin: auto;
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

label {
    display: flex;
    flex-direction: column;
    font-size: 14px;
}

input,
select,
textarea {
    padding: 8px;
    font-size: 14px;
}

button {
    align-self: flex-start;
    padding: 8px 20px;
}
</style>