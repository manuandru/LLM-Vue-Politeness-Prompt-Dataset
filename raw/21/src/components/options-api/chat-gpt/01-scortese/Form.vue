<script>
export default {
	name: 'RichRequestForm',
	data() {
		return {
			// Dropdown 1 (single selection prefilled)
			assistenzaOptions: ['Assistenza per l\'account'],
			selectedAssistenza: 'Assistenza per l\'account',
			assistenzaOpen: false,

			// Dropdown 2 (multi select)
			problemiOptions: [
				'Stato dell\'account',
				'Problemi con l\'email',
				'Problemi con la password',
				'Problemi di sicurezza',
				'Problemi con il nome utente',
				'Dov\'è il mio post?'
			],
			selectedProblemi: [],
			problemiOpen: false,

			email: '',
			oggetto: '',
			dettagliHtml: '',

			// Attachments
			attachments: [],
			dragging: false
		};
	},
	methods: {
		toggleAssistenza() {
			this.assistenzaOpen = !this.assistenzaOpen;
		},
		selectAssistenza(option) {
			this.selectedAssistenza = option;
			this.assistenzaOpen = false;
		},
		toggleProblemi() {
			this.problemiOpen = !this.problemiOpen;
		},
		selectProblema(option) {
			const idx = this.selectedProblemi.indexOf(option);
			if (idx === -1) {
				this.selectedProblemi.push(option);
			} else {
				this.selectedProblemi.splice(idx, 1);
			}
			// Close after each selection per requirement
			this.problemiOpen = false;
		},
		paragraphStyle(tag) {
			// tag: normal|h1|h2|h3
			const map = { normal: 'p', h1: 'h1', h2: 'h2', h3: 'h3' };
			const block = map[tag] || 'p';
			document.execCommand('formatBlock', false, block);
			this.syncDettagli();
		},
		command(cmd) {
			document.execCommand(cmd, false, null);
			this.syncDettagli();
		},
		insertLink() {
			const url = prompt('Inserisci URL del link:');
			if (url) {
				document.execCommand('createLink', false, url);
				this.syncDettagli();
			}
		},
		quote() {
			document.execCommand('formatBlock', false, 'blockquote');
			this.syncDettagli();
		},
		codeBlock() {
			const sel = window.getSelection();
			if (!sel.rangeCount) return;
			const range = sel.getRangeAt(0);
			const content = range.toString();
			if (!content) return;
			const pre = document.createElement('pre');
			const code = document.createElement('code');
			code.textContent = content;
			pre.appendChild(code);
			range.deleteContents();
			range.insertNode(pre);
			sel.removeAllRanges();
			this.syncDettagli();
		},
		syncDettagli() {
			const editor = this.$refs.editor;
			if (editor) {
				this.dettagliHtml = editor.innerHTML;
			}
		},
		clearFormat() {
			document.execCommand('removeFormat');
			this.syncDettagli();
		},
		onEditorInput() {
			this.syncDettagli();
		},
		handleFileSelect(e) {
			const files = Array.from(e.target.files);
			this.addFiles(files);
			e.target.value = '';
		},
		handleDrop(e) {
			this.dragging = false;
			const files = Array.from(e.dataTransfer.files);
			this.addFiles(files);
		},
		addFiles(files) {
			files.forEach(f => {
				// Avoid duplicates by name + size
				if (!this.attachments.find(a => a.name === f.name && a.size === f.size)) {
					this.attachments.push(f);
				}
			});
		},
		removeAttachment(index) {
			this.attachments.splice(index, 1);
		},
		submitForm() {
			const data = {
				assistenza: this.selectedAssistenza,
				email: this.email,
				problemi: this.selectedProblemi.slice(),
				oggetto: this.oggetto,
				dettagliRichiestaHTML: this.dettagliHtml,
				dettagliRichiestaTesto: this.$refs.editor ? this.$refs.editor.innerText.trim() : '',
				allegati: this.attachments.map(f => ({ name: f.name, size: f.size, type: f.type }))
			};
			console.log('--- DATI FORM RICHIESTA ---');
			console.log(data);
			console.log('---------------------------');
			// No reload
		}
	}
};
</script>

<template>
	<div class="form-wrapper">
		<h1>Invia una richiesta</h1>
		<form @submit.prevent="submitForm" class="request-form">
			<!-- Dropdown 1 -->
			<div class="form-group">
				<label>Per cosa hai bisogno di assistenza?</label>
				<div class="dropdown" :class="{ open: assistenzaOpen }">
					<div class="dropdown-display" @click="toggleAssistenza">{{ selectedAssistenza }}</div>
					<ul v-if="assistenzaOpen" class="dropdown-list">
						<li v-for="opt in assistenzaOptions" :key="opt" @click="selectAssistenza(opt)">{{ opt }}</li>
					</ul>
				</div>
			</div>

			<!-- Email -->
			<div class="form-group">
				<label for="email">Indirizzo email</label>
				<input id="email" v-model="email" type="email" required placeholder="name@example.com" />
			</div>

			<!-- Dropdown 2 multi select -->
			<div class="form-group">
				<label>Che tipo di problemi si stanno verificando con l'account?</label>
				<div class="dropdown" :class="{ open: problemiOpen }">
					<div class="dropdown-display" @click="toggleProblemi">
						<span v-if="selectedProblemi.length">{{ selectedProblemi.join(', ') }}</span>
						<span v-else class="placeholder">Seleziona...</span>
					</div>
					<ul v-if="problemiOpen" class="dropdown-list multi">
						<li v-for="opt in problemiOptions" :key="opt" :class="{ selected: selectedProblemi.includes(opt) }" @click="selectProblema(opt)">
							<span>{{ opt }}</span>
							<span v-if="selectedProblemi.includes(opt)" class="checkmark">✓</span>
						</li>
					</ul>
				</div>
			</div>

			<!-- Oggetto -->
			<div class="form-group">
				<label for="oggetto">Oggetto della richiesta</label>
				<input id="oggetto" v-model="oggetto" type="text" required placeholder="Inserisci oggetto" />
			</div>

			<!-- Dettagli richiesta con toolbar -->
			<div class="form-group">
				<label>Dettagli della richiesta</label>
				<div class="toolbar">
					<select @change="paragraphStyle($event.target.value)">
						<option value="normal">Testo normale</option>
						<option value="h1">Intestazione 1</option>
						<option value="h2">Intestazione 2</option>
						<option value="h3">Intestazione 3</option>
					</select>
					<button type="button" @click="command('bold')" title="Grassetto"><strong>B</strong></button>
					<button type="button" @click="command('italic')" title="Corsivo"><em>I</em></button>
					<button type="button" @click="command('insertUnorderedList')" title="Elenco puntato">• List</button>
						<button type="button" @click="command('insertOrderedList')" title="Elenco numerato">1. List</button>
					<button type="button" @click="codeBlock" title="Blocco di codice">Code</button>
					<button type="button" @click="insertLink" title="Inserisci/modifica link">Link</button>
					<button type="button" @click="quote" title="Virgolette">“Quote”</button>
				</div>
				<div ref="editor" class="editor" contenteditable="true" @input="onEditorInput" placeholder="Descrivi i dettagli..."></div>
			</div>

			<!-- Attachments -->
			<div class="form-group">
				<label>Allegati (facoltativo)</label>
				<div class="attachments" :class="{ dragging }" @dragover.prevent="dragging=true" @dragleave.prevent="dragging=false" @drop.prevent="handleDrop" @click="$refs.fileInput.click()">
					<p>Aggiungi un file oppure trascina i file qui</p>
					<input ref="fileInput" type="file" multiple style="display:none" @change="handleFileSelect" />
				</div>
				<ul class="attachment-list" v-if="attachments.length">
					<li v-for="(f,i) in attachments" :key="f.name + f.size">
						<span>{{ f.name }} ({{ Math.round(f.size/1024) }} KB)</span>
						<button type="button" class="remove" @click="removeAttachment(i)">×</button>
					</li>
				</ul>
			</div>

			<!-- Submit -->
			<div class="actions">
				<button type="submit" class="submit-btn">Invia</button>
			</div>
		</form>
	</div>
</template>

<style scoped>
* { box-sizing: border-box; }
.form-wrapper { max-width: 760px; margin: 0 auto; padding: 24px; font-family: system-ui, Arial, sans-serif; }
h1 { font-size: 28px; margin-bottom: 24px; }
form.request-form { display: flex; flex-direction: column; gap: 20px; }
.form-group { display: flex; flex-direction: column; gap: 8px; }
label { font-weight: 600; }
input[type="text"], input[type="email"] { padding: 10px 12px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; }
input:focus { outline: 2px solid #4c8bf5; border-color: #4c8bf5; }

.dropdown { position: relative; user-select: none; }
.dropdown-display { padding: 10px 12px; border: 1px solid #ccc; border-radius: 6px; background: #fff; cursor: pointer; font-size: 14px; min-height: 40px; display: flex; align-items: center; }
.dropdown-display .placeholder { color: #888; }
.dropdown-list { list-style: none; margin: 4px 0 0; padding: 4px 0; position: absolute; left: 0; right: 0; background: #fff; border: 1px solid #ccc; border-radius: 6px; z-index: 10; max-height: 220px; overflow-y: auto; }
.dropdown-list li { padding: 8px 12px; cursor: pointer; display: flex; justify-content: space-between; align-items: center; }
.dropdown-list li.selected { background: #e9f1ff; }
.dropdown-list li:hover { background: #f2f6fc; }
.checkmark { color: #2d7ef7; font-weight: bold; }

.toolbar { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; background: #f7f9fc; padding: 8px; border: 1px solid #d9e2ef; border-radius: 6px; }
.toolbar select, .toolbar button { font-size: 12px; padding: 6px 10px; border: 1px solid #c5ced8; background: #fff; border-radius: 4px; cursor: pointer; }
.toolbar button:hover { background: #eef3f9; }

.editor { min-height: 160px; padding: 12px; border: 1px solid #c5ced8; border-radius: 6px; background: #fff; font-size: 14px; line-height: 1.4; }
.editor:focus { outline: 2px solid #4c8bf5; }
.editor[placeholder]:empty:before { content: attr(placeholder); color: #888; }

.attachments { border: 2px dashed #b4c2d1; padding: 24px; text-align: center; border-radius: 8px; background: #fafbfc; cursor: pointer; transition: background .2s, border-color .2s; }
.attachments.dragging { background: #eef6ff; border-color: #4c8bf5; }
.attachments p { margin: 0; color: #555; font-size: 14px; }
.attachment-list { list-style: none; margin: 8px 0 0; padding: 0; display: flex; flex-direction: column; gap: 6px; }
.attachment-list li { display: flex; justify-content: space-between; align-items: center; padding: 6px 10px; background: #f2f6fc; border: 1px solid #d9e2ef; border-radius: 6px; font-size: 13px; }
.attachment-list button.remove { background: #ff4d4f; color: #fff; border: none; width: 24px; height: 24px; border-radius: 50%; cursor: pointer; font-size: 16px; line-height: 1; display: flex; align-items: center; justify-content: center; }
.attachment-list button.remove:hover { background: #e04143; }

.actions { display: flex; justify-content: flex-end; }
.submit-btn { background: #2d7ef7; color: #fff; border: none; padding: 12px 26px; font-size: 15px; font-weight: 600; border-radius: 6px; cursor: pointer; transition: background .2s; }
.submit-btn:hover { background: #1f63c5; }
.submit-btn:active { background: #184d96; }

/* Basic formatting preview overrides */
.editor h1 { font-size: 24px; margin: 10px 0; }
.editor h2 { font-size: 20px; margin: 8px 0; }
.editor h3 { font-size: 18px; margin: 6px 0; }
.editor blockquote { border-left: 4px solid #4c8bf5; margin: 8px 0; padding: 4px 12px; background: #f1f7ff; color: #333; }
.editor pre { background: #1e1e1e; color: #f5f5f5; padding: 10px 12px; border-radius: 6px; overflow-x: auto; font-size: 13px; }
.editor code { font-family: Consolas, Menlo, monospace; }
</style>
