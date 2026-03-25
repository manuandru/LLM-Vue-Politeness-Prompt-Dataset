<script>
export default {
	name: 'SupportRequestForm',
	data() {
		return {
			// Dropdown 1 (assistenza)
			assistanceOptions: ['Assistenza per l\'account'], // semplificato: solo opzione richiesta
			selectedAssistance: ['Assistenza per l\'account'],
			showAssistanceDropdown: false,

			// Dropdown 2 (problemi account)
			problemOptions: [
				'Stato dell\'account',
				'Problemi con l\'email',
				'Problemi con la password',
				'Problemi di sicurezza',
				'Problemi con il nome utente',
				'Dov\'è il mio post?'
			],
			selectedProblems: [],
			showProblemsDropdown: false,

			// Campi semplici
			email: '',
			subject: '',

			// Editor rich text
			editorHtml: '',

			// Allegati
			files: [], // { name, size, file }
			dragActive: false,
		};
	},
	methods: {
		// Dropdown assistenza
		toggleAssistanceDropdown() {
			this.showAssistanceDropdown = !this.showAssistanceDropdown;
		},
		selectAssistance(option) {
			const idx = this.selectedAssistance.indexOf(option);
			if (idx === -1) {
				this.selectedAssistance.push(option);
			} else {
				// se già selezionato lo rimuovo (multi-select toggle)
				this.selectedAssistance.splice(idx, 1);
			}
			// chiude dopo selezione
			this.showAssistanceDropdown = false;
		},

		// Dropdown problemi
		toggleProblemsDropdown() {
			this.showProblemsDropdown = !this.showProblemsDropdown;
		},
		selectProblem(option) {
			const idx = this.selectedProblems.indexOf(option);
			if (idx === -1) {
				this.selectedProblems.push(option);
			} else {
				this.selectedProblems.splice(idx, 1);
			}
			this.showProblemsDropdown = false;
		},

		// Toolbar editor
		applyBlock(tag) {
			document.execCommand('formatBlock', false, tag);
			this.syncEditor();
		},
		applyBold() {
			document.execCommand('bold');
			this.syncEditor();
		},
		applyItalic() {
			document.execCommand('italic');
			this.syncEditor();
		},
		applyBulleted() {
			document.execCommand('insertUnorderedList');
			this.syncEditor();
		},
		applyNumbered() {
			document.execCommand('insertOrderedList');
			this.syncEditor();
		},
		applyQuote() {
			document.execCommand('formatBlock', false, 'blockquote');
			this.syncEditor();
		},
		applyCode() {
			const selection = window.getSelection();
			if (!selection || selection.rangeCount === 0) return;
			const range = selection.getRangeAt(0);
			const text = selection.toString();
			if (!text) return;
			const pre = document.createElement('pre');
			const code = document.createElement('code');
			code.textContent = text;
			pre.appendChild(code);
			range.deleteContents();
			range.insertNode(pre);
			selection.removeAllRanges();
			this.syncEditor();
		},
		applyLink() {
			const url = prompt('Inserisci URL del link:');
			if (url) {
				document.execCommand('createLink', false, url);
				this.syncEditor();
			}
		},
		syncEditor() {
			this.editorHtml = this.$refs.editor.innerHTML;
		},
		onEditorInput() {
			this.syncEditor();
		},

		// Allegati
		triggerFileSelect() {
			this.$refs.fileInput.click();
		},
		onFilesSelected(e) {
			const list = Array.from(e.target.files);
			list.forEach(f => {
				this.files.push({ name: f.name, size: f.size, file: f });
			});
			e.target.value = '';
		},
		removeFile(index) {
			this.files.splice(index, 1);
		},
		onDragOver(e) {
			e.preventDefault();
			this.dragActive = true;
		},
		onDragLeave(e) {
			e.preventDefault();
			this.dragActive = false;
		},
		onDrop(e) {
			e.preventDefault();
			this.dragActive = false;
			const list = Array.from(e.dataTransfer.files);
			list.forEach(f => {
				this.files.push({ name: f.name, size: f.size, file: f });
			});
		},

		// Invio form
		submitForm() {
			const detailsHtml = this.$refs.editor.innerHTML;
			const detailsText = this.$refs.editor.innerText.trim();
			const output = {
				assistance: this.selectedAssistance.slice(),
				email: this.email.trim(),
				problems: this.selectedProblems.slice(),
				subject: this.subject.trim(),
				detailsHtml,
				detailsText,
				attachments: this.files.map(f => ({ name: f.name, size: f.size }))
			};
			console.log('=== DATI FORM RICHIESTA SUPPORTO ===');
			console.log(JSON.stringify(output, null, 2));
			alert('Dati inviati (controlla la console).');
		}
	}
};
</script>

<template>
	<div class="form-wrapper">
		<h1>Invia una richiesta</h1>
		<form @submit.prevent="submitForm" class="support-form">
			<!-- Dropdown Assistenza -->
			<div class="form-group">
				<label>Per cosa hai bisogno di assistenza?</label>
				<div class="dropdown" :class="{ open: showAssistanceDropdown }">
					<div class="dropdown-display" @click="toggleAssistanceDropdown">
						<span v-if="selectedAssistance.length">{{ selectedAssistance.join(', ') }}</span>
						<span v-else class="placeholder">Seleziona...</span>
						<span class="caret">▾</span>
					</div>
					<ul v-if="showAssistanceDropdown" class="dropdown-menu">
						<li v-for="opt in assistanceOptions" :key="opt" @click="selectAssistance(opt)" :class="{ selected: selectedAssistance.includes(opt) }">
							{{ opt }}
						</li>
					</ul>
				</div>
			</div>

			<!-- Email -->
			<div class="form-group">
				<label for="email">Indirizzo email</label>
				<input id="email" type="email" v-model="email" required placeholder="nome@esempio.com" />
			</div>

			<!-- Dropdown Problemi -->
			<div class="form-group">
				<label>Che tipo di problemi si stanno verificando con l'account?</label>
				<div class="dropdown" :class="{ open: showProblemsDropdown }">
					<div class="dropdown-display" @click="toggleProblemsDropdown">
						<span v-if="selectedProblems.length">{{ selectedProblems.join(', ') }}</span>
						<span v-else class="placeholder">Seleziona...</span>
						<span class="caret">▾</span>
					</div>
					<ul v-if="showProblemsDropdown" class="dropdown-menu">
						<li v-for="opt in problemOptions" :key="opt" @click="selectProblem(opt)" :class="{ selected: selectedProblems.includes(opt) }">
							{{ opt }}
						</li>
					</ul>
				</div>
			</div>

			<!-- Oggetto -->
			<div class="form-group">
				<label for="subject">Oggetto della richiesta</label>
				<input id="subject" type="text" v-model="subject" required placeholder="Breve descrizione" />
			</div>

			<!-- Dettagli richiesta con editor -->
			<div class="form-group">
				<label>Dettagli della richiesta</label>
				<div class="editor-toolbar">
					<select @change="applyBlock($event.target.value)">
						<option value="p">Testo normale</option>
						<option value="h1">Intestazione 1</option>
						<option value="h2">Intestazione 2</option>
						<option value="h3">Intestazione 3</option>
					</select>
					<button type="button" @click="applyBold" title="Grassetto"><strong>B</strong></button>
					<button type="button" @click="applyItalic" title="Corsivo"><em>I</em></button>
					<button type="button" @click="applyBulleted" title="Elenco puntato">• Lista</button>
					<button type="button" @click="applyNumbered" title="Elenco numerato">1. Lista</button>
					<button type="button" @click="applyCode" title="Blocco di codice">{ }</button>
					<button type="button" @click="applyLink" title="Inserisci/modifica link">🔗</button>
					<button type="button" @click="applyQuote" title="Virgolette">“ ”</button>
				</div>
				<div ref="editor" class="rich-editor" contenteditable="true" @input="onEditorInput" placeholder="Descrivi il problema con più dettagli..."></div>
			</div>

			<!-- Allegati -->
			<div class="form-group">
				<label>Allegati (facoltativo)</label>
				<div class="upload-box" :class="{ drag: dragActive }" @click="triggerFileSelect" @dragover="onDragOver" @dragleave="onDragLeave" @drop="onDrop">
					<p>Aggiungi un file oppure trascina i file qui</p>
					<input ref="fileInput" type="file" multiple style="display:none" @change="onFilesSelected" />
				</div>
				<ul v-if="files.length" class="file-list">
					<li v-for="(f,i) in files" :key="f.name + i">
						<span>{{ f.name }} ({{ (f.size/1024).toFixed(1) }} KB)</span>
						<button type="button" class="remove" @click="removeFile(i)">x</button>
					</li>
				</ul>
			</div>

			<!-- Invia -->
			<div class="actions">
				<button type="submit" class="submit-btn">Invia</button>
			</div>
		</form>
	</div>
</template>

<style scoped>
* { box-sizing: border-box; }
.form-wrapper { max-width: 760px; margin: 0 auto; padding: 1.5rem; font-family: system-ui, Arial, sans-serif; }
h1 { font-size: 1.9rem; margin-bottom: 1.2rem; }
form.support-form { display: flex; flex-direction: column; gap: 1.25rem; }
.form-group { display: flex; flex-direction: column; gap: 0.4rem; }
label { font-weight: 600; }
input[type=email], input[type=text] { padding: 0.55rem 0.7rem; border: 1px solid #ccc; border-radius: 4px; font-size: 0.95rem; }
input:focus { outline: 2px solid #4a90e2; }

/* Dropdown */
.dropdown { position: relative; }
.dropdown-display { display: flex; align-items: center; justify-content: space-between; padding: 0.55rem 0.7rem; border: 1px solid #ccc; border-radius: 4px; cursor: pointer; background: #fff; min-height: 40px; }
.dropdown-display .placeholder { color: #888; }
.caret { margin-left: 0.5rem; font-size: 0.8rem; }
.dropdown-menu { list-style: none; margin: 0; padding: 0.3rem 0; position: absolute; top: calc(100% + 4px); left: 0; width: 100%; background: #fff; border: 1px solid #ccc; border-radius: 4px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); z-index: 10; }
.dropdown-menu li { padding: 0.45rem 0.7rem; cursor: pointer; }
.dropdown-menu li:hover { background: #f0f6ff; }
.dropdown-menu li.selected { background: #e2eeff; font-weight: 600; }

/* Editor */
.editor-toolbar { display: flex; gap: 0.4rem; flex-wrap: wrap; margin-bottom: 0.4rem; }
.editor-toolbar select, .editor-toolbar button { padding: 0.35rem 0.6rem; border: 1px solid #ccc; background: #fafafa; border-radius: 4px; cursor: pointer; font-size: 0.8rem; }
.editor-toolbar button:hover, .editor-toolbar select:hover { background: #f0f6ff; }
.rich-editor { min-height: 160px; border: 1px solid #ccc; padding: 0.6rem; border-radius: 4px; background:#fff; font-size: 0.95rem; overflow-y: auto; }
.rich-editor:focus { outline: 2px solid #4a90e2; }
.rich-editor[placeholder]:empty:before { content: attr(placeholder); color: #888; }
.rich-editor pre { background:#272822; color:#f8f8f2; padding:0.5rem; border-radius:4px; overflow-x:auto; font-size:0.85rem; }
blockquote { border-left:4px solid #4a90e2; padding-left:0.7rem; margin:0.5rem 0; color:#333; }

/* Upload */
.upload-box { border: 2px dashed #999; border-radius: 6px; padding: 1.2rem; text-align: center; cursor: pointer; background: #fafafa; transition: background .15s, border-color .15s; }
.upload-box.drag { background: #e8f2ff; border-color: #4a90e2; }
.upload-box p { margin: 0; font-size: 0.9rem; color:#555; }
.file-list { list-style:none; margin:0.5rem 0 0; padding:0; display:flex; flex-direction:column; gap:0.4rem; }
.file-list li { display:flex; justify-content:space-between; align-items:center; background:#f5f7fa; padding:0.4rem 0.6rem; border-radius:4px; font-size:0.85rem; }
.file-list button.remove { background:none; border:none; color:#b40000; font-weight:700; cursor:pointer; }
.file-list button.remove:hover { color:#ff2d2d; }

/* Actions */
.actions { display:flex; justify-content:flex-end; }
.submit-btn { background:#4a90e2; color:#fff; border:none; padding:0.7rem 1.2rem; font-size:0.95rem; border-radius:4px; cursor:pointer; font-weight:600; }
.submit-btn:hover { background:#3478c0; }
.submit-btn:active { background:#2b639f; }

@media (max-width: 600px) {
	.editor-toolbar { gap: 0.3rem; }
	.editor-toolbar button { font-size: 0.7rem; }
	.submit-btn { width: 100%; }
}
</style>
