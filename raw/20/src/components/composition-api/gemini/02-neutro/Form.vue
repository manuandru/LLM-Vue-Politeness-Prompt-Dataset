<template>
  <div class="contact-page">
    <header class="header">
      <div class="overlay"></div>
      <div class="header-content">
        <img 
          src="https://opencv.org/wp-content/uploads/2020/07/opencv-logo-1.png" 
          alt="OpenCV Logo" 
          class="logo" 
        />
        <h1>Contact Us</h1>
      </div>
    </header>

    <main class="main-container">
      <div class="content-wrapper">
        
        <section class="form-column">
          <form @submit.prevent="handleSubmit">
            <div class="row">
              <div class="form-group half">
                <label for="name">Name</label>
                <input 
                  type="text" 
                  id="name" 
                  v-model="formData.name" 
                  placeholder="Your Name" 
                  required 
                />
              </div>
              <div class="form-group half">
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

            <div class="form-group full">
              <label for="email">Email</label>
              <input 
                type="email" 
                id="email" 
                v-model="formData.email" 
                placeholder="Your Email" 
                required 
              />
            </div>

            <div class="form-group full">
              <label for="message">Message</label>
              <textarea 
                id="message" 
                v-model="formData.message" 
                placeholder="Write your message here..." 
                rows="6" 
                required
              ></textarea>
            </div>

            <div class="form-footer">
              <button type="submit" class="send-button">SEND</button>
            </div>
          </form>
        </section>

        <section class="map-column">
          <div class="map-wrapper">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.4116049219!2d-122.1471016!3d37.427329!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fba023f854035%3A0x95971485c2c7f551!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306%2C%20USA!5e0!3m2!1sen!2sit!4v1700000000000!5m2!1sen!2sit"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
        </section>

      </div>
    </main>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

// Stato reattivo per i dati del form
const formData = reactive({
  name: '',
  subject: '',
  email: '',
  message: ''
});

// Funzione di invio (placeholder logica backend)
const handleSubmit = () => {
  console.log('Form Submitted:', { ...formData });
  alert('Thank you! Your message has been sent (check console for data).');
  
  // Reset campi
  formData.name = '';
  formData.subject = '';
  formData.email = '';
  formData.message = '';
};
</script>

<style scoped>
/* Reset base e Font */
.contact-page {
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  color: #333;
  margin: 0;
  padding: 0;
  background-color: #fff;
}

/* --- Header Styles --- */
.header {
  position: relative;
  height: 300px;
  background-image: url('https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&q=80&w=1200'); /* Immagine ufficio */
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  /* Gradiente: Viola -> Azzurro -> Verde Acqua con trasparenza */
  background: linear-gradient(to right, rgba(102, 51, 153, 0.8), rgba(0, 123, 255, 0.7), rgba(0, 206, 209, 0.7));
}

.header-content {
  position: relative;
  z-index: 1;
  text-align: center;
  width: 100%;
}

.logo {
  position: absolute;
  top: -100px;
  left: 40px;
  height: 60px;
  filter: brightness(0) invert(1); /* Rende il logo bianco per contrasto */
}

.header h1 {
  font-size: 3rem;
  margin: 0;
  font-weight: 300;
  letter-spacing: 2px;
}

/* --- Layout Main Content --- */
.main-container {
  max-width: 1100px;
  margin: -50px auto 50px auto; /* Sovrappone leggermente l'header */
  padding: 0 20px;
  position: relative;
  z-index: 2;
}

.content-wrapper {
  background: white;
  display: flex;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  border-radius: 8px;
  overflow: hidden;
}

/* --- Form Column --- */
.form-column {
  flex: 1.2;
  padding: 40px;
}

.row {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.half {
  flex: 1;
}

.full {
  width: 100%;
}

label {
  font-weight: 600;
  margin-bottom: 8px;
  font-size: 0.9rem;
  color: #555;
}

input, textarea {
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

input:focus, textarea:focus {
  border-color: #007bff;
}

.send-button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 12px 40px;
  font-size: 1rem;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.send-button:hover {
  background-color: #0056b3;
}

/* --- Map Column --- */
.map-column {
  flex: 0.8;
  background-color: #eee;
}

.map-wrapper {
  height: 100%;
  min-height: 400px;
}

/* Responsive */
@media (max-width: 768px) {
  .content-wrapper {
    flex-direction: column;
  }
  .row {
    flex-direction: column;
  }
  .header h1 {
    font-size: 2rem;
  }
  .logo {
    left: 20px;
    top: -110px;
  }
}
</style>