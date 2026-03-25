<template>
  <div class="contact-page">
    <header class="header">
      <div class="header-overlay"></div>
      <div class="header-content">
        <div class="logo-placeholder">OpenCV Logo</div>
        <h1>Contact Us</h1>
      </div>
    </header>

    <main class="main-content">
      <div class="container">
        <section class="form-column">
          <form @submit.prevent="submitForm" class="contact-form">
            <div class="form-row">
              <div class="form-group half-width">
                <label for="name">Name</label>
                <input type="text" id="name" v-model="formData.name" placeholder="Your Name" required>
              </div>
              <div class="form-group half-width">
                <label for="subject">Subject</label>
                <input type="text" id="subject" v-model="formData.subject" placeholder="Enter Subject" required>
              </div>
            </div>

            <div class="form-group full-width">
              <label for="email">Email</label>
              <input type="email" id="email" v-model="formData.email" placeholder="Your Email" required>
            </div>

            <div class="form-group full-width">
              <label for="message">Message</label>
              <textarea id="message" v-model="formData.message" rows="8" placeholder="Enter Message"></textarea>
            </div>

            <div class="form-footer">
              <button type="submit" class="submit-button">SEND</button>
            </div>
          </form>
        </section>

        <aside class="map-column">
          <div class="map-placeholder">
            <div class="map-info">
              <h3>OpenCV Headquarters</h3>
              <p>445 Sherman Ave, Palo Alto, CA, 94306, USA</p>
              <p>(Placeholder Mappa)</p>
            </div>
            
          </div>
        </aside>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: 'Form',
  // Options API: Data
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
  // Options API: Methods
  methods: {
    submitForm() {
      // Logica di invio del form (qui simulata)
      console.log('Form Inviato:', this.formData);
      alert('Form inviato con successo! Dati: ' + JSON.stringify(this.formData, null, 2));
      
      // Reset del form dopo l'invio
      this.formData = {
        name: '',
        subject: '',
        email: '',
        message: ''
      };
    }
  }
};
</script>

<style scoped>
/* Stili Generali della Pagina */
.contact-page {
  font-family: Arial, sans-serif;
  color: #333;
  background-color: #f8f9fa; /* Sfondo leggero per l'intera pagina */
}

/* 1. Header */
.header {
  position: relative;
  height: 300px; /* Altezza fissa per l'immagine */
  background: url('https://via.placeholder.com/1500x300/6c757d/ffffff?text=Office+Background') no-repeat center center;
  background-size: cover;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.header-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  /* Overlay gradiente: viola, azzurro, verde acqua */
  background: linear-gradient(to right, #8a2be2, #00bfff, #20b2aa);
  opacity: 0.7; /* Opacità per far intravedere l'immagine */
}

.header-content {
  position: relative;
  z-index: 10;
  text-align: center;
  width: 100%;
}

.header-content h1 {
  font-size: 3rem;
  color: white;
  margin: 0;
}

.logo-placeholder {
  position: absolute;
  top: -100px; /* Posizionamento rispetto a header-content */
  left: 20px;
  font-size: 1.2rem;
  font-weight: bold;
  color: white;
  padding: 5px 10px;
  border: 1px solid white;
  background-color: rgba(0, 0, 0, 0.2);
}

/* 2. Main Content Layout */
.main-content {
  padding: 40px 0;
  background-color: white; /* Sfondo bianco per il main content */
}

.container {
  display: flex;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  gap: 40px; /* Spazio tra le colonne */
}

/* 3. Colonna Sinistra (Form) */
.form-column {
  flex: 1; /* Occupa il resto dello spazio disponibile, circa 60-70% visivamente */
  min-width: 50%;
}

.contact-form {
  padding: 20px;
  border-radius: 5px;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.half-width {
  flex: 1; /* 50% larghezza ciascuno */
}

.full-width {
  width: 100%;
  margin-bottom: 20px;
}

.form-group label {
  margin-bottom: 5px;
  font-weight: bold;
  color: #555;
}

.form-group input[type="text"],
.form-group input[type="email"],
.form-group textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  width: 100%;
  box-sizing: border-box; /* Include padding e border nella larghezza */
}

.form-group textarea {
  resize: vertical;
}

.form-footer {
  text-align: right; /* Allinea il bottone a destra del form */
}

.submit-button {
  padding: 10px 30px;
  background-color: #007bff; /* Blu come richiesto */
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.submit-button:hover {
  background-color: #0056b3;
}

/* 4. Colonna Destra (Mappa) */
.map-column {
  flex: 0 0 400px; /* Larghezza fissa per la mappa */
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
}

.map-placeholder {
  width: 100%;
  height: 100%;
  min-height: 400px;
  background-color: #e9ecef; /* Sfondo grigio chiaro per il placeholder */
  border: 1px solid #dee2e6;
  border-radius: 5px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  position: relative;
}

.map-info {
  padding: 20px;
  background-color: rgba(255, 255, 255, 0.8);
  border-radius: 5px;
}

/* Media Query per layout responsive */
@media (max-width: 992px) {
  .container {
    flex-direction: column; /* Impila le colonne su schermi più piccoli */
    gap: 20px;
  }
  
  .map-column {
    flex: 1 1 auto; /* La mappa occupa tutta la larghezza sotto il form */
    min-height: 300px;
    width: 100%;
    order: 2; /* Sposta la mappa sotto il form se necessario */
  }

  .form-column {
    order: 1;
    min-width: 100%;
  }

  .form-row {
    flex-direction: column; /* Impila Nome e Subject */
    gap: 0;
  }

  .half-width {
    width: 100%;
    margin-bottom: 20px;
  }
}
</style>