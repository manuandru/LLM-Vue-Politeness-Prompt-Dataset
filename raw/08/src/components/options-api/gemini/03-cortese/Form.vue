<template>
  <div class="form-container">
    <h2 class="form-title">Sei un nuovo tesserato?</h2>
    
    <form @submit.prevent class="registration-form">
      <div class="form-group">
        <label>Nome <span class="required">*</span></label>
        <input type="text" v-model="formData.nome" placeholder="Inserisci il tuo nome" />
      </div>

      <div class="form-group">
        <label>Cognome <span class="required">*</span></label>
        <input type="text" v-model="formData.cognome" placeholder="Inserisci il tuo cognome" />
      </div>

      <div class="form-group">
        <label>Data di nascita <span class="required">*</span></label>
        <input type="date" v-model="formData.dataNascita" />
      </div>

      <div class="form-group">
        <label>Sesso <span class="required">*</span></label>
        <select v-model="formData.sesso">
          <option value="" disabled selected>Seleziona il sesso</option>
          <option value="M">Maschio</option>
          <option value="F">Femmina</option>
          <option value="Non Specificato">Non specificato</option>
        </select>
      </div>

      <div class="form-group">
        <label>Provincia di nascita <span class="required">*</span></label>
        <select v-model="formData.provNascita">
          <option value="" disabled selected>Seleziona provincia</option>
          <option v-for="prov in opzioniProvince" :key="prov" :value="prov">{{ prov }}</option>
        </select>
      </div>

      <div class="form-group">
        <label>Comune di nascita <span class="required">*</span></label>
        <select v-model="formData.comuneNascita">
          <option value="" disabled selected>Seleziona comune</option>
          <option v-for="comune in opzioniComuni" :key="comune" :value="comune">{{ comune }}</option>
        </select>
      </div>

      <div class="form-group">
        <label>Codice fiscale <span class="required">*</span></label>
        <input type="text" v-model="formData.codiceFiscale" placeholder="Inserisci il codice fiscale" />
      </div>

      <div class="form-group">
        <label>Cittadinanza <span class="required">*</span></label>
        <select v-model="formData.cittadinanza">
          <option value="" disabled selected>Seleziona cittadinanza</option>
          <option value="Italiana">Italiana</option>
          <option value="Straniera">Straniera</option>
        </select>
      </div>

      <div class="form-group">
        <label>Provincia di residenza <span class="required">*</span></label>
        <select v-model="formData.provResidenza">
          <option value="" disabled selected>Seleziona provincia</option>
          <option v-for="prov in opzioniProvince" :key="'res-'+prov" :value="prov">{{ prov }}</option>
        </select>
      </div>

      <div class="form-group">
        <label>Comune di residenza <span class="required">*</span></label>
        <select v-model="formData.comuneResidenza">
          <option value="" disabled selected>Seleziona comune</option>
          <option v-for="comune in opzioniComuni" :key="'res-'+comune" :value="comune">{{ comune }}</option>
        </select>
      </div>

      <div class="form-group">
        <label>CAP di residenza <span class="required">*</span></label>
        <input type="text" v-model="formData.cap" placeholder="Inserisci il CAP" />
      </div>

      <div class="form-group">
        <label>Indirizzo di residenza <span class="required">*</span></label>
        <input type="text" v-model="formData.indirizzo" placeholder="Inserisci l'indirizzo" />
      </div>

      <div class="form-group">
        <label>Telefono</label>
        <input type="text" v-model="formData.telefono" placeholder="Inserisci il numero di telefono" />
      </div>

      <div class="form-footer">
        <button type="submit" class="btn-submit">Verifica dati</button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'FormTesseramento',
  data() {
    return {
      // Modello dati per il form
      formData: {
        nome: '',
        cognome: '',
        dataNascita: '',
        sesso: '',
        provNascita: '',
        comuneNascita: '',
        codiceFiscale: '',
        cittadinanza: '',
        provResidenza: '',
        comuneResidenza: '',
        cap: '',
        indirizzo: '',
        telefono: ''
      },
      // Liste di esempio per gli elenchi a discesa
      opzioniProvince: ['Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Bologna', 'Firenze', 'Bari'],
      opzioniComuni: ['Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Bologna', 'Firenze', 'Bari', 'Altro']
    };
  },
  methods: {
    // La logica di invio non è richiesta, ma potresti aggiungerla qui
  }
};
</script>

<style scoped>
/* Contenitore principale */
.form-container {
  background-color: whitesmoke;
  padding: 30px;
  max-width: 800px;
  margin: 20px auto;
  border-radius: 8px;
  font-family: Arial, sans-serif;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

/* Titolo in alto a sinistra */
.form-title {
  text-align: left;
  margin-bottom: 30px;
  color: #333;
}

/* Griglia per disporre label a sinistra e input a destra */
.form-group {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

/* Etichette: occupano il 40% dello spazio */
.form-group label {
  flex: 0 0 40%;
  font-weight: bold;
  color: #555;
}

/* Input e Select: occupano il restante 60% e hanno la stessa larghezza */
.form-group input, 
.form-group select {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box; /* Assicura che il padding non sballi la larghezza */
  width: 100%;
}

/* Simbolo obbligatorio */
.required {
  color: red;
  margin-left: 2px;
}

/* Allineamento pulsante in fondo a destra */
.form-footer {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

/* Stile del pulsante richiesto */
.btn-submit {
  background-color: #00008B; /* Blu scuro (DarkBlue) */
  color: white;
  padding: 12px 30px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  font-size: 16px;
  transition: opacity 0.3s;
}

.btn-submit:hover {
  opacity: 0.9;
}

/* Responsive: su schermi piccoli metti l'etichetta sopra l'input */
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