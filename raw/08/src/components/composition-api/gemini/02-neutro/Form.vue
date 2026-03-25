<script setup>
import { ref, reactive } from 'vue';

// Stato del form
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

// Esempi di dati per i menu a discesa (Dataset semplificato per brevità)
const opzioniSesso = ['M', 'F', 'Altro'];
const province = ['AG', 'AL', 'AN', 'AO', 'AR', 'AP', 'AT', 'AV', 'BA', 'BT', 'BL', 'BN', 'BG', 'BI', 'BO', 'BZ', 'BS', 'BR', 'CA', 'CL', 'CB', 'CE', 'CT', 'CZ', 'CH', 'CO', 'CS', 'CR', 'KR', 'CN', 'EN', 'FM', 'FE', 'FI', 'FG', 'FC', 'GE', 'GO', 'GR', 'IM', 'IS', 'SP', 'LT', 'LE', 'LC', 'LI', 'LO', 'LU', 'MC', 'MN', 'MS', 'MT', 'ME', 'MI', 'MO', 'MB', 'NA', 'NO', 'NU', 'OR', 'PD', 'PA', 'PR', 'PV', 'PG', 'PU', 'PE', 'PC', 'PI', 'PT', 'PN', 'PZ', 'PO', 'RG', 'RA', 'RC', 'RE', 'RI', 'RN', 'RM', 'RO', 'SA', 'SS', 'SV', 'SI', 'SR', 'SO', 'SU', 'TA', 'TE', 'TR', 'TO', 'TP', 'TN', 'TV', 'TS', 'UD', 'VA', 'VE', 'VB', 'VC', 'VR', 'VV', 'VI', 'VT'];
const cittadinanze = ['Italiana', 'Straniera'];
const comuniEsempio = ['Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Genova', 'Bologna', 'Firenze'];

const handleVerifica = () => {
  console.log("Dati inviati per la verifica:", formData);
  alert("Logica di verifica attivata (vedi console)");
};
</script>

<template>
  <div class="page-container">
    <div class="form-card">
      <h2 class="title">Sei un nuovo tesserato?</h2>

      <form @submit.prevent="handleVerifica">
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
            <option v-for="p in province" :key="p" :value="p">{{ p }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di nascita <span class="required">*</span></label>
          <select v-model="formData.comuneNascita" required>
            <option value="" disabled selected>Seleziona comune</option>
            <option v-for="c in comuniEsempio" :key="c" :value="c">{{ c }}</option>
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
            <option v-for="cit in cittadinanze" :key="cit" :value="cit">{{ cit }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Provincia di residenza <span class="required">*</span></label>
          <select v-model="formData.provinciaResidenza" required>
            <option value="" disabled selected>Seleziona provincia</option>
            <option v-for="p in province" :key="p" :value="p">{{ p }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di residenza <span class="required">*</span></label>
          <select v-model="formData.comuneResidenza" required>
            <option value="" disabled selected>Seleziona comune</option>
            <option v-for="c in comuniEsempio" :key="c" :value="c">{{ c }}</option>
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
          <input type="tel" v-model="formData.telefono" placeholder="Inserisci il numero di telefono">
        </div>

        <div class="button-container">
          <button type="submit" class="btn-verify">Verifica dati</button>
        </div>
      </form>
    </div>
  </div>
</template>

<style scoped>
/* Contenitore principale */
.page-container {
  display: flex;
  justify-content: center;
  padding: 20px;
  font-family: Arial, sans-serif;
}

/* Card del form con sfondo grigio chiaro */
.form-card {
  background-color: whitesmoke;
  padding: 30px;
  border-radius: 8px;
  width: 100%;
  max-width: 800px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

/* Titolo in alto a sinistra */
.title {
  text-align: left;
  margin-bottom: 25px;
  color: #333;
}

/* Struttura a riga: etichetta a sinistra, input a destra */
.form-group {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

.form-group label {
  flex: 0 0 30%; /* Larghezza fissa per l'etichetta */
  font-weight: bold;
  font-size: 14px;
}

/* Input ed elenchi a discesa con stessa larghezza */
.form-group input, 
.form-group select {
  flex: 1; /* Occupa il resto dello spazio */
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box; /* Assicura che padding non sballi la larghezza */
}

/* Colore rosso per i campi obbligatori */
.required {
  color: red;
}

/* Container per il pulsante allineato a destra */
.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

/* Stile del pulsante: testo bianco su blu scuro */
.btn-verify {
  background-color: #00008b; /* DarkBlue */
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s;
}

.btn-verify:hover {
  background-color: #0000cd;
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