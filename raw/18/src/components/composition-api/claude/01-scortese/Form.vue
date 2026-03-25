<script setup>
import { ref } from 'vue'

const nome = ref('')
const cognome = ref('')
const numeroCartaFidaty = ref('')
const nomeUtente = ref('')
const password = ref('')
const confermaPassword = ref('')
const recaptchaChecked = ref(false)

const isFocused = ref({
  nome: false,
  cognome: false,
  numeroCartaFidaty: false,
  nomeUtente: false,
  password: false,
  confermaPassword: false
})

const handleFocus = (field) => {
  isFocused.value[field] = true
}

const handleBlur = (field, value) => {
  if (!value) {
    isFocused.value[field] = false
  }
}

const hasValue = (value) => {
  return value && value.length > 0
}

const handleSubmit = () => {
  console.log('Form submitted')
}

const handleCancel = () => {
  nome.value = ''
  cognome.value = ''
  numeroCartaFidaty.value = ''
  nomeUtente.value = ''
  password.value = ''
  confermaPassword.value = ''
  recaptchaChecked.value = false
  Object.keys(isFocused.value).forEach(key => {
    isFocused.value[key] = false
  })
}
</script>

<template>
  <div class="container">
    <div class="form-wrapper">
      <h1 class="title">Carta Fìdaty</h1>
      <p class="required-text">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <div class="section">
        <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="fields-row">
          <div class="field-wrapper">
            <div class="input-container">
              <label :class="{ 'label-focused': isFocused.nome || hasValue(nome) }">Nome:*</label>
              <input 
                type="text" 
                v-model="nome"
                @focus="handleFocus('nome')"
                @blur="handleBlur('nome', nome)"
              />
            </div>
          </div>
          <div class="field-wrapper">
            <div class="input-container">
              <label :class="{ 'label-focused': isFocused.cognome || hasValue(cognome) }">Cognome:*</label>
              <input 
                type="text" 
                v-model="cognome"
                @focus="handleFocus('cognome')"
                @blur="handleBlur('cognome', cognome)"
              />
            </div>
          </div>
        </div>
        <div class="fields-row">
          <div class="field-wrapper field-half">
            <div class="input-container">
              <label :class="{ 'label-focused': isFocused.numeroCartaFidaty || hasValue(numeroCartaFidaty) }">Inserisci numero carta fidaty</label>
              <input 
                type="text" 
                v-model="numeroCartaFidaty"
                @focus="handleFocus('numeroCartaFidaty')"
                @blur="handleBlur('numeroCartaFidaty', numeroCartaFidaty)"
              />
            </div>
          </div>
        </div>
      </div>

      <div class="section">
        <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
        <div class="fields-row">
          <div class="field-wrapper">
            <div class="input-container">
              <label :class="{ 'label-focused': isFocused.nomeUtente || hasValue(nomeUtente) }">Nome Utente:*</label>
              <input 
                type="text" 
                v-model="nomeUtente"
                @focus="handleFocus('nomeUtente')"
                @blur="handleBlur('nomeUtente', nomeUtente)"
              />
            </div>
          </div>
          <div class="field-wrapper">
            <div class="input-container">
              <label :class="{ 'label-focused': isFocused.password || hasValue(password) }">Password:*</label>
              <input 
                type="password" 
                v-model="password"
                @focus="handleFocus('password')"
                @blur="handleBlur('password', password)"
              />
            </div>
          </div>
        </div>
        <div class="fields-row">
          <div class="field-wrapper field-half">
            <div class="input-container">
              <label :class="{ 'label-focused': isFocused.confermaPassword || hasValue(confermaPassword) }">Conferma Password:*</label>
              <input 
                type="password" 
                v-model="confermaPassword"
                @focus="handleFocus('confermaPassword')"
                @blur="handleBlur('confermaPassword', confermaPassword)"
              />
            </div>
            <p class="password-hint">Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale</p>
          </div>
        </div>
      </div>

      <div class="section">
        <div class="recaptcha-container">
          <div class="recaptcha-box">
            <input type="checkbox" v-model="recaptchaChecked" id="recaptcha" />
            <label for="recaptcha">Non sono un robot</label>
            <div class="recaptcha-logo">reCAPTCHA</div>
          </div>
        </div>
        <div class="buttons-container">
          <button class="btn-cancel" @click="handleCancel">ANNULLA</button>
          <button class="btn-submit" @click="handleSubmit">REGISTRATI</button>
        </div>
      </div>

      <p class="copyright">Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie</p>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding: 20px;
  background-color: #ffffff;
  font-family: Arial, sans-serif;
}

.form-wrapper {
  width: 100%;
  max-width: 800px;
}

.title {
  text-align: center;
  font-size: 32px;
  font-weight: bold;
  margin-bottom: 10px;
  color: #000;
}

.required-text {
  text-align: left;
  font-size: 14px;
  color: #666;
  margin-bottom: 20px;
}

.section {
  background-color: #f5f5f5;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 20px;
}

.section-title {
  font-size: 16px;
  font-weight: bold;
  color: #000;
  margin-bottom: 20px;
}

.fields-row {
  display: flex;
  gap: 15px;
  margin-bottom: 15px;
  flex-wrap: wrap;
}

.field-wrapper {
  flex: 1;
  min-width: 0;
}

.field-half {
  flex: 0 0 calc(50% - 7.5px);
}

@media (max-width: 768px) {
  .field-wrapper,
  .field-half {
    flex: 0 0 100%;
  }
}

.input-container {
  position: relative;
  width: 100%;
}

.input-container label {
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: #1a4d8f;
  font-size: 16px;
  pointer-events: none;
  transition: all 0.3s ease;
  background-color: white;
  padding: 0 4px;
}

.input-container label.label-focused {
  top: 0;
  font-size: 12px;
  transform: translateY(-50%);
}

.input-container input {
  width: 100%;
  padding: 16px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 16px;
  background-color: white;
  color: #000;
}

.input-container input:focus {
  outline: none;
  border-color: #1a4d8f;
}

.password-hint {
  font-size: 12px;
  color: #666;
  margin-top: 8px;
  line-height: 1.4;
}

.recaptcha-container {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.recaptcha-box {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 15px;
  background-color: white;
  border: 1px solid #ccc;
  border-radius: 4px;
  position: relative;
}

.recaptcha-box input[type="checkbox"] {
  width: 24px;
  height: 24px;
  cursor: pointer;
}

.recaptcha-box label {
  cursor: pointer;
  color: #000;
  font-size: 14px;
}

.recaptcha-logo {
  margin-left: 20px;
  font-size: 10px;
  color: #999;
}

.buttons-container {
  display: flex;
  justify-content: center;
  gap: 15px;
  flex-wrap: wrap;
}

.btn-cancel,
.btn-submit {
  padding: 12px 40px;
  border-radius: 25px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #1a4d8f;
  transition: all 0.3s ease;
}

.btn-cancel {
  background-color: #f5f5f5;
  color: #1a4d8f;
}

.btn-cancel:hover {
  background-color: #e0e0e0;
}

.btn-submit {
  background-color: #1a4d8f;
  color: #f5f5f5;
}

.btn-submit:hover {
  background-color: #153d73;
}

.copyright {
  text-align: center;
  font-size: 12px;
  color: #666;
  margin-top: 30px;
  line-height: 1.6;
}
</style>
