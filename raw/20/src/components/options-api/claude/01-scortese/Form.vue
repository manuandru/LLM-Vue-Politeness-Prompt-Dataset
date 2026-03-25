<template>
  <div class="contact-page">
    <!-- Header con sfondo ufficio e gradiente -->
    <header class="hero">
      <div class="logo">
        <svg width="120" height="40" viewBox="0 0 120 40" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="10" y="8" width="24" height="24" rx="4" fill="white"/>
          <rect x="38" y="8" width="24" height="24" rx="4" fill="white"/>
          <rect x="66" y="8" width="24" height="24" rx="4" fill="white"/>
          <text x="10" y="36" fill="white" font-size="10" font-family="Arial, sans-serif" font-weight="bold">OpenCV</text>
        </svg>
      </div>
      <h1 class="hero-title">Contact Us</h1>
    </header>

    <!-- Contenuto principale -->
    <main class="main-content">
      <div class="container">
        <!-- Form a sinistra -->
        <div class="form-section">
          <form @submit.prevent="handleSubmit">
            <div class="form-row">
              <div class="form-group half">
                <input 
                  v-model="formData.name" 
                  type="text" 
                  placeholder="Name" 
                  required
                  class="form-input"
                />
              </div>
              <div class="form-group half">
                <input 
                  v-model="formData.subject" 
                  type="text" 
                  placeholder="Subject" 
                  required
                  class="form-input"
                />
              </div>
            </div>
            
            <div class="form-group">
              <input 
                v-model="formData.email" 
                type="email" 
                placeholder="Email" 
                required
                class="form-input"
              />
            </div>
            
            <div class="form-group">
              <textarea 
                v-model="formData.message" 
                placeholder="Message" 
                required
                class="form-textarea"
                rows="8"
              ></textarea>
            </div>
            
            <button type="submit" class="submit-btn">SEND</button>
          </form>
        </div>

        <!-- Mappa a destra -->
        <div class="map-section">
          <iframe 
            src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.3392605707794!2d-122.16171548469298!3d37.42858957982397!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fbb28414c967f%3A0x7e8d4c3f3f3f3f3f!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306!5e0!3m2!1sen!2sus!4v1234567890123!5m2!1sen!2sus" 
            width="100%" 
            height="450" 
            style="border:0;" 
            allowfullscreen="" 
            loading="lazy"
            class="map-iframe"
          ></iframe>
        </div>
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
  font-family: Arial, sans-serif;
}

.hero {
  position: relative;
  height: 350px;
  background-image: url('https://images.unsplash.com/photo-1497366216548-37526070297c?w=1600');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(138, 43, 226, 0.8), rgba(30, 144, 255, 0.8), rgba(64, 224, 208, 0.8));
}

.logo {
  position: absolute;
  top: 20px;
  left: 40px;
  z-index: 2;
}

.hero-title {
  position: relative;
  z-index: 1;
  color: white;
  font-size: 56px;
  font-weight: bold;
  text-align: center;
}

.main-content {
  background: white;
  padding: 60px 20px;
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

.form-row {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group.half {
  flex: 1;
  margin-bottom: 0;
}

.form-input,
.form-textarea {
  width: 100%;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 15px;
  font-family: Arial, sans-serif;
  transition: border-color 0.3s;
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: #2196F3;
}

.form-textarea {
  resize: vertical;
  min-height: 180px;
}

.submit-btn {
  background: #2196F3;
  color: white;
  border: none;
  padding: 15px 50px;
  font-size: 16px;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
  letter-spacing: 1px;
}

.submit-btn:hover {
  background: #1976D2;
}

.map-section {
  display: flex;
  align-items: center;
  justify-content: center;
}

.map-iframe {
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

@media (max-width: 968px) {
  .container {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .hero-title {
    font-size: 42px;
  }
  
  .map-iframe {
    height: 350px;
  }
}
</style>