<!-- Form.vue -->
<template>
  <div class="contact-page">
    <!-- Header Section -->
    <header class="header">
      <div class="header-overlay">
        <img src="https://opencv.org/wp-content/uploads/2020/07/OpenCV_logo_black_.png" alt="OpenCV Logo" class="logo">
        <h1 class="title">Contact Us</h1>
      </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <div class="container">
        <!-- Left Column - Form -->
        <div class="form-section">
          <form @submit.prevent="handleSubmit" class="contact-form">
            <div class="form-row">
              <div class="form-group half">
                <label for="name">Name</label>
                <input 
                  type="text" 
                  id="name" 
                  v-model="formData.name"
                  required
                  class="form-input"
                >
              </div>
              <div class="form-group half">
                <label for="subject">Subject</label>
                <input 
                  type="text" 
                  id="subject" 
                  v-model="formData.subject"
                  required
                  class="form-input"
                >
              </div>
            </div>
            
            <div class="form-group">
              <label for="email">Email</label>
              <input 
                type="email" 
                id="email" 
                v-model="formData.email"
                required
                class="form-input"
              >
            </div>

            <div class="form-group">
              <label for="message">Message</label>
              <textarea 
                id="message" 
                v-model="formData.message"
                required
                class="form-textarea"
                rows="8"
              ></textarea>
            </div>

            <button type="submit" class="submit-btn">SEND</button>
          </form>
        </div>

        <!-- Right Column - Map -->
        <div class="map-section">
          <div class="map-container">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.2447837847343!2d-122.16276492347!3d37.43923703483845!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fbb2b9f8c5c8f%3A0x4e1c4c5c5c5c5c5c!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306!5e0!3m2!1sen!2sus!4v1234567890123"
              width="100%"
              height="450"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const formData = reactive({
  name: '',
  subject: '',
  email: '',
  message: ''
});

const handleSubmit = () => {
  console.log('Form submitted:', formData);
  alert('Message sent successfully!');
  // Reset form
  formData.name = '';
  formData.subject = '';
  formData.email = '';
  formData.message = '';
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.contact-page {
  width: 100%;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.header {
  position: relative;
  height: 400px;
  background-image: url('https://images.unsplash.com/photo-1497366216548-37526070297c?w=1600&h=400&fit=crop');
  background-size: cover;
  background-position: center;
}

.header-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(138, 43, 226, 0.85) 0%, rgba(0, 191, 255, 0.85) 50%, rgba(127, 255, 212, 0.85) 100%);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.logo {
  position: absolute;
  top: 30px;
  left: 40px;
  height: 60px;
  filter: brightness(0) invert(1);
}

.title {
  color: white;
  font-size: 64px;
  font-weight: 700;
  text-align: center;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.main-content {
  background: white;
  padding: 80px 20px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
}

.form-section {
  padding-right: 20px;
}

.contact-form {
  width: 100%;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group.half {
  flex: 1;
  margin-bottom: 0;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  color: #333;
  font-weight: 500;
  font-size: 14px;
}

.form-input {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
  font-family: inherit;
  transition: border-color 0.3s;
}

.form-input:focus {
  outline: none;
  border-color: #2196F3;
}

.form-textarea {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
  font-family: inherit;
  resize: vertical;
  min-height: 200px;
  transition: border-color 0.3s;
}

.form-textarea:focus {
  outline: none;
  border-color: #2196F3;
}

.submit-btn {
  background: #2196F3;
  color: white;
  border: none;
  padding: 14px 48px;
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 1px;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.submit-btn:hover {
  background: #1976D2;
}

.submit-btn:active {
  transform: translateY(1px);
}

.map-section {
  display: flex;
  align-items: center;
  justify-content: center;
}

.map-container {
  width: 100%;
  max-width: 550px;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

@media (max-width: 968px) {
  .container {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .title {
    font-size: 48px;
  }

  .logo {
    height: 50px;
    left: 20px;
    top: 20px;
  }
}

@media (max-width: 600px) {
  .form-row {
    flex-direction: column;
    gap: 0;
  }

  .form-group.half {
    margin-bottom: 20px;
  }

  .title {
    font-size: 36px;
  }
}
</style>