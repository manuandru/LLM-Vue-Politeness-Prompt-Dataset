<template>
  <div class="container">
    <div class="form-card">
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
            <option value="" disabled selected>Seleziona sesso</option>
            <option value="M">Maschio</option>
            <option value="F">Femmina</option>
            <option value="Non binario">Non binario</option>
          </select>
        </div>

        <div class="form-group">
          <label>Provincia di nascita <span class="required">*</span></label>
          <select v-model="formData.provNascita" required>
            <option value="" disabled selected>Seleziona provincia</option>
            <option v-for="prov in province" :key="prov" :value="prov">{{ prov }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di nascita <span class="required">*</span></label>
          <select v-model="formData.comuneNascita" required>
            <option value="" disabled selected>Seleziona comune</option>
            <option value="Roma">Roma</option>
            <option value="Milano">Milano</option>
            <option value="Napoli">Napoli</option>
            </select>
        </div>

        <div class="form-group">
          <label>Codice fiscale <span class="required">*</span></label>
          <input type="text" v-model="formData.codiceFiscale" placeholder="Codice fiscale" required />
        </div>

        <div class="form-group">
          <label>Cittadinanza <span class="required">*</span></label>
          <select v-model="formData.cittadinanza" required>
            <option value="" disabled selected>Seleziona cittadinanza</option>
            <option value="Italiana">Italiana</option>
            <option value="Straniera">Straniera</option>
          </select>
        </div>

        <div class="form-group">
          <label>Provincia di residenza <span class="required">*</span></label>
          <select v-model="formData.provResidenza" required>
            <option value="" disabled selected>Seleziona provincia</option>
            <option v-for="prov in province" :key="prov" :value="prov">{{ prov }}</option>
          </select>
        </div>

        <div class="form-group">
          <label>Comune di residenza <span class="required">*</span></label>
          <select v-model="formData.comuneResidenza" required>
            <option value="" disabled selected>Seleziona comune</option>
            <option value="Roma">Roma</option>
            <option value="Milano">Milano</option>
            <option value="Napoli">Napoli</option>
          </select>
        </div>

        <div class="form-group">
          <label>CAP di residenza <span class="required">*</span></label>
          <input type="text" v-model="formData.cap" placeholder="CAP di residenza" required />
        </div>

        <div class="form-group">
          <label>Indirizzo di residenza <span class="required">*</span></label>
          <input type="text" v-model="formData.indirizzo" placeholder="Indirizzo di residenza" required />
        </div>

        <div class="form-group">
          <label>Telefono</label>
          <input type="text" v-model="formData.telefono" placeholder="Telefono" />
        </div>

        <div class="button-container">
          <button type="button" class="btn-verify">Verifica dati</button>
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
      // Esempio ridotto di province per brevità
      province: ['AG', 'AL', 'AN', 'AO', 'AR', 'AP', 'AT', 'AV', 'BA', 'BT', 'BL', 'BN', 'BG', 'BI', 'BO', 'BZ', 'BS', 'BR', 'CA', 'CL', 'CB', 'CE', 'CT', 'CZ', 'CH', 'CO', 'CS', 'CR', 'KR', 'CN', 'EN', 'FM', 'FE', 'FI', 'FG', 'FC', 'FR', 'GE', 'GO', 'GR', 'IM', 'IS', 'SP', 'AQ', 'LT', 'LE', 'LC', 'LI', 'LO', 'LU', 'MC', 'MN', 'MS', 'MT', 'ME', 'MI', 'MO', 'MB', 'NA', 'NO', 'NU', 'OR', 'PD', 'PA', 'PR', 'PV', 'PG', 'PU', 'PE', 'PC', 'PI', 'PT', 'PN', 'PZ', 'PO', 'RG', 'RA', 'RC', 'RE', 'RI', 'RN', 'RM', 'RO', 'SA', 'SS', 'SV', 'SI', 'SR', 'SO', 'TA', 'TE', 'TR', 'TO', 'TP', 'TN', 'TV', 'TS', 'UD', 'VA', 'VE', 'VB', 'VC', 'VR', 'VV', 'VI', 'VT']
    };
  }
};
</script>

<style scoped>
.container {
  display: flex;
  justify-content: center;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.form-card {
  background-color: #f5f5f5; /* White Smoke / Light Gray */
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
  width: 30%;
  font-weight: bold;
  text-align: left;
}

.form-group input, 
.form-group select {
  width: 70%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; /* Garantisce che la larghezza sia identica */
  font-size: 14px;
}

/* Allineamento date picker e select con i campi di testo */
select {
  background-color: white;
}

.required {
  color: red;
}

.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.btn-verify {
  background-color: #000080; /* Blu scuro */
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s;
}

.btn-verify:hover {
  background-color: #000066;
}
</style>