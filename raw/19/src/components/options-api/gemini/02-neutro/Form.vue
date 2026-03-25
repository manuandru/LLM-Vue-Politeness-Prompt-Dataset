<template>
  <div class="ticket-form-container">
    <h2 class="form-title">Posta un nuovo ticket</h2>

    <div class="form-body">
      <div class="form-group">
        <label for="ticket-title">Titolo del ticket <span class="required">*</span></label>
        <input 
          type="text" 
          id="ticket-title" 
          v-model="form.title" 
          class="form-control"
        >
      </div>

      <div class="form-group">
        <label for="ticket-department">Motivo del contatto <span class="required">*</span></label>
        <div class="select-wrapper">
          <select 
            id="ticket-department" 
            v-model="form.department" 
            class="form-control"
            :class="{ 'placeholder-active': form.department === defaultDepartment }"
          >
            <option 
              v-for="(option, index) in departments" 
              :key="index" 
              :value="option"
            >
              {{ option }}
            </option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label for="ticket-message">Messaggio del ticket <span class="required">*</span></label>
        <textarea 
          id="ticket-message" 
          v-model="form.message" 
          class="form-control textarea-field"
        ></textarea>
      </div>

      <div class="form-group">
        <label for="ticket-file">Allegato</label>
        <div class="file-input-wrapper form-control">
          <input 
            type="file" 
            id="ticket-file" 
            @change="handleFileUpload"
            accept=".jpg,.doc,.pdf,.jpeg,.png"
          >
        </div>
        <p class="help-text">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

      <button class="submit-btn" @click.prevent="submitTicket">
        Conferma apertura ticket
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: "FormTicket",
  data() {
    return {
      defaultDepartment: "Seleziona dipartimento",
      departments: [
        "Seleziona dipartimento",
        "Info tecniche sui prodotti",
        "Cambio taglia",
        "Prodotto errato / non conforme",
        "Info stato ordine",
        "Annullamento / modifica ordine",
        "Reso",
        "Problema tecnico / informatico sito",
        "Info sponsorizzazione",
        "Info per diventare rivenditore",
        "Altro",
      ],
      form: {
        title: "",
        department: "Seleziona dipartimento", // Default
        message: "",
        file: null,
      },
    };
  },
  methods: {
    handleFileUpload(event) {
      this.form.file = event.target.files[0];
    },
    submitTicket() {
      // Logica non richiesta, ma utile per debug
      console.log("Form inviato:", this.form);
    },
  },
};
</script>

<style scoped>
/* Importazione Font Montserrat */
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap');

/* Reset e Stili Base Container */
.ticket-form-container {
  font-family: 'Montserrat', sans-serif;
  background-color: #f4f4f4; /* Grigio chiaro come sfondo dell'immagine */
  padding: 30px;
  max-width: 800px;
  margin: 0 auto;
  border-radius: 4px;
}

/* Titolo */
.form-title {
  color: #1a1a1a;
  font-size: 24px;
  font-weight: 700;
  margin-top: 0;
  margin-bottom: 25px;
}

/* Gruppi del Form */
.form-group {
  margin-bottom: 20px;
}

/* Etichette (Labels) */
label {
  display: block;
  font-size: 14px;
  color: #444;
  margin-bottom: 8px;
  font-weight: 400;
}

.required {
  color: #444; /* Nell'immagine l'asterisco è dello stesso colore del testo */
}

/* Stili Input Generali (Text, Select, Textarea, File Wrapper) */
.form-control {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #e5e5e5; /* Bordo grigio molto chiaro */
  border-radius: 5px;
  background-color: #ffffff;
  font-family: 'Montserrat', sans-serif;
  font-size: 14px;
  color: #555;
  box-sizing: border-box; /* Assicura che il padding non aumenti la larghezza */
  outline: none;
  transition: border-color 0.2s;
}

.form-control:focus {
  border-color: #ccc;
}

/* Stile specifico Textarea */
.textarea-field {
  min-height: 100px;
  resize: vertical;
}

/* Stile Select */
select.form-control {
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%23555%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E");
  background-repeat: no-repeat;
  background-position: right 15px top 50%;
  background-size: 10px auto;
  cursor: pointer;
}

/* Colore grigio chiaro se è selezionato il placeholder */
.placeholder-active {
  color: #777;
}

/* Stile Input File */
/* Per renderlo identico all'immagine, usiamo un wrapper bianco */
.file-input-wrapper {
  display: flex;
  align-items: center;
  padding: 8px; /* Un po' meno padding per centrare l'input nativo */
}

input[type="file"] {
  font-family: 'Montserrat', sans-serif;
  font-size: 13px;
  color: #555;
  width: 100%;
}

/* Personalizzazione del bottone "Scegli file" (Browser Webkit/Chrome) */
input[type="file"]::file-selector-button {
  border: 1px solid #ddd;
  padding: 5px 10px;
  border-radius: 2px;
  background-color: #efefef;
  font-family: 'Montserrat', sans-serif;
  margin-right: 15px;
  cursor: pointer;
  color: #333;
}

/* Testo di aiuto sotto l'allegato */
.help-text {
  font-size: 13px;
  color: #333;
  margin-top: 8px;
  margin-bottom: 0;
}

/* Bottone di Conferma */
.submit-btn {
  width: 100%;
  background-color: #1e2126; /* Colore scuro 'Gunmetal' dall'immagine */
  color: #ffffff;
  border: none;
  padding: 15px;
  border-radius: 5px;
  font-size: 15px;
  font-family: 'Montserrat', sans-serif;
  cursor: pointer;
  margin-top: 10px;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #333;
}
</style>