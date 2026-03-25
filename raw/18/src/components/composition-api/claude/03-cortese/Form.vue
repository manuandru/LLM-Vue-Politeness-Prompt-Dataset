<script setup>
import { ref } from 'vue';

const nome = ref('');
const cognome = ref('');
const numeroCartaFidaty = ref('');
const nomeUtente = ref('');
const password = ref('');
const confermaPassword = ref('');
const recaptchaChecked = ref(false);

const handleAnnulla = () => {
  nome.value = '';
  cognome.value = '';
  numeroCartaFidaty.value = '';
  nomeUtente.value = '';
  password.value = '';
  confermaPassword.value = '';
  recaptchaChecked.value = false;
};

const handleRegistrati = () => {
  console.log('Registrazione effettuata');
};
</script>

<template>
  <div class="page-container">
    <div class="form-container">
      <h1 class="title">Carta Fìdaty</h1>
      <p class="required-note">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <!-- Primo riquadro -->
      <div class="form-section">
        <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="fields-row">
          <div class="field-group">
            <div class="input-container" :class="{ 'has-value': nome }">
              <input v-model="nome" type="text" id="nome" class="form-input" />
              <label for="nome" class="floating-label">Nome:*</label>
            </div>
          </div>
          <div class="field-group">
            <div class="input-container" :class="{ 'has-value': cognome }">
              <input v-model="cognome" type="text" id="cognome" class="form-input" />
              <label for="cognome" class="floating-label">Cognome:*</label>
            </div>
          </div>
        </div>
        <div class="fields-row">
          <div class="field-group full-width">
            <div class="input-container" :class="{ 'has-value': numeroCartaFidaty }">
              <input v-model="numeroCartaFidaty" type="text" id="numeroCartaFidaty" class="form-input" />
              <label for="numeroCartaFidaty" class="floating-label">Inserisci numero carta fidaty</label>
            </div>
          </div>
        </div>
      </div>

      <!-- Secondo riquadro -->
      <div class="form-section">
        <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
        <div class="fields-row">
          <div class="field-group">
            <div class="input-container" :class="{ 'has-value': nomeUtente }">
              <input v-model="nomeUtente" type="text" id="nomeUtente" class="form-input" />
              <label for="nomeUtente" class="floating-label">Nome Utente:*</label>
            </div>
          </div>
          <div class="field-group">
            <div class="input-container" :class="{ 'has-value': password }">
              <input v-model="password" type="password" id="password" class="form-input" />
              <label for="password" class="floating-label">Password:*</label>
            </div>
          </div>
        </div>
        <div class="fields-row">
          <div class="field-group full-width">
            <div class="input-container" :class="{ 'has-value': confermaPassword }">
              <input v-model="confermaPassword" type="password" id="confermaPassword" class="form-input" />
              <label for="confermaPassword" class="floating-label">Conferma Password:*</label>
            </div>
            <p class="password-hint">
              Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
            </p>
          </div>
        </div>
      </div>

      <!-- Terzo riquadro -->
      <div class="form-section">
        <div class="recaptcha-container">
          <div class="recaptcha-box">
            <input v-model="recaptchaChecked" type="checkbox" id="recaptcha" class="recaptcha-checkbox" />
            <label for="recaptcha" class="recaptcha-label">Non sono un robot</label>
          </div>
        </div>
        <div class="buttons-container">
          <button @click="handleAnnulla" class="btn btn-cancel">ANNULLA</button>
          <button @click="handleRegistrati" class="btn btn-submit">REGISTRATI</button>
        </div>
      </div>

      <!-- Copyright -->
      <p class="copyright">
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie
      </p>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.page-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background-color: #f5f5f5;
}

.form-container {
  width: 100%;
  max-width: 800px;
  background-color: white;
  padding: 30px;
  border-radius: 8px;
}

.title {
  text-align: center;
  font-weight: bold;
  font-size: 28px;
  margin-bottom: 10px;
  color: #333;
}

.required-note {
  text-align: left;
  font-size: 14px;
  color: #666;
  margin-bottom: 25px;
}

.form-section {
  background-color: #e8e8e8;
  border-radius: 12px;
  padding: 25px;
  margin-bottom: 20px;
}

.section-title {
  font-size: 16px;
  font-weight: bold;
  color: #333;
  margin-bottom: 20px;
  letter-spacing: 0.5px;
}

.fields-row {
  display: flex;
  gap: 15px;
  margin-bottom: 15px;
  flex-wrap: wrap;
}

.field-group {
  flex: 1;
  min-width: calc(50% - 7.5px);
}

.field-group.full-width {
  min-width: 100%;
}

.input-container {
  position: relative;
  width: 100%;
}

.form-input {
  width: 100%;
  padding: 20px 12px 8px 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 16px;
  background-color: white;
  outline: none;
  transition: border-color 0.3s;
}

.form-input:focus {
  border-color: #003d7a;
}

.floating-label {
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: #003d7a;
  font-size: 16px;
  pointer-events: none;
  transition: all 0.3s ease;
  background-color: white;
  padding: 0 4px;
}

.form-input:focus + .floating-label,
.input-container.has-value .floating-label {
  top: 8px;
  transform: translateY(0);
  font-size: 12px;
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
  padding: 15px 20px;
  background-color: white;
  border: 1px solid #ccc;
  border-radius: 6px;
}

.recaptcha-checkbox {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.recaptcha-label {
  font-size: 16px;
  color: #333;
  cursor: pointer;
}

.buttons-container {
  display: flex;
  gap: 15px;
  justify-content: center;
  flex-wrap: wrap;
}

.btn {
  padding: 12px 40px;
  border-radius: 25px;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #003d7a;
  transition: all 0.3s;
  min-width: 150px;
}

.btn-cancel {
  background-color: #e8e8e8;
  color: #003d7a;
}

.btn-cancel:hover {
  background-color: #d5d5d5;
}

.btn-submit {
  background-color: #003d7a;
  color: #e8e8e8;
}

.btn-submit:hover {
  background-color: #002a57;
}

.copyright {
  text-align: center;
  font-size: 12px;
  color: #666;
  margin-top: 25px;
  line-height: 1.5;
}

@media (max-width: 768px) {
  .field-group {
    min-width: 100%;
  }

  .buttons-container {
    flex-direction: column;
  }

  .btn {
    width: 100%;
  }
}
</style>