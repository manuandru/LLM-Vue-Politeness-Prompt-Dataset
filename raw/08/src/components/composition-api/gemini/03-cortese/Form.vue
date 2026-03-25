<script setup>
import { ref, reactive } from 'vue';

// Stato del form con i campi richiesti
const formData = reactive({
  nome: '',
  cognome: '',
  dataNascita: '',
  sesso: '',
  provinciaNascita: '',
  comuneNascita: '',
  codiceFiscale: '',
  cittadinanza: '',
  provinciaResidenza: '',
  comuneResidenza: '',
  capResidenza: '',
  indirizzoResidenza: '',
  telefono: '' // Unico campo non obbligatorio
});

// Opzioni per gli elenchi a discesa (Esempio semplificato)
const opzioniSesso = ['Maschio', 'Femmina', 'Altro'];
const opzioniProvince = ['Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Bari', 'Bologna', 'Firenze'];
const opzioniComuni = ['Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Bari', 'Bologna', 'Firenze'];
const opzioniCittadinanza = ['Italiana', 'Straniera'];

// Funzione di gestione del click (senza logica di invio come richiesto)
const verificaDati = () => {
  console.log("Dati inviati per la verifica:", formData);
  alert("Pulsante cliccato! I dati sono pronti per la verifica.");
};
</script>

<template>
  <div class="page-container">
    <div class="form-card">
      <h2 class="title">Sei un nuovo tesserato?</h2>

      <form @submit.prevent="verificaDati">
        
        <div class="form-group">
          <label>Nome <span class="required">*</span></label>
          <input type="text" v-model="formData.nome" placeholder="Inserisci il tuo nome" required>
        </div>

        <div class="form-group">
          <label>Cognome <span class="required">*</span></label>
          <input type="text" v-model="formData.cognome" placeholder="Inserisci il tuo cognome" required>
        </div>

        <div class="form-group">
          <label>Data di nascita <span class="required">*</span></label>
          <input type="date" v-model="formData.dataNascita" required>
        </div>

        <div class="form-group">
          <label>Sesso <span class="required">*</span></label>
          <select v-model="formData.sesso" required>
            <option value="" disabled selected>Seleziona sesso</option>
            <option v-for="s in opzioniSesso" :key="s" :value="s">{{ s }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Provincia di nascita <span class="required">*</span></label>
          <select v-model="formData.provinciaNascita" required>
            <option value="" disabled selected>Seleziona provincia</option>
            <option v-for="p in opzioniProvince" :key="p" :value="p">{{ p }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di nascita <span class="required">*</span></label>
          <select v-model="formData.comuneNascita" required>
            <option value="" disabled selected>Seleziona comune</option>
            <option v-for="c in opzioniComuni" :key="c" :value="c">{{ c }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Codice fiscale <span class="required">*</span></label>
          <input type="text" v-model="formData.codiceFiscale" placeholder="Inserisci il codice fiscale" required>
        </div>

        <div class="form-group">
          <label>Cittadinanza <span class="required">*</span></label>
          <select v-model="formData.cittadinanza" required>
            <option value="" disabled selected>Seleziona cittadinanza</option>
            <option v-for="cit in opzioniCittadinanza" :key="cit" :value="cit">{{ cit }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Provincia di residenza <span class="required">*</span></label>
          <select v-model="formData.provinciaResidenza" required>
            <option value="" disabled selected>Seleziona provincia</option>
            <option v-for="p in opzioniProvince" :key="p" :value="p">{{ p }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di residenza <span class="required">*</span></label>
          <select v-model="formData.comuneResidenza" required>
            <option value="" disabled selected>Seleziona comune</option>
            <option v-for="c in opzioniComuni" :key="c" :value="c">{{ c }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>CAP di residenza <span class="required">*</span></label>
          <input type="text" v-model="formData.capResidenza" placeholder="Inserisci il CAP" required>
        </div>

        <div class="form-group">
          <label>Indirizzo di residenza <span class="required">*</span></label>
          <input type="text" v-model="formData.indirizzoResidenza" placeholder="Inserisci l'indirizzo" required>
        </div>

        <div class="form-group">
          <label>Telefono</label>
          <input type="text" v-model="formData.telefono" placeholder="Inserisci il numero di telefono (opzionale)">
        </div>

        <div class="button-container">
          <button type="submit" class="btn-verify">Verifica dati</button>
        </div>

      </form>
    </div>
  </div>
</template>

<style scoped>
/* Contenitore principale per centrare il form e dare lo sfondo */
.page-container {
  display: flex;
  justify-content: center;
  padding: 40px 20px;
  background-color: #f8f8f8; /* White smoke / Light gray */
  min-height: 100vh;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* Card del form */
.form-card {
  background-color: #ffffff;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 800px;
}

/* Titolo in alto a sinistra */
.title {
  text-align: left;
  margin-bottom: 30px;
  color: #333;
  font-size: 1.5rem;
}

/* Struttura a singola colonna: Label a sx, Input a dx */
.form-group {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

.form-group label {
  flex: 0 0 30%; /* Larghezza fissa per le etichette */
  font-weight: 500;
  color: #555;
}

.required {
  color: red;
  font-weight: bold;
}

/* Input e Select con la stessa larghezza */
.form-group input, 
.form-group select {
  flex: 1; /* Occupa tutto lo spazio rimanente */
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  box-sizing: border-box; /* Assicura che padding non sballi la larghezza */
}

/* Allineamento pulsante in fondo a destra */
.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

.btn-verify {
  background-color: #003366; /* Blu scuro */
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  font-size: 1rem;
  transition: background-color 0.2s;
}

.btn-verify:hover {
  background-color: #002244;
}

/* Responsive per schermi piccoli */
@media (max-width: 600px) {
  .form-group {
    flex-direction: column;
    align-items: flex-start;
  }
  .form-group label {
    margin-bottom: 5px;
  }
}
</style>