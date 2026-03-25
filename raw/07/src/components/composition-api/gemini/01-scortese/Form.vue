<template>
  <div class="page-container">
    <div class="form-card">
      <h1 class="main-title">Richiesta assistenza</h1>

      <form @submit.prevent="handleSubmit">
        
        <!-- SEZIONE 1: RICHIEDENTE -->
        <div class="section-container">
          <h2 class="section-title">Richiedente</h2>
          <div class="fields-box">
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
        <div class="section-container">
          <h2 class="section-title">Richiesta</h2>
          <div class="fields-box">
            
            <!-- Categoria di servizio -->
            <div class="form-group">
              <label>Categoria di servizio *</label>
              <select v-model="formData.categoria" required @change="formData.servizio = ''">
                <option value="" disabled>Seleziona una categoria</option>
                <option value="Ambiente">Ambiente</option>
                <option value="Autorizzazioni">Autorizzazioni</option>
              </select>
            </div>

            <!-- Servizio (Condizionato dalla categoria) -->
            <div class="form-group">
              <label>Servizio *</label>
              <select v-model="formData.servizio" :disabled="!formData.categoria" required>
                <option value="" disabled>Seleziona un servizio</option>
                <option v-for="opt in opzioniServizio" :key="opt" :value="opt">
                  {{ opt }}
                </option>
              </select>
            </div>

            <!-- Dettagli -->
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

        <!-- PRIVACY -->
        <div class="privacy-section">
          <p>Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.</p>
          <div class="checkbox-group">
            <input type="checkbox" id="privacy" v-model="formData.accettoPrivacy" required />
            <label for="privacy">Ho letto e compreso l'informativa sulla privacy *</label>
          </div>
        </div>

        <!-- BOTTONE INVIO -->
        <div class="actions">
          <button type="submit" class="btn-submit">Invia</button>
        </div>

      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue';

// Stato reattivo del form
const formData = reactive({
  nome: '',
  cognome: '',
  email: '',
  categoria: '',
  servizio: '',
  dettagli: '',
  accettoPrivacy: false
});

// Mappa delle opzioni per i servizi
const serviziMap = {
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

// Computed property per filtrare i servizi in base alla categoria scelta
const opzioniServizio = computed(() => {
  return formData.categoria ? serviziMap[formData.categoria] : [];
});

// Gestione invio form
const handleSubmit = () => {
  // Nota: Il 'required' dell'HTML5 gestisce la validazione base.
  // Qui potresti aggiungere chiamate API o logiche custom.
  console.log("Dati inviati con successo:", JSON.parse(JSON.stringify(formData)));
  alert("Richiesta inviata correttamente!");
};
</script>

<style scoped>
/* Reset e Container principale */
.page-container {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f0f2f5;
  min-height: 100vh;
  padding: 40px 20px;
  display: flex;
  justify-content: center;
}

.form-card {
  background: #ffffff;
  max-width: 800px;
  width: 100%;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.main-title {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 2rem;
}

/* Stile Sezioni (Box Grigie) */
.section-container {
  background-color: #f5f5f5; /* Sfondo grigio */
  border: 1px solid #ddd;   /* Bordo */
  border-radius: 6px;
  padding: 20px;
  margin-bottom: 25px;
}

.section-title {
  margin-top: 0;
  margin-bottom: 15px;
  font-size: 1.25rem;
  color: #444;
  border-bottom: 2px solid #ccc;
  padding-bottom: 5px;
}

/* Stile Campi (Box Bianchi) */
.fields-box {
  background-color: #ffffff; /* Sfondo bianco per i campi */
  border-radius: 4px;
  padding: 20px;
}

.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-weight: 600;
  margin-bottom: 5px;
  font-size: 0.9rem;
}

.form-group input, 
.form-group select, 
.form-group textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.form-group textarea {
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
  padding: 0 10px;
  color: #555;
  font-size: 0.9rem;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
}

/* Bottone Invia */
.actions {
  display: flex;
  justify-content: flex-end; /* Posizionato a destra */
  margin-top: 20px;
}

.btn-submit {
  background-color: #A67C52; /* Marrone chiaro */
  color: white;
  padding: 12px 30px;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s ease;
}

.btn-submit:hover {
  background-color: #8e6843;
}

.btn-submit:active {
  transform: translateY(1px);
}
</style>