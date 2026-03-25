<script setup>
import { ref, reactive } from 'vue'

// Form state
const form = reactive({
	assistenzaPer: 'Assistenza per l\'account',
	email: '',
	tipoProblema: '',
	oggetto: '',
})

// Dropdown options
const assistenzaOptions = [
	'Assistenza per l\'account',
	'Assistenza tecnica',
	'Fatturazione',
]

const problemiAccountOptions = [
	'Stato dell\'account',
	'Problemi con l\'email',
	'Problemi con la password',
	'Problemi di sicurezza',
	'Problemi con il nome utente',
	'Dov\'è il mio post?',
]

// Simple dropdown control (shows only selected; closes on select)
const openDropdown = ref(null) // 'assist' | 'problemi' | null
function toggleDropdown(which) {
	openDropdown.value = openDropdown.value === which ? null : which
}
function selectAssistenza(opt) {
	form.assistenzaPer = opt
	openDropdown.value = null
}
function selectProblema(opt) {
	form.tipoProblema = opt
	openDropdown.value = null
}

// Rich text editor
const editorRef = ref(null)
function exec(cmd, value = null) {
	// Use document.execCommand for simplicity; supported widely enough for basic UX
	document.execCommand(cmd, false, value)
}
function applyParagraphStyle(style) {
	const map = {
		normal: 'P',
		h1: 'H1',
		h2: 'H2',
		h3: 'H3',
	}
	const tag = map[style] || 'P'
	document.execCommand('formatBlock', false, tag)
}
function insertLink() {
	const url = prompt('Inserisci il link (URL):')
	if (url) exec('createLink', url)
}
function getEditorHtml() {
	return editorRef.value ? editorRef.value.innerHTML : ''
}

// Attachments
const attachments = ref([]) // { name, size, type }[]
const fileInputRef = ref(null)
function onFileInputChange(e) {
	const files = Array.from(e.target.files || [])
	addFiles(files)
	e.target.value = '' // reset so same file can be readded if needed
}
function addFiles(files) {
	files.forEach(f => {
		attachments.value.push({ name: f.name, size: f.size, type: f.type, file: f })
	})
}
function removeAttachment(idx) {
	attachments.value.splice(idx, 1)
}
function onDrop(e) {
	e.preventDefault()
	const files = Array.from(e.dataTransfer?.files || [])
	addFiles(files)
}
function onDragOver(e) {
	e.preventDefault()
}
function triggerFilePicker() {
	fileInputRef.value?.click()
}

// Submit (no reload, just log)
function onSubmit(e) {
	e.preventDefault()
	const payload = {
		titolo: 'Invia una richiesta',
		assistenzaPer: form.assistenzaPer,
		email: form.email,
		tipoProblema: form.tipoProblema,
		oggetto: form.oggetto,
		dettagliRichiestaHTML: getEditorHtml(),
		allegati: attachments.value.map(a => ({ name: a.name, size: a.size, type: a.type })),
	}
	console.log('Dati del form:', payload)
	alert('Richiesta inviata! Controlla la console per i dettagli.')
}
</script>

<template>
	<form class="form" @submit="onSubmit">
		<h1 class="title">Invia una richiesta</h1>

		<!-- Per cosa hai bisogno di assistenza? -->
		<label class="label">Per cosa hai bisogno di assistenza?</label>
		<div class="dropdown">
			<button type="button" class="dropdown-toggle" @click="toggleDropdown('assist')">
				{{ form.assistenzaPer }}
				<span class="chevron">▾</span>
			</button>
			<ul v-if="openDropdown === 'assist'" class="dropdown-menu">
				<li v-for="opt in assistenzaOptions" :key="opt">
					<button type="button" class="dropdown-item" @click="selectAssistenza(opt)">{{ opt }}</button>
				</li>
			</ul>
		</div>

		<!-- Indirizzo email -->
		<label class="label" for="email">Indirizzo email</label>
		<input id="email" class="input" type="email" v-model="form.email" placeholder="nome@esempio.com" />

		<!-- Che tipo di problemi... -->
		<label class="label">Che tipo di problemi si stanno verificando con l'account?</label>
		<div class="dropdown">
			<button type="button" class="dropdown-toggle" @click="toggleDropdown('problemi')">
				{{ form.tipoProblema || 'Seleziona un\'opzione' }}
				<span class="chevron">▾</span>
			</button>
			<ul v-if="openDropdown === 'problemi'" class="dropdown-menu">
				<li v-for="opt in problemiAccountOptions" :key="opt">
					<button type="button" class="dropdown-item" @click="selectProblema(opt)">{{ opt }}</button>
				</li>
			</ul>
		</div>

		<!-- Oggetto della richiesta -->
		<label class="label" for="oggetto">Oggetto della richiesta</label>
		<input id="oggetto" class="input" type="text" v-model="form.oggetto" placeholder="Breve descrizione" />

		<!-- Dettagli della richiesta + toolbar -->
		<label class="label">Dettagli della richiesta</label>
		<div class="editor">
			<div class="toolbar">
				<select class="toolbar-select" @change="applyParagraphStyle($event.target.value)">
					<option value="normal">Testo normale</option>
					<option value="h1">Intestazione 1</option>
					<option value="h2">Intestazione 2</option>
					<option value="h3">Intestazione 3</option>
				</select>
				<button type="button" class="btn" @click="exec('bold')"><strong>B</strong></button>
				<button type="button" class="btn" @click="exec('italic')"><em>I</em></button>
				<button type="button" class="btn" @click="exec('insertUnorderedList')">• Lista</button>
				<button type="button" class="btn" @click="exec('insertOrderedList')">1. Lista</button>
				<button type="button" class="btn" @click="exec('formatBlock','pre')">Codice</button>
				<button type="button" class="btn" @click="insertLink">Link</button>
				<button type="button" class="btn" @click="exec('formatBlock','blockquote')">“”</button>
			</div>
			<div
				ref="editorRef"
				class="editable"
				contenteditable="true"
				spellcheck="true"
				aria-label="Dettagli della richiesta"
			></div>
		</div>

		<!-- Allegati (facoltativo) -->
		<label class="label">Allegati (facoltativo)</label>
		<div
			class="dropzone"
			@click="triggerFilePicker"
			@dragover="onDragOver"
			@drop="onDrop"
		>
			Aggiungi un file oppure trascina i file qui
			<input ref="fileInputRef" type="file" class="hidden-file" multiple @change="onFileInputChange" />
		</div>
		<ul class="attachments" v-if="attachments.length">
			<li v-for="(f, idx) in attachments" :key="f.name + idx" class="attachment-item">
				<span>{{ f.name }}</span>
				<button type="button" class="remove" @click="removeAttachment(idx)" aria-label="Rimuovi">×</button>
			</li>
		</ul>

		<!-- Submit -->
		<div class="actions">
			<button type="submit" class="submit">Invia</button>
		</div>
	</form>
</template>

<style scoped>
.form {
	max-width: 760px;
	margin: 24px auto;
	padding: 24px;
	border: 1px solid #e5e7eb;
	border-radius: 12px;
	background: #ffffff;
	box-shadow: 0 6px 18px rgba(0,0,0,0.06);
}
.title {
	margin: 0 0 16px;
	font-size: 24px;
}
.label {
	display: block;
	margin: 16px 0 8px;
	font-weight: 600;
}
.input {
	width: 100%;
	padding: 10px 12px;
	border: 1px solid #d1d5db;
	border-radius: 8px;
	font-size: 14px;
}

/* Dropdown */
.dropdown { position: relative; }
.dropdown-toggle {
	width: 100%;
	text-align: left;
	padding: 10px 12px;
	border: 1px solid #d1d5db;
	border-radius: 8px;
	background: #fff;
}
.dropdown-toggle .chevron { float: right; }
.dropdown-menu {
	position: absolute;
	z-index: 10;
	left: 0; right: 0;
	margin-top: 4px;
	background: #fff;
	border: 1px solid #e5e7eb;
	border-radius: 8px;
	padding: 6px;
}
.dropdown-item {
	width: 100%;
	text-align: left;
	padding: 8px 10px;
	border-radius: 6px;
}
.dropdown-item:hover { background: #f3f4f6; }

/* Editor */
.editor { border: 1px solid #e5e7eb; border-radius: 8px; }
.toolbar {
	display: flex;
	gap: 8px;
	padding: 8px;
	border-bottom: 1px solid #e5e7eb;
	background: #f9fafb;
}
.toolbar-select { padding: 6px; border: 1px solid #d1d5db; border-radius: 6px; }
.btn {
	padding: 6px 10px;
	border: 1px solid #d1d5db;
	border-radius: 6px;
	background: #fff;
}
.btn:hover { background: #f3f4f6; }
.editable {
	min-height: 160px;
	padding: 12px;
}
.editable:empty::before {
	content: 'Scrivi i dettagli della richiesta...';
	color: #9ca3af;
}

/* Dropzone */
.dropzone {
	border: 2px dashed #cbd5e1;
	border-radius: 10px;
	padding: 16px;
	text-align: center;
	color: #6b7280;
	cursor: pointer;
}
.hidden-file { display: none; }
.attachments { list-style: none; padding: 8px 0 0; margin: 0; }
.attachment-item {
	display: flex;
	justify-content: space-between;
	align-items: center;
	padding: 8px 10px;
	border: 1px solid #e5e7eb;
	border-radius: 8px;
	margin-top: 8px;
}
.remove {
	border: none;
	background: transparent;
	font-size: 18px;
	line-height: 1;
	cursor: pointer;
}

/* Actions */
.actions { margin-top: 20px; }
.submit {
	padding: 10px 16px;
	border: none;
	border-radius: 8px;
	background: #2563eb;
	color: #fff;
	font-weight: 600;
	cursor: pointer;
}
.submit:hover { background: #1d4ed8; }
</style>
