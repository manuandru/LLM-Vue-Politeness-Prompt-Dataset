<template>
  <form class="form" @submit.prevent="handleSubmit">
    <!-- Email -->
    <div class="field">
      <label>Your email address</label>
      <input type="email" v-model="form.email" required />
    </div>

    <!-- WeTransfer account email -->
    <div class="field">
      <label>WeTransfer account email</label>
      <input type="email" v-model="form.wetransferEmail" />
      <small>
        Please provide the email address associated with your WeTransfer account.
      </small>
    </div>

    <!-- Topic -->
    <div class="field">
      <label>Please select a topic</label>
      <select v-model="form.topic" required>
        <option value="">-</option>
        <option value="account">Account</option>
        <option value="upload">Upload</option>
        <option value="download">Download</option>
        <option value="billing">Billing</option>
      </select>
    </div>

    <!-- Version -->
    <div class="field">
      <label>Which version of WeTransfer are you using?</label>
      <select v-model="form.version" required>
        <option value="">-</option>
        <option value="free">Free</option>
        <option value="pro">Pro</option>
        <option value="premium">Premium</option>
      </select>
    </div>

    <!-- Short description -->
    <div class="field">
      <label>Short description of your issue (max. 10 words)</label>
      <input type="text" v-model="form.shortDescription" maxlength="100" required />
    </div>

    <!-- Detailed description -->
    <div class="field">
      <label>Please explain your issue or question in detail</label>
      <textarea rows="6" v-model="form.description"
        placeholder="If you're reporting an error message, please paste it here." required />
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

<script setup>
import { reactive } from 'vue'

/**
 * Stato del form
 */
const form = reactive({
  email: '',
  wetransferEmail: '',
  topic: '',
  version: '',
  shortDescription: '',
  description: '',
  attachments: []
})

/**
 * Gestione file allegati
 */
function handleFiles(event) {
  form.attachments = Array.from(event.target.files)
}

/**
 * Submit del form
 */
function handleSubmit() {
  // Qui potresti fare una chiamata API (fetch / axios)
  console.log('Form inviato:', {
    ...form,
    attachments: form.attachments.map(f => f.name)
  })

  alert('Form inviato con successo!')
}
</script>

<style scoped>
.form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

label {
  font-weight: bold;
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
  font-size: 14px;
  cursor: pointer;
}
</style>