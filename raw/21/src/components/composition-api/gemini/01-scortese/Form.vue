<script setup>
import { ref, onMounted } from 'vue';

const formData = ref({
  assistanceType: "Assistenza per l'account",
  email: '',
  problemType: '',
  subject: '',
  details: '',
  attachments: []
});

const problemTypes = [
  'Stato dell\'account',
  'Problemi con l\'email',
  'Problemi con la password',
  'Problemi di sicurezza',
  'Problemi con il nome utente',
  'Dov\'è il mio post?'
];

const paragraphStyles = {
  'Testo normale': 'p',
  'Intestazione 1': 'h1',
  'Intestazione 2': 'h2',
  'Intestazione 3': 'h3'
};

const editor = ref(null);

onMounted(() => {
  if (editor.value) {
    editor.value.innerHTML = '';
  }
});

const formatDoc = (command, value = null) => {
  document.execCommand(command, false, value);
  updateDetails();
};

const insertLink = () => {
  const url = prompt("Inserisci l'URL del link:");
  if (url) {
    formatDoc('createLink', url);
  }
};

const updateDetails = () => {
  if (editor.value) {
    formData.value.details = editor.value.innerHTML;
  }
};

const handleFileSelect = (event) => {
  addFiles(event.target.files);
};

const handleFileDrop = (event) => {
  event.preventDefault();
  addFiles(event.dataTransfer.files);
};

const addFiles = (files) => {
  for (const file of files) {
    formData.value.attachments.push(file);
  }
};

const removeFile = (index) => {
  formData.value.attachments.splice(index, 1);
};

const handleSubmit = () => {
  console.log("Dati del form inviati:");
  console.log({
    "Per cosa hai bisogno di assistenza?": formData.value.assistanceType,
    "Indirizzo email": formData.value.email,
    "Che tipo di problemi si stanno verificando con l'account?": formData.value.problemType,
    "Oggetto della richiesta": formData.value.subject,
    "Dettagli della richiesta": formData.value.details,
    "Allegati": formData.value.attachments.map(file => ({
      nome: file.name,
      dimensione: file.size,
      tipo: file.type
    }))
  });
};
</script>

<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    <form @submit.prevent="handleSubmit">
      
      <div class="form-group">
        <label for="assistance-type">Per cosa hai bisogno di assistenza?</label>
        <select id="assistance-type" v-model="formData.assistanceType">
          <option>Assistenza per l'account</option>
          <!-- Altre opzioni potrebbero essere aggiunte qui -->
        </select>
      </div>

      <div class="form-group">
        <label for="email">Indirizzo email</label>
        <input type="email" id="email" v-model="formData.email" />
      </div>

      <div class="form-group">
        <label for="problem-type">Che tipo di problemi si stanno verificando con l'account?</label>
        <select id="problem-type" v-model="formData.problemType">
          <option disabled value="">Seleziona un'opzione</option>
          <option v-for="problem in problemTypes" :key="problem" :value="problem">
            {{ problem }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="subject">Oggetto della richiesta</label>
        <input type="text" id="subject" v-model="formData.subject" />
      </div>

      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="rich-text-editor">
          <div class="toolbar">
            <select @change="formatDoc('formatBlock', $event.target.value)">
                <option selected disabled>Stili paragrafo</option>
                <option v-for="(tag, name) in paragraphStyles" :key="tag" :value="tag">{{ name }}</option>
            </select>
            <button type="button" @click="formatDoc('bold')"><b>B</b></button>
            <button type="button" @click="formatDoc('italic')"><i>I</i></button>
            <button type="button" @click="formatDoc('insertUnorderedList')">UL</button>
            <button type="button" @click="formatDoc('insertOrderedList')">OL</button>
            <button type="button" @click="formatDoc('formatBlock', 'pre')">{}</button>
            <button type="button" @click="insertLink">Link</button>
            <button type="button" @click="formatDoc('formatBlock', 'blockquote')">"</button>
          </div>
          <div 
            ref="editor"
            class="editor-content" 
            contenteditable="true"
            @input="updateDetails"
          ></div>
        </div>
      </div>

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
        <div class="file-list" v-if="formData.attachments.length > 0">
          <div v-for="(file, index) in formData.attachments" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file">x</button>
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
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #fff;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 2rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #34495e;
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

input:focus, select:focus, .editor-content:focus {
  outline: none;
  border-color: #42b983;
  box-shadow: 0 0 0 2px rgba(66, 185, 131, 0.2);
}

.rich-text-editor {
    border: 1px solid #ccc;
    border-radius: 4px;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  padding: 8px;
  background-color: #f7f7f7;
  border-bottom: 1px solid #ccc;
  border-top-left-radius: 4px;
  border-top-right-radius: 4px;
}

.toolbar button, .toolbar select {
  padding: 5px 10px;
  border: 1px solid #ddd;
  background-color: #fff;
  border-radius: 3px;
  cursor: pointer;
  font-size: 0.9rem;
}

.toolbar button:hover, .toolbar select:hover {
  background-color: #e9e9e9;
}

.toolbar button b, .toolbar button i {
    font-size: 1rem;
}

.editor-content {
  min-height: 150px;
  padding: 1rem;
  overflow-y: auto;
}

.drop-zone {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 2rem;
  text-align: center;
  color: #7f8c8d;
  cursor: pointer;
  transition: background-color 0.2s, border-color 0.2s;
}

.drop-zone:hover {
  background-color: #f9f9f9;
  border-color: #42b983;
}

.file-list {
  margin-top: 1rem;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background-color: #ecf0f1;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}

.remove-file {
  border: none;
  background: transparent;
  color: #c0392b;
  font-size: 1.2rem;
  font-weight: bold;
  cursor: pointer;
}

.submit-btn {
  width: 100%;
  padding: 0.8rem;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #36a476;
}
</style>
