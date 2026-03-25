<template>
  <div class="form-container">
    <h1>Richiesta assistenza</h1>

    <form @submit.prevent="handleSubmit">
      
      <!-- SEZIONE 1: RICHIEDENTE -->
      <div class="section-box">
        <h2 class="section-title">Richiedente</h2>
        <div class="white-box">
          <div class="form-group">
            <label>Nome *</label>
            <input 
              v-model="formData.nome" 
              type="text" 
              placeholder="Inserisci il tuo nome" 
              required 
            />
          </div>

          <div class="form-group">
            <label>Cognome *</label>
            <input 
              v-model="formData.cognome" 
              type="text" 
              placeholder="Inserisci il tuo cognome" 
              required 
            />
          </div>

          <div class="form-group">
            <label>Email *</label>
            <input 
              v-model="formData.email" 
              type="email" 
              placeholder="Inserisci la tua email" 
              required 
            />
          </div>
        </div>
      </div>

      <!-- SEZIONE 2: RICHIESTA -->
      <div class="section-box">
        <h2 class="section-title">Richiesta</h2>
        <div class="white-box">
          
          <!-- Categoria di Servizio -->
          <div class="form-group">
            <label>Categoria di servizio *</label>
            <select v-model="formData.categoria" required @change="formData.servizio = ''">
              <option value="" disabled>Seleziona una categoria</option>
              <option value="Ambiente">Ambiente</option>
              <option value="Autorizzazioni">Autorizzazioni</option>
            </select>
          </div>

          <!-- Servizio (Condizionato) -->
          <div class="form-group">
            <label>Servizio *</label>
            <select v-model="formData.servizio" :disabled="!formData.categoria" required>
              <option value="" disabled>Seleziona un servizio</option>
              <option v-for="opt in opzioniServizio" :key="opt" :value="opt">
                {{ opt }}
              </option>
            </select>
          </div>

          <!-- Dettagli con Counter -->
          <div class="form-group">
            <label>Dettagli *</label>
            <textarea 
              v-model="formData.dettagli" 
              maxlength="600" 
              placeholder="Inserisci i dettagli della tua richiesta" 
              required
            ></textarea>
            <div class="char-counter">
              Caratteri: {{ formData.dettagli.length }} / 600
            </div>
          </div>
        </div>
      </div>

      <!-- PRIVACY E INVIO -->
      <div class="footer-section">
        <p class="privacy-text">
          Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.
        </p>
        
        <div class="privacy-check">
          <input type="checkbox" id="privacy" v-model="formData.privacy" required />
          <label for="privacy">Ho letto e compreso l'informativa sulla privacy *</label>
        </div>

        <div class="button-container">
          <button type="submit" class="btn-submit">Invia</button>
        </div>
      </div>

    </form>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue';

// Stato del form
const formData = reactive({
  nome: '',
  cognome: '',
  email: '',
  categoria: '',
  servizio: '',
  dettagli: '',
  privacy: false
});

// Opzioni dinamiche basate sulla categoria selezionata
const opzioniServizio = computed(() => {
  if (formData.categoria === 'Ambiente') {
    return ['Istituzione colonia felina', 'Autorizzazione paesaggistica semplificata'];
  } else if (formData.categoria === 'Autorizzazioni') {
    return ['Accesso agli atti', 'Valutazione preventiva', 'Permesso di costruire'];
  }
  return [];
});

// Gestione invio
const handleSubmit = () => {
  alert('Richiesta inviata con successo!');
  console.log('Dati inviati:', formData);
  // Qui potresti resettare il form o fare una chiamata API
};
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 2rem auto;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
}

h1 {
  text-align: center;
  color: #444;
  margin-bottom: 2rem;
}

/* Box Grigio con Bordo */
.section-box {
  background-color: #f4f4f4;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 2rem;
}

.section-title {
  margin-top: 0;
  margin-bottom: 15px;
  font-size: 1.2rem;
  color: #555;
  font-weight: bold;
}

/* Box Bianco Interno */
.white-box {
  background-color: #ffffff;
  border-radius: 4px;
  padding: 20px;
  border: 1px solid #e0e0e0;
}

/* Campi Form */
.form-group {
  margin-bottom: 1.5rem;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-weight: 600;
  margin-bottom: 5px;
}

.form-group input, 
.form-group select, 
.form-group textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

.char-counter {
  text-align: right;
  font-size: 0.8rem;
  color: #777;
  margin-top: 5px;
}

/* Privacy */
.privacy-text {
  font-size: 0.9rem;
  margin-bottom: 10px;
}

.privacy-check {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 500;
}

/* Bottone */
.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.btn-submit {
  background-color: #bc9e82; /* Marrone chiaro / Beige scuro */
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background 0.3s;
}

.btn-submit:hover {
  background-color: #a68a6f;
}

/* Obbligatorietà */
label::after {
  color: red;
  margin-left: 2px;
}
</style>