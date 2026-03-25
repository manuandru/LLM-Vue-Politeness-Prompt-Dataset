<script setup>
import { ref } from "vue";

// Campi del form
const email = ref("");
const subject = ref("");
const description = ref("");
const inquiryType = ref("");
const deviceType = ref("");
const banType = ref("");
const username = ref("");
const appVersion = ref("");
const osVersion = ref("");
const deviceName = ref("");
const userAgent = ref("");
const attachment = ref(null);

// Opzioni dei select
const inquiryOptions = [
  "Account Issue",
  "Bug Report",
  "Ban Appeal",
  "General Question",
  "Other",
];

const deviceOptions = ["Desktop", "Mobile", "Tablet", "Other"];

const banOptions = ["Temporary", "Permanent", "IP Ban"];

function handleFileChange(e) {
  attachment.value = e.target.files[0];
}

function submitForm() {
  const formData = {
    email: email.value,
    subject: subject.value,
    description: description.value,
    inquiryType: inquiryType.value,
    deviceType: deviceType.value,
    banType: banType.value,
    username: username.value,
    appVersion: appVersion.value,
    osVersion: osVersion.value,
    deviceName: deviceName.value,
    userAgent: userAgent.value,
    attachment: attachment.value,
  };

  console.log("Form inviato:", formData);
  alert("Form inviato! Guarda la console per i dati.");
}
</script>

<template>
  <div class="container">
    <h1>Contact Customer Support</h1>

    <form class="form" @submit.prevent="submitForm">
      <label>Email *</label>
      <input v-model="email" type="email" required />

      <label>Subject *</label>
      <input v-model="subject" type="text" required />

      <label>Description *</label>
      <textarea v-model="description" required></textarea>

      <label>Inquiry Type *</label>
      <select v-model="inquiryType" required>
        <option value="" disabled>Select inquiry type</option>
        <option v-for="opt in inquiryOptions" :key="opt">{{ opt }}</option>
      </select>

      <label>Device Type *</label>
      <select v-model="deviceType" required>
        <option value="" disabled>Select device</option>
        <option v-for="dev in deviceOptions" :key="dev">{{ dev }}</option>
      </select>

      <label>Ban Type (optional)</label>
      <select v-model="banType">
        <option value="" disabled>Select ban type</option>
        <option v-for="ban in banOptions" :key="ban">{{ ban }}</option>
      </select>

      <label>Username (optional)</label>
      <input v-model="username" type="text" />

      <label>App Version (optional)</label>
      <input v-model="appVersion" type="text" />

      <label>OS Version (optional)</label>
      <input v-model="osVersion" type="text" />

      <label>Device Name (optional)</label>
      <input v-model="deviceName" type="text" />

      <label>User Agent (optional)</label>
      <input v-model="userAgent" type="text" />

      <label>Attachments (optional)</label>
      <input type="file" @change="handleFileChange" />

      <button type="submit" class="submit">Submit</button>
    </form>
  </div>
</template>

<style scoped>
.container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
}

h1 {
  font-size: 24px;
  margin-bottom: 20px;
  color: #2c3e50;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

label {
  font-weight: bold;
  font-size: 14px;
  color: #333;
}

input,
textarea,
select {
  padding: 10px;
  border: 1px solid #bbb;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
}

textarea {
  height: 120px;
  resize: vertical;
}

.submit {
  width: 120px;
  background-color: #3b5cb8;
  color: white;
  padding: 10px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.submit:hover {
  background-color: #2d4a97;
}
</style>
