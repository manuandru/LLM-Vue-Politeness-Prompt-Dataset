<script setup>
</script>

<template>
  <div class="container">
    <h1>Invia una richiesta</h1>
    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="assistance-type">Per cosa hai bisogno di assistenza?</label>
        <select id="assistance-type" v-model="form.assistanceType">
          <option>Assistenza per l'account</option>
          <!-- Altre opzioni se necessario -->
        </select>
      </div>

      <div class="form-group">
        <label for="email">Indirizzo email</label>
        <input type="email" id="email" v-model="form.email" required>
      </div>

      <div class="form-group">
        <label for="problem-type">Che tipo di problemi si stanno verificando con l'account?</label>
        <select id="problem-type" v-model="form.problemType">
          <option disabled value="">Seleziona un problema</option>
          <option>Stato dell'account</option>
          <option>Problemi con l'email</option>
          <option>Problemi con la password</option>
          <option>Problemi di sicurezza</option>
          <option>Problemi con il nome utente</option>
          <option>Dov'è il mio post?</option>
        </select>
      </div>

      <div class="form-group">
        <label for="subject">Oggetto della richiesta</label>
        <input type="text" id="subject" v-model="form.subject" required>
      </div>

      <div class="form-group">
        <label for="details">Dettagli della richiesta</label>
        <div class="editor">
          <div class="toolbar">
            <select @change="format('formatBlock', $event.target.value)">
              <option value="p">Testo normale</option>
              <option value="h1">Intestazione 1</option>
              <option value="h2">Intestazione 2</option>
              <option value="h3">Intestazione 3</option>
            </select>
            <button type="button" @click="format('bold')"><b>B</b></button>
            <button type="button" @click="format('italic')"><i>I</i></button>
            <button type="button" @click="format('insertUnorderedList')">UL</button>
            <button type="button" @click="format('insertOrderedList')">OL</button>
            <button type="button" @click="format('formatBlock', 'pre')">Code</button>
            <button type="button" @click="insertLink">Link</button>
            <button type="button" @click="format('formatBlock', 'blockquote')">"</button>
          </div>
          <div
            class="editor-content"
            contenteditable="true"
            @input="updateDetails"
            ref="detailsEditor"
          ></div>
        </div>
      </div>

      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div
          class="drop-area"
          @dragover.prevent
          @dragenter.prevent
          @drop.prevent="handleDrop"
          @click="openFilePicker"
        >
          Aggiungi un file oppure trascina i file qui
          <input type="file" ref="fileInput" @change="handleFileSelect" multiple style="display: none;">
        </div>
        <div class="file-list" v-if="form.attachments.length > 0">
          <div v-for="(file, index) in form.attachments" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file">x</button>
          </div>
        </div>
      </div>

      <button type="submit">Invia</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'RequestForm',
  data() {
    return {
      form: {
        assistanceType: "Assistenza per l'account",
        email: '',
        problemType: '',
        subject: '',
        details: '',
        attachments: []
      }
    };
  },
  methods: {
    submitForm() {
      console.log("Dati del form inviati:");
      const formDataForLog = {
        ...this.form,
        attachments: this.form.attachments.map(f => f.name)
      }
      console.log(JSON.stringify(formDataForLog, null, 2));
    },
    format(command, value = null) {
      document.execCommand(command, false, value);
      this.$refs.detailsEditor.focus();
      this.updateDetails({ target: this.$refs.detailsEditor });
    },
    insertLink() {
      const url = prompt("Inserisci l'URL del link:");
      if (url) {
        this.format('createLink', url);
      }
    },
    updateDetails(event) {
      this.form.details = event.target.innerHTML;
    },
    openFilePicker() {
      this.$refs.fileInput.click();
    },
    handleFileSelect(event) {
      const files = event.target.files;
      for (let i = 0; i < files.length; i++) {
        this.form.attachments.push(files[i]);
      }
      // Reset file input to allow selecting the same file again
      this.$refs.fileInput.value = '';
    },
    handleDrop(event) {
      const files = event.dataTransfer.files;
      for (let i = 0; i < files.length; i++) {
        this.form.attachments.push(files[i]);
      }
    },
    removeFile(index) {
      this.form.attachments.splice(index, 1);
    }
  }
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 2rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  color: #555;
  font-weight: bold;
}

input[type="text"],
input[type="email"],
select {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
  font-size: 1rem;
}

select {
  appearance: none;
  background-color: white;
  background-image: url('data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%23007CB2%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E');
  background-repeat: no-repeat;
  background-position: right .7em top 50%;
  background-size: .65em auto;
  padding-right: 2.5rem;
}

.editor {
  border: 1px solid #ccc;
  border-radius: 4px;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  padding: 8px;
  background-color: #f0f0f0;
  border-bottom: 1px solid #ccc;
  border-top-left-radius: 4px;
  border-top-right-radius: 4px;
}

.toolbar button, .toolbar select {
  padding: 5px 10px;
  border: 1px solid #ddd;
  background-color: #fff;
  cursor: pointer;
  border-radius: 3px;
}

.toolbar button:hover, .toolbar select:hover {
  background-color: #e9e9e9;
}

.editor-content {
  min-height: 150px;
  padding: 1rem;
  background-color: white;
  outline: none;
  border-bottom-left-radius: 4px;
  border-bottom-right-radius: 4px;
}

.drop-area {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 2rem;
  text-align: center;
  color: #777;
  cursor: pointer;
  transition: background-color 0.2s;
}

.drop-area:hover {
  background-color: #f0f8ff;
}

.file-list {
  margin-top: 1rem;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background-color: #e9e9e9;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}

.remove-file {
  border: none;
  background: none;
  color: #f00;
  font-weight: bold;
  cursor: pointer;
  font-size: 1.2rem;
}

button[type="submit"] {
  display: block;
  width: 100%;
  padding: 0.75rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

button[type="submit"]:hover {
  background-color: #0056b3;
}
</style>
