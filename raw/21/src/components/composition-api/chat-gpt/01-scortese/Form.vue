<script setup>
import { ref, reactive, onMounted } from 'vue'

// Dropdown state
const needHelpOptions = [
	'Assistenza per l\'account',
	'Fatturazione',
	'Altro'
]
const needHelpOpen = ref(false)
const needHelp = ref('Assistenza per l\'account')

const accountIssueOptions = [
	'Stato dell\'account',
	'Problemi con l\'email',
	'Problemi con la password',
	'Problemi di sicurezza',
	'Problemi con il nome utente',
	'Dov\'è il mio post?'
]
const accountIssueOpen = ref(false)
const accountIssue = ref('')

// Text inputs
const email = ref('')
const subject = ref('')

// Rich text editor
const editorRef = ref(null)
const currentBlockStyle = ref('Testo normale')

function toggleDropdown(which) {
	if (which === 'need') {
		needHelpOpen.value = !needHelpOpen.value
		accountIssueOpen.value = false
	} else {
		accountIssueOpen.value = !accountIssueOpen.value
		needHelpOpen.value = false
	}
}

function selectNeedHelp(option) {
	needHelp.value = option
	needHelpOpen.value = false
}

function selectAccountIssue(option) {
	accountIssue.value = option
	accountIssueOpen.value = false
}

function applyBlockStyle(style) {
	currentBlockStyle.value = style
	const map = {
		'Testo normale': 'P',
		'Intestazione 1': 'H1',
		'Intestazione 2': 'H2',
		'Intestazione 3': 'H3'
	}
	document.execCommand('formatBlock', false, map[style] || 'P')
}

function cmdBold() {
	document.execCommand('bold')
}
function cmdItalic() {
	document.execCommand('italic')
}
function cmdBulleted() {
	document.execCommand('insertUnorderedList')
}
function cmdNumbered() {
	document.execCommand('insertOrderedList')
}
function cmdBlockquote() {
	document.execCommand('formatBlock', false, 'BLOCKQUOTE')
}
function cmdCodeBlock() {
	// Simple wrap selection in pre>code
	const selection = window.getSelection()
	if (!selection || selection.rangeCount === 0) return
	const range = selection.getRangeAt(0)
	const pre = document.createElement('pre')
	const code = document.createElement('code')
	code.appendChild(range.extractContents())
	pre.appendChild(code)
	range.insertNode(pre)
}
function cmdLink() {
	const url = prompt('Inserisci o modifica il link (URL):')
	if (url) document.execCommand('createLink', false, url)
}

function getEditorHtml() {
	return editorRef.value?.innerHTML || ''
}

// File upload
const attachments = ref([])
const fileInputRef = ref(null)

function onFileSelect(e) {
	const files = Array.from(e.target.files || [])
	addFiles(files)
	e.target.value = ''
}

function addFiles(files) {
	files.forEach(f => {
		attachments.value.push({ name: f.name, size: f.size, file: f })
	})
}

function removeFile(index) {
	attachments.value.splice(index, 1)
}

function onDrop(e) {
	e.preventDefault()
	const files = Array.from(e.dataTransfer?.files || [])
	addFiles(files)
}

function onDragOver(e) {
	e.preventDefault()
}

// Submit
function onSubmit(e) {
	e.preventDefault()
	const data = {
		titolo: 'Invia una richiesta',
		perCosaServeAssistenza: needHelp.value,
		email: email.value,
		tipoProblemiAccount: accountIssue.value,
		oggettoRichiesta: subject.value,
		dettagliRichiestaHtml: getEditorHtml(),
		allegati: attachments.value.map(a => ({ name: a.name, size: a.size }))
	}
	// Log in a readable way
	console.group('Dati inviati')
	console.log('Per cosa hai bisogno di assistenza?:', data.perCosaServeAssistenza)
	console.log('Indirizzo email:', data.email)
	console.log('Che tipo di problemi si stanno verificando con l\'account?:', data.tipoProblemiAccount)
	console.log('Oggetto della richiesta:', data.oggettoRichiesta)
	console.log('Dettagli (HTML):')
	console.log(data.dettagliRichiestaHtml)
	console.log('Allegati:', data.allegati)
	console.groupEnd()
}

onMounted(() => {
	// Ensure editor is empty initially
	if (editorRef.value) editorRef.value.innerHTML = ''
})
</script>

<template>
	<div class="container">
		<h1>Invia una richiesta</h1>
		<form @submit="onSubmit" class="form">
			<!-- Dropdown: Per cosa hai bisogno di assistenza? -->
			<div class="form-group">
				<label>Per cosa hai bisogno di assistenza?</label>
				<div class="dropdown" :class="{ open: needHelpOpen }">
					<button type="button" class="dropdown-toggle" @click="toggleDropdown('need')">
						{{ needHelp || 'Seleziona...' }}
					</button>
					<ul class="dropdown-menu" v-show="needHelpOpen">
						<li v-for="opt in needHelpOptions" :key="opt" @click="selectNeedHelp(opt)">{{ opt }}</li>
					</ul>
				</div>
			</div>

			<!-- Email -->
			<div class="form-group">
				<label for="email">Indirizzo email</label>
				<input id="email" type="email" v-model="email" placeholder="nome@esempio.com" />
			</div>

			<!-- Dropdown: tipo problemi account -->
			<div class="form-group">
				<label>Che tipo di problemi si stanno verificando con l'account?</label>
				<div class="dropdown" :class="{ open: accountIssueOpen }">
					<button type="button" class="dropdown-toggle" @click="toggleDropdown('issue')">
						{{ accountIssue || 'Seleziona...' }}
					</button>
					<ul class="dropdown-menu" v-show="accountIssueOpen">
						<li v-for="opt in accountIssueOptions" :key="opt" @click="selectAccountIssue(opt)">{{ opt }}</li>
					</ul>
				</div>
			</div>

			<!-- Subject -->
			<div class="form-group">
				<label for="subject">Oggetto della richiesta</label>
				<input id="subject" type="text" v-model="subject" placeholder="Oggetto" />
			</div>

			<!-- Rich text editor -->
			<div class="form-group">
				<label>Dettagli della richiesta</label>
				<div class="toolbar">
					<select v-model="currentBlockStyle" @change="applyBlockStyle(currentBlockStyle)">
						<option>Testo normale</option>
						<option>Intestazione 1</option>
						<option>Intestazione 2</option>
						<option>Intestazione 3</option>
					</select>
					<button type="button" @click="cmdBold" title="Grassetto"><strong>B</strong></button>
					<button type="button" @click="cmdItalic" title="Corsivo"><em>I</em></button>
					<button type="button" @click="cmdBulleted" title="Elenco puntato">• Lista</button>
					<button type="button" @click="cmdNumbered" title="Elenco numerato">1. Lista</button>
					<button type="button" @click="cmdCodeBlock" title="Blocco di codice">{ }</button>
					<button type="button" @click="cmdLink" title="Inserisci/modifica link">🔗 Link</button>
					<button type="button" @click="cmdBlockquote" title="Virgolette">“ ”</button>
				</div>
				<div class="editor" ref="editorRef" contenteditable="true" spellcheck="true"></div>
			</div>

			<!-- File upload optional -->
			<div class="form-group">
				<label>Allegati(facoltativo)</label>
				<div class="dropzone" @drop="onDrop" @dragover="onDragOver" @click="fileInputRef?.click()">
					Aggiungi un file oppure trascina i file qui
					<input ref="fileInputRef" type="file" multiple @change="onFileSelect" />
				</div>
				<div class="attachments" v-if="attachments.length">
					<div class="attachment" v-for="(a, i) in attachments" :key="a.name + i">
						<span>{{ a.name }} ({{ Math.round(a.size/1024) }} KB)</span>
						<button type="button" class="remove" @click="removeFile(i)">×</button>
					</div>
				</div>
			</div>

			<div class="actions">
				<button type="submit" class="submit">Invia</button>
			</div>
		</form>
	</div>
</template>

<style scoped>
* { box-sizing: border-box; }
.container {
	max-width: 760px;
	margin: 24px auto;
	padding: 0 16px;
	font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
}
h1 { font-size: 24px; margin-bottom: 16px; }
.form { display: flex; flex-direction: column; gap: 16px; }
.form-group { display: flex; flex-direction: column; gap: 8px; }
label { font-weight: 600; }
input[type="text"], input[type="email"] {
	padding: 10px 12px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
}

/* Dropdown */
.dropdown { position: relative; }
.dropdown-toggle {
	width: 100%;
	text-align: left;
	padding: 10px 12px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	background: #fff;
}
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
.dropdown-menu li { padding: 8px 10px; cursor: pointer; }
.dropdown-menu li:hover { background: #f6f8fa; }

/* Editor */
.toolbar { display: flex; gap: 8px; flex-wrap: wrap; }
.toolbar select, .toolbar button {
	padding: 6px 10px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	background: #fff;
}
.editor {
	min-height: 160px;
	padding: 10px 12px;
	border: 1px solid #d0d7de;
	border-radius: 6px;
	background: #fff;
}
.editor:focus { outline: 2px solid #0969da33; }

/* Dropzone */
.dropzone {
	border: 2px dashed #d0d7de;
	border-radius: 8px;
	padding: 20px;
	text-align: center;
	color: #57606a;
	position: relative;
}
.dropzone input[type="file"] {
	position: absolute;
	inset: 0;
	width: 100%;
	height: 100%;
	opacity: 0;
	cursor: pointer;
}
.attachments { display: flex; flex-direction: column; gap: 8px; margin-top: 8px; }
.attachment { display: flex; align-items: center; justify-content: space-between; padding: 8px 10px; border: 1px solid #d0d7de; border-radius: 6px; }
.attachment .remove { border: none; background: transparent; font-size: 18px; cursor: pointer; }

.actions { display: flex; justify-content: flex-end; }
.submit {
	padding: 10px 16px;
	border: 1px solid #0969da;
	background: #0969da;
	color: #fff;
	border-radius: 6px;
	cursor: pointer;
}
.submit:hover { background: #0757b3; border-color: #0757b3; }
</style>
