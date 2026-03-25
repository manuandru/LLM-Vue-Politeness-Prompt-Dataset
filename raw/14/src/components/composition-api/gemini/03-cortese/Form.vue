<template>
  <div class="help-center-container">
    <header class="form-header">
      <h2>Help Center</h2>
    </header>

    <form @submit.prevent="handleSubmit" class="support-form">
      <div class="form-group">
        <label for="email">Your email address</label>
        <input type="email" id="email" v-model="formData.email" required />
      </div>

      <div class="form-group">
        <label for="accountEmail">WeTransfer account email</label>
        <input type="email" id="accountEmail" v-model="formData.accountEmail" />
        <p class="helper-text">
          Please provide the email address associated with your WeTransfer account.
          This will enable us to speed up the process of locating your account.
        </p>
      </div>

      <div class="form-group">
        <label for="topic">Please select a topic</label>
        <select id="topic" v-model="formData.topic" required>
          <option value="">-</option>
          <option value="billing">Billing</option>
          <option value="technical">Technical Issue</option>
          <option value="account">Account Access</option>
        </select>
      </div>

      <div class="form-group">
        <label for="version">Which version of WeTransfer are you using?</label>
        <select id="version" v-model="formData.version">
          <option value="">-</option>
          <option value="free">Free</option>
          <option value="pro">Pro</option>
          <option value="premium">Premium</option>
        </select>
      </div>

      <div class="form-group">
        <label for="shortDesc">Short description of your issue (max. 10 words)</label>
        <input type="text" id="shortDesc" v-model="formData.shortDescription" maxlength="100" />
      </div>

      <div class="form-group">
        <label for="details">Please explain your issue or question in detail. Don't forget to add attachments!</label>
        <textarea id="details" v-model="formData.details" rows="6"></textarea>
        <p class="helper-text">If you're reporting an error message, please paste it here.</p>
      </div>

      <div class="form-group">
        <label>Attachments</label>
        <div class="dropzone" @dragover.prevent @drop.prevent="handleFileUpload" @click="$refs.fileInput.click()">
          <p v-if="!formData.file"><span>Add file</span> or drop files here</p>
          <p v-else>Selected file: {{ formData.file.name }}</p>
          <input type="file" ref="fileInput" style="display: none" @change="handleFileUpload" />
        </div>
      </div>

      <div class="form-actions">
        <button type="submit" class="submit-btn">Submit</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue';

// Stato reattivo del form
const formData = reactive({
  email: '',
  accountEmail: '',
  topic: '',
  version: '',
  shortDescription: '',
  details: '',
  file: null
});

const fileInput = ref(null);

// Gestione dell'invio
const handleSubmit = () => {
  console.log('Dati inviati:', JSON.parse(JSON.stringify(formData)));
  alert('Richiesta inviata con successo!');
};

// Gestione del caricamento file
const handleFileUpload = (event) => {
  const files = event.target.files || event.dataTransfer.files;
  if (files.length > 0) {
    formData.file = files[0];
  }
};
</script>

<style scoped>
.help-center-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.form-header h2 {
  text-align: center;
  font-size: 24px;
  margin-bottom: 40px;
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

.helper-text {
  font-size: 12px;
  color: #666;
  margin-top: 5px;
  line-height: 1.4;
}

.dropzone {
  border: 1px solid #000;
  border-radius: 8px;
  padding: 40px;
  text-align: center;
  cursor: pointer;
}

.dropzone span {
  color: #0000ff;
  text-decoration: underline;
}

.submit-btn {
  background-color: #fff;
  border: 1px solid #000;
  padding: 10px 30px;
  border-radius: 20px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s;
}

.submit-btn:hover {
  background-color: #f0f0f0;
}
</style>