<script setup>
import { ref } from "vue";

const form = ref({
  nome: "",
  cognome: "",
  carta: "",
  username: "",
  password: "",
  confermaPassword: "",
});
</script>

<template>
  <div class="page">
    <div class="form-wrapper">
      <h1>Carta Fìdaty</h1>
      <p class="mandatory">
        * I campi contrassegnati con asterisco sono obbligatori.
      </p>

      <!-- DATI CARTA -->
      <div class="box">
        <h2>DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="row">
          <div class="field">
            <input v-model="form.nome" type="text" required />
            <label>Nome:*</label>
          </div>
          <div class="field">
            <input v-model="form.cognome" type="text" required />
            <label>Cognome:*</label>
          </div>
        </div>
        <div class="row">
          <div class="field half">
            <input v-model="form.carta" type="text" />
            <label>Inserisci numero carta fidaty</label>
          </div>
        </div>
      </div>

      <!-- CREDENZIALI -->
      <div class="box">
        <h2>CREDENZIALI PER ACCESSO</h2>
        <div class="row">
          <div class="field">
            <input v-model="form.username" type="text" required />
            <label>Nome Utente:*</label>
          </div>
          <div class="field">
            <input v-model="form.password" type="password" required />
            <label>Password:*</label>
          </div>
        </div>
        <div class="row">
          <div class="field half">
            <input v-model="form.confermaPassword" type="password" required />
            <label>Conferma Password:*</label>
          </div>
        </div>
        <p class="password-hint">
          Min 8 caratteri, non contenere la username, essere diversa dalle ultime
          5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1
          minuscola, 1 numero, 1 carattere speciale
        </p>
      </div>

      <!-- CAPTCHA & BUTTONS -->
      <div class="box center">
        <div class="captcha">
          <input type="checkbox" />
          <span>Non sono un robot</span>
        </div>
        <div class="buttons">
          <button class="btn cancel">ANNULLA</button>
          <button class="btn submit">REGISTRATI</button>
        </div>
      </div>

      <footer>
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva:
        04916380159 | Contattaci | Privacy | Consensi cookie
      </footer>
    </div>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #ffffff;
}

.form-wrapper {
  width: 100%;
  max-width: 900px;
  padding: 20px;
}

h1 {
  text-align: center;
  font-weight: bold;
}

.mandatory {
  font-size: 14px;
  margin-bottom: 20px;
}

.box {
  background: #f0f0f0;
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
  gap: 20px;
}

.field {
  position: relative;
  flex: 1;
  min-width: 250px;
}

.field.half {
  max-width: calc(50% - 10px);
}

.field input {
  width: 100%;
  padding: 14px 10px;
  border-radius: 6px;
  border: 1px solid #aaa;
  outline: none;
  font-size: 16px;
}

.field label {
  position: absolute;
  top: 50%;
  left: 10px;
  transform: translateY(-50%);
  color: #0a2a66;
  pointer-events: none;
  transition: 0.2s ease;
}

.field input:focus + label,
.field input:not(:placeholder-shown) + label,
.field input:not([value=""]) + label {
  top: 6px;
  font-size: 12px;
}

.password-hint {
  font-size: 13px;
  margin-top: 10px;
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

.btn {
  padding: 10px 30px;
  border-radius: 20px;
  border: 2px solid #0a2a66;
  font-weight: bold;
  cursor: pointer;
}

.cancel {
  background: #f0f0f0;
  color: #0a2a66;
}

.submit {
  background: #0a2a66;
  color: #f0f0f0;
}

footer {
  margin-top: 20px;
  text-align: center;
  font-size: 13px;
}

@media (max-width: 768px) {
  .row {
    flex-direction: column;
  }

  .field.half {
    max-width: 100%;
  }
}
</style>
