<template>
  <div class="contact-container">
    <!-- Header Section -->
    <header class="contact-header">
      <div class="gradient-overlay"></div>
      <div class="header-content">
        <h1 class="header-title">Contact Us</h1>
      </div>
    </header>

    <!-- Main Content -->
    <main class="contact-main">
      <div class="content-wrapper">
        <!-- Contact Form -->
        <section class="form-section">
          <form @submit.prevent="handleSubmit" class="contact-form">
            <div class="form-row">
              <div class="form-group">
                <label for="name">Name</label>
                <input
                  type="text"
                  id="name"
                  v-model="formData.name"
                  placeholder="Your name"
                  required
                />
              </div>
              <div class="form-group">
                <label for="subject">Subject</label>
                <input
                  type="text"
                  id="subject"
                  v-model="formData.subject"
                  placeholder="Subject"
                  required
                />
              </div>
            </div>

            <div class="form-group full-width">
              <label for="email">Email</label>
              <input
                type="email"
                id="email"
                v-model="formData.email"
                placeholder="your.email@example.com"
                required
              />
            </div>

            <div class="form-group full-width">
              <label for="message">Message</label>
              <textarea
                id="message"
                v-model="formData.message"
                placeholder="Your message here..."
                rows="6"
                required
              ></textarea>
            </div>

            <button type="submit" class="submit-btn">SEND</button>
          </form>

          <div v-if="submitMessage" class="submit-message" :class="{ success: submitSuccess }">
            {{ submitMessage }}
          </div>
        </section>

        <!-- Map Section -->
        <section class="map-section">
          <div class="map-container">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.2926193127835!2d-122.16254492346842!3d37.43572403427831!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fbb2b7c8a7b3b%3A0x7c3c3c3c3c3c3c3c!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306!5e0!3m2!1sen!2sus!4v1234567890123!5m2!1sen!2sus"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              title="OpenCV Office Location"
            ></iframe>
          </div>
          <div class="address-info">
            <h3>Our Office</h3>
            <p>445 Sherman Ave<br/>Palo Alto, CA 94306</p>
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
      },
      submitMessage: '',
      submitSuccess: false
    };
  },
  methods: {
    handleSubmit() {
      // Simulazione invio form
      this.submitMessage = 'Message sent successfully!';
      this.submitSuccess = true;
      
      // Reset form dopo 3 secondi
      setTimeout(() => {
        this.formData = {
          name: '',
          subject: '',
          email: '',
          message: ''
        };
        this.submitMessage = '';
        this.submitSuccess = false;
      }, 3000);
    }
  }
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.contact-container {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  color: #333;
  background-color: #f8f9fa;
}

/* Header Styles */
.contact-header {
  position: relative;
  height: 400px;
  background-image: url('https://images.unsplash.com/photo-1497366216548-37526070297c?w=1600&h=400&fit=crop');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.gradient-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, 
    rgba(138, 43, 226, 0.85) 0%,
    rgba(75, 0, 130, 0.75) 25%,
    rgba(0, 191, 255, 0.75) 50%,
    rgba(64, 224, 208, 0.75) 75%,
    rgba(72, 209, 204, 0.85) 100%
  );
}

.header-content {
  position: relative;
  z-index: 1;
  text-align: center;
}

.header-title {
  font-size: 3.5rem;
  font-weight: 700;
  color: white;
  margin: 0;
  text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.3);
  letter-spacing: 1px;
}

/* Main Content */
.contact-main {
  padding: 60px 20px;
}

.content-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
  align-items: start;
}

/* Form Section */
.form-section {
  background: white;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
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

.form-group label {
  font-size: 0.9rem;
  font-weight: 600;
  color: #555;
  margin-bottom: 8px;
}

.form-group input,
.form-group textarea {
  padding: 12px 15px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  font-family: inherit;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #2196F3;
  box-shadow: 0 0 0 3px rgba(33, 150, 243, 0.1);
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.submit-btn {
  padding: 14px 40px;
  background-color: #2196F3;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: 1px;
  cursor: pointer;
  transition: background-color 0.3s ease, transform 0.2s ease;
  align-self: flex-start;
}

.submit-btn:hover {
  background-color: #1976D2;
  transform: translateY(-2px);
}

.submit-btn:active {
  transform: translateY(0);
}

.submit-message {
  margin-top: 20px;
  padding: 12px 20px;
  border-radius: 4px;
  font-weight: 500;
  background-color: #4CAF50;
  color: white;
  animation: fadeIn 0.5s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Map Section */
.map-section {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.map-container {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  height: 400px;
}

.address-info {
  background: white;
  padding: 25px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.address-info h3 {
  margin: 0 0 15px 0;
  font-size: 1.3rem;
  color: #333;
}

.address-info p {
  margin: 0;
  line-height: 1.6;
  color: #666;
  font-size: 1rem;
}

/* Responsive Design */
@media (max-width: 968px) {
  .content-wrapper {
    grid-template-columns: 1fr;
  }

  .header-title {
    font-size: 2.5rem;
  }

  .form-row {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .contact-header {
    height: 300px;
  }

  .header-title {
    font-size: 2rem;
  }

  .form-section {
    padding: 25px;
  }

  .contact-main {
    padding: 40px 15px;
  }
}
</style>