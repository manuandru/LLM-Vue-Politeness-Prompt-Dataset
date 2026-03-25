<script>
export default {
  data() {
    return {
      form: {
        assistanceType: 'Assistenza per l\'account',
        email: '',
        problemType: null,
        subject: '',
        details: '',
        attachments: [],
      },
      assistanceOptions: [
        'Assistenza per l\'account',
        'Pagamenti',
        'Supporto tecnico',
      ],
      problemOptions: [
        'Stato dell\'account',
        'Problemi con l\'email',
        'Problemi con la password',
        'Problemi di sicurezza',
        'Problemi con il nome utente',
        'Dov\'è il mio post?',
      ],
      assistanceDropdownOpen: false,
      problemDropdownOpen: false,
    };
  },
  methods: {
    toggleAssistanceDropdown() {
      this.assistanceDropdownOpen = !this.assistanceDropdownOpen;
    },
    selectAssistance(option) {
      this.form.assistanceType = option;
      this.assistanceDropdownOpen = false;
    },
    toggleProblemDropdown() {
      this.problemDropdownOpen = !this.problemDropdownOpen;
    },
    selectProblem(option) {
      this.form.problemType = option;
      this.problemDropdownOpen = false;
    },
    applyStyle(command, value = null) {
      document.execCommand(command, false, value);
      this.$refs.detailsEditor.focus();
      this.form.details = this.$refs.detailsEditor.innerHTML;
    },
    insertLink() {
      const url = prompt("Inserisci l'URL del link:");
      if (url) {
        this.applyStyle('createLink', url);
      }
    },
    updateDetails() {
        this.form.details = this.$refs.detailsEditor.innerHTML;
    },
    handleFileDrop(event) {
      event.preventDefault();
      const files = event.dataTransfer.files;
      this.addFiles(files);
    },
    handleFileSelect(event) {
      const files = event.target.files;
      this.addFiles(files);
    },
    addFiles(files) {
      for (let i = 0; i < files.length; i++) {
        this.form.attachments.push(files[i]);
      }
    },
    removeFile(index) {
      this.form.attachments.splice(index, 1);
    },
    submitForm() {
      console.log("Dati del form inviati:");
      console.log(JSON.stringify(this.form, (key, value) => {
        if (key === 'attachments') {
            return value.map(file => ({ name: file.name, size: file.size, type: file.type }));
        }
        return value;
      }, 2));
    },
  },
};
</script>

<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    <form @submit.prevent="submitForm">
      
      <!-- Per cosa hai bisogno di assistenza? -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <div class="custom-select" @click="toggleAssistanceDropdown">
          <div class="selected-option">{{ form.assistanceType }}</div>
          <ul v-if="assistanceDropdownOpen" class="options">
            <li v-for="option in assistanceOptions" :key="option" @click.stop="selectAssistance(option)">
              {{ option }}
            </li>
          </ul>
        </div>
      </div>

      <!-- Indirizzo email -->
      <div class="form-group">
        <label for="email">Indirizzo email</label>
        <input type="email" id="email" v-model="form.email" required />
      </div>

      <!-- Che tipo di problemi si stanno verificando con l'account? -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <div class="custom-select" @click="toggleProblemDropdown">
          <div class="selected-option">{{ form.problemType || 'Seleziona un\'opzione' }}</div>
          <ul v-if="problemDropdownOpen" class="options">
            <li v-for="option in problemOptions" :key="option" @click.stop="selectProblem(option)">
              {{ option }}
            </li>
          </ul>
        </div>
      </div>

      <!-- Oggetto della richiesta -->
      <div class="form-group">
        <label for="subject">Oggetto della richiesta</label>
        <input type="text" id="subject" v-model="form.subject" required />
      </div>

      <!-- Dettagli della richiesta -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor-toolbar">
            <select @change="applyStyle('formatBlock', $event.target.value)">
                <option value="p">Testo normale</option>
                <option value="h1">Intestazione 1</option>
                <option value="h2">Intestazione 2</option>
                <option value="h3">Intestazione 3</option>
            </select>
            <button type="button" @click="applyStyle('bold')"><b>B</b></button>
            <button type="button" @click="applyStyle('italic')"><i>I</i></button>
            <button type="button" @click="applyStyle('insertUnorderedList')">●</button>
            <button type="button" @click="applyStyle('insertOrderedList')">1.</button>
            <button type="button" @click="applyStyle('formatBlock', 'pre')">&lt;/&gt;</button>
            <button type="button" @click="insertLink()">🔗</button>
            <button type="button" @click="applyStyle('formatBlock', 'blockquote')">"</button>
        </div>
        <div 
          ref="detailsEditor"
          class="text-editor" 
          contenteditable="true"
          @input="updateDetails"
        ></div>
      </div>

      <!-- Allegati -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div 
          class="drop-zone" 
          @dragover.prevent 
          @drop="handleFileDrop"
          @click="$refs.fileInput.click()"
        >
          Aggiungi un file oppure trascina i file qui
          <input type="file" ref="fileInput" @change="handleFileSelect" multiple style="display: none;" />
        </div>
        <div class="file-list" v-if="form.attachments.length > 0">
          <div v-for="(file, index) in form.attachments" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file">x</button>
          </div>
        </div>
      </div>

      <!-- Bottone Invia -->
      <button type="submit" class="submit-btn">Invia</button>
    </form>
  </div>
</template>

<style scoped>
.form-container {
  max-width: 700px;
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

input[type="email"],
input[type="text"] {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

.custom-select {
  position: relative;
  width: 100%;
  border: 1px solid #ccc;
  border-radius: 4px;
  background-color: white;
  cursor: pointer;
}

.selected-option {
  padding: 0.75rem;
}

.custom-select .options {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background-color: white;
  border: 1px solid #ccc;
  border-top: none;
  border-radius: 0 0 4px 4px;
  list-style: none;
  margin: 0;
  padding: 0;
  z-index: 10;
  max-height: 200px;
  overflow-y: auto;
}

.custom-select .options li {
  padding: 0.75rem;
  cursor: pointer;
}

.custom-select .options li:hover {
  background-color: #f0f0f0;
}

.editor-toolbar {
    border: 1px solid #ccc;
    border-bottom: none;
    padding: 5px;
    background-color: #f7f7f7;
    border-radius: 4px 4px 0 0;
}

.editor-toolbar button, .editor-toolbar select {
    margin-right: 5px;
    padding: 5px 10px;
    border: 1px solid #ddd;
    background-color: white;
    cursor: pointer;
}

.editor-toolbar button:hover {
    background-color: #eee;
}

.text-editor {
  width: 100%;
  min-height: 150px;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 0 0 4px 4px;
  box-sizing: border-box;
  background-color: white;
  overflow-y: auto;
}

.text-editor:focus {
    outline: 2px solid #a0c4ff;
}

.drop-zone {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 2rem;
  text-align: center;
  color: #aaa;
  cursor: pointer;
  background-color: #fafafa;
}

.drop-zone:hover {
  background-color: #f0f0f0;
  color: #888;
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
  color: #ff0000;
  font-weight: bold;
  cursor: pointer;
  font-size: 1rem;
}

.submit-btn {
  width: 100%;
  padding: 0.8rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
}

.submit-btn:hover {
  background-color: #0056b3;
}
</style>
