<template>
  <div class="contact-container">
    <header class="contact-header">
      <div class="overlay"></div>
      <img 
        src="https://opencv.org/wp-content/uploads/2020/07/opencv-logo.png" 
        alt="OpenCV Logo" 
        class="logo"
      />
      <h1>Contact Us</h1>
    </header>

    <main class="contact-content">
      <div class="container-inner">
        
        <section class="form-column">
          <form @submit.prevent="handleSubmit">
            <div class="row-compact">
              <div class="input-group">
                <label>Name</label>
                <input type="text" v-model="formData.name" required />
              </div>
              <div class="input-group">
                <label>Subject</label>
                <input type="text" v-model="formData.subject" required />
              </div>
            </div>

            <div class="input-group full-width">
              <label>Email</label>
              <input type="email" v-model="formData.email" required />
            </div>

            <div class="input-group full-width">
              <label>Message</label>
              <textarea v-model="formData.message" rows="8" required></textarea>
            </div>

            <button type="submit" class="btn-send">SEND</button>
          </form>
        </section>

        <section class="map-column">
          <div class="map-wrapper">
            <iframe 
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3168.4074776104616!2d-122.1466085!3d37.4274745!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x808fba02425dad8f%3A0x6c71fca3a8730337!2s445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA%2094306%2C%20USA!5e0!3m2!1sen!2sit!4v1700000000000!5m2!1sen!2sit" 
              width="100%" 
              height="450" 
              style="border:0;" 
              allowfullscreen="" 
              loading="lazy">
            </iframe>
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
    };
  },
  methods: {
    handleSubmit() {
      console.log("Dati inviati:", this.formData);
      alert("Messaggio inviato correttamente!");
      // Reset form
      this.formData = { name: '', subject: '', email: '', message: '' };
    }
  }
};
</script>

<style scoped>
/* Reset base e Font */
.contact-container {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
  margin: 0;
  padding: 0;
}

/* Header con Background e Gradiente */
.contact-header {
  position: relative;
  height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
  /* Immagine ufficio generica */
  background-image: url('https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=1200&q=80');
  background-size: cover;
  background-position: center;
  color: white;
}

.contact-header .overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  /* Gradiente: Viola -> Azzurro -> Verde Acqua (trasparenza per far vedere l'ufficio) */
  background: linear-gradient(135deg, rgba(138, 43, 226, 0.8), rgba(0, 0, 255, 0.7), rgba(0, 255, 200, 0.6));
}

.logo {
  position: absolute;
  top: 20px;
  left: 20px;
  height: 60px;
  z-index: 2;
}

.contact-header h1 {
  position: relative;
  z-index: 2;
  font-size: 3.5rem;
  margin: 0;
  font-weight: bold;
}

/* Layout Principale */
.contact-content {
  background-color: #fff;
  padding: 50px 0;
}

.container-inner {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  gap: 40px;
}

/* Colonna Form */
.form-column {
  flex: 1;
}

.row-compact {
  display: flex;
  gap: 0; /* Richiesta: "appiccicati" */
}

.row-compact .input-group {
  flex: 1;
}

.input-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
}

.input-group label {
  font-weight: bold;
  margin-bottom: 5px;
  text-transform: uppercase;
  font-size: 0.85rem;
}

.input-group input, 
.input-group textarea {
  padding: 12px;
  border: 1px solid #ddd;
  font-size: 1rem;
  outline: none;
}

.input-group input:focus, 
.input-group textarea:focus {
  border-color: #007bff;
}

/* Bottone Blu */
.btn-send {
  background-color: #0056b3;
  color: white;
  border: none;
  padding: 15px 40px;
  font-weight: bold;
  cursor: pointer;
  font-size: 1rem;
  transition: background 0.3s;
}

.btn-send:hover {
  background-color: #004494;
}

/* Colonna Mappa */
.map-column {
  flex: 1;
  display: flex;
  align-items: flex-start;
  justify-content: center;
}

.map-wrapper {
  width: 100%;
  border: 1px solid #eee;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
}

/* Responsive */
@media (max-width: 768px) {
  .container-inner {
    flex-direction: column;
    padding: 0 20px;
  }
  .row-compact {
    flex-direction: column;
  }
}
</style>