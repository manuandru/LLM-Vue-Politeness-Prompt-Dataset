<script>
export default {
  name: "ContactForm",
  data() {
    return {
      formData: {
        email: "",
        subject: "",
        description: "",
        inquiryType: "",
        deviceType: "",
        banType: "",
        username: "",
        appVersion: "",
        osVersion: "",
        deviceName: "",
        userAgent: "",
      },
      attachments: [],
      errors: {},
      submitted: false,
    };
  },
  methods: {
    handleFileChange(event) {
      const files = Array.from(event.target.files);
      const newAttachments = files.map((file) => ({
        id: Math.random().toString(36).substr(2, 9),
        name: file.name,
        size: (file.size / 1024).toFixed(2) + " KB",
      }));
      this.attachments = [...this.attachments, ...newAttachments];
    },
    removeAttachment(id) {
      this.attachments = this.attachments.filter((att) => att.id !== id);
    },
    validateForm() {
      this.errors = {};

      if (!this.formData.email.trim()) {
        this.errors.email = "Email is required";
      } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(this.formData.email)) {
        this.errors.email = "Invalid email format";
      }

      if (!this.formData.subject.trim()) {
        this.errors.subject = "Subject is required";
      }

      if (!this.formData.description.trim()) {
        this.errors.description = "Description is required";
      }

      if (!this.formData.inquiryType) {
        this.errors.inquiryType = "Please select an inquiry type";
      }

      if (!this.formData.deviceType) {
        this.errors.deviceType = "Please select a device type";
      }

      return Object.keys(this.errors).length === 0;
    },
    handleSubmit() {
      if (this.validateForm()) {
        this.submitted = true;

        setTimeout(() => {
          this.submitted = false;
          this.formData = {
            email: "",
            subject: "",
            description: "",
            inquiryType: "",
            deviceType: "",
            banType: "",
            username: "",
            appVersion: "",
            osVersion: "",
            deviceName: "",
            userAgent: "",
          };
          this.attachments = [];
        }, 3000);
      }
    },
    triggerFileInput() {
      this.$refs.fileInput.click();
    },
  },
};
</script>

<template>
  <div id="app">
    <!-- Header -->
    <header class="header">
      <div class="header-content">
        <div class="header-title">
          <span>📧</span>
          <span>MyAnimeList Help Center</span>
        </div>
        <nav class="header-nav">
          <a href="#">Back to MAL</a>
          <a href="#">Contact Us</a>
        </nav>
      </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <div class="form-container">
        <!-- Breadcrumb -->
        <div class="breadcrumb">
          <a href="#">MyAnimeList Official FAQ</a> / Submit a request
        </div>

        <!-- Page Title -->
        <h1 class="page-title">Contact Customer Support</h1>

        <!-- Success Message -->
        <div v-if="submitted" class="success-message">
          <span>✓</span>
          <span>Your request has been submitted successfully!</span>
        </div>

        <!-- Form -->
        <div @submit.prevent="handleSubmit">
          <!-- Email -->
          <div class="form-group">
            <label class="form-label">
              Your email address<span class="required">*</span>
            </label>
            <input
              type="email"
              v-model="formData.email"
              class="form-input"
              :class="{ error: errors.email }"
              placeholder="your.email@example.com"
            />
            <div v-if="errors.email" class="error-message">
              {{ errors.email }}
            </div>
          </div>

          <!-- Subject -->
          <div class="form-group">
            <label class="form-label">
              Subject<span class="required">*</span>
            </label>
            <input
              type="text"
              v-model="formData.subject"
              class="form-input"
              :class="{ error: errors.subject }"
              placeholder="Brief description of your issue"
            />
            <div v-if="errors.subject" class="error-message">
              {{ errors.subject }}
            </div>
          </div>

          <!-- Description -->
          <div class="form-group">
            <label class="form-label">
              Description<span class="required">*</span>
            </label>
            <textarea
              v-model="formData.description"
              class="form-textarea"
              :class="{ error: errors.description }"
              placeholder="Please provide detailed information about your issue..."
            ></textarea>
            <div v-if="errors.description" class="error-message">
              {{ errors.description }}
            </div>
          </div>

          <!-- Inquiry Type -->
          <div class="form-group">
            <label class="form-label">
              Inquiry Type<span class="required">*</span>
            </label>
            <select
              v-model="formData.inquiryType"
              class="form-select"
              :class="{ error: errors.inquiryType }"
            >
              <option value="">Select an inquiry type</option>
              <option value="technical">Technical Issue</option>
              <option value="account">Account Problem</option>
              <option value="ban">Ban Appeal</option>
              <option value="feature">Feature Request</option>
              <option value="general">General Question</option>
              <option value="other">Other</option>
            </select>
            <div v-if="errors.inquiryType" class="error-message">
              {{ errors.inquiryType }}
            </div>
          </div>

          <!-- Device Type -->
          <div class="form-group">
            <label class="form-label">
              Device Type<span class="required">*</span>
            </label>
            <select
              v-model="formData.deviceType"
              class="form-select"
              :class="{ error: errors.deviceType }"
            >
              <option value="">Select device type</option>
              <option value="desktop">Desktop</option>
              <option value="ios">Mobile - iOS</option>
              <option value="android">Mobile - Android</option>
              <option value="tablet">Tablet</option>
              <option value="other">Other</option>
            </select>
            <div v-if="errors.deviceType" class="error-message">
              {{ errors.deviceType }}
            </div>
          </div>

          <!-- Ban Type -->
          <div class="form-group">
            <label class="form-label">Ban Type ID (optional)</label>
            <select v-model="formData.banType" class="form-select">
              <option value="">Select ban type</option>
              <option value="account">Account Ban</option>
              <option value="ip">IP Ban</option>
              <option value="temporary">Temporary Suspension</option>
              <option value="content">Content Removal</option>
              <option value="other">Other</option>
            </select>
          </div>

          <!-- Username -->
          <div class="form-group">
            <label class="form-label">Username (optional)</label>
            <input
              type="text"
              v-model="formData.username"
              class="form-input"
              placeholder="Your MyAnimeList username"
            />
          </div>

          <!-- App Version -->
          <div class="form-group">
            <label class="form-label">App Version (optional)</label>
            <input
              type="text"
              v-model="formData.appVersion"
              class="form-input"
              placeholder="e.g., 3.2.1"
            />
          </div>

          <!-- OS Version -->
          <div class="form-group">
            <label class="form-label">OS_Version (optional)</label>
            <input
              type="text"
              v-model="formData.osVersion"
              class="form-input"
              placeholder="e.g., iOS 17.1, Android 14"
            />
          </div>

          <!-- Device Name -->
          <div class="form-group">
            <label class="form-label">Please enter your device name</label>
            <input
              type="text"
              v-model="formData.deviceName"
              class="form-input"
              placeholder="e.g., iPhone 15 Pro, Samsung Galaxy S24"
            />
          </div>

          <!-- User Agent -->
          <div class="form-group">
            <label class="form-label">User_Agent (optional)</label>
            <input
              type="text"
              v-model="formData.userAgent"
              class="form-input"
              placeholder="Browser user agent string"
            />
          </div>

          <!-- Attachments -->
          <div class="form-group">
            <label class="form-label">Attachments (optional)</label>
            <div class="file-upload-area" @click="triggerFileInput">
              <div class="file-icon">📎</div>
              <div class="file-upload-text">
                <span class="file-upload-link">Add file</span> or drop files
                here
              </div>
              <input
                type="file"
                ref="fileInput"
                multiple
                @change="handleFileChange"
                style="display: none"
              />
            </div>
            <div v-if="attachments.length > 0" class="attachments-list">
              <div
                v-for="attachment in attachments"
                :key="attachment.id"
                class="attachment-item"
              >
                <div class="attachment-info">
                  <span>📄</span>
                  <span>{{ attachment.name }}</span>
                  <span class="attachment-size">({{ attachment.size }})</span>
                </div>
                <button
                  type="button"
                  class="remove-btn"
                  @click="removeAttachment(attachment.id)"
                >
                  ×
                </button>
              </div>
            </div>
          </div>

          <!-- Submit Button -->
          <button type="button" class="submit-btn" @click="handleSubmit">
            <span>📤</span>
            <span>Submit</span>
          </button>
        </div>
      </div>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-content">
        <span>Back to MAL</span>
        <div class="footer-links">
          <a href="#">Facebook</a>
          <a href="#">Twitter</a>
          <a href="#">Instagram</a>
          <a href="#">YouTube</a>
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

#app {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
    Ubuntu, Cantarell, sans-serif;
  background: linear-gradient(135deg, #e3f2fd 0%, #e8eaf6 100%);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background: linear-gradient(90deg, #1565c0 0%, #3949ab 100%);
  color: white;
  padding: 1rem 2rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.5rem;
  font-weight: bold;
}

.header-nav {
  display: flex;
  gap: 1.5rem;
  font-size: 0.9rem;
}

.header-nav a {
  color: white;
  text-decoration: none;
  transition: opacity 0.2s;
}

.header-nav a:hover {
  opacity: 0.8;
}

.main-content {
  flex: 1;
  max-width: 900px;
  margin: 2rem auto;
  padding: 0 1rem;
  width: 100%;
}

.form-container {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  padding: 2.5rem;
}

.breadcrumb {
  font-size: 0.85rem;
  color: #666;
  margin-bottom: 0.5rem;
}

.breadcrumb a {
  color: #1565c0;
  text-decoration: none;
}

.breadcrumb a:hover {
  text-decoration: underline;
}

.page-title {
  font-size: 2rem;
  color: #333;
  margin-bottom: 2rem;
  font-weight: bold;
}

.success-message {
  background: #e8f5e9;
  border: 1px solid #4caf50;
  color: #2e7d32;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-label {
  display: block;
  font-size: 0.9rem;
  font-weight: 500;
  color: #444;
  margin-bottom: 0.5rem;
}

.required {
  color: #d32f2f;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: all 0.2s;
  font-family: inherit;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #1565c0;
  box-shadow: 0 0 0 3px rgba(21, 101, 192, 0.1);
}

.form-input.error,
.form-select.error,
.form-textarea.error {
  border-color: #d32f2f;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.error-message {
  color: #d32f2f;
  font-size: 0.85rem;
  margin-top: 0.4rem;
}

.file-upload-area {
  border: 2px dashed #ddd;
  border-radius: 8px;
  padding: 2rem;
  text-align: center;
  transition: border-color 0.2s;
  cursor: pointer;
}

.file-upload-area:hover {
  border-color: #1565c0;
}

.file-icon {
  font-size: 2rem;
  color: #999;
  margin-bottom: 0.5rem;
}

.file-upload-text {
  color: #666;
  font-size: 0.9rem;
}

.file-upload-link {
  color: #1565c0;
  font-weight: 500;
}

.attachments-list {
  margin-top: 1rem;
}

.attachment-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #f5f5f5;
  padding: 0.75rem;
  border-radius: 6px;
  margin-bottom: 0.5rem;
}

.attachment-info {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  color: #555;
}

.attachment-size {
  color: #999;
  font-size: 0.8rem;
}

.remove-btn {
  background: none;
  border: none;
  color: #d32f2f;
  cursor: pointer;
  font-size: 1.2rem;
  padding: 0.25rem;
  transition: opacity 0.2s;
}

.remove-btn:hover {
  opacity: 0.7;
}

.submit-btn {
  width: 100%;
  background: linear-gradient(90deg, #1565c0 0%, #3949ab 100%);
  color: white;
  border: none;
  padding: 1rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(21, 101, 192, 0.3);
}

.submit-btn:active {
  transform: translateY(0);
}

.footer {
  background: white;
  border-top: 1px solid #e0e0e0;
  padding: 1.5rem 2rem;
  margin-top: auto;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.9rem;
  color: #666;
}

.footer-links {
  display: flex;
  gap: 1.5rem;
}

.footer-links a {
  color: #666;
  text-decoration: none;
  transition: color 0.2s;
}

.footer-links a:hover {
  color: #1565c0;
}

@media (max-width: 768px) {
  .header-content,
  .footer-content {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }

  .form-container {
    padding: 1.5rem;
  }
}
</style>
