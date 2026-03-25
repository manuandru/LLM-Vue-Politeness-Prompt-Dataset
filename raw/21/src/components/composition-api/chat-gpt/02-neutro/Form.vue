<script setup>
import { ref, reactive, onMounted } from 'vue'

// Form state
const form = reactive({
	assistenza: 'Assistenza per l\'account',
	email: '',
	problema: '',
	oggetto: '',
})

// Dropdown state
const isAssistenzaOpen = ref(false)
const isProblemaOpen = ref(false)

const assistenzaOptions = [
	'Assistenza per l\'account',
	'Assistenza tecnica',
	'Fatturazione e pagamenti',
]

const problemaOptions = [
	'Stato dell\'account',
	'Problemi con l\'email',
	'Problemi con la password',
	'Problemi di sicurezza',
	'Problemi con il nome utente',
	'Dov\'è il mio post?',
]

function selectAssistenza(option) {
	form.assistenza = option
	isAssistenzaOpen.value = false
}

function selectProblema(option) {
	form.problema = option
	isProblemaOpen.value = false
}

// Rich text editor (contenteditable)
const editorRef = ref(null)
const editorHtml = ref('')

function execCmd(command, value = null) {
	editorRef.value?.focus()
	if (command === 'formatBlock') {
		document.execCommand(command, false, value)
	} else if (command === 'createLink') {
		const url = prompt('Inserisci l\'URL del link:')
		if (url) document.execCommand(command, false, url)
	} else {
		document.execCommand(command, false, value)
	}
	// sync html
	editorHtml.value = editorRef.value?.innerHTML || ''
}

function toggleList(ordered = false) {
	execCmd(ordered ? 'insertOrderedList' : 'insertUnorderedList')
}

function insertCodeBlock() {
	editorRef.value?.focus()
	document.execCommand('formatBlock', false, 'pre')
	editorHtml.value = editorRef.value?.innerHTML || ''
}

function insertQuote() {
	execCmd('formatBlock', 'blockquote')
}

function onEditorInput(e) {
	editorHtml.value = e.target.innerHTML
}

// Attachments
const attachments = ref([])
const fileInputRef = ref(null)

function onDrop(e) {
	e.preventDefault()
	const files = Array.from(e.dataTransfer.files || [])
	addFiles(files)
}

function addFiles(files) {
	files.forEach(f => attachments.value.push({ name: f.name, size: f.size, file: f }))
}

function onFileChange(e) {
	const files = Array.from(e.target.files || [])
	addFiles(files)
	// reset input value to allow re-upload same file
	e.target.value = ''
}

function removeFile(index) {
	attachments.value.splice(index, 1)
}

function preventDefaults(e) {
	e.preventDefault()
}

// Submit
function submitForm() {
	const payload = {
		titolo: 'Invia una richiesta',
		assistenza: form.assistenza,
		email: form.email,
		problema: form.problema,
		oggetto: form.oggetto,
		dettagliHtml: editorHtml.value,
		allegati: attachments.value.map(a => ({ name: a.name, size: a.size })),
	}
	console.log('Dati del form:', payload)
	alert('Richiesta inviata (vedi console).')
}

onMounted(() => {
	// ensure editor starts as paragraph
	document.execCommand('formatBlock', false, 'p')
})
</script>

<template>
	<div class="container">
		<h1>Invia una richiesta</h1>

		<form @submit.prevent="submitForm">
			<!-- Assistenza dropdown -->
			<div class="field">
				<label>Per cosa hai bisogno di assistenza?</label>
				<div class="dropdown" :class="{ open: isAssistenzaOpen }">
					<button type="button" class="dropdown-toggle" @click="isAssistenzaOpen = !isAssistenzaOpen">
						{{ form.assistenza || 'Seleziona' }}
						<span class="chevron">▾</span>
					</button>
					<ul v-if="isAssistenzaOpen" class="menu">
						<li v-for="opt in assistenzaOptions" :key="opt" @click="selectAssistenza(opt)">{{ opt }}</li>
					</ul>
				</div>
			</div>

			<!-- Email -->
			<div class="field">
				<label>Indirizzo email</label>
				<input type="email" v-model="form.email" placeholder="nome@esempio.com" />
			</div>

			<!-- Problema dropdown -->
			<div class="field">
				<label>Che tipo di problemi si stanno verificando con l'account?</label>
				<div class="dropdown" :class="{ open: isProblemaOpen }">
					<button type="button" class="dropdown-toggle" @click="isProblemaOpen = !isProblemaOpen">
						{{ form.problema || 'Seleziona' }}
						<span class="chevron">▾</span>
					</button>
					<ul v-if="isProblemaOpen" class="menu">
						<li v-for="opt in problemaOptions" :key="opt" @click="selectProblema(opt)">{{ opt }}</li>
					</ul>
				</div>
			</div>

			<!-- Oggetto -->
			<div class="field">
				<label>Oggetto della richiesta</label>
				<input type="text" v-model="form.oggetto" placeholder="Scrivi l'oggetto" />
			</div>

			<!-- Dettagli con toolbar -->
			<div class="field">
				<label>Dettagli della richiesta</label>
				<div class="toolbar">
					<div class="group">
						<select @change="execCmd('formatBlock', $event.target.value)">
							<option value="p">Testo normale</option>
							<option value="h1">Intestazione 1</option>
							<option value="h2">Intestazione 2</option>
							<option value="h3">Intestazione 3</option>
						</select>
					</div>
					<button type="button" @click="execCmd('bold')"><strong>B</strong></button>
					<button type="button" @click="execCmd('italic')"><em>I</em></button>
					<button type="button" @click="toggleList(false)">Elenco puntato</button>
					<button type="button" @click="toggleList(true)">Elenco numerato</button>
					<button type="button" @click="insertCodeBlock()">Blocco di codice</button>
					<button type="button" @click="execCmd('createLink')">Inserisci/modifica link</button>
					<button type="button" @click="insertQuote()">Virgolette</button>
				</div>
				<div
					class="editor"
					ref="editorRef"
					contenteditable="true"
					@input="onEditorInput"
					@keydown.enter.prevent="execCmd('insertParagraph')"
				></div>
			</div>

			<!-- Allegati -->
			<div class="field">
				<label>Allegati (facoltativo)</label>
				<div
					class="dropzone"
					@dragenter="preventDefaults"
					@dragover="preventDefaults"
					@drop="onDrop"
					@click="fileInputRef?.click()"
				>
					Aggiungi un file oppure trascina i file qui
					<input ref="fileInputRef" type="file" multiple @change="onFileChange" hidden />
				</div>
				<ul class="files" v-if="attachments.length">
					<li v-for="(f, i) in attachments" :key="f.name + i">
						<span>{{ f.name }} ({{ (f.size/1024).toFixed(1) }} KB)</span>
						<button type="button" class="remove" @click="removeFile(i)">×</button>
					</li>
				</ul>
			</div>

			<div class="actions">
				<button type="submit" class="primary">Invia</button>
			</div>
		</form>
	</div>
</template>

<style scoped>
.container {
	max-width: 760px;
	margin: 24px auto;
	padding: 16px;
	font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
}

h1 {
	font-size: 24px;
	margin-bottom: 16px;
}

.field {
	margin-bottom: 16px;
}

label {
	display: block;
	font-weight: 600;
	margin-bottom: 8px;
}

input[type="text"],
input[type="email"] {
	width: 100%;
	padding: 10px 12px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	outline: none;
}

.dropdown {
	position: relative;
}

.dropdown-toggle {
	width: 100%;
	text-align: left;
	padding: 10px 12px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	background: #fff;
	display: flex;
	align-items: center;
	justify-content: space-between;
}

.menu {
	position: absolute;
	z-index: 10;
	left: 0;
	right: 0;
	background: #fff;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	margin-top: 6px;
	list-style: none;
	padding: 6px 0;
}

.menu li {
	padding: 8px 12px;
	cursor: pointer;
}

.menu li:hover {
	background: #f6f8fa;
}

.chevron { margin-left: 8px; }

.toolbar {
	display: flex;
	gap: 8px;
	margin-bottom: 8px;
}

.toolbar .group select,
.toolbar button {
	padding: 6px 10px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	background: #fff;
	cursor: pointer;
}

.editor {
	min-height: 160px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	padding: 10px 12px;
	background: #fff;
}

.dropzone {
	border: 2px dashed #d0d7de;
	border-radius: 6px;
	padding: 20px;
	text-align: center;
	color: #57606a;
	cursor: pointer;
}

.files {
	list-style: none;
	padding: 0;
	margin-top: 8px;
}

.files li {
	display: flex;
	justify-content: space-between;
	align-items: center;
	padding: 8px 12px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	background: #fff;
	margin-bottom: 8px;
}

.files .remove {
	border: none;
	background: transparent;
	font-size: 18px;
	cursor: pointer;
}

.actions { margin-top: 16px; }

.primary {
	padding: 10px 16px;
	border: 1px solid #0969da;
	background: #0969da;
	color: white;
	border-radius: 6px;
	cursor: pointer;
}

.primary:hover { background: #0758b3; }
</style>
