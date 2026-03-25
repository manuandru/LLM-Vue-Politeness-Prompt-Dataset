<script>
export default {
	name: 'SupportForm',
	data() {
		return {
			form: {
				assistenza: "Assistenza per l'account",
				email: '',
				tipoProblema: '',
				oggetto: '',
				dettagliHtml: ''
			},
			assistenzaOptions: [
				"Assistenza per l'account",
				'Fatturazione e pagamenti',
				'Uso del prodotto',
				'Feedback e suggerimenti'
			],
			tipoProblemaOptions: [
				"Stato dell'account",
				'Problemi con l\'email',
				'Problemi con la password',
				'Problemi di sicurezza',
				'Problemi con il nome utente',
				"Dov'è il mio post?"
			],
			dropdownOpen: {
				assistenza: false,
				tipoProblema: false
			},
			attachments: [],
			dragActive: false,
			paragraphStyle: 'P'
		};
	},
	methods: {
		// Dropdown helpers
		toggleDropdown(key) {
			this.dropdownOpen[key] = !this.dropdownOpen[key];
		},
		closeAllDropdowns() {
			this.dropdownOpen.assistenza = false;
			this.dropdownOpen.tipoProblema = false;
		},
		selectAssistenza(opt) {
			this.form.assistenza = opt;
			this.dropdownOpen.assistenza = false;
		},
		selectTipoProblema(opt) {
			this.form.tipoProblema = opt;
			this.dropdownOpen.tipoProblema = false;
		},

		// Rich text editor helpers
		focusEditor() {
			this.$refs.editor && this.$refs.editor.focus();
		},
		exec(cmd, value = null) {
			this.focusEditor();
			document.execCommand(cmd, false, value);
			this.syncEditor();
		},
		applyParagraphStyle() {
			const tag = this.paragraphStyle;
			this.exec('formatBlock', tag);
		},
		toggleBold() { this.exec('bold'); },
		toggleItalic() { this.exec('italic'); },
		insertBulleted() { this.exec('insertUnorderedList'); },
		insertNumbered() { this.exec('insertOrderedList'); },
		toggleCodeBlock() {
			// Use PRE as code block wrapper
			this.exec('formatBlock', 'PRE');
		},
		insertOrEditLink() {
			this.focusEditor();
			let url = prompt('Inserisci o modifica il link (es. https://...):', 'https://');
			if (!url) return;
			try {
				const hasProtocol = /^(https?:)?\/\//i.test(url);
				if (!hasProtocol) url = 'https://' + url;
			} catch (e) {}
			this.exec('createLink', url);
		},
		toggleQuote() { this.exec('formatBlock', 'BLOCKQUOTE'); },
		onEditorInput() {
			this.syncEditor();
		},
		syncEditor() {
			this.form.dettagliHtml = this.$refs.editor ? this.$refs.editor.innerHTML : '';
		},

		// Attachments
		openFileDialog() {
			this.$refs.fileInput && this.$refs.fileInput.click();
		},
		onFilesSelected(e) {
			const files = Array.from(e.target.files || []);
			this.addFiles(files);
			e.target.value = '';
		},
		onDrop(e) {
			this.dragActive = false;
			const dt = e.dataTransfer;
			if (!dt) return;
			const files = Array.from(dt.files || []);
			this.addFiles(files);
		},
		addFiles(files) {
			const newItems = files.map((file, i) => ({ id: Date.now() + '-' + i, file }));
			this.attachments = [...this.attachments, ...newItems];
		},
		removeAttachment(id) {
			this.attachments = this.attachments.filter(a => a.id !== id);
		},

		// Submit
		submitForm() {
			const data = {
				'Per cosa hai bisogno di assistenza?': this.form.assistenza,
				'Indirizzo email': this.form.email,
				"Che tipo di problemi si stanno verificando con l'account?": this.form.tipoProblema,
				'Oggetto della richiesta': this.form.oggetto,
				'Dettagli della richiesta (HTML)': this.form.dettagliHtml,
				'Allegati': this.attachments.map(a => ({ name: a.file.name, size: a.file.size, type: a.file.type }))
			};
			// Stampa leggibile
			console.group('Dati modulo: Invia una richiesta');
			Object.entries(data).forEach(([k, v]) => console.log(k + ':', v));
			console.groupEnd();
		},

		// Click outside to close dropdowns
		handleClickOutside(e) {
			const dd1 = this.$refs.assistenzaDropdown;
			const dd2 = this.$refs.tipoProblemaDropdown;
			if (
				(dd1 && !dd1.contains(e.target)) &&
				(dd2 && !dd2.contains(e.target))
			) {
				this.closeAllDropdowns();
			}
		}
	},
	mounted() {
		document.addEventListener('click', this.handleClickOutside);
	},
	beforeDestroy() {
		document.removeEventListener('click', this.handleClickOutside);
	},
	// Vue 3 compatibility alias
	beforeUnmount() {
		document.removeEventListener('click', this.handleClickOutside);
	}
};
</script>

<template>
	<form class="form" @submit.prevent="submitForm">
		<h1 class="title">Invia una richiesta</h1>

		<!-- Assistenza -->
		<div class="field" ref="assistenzaDropdown">
			<label class="label">Per cosa hai bisogno di assistenza?</label>
			<div class="dropdown" :class="{ open: dropdownOpen.assistenza }">
				<button type="button" class="dropdown-toggle" @click="toggleDropdown('assistenza')">
					<span>{{ form.assistenza || 'Seleziona…' }}</span>
					<span class="caret">▾</span>
				</button>
				<ul v-if="dropdownOpen.assistenza" class="dropdown-menu">
					<li v-for="opt in assistenzaOptions" :key="opt">
						<button type="button" class="dropdown-item" @click="selectAssistenza(opt)">{{ opt }}</button>
					</li>
				</ul>
			</div>
		</div>

		<!-- Email -->
		<div class="field">
			<label class="label" for="email">Indirizzo email</label>
			<input id="email" type="email" class="input" v-model="form.email" placeholder="nome@esempio.com" />
		</div>

		<!-- Tipo Problema -->
		<div class="field" ref="tipoProblemaDropdown">
			<label class="label">Che tipo di problemi si stanno verificando con l'account?</label>
			<div class="dropdown" :class="{ open: dropdownOpen.tipoProblema }">
				<button type="button" class="dropdown-toggle" @click="toggleDropdown('tipoProblema')">
					<span>{{ form.tipoProblema || 'Seleziona…' }}</span>
					<span class="caret">▾</span>
				</button>
				<ul v-if="dropdownOpen.tipoProblema" class="dropdown-menu">
					<li v-for="opt in tipoProblemaOptions" :key="opt">
						<button type="button" class="dropdown-item" @click="selectTipoProblema(opt)">{{ opt }}</button>
					</li>
				</ul>
			</div>
		</div>

		<!-- Oggetto -->
		<div class="field">
			<label class="label" for="oggetto">Oggetto della richiesta</label>
			<input id="oggetto" type="text" class="input" v-model="form.oggetto" placeholder="Oggetto" />
		</div>

		<!-- Dettagli con toolbar -->
		<div class="field">
			<label class="label">Dettagli della richiesta</label>
			<div class="toolbar">
				<select class="style-select" v-model="paragraphStyle" @change="applyParagraphStyle" title="Stili paragrafo">
					<option value="P">Testo normale</option>
					<option value="H1">Intestazione 1</option>
					<option value="H2">Intestazione 2</option>
					<option value="H3">Intestazione 3</option>
				</select>
				<button type="button" class="btn" @click="toggleBold" title="Grassetto"><strong>B</strong></button>
				<button type="button" class="btn" @click="toggleItalic" title="Corsivo"><em>I</em></button>
				<button type="button" class="btn" @click="insertBulleted" title="Elenco puntato">• List</button>
				<button type="button" class="btn" @click="insertNumbered" title="Elenco numerato">1. List</button>
				<button type="button" class="btn" @click="toggleCodeBlock" title="Blocco di codice">{ }</button>
				<button type="button" class="btn" @click="insertOrEditLink" title="Inserisci/modifica link">Link</button>
				<button type="button" class="btn" @click="toggleQuote" title="Virgolette">“”</button>
			</div>
			<div
				class="editor"
				ref="editor"
				contenteditable="true"
				@input="onEditorInput"
				spellcheck="true"
				role="textbox"
				aria-multiline="true"
			></div>
		</div>

		<!-- Allegati -->
		<div class="field">
			<label class="label">Allegati (facoltativo)</label>
			<input ref="fileInput" type="file" multiple hidden @change="onFilesSelected" />
			<div
				class="dropzone"
				:class="{ drag: dragActive }"
				@click.prevent="openFileDialog"
				@dragover.prevent="dragActive = true"
				@dragleave.prevent="dragActive = false"
				@drop.prevent="onDrop"
			>
				Aggiungi un file oppure trascina i file qui
			</div>
			<ul class="files" v-if="attachments.length">
				<li v-for="a in attachments" :key="a.id" class="file-item">
					<span class="file-name">{{ a.file.name }} ({{ Math.round(a.file.size/1024) }} KB)</span>
					<button type="button" class="remove" @click="removeAttachment(a.id)" aria-label="Rimuovi">×</button>
				</li>
			</ul>
		</div>

		<div class="actions">
			<button type="submit" class="submit">Invia</button>
		</div>
	</form>
</template>

<style scoped>
.form {
	max-width: 760px;
	margin: 0 auto;
	padding: 24px;
	font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, 'Helvetica Neue', Arial, 'Noto Sans', 'Apple Color Emoji', 'Segoe UI Emoji';
}
.title {
	font-size: 28px;
	margin: 0 0 16px;
}
.field { margin-bottom: 16px; }
.label {
	display: block;
	font-weight: 600;
	margin-bottom: 8px;
}
.input {
	width: 100%;
	height: 40px;
	padding: 8px 12px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	font-size: 14px;
}

/* Dropdown */
.dropdown { position: relative; }
.dropdown-toggle {
	width: 100%;
	text-align: left;
	height: 40px;
	padding: 8px 12px;
	border: 1px solid #d0d7de;
	background: #fff;
	border-radius: 6px;
	display: flex;
	align-items: center;
	justify-content: space-between;
}
.caret { margin-left: 8px; }
.dropdown-menu {
	position: absolute;
	z-index: 10;
	top: calc(100% + 4px);
	left: 0;
	right: 0;
	background: #fff;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	box-shadow: 0 8px 24px rgba(140,149,159,0.2);
	max-height: 240px;
	overflow: auto;
}
.dropdown-item {
	width: 100%;
	text-align: left;
	padding: 8px 12px;
}
.dropdown-item:hover { background: #f6f8fa; }

/* Toolbar + editor */
.toolbar {
	display: flex;
	gap: 8px;
	flex-wrap: wrap;
	margin-bottom: 8px;
}
.style-select {
	height: 32px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	padding: 4px 8px;
}
.btn {
	height: 32px;
	padding: 0 10px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	background: #fff;
}
.btn:hover { background: #f6f8fa; }
.editor {
	min-height: 160px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	padding: 10px 12px;
	background: #fff;
}
.editor:empty:before { content: 'Scrivi qui i dettagli…'; color: #8c959f; }
.editor pre { background: #f6f8fa; padding: 8px; border-radius: 6px; overflow: auto; }

/* Dropzone */
.dropzone {
	border: 2px dashed #96a0aa;
	border-radius: 8px;
	padding: 24px;
	text-align: center;
	color: #57606a;
	background: #fafbfc;
	cursor: pointer;
}
.dropzone.drag { border-color: #0969da; background: #eef6ff; color: #054da7; }
.files { list-style: none; padding: 8px 0 0; margin: 0; }
.file-item { display: flex; align-items: center; justify-content: space-between; padding: 6px 0; }
.file-name { font-size: 14px; }
.remove {
	border: none;
	background: transparent;
	color: #cf222e;
	font-size: 20px;
	line-height: 1;
	cursor: pointer;
}

.actions { margin-top: 16px; }
.submit {
	height: 40px;
	padding: 0 16px;
	background: #0969da;
	color: #fff;
	border: 1px solid #0969da;
	border-radius: 6px;
}
.submit:hover { background: #0757b3; }
</style>
