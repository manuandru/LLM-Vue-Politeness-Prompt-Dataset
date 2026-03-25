<template>
  <div class="contact-page">
    <!-- Header Section -->
    <div class="header-section">
      <div class="header-overlay">
        <div class="header-content">
          <div class="logo">
            <svg width="50" height="50" viewBox="0 0 50 50" fill="none">
              <circle cx="25" cy="25" r="20" stroke="white" stroke-width="3"/>
              <path d="M15 25 L22 32 L35 18" stroke="white" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
          <h1 class="header-title">Contact Us</h1>
        </div>
      </div>
    </div>

    <!-- Main Content Section -->
    <div class="main-content">
      <div class="content-wrapper">
        <!-- Contact Form -->
        <div class="form-container">
          <form @submit.prevent="handleSubmit">
            <!-- Name and Subject Row -->
            <div class="form-row">
              <div class="form-group half">
                <input
                  v-model="formData.name"
                  type="text"
                  placeholder="Name"
                  class="form-input"
                  required
                />
              </div>
              <div class="form-group half">
                <input
                  v-model="formData.subject"
                  type="text"
                  placeholder="Subject"
                  class="form-input"
                  required
                />
              </div>
            </div>

            <!-- Email -->
            <div class="form-group">
              <input
                v-model="formData.email"
                type="email"
                placeholder="Email"
                class="form-input"
                required
              />
            </div>

            <!-- Message -->
            <div class="form-group">
              <textarea
                v-model="formData.message"
                placeholder="Message"
                class="form-textarea"
                rows="6"
                required
              ></textarea>
            </div>

            <!-- Submit Button -->
            <button type="submit" class="submit-button">
              SEND
            </button>
          </form>

          <div v-if="submitMessage" class="success-message">
            {{ submitMessage }}
          </div>
        </div>

        <!-- Map Container -->
        <div class="map-container">
          <div class="map-wrapper">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.2976!2d-122.1637!3d37.4419!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fbb28416ff32f%3A0x728669a7db1e522a!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306%2C%20USA!5e0!3m2!1sen!2sit!4v1620000000000!5m2!1sen!2sit"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const formData = ref({
  name: '',
  subject: '',
  email: '',
  message: ''
});

const submitMessage = ref('');

const handleSubmit = () => {
  submitMessage.value = 'Message sent successfully! We will get back to you soon.';
  
  // Reset form
  setTimeout(() => {
    formData.value = {
      name: '',
      subject: '',
      email: '',
      message: ''
    };
    submitMessage.value = '';
  }, 3000);
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.contact-page {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
}

/* Header Section */
.header-section {
  position: relative;
  height: 350px;
  background: linear-gradient(135deg, #667eea 0%, #4facfe 50%, #43e97b 100%),
              url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 400"><rect fill="%23f0f0f0" width="1200" height="400"/><g fill-opacity="0.1"><rect fill="%23ccc" x="100" y="50" width="200" height="150"/><rect fill="%23999" x="400" y="80" width="150" height="180"/><rect fill="%23bbb" x="700" y="60" width="180" height="200"/><circle fill="%23aaa" cx="950" cy="150" r="80"/></g></svg>');
  background-size: cover;
  background-position: center;
  background-blend-mode: overlay;
  display: flex;
  align-items: center;
  justify-content: center;
}

.header-overlay {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.85) 0%, rgba(79, 172, 254, 0.85) 50%, rgba(67, 233, 123, 0.85) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.header-content {
  text-align: center;
  color: white;
}

.logo {
  margin-bottom: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.header-title {
  font-size: 48px;
  font-weight: 300;
  letter-spacing: 2px;
  text-transform: uppercase;
}

/* Main Content */
.main-content {
  padding: 80px 20px;
  background: #f8f9fa;
}

.content-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

/* Form Container */
.form-container {
  background: white;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.08);
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group.half {
  margin-bottom: 0;
}

.form-input,
.form-textarea {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 15px;
  font-family: inherit;
  transition: all 0.3s ease;
  background: #fafafa;
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: #4facfe;
  background: white;
  box-shadow: 0 0 0 3px rgba(79, 172, 254, 0.1);
}

.form-textarea {
  resize: vertical;
  min-height: 140px;
}

.submit-button {
  width: 100%;
  padding: 16px 32px;
  background: #2196F3;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
}

.submit-button:hover {
  background: #1976D2;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(33, 150, 243, 0.3);
}

.submit-button:active {
  transform: translateY(0);
}

.success-message {
  margin-top: 20px;
  padding: 15px;
  background: #4caf50;
  color: white;
  border-radius: 4px;
  text-align: center;
  font-weight: 500;
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Map Container */
.map-container {
  position: sticky;
  top: 20px;
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.08);
}

.map-wrapper {
  width: 100%;
  height: 500px;
}

/* Responsive Design */
@media (max-width: 968px) {
  .content-wrapper {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .map-container {
    position: relative;
    top: 0;
  }

  .header-title {
    font-size: 36px;
  }

  .form-container {
    padding: 30px 25px;
  }
}

@media (max-width: 640px) {
  .form-row {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .form-group.half {
    margin-bottom: 20px;
  }

  .header-section {
    height: 250px;
  }

  .header-title {
    font-size: 28px;
  }

  .form-container {
    padding: 25px 20px;
  }

  .main-content {
    padding: 40px 15px;
  }
}
</style>