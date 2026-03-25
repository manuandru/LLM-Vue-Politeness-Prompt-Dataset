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
  "Technical Issue",
  "Account Problem",
  "Billing Question",
  "Feature Request",
  "General Inquiry",
];

const deviceTypes = ["iOS", "Android", "Web Browser", "Desktop App"];

const banTypes = ["Account Ban", "Chat Ban", "Feature Ban", "Not Applicable"];

const handleFileChange = (event) => {
  const files = Array.from(event.target.files);
  attachments.value = [...attachments.value, ...files];
};

const removeFile = (index) => {
  attachments.value = attachments.value.filter((_, i) => i !== index);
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
  alert("Form submitted successfully! Check console for details.");
};
</script>

<template>
  <div class="app-container">
    <header class="header">
      <div class="header-content">
        <div class="logo">
          <span class="logo-icon">MAL</span>
          <span class="logo-text">MyAnimeList Help Center</span>
        </div>
        <div class="header-right">
          <input type="search" placeholder="Search" class="search-input" />
          <a href="#" class="header-link">Back to MAL</a>
          <a href="#" class="header-link">Contact Us</a>
        </div>
      </div>
    </header>

    <nav class="breadcrumb">
      <a href="#">MyAnimeList Official FAQ</a>
      <span class="separator">/</span>
      <span>Submit a request</span>
    </nav>

    <main class="main-content">
      <h1 class="page-title">Contact Customer Support</h1>

      <form @submit.prevent="handleSubmit" class="contact-form">
        <div class="form-group">
          <label for="email" class="form-label">Your email address *</label>
          <input
            id="email"
            v-model="email"
            type="email"
            class="form-input"
            required
          />
        </div>

        <div class="form-group">
          <label for="subject" class="form-label">Subject *</label>
          <input
            id="subject"
            v-model="subject"
            type="text"
            class="form-input"
            required
          />
        </div>

        <div class="form-group">
          <label for="description" class="form-label">Description *</label>
          <textarea
            id="description"
            v-model="description"
            class="form-textarea"
            rows="6"
            required
          ></textarea>
        </div>

        <div class="form-group">
          <label for="inquiryType" class="form-label">Inquiry Type *</label>
          <select
            id="inquiryType"
            v-model="inquiryType"
            class="form-select"
            required
          >
            <option value="" disabled>-</option>
            <option v-for="type in inquiryTypes" :key="type" :value="type">
              {{ type }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="deviceType" class="form-label">Device Type *</label>
          <select
            id="deviceType"
            v-model="deviceType"
            class="form-select"
            required
          >
            <option value="" disabled>-</option>
            <option v-for="device in deviceTypes" :key="device" :value="device">
              {{ device }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="banType" class="form-label"
            >Ban Type (ID) (optional)</label
          >
          <select id="banType" v-model="banType" class="form-select">
            <option value="">-</option>
            <option v-for="ban in banTypes" :key="ban" :value="ban">
              {{ ban }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="username" class="form-label">Username (optional)</label>
          <input
            id="username"
            v-model="username"
            type="text"
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="appVersion" class="form-label"
            >App Version (optional)</label
          >
          <input
            id="appVersion"
            v-model="appVersion"
            type="text"
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="osVersion" class="form-label"
            >OS_Version (optional)</label
          >
          <input
            id="osVersion"
            v-model="osVersion"
            type="text"
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="deviceName" class="form-label"
            >Please enter your device name</label
          >
          <input
            id="deviceName"
            v-model="deviceName"
            type="text"
            class="form-input"
            placeholder="User_Agent (optional)"
          />
        </div>

        <div class="form-group">
          <label for="userAgent" class="form-label"
            >User_Agent (optional)</label
          >
          <input
            id="userAgent"
            v-model="userAgent"
            type="text"
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label class="form-label">Attachments (optional)</label>
          <div class="file-upload-area">
            <input
              type="file"
              id="fileInput"
              multiple
              @change="handleFileChange"
              class="file-input"
            />
            <label for="fileInput" class="file-label">
              Add file or drop files here
            </label>
          </div>
          <div v-if="attachments.length > 0" class="file-list">
            <div
              v-for="(file, index) in attachments"
              :key="index"
              class="file-item"
            >
              <span>{{ file.name }}</span>
              <button
                type="button"
                @click="removeFile(index)"
                class="remove-btn"
              >
                ×
              </button>
            </div>
          </div>
        </div>

        <button type="submit" class="submit-btn">Submit</button>
      </form>
    </main>

    <footer class="footer">
      <div class="footer-content">
        <a href="#" class="footer-link">Back to MAL</a>
        <div class="social-links">
          <a href="#" class="social-icon">f</a>
          <a href="#" class="social-icon">𝕏</a>
          <a href="#" class="social-icon">in</a>
          <a href="#" class="social-icon">▶</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, sans-serif;
  background-color: #f5f5f5;
}

.header {
  background-color: #2e51a2;
  color: white;
  padding: 0.75rem 1.5rem;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 600;
}

.logo-icon {
  background-color: white;
  color: #2e51a2;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-weight: bold;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.search-input {
  padding: 0.4rem 0.75rem;
  border: none;
  border-radius: 4px;
  width: 200px;
}

.header-link {
  color: white;
  text-decoration: none;
  font-size: 0.9rem;
}

.header-link:hover {
  text-decoration: underline;
}

.breadcrumb {
  background-color: white;
  padding: 0.75rem 1.5rem;
  border-bottom: 1px solid #e0e0e0;
  font-size: 0.9rem;
}

.breadcrumb a {
  color: #2e51a2;
  text-decoration: none;
}

.breadcrumb a:hover {
  text-decoration: underline;
}

.separator {
  margin: 0 0.5rem;
  color: #999;
}

.main-content {
  flex: 1;
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
  width: 100%;
}

.page-title {
  font-size: 1.75rem;
  margin-bottom: 2rem;
  color: #333;
}

.contact-form {
  background-color: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
  font-size: 0.95rem;
}

.form-input,
.form-textarea,
.form-select {
  width: 100%;
  padding: 0.625rem;
  border: 1px solid #d0d0d0;
  border-radius: 4px;
  font-size: 0.95rem;
  font-family: inherit;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-textarea:focus,
.form-select:focus {
  outline: none;
  border-color: #2e51a2;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.form-select {
  cursor: pointer;
  background-color: white;
}

.file-upload-area {
  border: 2px dashed #d0d0d0;
  border-radius: 4px;
  padding: 2rem;
  text-align: center;
  transition: border-color 0.2s;
}

.file-upload-area:hover {
  border-color: #2e51a2;
}

.file-input {
  display: none;
}

.file-label {
  cursor: pointer;
  color: #2e51a2;
  font-weight: 500;
}

.file-list {
  margin-top: 1rem;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background-color: #f5f5f5;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}

.remove-btn {
  background: none;
  border: none;
  color: #999;
  font-size: 1.5rem;
  cursor: pointer;
  padding: 0 0.5rem;
  line-height: 1;
}

.remove-btn:hover {
  color: #e74c3c;
}

.submit-btn {
  background-color: #2e51a2;
  color: white;
  border: none;
  padding: 0.75rem 2rem;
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
  padding: 1.5rem;
  margin-top: auto;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer-link {
  color: #2e51a2;
  text-decoration: none;
}

.footer-link:hover {
  text-decoration: underline;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background-color: #f0f0f0;
  color: #333;
  text-decoration: none;
  font-weight: bold;
  transition: background-color 0.2s;
}

.social-icon:hover {
  background-color: #e0e0e0;
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 1rem;
  }

  .header-right {
    width: 100%;
    justify-content: space-between;
  }

  .search-input {
    flex: 1;
  }

  .footer-content {
    flex-direction: column;
    gap: 1rem;
  }
}
</style>
