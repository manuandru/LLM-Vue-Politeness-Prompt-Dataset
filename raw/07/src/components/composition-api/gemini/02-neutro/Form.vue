<template>
  <div class="page-container">
    <div class="form-wrapper">
      <h1>Richiesta assistenza</h1>

      <form @submit.prevent="handleSubmit">
        
        <!-- SEZIONE RICHIEDENTE -->
        <div class="section-box">
          <h2 class="section-title">Richiedente</h2>
          <div class="white-card">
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

        <!-- SEZIONE RICHIESTA -->
        <div class="section-box">
          <h2 class="section-title">Richiesta</h2>
          <div class="white-card">
            <div class="form-group">
              <label>Categoria di servizio *</label>
              <select v-model="formData.categoria" required @change="formData.servizio = ''">
                <option value="" disabled>Seleziona una categoria</option>
                <option value="Ambiente">Ambiente</option>
                <option value="Autorizzazioni">Autorizzazioni</option>
              </select>
            </div>

            <div class="form-group">
              <label>Servizio *</label>
              <select v-model="formData.servizio" :disabled="!formData.categoria" required>
                <option value="" disabled>Seleziona un servizio</option>
                <option v-for="opzione in opzioniServizio" :key="opzione" :value="opzione">
                  {{ opzione }}
                </option>
              </select>
            </div>

            <div class="form-group">
              <label>Dettagli *</label>
              <textarea 
                v-model="formData.dettagli" 
                maxlength="600" 
                placeholder="Inserisci i dettagli della richiesta" 
                required
              ></textarea>
              <div class="char-counter">
                Caratteri: {{ formData.dettagli.length }} / 600
              </div>
            </div>
          </div>
        </div>

        <!-- PRIVACY -->
        <div class="privacy-section">
          <p>Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.</p>
          <div class="checkbox-group">
            <input 
              type="checkbox" 
              id="privacy" 
              v-model="formData.privacyAccepted" 
              required 
            />
            <label for="privacy">Ho letto e compreso l'informativa sulla privacy *</label>
          </div>
        </div>

        <!-- PULSANTE INVIO -->
        <div class="button-container">
          <button type="submit" class="btn-submit">Invia</button>
        </div>

      </form>
    </div>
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
  privacyAccepted: false
});

// Mappa delle opzioni condizionali
const serviziPerCategoria = {
  'Ambiente': [
    'Istituzione colonia felina', 
    'Autorizzazione paesaggistica semplificata'
  ],
  'Autorizzazioni': [
    'Accesso agli atti', 
    'Valutazione preventiva', 
    'Permesso di costruire'
  ]
};

// Logica per popolare il secondo select in base al primo
const opzioniServizio = computed(() => {
  return formData.categoria ? serviziPerCategoria[formData.categoria] : [];
});

// Funzione di invio
const handleSubmit = () => {
  console.log('Dati inviati:', JSON.stringify(formData, null, 2));
  alert('Richiesta inviata con successo!');
};
</script>

<style scoped>
.page-container {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f9f9f9;
  padding: 20px;
  min-height: 100vh;
  display: flex;
  justify-content: center;
}

.form-wrapper {
  width: 100%;
  max-width: 800px;
}

h1 {
  color: #333;
  margin-bottom: 20px;
}

/* Stile Box Grigio */
.section-box {
  background-color: #f2f2f2;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 30px;
}

.section-title {
  margin-top: 0;
  margin-bottom: 15px;
  font-size: 1.25rem;
  color: #444;
}

/* Stile Box Bianco interno */
.white-card {
  background-color: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  padding: 20px;
}

.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-weight: bold;
  margin-bottom: 5px;
  font-size: 0.9rem;
}

input, select, textarea {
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
  color: #666;
  margin-top: 5px;
}

/* Privacy */
.privacy-section {
  margin: 20px 0;
  font-size: 0.9rem;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
}

/* Bottone Marrone Chiaro */
.button-container {
  display: flex;
  justify-content: flex-end;
}

.btn-submit {
  background-color: #bc8f8f; /* Rosy Brown / Marrone Chiaro */
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background-color 0.3s;
}

.btn-submit:hover {
  background-color: #a67c7c;
}

.btn-submit:active {
  background-color: #8b6b6b;
}
</style>