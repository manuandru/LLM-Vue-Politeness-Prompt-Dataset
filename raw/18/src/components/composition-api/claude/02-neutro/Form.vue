<script setup>
import { ref } from 'vue';

const nome = ref('');
const cognome = ref('');
const numeroCartaFidaty = ref('');
const nomeUtente = ref('');
const password = ref('');
const confermaPassword = ref('');
const recaptcha = ref(false);

const handleAnnulla = () => {
  nome.value = '';
  cognome.value = '';
  numeroCartaFidaty.value = '';
  nomeUtente.value = '';
  password.value = '';
  confermaPassword.value = '';
  recaptcha.value = false;
};

const handleRegistrati = () => {
  console.log('Form submitted', {
    nome: nome.value,
    cognome: cognome.value,
    numeroCartaFidaty: numeroCartaFidaty.value,
    nomeUtente: nomeUtente.value,
    password: password.value,
    confermaPassword: confermaPassword.value,
    recaptcha: recaptcha.value
  });
};
</script>

<template>
  <div class="container">
    <div class="form-wrapper">
      <h1 class="title">Carta Fìdaty</h1>
      <p class="required-note">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <div class="section">
        <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="fields-row">
          <div class="field-wrapper">
            <input
              v-model="nome"
              type="text"
              id="nome"
              class="input-field"
              placeholder=" "
            />
            <label for="nome" class="floating-label">Nome:*</label>
          </div>
          <div class="field-wrapper">
            <input
              v-model="cognome"
              type="text"
              id="cognome"
              class="input-field"
              placeholder=" "
            />
            <label for="cognome" class="floating-label">Cognome:*</label>
          </div>
        </div>
        <div class="fields-row">
          <div class="field-wrapper field-full">
            <input
              v-model="numeroCartaFidaty"
              type="text"
              id="numeroCartaFidaty"
              class="input-field"
              placeholder=" "
            />
            <label for="numeroCartaFidaty" class="floating-label">Inserisci numero carta fidaty</label>
          </div>
        </div>
      </div>

      <div class="section">
        <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
        <div class="fields-row">
          <div class="field-wrapper">
            <input
              v-model="nomeUtente"
              type="text"
              id="nomeUtente"
              class="input-field"
              placeholder=" "
            />
            <label for="nomeUtente" class="floating-label">Nome Utente:*</label>
          </div>
          <div class="field-wrapper">
            <input
              v-model="password"
              type="password"
              id="password"
              class="input-field"
              placeholder=" "
            />
            <label for="password" class="floating-label">Password:*</label>
          </div>
        </div>
        <div class="fields-row">
          <div class="field-wrapper field-full">
            <input
              v-model="confermaPassword"
              type="password"
              id="confermaPassword"
              class="input-field"
              placeholder=" "
            />
            <label for="confermaPassword" class="floating-label">Conferma Password:*</label>
          </div>
        </div>
        <p class="password-hint">
          Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
        </p>
      </div>

      <div class="section">
        <div class="recaptcha-wrapper">
          <label class="recaptcha-label">
            <input
              v-model="recaptcha"
              type="checkbox"
              class="recaptcha-checkbox"
            />
            <span class="recaptcha-text">Non sono un robot</span>
          </label>
        </div>
        <div class="buttons-row">
          <button @click="handleAnnulla" class="btn btn-annulla">ANNULLA</button>
          <button @click="handleRegistrati" class="btn btn-registrati">REGISTRATI</button>
        </div>
      </div>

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

.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background-color: #f5f5f5;
}

.form-wrapper {
  width: 100%;
  max-width: 800px;
  background-color: white;
  padding: 30px;
  border-radius: 8px;
}

.title {
  text-align: center;
  font-weight: bold;
  font-size: 32px;
  margin-bottom: 10px;
  color: #003d7a;
}

.required-note {
  text-align: left;
  font-size: 14px;
  margin-bottom: 30px;
  color: #666;
}

.section {
  background-color: #e8e8e8;
  border-radius: 12px;
  padding: 25px;
  margin-bottom: 20px;
}

.section-title {
  font-size: 16px;
  font-weight: bold;
  color: #003d7a;
  margin-bottom: 20px;
  letter-spacing: 0.5px;
}

.fields-row {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  margin-bottom: 15px;
}

.fields-row:last-of-type {
  margin-bottom: 0;
}

.field-wrapper {
  position: relative;
  flex: 1;
  min-width: calc(50% - 7.5px);
}

.field-full {
  min-width: 100%;
}

.input-field {
  width: 100%;
  padding: 20px 12px 8px 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
  outline: none;
  background-color: white;
  transition: border-color 0.3s;
}

.input-field:focus {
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

.input-field:focus + .floating-label,
.input-field:not(:placeholder-shown) + .floating-label {
  top: 8px;
  font-size: 12px;
  transform: translateY(0);
}

.password-hint {
  font-size: 12px;
  color: #666;
  margin-top: 10px;
  line-height: 1.4;
}

.recaptcha-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.recaptcha-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  padding: 15px 25px;
  background-color: white;
  border-radius: 8px;
  border: 1px solid #ccc;
}

.recaptcha-checkbox {
  width: 24px;
  height: 24px;
  margin-right: 12px;
  cursor: pointer;
}

.recaptcha-text {
  font-size: 16px;
  color: #333;
}

.buttons-row {
  display: flex;
  justify-content: center;
  gap: 15px;
  flex-wrap: wrap;
}

.btn {
  padding: 12px 40px;
  border-radius: 25px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s;
  border: 2px solid #003d7a;
}

.btn-annulla {
  background-color: #e8e8e8;
  color: #003d7a;
}

.btn-annulla:hover {
  background-color: #d0d0d0;
}

.btn-registrati {
  background-color: #003d7a;
  color: #e8e8e8;
}

.btn-registrati:hover {
  background-color: #002a5a;
}

.copyright {
  text-align: center;
  font-size: 12px;
  color: #666;
  margin-top: 30px;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .field-wrapper {
    min-width: 100%;
  }

  .form-wrapper {
    padding: 20px;
  }

  .title {
    font-size: 24px;
  }

  .buttons-row {
    flex-direction: column;
  }

  .btn {
    width: 100%;
  }
}
</style>