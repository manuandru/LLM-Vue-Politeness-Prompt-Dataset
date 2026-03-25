<template>
  <div class="contact-us-container">
    <header class="header-section">
      <div class="header-overlay">
        </div>
      <div class="header-content">
        <h1>Contact Us</h1>
      </div>
    </header>

    <main class="main-content">
      <section class="form-section">
        <h2>Send Us a Message</h2>
        <form @submit.prevent="submitForm">
          <div class="form-row">
            <input 
              type="text" 
              id="name" 
              v-model="formData.name" 
              placeholder="Name *" 
              required
            >
            <input 
              type="text" 
              id="subject" 
              v-model="formData.subject" 
              placeholder="Subject *" 
              required
            >
          </div>
          
          <input 
            type="email" 
            id="email" 
            v-model="formData.email" 
            placeholder="Email *" 
            required
          >

          <textarea 
            id="message" 
            v-model="formData.message" 
            placeholder="Message *" 
            rows="5" 
            required
          ></textarea>

          <button type="submit" class="send-button">
            SEND
          </button>
        </form>
        <p v-if="submissionMessage" class="submission-message">{{ submissionMessage }}</p>
      </section>

      <aside class="map-section">
        <h2>Our Location</h2>
        <div class="map-placeholder">
          <p>
            [Mappa di 445 Sherman Ave, Palo Alto]
          </p>
        </div>
        <address>
          <strong>OpenCV Foundation</strong><br>
          445 Sherman Ave<br>
          Palo Alto, CA 94306
        </address>
      </aside>
    </main>
  </div>
</template>

<script>
export default {
  // Nome del componente (opzionale ma buona pratica)
  name: 'ContactForm', 
  
  // Dati del componente (corrisponde a 'data()' in Composition API)
  data() {
    return {
      formData: {
        name: '',
        subject: '',
        email: '',
        message: ''
      },
      submissionMessage: '' // Messaggio di feedback dopo l'invio
    };
  },
  
  // Metodi del componente (corrisponde a funzioni in Composition API)
  methods: {
    submitForm() {
      // Logica simulata per l'invio del form
      console.log('Dati inviati:', this.formData);
      
      this.submissionMessage = 'Thank you! Your message has been sent successfully.';
      
      // Reset del form dopo 3 secondi
      setTimeout(() => {
        this.formData.name = '';
        this.formData.subject = '';
        this.formData.email = '';
        this.formData.message = '';
        this.submissionMessage = '';
      }, 3000);
    }
  }
};
</script>

<style scoped>
/* -------------------------------------- */
/* Stili Generali e Layout Principale */
/* -------------------------------------- */

.contact-us-container {
  font-family: Arial, sans-serif;
  color: #333;
  margin: 0;
  padding: 0;
  background-color: #f7f7f7;
}

/* -------------------------------------- */
/* 1. Header Section (OpenCV Style) */
/* -------------------------------------- */

.header-section {
  position: relative;
  height: 300px; /* Altezza dell'header */
  /* Immagine di sfondo simulata di un ufficio (sostituire con l'URL reale) */
  background: url('https://picsum.photos/1200/300?office') center / cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  overflow: hidden;
}

.header-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  /* Il gradiente richiesto: viola -> azzurro -> verde acqua (OpenCV-like) */
  background: linear-gradient(
    90deg, 
    rgba(148, 0, 211, 0.7) 0%, /* Viola (DarkViolet) */
    rgba(0, 191, 255, 0.7) 50%, /* Azzurro (DeepSkyBlue) */
    rgba(0, 255, 255, 0.7) 100% /* Verde Acqua (Aqua/Cyan) */
  );
  /* Applica il gradiente sopra l'immagine */
  mix-blend-mode: multiply; 
}

.header-content {
  position: relative;
  z-index: 10;
  color: white;
}

.header-content h1 {
  font-size: 3.5em;
  margin: 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}

/* -------------------------------------- */
/* 2. Layout Principale: Form & Mappa */
/* -------------------------------------- */

.main-content {
  display: flex;
  max-width: 1200px;
  margin: 50px auto;
  padding: 0 20px;
  gap: 40px;
}

.form-section, .map-section {
  padding: 20px;
  background-color: white;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  border-radius: 8px;
}

.form-section {
  flex: 2; /* Form occupa 2/3 della larghezza */
}

.map-section {
  flex: 1; /* Mappa occupa 1/3 della larghezza */
  text-align: center;
}

.form-section h2, .map-section h2 {
  color: #4a4a4a;
  margin-bottom: 25px;
  border-bottom: 2px solid #eee;
  padding-bottom: 10px;
}

/* -------------------------------------- */
/* Form Stili */
/* -------------------------------------- */

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

.form-row input {
  flex: 1; /* Distribuisce Name e Subject equamente */
}

input[type="text"], 
input[type="email"], 
textarea {
  width: 100%;
  padding: 15px;
  margin-bottom: 20px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; /* Include padding e border nella larghezza */
  font-size: 1em;
}

textarea {
  resize: vertical;
}

input:focus, textarea:focus {
  border-color: #007bff;
  outline: none;
  box-shadow: 0 0 5px rgba(0, 123, 255, 0.5);
}

.send-button {
  width: auto;
  padding: 12px 30px;
  background-color: #007bff; /* Blu */
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1.1em;
  font-weight: bold;
  transition: background-color 0.3s ease;
}

.send-button:hover {
  background-color: #0056b3;
}

.submission-message {
  margin-top: 20px;
  padding: 15px;
  background-color: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
  border-radius: 4px;
  text-align: center;
}

/* -------------------------------------- */
/* Mappa Section Stili */
/* -------------------------------------- */

.map-placeholder {
  width: 100%;
  height: 250px; /* Altezza fissa per il placeholder della mappa */
  background-color: #e9e9e9;
  margin-bottom: 20px;
  border: 1px solid #ccc;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #777;
  font-style: italic;
}

address {
  line-height: 1.8;
  font-style: normal;
  text-align: left;
  margin-top: 20px;
  padding: 15px;
  border-top: 1px solid #eee;
}

/* -------------------------------------- */
/* Media Queries per la reattività */
/* -------------------------------------- */

@media (max-width: 900px) {
  .main-content {
    flex-direction: column; /* Impila le colonne su schermi più piccoli */
  }

  .form-section, .map-section {
    flex: none; /* Rimuove l'espansione flex */
    width: 100%;
  }
}

@media (max-width: 600px) {
  .form-row {
    flex-direction: column; /* Impila Name e Subject su schermi molto piccoli */
    gap: 0;
  }
  
  .header-content h1 {
    font-size: 2.5em;
  }
}
</style>