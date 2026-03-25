<template>
  <div class="contact-page">
    <header class="contact-header">
      <div class="header-overlay"></div>
      <div class="header-content">
        <img 
          src="https://opencv.org/wp-content/uploads/2020/07/opencv-logo-1.png" 
          alt="OpenCV Logo" 
          class="logo"
        />
        <h1>Contact Us</h1>
      </div>
    </header>

    <main class="content-container">
      <div class="grid-layout">
        
        <section class="form-section">
          <form @submit.prevent="handleSubmit">
            <div class="row">
              <div class="form-group">
                <label for="name">Name</label>
                <input type="text" id="name" v-model="form.name" placeholder="Your Name" required />
              </div>
              <div class="form-group">
                <label for="subject">Subject</label>
                <input type="text" id="subject" v-model="form.subject" placeholder="Topic" required />
              </div>
            </div>

            <div class="form-group">
              <label for="email">Email</label>
              <input type="email" id="email" v-model="form.email" placeholder="email@example.com" required />
            </div>

            <div class="form-group">
              <label for="message">Message</label>
              <textarea id="message" v-model="form.message" rows="6" placeholder="How can we help?"></textarea>
            </div>

            <button type="submit" class="btn-send">SEND</button>
          </form>
        </section>

        <section class="map-section">
          <div class="map-wrapper">
            <iframe 
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.4235246738984!2d-122.1455584234586!3d37.42707683226955!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fba0027156947%3A0x67341e3a9c78d462!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306%2C%20USA!5e0!3m2!1sen!2sit!4v1700000000000" 
              width="100%" 
              height="100%" 
              style="border:0;" 
              allowfullscreen="" 
              loading="lazy">
            </iframe>
          </div>
          <div class="address-info">
            <p><strong>Address:</strong> 445 Sherman Ave, Palo Alto, CA 94306, USA</p>
          </div>
        </section>

      </div>
    </main>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

// Stato reattivo del modulo
const form = reactive({
  name: '',
  subject: '',
  email: '',
  message: ''
});

// Funzione di invio
const handleSubmit = () => {
  console.log("Dati inviati:", { ...form });
  alert("Grazie! Il tuo messaggio è stato inviato (controlla la console).");
  
  // Reset del form
  form.name = '';
  form.subject = '';
  form.email = '';
  form.message = '';
};
</script>

<style scoped>
/* Reset e Base */
.contact-page {
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  color: #333;
  line-height: 1.6;
}

/* Header con Gradiente e Background */
.contact-header {
  position: relative;
  height: 350px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
  background-image: url('https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&q=80&w=1200'); /* Ufficio moderno */
  background-size: cover;
  background-position: center;
}

.header-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  /* Gradiente Viola - Azzurro - Verde con opacità per far vedere l'ufficio */
  background: linear-gradient(135deg, rgba(138, 43, 226, 0.7), rgba(30, 144, 255, 0.7), rgba(50, 205, 50, 0.7));
}

.header-content {
  position: relative;
  z-index: 1;
}

.logo {
  width: 100px;
  margin-bottom: 1rem;
}

.header-content h1 {
  font-size: 3rem;
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 2px;
}

/* Layout Contenuti */
.content-container {
  max-width: 1100px;
  margin: -50px auto 50px; /* Sovrapposizione parziale all'header */
  padding: 0 20px;
  position: relative;
  z-index: 2;
}

.grid-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  background: white;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

/* Modulo di Contatto */
.form-group {
  margin-bottom: 1.5rem;
}

.row {
  display: flex;
  gap: 20px;
}

.row .form-group {
  flex: 1;
}

label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #555;
}

input, textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  box-sizing: border-box;
}

input:focus, textarea:focus {
  outline: none;
  border-color: #1e90ff;
}

.btn-send {
  background-color: #007bff;
  color: white;
  padding: 12px 40px;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-send:hover {
  background-color: #0056b3;
}

/* Mappa e Info */
.map-wrapper {
  height: 300px;
  background: #eee;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 1rem;
}

.address-info {
  font-size: 0.95rem;
  color: #666;
}

/* Responsive */
@media (max-width: 768px) {
  .grid-layout {
    grid-template-columns: 1fr;
  }
  
  .row {
    flex-direction: column;
    gap: 0;
  }

  .contact-header {
    height: 250px;
  }
  
  .header-content h1 {
    font-size: 2rem;
  }
}
</style>