<script setup>
import { ref } from "vue";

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

const files = ref([]);

function handleFiles(e) {
  files.value = [...e.target.files];
}

function onSubmit() {
  const payload = {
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
    files: files.value,
  };
  console.log("SUBMIT", payload);
  alert("Form submitted (console log)");
}
</script>

<template>
  <div class="page">
    <h2>Contact Customer Support</h2>

    <form @submit.prevent="onSubmit" class="form">
      <label>Email address*</label>
      <input v-model="email" type="email" required />

      <label>Subject*</label>
      <input v-model="subject" required />

      <label>Description*</label>
      <textarea v-model="description" required></textarea>

      <label>Inquiry Type*</label>
      <select v-model="inquiryType" required>
        <option disabled value="">-</option>
        <option>Account</option>
        <option>Technical Issue</option>
        <option>Bug Report</option>
      </select>

      <label>Device Type*</label>
      <select v-model="deviceType" required>
        <option disabled value="">-</option>
        <option>Desktop</option>
        <option>Mobile</option>
        <option>Tablet</option>
      </select>

      <label>Ban Type ID (optional)</label>
      <input v-model="banType" />

      <label>Username (optional)</label>
      <input v-model="username" />

      <label>App Version (optional)</label>
      <input v-model="appVersion" />

      <label>OS Version (optional)</label>
      <input v-model="osVersion" />

      <label>Please enter your device name.</label>
      <input v-model="deviceName" />

      <label>User Agent (optional)</label>
      <input v-model="userAgent" />

      <label>Attachments (optional)</label>
      <input type="file" multiple @change="handleFiles" />

      <button type="submit">Submit</button>
    </form>
  </div>
</template>

<style scoped>
.page {
  max-width: 900px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

h2 {
  font-weight: 500;
  margin-bottom: 20px;
  font-size: 24px;
}

.form {
  display: flex;
  flex-direction: column;
}

label {
  margin-top: 14px;
  font-size: 13px;
  color: #555;
}

input,
textarea,
select {
  padding: 8px;
  border: 1px solid #aaa;
  border-radius: 3px;
  font-size: 14px;
  width: 100%;
  resize: vertical;
}

textarea {
  height: 120px;
}

button {
  margin-top: 24px;
  padding: 10px 20px;
  border: none;
  background: #3b59cb;
  color: white;
  border-radius: 3px;
  cursor: pointer;
  font-size: 14px;
}

button:hover {
  background: #314fb9;
}
</style>
