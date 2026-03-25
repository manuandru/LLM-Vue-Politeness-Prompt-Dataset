<template>
  <div class="container">
    <div class="form-card">
      <h2 class="title">Sei un nuovo tesserato?</h2>
      
      <form @submit.prevent>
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
            <option value="" disabled selected>Seleziona sesso</option>
            <option value="M">Maschio</option>
            <option value="F">Femmina</option>
            <option value="X">Altro</option>
          </select>
        </div>

        <div class="form-group">
          <label>Provincia di nascita <span class="required">*</span></label>
          <select v-model="formData.provNascita">
            <option value="" disabled selected>Seleziona provincia</option>
            <option v-for="prov in province" :key="prov" :value="prov">{{ prov }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di nascita <span class="required">*</span></label>
          <select v-model="formData.comuneNascita">
            <option value="" disabled selected>Seleziona comune</option>
            <option value="Roma">Roma</option>
            <option value="Milano">Milano</option>
            <option value="Torino">Torino</option>
            <option value="Napoli">Napoli</option>
            <option value="Palermo">Palermo</option>
            </select>
        </div>

        <div class="form-group">
          <label>Codice fiscale <span class="required">*</span></label>
          <input type="text" v-model="formData.codiceFiscale" placeholder="Inserisci codice fiscale" />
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
            <option v-for="prov in province" :key="prov" :value="prov">{{ prov }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di residenza <span class="required">*</span></label>
          <select v-model="formData.comuneResidenza">
            <option value="" disabled selected>Seleziona comune</option>
            <option value="Roma">Roma</option>
            <option value="Milano">Milano</option>
            <option value="Torino">Torino</option>
            </select>
        </div>

        <div class="form-group">
          <label>CAP di residenza <span class="required">*</span></label>
          <input type="text" v-model="formData.cap" placeholder="Inserisci CAP" />
        </div>

        <div class="form-group">
          <label>Indirizzo di residenza <span class="required">*</span></label>
          <input type="text" v-model="formData.indirizzo" placeholder="Via/Piazza, Numero Civico" />
        </div>

        <div class="form-group">
          <label>Telefono</label>
          <input type="text" v-model="formData.telefono" placeholder="Inserisci numero di telefono" />
        </div>

        <div class="button-container">
          <button type="button" class="submit-btn">Verifica dati</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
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
      // Esempio parziale di province italiane
      province: ['AG', 'AL', 'AN', 'AO', 'AR', 'AP', 'AT', 'AV', 'BA', 'BT', 'BL', 'BN', 'BG', 'BI', 'BO', 'BZ', 'BS', 'BR', 'CA', 'CL', 'CB', 'CE', 'CT', 'CZ', 'CH', 'CO', 'CS', 'CR', 'KR', 'CN', 'EN', 'FM', 'FE', 'FI', 'FG', 'FC', 'FR', 'GE', 'GO', 'GR', 'IM', 'IS', 'SP', 'LT', 'LE', 'LC', 'LI', 'LO', 'LU', 'MC', 'MN', 'MS', 'MT', 'ME', 'MI', 'MO', 'MB', 'NA', 'NO', 'NU', 'OR', 'PD', 'PA', 'PR', 'PV', 'PG', 'PU', 'PE', 'PC', 'PI', 'PT', 'PN', 'PZ', 'PO', 'RG', 'RA', 'RC', 'RE', 'RI', 'RN', 'RM', 'RO', 'SA', 'SS', 'SV', 'SI', 'SR', 'SO', 'TA', 'TE', 'TR', 'TO', 'TP', 'TN', 'TV', 'TS', 'UD', 'VA', 'VE', 'VB', 'VC', 'VR', 'VV', 'VI', 'VT']
    }
  }
}
</script>

<style scoped>
.container {
  display: flex;
  justify-content: center;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.form-card {
  background-color: whitesmoke;
  padding: 30px;
  border-radius: 8px;
  width: 100%;
  max-width: 800px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.title {
  text-align: left;
  margin-top: 0;
  margin-bottom: 30px;
  color: #333;
}

.form-group {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

.form-group label {
  flex: 0 0 30%; /* Larghezza etichetta sulla sinistra */
  font-weight: bold;
  font-size: 14px;
}

.required {
  color: red;
}

/* Assicura che input e select siano identici in larghezza e stile */
.form-group input, 
.form-group select {
  flex: 1; /* Occupa il resto dello spazio */
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; /* Include padding nel calcolo della larghezza */
  font-size: 14px;
  height: 40px; /* Altezza fissa per uniformità */
}

.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 25px;
}

.submit-btn {
  background-color: #000080; /* Blu scuro */
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #000066;
}

/* Ottimizzazione per mobile */
@media (max-width: 600px) {
  .form-group {
    flex-direction: column;
    align-items: flex-start;
  }
  .form-group label {
    margin-bottom: 5px;
  }
  .form-group input, 
  .form-group select {
    width: 100%;
  }
}
</style>