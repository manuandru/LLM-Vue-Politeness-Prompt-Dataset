<template>
  <div class="form-container">
    <header class="form-header">
      <h1>PÀSSIONE<span>BEAUTY</span></h1>
      <hr />
      <h2>INVIA UNA RICHIESTA</h2>
    </header>

    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="email">E-mail<span class="required">*</span></label>
        <input type="email" id="email" v-model="formData.email" required />
      </div>

      <div class="row">
        <div class="form-group col">
          <label for="nome">Nome<span class="required">*</span></label>
          <input type="text" id="nome" v-model="formData.nome" required />
        </div>
        <div class="form-group col">
          <label for="cognome">Cognome<span class="required">*</span></label>
          <input type="text" id="cognome" v-model="formData.cognome" required />
        </div>
      </div>

      <div class="form-group">
        <label>Numero di telefono</label>
        <div class="phone-input">
          <select v-model="formData.country">
            <option value="Italy">Italy (Italia)</option>
            </select>
          <div class="phone-number">
            <span class="prefix">+39</span>
            <input type="tel" v-model="formData.telefono" />
          </div>
        </div>
      </div>

      <div class="form-group">
        <label for="ordine">Numero d'ordine</label>
        <p class="helper-text">Inserire solo numeri (senza caratteri aggiuntivi)</p>
        <input type="text" id="ordine" v-model="formData.numeroOrdine" @input="validateNumbers" />
      </div>

      <div class="form-group">
        <label for="oggetto">Oggetto della richiesta<span class="required">*</span></label>
        <input type="text" id="oggetto" v-model="formData.oggetto" required />
      </div>

      <div class="form-group">
        <label for="descrizione">Descrizione</label>
        <textarea 
          id="descrizione" 
          v-model="formData.descrizione" 
          placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
        ></textarea>
      </div>

      <div class="form-group">
        <label>Allegati</label>
        <div class="file-input-wrapper">
          <input type="file" @change="handleFileUpload" id="file" />
        </div>
      </div>

      <button type="submit" class="submit-btn">INVIA</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'RequestForm',
  data() {
    return {
      // Stato del form
      formData: {
        email: '',
        nome: '',
        cognome: '',
        country: 'Italy',
        telefono: '',
        numeroOrdine: '',
        oggetto: '',
        descrizione: '',
        allegato: null
      }
    };
  },
  methods: {
    // Validazione semplice per permettere solo numeri nel campo ordine
    validateNumbers() {
      this.formData.numeroOrdine = this.formData.numeroOrdine.replace(/\D/g, '');
    },
    // Gestione del file caricato
    handleFileUpload(event) {
      this.formData.allegato = event.target.files[0];
    },
    // Metodo attivato all'invio (prevented)
    handleSubmit() {
      console.log("Dati del form pronti per l'invio:", this.formData);
      alert("Grazie! La tua richiesta è stata registrata localmente.");
    }
  }
};
</script>

<style scoped>
/* Reset di base e stile contenitore */
.form-container {
  max-width: 800px;
  margin: 20px auto;
  font-family: Arial, sans-serif;
  color: #333;
  padding: 0 15px;
}

.form-header {
  text-align: center;
  margin-bottom: 30px;
}

.form-header h1 {
  letter-spacing: 2px;
  font-weight: 700;
  margin-bottom: 5px;
}

.form-header h1 span {
  font-weight: 300;
}

.form-header h2 {
  text-align: left;
  font-size: 1.2rem;
  margin-top: 20px;
  text-transform: uppercase;
}

/* Griglia e Layout */
.form-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
}

.row {
  display: flex;
  gap: 20px;
}

.col {
  flex: 1;
}

/* Label e Input */
label {
  font-size: 0.9rem;
  margin-bottom: 8px;
  font-weight: 500;
}

.required {
  color: #d9534f;
  margin-left: 3px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  padding: 10px;
  border: 1px solid #000;
  border-radius: 0; /* Stile squadrato come nell'immagine */
  font-size: 1rem;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

.helper-text {
  font-size: 0.8rem;
  color: #666;
  margin: -5px 0 8px 0;
}

/* Stile speciale per il telefono */
.phone-input {
  display: flex;
  gap: 10px;
}

.phone-number {
  flex-grow: 1;
  display: flex;
  border: 1px solid #000;
}

.prefix {
  padding: 10px;
  background: #f9f9f9;
  border-right: 1px solid #000;
  font-size: 0.9rem;
}

.phone-number input {
  border: none;
  width: 100%;
}

/* Allegati */
.file-input-wrapper {
  border: 1px solid #000;
  padding: 10px;
}

/* Bottone */
.submit-btn {
  background-color: #000;
  color: #fff;
  padding: 12px 40px;
  border: none;
  cursor: pointer;
  font-weight: bold;
  letter-spacing: 1px;
  transition: opacity 0.3s;
}

.submit-btn:hover {
  opacity: 0.8;
}

/* Mobile responsive */
@media (max-width: 600px) {
  .row {
    flex-direction: column;
    gap: 0;
  }
}
</style>
