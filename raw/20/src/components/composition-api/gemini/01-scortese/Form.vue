<template>
  <div id="contact-us-page">
    <header class="hero-header">
      <div class="overlay"></div>

      <div class="header-content">
        <div class="logo">
          <span class="logo-text">OpenCV</span>
        </div>
        <h1>Contact Us</h1>
      </div>
    </header>

    <main class="main-content">
      <div class="content-wrapper">
        <section class="form-column">
          <form @submit.prevent="handleSubmit">
            <div class="form-row form-row-inline">
              <div class="form-group">
                <label for="name">Name</label>
                <input type="text" id="name" v-model="formData.name" required>
              </div>
              <div class="form-group">
                <label for="subject">Subject</label>
                <input type="text" id="subject" v-model="formData.subject" required>
              </div>
            </div>

            <div class="form-group">
              <label for="email">Email</label>
              <input type="email" id="email" v-model="formData.email" required>
            </div>

            <div class="form-group">
              <label for="message">Message</label>
              <textarea id="message" v-model="formData.message" rows="8" required></textarea>
            </div>

            <button type="submit" class="send-button">SEND</button>
          </form>
        </section>

        <section class="map-column">
          <div class="map-container">
            <iframe
              width="100%"
              height="100%"
              frameborder="0"
              style="border:0"
              referrerpolicy="no-referrer-when-downgrade"
              src="https://maps.google.com/maps?q=445+Sherman+Ave,+Palo+Alto,+CA&t=&z=13&ie=UTF8&iwloc=&output=embed"
              allowfullscreen
              loading="lazy"
            ></iframe>
          </div>
        </section>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// Stato del form
const formData = ref({
  name: '',
  subject: '',
  email: '',
  message: ''
});

// Funzione di gestione dell'invio
const handleSubmit = () => {
  console.log('Dati inviati:', formData.value);
  alert('Form Inviato! Controlla la console per i dati.');

  // Qui andrebbe la logica reale di invio dati (es. chiamata API)

  // Reset del form per chiarezza
  formData.value = {
    name: '',
    subject: '',
    email: '',
    message: ''
  };
};
</script>

<style scoped>
/*
 * STILE GLOBALE E RESETS
 */
#contact-us-page {
  font-family: Arial, sans-serif;
  min-height: 100vh;
  background-color: #f8f8f8; /* Un leggero sfondo generale */
}

/*
 * HEADER/HERO SECTION
 */
.hero-header {
  height: 300px; /* Altezza fissa per l'header */
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.hero-header::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  /* Immagine di sfondo (Placeholder) */
  background-image: url('https://picsum.photos/1600/900?random=office'); /* Ufficio di esempio */
  background-size: cover;
  background-position: center;
  z-index: 1;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 2;
  /* Gradiente: Viola -> Azzurro -> Verde Acqua */
  background: linear-gradient(
    90deg,
    rgba(148, 0, 211, 0.7), /* Viola */
    rgba(0, 191, 255, 0.7),  /* Azzurro */
    rgba(0, 255, 127, 0.7)  /* Verde Acqua */
  );
}

.header-content {
  position: relative;
  z-index: 3;
  color: white;
  width: 100%;
}

.header-content h1 {
  font-size: 4em;
  margin: 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  text-transform: uppercase;
}

.logo {
  position: absolute;
  top: -100px; /* Riposizionato con JS, ma per posizionamento statico... */
  left: 30px;
  font-size: 1.5em;
  font-weight: bold;
  color: white;
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.8);
  /* Aggiustamento per la posizione relativa all'h1 */
  top: -100px;
  left: -400px;
}

.logo-text {
    /* Simulazione logo OpenCV con testo */
    background-color: #ffaa00; /* Giallo/Arancione OpenCV */
    padding: 5px 10px;
    border-radius: 5px;
    color: black;
}

/*
 * MAIN CONTENT (Sfondo Bianco e Colonne)
 */
.main-content {
  background-color: white;
  padding: 40px 0;
}

.content-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  gap: 40px; /* Spazio tra le due colonne */
  padding: 0 20px;
}

/* 50/50 Layout */
.form-column,
.map-column {
  flex: 1; /* Entrambe le colonne occupano lo stesso spazio */
}

/*
 * FORM STYLES
 */
.form-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-weight: bold;
  margin-bottom: 5px;
  color: #333;
}

input[type="text"],
input[type="email"],
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  width: 100%;
  box-sizing: border-box; /* Include padding e border nella larghezza */
  font-size: 1em;
}

textarea {
  resize: vertical;
}

/* Riga Inline (Name e Subject) */
.form-row-inline {
  display: flex;
  gap: 0; /* Appiccicati come richiesto */
  margin-bottom: 20px; /* Spazio sotto la riga */
}

.form-row-inline .form-group {
  margin-bottom: 0;
  flex: 1; /* Distribuisce lo spazio equamente */
}

/* Rimuove il bordo/ombra tra gli elementi 'appiccicati' */
.form-row-inline .form-group:first-child input {
  border-right: none;
  border-top-right-radius: 0;
  border-bottom-right-radius: 0;
}

.form-row-inline .form-group:last-child input {
  border-left: none;
  border-top-left-radius: 0;
  border-bottom-left-radius: 0;
}

/* Bottone SEND */
.send-button {
  background-color: #007bff; /* Blu */
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 4px;
  font-size: 1.1em;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.3s;
  text-transform: uppercase;
}

.send-button:hover {
  background-color: #0056b3;
}

/*
 * MAP STYLES
 */
.map-column {
  display: flex;
  justify-content: center;
  align-items: center;
}

.map-container {
  width: 100%;
  /* Altezza dinamica, ma la rendo un po' più alta per bilanciare il form */
  height: 400px; 
  border: 1px solid #ddd;
  border-radius: 8px;
  overflow: hidden; /* Assicura che l'iframe sia contenuto */
}

.map-container iframe {
  display: block; /* Rimuove lo spazio extra sotto l'iframe */
}

/*
 * MEDIA QUERIES per la responsività
 */
@media (max-width: 900px) {
  .content-wrapper {
    flex-direction: column; /* Impila le colonne su schermi più piccoli */
  }

  .map-container {
    height: 300px; /* Mappa più piccola sui mobile */
  }

  .form-row-inline {
    flex-direction: column;
    gap: 20px;
  }
  
  /* Reset per i campi non-inline su mobile */
  .form-row-inline .form-group:first-child input,
  .form-row-inline .form-group:last-child input {
    border: 1px solid #ccc;
    border-radius: 4px;
  }
}

@media (max-width: 600px) {
    .header-content h1 {
        font-size: 2.5em;
    }
}
</style>