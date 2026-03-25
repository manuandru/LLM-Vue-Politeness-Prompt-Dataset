<template>
  <div class="help-center-container">
    <header>
      <div class="header-left">
        <span class="logo">we</span>
        <a href="#">About us</a>
      </div>
      <div class="header-right">
        <a href="#">Contact Support</a>
        <div class="search-bar">
          <input type="text" placeholder="What can we help you with?">
        </div>
      </div>
    </header>

    <main class="form-wrapper">
      <h1>Help Center</h1>

      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <label>Your email address</label>
          <input v-model="formData.userEmail" type="email" required />
        </div>

        <div class="form-group">
          <label>WeTransfer account email</label>
          <input v-model="formData.accountEmail" type="email" />
          <p class="hint">Please provide the email address associated with your WeTransfer account. This will enable us
            to speed up the process of locating your account.</p>
        </div>

        <div class="form-group">
          <label>Please select a topic</label>
          <select v-model="formData.topic" required>
            <option value="" disabled>-</option>
            <option value="technical">Technical Issue</option>
            <option value="billing">Billing</option>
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
          <input v-model="formData.shortDesc" type="text" maxlength="100" />
        </div>

        <div class="form-group">
          <label>Please explain your issue or question in detail. Don't forget to add attachments!</label>
          <textarea v-model="formData.longDesc" rows="6"></textarea>
          <p class="hint">If you're reporting an error message, please paste it here.</p>
        </div>

        <div class="form-group">
          <label>Attachments</label>
          <div class="drop-zone" @dragover.prevent @drop.prevent="handleFileUpload">
            <input type="file" id="fileInput" multiple @change="handleFileUpload" hidden />
            <label for="fileInput" class="file-label">
              <span class="link">Add file</span> or drop files here
            </label>

            <ul v-if="files.length" class="file-list">
              <li v-for="file in files" :key="file.name">{{ file.name }}</li>
            </ul>
          </div>
        </div>

        <button type="submit" class="submit-btn">Submit</button>
      </form>
    </main>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

// Stato del form reattivo
const formData = reactive({
  userEmail: '',
  accountEmail: '',
  topic: '',
  version: '',
  shortDesc: '',
  longDesc: ''
});

const files = ref([]);

// Gestione upload file
const handleFileUpload = (event) => {
  const uploadedFiles = event.target.files || event.dataTransfer.files;
  files.value.push(...Array.from(uploadedFiles));
};

// Invio del form
const handleSubmit = () => {
  console.log('Dati inviati:', { ...formData, attachments: files.value });
  alert('Form inviato con successo!');
};
</script>

<style scoped>
/* Reset e Base */
.help-center-container {
  font-family: 'Inter', sans-serif;
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 40px;
}

.logo {
  font-weight: bold;
  font-size: 24px;
  margin-right: 15px;
}

/* Layout Form */
.form-wrapper {
  max-width: 600px;
  margin: 0 auto;
}

h1 {
  text-align: center;
  font-family: serif;
  font-size: 2.5rem;
  margin-bottom: 40px;
}

.form-group {
  margin-bottom: 25px;
}

label {
  display: block;
  font-weight: 500;
  margin-bottom: 8px;
  font-size: 0.9rem;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #000;
  border-radius: 8px;
  box-sizing: border-box;
}

.hint {
  font-size: 0.8rem;
  color: #666;
  margin-top: 5px;
}

/* Area di Upload */
.drop-zone {
  border: 1px solid #000;
  border-radius: 8px;
  padding: 40px;
  text-align: center;
}

.file-label .link {
  color: #405aff;
  text-decoration: underline;
  cursor: pointer;
}

/* Bottone Submit */
.submit-btn {
  background: #fff;
  border: 1px solid #000;
  padding: 10px 30px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: bold;
  margin-top: 20px;
}

.submit-btn:hover {
  background: #f0f0f0;
}
</style>