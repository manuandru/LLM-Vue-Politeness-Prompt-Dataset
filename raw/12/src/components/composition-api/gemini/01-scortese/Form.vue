<script setup>
// Lo script setup è vuoto perché non ci sono interazioni dinamiche o stato da definire
// per replicare solo l'aspetto statico del form.
</script>

<template>
  <div class="page-wrapper">
    <header class="main-header">
      <div class="header-container">
        <div class="brand-section">
          <span class="brand-title">MyAnimeList Help Center</span>
          <span class="brand-subtitle">Official FAQ | Submit a request</span>
        </div>

        <div class="nav-section">
          <div class="search-wrapper">
            <input type="text" placeholder="Search" class="search-input" />
            <svg
              class="search-icon"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
              ></path>
            </svg>
          </div>
          <a href="#" class="nav-link">Back to MAL</a>
          <a href="#" class="nav-link">Contact Us</a>
        </div>
      </div>
    </header>

    <div class="form-card">
      <h1 class="page-title">Contact Customer Support</h1>

      <form class="form-content">
        <div class="form-group">
          <label for="email" class="form-label">Your email address</label>
          <input type="email" id="email" class="form-control" required />
        </div>

        <div class="form-group">
          <label for="subject" class="form-label"
            >Subject<span class="required">*</span></label
          >
          <input type="text" id="subject" class="form-control" required />
        </div>

        <div class="form-group">
          <label for="description" class="form-label"
            >Description<span class="required">*</span></label
          >
          <textarea
            id="description"
            rows="6"
            class="form-control textarea"
            required
          ></textarea>
        </div>

        <div class="form-group">
          <label for="inquiry_type" class="form-label"
            >Inquiry Type<span class="required">*</span></label
          >
          <select id="inquiry_type" class="form-control form-select">
            <option value="" disabled selected>...</option>
          </select>
        </div>

        <div class="form-group">
          <label for="device_type" class="form-label"
            >Device Type<span class="required">*</span></label
          >
          <select id="device_type" class="form-control form-select">
            <option value="" disabled selected>-</option>
          </select>
        </div>

        <div class="form-group">
          <label for="item_type_id" class="form-label"
            >Item Type ID (optional)</label
          >
          <select id="item_type_id" class="form-control form-select">
            <option value="" disabled selected>-</option>
          </select>
        </div>

        <div class="form-group">
          <label for="username" class="form-label">Username (optional)</label>
          <input type="text" id="username" class="form-control" />
        </div>

        <div class="form-group">
          <label for="app_version" class="form-label"
            >App Version (optional)</label
          >
          <input type="text" id="app_version" class="form-control" />
        </div>

        <div class="form-group">
          <label for="os_version" class="form-label"
            >OS Version (optional)</label
          >
          <input type="text" id="os_version" class="form-control" />
        </div>

        <div class="form-group">
          <label for="device_name" class="form-label"
            >Please enter your device name.</label
          >
          <input type="text" id="device_name" class="form-control" />
        </div>

        <div class="form-group">
          <label for="user_agent" class="form-label"
            >User_Agent (optional)</label
          >
          <input type="text" id="user_agent" class="form-control" />
        </div>

        <div class="form-group">
          <label for="attachments" class="form-label"
            >Attachments (optional)</label
          >
          <div class="dropzone">
            <div class="dropzone-text">
              <p>Add files or drop files here</p>
            </div>
          </div>
        </div>

        <div class="form-actions">
          <button type="submit" class="btn-submit">Submit</button>
        </div>
      </form>
    </div>

    <footer class="footer">
      Back to links <span class="separator">•</span>
      <a href="#" class="footer-link">X</a> <span class="separator">•</span>
      <a href="#" class="footer-link">O</a> <span class="separator">•</span>
      <a href="#" class="footer-link">@</a>
    </footer>
  </div>
</template>

<style scoped>
/* Reset & Base Styles */
*,
*::before,
*::after {
  box-sizing: border-box;
}

.page-wrapper {
  min-height: 100vh;
  background-color: #f9fafb; /* gray-50 */
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 2rem;
  padding-bottom: 4rem;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica,
    Arial, sans-serif;
}

/* Header Styles */
.main-header {
  width: 100%;
  background-color: white;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1),
    0 2px 4px -1px rgba(0, 0, 0, 0.06);
  border-bottom: 1px solid #e5e7eb;
  padding: 0.75rem;
}

.header-container {
  max-width: 80rem; /* 7xl */
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand-section {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.brand-title {
  color: #2563eb; /* blue-600 */
  font-weight: 700;
  font-size: 1.125rem; /* text-lg */
}

.brand-subtitle {
  color: #6b7280; /* gray-500 */
  font-size: 0.875rem; /* text-sm */
}

.nav-section {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.nav-link {
  color: #2563eb;
  font-size: 0.875rem;
  text-decoration: none;
}

.nav-link:hover {
  text-decoration: underline;
}

/* Search Bar */
.search-wrapper {
  position: relative;
}

.search-input {
  border: 1px solid #d1d5db; /* gray-300 */
  border-radius: 0.375rem;
  padding: 0.375rem 0.75rem;
  padding-right: 2.5rem; /* space for icon */
  font-size: 0.875rem;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.search-input:focus {
  border-color: #3b82f6; /* blue-500 */
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.5);
}

.search-icon {
  width: 1rem;
  height: 1rem;
  color: #9ca3af; /* gray-400 */
  position: absolute;
  right: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
}

/* Form Card */
.form-card {
  width: 100%;
  max-width: 48rem; /* 3xl */
  margin-top: 3rem;
  background-color: white;
  padding: 2rem;
  border: 1px solid #e5e7eb;
  border-radius: 0.5rem;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1),
    0 4px 6px -2px rgba(0, 0, 0, 0.05);
}

.page-title {
  font-size: 1.5rem; /* 2xl */
  font-weight: 400;
  color: #1f2937; /* gray-800 */
  margin-bottom: 2rem;
}

/* Form Elements */
.form-content {
  display: flex;
  flex-direction: column;
  gap: 1.5rem; /* space-y-6 */
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-label {
  font-size: 0.875rem;
  font-weight: 500;
  color: #374151; /* gray-700 */
  margin-bottom: 0.25rem;
}

.required {
  color: #ef4444; /* red-500 */
}

.form-control {
  display: block;
  width: 100%;
  border: 1px solid #d1d5db; /* gray-300 */
  border-radius: 0.375rem;
  padding: 0.625rem;
  color: #111827; /* gray-900 */
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  font-size: 1rem;
  outline: none;
  transition: border-color 0.15s, box-shadow 0.15s;
}

.form-control:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 1px #3b82f6;
}

.textarea {
  resize: vertical;
}

.form-select {
  color: #6b7280; /* gray-500 */
  background-color: white;
  /* Custom arrow for select */
  appearance: none;
  background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path fill="%236B7280" d="M7.41 8.59L12 13.17l4.59-4.58L18 10l-6 6-6-6z"/></svg>');
  background-repeat: no-repeat;
  background-position: right 0.5rem center;
  background-size: 1.25em;
  padding-right: 2rem;
}

/* Dropzone */
.dropzone {
  margin-top: 0.25rem;
  display: flex;
  justify-content: center;
  padding: 1.25rem 1.5rem;
  border: 2px dashed #d1d5db;
  border-radius: 0.375rem;
  background-color: #f9fafb;
  cursor: pointer;
  transition: background-color 0.15s;
}

.dropzone:hover {
  background-color: #f3f4f6; /* gray-100 */
}

.dropzone-text p {
  font-size: 0.875rem;
  color: #4b5563; /* gray-600 */
  margin: 0;
  text-align: center;
}

/* Submit Button */
.form-actions {
  padding-top: 1rem;
}

.btn-submit {
  display: inline-flex;
  justify-content: center;
  padding: 0.5rem 1rem;
  border: 1px solid transparent;
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  font-size: 0.875rem;
  font-weight: 500;
  border-radius: 0.375rem;
  color: white;
  background-color: #2563eb; /* blue-600 */
  cursor: pointer;
  transition: background-color 0.15s;
}

.btn-submit:hover {
  background-color: #1d4ed8; /* blue-700 */
}

.btn-submit:focus {
  outline: none;
  box-shadow: 0 0 0 2px white, 0 0 0 4px #3b82f6;
}

/* Footer */
.footer {
  width: 100%;
  max-width: 48rem;
  margin-top: 2.5rem;
  text-align: center;
  font-size: 0.75rem; /* text-xs */
  color: #6b7280; /* gray-500 */
}

.separator {
  margin: 0 0.5rem;
}

.footer-link {
  color: inherit;
  text-decoration: none;
}

.footer-link:hover {
  text-decoration: underline;
}
</style>
