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
const attachments = ref([]);

const inquiryTypes = [
  "Account Issue",
  "Technical Problem",
  "Billing Question",
  "Feature Request",
  "General Inquiry",
];

const deviceTypes = ["Mobile", "Desktop", "Tablet", "Other"];

const banTypes = [
  "Temporary Ban",
  "Permanent Ban",
  "Shadow Ban",
  "Not Applicable",
];

const handleFileChange = (event) => {
  const files = Array.from(event.target.files);
  attachments.value = files;
};

const handleSubmit = () => {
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
    attachments: attachments.value.map((f) => f.name),
  };

  console.log("Form submitted:", formData);
  alert("Form inviato con successo! Controlla la console per i dettagli.");
};
</script>

<template>
  <div class="container">
    <header class="header">
      <div class="logo">MAL MyAnimeList Help Center</div>
      <div class="nav">
        <input type="text" placeholder="Search" class="search-input" />
        <a href="#" class="link">Back to MAL</a>
        <a href="#" class="link">Contact Us</a>
      </div>
    </header>

    <div class="breadcrumb">MyAnimeList Official FAQ / Submit a request</div>

    <main class="main-content">
      <h1>Contact Customer Support</h1>

      <form @submit.prevent="handleSubmit" class="form">
        <div class="form-group">
          <label for="email">Your email address*</label>
          <input
            id="email"
            v-model="email"
            type="email"
            required
            class="input"
          />
        </div>

        <div class="form-group">
          <label for="subject">Subject*</label>
          <input
            id="subject"
            v-model="subject"
            type="text"
            required
            class="input"
          />
        </div>

        <div class="form-group">
          <label for="description">Description*</label>
          <textarea
            id="description"
            v-model="description"
            required
            rows="6"
            class="textarea"
          ></textarea>
        </div>

        <div class="form-group">
          <label for="inquiryType">Inquiry Type*</label>
          <select
            id="inquiryType"
            v-model="inquiryType"
            required
            class="select"
          >
            <option value="">-</option>
            <option v-for="type in inquiryTypes" :key="type" :value="type">
              {{ type }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="deviceType">Device Type*</label>
          <select id="deviceType" v-model="deviceType" required class="select">
            <option value="">-</option>
            <option v-for="device in deviceTypes" :key="device" :value="device">
              {{ device }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="banType">Ban Type ID (optional)</label>
          <select id="banType" v-model="banType" class="select">
            <option value="">-</option>
            <option v-for="ban in banTypes" :key="ban" :value="ban">
              {{ ban }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="username">Username (optional)</label>
          <input id="username" v-model="username" type="text" class="input" />
        </div>

        <div class="form-group">
          <label for="appVersion">App Version (optional)</label>
          <input
            id="appVersion"
            v-model="appVersion"
            type="text"
            class="input"
          />
        </div>

        <div class="form-group">
          <label for="osVersion">OS_Version (optional)</label>
          <input id="osVersion" v-model="osVersion" type="text" class="input" />
        </div>

        <div class="form-group">
          <label for="deviceName">Please enter your device name</label>
          <input
            id="deviceName"
            v-model="deviceName"
            type="text"
            class="input"
          />
        </div>

        <div class="form-group">
          <label for="userAgent">User_Agent (optional)</label>
          <input id="userAgent" v-model="userAgent" type="text" class="input" />
        </div>

        <div class="form-group">
          <label for="attachments">Attachments (optional)</label>
          <input
            id="attachments"
            type="file"
            multiple
            @change="handleFileChange"
            class="file-input"
          />
          <p class="file-hint">Add file or drop files here</p>
        </div>

        <button type="submit" class="submit-btn">Submit</button>
      </form>
    </main>

    <footer class="footer">
      <div class="footer-content">
        <span>Back to MAL</span>
        <div class="social-links">
          <a href="#" aria-label="Facebook">f</a>
          <a href="#" aria-label="Twitter">𝕏</a>
          <a href="#" aria-label="Instagram">📷</a>
          <a href="#" aria-label="YouTube">▶</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
    Ubuntu, Cantarell, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f5f5f5;
}

.header {
  background-color: #2e51a2;
  color: white;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-weight: bold;
  font-size: 1.1rem;
}

.nav {
  display: flex;
  gap: 1.5rem;
  align-items: center;
}

.search-input {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  width: 250px;
}

.link {
  color: white;
  text-decoration: none;
  font-size: 0.9rem;
}

.link:hover {
  text-decoration: underline;
}

.breadcrumb {
  background-color: white;
  padding: 0.75rem 2rem;
  font-size: 0.85rem;
  color: #666;
  border-bottom: 1px solid #e0e0e0;
}

.main-content {
  flex: 1;
  max-width: 800px;
  margin: 2rem auto;
  padding: 0 2rem;
  width: 100%;
}

h1 {
  margin-bottom: 2rem;
  color: #333;
  font-size: 1.8rem;
}

.form {
  background-color: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  color: #333;
  font-weight: 500;
  font-size: 0.9rem;
}

.input,
.textarea,
.select {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.95rem;
  font-family: inherit;
  transition: border-color 0.2s;
}

.input:focus,
.textarea:focus,
.select:focus {
  outline: none;
  border-color: #2e51a2;
}

.textarea {
  resize: vertical;
}

.file-input {
  width: 100%;
  padding: 0.5rem;
  border: 2px dashed #ccc;
  border-radius: 4px;
  cursor: pointer;
}

.file-hint {
  margin-top: 0.5rem;
  font-size: 0.85rem;
  color: #666;
}

.submit-btn {
  background-color: #2e51a2;
  color: white;
  padding: 0.75rem 2rem;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #1e3a7a;
}

.footer {
  background-color: white;
  border-top: 1px solid #e0e0e0;
  padding: 1.5rem 2rem;
  margin-top: auto;
}

.footer-content {
  max-width: 800px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #666;
  font-size: 0.9rem;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-links a {
  color: #666;
  text-decoration: none;
  font-size: 1.2rem;
}

.social-links a:hover {
  color: #2e51a2;
}

@media (max-width: 768px) {
  .header {
    flex-direction: column;
    gap: 1rem;
  }

  .nav {
    flex-direction: column;
    width: 100%;
  }

  .search-input {
    width: 100%;
  }

  .main-content {
    padding: 0 1rem;
  }

  .form {
    padding: 1.5rem;
  }
}
</style>
