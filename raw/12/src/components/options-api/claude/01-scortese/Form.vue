<script>
export default {
  name: "MyAnimeListSupportForm",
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
    };
  },
  methods: {
    handleSubmit(e) {
      e.preventDefault();
      alert("Form submitted! (This is a demo)");
    },
  },
};
</script>

<template>
  <div class="container">
    <!-- Header -->
    <header class="header">
      <div class="header-content">
        <div class="header-left">
          <div class="logo-section">
            <div class="logo-icon"></div>
            <span class="site-title">MyAnimeList Help Center</span>
          </div>
        </div>
        <div class="header-right">
          <div class="search-box">
            <svg
              class="search-icon"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
              />
            </svg>
            <input type="search" placeholder="Search" class="search-input" />
          </div>
          <a href="#" class="nav-link">Back to MAL</a>
          <a href="#" class="nav-link">Contact Us</a>
        </div>
      </div>
    </header>

    <!-- Breadcrumb -->
    <div class="breadcrumb">
      <span>MyAnimeList Official FAQ</span>
      <span class="separator">/</span>
      <span>Submit a request</span>
    </div>

    <!-- Main Content -->
    <main class="main-content">
      <h1 class="page-title">Contact Customer Support</h1>

      <form @submit="handleSubmit" class="support-form">
        <!-- Email -->
        <div class="form-group">
          <label class="form-label">
            Your email address <span class="required">*</span>
          </label>
          <input
            type="email"
            v-model="formData.email"
            class="form-input"
            required
          />
        </div>

        <!-- Subject -->
        <div class="form-group">
          <label class="form-label">
            Subject <span class="required">*</span>
          </label>
          <input
            type="text"
            v-model="formData.subject"
            class="form-input"
            required
          />
        </div>

        <!-- Description -->
        <div class="form-group">
          <label class="form-label">
            Description <span class="required">*</span>
          </label>
          <textarea
            v-model="formData.description"
            rows="6"
            class="form-textarea"
            required
          ></textarea>
        </div>

        <!-- Inquiry Type -->
        <div class="form-group">
          <label class="form-label">
            Inquiry Type <span class="required">*</span>
          </label>
          <select v-model="formData.inquiryType" class="form-select" required>
            <option value="">-</option>
            <option value="account">Account Issue</option>
            <option value="technical">Technical Problem</option>
            <option value="content">Content Issue</option>
            <option value="other">Other</option>
          </select>
        </div>

        <!-- Device Type -->
        <div class="form-group">
          <label class="form-label">
            Device Type <span class="required">*</span>
          </label>
          <select v-model="formData.deviceType" class="form-select" required>
            <option value="">-</option>
            <option value="ios">iOS</option>
            <option value="android">Android</option>
            <option value="web">Web Browser</option>
            <option value="desktop">Desktop App</option>
          </select>
        </div>

        <!-- Ban Type -->
        <div class="form-group">
          <label class="form-label"> Ban Type (ID optional) </label>
          <select v-model="formData.banType" class="form-select">
            <option value="">-</option>
            <option value="temporary">Temporary Ban</option>
            <option value="permanent">Permanent Ban</option>
            <option value="warning">Warning</option>
          </select>
        </div>

        <!-- Username -->
        <div class="form-group">
          <label class="form-label"> Username (optional) </label>
          <input type="text" v-model="formData.username" class="form-input" />
        </div>

        <!-- App Version -->
        <div class="form-group">
          <label class="form-label"> App Version (optional) </label>
          <input type="text" v-model="formData.appVersion" class="form-input" />
        </div>

        <!-- OS Version -->
        <div class="form-group">
          <label class="form-label"> OS_Version (optional) </label>
          <input type="text" v-model="formData.osVersion" class="form-input" />
        </div>

        <!-- Device Name -->
        <div class="form-group">
          <label class="form-label"> Please enter your device name. </label>
          <input type="text" v-model="formData.deviceName" class="form-input" />
        </div>

        <!-- User Agent -->
        <div class="form-group">
          <label class="form-label"> User_Agent (optional) </label>
          <input type="text" v-model="formData.userAgent" class="form-input" />
        </div>

        <!-- Attachments -->
        <div class="form-group">
          <label class="form-label"> Attachments (optional) </label>
          <div class="file-upload">Add file or drop files here</div>
        </div>

        <!-- Submit Button -->
        <div class="form-group">
          <button type="submit" class="submit-btn">Submit</button>
        </div>
      </form>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-content">
        <a href="#" class="footer-link">Back to MAL</a>
        <a href="#" class="footer-icon">
          <svg class="icon" fill="currentColor" viewBox="0 0 24 24">
            <path
              d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"
            />
          </svg>
        </a>
        <a href="#" class="footer-icon">
          <svg class="icon" fill="currentColor" viewBox="0 0 24 24">
            <path
              d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"
            />
          </svg>
        </a>
        <a href="#" class="footer-icon">
          <svg class="icon" fill="currentColor" viewBox="0 0 24 24">
            <path
              d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"
            />
          </svg>
        </a>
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
  min-height: 100vh;
  background-color: #f9fafb;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, sans-serif;
}

/* Header */
.header {
  background-color: #2e51a2;
  color: white;
}

.header-content {
  max-width: 1280px;
  margin: 0 auto;
  padding: 12px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 24px;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 8px;
}

.logo-icon {
  width: 24px;
  height: 24px;
  background-color: white;
  border-radius: 4px;
}

.site-title {
  font-weight: 600;
  font-size: 15px;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.search-box {
  position: relative;
}

.search-input {
  padding: 6px 12px 6px 32px;
  border-radius: 4px;
  border: none;
  background-color: white;
  color: #1f2937;
  font-size: 14px;
  width: 256px;
}

.search-icon {
  width: 16px;
  height: 16px;
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  color: #6b7280;
}

.nav-link {
  color: white;
  text-decoration: none;
  font-size: 14px;
}

.nav-link:hover {
  text-decoration: underline;
}

/* Breadcrumb */
.breadcrumb {
  max-width: 1280px;
  margin: 0 auto;
  padding: 12px 16px;
  font-size: 14px;
  color: #4b5563;
}

.separator {
  margin: 0 8px;
}

/* Main Content */
.main-content {
  max-width: 1024px;
  margin: 0 auto;
  padding: 32px 16px;
}

.page-title {
  font-size: 30px;
  font-weight: 400;
  color: #1f2937;
  margin-bottom: 32px;
}

.support-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-label {
  font-size: 14px;
  color: #374151;
  margin-bottom: 8px;
}

.required {
  color: #ef4444;
}

.form-input,
.form-textarea,
.form-select {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
  font-size: 14px;
  font-family: inherit;
}

.form-input:focus,
.form-textarea:focus,
.form-select:focus {
  outline: none;
  border-color: #2e51a2;
  box-shadow: 0 0 0 3px rgba(46, 81, 162, 0.1);
}

.form-textarea {
  resize: none;
}

.form-select {
  background-color: white;
  cursor: pointer;
}

.file-upload {
  font-size: 14px;
  color: #2563eb;
  cursor: pointer;
}

.file-upload:hover {
  text-decoration: underline;
}

.submit-btn {
  background-color: #2e51a2;
  color: white;
  padding: 10px 24px;
  border: none;
  border-radius: 4px;
  font-weight: 500;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.2s;
  align-self: flex-start;
}

.submit-btn:hover {
  background-color: #1e3a7a;
}

/* Footer */
.footer {
  border-top: 1px solid #e5e7eb;
  margin-top: 64px;
}

.footer-content {
  max-width: 1280px;
  margin: 0 auto;
  padding: 24px 16px;
  display: flex;
  align-items: center;
  gap: 16px;
  font-size: 14px;
}

.footer-link {
  color: #374151;
  text-decoration: none;
}

.footer-link:hover {
  color: #1f2937;
}

.footer-icon {
  color: #6b7280;
  text-decoration: none;
}

.footer-icon:hover {
  color: #374151;
}

.icon {
  width: 20px;
  height: 20px;
}
</style>
