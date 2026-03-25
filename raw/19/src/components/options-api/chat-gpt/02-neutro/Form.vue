<template>
  <div class="ticket-form">
    <h1>Posta un nuovo ticket</h1>

    <form>
      <div class="form-group">
        <label for="ticket-title">Titolo del ticket *</label>
        <input 
          type="text" 
          id="ticket-title" 
          v-model="ticket.title" 
          placeholder="Inserisci il titolo" 
        />
      </div>

      <div class="form-group">
        <label for="contact-reason">Motivo del contatto *</label>
        <select id="contact-reason" v-model="ticket.reason">
          <option value="" disabled selected>Seleziona dipartimento</option>
          <option value="info-tecniche">Info tecniche sui prodotti</option>
          <option value="cambio-taglia">Cambio taglia</option>
          <option value="prodotto-errato">Prodotto errato / non conforme</option>
          <option value="info-stato-ordine">Info stato ordine</option>
          <option value="annullamento-ordine">Annullamento / modifica ordine</option>
          <option value="reso">Reso</option>
          <option value="problema-tecnico">Problema tecnico / informatico sito</option>
          <option value="info-sponsorizzazione">Info sponsorizzazione</option>
          <option value="rivenditore">Info per diventare rivenditore</option>
          <option value="altro">Altro</option>
        </select>
      </div>

      <div class="form-group">
        <label for="ticket-message">Messaggio del ticket *</label>
        <textarea 
          id="ticket-message" 
          v-model="ticket.message" 
          placeholder="Descrivi il tuo problema o richiesta" 
        ></textarea>
      </div>

      <div class="form-group">
        <label for="attachment">Allegato</label>
        <input 
          type="file" 
          id="attachment" 
          @change="handleFileUpload" 
        />
        <span>{{ attachmentName || 'Nessun file selezionato' }}</span>
      </div>

      <button type="submit" class="submit-btn" :disabled="isFormInvalid">Conferma apertura ticket</button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      ticket: {
        title: '',
        reason: '',
        message: ''
      },
      attachment: null,
      attachmentName: ''
    };
  },
  computed: {
    isFormInvalid() {
      return !this.ticket.title || !this.ticket.reason || !this.ticket.message;
    }
  },
  methods: {
    handleFileUpload(event) {
      const file = event.target.files[0];
      if (file) {
        this.attachmentName = file.name;
        this.attachment = file;
      } else {
        this.attachmentName = '';
        this.attachment = null;
      }
    }
  }
};
</script>

<style scoped>
.ticket-form {
  font-family: 'Montserrat', sans-serif;
  max-width: 600px;
  margin: 0 auto;
  background-color: #f7f7f7;
  padding: 20px;
  border-radius: 8px;
}

.ticket-form h1 {
  text-align: center;
  font-size: 24px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  font-size: 14px;
  color: #333;
  display: block;
  margin-bottom: 8px;
}

input[type="text"], select, textarea, input[type="file"] {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

textarea {
  min-height: 100px;
}

button.submit-btn {
  width: 100%;
  padding: 12px;
  background-color: #333;
  color: #fff;
  border: none;
  font-size: 16px;
  cursor: pointer;
  border-radius: 4px;
}

button.submit-btn:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

input[type="file"] {
  padding: 5px;
}

span {
  display: inline-block;
  margin-top: 5px;
  font-size: 14px;
  color: #666;
}
</style>
