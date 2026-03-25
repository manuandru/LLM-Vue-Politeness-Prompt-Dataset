<template>
  <div class="ticket-form-wrapper">
    <div class="form-header">
      <h2>Posta un nuovo ticket</h2>
    </div>

    <form @submit.prevent="submitTicket" class="ticket-form">
      
      <div class="form-group">
        <label for="title">Titolo del ticket <span>*</span></label>
        <input 
          type="text" 
          id="title" 
          v-model="form.title" 
          class="form-control"
        >
      </div>

      <div class="form-group">
        <label for="reason">Motivo del contatto <span>*</span></label>
        <div class="select-wrapper">
          <select 
            id="reason" 
            v-model="form.reason" 
            class="form-control select-control"
            :class="{ 'placeholder-active': form.reason === defaultReason }"
          >
            <option v-for="(option, index) in reasonOptions" :key="index" :value="option">
              {{ option }}
            </option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label for="message">Messaggio del ticket <span>*</span></label>
        <textarea 
          id="message" 
          v-model="form.message" 
          class="form-control textarea-control" 
          rows="5"
        ></textarea>
      </div>

      <div class="form-group">
        <label for="attachment">Allegato</label>
        <input 
          type="file" 
          id="attachment" 
          @change="handleFileUpload"
          class="form-control file-control" 
          accept=".jpg,.doc,.pdf,.jpeg,.png"
        >
        <p class="help-text">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

      <div class="form-actions">
        <button type="submit" class="submit-btn">
          Conferma apertura ticket
        </button>
      </div>

    </form>
  </div>
</template>

<script>
export default {
  name: 'TicketForm',
  data() {
    return {
      defaultReason: 'Seleziona dipartimento',
      form: {
        title: '',
        reason: 'Seleziona dipartimento', // Valore di default come da richiesta
        message: '',
        file: null
      },
      reasonOptions: [
        'Seleziona dipartimento',
        'Info tecniche sui prodotti',
        'Cambio taglia',
        'Prodotto errato / non conforme',
        'Info stato ordine',
        'Annullamento / modifica ordine',
        'Reso',
        'Problema tecnico / informatico sito',
        'Info sponsorizzazione',
        'Info per diventare rivenditore',
        'Altro'
      ]
    };
  },
  methods: {
    handleFileUpload(event) {
      this.form.file = event.target.files[0];
    },
    submitTicket() {
      // Logica di invio non richiesta, ma predisposta
      console.log('Form inviato:', this.form);
      alert('Ticket pronto per l\'invio (logica simulata)');
    }
  }
};
</script>

<style scoped>
/* Reset base per il componente */
* {
  box-sizing: border-box;
}

.ticket-form-wrapper {
  font-family: 'Montserrat', sans-serif;
  background-color: #F4F4F4; /* Colore di sfondo grigio chiaro */
  padding: 30px;
  max-width: 800px;
  margin: 0 auto;
  color: #333;
}

/* Header */
.form-header h2 {
  font-size: 24px;
  font-weight: 700;
  color: #212529;
  margin-bottom: 25px;
  margin-top: 0;
}

/* Form Groups */
.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  font-size: 14px;
  font-weight: 400;
  color: #333;
  margin-bottom: 8px;
}

label span {
  /* L'asterisco non ha un colore diverso nell'immagine, 
     ma spesso è rosso. Qui lo lascio neutro o scuro per fedeltà visiva */
  color: #333; 
}

/* Input Styling Generico */
.form-control {
  width: 100%;
  padding: 10px 12px;
  font-size: 14px;
  font-family: 'Montserrat', sans-serif;
  color: #555;
  background-color: #fff;
  border: 1px solid #ddd; /* Bordo sottile grigio chiaro */
  border-radius: 4px;
  outline: none;
  transition: border-color 0.2s;
}

.form-control:focus {
  border-color: #aaa;
}

/* Specifiche per Select */
.select-wrapper {
  position: relative;
}

.select-control {
  appearance: none; /* Rimuove lo stile default del browser */
  -webkit-appearance: none;
  -moz-appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%23333' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 10px center;
  background-size: 16px;
  cursor: pointer;
  color: #555;
}

/* Specifiche per File Input */
.file-control {
  padding: 8px; /* Un po' meno padding per il file input */
  background: #fff;
}

/* Testo di aiuto sotto l'input file */
.help-text {
  font-size: 13px;
  color: #666;
  margin-top: 8px;
  margin-bottom: 0;
}

/* Textarea */
.textarea-control {
  resize: vertical;
  min-height: 100px;
}

/* Bottone di invio */
.submit-btn {
  display: block;
  width: 100%;
  padding: 14px;
  background-color: #1F2429; /* Colore scuro simile all'immagine */
  color: #fff;
  border: none;
  border-radius: 5px;
  font-family: 'Montserrat', sans-serif;
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s;
  text-align: center;
  margin-top: 10px;
}

.submit-btn:hover {
  background-color: #333;
}
</style>