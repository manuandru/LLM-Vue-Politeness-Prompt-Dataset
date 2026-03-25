<template>
  <div class="form-wrapper">
    <h2 class="form-title">Posta un nuovo ticket</h2>

    <form @submit.prevent="submitTicket" class="ticket-form">
      
      <div class="form-group">
        <label for="title">Titolo del ticket <span class="required">*</span></label>
        <input 
          type="text" 
          id="title" 
          v-model="form.title" 
          class="form-control"
        >
      </div>

      <div class="form-group">
        <label for="department">Motivo del contatto <span class="required">*</span></label>
        <div class="select-wrapper">
          <select id="department" v-model="form.department" class="form-control">
            <option value="" disabled selected>Seleziona dipartimento</option>
            <option v-for="(dept, index) in departments" :key="index" :value="dept">
              {{ dept }}
            </option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label for="message">Messaggio del ticket <span class="required">*</span></label>
        <textarea 
          id="message" 
          v-model="form.message" 
          class="form-control textarea"
          rows="5"
        ></textarea>
      </div>

      <div class="form-group">
        <label for="file">Allegato</label>
        <input 
          type="file" 
          id="file" 
          @change="handleFileUpload" 
          class="form-control-file"
        >
        <p class="help-text">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

      <button type="submit" class="submit-btn">
        Conferma apertura ticket
      </button>

    </form>
  </div>
</template>

<script>
export default {
  name: "TicketForm",
  data() {
    return {
      form: {
        title: "",
        department: "", // Default vuoto per mostrare il placeholder
        message: "",
        file: null
      },
      departments: [
        "Info tecniche sui prodotti",
        "Cambio taglia",
        "Prodotto errato / non conforme",
        "Info stato ordine",
        "Annullamento / modifica ordine",
        "Reso",
        "Problema tecnico / informatico sito",
        "Info sponsorizzazione",
        "Info per diventare rivenditore",
        "Altro"
      ]
    };
  },
  methods: {
    handleFileUpload(event) {
      this.form.file = event.target.files[0];
    },
    submitTicket() {
      // Logica di invio non richiesta, ma pronta per l'implementazione
      console.log("Form inviato:", this.form);
    }
  }
};
</script>

<style scoped>
/* Importazione Font Montserrat */
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap');

/* Reset base per il componente */
* {
  box-sizing: border-box;
}

.form-wrapper {
  font-family: 'Montserrat', sans-serif;
  background-color: #f5f5f5; /* Grigio chiaro sfondo generale */
  padding: 30px;
  max-width: 800px;
  margin: 0 auto;
  border-radius: 4px;
}

.form-title {
  font-size: 24px;
  font-weight: 700;
  color: #212529;
  margin-bottom: 25px;
  margin-top: 0;
}

.ticket-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

label {
  font-size: 14px;
  color: #333;
  margin-bottom: 8px;
  font-weight: 400;
}

.required {
  color: #333; /* Nell'immagine l'asterisco è scuro, non rosso */
}

/* Stile Input e Select */
.form-control {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #e5e5e5; /* Bordo grigio molto chiaro */
  border-radius: 4px;
  font-family: 'Montserrat', sans-serif;
  font-size: 14px;
  color: #495057;
  background-color: #fff;
  outline: none;
  transition: border-color 0.2s;
}

.form-control:focus {
  border-color: #aaa;
}

/* Stile specifico per Textarea */
.textarea {
  resize: vertical;
  min-height: 100px;
}

/* Stile specifico per File Input */
.form-control-file {
  background-color: #fff;
  border: 1px solid #e5e5e5;
  border-radius: 4px;
  padding: 6px;
  width: 100%;
  font-size: 14px;
  color: #495057;
}

/* Stile per il selettore file nativo (webkit) per avvicinarsi all'immagine */
input[type="file"]::file-selector-button {
  background-color: #e9ecef;
  border: 1px solid #ced4da;
  border-radius: 2px;
  padding: 4px 8px;
  margin-right: 10px;
  font-family: 'Montserrat', sans-serif;
  cursor: pointer;
  color: #333;
}

.help-text {
  font-size: 13px;
  color: #6c757d;
  margin-top: 8px;
  margin-bottom: 0;
}

/* Bottone Conferma */
.submit-btn {
  background-color: #212529; /* Colore scuro 'quasi nero' */
  color: #ffffff;
  font-family: 'Montserrat', sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 12px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  width: 100%;
  margin-top: 10px;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #000000;
}

/* Gestione Select Placeholder colore */
select:required:invalid {
  color: #6c757d;
}
option[value=""][disabled] {
  display: none;
}
option {
  color: #333;
}
</style>