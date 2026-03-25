<script setup>
import { ref } from "vue";

// Stato dei campi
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
const attachments = ref([]);

const inquiryTypes = [
  "General Inquiry",
  "Bug Report",
  "Account Issue",
  "Ban Appeal",
  "Other",
];

const deviceTypes = ["Desktop", "Mobile", "Tablet", "Other"];

function onFileChange(event) {
  attachments.value = Array.from(event.target.files);
}

function submitForm() {
  const data = {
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
    attachments: attachments.value,
  };

  console.log("Form inviato:", data);
  alert("Form inviato! Guarda la console.");
}
</script>

<template>
  <div class="page">
    <!-- ░░░ BARRA BLU SUPERIORE ░░░ -->
    <header class="topbar">
      <div class="topbar-left">MAL</div>

      <div class="topbar-center">
        <input class="search" type="text" placeholder="Search" />
      </div>

      <div class="topbar-right">
        <a href="#">Back to MAL</a>
        <a href="#">Contact Us</a>
      </div>
    </header>

    <!-- Contenuto -->
    <h1>Contact Customer Support</h1>

    <form class="form" @submit.prevent="submitForm">
      <div class="field">
        <label>Your email address *</label>
        <input type="email" v-model="email" required />
      </div>

      <div class="field">
        <label>Subject *</label>
        <input type="text" v-model="subject" required />
      </div>

      <div class="field">
        <label>Description *</label>
        <textarea v-model="description" required></textarea>
      </div>

      <div class="field">
        <label>Inquiry Type *</label>
        <select v-model="inquiryType" required>
          <option value="" disabled>Select</option>
          <option v-for="type in inquiryTypes" :key="type" :value="type">
            {{ type }}
          </option>
        </select>
      </div>

      <div class="field">
        <label>Device Type *</label>
        <select v-model="deviceType" required>
          <option value="" disabled>Select</option>
          <option v-for="type in deviceTypes" :key="type" :value="type">
            {{ type }}
          </option>
        </select>
      </div>

      <div class="field">
        <label>Ban Type ID (optional)</label>
        <input type="text" v-model="banType" />
      </div>

      <div class="field">
        <label>Username (optional)</label>
        <input type="text" v-model="username" />
      </div>

      <div class="field">
        <label>App Version (optional)</label>
        <input type="text" v-model="appVersion" />
      </div>

      <div class="field">
        <label>OS Version (optional)</label>
        <input type="text" v-model="osVersion" />
      </div>

      <div class="field">
        <label>Please enter your device name. (optional)</label>
        <input type="text" v-model="deviceName" />
      </div>

      <div class="field">
        <label>User Agent (optional)</label>
        <input type="text" v-model="userAgent" />
      </div>

      <div class="field">
        <label>Attachments (optional)</label>
        <input type="file" multiple @change="onFileChange" />
        <small>Add file or drop files here</small>
      </div>

      <button class="submit">Submit</button>
    </form>

    <!-- ░░░ FOOTER CON ICONE ░░░ -->
    <footer class="footer">
      <a href="#" class="back">Back to MAL</a>

      <div class="icons">
        <!-- Icona X (Twitter) -->
        <svg viewBox="0 0 24 24">
          <path
            fill="#444"
            d="M22.46 6c-.77.35-1.6.58-2.46.69a4.3 4.3 0 0 0 1.88-2.37c-.82.49-1.72.84-2.67 1.03A4.27 4.27 0 0 0 16.11 4c-2.37 0-4.29 1.92-4.29 4.3 0 .34.04.67.11.98A12.15 12.15 0 0 1 3.15 5.15a4.3 4.3 0 0 0-.58 2.16c0 1.49.76 2.81 1.93 3.58a4.22 4.22 0 0 1-1.94-.54v.05c0 2.08 1.48 3.82 3.43 4.21-.36.1-.75.15-1.15.15-.28 0-.55-.03-.81-.08.55 1.72 2.15 2.97 4.05 3a8.61 8.61 0 0 1-5.32 1.83c-.34 0-.67-.02-1-.06A12.14 12.14 0 0 0 8.29 21c7.92 0 12.25-6.56 12.25-12.24v-.56A8.86 8.86 0 0 0 22.46 6z"
          />
        </svg>

        <!-- Icona Instagram -->
        <svg viewBox="0 0 24 24">
          <path
            fill="#444"
            d="M7 2C4.24 2 2 4.24 2 7v10c0 2.76 2.24 5 5 5h10c2.76 0 5-2.24 5-5V7c0-2.76-2.24-5-5-5H7zm10 2a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3V7a3 3 0 0 1 3-3h10zm-5 3a5 5 0 1 0 0 10 5 5 0 0 0 0-10zm6.5-.75a1.25 1.25 0 1 0 0 2.5 1.25 1.25 0 0 0 0-2.5z"
          />
        </svg>

        <!-- Icona Email -->
        <svg viewBox="0 0 24 24">
          <path
            fill="#444"
            d="M12 13 2 6.76V18h20V6.76L12 13zm0-2.2L22 4H2l10 6.8z"
          />
        </svg>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* ░░░ BARRA BLU ░░░ */
.topbar {
  background: #2e51a2;
  color: white;
  display: flex;
  align-items: center;
  padding: 10px 20px;
}

.topbar-left {
  font-weight: bold;
  margin-right: 20px;
}

.topbar-center {
  flex: 1;
}

.search {
  width: 100%;
  padding: 6px 10px;
  border-radius: 3px;
  border: none;
}

.topbar-right a {
  color: white;
  margin-left: 15px;
  text-decoration: none;
}

/* ░░░ CONTENUTO ░░░ */
.page {
  max-width: 900px;
  margin: 0 auto;
  padding: 25px;
}

h1 {
  font-size: 22px;
  margin-bottom: 25px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.field {
  display: flex;
  flex-direction: column;
}

label {
  font-size: 14px;
  margin-bottom: 5px;
}

input,
textarea,
select {
  border: 1px solid #c6c6c6;
  border-radius: 4px;
  padding: 10px;
}

textarea {
  min-height: 120px;
}

/* ░░░ BOTTONE ░░░ */
.submit {
  width: 110px;
  padding: 10px;
  background: #3b5fbf;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.submit:hover {
  background: #2d4fa1;
}

/* ░░░ FOOTER ░░░ */
.footer {
  margin-top: 40px;
  border-top: 1px solid #ddd;
  padding-top: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer .icons {
  display: flex;
  gap: 12px;
}

.footer svg {
  width: 22px;
  height: 22px;
  cursor: pointer;
}
</style>
