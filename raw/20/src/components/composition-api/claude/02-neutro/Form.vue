<template>
  <div class="contact-page">
    <!-- Header Section -->
    <header class="header">
      <div class="header-overlay">
        <img 
          src="https://opencv.org/wp-content/uploads/2020/07/OpenCV_logo_black_.png" 
          alt="OpenCV Logo" 
          class="logo"
        >
        <h1 class="title">Contact Us</h1>
      </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <div class="container">
        <!-- Left Column - Form -->
        <div class="form-column">
          <form @submit.prevent="handleSubmit" class="contact-form">
            <!-- Row 1: Name and Subject -->
            <div class="form-row">
              <div class="form-group half">
                <label for="name">Name</label>
                <input 
                  type="text" 
                  id="name" 
                  v-model="formData.name"
                  placeholder="Your Name"
                  required
                >
              </div>
              <div class="form-group half">
                <label for="subject">Subject</label>
                <input 
                  type="text" 
                  id="subject" 
                  v-model="formData.subject"
                  placeholder="Subject"
                  required
                >
              </div>
            </div>

            <!-- Row 2: Email -->
            <div class="form-group">
              <label for="email">Email</label>
              <input 
                type="email" 
                id="email" 
                v-model="formData.email"
                placeholder="your.email@example.com"
                required
              >
            </div>

            <!-- Row 3: Message -->
            <div class="form-group">
              <label for="message">Message</label>
              <textarea 
                id="message" 
                v-model="formData.message"
                placeholder="Your message here..."
                rows="8"
                required
              ></textarea>
            </div>

            <!-- Submit Button -->
            <button type="submit" class="submit-btn">SEND</button>
          </form>
        </div>

        <!-- Right Column - Map -->
        <div class="map-column">
          <div class="map-container">
            <iframe 
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.2976312153935!2d-122.16296492346476!3d37.44324163407758!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fbb28416493a7%3A0x42a3f52c3c8d2796!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306%2C%20USA!5e0!3m2!1sen!2sit!4v1702000000000!5m2!1sen!2sit"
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
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  min-height: 100vh;
  background-color: #f5f5f5;
}

/* Header Styles */
.header {
  position: relative;
  height: 350px;
  background-image: url('https://images.unsplash.com/photo-1497366216548-37526070297c?w=1200');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
}

.header-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, 
    rgba(138, 43, 226, 0.85) 0%, 
    rgba(65, 105, 225, 0.85) 50%, 
    rgba(64, 224, 208, 0.85) 100%
  );
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.logo {
  position: absolute;
  top: 30px;
  left: 40px;
  height: 50px;
  filter: brightness(0) invert(1);
}

.title {
  color: white;
  font-size: 3.5rem;
  font-weight: 700;
  letter-spacing: 1px;
  text-align: center;
  margin: 0;
}

/* Main Content */
.main-content {
  padding: 60px 20px;
  background-color: white;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  background: white;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.08);
}

/* Form Column */
.form-column {
  padding-right: 20px;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-row {
  display: flex;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group.half {
  flex: 1;
}

.form-group label {
  font-size: 0.95rem;
  font-weight: 600;
  color: #333;
  margin-bottom: 4px;
}

.form-group input,
.form-group textarea {
  padding: 12px 16px;
  font-size: 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 4px;
  font-family: inherit;
  transition: all 0.3s ease;
  background-color: #fafafa;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #007bff;
  background-color: white;
  box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.1);
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: #999;
}

.form-group textarea {
  resize: vertical;
  min-height: 180px;
}

.submit-btn {
  align-self: flex-start;
  padding: 14px 48px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 8px;
}

.submit-btn:hover {
  background-color: #0056b3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 123, 255, 0.3);
}

.submit-btn:active {
  transform: translateY(0);
}

/* Map Column */
.map-column {
  padding-left: 20px;
}

.map-container {
  width: 100%;
  height: 100%;
  min-height: 500px;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
}

/* Responsive Design */
@media (max-width: 968px) {
  .container {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .form-column,
  .map-column {
    padding: 0;
  }

  .title {
    font-size: 2.5rem;
  }

  .logo {
    height: 40px;
    top: 20px;
    left: 20px;
  }
}

@media (max-width: 640px) {
  .form-row {
    flex-direction: column;
    gap: 24px;
  }

  .title {
    font-size: 2rem;
  }

  .header {
    height: 250px;
  }

  .container {
    padding: 30px 20px;
  }

  .submit-btn {
    width: 100%;
  }
}
</style>