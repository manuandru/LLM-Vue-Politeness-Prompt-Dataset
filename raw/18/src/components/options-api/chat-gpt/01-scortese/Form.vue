<script setup>
import { ref } from 'vue'

const form = ref({
  nome: '',
  cognome: '',
  carta: '',
  username: '',
  password: '',
  conferma: '',
  robot: false
})
</script>

<template>
  <div class="page">
    <form class="form">
      <h1>Carta Fìdaty</h1>
      <p class="note">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <!-- DATI CARTA -->
      <div class="box">
        <h2>DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="row">
          <div class="field half">
            <input v-model="form.nome" type="text" required />
            <label :class="{ active: form.nome }">Nome:*</label>
          </div>
          <div class="field half">
            <input v-model="form.cognome" type="text" required />
            <label :class="{ active: form.cognome }">Cognome:*</label>
          </div>
        </div>
        <div class="row">
          <div class="field half">
            <input v-model="form.carta" type="text" />
            <label :class="{ active: form.carta }">Inserisci numero carta fidaty</label>
          </div>
        </div>
      </div>

      <!-- CREDENZIALI -->
      <div class="box">
        <h2>CREDENZIALI PER ACCESSO</h2>
        <div class="row">
          <div class="field half">
            <input v-model="form.username" type="text" required />
            <label :class="{ active: form.username }">Nome Utente:*</label>
          </div>
          <div class="field half">
            <input v-model="form.password" type="password" required />
            <label :class="{ active: form.password }">Password:*</label>
            <small>
              Min 8 caratteri, non contenere la username, essere diversa dalle
              ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola,
              1 minuscola, 1 numero, 1 carattere speciale
            </small>
          </div>
        </div>
        <div class="row">
          <div class="field half">
            <input v-model="form.conferma" type="password" required />
            <label :class="{ active: form.conferma }">Conferma Password:*</label>
          </div>
        </div>
      </div>

      <!-- RECAPTCHA -->
      <div class="box center">
        <label class="captcha">
          <input type="checkbox" v-model="form.robot" />
          <span>Non sono un robot</span>
        </label>
        <div class="buttons">
          <button type="button" class="cancel">ANNULLA</button>
          <button type="submit" class="submit">REGISTRATI</button>
        </div>
      </div>

      <footer>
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
  background: #fff;
  padding: 20px;
}

.form {
  width: 100%;
  max-width: 900px;
}

h1 {
  text-align: center;
  font-weight: bold;
  margin-bottom: 5px;
}

.note {
  text-align: left;
  font-size: 14px;
  margin-bottom: 20px;
}

.box {
  background: #eee;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
}

.box.center {
  text-align: center;
}

h2 {
  margin-bottom: 20px;
  font-size: 16px;
}

.row {
  display: flex;
  flex-wrap: wrap;
}

.field {
  position: relative;
  margin-bottom: 20px;
  width: 100%;
}

.field.half {
  width: 50%;
  padding-right: 10px;
}

.field input {
  width: 100%;
  padding: 16px 10px 6px;
  border-radius: 6px;
  border: 1px solid #aaa;
  text-align: center;
  font-size: 16px;
}

.field label {
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  color: #0b2a5b;
  font-size: 16px;
  transition: all 0.2s;
  pointer-events: none;
}

.field label.active {
  top: 6px;
  font-size: 12px;
}

.field small {
  display: block;
  font-size: 12px;
  margin-top: 5px;
}

.captcha {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 20px;
}

button {
  padding: 10px 30px;
  border-radius: 20px;
  font-weight: bold;
  cursor: pointer;
}

button.cancel {
  background: #eee;
  border: 2px solid #0b2a5b;
  color: #0b2a5b;
}

button.submit {
  background: #0b2a5b;
  border: none;
  color: #eee;
}

footer {
  margin-top: 30px;
  text-align: center;
  font-size: 13px;
}

@media (max-width: 768px) {
  .field.half {
    width: 100%;
    padding-right: 0;
  }
}
</style>
