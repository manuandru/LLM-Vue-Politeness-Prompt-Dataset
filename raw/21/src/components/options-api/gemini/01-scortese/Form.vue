<script>
export default {
  name: 'SupportForm',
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
        'Supporto tecnico',
        'Fatturazione',
        'Altro',
      ],
      problemOptions: [
        'Stato dell\'account',
        'Problemi con l\'email',
        'Problemi con la password',
        'Problemi di sicurezza',
        'Problemi con il nome utente',
        'Dov\'è il mio post?',
      ],
      isDragging: false,
    };
  },
  methods: {
    submitForm() {
      console.log('Dati del form inviati:');
      console.log(JSON.stringify(this.form, null, 2));
    },
    formatDoc(cmd, value = null) {
      document.execCommand(cmd, false, value);
      this.$refs.detailsEditor.focus();
    },
    insertLink() {
      const url = prompt('Inserisci l\'URL del link:');
      if (url) {
        this.formatDoc('createLink', url);
      }
    },
    updateDetails() {
      this.form.details = this.$refs.detailsEditor.innerHTML;
    },
    handleFileDrop(event) {
      this.isDragging = false;
      const files = event.dataTransfer.files;
      this.addFiles(files);
    },
    handleFileInput(event) {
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
    openFilePicker() {
        this.$refs.fileInput.click();
    }
  },
};
</script>

<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    <form @submit.prevent="submitForm">
      
      <div class="form-group">
        <label for="assistance-type">Per cosa hai bisogno di assistenza?</label>
        <select id="assistance-type" v-model="form.assistanceType">
          <option v-for="option in assistanceOptions" :key="option" :value="option">
            {{ option }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="email">Indirizzo email</label>
        <input type="email" id="email" v-model="form.email" required />
      </div>

      <div class="form-group">
        <label for="problem-type">Che tipo di problemi si stanno verificando con l'account?</label>
        <select id="problem-type" v-model="form.problemType">
           <option :value="null" disabled>Seleziona un problema</option>
          <option v-for="option in problemOptions" :key="option" :value="option">
            {{ option }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="subject">Oggetto della richiesta</label>
        <input type="text" id="subject" v-model="form.subject" required />
      </div>

      <div class="form-group">
        <label for="details">Dettagli della richiesta</label>
        <div class="editor-toolbar">
            <select @change="formatDoc('formatBlock', $event.target.value)">
                <option value="p" selected>Testo normale</option>
                <option value="h1">Intestazione 1</option>
                <option value="h2">Intestazione 2</option>
                <option value="h3">Intestazione 3</option>
            </select>
            <button type="button" @click="formatDoc('bold')"><b>B</b></button>
            <button type="button" @click="formatDoc('italic')"><i>I</i></button>
            <button type="button" @click="formatDoc('insertUnorderedList')">●</button>
            <button type="button" @click="formatDoc('insertOrderedList')">1.</button>
            <button type="button" @click="formatDoc('formatBlock', 'pre')">&lt;/&gt;</button>
            <button type="button" @click="insertLink()">🔗</button>
            <button type="button" @click="formatDoc('formatBlock', 'blockquote')">"</button>
        </div>
        <div 
          ref="detailsEditor"
          class="details-editor" 
          contenteditable="true"
          @input="updateDetails"
        ></div>
      </div>

      <div class="form-group">
        <label for="attachments">Allegati (facoltativo)</label>
        <div 
          class="drop-area"
          :class="{ 'is-dragging': isDragging }"
          @click="openFilePicker"
          @dragover.prevent="isDragging = true"
          @dragleave.prevent="isDragging = false"
          @drop.prevent="handleFileDrop"
        >
          Aggiungi un file oppure trascina i file qui
        </div>
        <input type="file" ref="fileInput" @change="handleFileInput" multiple style="display: none;" />
        <div class="file-list" v-if="form.attachments.length > 0">
          <div v-for="(file, index) in form.attachments" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file-btn">×</button>
          </div>
        </div>
      </div>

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
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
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
  font-weight: 600;
}

input[type="text"],
input[type="email"],
select {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
  background-color: #fff;
  transition: border-color 0.2s;
}

input[type="text"]:focus,
input[type="email"]:focus,
select:focus,
.details-editor:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.25);
}

.editor-toolbar {
    border: 1px solid #ccc;
    border-bottom: none;
    border-radius: 4px 4px 0 0;
    background-color: #f1f1f1;
    padding: 5px;
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
}

.editor-toolbar button, .editor-toolbar select {
    background: #fff;
    border: 1px solid #ddd;
    border-radius: 3px;
    cursor: pointer;
    padding: 5px 10px;
    font-size: 14px;
}

.editor-toolbar button:hover, .editor-toolbar select:hover {
    background: #eee;
}

.details-editor {
  width: 100%;
  min-height: 150px;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 0 0 4px 4px;
  box-sizing: border-box;
  background-color: #fff;
  line-height: 1.5;
}

.drop-area {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 2rem;
  text-align: center;
  color: #888;
  cursor: pointer;
  transition: background-color 0.2s, border-color 0.2s;
}

.drop-area:hover,
.drop-area.is-dragging {
  background-color: #e9f5ff;
  border-color: #007bff;
}

.file-list {
  margin-top: 1rem;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background-color: #e9ecef;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}

.remove-file-btn {
  background: none;
  border: none;
  font-size: 1.2rem;
  color: #888;
  cursor: pointer;
  padding: 0 5px;
}
.remove-file-btn:hover {
    color: #333;
}

.submit-btn {
  width: 100%;
  padding: 0.85rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #0056b3;
}
</style>
