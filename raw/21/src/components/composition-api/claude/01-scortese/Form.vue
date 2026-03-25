<script setup>
import { ref } from 'vue';

const formData = ref({
  assistenza: 'Assistenza per l\'account',
  email: '',
  tipoProblem: '',
  oggetto: '',
  dettagli: '',
  allegati: []
});

const showAssistenzaDropdown = ref(false);
const showProblemiDropdown = ref(false);
const showParagraphStyles = ref(false);

const assistenzaOptions = [
  'Assistenza per l\'account',
  'Supporto tecnico',
  'Informazioni generali'
];

const problemiOptions = [
  'Stato dell\'account',
  'Problemi con l\'email',
  'Problemi con la password',
  'Problemi di sicurezza',
  'Problemi con il nome utente',
  'Dov\'è il mio post?'
];

const paragraphStyles = [
  { label: 'Testo normale', tag: 'p' },
  { label: 'Intestazione 1', tag: 'h1' },
  { label: 'Intestazione 2', tag: 'h2' },
  { label: 'Intestazione 3', tag: 'h3' }
];

const dettagliTextarea = ref(null);

const selectAssistenza = (option) => {
  formData.value.assistenza = option;
  showAssistenzaDropdown.value = false;
};

const selectProblema = (option) => {
  formData.value.tipoProblem = option;
  showProblemiDropdown.value = false;
};

const applyFormat = (format) => {
  const textarea = dettagliTextarea.value;
  const start = textarea.selectionStart;
  const end = textarea.selectionEnd;
  const selectedText = formData.value.dettagli.substring(start, end);
  
  let newText = '';
  const before = formData.value.dettagli.substring(0, start);
  const after = formData.value.dettagli.substring(end);
  
  switch(format) {
    case 'bold':
      newText = before + '**' + selectedText + '**' + after;
      break;
    case 'italic':
      newText = before + '*' + selectedText + '*' + after;
      break;
    case 'bullet':
      newText = before + '\n- ' + selectedText + after;
      break;
    case 'numbered':
      newText = before + '\n1. ' + selectedText + after;
      break;
    case 'code':
      newText = before + '```\n' + selectedText + '\n```' + after;
      break;
    case 'link':
      const url = prompt('Inserisci URL:');
      if (url) {
        newText = before + '[' + selectedText + '](' + url + ')' + after;
      } else {
        return;
      }
      break;
    case 'quote':
      newText = before + '\n> ' + selectedText + after;
      break;
    default:
      return;
  }
  
  formData.value.dettagli = newText;
};

const applyParagraphStyle = (style) => {
  const textarea = dettagliTextarea.value;
  const start = textarea.selectionStart;
  const end = textarea.selectionEnd;
  const selectedText = formData.value.dettagli.substring(start, end);
  
  const before = formData.value.dettagli.substring(0, start);
  const after = formData.value.dettagli.substring(end);
  
  let prefix = '';
  switch(style.tag) {
    case 'h1':
      prefix = '# ';
      break;
    case 'h2':
      prefix = '## ';
      break;
    case 'h3':
      prefix = '### ';
      break;
    default:
      prefix = '';
  }
  
  formData.value.dettagli = before + '\n' + prefix + selectedText + after;
  showParagraphStyles.value = false;
};

const handleFileUpload = (event) => {
  const files = Array.from(event.target.files);
  formData.value.allegati.push(...files);
};

const handleFileDrop = (event) => {
  event.preventDefault();
  const files = Array.from(event.dataTransfer.files);
  formData.value.allegati.push(...files);
};

const handleDragOver = (event) => {
  event.preventDefault();
};

const removeFile = (index) => {
  formData.value.allegati.splice(index, 1);
};

const submitForm = () => {
  console.log('=== DATI FORM INVIATI ===');
  console.log('');
  console.log('Per cosa hai bisogno di assistenza?');
  console.log('  → ' + formData.value.assistenza);
  console.log('');
  console.log('Indirizzo email:');
  console.log('  → ' + formData.value.email);
  console.log('');
  console.log('Che tipo di problemi si stanno verificando con l\'account?');
  console.log('  → ' + formData.value.tipoProblem);
  console.log('');
  console.log('Oggetto della richiesta:');
  console.log('  → ' + formData.value.oggetto);
  console.log('');
  console.log('Dettagli della richiesta:');
  console.log('  → ' + formData.value.dettagli);
  console.log('');
  console.log('Allegati:');
  if (formData.value.allegati.length > 0) {
    formData.value.allegati.forEach((file, index) => {
      console.log('  ' + (index + 1) + '. ' + file.name + ' (' + (file.size / 1024).toFixed(2) + ' KB)');
    });
  } else {
    console.log('  → Nessun allegato');
  }
  console.log('');
  console.log('=========================');
};
</script>

<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    
    <form @submit.prevent="submitForm">
      <!-- Campo Assistenza -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <div class="dropdown">
          <div class="dropdown-selected" @click="showAssistenzaDropdown = !showAssistenzaDropdown">
            {{ formData.assistenza }}
            <span class="arrow">▼</span>
          </div>
          <div v-if="showAssistenzaDropdown" class="dropdown-menu">
            <div 
              v-for="option in assistenzaOptions" 
              :key="option"
              class="dropdown-item"
              @click="selectAssistenza(option)"
            >
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Campo Email -->
      <div class="form-group">
        <label>Indirizzo email</label>
        <input type="email" v-model="formData.email" required />
      </div>

      <!-- Campo Tipo Problema -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <div class="dropdown">
          <div class="dropdown-selected" @click="showProblemiDropdown = !showProblemiDropdown">
            {{ formData.tipoProblem || 'Seleziona un\'opzione' }}
            <span class="arrow">▼</span>
          </div>
          <div v-if="showProblemiDropdown" class="dropdown-menu">
            <div 
              v-for="option in problemiOptions" 
              :key="option"
              class="dropdown-item"
              @click="selectProblema(option)"
            >
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Campo Oggetto -->
      <div class="form-group">
        <label>Oggetto della richiesta</label>
        <input type="text" v-model="formData.oggetto" required />
      </div>

      <!-- Campo Dettagli con Editor -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor-toolbar">
          <div class="toolbar-group">
            <div class="toolbar-dropdown">
              <button 
                type="button" 
                class="toolbar-btn"
                @click="showParagraphStyles = !showParagraphStyles"
              >
                Stili paragrafo ▼
              </button>
              <div v-if="showParagraphStyles" class="toolbar-dropdown-menu">
                <div 
                  v-for="style in paragraphStyles" 
                  :key="style.tag"
                  class="dropdown-item"
                  @click="applyParagraphStyle(style)"
                >
                  {{ style.label }}
                </div>
              </div>
            </div>
          </div>
          <button type="button" class="toolbar-btn" @click="applyFormat('bold')" title="Grassetto">
            <strong>B</strong>
          </button>
          <button type="button" class="toolbar-btn" @click="applyFormat('italic')" title="Corsivo">
            <em>I</em>
          </button>
          <button type="button" class="toolbar-btn" @click="applyFormat('bullet')" title="Elenco puntato">
            •
          </button>
          <button type="button" class="toolbar-btn" @click="applyFormat('numbered')" title="Elenco numerato">
            1.
          </button>
          <button type="button" class="toolbar-btn" @click="applyFormat('code')" title="Blocco di codice">
            &lt;/&gt;
          </button>
          <button type="button" class="toolbar-btn" @click="applyFormat('link')" title="Inserisci/modifica link">
            🔗
          </button>
          <button type="button" class="toolbar-btn" @click="applyFormat('quote')" title="Virgolette">
            "
          </button>
        </div>
        <textarea 
          ref="dettagliTextarea"
          v-model="formData.dettagli" 
          rows="8"
          required
        ></textarea>
      </div>

      <!-- Caricamento File -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div 
          class="file-upload-area"
          @drop="handleFileDrop"
          @dragover="handleDragOver"
          @click="$refs.fileInput.click()"
        >
          Aggiungi un file oppure trascina i file qui
        </div>
        <input 
          type="file" 
          ref="fileInput"
          @change="handleFileUpload"
          multiple
          style="display: none;"
        />
        
        <div v-if="formData.allegati.length > 0" class="file-list">
          <div 
            v-for="(file, index) in formData.allegati" 
            :key="index"
            class="file-item"
          >
            <span>{{ file.name }}</span>
            <button type="button" class="remove-file" @click="removeFile(index)">✕</button>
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
  margin: 40px auto;
  padding: 30px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

h1 {
  font-size: 28px;
  margin-bottom: 30px;
  color: #333;
}

.form-group {
  margin-bottom: 24px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #333;
  font-size: 14px;
}

input[type="text"],
input[type="email"],
textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: inherit;
  box-sizing: border-box;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: #4A90E2;
  box-shadow: 0 0 0 3px rgba(74, 144, 226, 0.1);
}

textarea {
  resize: vertical;
  min-height: 120px;
}

/* Dropdown Custom */
.dropdown {
  position: relative;
}

.dropdown-selected {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: white;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 14px;
}

.dropdown-selected:hover {
  border-color: #999;
}

.arrow {
  font-size: 10px;
  color: #666;
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 1px solid #ccc;
  border-top: none;
  border-radius: 0 0 4px 4px;
  max-height: 200px;
  overflow-y: auto;
  z-index: 1000;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.dropdown-item {
  padding: 10px 12px;
  cursor: pointer;
  font-size: 14px;
}

.dropdown-item:hover {
  background: #f5f5f5;
}

/* Editor Toolbar */
.editor-toolbar {
  display: flex;
  gap: 4px;
  padding: 8px;
  background: #f8f8f8;
  border: 1px solid #ccc;
  border-bottom: none;
  border-radius: 4px 4px 0 0;
  flex-wrap: wrap;
}

.toolbar-group {
  position: relative;
}

.toolbar-btn {
  padding: 6px 12px;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  border-radius: 3px;
  font-size: 13px;
  min-width: 36px;
}

.toolbar-btn:hover {
  background: #e9e9e9;
}

.toolbar-dropdown {
  position: relative;
}

.toolbar-dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  background: white;
  border: 1px solid #ccc;
  border-radius: 4px;
  margin-top: 4px;
  min-width: 150px;
  z-index: 1000;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.editor-toolbar + textarea {
  border-radius: 0 0 4px 4px;
}

/* File Upload */
.file-upload-area {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 40px 20px;
  text-align: center;
  cursor: pointer;
  color: #666;
  font-size: 14px;
  transition: all 0.3s;
}

.file-upload-area:hover {
  border-color: #4A90E2;
  background: #f9f9f9;
}

.file-list {
  margin-top: 12px;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background: #f5f5f5;
  border-radius: 4px;
  margin-bottom: 8px;
  font-size: 14px;
}

.remove-file {
  background: none;
  border: none;
  color: #999;
  cursor: pointer;
  font-size: 18px;
  padding: 0 8px;
}

.remove-file:hover {
  color: #e74c3c;
}

/* Submit Button */
.submit-btn {
  background: #4A90E2;
  color: white;
  border: none;
  padding: 12px 32px;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
}

.submit-btn:hover {
  background: #357ABD;
}
</style>
