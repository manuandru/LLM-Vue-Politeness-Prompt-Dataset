<script setup>
</script>

<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    
    <form @submit.prevent="handleSubmit">
      <!-- Campo di selezione assistenza -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <select v-model="formData.assistenza" class="form-select">
          <option value="Assistenza per l'account">Assistenza per l'account</option>
          <option value="Supporto tecnico">Supporto tecnico</option>
          <option value="Informazioni generali">Informazioni generali</option>
        </select>
      </div>

      <!-- Campo email -->
      <div class="form-group">
        <label>Indirizzo email</label>
        <input 
          type="email" 
          v-model="formData.email" 
          class="form-input"
          required
        />
      </div>

      <!-- Tipo di problemi -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <select v-model="formData.tipoProblema" class="form-select">
          <option value="">Seleziona un'opzione</option>
          <option value="Stato dell'account">Stato dell'account</option>
          <option value="Problemi con l'email">Problemi con l'email</option>
          <option value="Problemi con la password">Problemi con la password</option>
          <option value="Problemi di sicurezza">Problemi di sicurezza</option>
          <option value="Problemi con il nome utente">Problemi con il nome utente</option>
          <option value="Dov'è il mio post?">Dov'è il mio post?</option>
        </select>
      </div>

      <!-- Oggetto della richiesta -->
      <div class="form-group">
        <label>Oggetto della richiesta</label>
        <input 
          type="text" 
          v-model="formData.oggetto" 
          class="form-input"
          required
        />
      </div>

      <!-- Dettagli della richiesta con editor -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor-toolbar">
          <select v-model="currentStyle" @change="applyStyle" class="style-select">
            <option value="p">Testo normale</option>
            <option value="h1">Intestazione 1</option>
            <option value="h2">Intestazione 2</option>
            <option value="h3">Intestazione 3</option>
          </select>
          <button type="button" @click="formatText('bold')" class="toolbar-btn" title="Grassetto">
            <strong>B</strong>
          </button>
          <button type="button" @click="formatText('italic')" class="toolbar-btn" title="Corsivo">
            <em>I</em>
          </button>
          <button type="button" @click="formatText('insertUnorderedList')" class="toolbar-btn" title="Elenco puntato">
            ☰
          </button>
          <button type="button" @click="formatText('insertOrderedList')" class="toolbar-btn" title="Elenco numerato">
            ≡
          </button>
          <button type="button" @click="insertCodeBlock" class="toolbar-btn" title="Blocco di codice">
            &lt;/&gt;
          </button>
          <button type="button" @click="insertLink" class="toolbar-btn" title="Inserisci/modifica link">
            🔗
          </button>
          <button type="button" @click="formatText('formatBlock', 'blockquote')" class="toolbar-btn" title="Virgolette">
            "
          </button>
        </div>
        <div 
          ref="editor"
          class="editor-content"
          contenteditable="true"
          @input="updateContent"
        ></div>
      </div>

      <!-- Allegati -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div 
          class="file-drop-zone"
          @click="triggerFileInput"
          @dragover.prevent="handleDragOver"
          @dragleave.prevent="handleDragLeave"
          @drop.prevent="handleDrop"
          :class="{ 'drag-over': isDragging }"
        >
          Aggiungi un file oppure trascina i file qui
        </div>
        <input 
          ref="fileInput"
          type="file"
          multiple
          @change="handleFileSelect"
          style="display: none"
        />
        
        <!-- Lista file caricati -->
        <div v-if="files.length > 0" class="file-list">
          <div v-for="(file, index) in files" :key="index" class="file-item">
            <span class="file-name">{{ file.name }}</span>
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
  name: 'Form',
  data() {
    return {
      formData: {
        assistenza: 'Assistenza per l\'account',
        email: '',
        tipoProblema: '',
        oggetto: '',
        dettagli: ''
      },
      files: [],
      isDragging: false,
      currentStyle: 'p'
    }
  },
  methods: {
    updateContent() {
      this.formData.dettagli = this.$refs.editor.innerHTML
    },
    
    formatText(command, value = null) {
      document.execCommand(command, false, value)
      this.$refs.editor.focus()
    },
    
    applyStyle() {
      this.formatText('formatBlock', this.currentStyle)
    },
    
    insertCodeBlock() {
      const code = prompt('Inserisci il codice:')
      if (code) {
        const codeElement = `<pre><code>${code}</code></pre>`
        document.execCommand('insertHTML', false, codeElement)
      }
      this.$refs.editor.focus()
    },
    
    insertLink() {
      const url = prompt('Inserisci URL:')
      if (url) {
        document.execCommand('createLink', false, url)
      }
      this.$refs.editor.focus()
    },
    
    triggerFileInput() {
      this.$refs.fileInput.click()
    },
    
    handleFileSelect(event) {
      const newFiles = Array.from(event.target.files)
      this.files.push(...newFiles)
    },
    
    handleDragOver(event) {
      this.isDragging = true
    },
    
    handleDragLeave(event) {
      this.isDragging = false
    },
    
    handleDrop(event) {
      this.isDragging = false
      const droppedFiles = Array.from(event.dataTransfer.files)
      this.files.push(...droppedFiles)
    },
    
    removeFile(index) {
      this.files.splice(index, 1)
    },
    
    handleSubmit() {
      const submitData = {
        'Assistenza': this.formData.assistenza,
        'Email': this.formData.email,
        'Tipo di problema': this.formData.tipoProblema,
        'Oggetto': this.formData.oggetto,
        'Dettagli': this.formData.dettagli,
        'Allegati': this.files.map(f => f.name)
      }
      
      console.log('=== DATI FORM INVIATI ===')
      console.log(JSON.stringify(submitData, null, 2))
      console.log('========================')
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
  font-size: 24px;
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

.form-input,
.form-select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.form-select {
  background-color: white;
  cursor: pointer;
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

.style-select {
  padding: 4px 8px;
  border: 1px solid #ccc;
  border-radius: 3px;
  font-size: 13px;
}

.toolbar-btn {
  padding: 4px 10px;
  background-color: white;
  border: 1px solid #ccc;
  border-radius: 3px;
  cursor: pointer;
  font-size: 14px;
}

.toolbar-btn:hover {
  background-color: #e9e9e9;
}

.editor-content {
  min-height: 200px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 0 0 4px 4px;
  background-color: white;
  outline: none;
}

.editor-content:focus {
  border-color: #4CAF50;
}

.file-drop-zone {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 40px;
  text-align: center;
  cursor: pointer;
  color: #666;
  transition: all 0.3s;
}

.file-drop-zone:hover,
.file-drop-zone.drag-over {
  border-color: #4CAF50;
  background-color: #f0f8f0;
}

.file-list {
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

.file-name {
  flex: 1;
  color: #333;
}

.remove-file {
  background: none;
  border: none;
  color: #d32f2f;
  font-size: 18px;
  cursor: pointer;
  padding: 0 5px;
}

.remove-file:hover {
  color: #b71c1c;
}

.submit-btn {
  background-color: #4CAF50;
  color: white;
  padding: 12px 30px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  font-weight: 600;
}

.submit-btn:hover {
  background-color: #45a049;
}
</style>
