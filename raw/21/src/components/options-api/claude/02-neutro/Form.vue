<script>
export default {
  name: 'RequestForm',
  data() {
    return {
      form: {
        assistenza: 'Assistenza per l\'account',
        email: '',
        tipoProblema: '',
        oggetto: '',
        dettagli: ''
      },
      tipiProblema: [
        'Stato dell\'account',
        'Problemi con l\'email',
        'Problemi con la password',
        'Problemi di sicurezza',
        'Problemi con il nome utente',
        'Dov\'è il mio post?'
      ],
      files: [],
      dropdownAssistenzaOpen: false,
      dropdownProblemaOpen: false,
      dropdownStileOpen: false,
      currentStyle: 'normal',
      stili: [
        { value: 'normal', label: 'Testo normale' },
        { value: 'h1', label: 'Intestazione 1' },
        { value: 'h2', label: 'Intestazione 2' },
        { value: 'h3', label: 'Intestazione 3' }
      ]
    }
  },
  methods: {
    toggleDropdown(dropdown) {
      if (dropdown === 'assistenza') {
        this.dropdownAssistenzaOpen = !this.dropdownAssistenzaOpen;
        this.dropdownProblemaOpen = false;
        this.dropdownStileOpen = false;
      } else if (dropdown === 'problema') {
        this.dropdownProblemaOpen = !this.dropdownProblemaOpen;
        this.dropdownAssistenzaOpen = false;
        this.dropdownStileOpen = false;
      } else if (dropdown === 'stile') {
        this.dropdownStileOpen = !this.dropdownStileOpen;
        this.dropdownAssistenzaOpen = false;
        this.dropdownProblemaOpen = false;
      }
    },
    selectProblema(tipo) {
      this.form.tipoProblema = tipo;
      this.dropdownProblemaOpen = false;
    },
    applyStyle(style) {
      this.currentStyle = style;
      this.dropdownStileOpen = false;
      const textarea = this.$refs.dettagli;
      const start = textarea.selectionStart;
      const end = textarea.selectionEnd;
      const selectedText = this.form.dettagli.substring(start, end);
      
      let wrappedText = selectedText;
      if (style === 'h1') wrappedText = `# ${selectedText}`;
      else if (style === 'h2') wrappedText = `## ${selectedText}`;
      else if (style === 'h3') wrappedText = `### ${selectedText}`;
      
      this.form.dettagli = this.form.dettagli.substring(0, start) + wrappedText + this.form.dettagli.substring(end);
    },
    applyBold() {
      this.wrapSelection('**', '**');
    },
    applyItalic() {
      this.wrapSelection('_', '_');
    },
    applyBulletList() {
      this.wrapSelection('- ', '');
    },
    applyNumberedList() {
      this.wrapSelection('1. ', '');
    },
    applyCodeBlock() {
      this.wrapSelection('```\n', '\n```');
    },
    applyLink() {
      const url = prompt('Inserisci URL:');
      if (url) {
        this.wrapSelection('[', `](${url})`);
      }
    },
    applyQuote() {
      this.wrapSelection('> ', '');
    },
    wrapSelection(before, after) {
      const textarea = this.$refs.dettagli;
      const start = textarea.selectionStart;
      const end = textarea.selectionEnd;
      const selectedText = this.form.dettagli.substring(start, end);
      
      this.form.dettagli = this.form.dettagli.substring(0, start) + before + selectedText + after + this.form.dettagli.substring(end);
      
      this.$nextTick(() => {
        textarea.focus();
        textarea.setSelectionRange(start + before.length, end + before.length);
      });
    },
    handleFileSelect(event) {
      const newFiles = Array.from(event.target.files);
      this.files.push(...newFiles);
    },
    handleDrop(event) {
      event.preventDefault();
      const droppedFiles = Array.from(event.dataTransfer.files);
      this.files.push(...droppedFiles);
    },
    handleDragOver(event) {
      event.preventDefault();
    },
    removeFile(index) {
      this.files.splice(index, 1);
    },
    triggerFileInput() {
      this.$refs.fileInput.click();
    },
    submitForm() {
      console.log('===== DATI DEL FORM =====');
      console.log('Per cosa hai bisogno di assistenza:', this.form.assistenza);
      console.log('Indirizzo email:', this.form.email);
      console.log('Che tipo di problemi si stanno verificando con l\'account?:', this.form.tipoProblema);
      console.log('Oggetto della richiesta:', this.form.oggetto);
      console.log('Dettagli della richiesta:', this.form.dettagli);
      console.log('Allegati:', this.files.map(f => f.name).join(', ') || 'Nessun allegato');
      console.log('========================');
    },
    closeDropdowns(event) {
      if (!event.target.closest('.dropdown-container')) {
        this.dropdownAssistenzaOpen = false;
        this.dropdownProblemaOpen = false;
        this.dropdownStileOpen = false;
      }
    }
  },
  mounted() {
    document.addEventListener('click', this.closeDropdowns);
  },
  beforeUnmount() {
    document.removeEventListener('click', this.closeDropdowns);
  }
}
</script>

<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    
    <form @submit.prevent="submitForm">
      <!-- Campo Assistenza -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <div class="dropdown-container">
          <div class="dropdown-selected" @click="toggleDropdown('assistenza')">
            {{ form.assistenza }}
            <span class="arrow">▼</span>
          </div>
        </div>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label>Indirizzo email</label>
        <input type="email" v-model="form.email" required class="text-input" />
      </div>

      <!-- Tipo Problema -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <div class="dropdown-container">
          <div class="dropdown-selected" @click="toggleDropdown('problema')">
            {{ form.tipoProblema || 'Seleziona un\'opzione' }}
            <span class="arrow">▼</span>
          </div>
          <ul v-if="dropdownProblemaOpen" class="dropdown-list">
            <li v-for="tipo in tipiProblema" :key="tipo" @click="selectProblema(tipo)">
              {{ tipo }}
            </li>
          </ul>
        </div>
      </div>

      <!-- Oggetto -->
      <div class="form-group">
        <label>Oggetto della richiesta</label>
        <input type="text" v-model="form.oggetto" required class="text-input" />
      </div>

      <!-- Dettagli con toolbar -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor-toolbar">
          <!-- Stili paragrafo -->
          <div class="toolbar-dropdown dropdown-container">
            <button type="button" class="toolbar-btn" @click="toggleDropdown('stile')">
              {{ stili.find(s => s.value === currentStyle)?.label || 'Testo normale' }} ▼
            </button>
            <ul v-if="dropdownStileOpen" class="dropdown-list">
              <li v-for="stile in stili" :key="stile.value" @click="applyStyle(stile.value)">
                {{ stile.label }}
              </li>
            </ul>
          </div>
          
          <button type="button" class="toolbar-btn" @click="applyBold" title="Grassetto">
            <strong>B</strong>
          </button>
          <button type="button" class="toolbar-btn" @click="applyItalic" title="Corsivo">
            <em>I</em>
          </button>
          <button type="button" class="toolbar-btn" @click="applyBulletList" title="Elenco puntato">
            ●
          </button>
          <button type="button" class="toolbar-btn" @click="applyNumberedList" title="Elenco numerato">
            1.
          </button>
          <button type="button" class="toolbar-btn" @click="applyCodeBlock" title="Blocco di codice">
            &lt;/&gt;
          </button>
          <button type="button" class="toolbar-btn" @click="applyLink" title="Inserisci/modifica link">
            🔗
          </button>
          <button type="button" class="toolbar-btn" @click="applyQuote" title="Virgolette">
            "
          </button>
        </div>
        <textarea 
          ref="dettagli"
          v-model="form.dettagli" 
          required 
          class="textarea-input"
          rows="8"
        ></textarea>
      </div>

      <!-- Allegati -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div 
          class="file-upload-area"
          @click="triggerFileInput"
          @drop="handleDrop"
          @dragover="handleDragOver"
        >
          Aggiungi un file oppure trascina i file qui
        </div>
        <input 
          type="file" 
          ref="fileInput" 
          @change="handleFileSelect" 
          multiple 
          style="display: none;"
        />
        
        <div v-if="files.length > 0" class="files-list">
          <div v-for="(file, index) in files" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file">×</button>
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
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  font-size: 28px;
  margin-bottom: 30px;
  color: #333;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #333;
}

.text-input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.text-input:focus {
  outline: none;
  border-color: #0066cc;
}

.dropdown-container {
  position: relative;
}

.dropdown-selected {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: white;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-sizing: border-box;
}

.dropdown-selected:hover {
  border-color: #999;
}

.arrow {
  font-size: 12px;
  color: #666;
}

.dropdown-list {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 1px solid #ccc;
  border-top: none;
  border-radius: 0 0 4px 4px;
  list-style: none;
  margin: 0;
  padding: 0;
  max-height: 200px;
  overflow-y: auto;
  z-index: 1000;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.dropdown-list li {
  padding: 10px;
  cursor: pointer;
}

.dropdown-list li:hover {
  background-color: #f0f0f0;
}

.editor-toolbar {
  display: flex;
  gap: 5px;
  padding: 8px;
  background-color: #f5f5f5;
  border: 1px solid #ccc;
  border-bottom: none;
  border-radius: 4px 4px 0 0;
  flex-wrap: wrap;
}

.toolbar-dropdown {
  position: relative;
}

.toolbar-btn {
  padding: 6px 12px;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  border-radius: 3px;
  font-size: 14px;
}

.toolbar-btn:hover {
  background-color: #e9e9e9;
}

.textarea-input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 0 0 4px 4px;
  font-size: 14px;
  font-family: monospace;
  resize: vertical;
  box-sizing: border-box;
}

.textarea-input:focus {
  outline: none;
  border-color: #0066cc;
}

.file-upload-area {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 40px;
  text-align: center;
  cursor: pointer;
  color: #666;
  transition: all 0.3s;
}

.file-upload-area:hover {
  border-color: #0066cc;
  background-color: #f9f9f9;
}

.files-list {
  margin-top: 10px;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background-color: #f5f5f5;
  border-radius: 4px;
  margin-bottom: 5px;
}

.remove-file {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #666;
  padding: 0;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.remove-file:hover {
  color: #ff0000;
}

.submit-btn {
  background-color: #0066cc;
  color: white;
  padding: 12px 30px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  font-weight: 600;
}

.submit-btn:hover {
  background-color: #0052a3;
}
</style>
