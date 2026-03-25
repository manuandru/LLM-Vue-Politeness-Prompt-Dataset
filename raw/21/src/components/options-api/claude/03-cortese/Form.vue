<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    
    <form @submit.prevent="handleSubmit">
      <!-- Campo assistenza -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <div class="select-wrapper">
          <div class="select-display" @click="toggleDropdown('assistenza')">
            {{ formData.assistenza || 'Seleziona un\'opzione' }}
            <span class="arrow">▼</span>
          </div>
          <ul v-if="dropdowns.assistenza" class="dropdown-menu">
            <li @click="selectOption('assistenza', 'Assistenza per l\'account')">
              Assistenza per l'account
            </li>
          </ul>
        </div>
      </div>

      <!-- Campo email -->
      <div class="form-group">
        <label>Indirizzo email</label>
        <input type="email" v-model="formData.email" required />
      </div>

      <!-- Campo tipo problema -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <div class="select-wrapper">
          <div class="select-display" @click="toggleDropdown('problema')">
            {{ formData.problema || 'Seleziona un\'opzione' }}
            <span class="arrow">▼</span>
          </div>
          <ul v-if="dropdowns.problema" class="dropdown-menu">
            <li v-for="option in problemiOptions" :key="option" @click="selectOption('problema', option)">
              {{ option }}
            </li>
          </ul>
        </div>
      </div>

      <!-- Campo oggetto -->
      <div class="form-group">
        <label>Oggetto della richiesta</label>
        <input type="text" v-model="formData.oggetto" required />
      </div>

      <!-- Campo dettagli con editor -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor">
          <div class="editor-toolbar">
            <select v-model="currentStyle" @change="applyStyle">
              <option value="p">Testo normale</option>
              <option value="h1">Intestazione 1</option>
              <option value="h2">Intestazione 2</option>
              <option value="h3">Intestazione 3</option>
            </select>
            <button type="button" @click="formatText('bold')" title="Grassetto">
              <strong>B</strong>
            </button>
            <button type="button" @click="formatText('italic')" title="Corsivo">
              <em>I</em>
            </button>
            <button type="button" @click="formatText('insertUnorderedList')" title="Elenco puntato">
              ☰
            </button>
            <button type="button" @click="formatText('insertOrderedList')" title="Elenco numerato">
              ≡
            </button>
            <button type="button" @click="insertCodeBlock" title="Blocco di codice">
              &lt;/&gt;
            </button>
            <button type="button" @click="insertLink" title="Inserisci/modifica link">
              🔗
            </button>
            <button type="button" @click="formatText('formatBlock', 'blockquote')" title="Virgolette">
              "
            </button>
          </div>
          <div 
            class="editor-content" 
            contenteditable="true" 
            ref="editorContent"
            @input="updateDettagli"
          ></div>
        </div>
      </div>

      <!-- Campo allegati -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div class="file-upload" @click="triggerFileInput" @dragover.prevent @drop.prevent="handleDrop">
          <input 
            type="file" 
            ref="fileInput" 
            @change="handleFileSelect" 
            multiple 
            style="display: none"
          />
          <p>Aggiungi un file oppure trascina i file qui</p>
        </div>
        <div v-if="files.length > 0" class="file-list">
          <div v-for="(file, index) in files" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file">✕</button>
          </div>
        </div>
      </div>

      <!-- Bottone invio -->
      <button type="submit" class="submit-btn">Invia</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'FormRichiesta',
  data() {
    return {
      formData: {
        assistenza: 'Assistenza per l\'account',
        email: '',
        problema: '',
        oggetto: '',
        dettagli: ''
      },
      dropdowns: {
        assistenza: false,
        problema: false
      },
      problemiOptions: [
        'Stato dell\'account',
        'Problemi con l\'email',
        'Problemi con la password',
        'Problemi di sicurezza',
        'Problemi con il nome utente',
        'Dov\'è il mio post?'
      ],
      currentStyle: 'p',
      files: []
    }
  },
  methods: {
    toggleDropdown(name) {
      this.dropdowns[name] = !this.dropdowns[name];
      // Chiudi gli altri dropdown
      Object.keys(this.dropdowns).forEach(key => {
        if (key !== name) {
          this.dropdowns[key] = false;
        }
      });
    },
    selectOption(field, value) {
      this.formData[field] = value;
      this.dropdowns[field] = false;
    },
    formatText(command, value = null) {
      document.execCommand(command, false, value);
      this.$refs.editorContent.focus();
    },
    applyStyle() {
      this.formatText('formatBlock', this.currentStyle);
    },
    insertCodeBlock() {
      const selection = window.getSelection();
      const text = selection.toString() || 'codice';
      document.execCommand('insertHTML', false, `<pre><code>${text}</code></pre>`);
    },
    insertLink() {
      const url = prompt('Inserisci URL:');
      if (url) {
        const selection = window.getSelection();
        const text = selection.toString() || url;
        document.execCommand('insertHTML', false, `<a href="${url}">${text}</a>`);
      }
    },
    updateDettagli() {
      this.formData.dettagli = this.$refs.editorContent.innerHTML;
    },
    triggerFileInput() {
      this.$refs.fileInput.click();
    },
    handleFileSelect(event) {
      const newFiles = Array.from(event.target.files);
      this.files.push(...newFiles);
    },
    handleDrop(event) {
      const newFiles = Array.from(event.dataTransfer.files);
      this.files.push(...newFiles);
    },
    removeFile(index) {
      this.files.splice(index, 1);
    },
    handleSubmit() {
      console.log('=== DATI DEL FORM ===');
      console.log('Per cosa hai bisogno di assistenza:', this.formData.assistenza);
      console.log('Indirizzo email:', this.formData.email);
      console.log('Tipo di problema:', this.formData.problema);
      console.log('Oggetto della richiesta:', this.formData.oggetto);
      console.log('Dettagli della richiesta:', this.formData.dettagli);
      console.log('Allegati:', this.files.map(f => f.name));
      console.log('====================');
      
      alert('Richiesta inviata! Controlla la console per i dettagli.');
    }
  }
}
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #333;
  margin-bottom: 30px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
  color: #555;
}

input[type="text"],
input[type="email"] {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.select-wrapper {
  position: relative;
}

.select-display {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.select-display:hover {
  border-color: #999;
}

.arrow {
  font-size: 12px;
  color: #666;
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 1px solid #ddd;
  border-top: none;
  border-radius: 0 0 4px 4px;
  list-style: none;
  margin: 0;
  padding: 0;
  max-height: 200px;
  overflow-y: auto;
  z-index: 10;
}

.dropdown-menu li {
  padding: 10px;
  cursor: pointer;
}

.dropdown-menu li:hover {
  background: #f5f5f5;
}

.editor {
  border: 1px solid #ddd;
  border-radius: 4px;
  overflow: hidden;
}

.editor-toolbar {
  background: #f5f5f5;
  padding: 8px;
  border-bottom: 1px solid #ddd;
  display: flex;
  gap: 5px;
  flex-wrap: wrap;
}

.editor-toolbar select {
  padding: 5px 8px;
  border: 1px solid #ccc;
  border-radius: 3px;
  background: white;
  cursor: pointer;
}

.editor-toolbar button {
  padding: 5px 10px;
  border: 1px solid #ccc;
  border-radius: 3px;
  background: white;
  cursor: pointer;
  font-size: 14px;
}

.editor-toolbar button:hover {
  background: #e9e9e9;
}

.editor-content {
  min-height: 200px;
  padding: 10px;
  outline: none;
  background: white;
}

.editor-content:empty:before {
  content: 'Scrivi qui i dettagli...';
  color: #999;
}

.file-upload {
  border: 2px dashed #ddd;
  border-radius: 4px;
  padding: 40px;
  text-align: center;
  cursor: pointer;
  background: #fafafa;
  transition: all 0.3s;
}

.file-upload:hover {
  border-color: #999;
  background: #f5f5f5;
}

.file-upload p {
  margin: 0;
  color: #666;
}

.file-list {
  margin-top: 10px;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  background: #f9f9f9;
  border: 1px solid #eee;
  border-radius: 4px;
  margin-bottom: 5px;
}

.remove-file {
  background: #ff4444;
  color: white;
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  cursor: pointer;
  font-size: 16px;
  line-height: 1;
  padding: 0;
}

.remove-file:hover {
  background: #cc0000;
}

.submit-btn {
  background: #007bff;
  color: white;
  padding: 12px 30px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  font-weight: bold;
}

.submit-btn:hover {
  background: #0056b3;
}
</style>
