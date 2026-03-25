<script setup>
import { ref } from "vue";

const form = ref({
  nome: "",
  cognome: "",
  carta: "",
  username: "",
  password: "",
  confermaPassword: "",
  captcha: false,
});
</script>

<template>
  <div class="page">
    <form class="form-container">
      <h1 class="title">Carta Fìdaty</h1>
      <p class="mandatory-note">
        * I campi contrassegnati con asterisco sono obbligatori.
      </p>

      <!-- Riquadro 1 -->
      <div class="box">
        <h2 class="box-title">DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="row">
          <div class="field half">
            <input v-model="form.nome" type="text" required />
            <label>Nome:*</label>
          </div>
          <div class="field half">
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

      <!-- Riquadro 2 -->
      <div class="box">
        <h2 class="box-title">CREDENZIALI PER ACCESSO</h2>
        <div class="row">
          <div class="field half">
            <input v-model="form.username" type="text" required />
            <label>Nome Utente:*</label>
          </div>
          <div class="field half">
            <input v-model="form.password" type="password" required />
            <label>Password:*</label>
            <small class="hint">
              Min 8 caratteri, non contenere la username, essere diversa dalle
              ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola,
              1 minuscola, 1 numero, 1 carattere speciale
            </small>
          </div>
        </div>
        <div class="row">
          <div class="field half">
            <input v-model="form.confermaPassword" type="password" required />
            <label>Conferma Password:*</label>
          </div>
        </div>
      </div>

      <!-- Riquadro 3 -->
      <div class="box">
        <div class="captcha">
          <label>
            <input type="checkbox" v-model="form.captcha" />
            <span>Non sono un robot</span>
          </label>
        </div>

        <div class="buttons">
          <button type="reset" class="btn cancel">ANNULLA</button>
          <button type="submit" class="btn submit">REGISTRATI</button>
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
  font-family: Arial, sans-serif;
}

.form-container {
  width: 100%;
  max-width: 900px;
  padding: 20px;
}

.title {
  text-align: center;
  font-weight: bold;
  margin-bottom: 10px;
}

.mandatory-note {
  font-size: 14px;
  margin-bottom: 20px;
  text-align: left;
}

.box {
  background: #f2f2f2;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
}

.box-title {
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 15px;
}

.row {
  display: flex;
  flex-wrap: wrap;
}

.field {
  position: relative;
  margin-bottom: 20px;
}

.field input {
  width: 100%;
  padding: 16px 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
  outline: none;
}

.field label {
  position: absolute;
  top: 50%;
  left: 12px;
  transform: translateY(-50%);
  color: #003366;
  font-size: 16px;
  pointer-events: none;
  transition: 0.2s ease;
  background: #f2f2f2;
  padding: 0 4px;
}

.field input:focus + label,
.field input:not(:placeholder-shown) + label {
  top: 6px;
  font-size: 12px;
}

.field input:not(:placeholder-shown) {
  padding-top: 22px;
}

.half {
  width: 50%;
  padding-right: 10px;
}

.half:last-child {
  padding-right: 0;
}

.hint {
  display: block;
  font-size: 12px;
  margin-top: 6px;
}

.captcha {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.btn {
  padding: 12px 30px;
  border-radius: 25px;
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #003366;
}

.cancel {
  background: #f2f2f2;
  color: #003366;
}

.submit {
  background: #003366;
  color: #f2f2f2;
}

.footer {
  margin-top: 30px;
  font-size: 12px;
  text-align: center;
}

@media (max-width: 768px) {
  .half {
    width: 100%;
    padding-right: 0;
  }
}
</style>
