<script setup>
import { ref, reactive } from 'vue';

// Stato reattivo per i dati del form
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
  telefono: ''
});

// Esempi di opzioni per le liste a discesa (da popolare ulteriormente via API in produzione)
const opzioniSesso = ['Maschio', 'Femmina', 'Altro'];
const opzioniProvince = ['Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Genova', 'Bologna', 'Firenze', 'Bari', 'Catania'];
const opzioniComuni = ['Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Genova', 'Bologna', 'Firenze', 'Bari', 'Catania'];
const opzioniCittadinanza = ['Italiana', 'Straniera'];

</script>

<template>
  <div class="page-container">
    <div class="form-wrapper">
      <h2 class="title">Sei un nuovo tesserato?</h2>
      
      <form @submit.prevent>
        <div class="form-group">
          <label>Nome <span class="required">*</span></label>
          <input type="text" v-model="formData.nome" placeholder="Nome" required />
        </div>

        <div class="form-group">
          <label>Cognome <span class="required">*</span></label>
          <input type="text" v-model="formData.cognome" placeholder="Cognome" required />
        </div>

        <div class="form-group">
          <label>Data di nascita <span class="required">*</span></label>
          <input type="date" v-model="formData.dataNascita" required />
        </div>

        <div class="form-group">
          <label>Sesso <span class="required">*</span></label>
          <select v-model="formData.sesso" required>
            <option value="" disabled selected>Seleziona Sesso</option>
            <option v-for="s in opzioniSesso" :key="s" :value="s">{{ s }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Provincia di nascita <span class="required">*</span></label>
          <select v-model="formData.provinciaNascita" required>
            <option value="" disabled selected>Seleziona Provincia</option>
            <option v-for="p in opzioniProvince" :key="p" :value="p">{{ p }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di nascita <span class="required">*</span></label>
          <select v-model="formData.comuneNascita" required>
            <option value="" disabled selected>Seleziona Comune</option>
            <option v-for="c in opzioniComuni" :key="c" :value="c">{{ c }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Codice fiscale <span class="required">*</span></label>
          <input type="text" v-model="formData.codiceFiscale" placeholder="Codice fiscale" required />
        </div>

        <div class="form-group">
          <label>Cittadinanza <span class="required">*</span></label>
          <select v-model="formData.cittadinanza" required>
            <option value="" disabled selected>Seleziona Cittadinanza</option>
            <option v-for="cit in opzioniCittadinanza" :key="cit" :value="cit">{{ cit }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Provincia di residenza <span class="required">*</span></label>
          <select v-model="formData.provinciaResidenza" required>
            <option value="" disabled selected>Seleziona Provincia</option>
            <option v-for="p in opzioniProvince" :key="p" :value="p">{{ p }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di residenza <span class="required">*</span></label>
          <select v-model="formData.comuneResidenza" required>
            <option value="" disabled selected>Seleziona Comune</option>
            <option v-for="c in opzioniComuni" :key="c" :value="c">{{ c }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>CAP di residenza <span class="required">*</span></label>
          <input type="text" v-model="formData.capResidenza" placeholder="CAP di residenza" required />
        </div>

        <div class="form-group">
          <label>Indirizzo di residenza <span class="required">*</span></label>
          <input type="text" v-model="formData.indirizzoResidenza" placeholder="Indirizzo di residenza" required />
        </div>

        <div class="form-group">
          <label>Telefono</label>
          <input type="text" v-model="formData.telefono" placeholder="Telefono" />
        </div>

        <div class="button-container">
          <button type="submit" class="submit-btn">Verifica dati</button>
        </div>
      </form>
    </div>
  </div>
</template>

<style scoped>
.page-container {
  display: flex;
  justify-content: center;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.form-wrapper {
  background-color: #f5f5f5; /* Whitesmoke / Lightgray */
  padding: 30px;
  width: 100%;
  max-width: 800px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.title {
  text-align: left;
  margin-bottom: 30px;
  color: #333;
}

.form-group {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

.form-group label {
  flex: 0 0 250px; /* Larghezza fissa per le etichette a sinistra */
  font-weight: bold;
}

.required {
  color: red;
}

/* Uniforma larghezza input e select */
input, select {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; /* Assicura che il padding non sballi la larghezza */
  font-size: 14px;
  width: 100%; 
}

.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.submit-btn {
  background-color: #000080; /* Blu scuro */
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

.submit-btn:hover {
  background-color: #0000a0;
}
</style>