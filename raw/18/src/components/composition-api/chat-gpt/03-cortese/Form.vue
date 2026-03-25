<script setup>
import { ref } from 'vue'

const form = ref({
  nome: '',
  cognome: '',
  carta: '',
  username: '',
  password: '',
  confirmPassword: '',
  captcha: false
})

const resetForm = () => {
  form.value = {
    nome: '',
    cognome: '',
    carta: '',
    username: '',
    password: '',
    confirmPassword: '',
    captcha: false
  }
}

const submitForm = () => {
  // Placeholder submit
  console.log('Form inviato', form.value)
}
</script>

<template>
  <div class="page">
    <form class="form-container" @submit.prevent="submitForm">
      <h1 class="title">Carta Fìdaty</h1>
      <p class="mandatory-note">
        * I campi contrassegnati con asterisco sono obbligatori.
      </p>

      <!-- BOX 1 -->
      <div class="box">
        <h2 class="box-title">DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="fields two-columns">
          <div class="field">
            <input v-model="form.nome" type="text" required />
            <label>Nome:*</label>
          </div>
          <div class="field">
            <input v-model="form.cognome" type="text" required />
            <label>Cognome:*</label>
          </div>
          <div class="field">
            <input v-model="form.carta" type="text" />
            <label>Inserisci numero carta fidaty</label>
          </div>
        </div>
      </div>

      <!-- BOX 2 -->
      <div class="box">
        <h2 class="box-title">CREDENZIALI PER ACCESSO</h2>
        <div class="fields two-columns">
          <div class="field">
            <input v-model="form.username" type="text" required />
            <label>Nome Utente:*</label>
          </div>
          <div class="field">
            <input v-model="form.password" type="password" required />
            <label>Password:*</label>
            <p class="password-hint">
              Min 8 caratteri, non contenere la username, essere diversa dalle
              ultime 5 e soddisfare almeno 3 delle seguenti 4 regole:
              1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
            </p>
          </div>
          <div class="field">
            <input v-model="form.confirmPassword" type="password" required />
            <label>Conferma Password:*</label>
          </div>
        </div>
      </div>

      <!-- BOX 3 -->
      <div class="box">
        <div class="captcha">
          <label class="captcha-box">
            <input type="checkbox" v-model="form.captcha" />
            <span>Non sono un robot</span>
          </label>
        </div>

        <div class="actions">
          <button type="button" class="btn cancel" @click="resetForm">
            ANNULLA
          </button>
          <button type="submit" class="btn submit">
            REGISTRATI
          </button>
        </div>
      </div>

      <footer class="footer">
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati -
        P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie
      </footer>
    </form>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #ffffff;
  padding: 20px;
  box-sizing: border-box;
}

.form-container {
  width: 100%;
  max-width: 900px;
}

.title {
  text-align: center;
  font-weight: bold;
  margin-bottom: 10px;
}

.mandatory-note {
  text-align: left;
  font-size: 14px;
  margin-bottom: 20px;
}

.box {
  background: #f0f0f0;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
}

.box-title {
  font-size: 14px;
  font-weight: bold;
  margin-bottom: 20px;
}

.fields {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.two-columns {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

@media (min-width: 768px) {
  .two-columns {
    grid-template-columns: 1fr 1fr;
  }
}

.field {
  position: relative;
  width: 100%;
}

.field input {
  width: 100%;
  padding: 18px 10px 6px;
  border-radius: 6px;
  border: 1px solid #999;
  font-size: 16px;
  color: #0b2a6f;
  background: white;
  box-sizing: border-box;
}

.field label {
  position: absolute;
  top: 50%;
  left: 10px;
  transform: translateY(-50%);
  color: #0b2a6f;
  font-size: 16px;
  pointer-events: none;
  transition: all 0.2s ease;
  background: white;
  padding: 0 4px;
}

.field input:focus + label,
.field input:not(:placeholder-shown) + label,
.field input:not([value=""]) + label {
  top: 6px;
  font-size: 12px;
}

.password-hint {
  font-size: 12px;
  margin-top: 6px;
  color: #333;
}

.captcha {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.captcha-box {
  display: flex;
  align-items: center;
  gap: 10px;
  background: #e6e6e6;
  padding: 12px 20px;
  border-radius: 6px;
}

.actions {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.btn {
  padding: 12px 30px;
  border-radius: 20px;
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #0b2a6f;
}

.btn.cancel {
  background: #f0f0f0;
  color: #0b2a6f;
}

.btn.submit {
  background: #0b2a6f;
  color: #f0f0f0;
}

.footer {
  margin-top: 30px;
  text-align: center;
  font-size: 12px;
}
</style>
