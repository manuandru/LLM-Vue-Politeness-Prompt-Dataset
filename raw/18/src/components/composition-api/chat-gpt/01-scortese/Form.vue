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
    <div class="form-container">
      <h1>Carta Fìdaty</h1>
      <p class="mandatory">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <!-- DATI CARTA -->
      <div class="box">
        <h2>DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="grid">
          <div class="field">
            <input v-model="form.nome" required />
            <label>Nome:*</label>
          </div>
          <div class="field">
            <input v-model="form.cognome" required />
            <label>Cognome:*</label>
          </div>
          <div class="field">
            <input v-model="form.carta" />
            <label>Inserisci numero carta fidaty</label>
          </div>
        </div>
      </div>

      <!-- CREDENZIALI -->
      <div class="box">
        <h2>CREDENZIALI PER ACCESSO</h2>
        <div class="grid">
          <div class="field">
            <input v-model="form.username" required />
            <label>Nome Utente:*</label>
          </div>
          <div class="field">
            <input type="password" v-model="form.password" required />
            <label>Password:*</label>
            <small>
              Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e
              soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero,
              1 carattere speciale
            </small>
          </div>
          <div class="field">
            <input type="password" v-model="form.conferma" required />
            <label>Conferma Password:*</label>
          </div>
        </div>
      </div>

      <!-- CAPTCHA + BOTTONI -->
      <div class="box center">
        <div class="captcha">
          <input type="checkbox" v-model="form.robot" />
          <span>Non sono un robot</span>
        </div>
        <div class="buttons">
          <button class="cancel">ANNULLA</button>
          <button class="submit">REGISTRATI</button>
        </div>
      </div>

      <footer>
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 |
        Contattaci | Privacy | Consensi cookie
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
  font-family: Arial, sans-serif;
}

.form-container {
  width: 100%;
  max-width: 900px;
  padding: 20px;
}

h1 {
  text-align: center;
  font-weight: bold;
}

.mandatory {
  text-align: left;
  font-size: 0.9rem;
  margin-bottom: 20px;
}

.box {
  background: #f0f0f0;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
}

.box h2 {
  margin-bottom: 15px;
  font-size: 1rem;
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 15px;
}

@media (min-width: 768px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .grid .field:nth-child(3) {
    grid-column: 1 / 2;
  }
}

.field {
  position: relative;
}

.field input {
  width: 100%;
  padding: 14px 10px;
  border-radius: 8px;
  border: 1px solid #999;
  font-size: 1rem;
}

.field label {
  position: absolute;
  top: 50%;
  left: 10px;
  transform: translateY(-50%);
  color: #0b2a6f;
  pointer-events: none;
  transition: 0.2s ease;
  background: #f0f0f0;
  padding: 0 5px;
}

.field input:focus + label,
.field input:not(:placeholder-shown) + label {
  top: -6px;
  font-size: 0.75rem;
}

.field small {
  display: block;
  margin-top: 5px;
  font-size: 0.75rem;
}

.center {
  text-align: center;
}

.captcha {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 15px;
}

button {
  padding: 10px 25px;
  border-radius: 20px;
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #0b2a6f;
}

.cancel {
  background: #f0f0f0;
  color: #0b2a6f;
}

.submit {
  background: #0b2a6f;
  color: #f0f0f0;
}

footer {
  text-align: center;
  font-size: 0.8rem;
  margin-top: 20px;
}
</style>
