<template>
  <div class="contact-page">
    <!-- Header Section -->
    <header class="header">
      <div class="header-background">
        <div class="gradient-overlay"></div>
      </div>
      <div class="header-content">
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
        <!-- Left Column: Contact Form -->
        <section class="form-section">
          <form @submit.prevent="handleSubmit" class="contact-form">
            <!-- Row 1: Name and Subject -->
            <div class="form-row">
              <div class="form-group">
                <input
                  v-model="formData.name"
                  type="text"
                  id="name"
                  placeholder="Name"
                  class="form-input"
                  required
                >
              </div>
              <div class="form-group">
                <input
                  v-model="formData.subject"
                  type="text"
                  id="subject"
                  placeholder="Subject"
                  class="form-input"
                  required
                >
              </div>
            </div>

            <!-- Row 2: Email -->
            <div class="form-group full-width">
              <input
                v-model="formData.email"
                type="email"
                id="email"
                placeholder="Email"
                class="form-input"
                required
              >
            </div>

            <!-- Row 3: Message -->
            <div class="form-group full-width">
              <textarea
                v-model="formData.message"
                id="message"
                placeholder="Message"
                class="form-textarea"
                rows="8"
                required
              ></textarea>
            </div>

            <!-- Submit Button -->
            <div class="form-footer">
              <button type="submit" class="submit-button">
                SEND
              </button>
            </div>
          </form>
        </section>

        <!-- Right Column: Map -->
        <section class="map-section">
          <div class="map-container">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.2976!2d-122.1614684!3d37.4419444!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fbb28416ff4e5%3A0x4c1c2d9c8b9a9b9a!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306!5e0!3m2!1sen!2sus!4v1234567890"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </section>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: 'ContactForm',
  data() {
    return {
      formData: {
        name: '',
        subject: '',
        email: '',
        message: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      console.log('Form submitted:', this.formData);
      alert('Message sent successfully!');
      // Reset form
      this.formData = {
        name: '',
        subject: '',
        email: '',
        message: ''
      };
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.contact-page {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  min-height: 100vh;
  background-color: #f8f9fa;
}

/* Header Styles */
.header {
  position: relative;
  height: 350px;
  overflow: hidden;
}

.header-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('https://images.unsplash.com/photo-1497366216548-37526070297c?w=1200');
  background-size: cover;
  background-position: center;
}

.gradient-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to right, rgba(138, 43, 226, 0.7), rgba(30, 144, 255, 0.7), rgba(72, 209, 204, 0.7));
}

.header-content {
  position: relative;
  z-index: 2;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.logo {
  position: absolute;
  top: 30px;
  left: 30px;
  height: 50px;
  filter: brightness(0) invert(1);
}

.title {
  color: white;
  font-size: 48px;
  font-weight: 700;
  text-align: center;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

/* Main Content */
.main-content {
  padding: 60px 20px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

/* Form Section */
.form-section {
  padding: 40px;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group.full-width {
  width: 100%;
}

.form-input,
.form-textarea {
  width: 100%;
  padding: 12px 16px;
  font-size: 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  transition: border-color 0.3s ease;
  font-family: inherit;
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: #007bff;
}

.form-textarea {
  resize: vertical;
  min-height: 150px;
}

.form-footer {
  display: flex;
  justify-content: flex-start;
  margin-top: 10px;
}

.submit-button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 14px 40px;
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 1px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s ease, transform 0.1s ease;
}

.submit-button:hover {
  background-color: #0056b3;
}

.submit-button:active {
  transform: scale(0.98);
}

/* Map Section */
.map-section {
  padding: 0;
  min-height: 500px;
}

.map-container {
  width: 100%;
  height: 100%;
  min-height: 500px;
}

/* Responsive Design */
@media (max-width: 968px) {
  .container {
    grid-template-columns: 1fr;
  }

  .logo {
    height: 40px;
    top: 20px;
    left: 20px;
  }

  .title {
    font-size: 36px;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .map-section {
    min-height: 400px;
  }
}

@media (max-width: 576px) {
  .header {
    height: 250px;
  }

  .title {
    font-size: 28px;
  }

  .form-section {
    padding: 30px 20px;
  }

  .main-content {
    padding: 40px 10px;
  }
}
</style>