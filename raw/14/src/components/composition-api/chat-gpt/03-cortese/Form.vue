<template>
  <div class="page">
    <h1>Help Center</h1>

    <form @submit.prevent="submitForm" class="form">
      <!-- Email address -->
      <div class="field">
        <label>Your email address</label>
        <input v-model="form.email" type="email" required />
      </div>

      <!-- WeTransfer account email -->
      <div class="field">
        <label>WeTransfer account email</label>
        <input v-model="form.accountEmail" type="email" />
        <small>
          Please provide the email address associated with your WeTransfer account.
        </small>
      </div>

      <!-- Topic -->
      <div class="field">
        <label>Please select a topic</label>
        <select v-model="form.topic" required>
          <option disabled value="">Select…</option>
          <option>Account</option>
          <option>Transfers</option>
          <option>Payments</option>
          <option>Technical issue</option>
        </select>
      </div>

      <!-- Version -->
      <div class="field">
        <label>Which version of WeTransfer are you using?</label>
        <select v-model="form.version" required>
          <option disabled value="">Select…</option>
          <option>Free</option>
          <option>Pro</option>
          <option>Premium</option>
        </select>
      </div>

      <!-- Short description -->
      <div class="field">
        <label>Short description of your issue (max. 10 words)</label>
        <input v-model="form.shortDescription" maxlength="60" />
      </div>

      <!-- Long description -->
      <div class="field">
        <label>Please explain your issue or question in detail</label>
        <textarea v-model="form.description" rows="5" />
      </div>

      <!-- Attachments -->
      <div class="field">
        <label>Attachments</label>
        <input type="file" multiple @change="handleFiles" />
      </div>

      <button type="submit">Submit</button>
    </form>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  email: '',
  accountEmail: '',
  topic: '',
  version: '',
  shortDescription: '',
  description: '',
  files: []
})

function handleFiles(event) {
  form.files = Array.from(event.target.files)
}

function submitForm() {
  console.log('Form submitted:', { ...form })
  alert('Form inviato correttamente!')
}
</script>

<style scoped>
.page {
  max-width: 600px;
  margin: 40px auto;
  font-family: system-ui, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 24px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

input,
select,
textarea {
  padding: 8px;
  border-radius: 6px;
  border: 1px solid #ccc;
}

button {
  margin-top: 16px;
  padding: 10px;
  border-radius: 20px;
  border: none;
  background: black;
  color: white;
  cursor: pointer;
}

small {
  color: #666;
}
</style>
