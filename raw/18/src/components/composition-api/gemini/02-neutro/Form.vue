<script setup>
import { ref, reactive } from 'vue';

const formData = reactive({
  nome: '',
  cognome: '',
  numeroCarta: '',
  username: '',
  password: '',
  confermaPassword: '',
  isRobot: false
});

const handleSubmit = () => {
  console.log('Dati inviati:', formData);
  alert('Registrazione inviata con successo!');
};

const handleCancel = () => {
  Object.keys(formData).forEach(key => {
    formData[key] = key === 'isRobot' ? false : '';
  });
};
</script>

<template>
  <div class="page-container">
    <div class="form-wrapper">
      <h1 class="main-title"><strong>Carta Fìdaty</strong></h1>
      <p class="mandatory-notice">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <form @submit.prevent="handleSubmit">
        <div class="section-box">
          <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
          <div class="grid-layout">
            <div class="input-group half-width">
              <input type="text" v-model="formData.nome" id="nome" placeholder=" " required />
              <label for="nome">Nome:*</label>
            </div>
            <div class="input-group half-width">
              <input type="text" v-model="formData.cognome" id="cognome" placeholder=" " required />
              <label for="cognome">Cognome:*</label>
            </div>
            <div class="input-group half-width">
              <input type="text" v-model="formData.numeroCarta" id="numeroCarta" placeholder=" " />
              <label for="numeroCarta">Inserisci numero carta fidaty</label>
            </div>
          </div>
        </div>

        <div class="section-box">
          <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
          <div class="grid-layout">
            <div class="input-group half-width">
              <input type="text" v-model="formData.username" id="username" placeholder=" " required />
              <label for="username">Nome Utente:*</label>
            </div>
            <div class="input-group half-width">
              <input type="password" v-model="formData.password" id="password" placeholder=" " required />
              <label for="password">Password:*</label>
            </div>
            <div class="input-group half-width">
              <input type="password" v-model="formData.confermaPassword" id="confermaPassword" placeholder=" " required />
              <label for="confermaPassword">Conferma Password:*</label>
            </div>
            <p class="password-hint">
              Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
            </p>
          </div>
        </div>

        <div class="section-box captcha-section">
          <div class="captcha-box">
            <input type="checkbox" v-model="formData.isRobot" id="captcha" />
            <label for="captcha">Non sono un robot</label>
            <div class="recaptcha-logo"></div>
          </div>
          
          <div class="button-group">
            <button type="button" class="btn-cancel" @click="handleCancel">ANNULLA</button>
            <button type="submit" class="btn-submit">REGISTRATI</button>
          </div>
        </div>
      </form>

      <footer class="footer-text">
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie
      </footer>
    </div>
  </div>
</template>

<style scoped>
/* Colori e Variabili */
:root {
  --esselunga-blue: #003366;
  --light-gray: #f2f2f2;
  --dark-gray: #666;
}

.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #fff;
  font-family: Arial, sans-serif;
  padding: 20px;
}

.form-wrapper {
  width: 100%;
  max-width: 800px;
}

.main-title {
  text-align: center;
  color: #333;
  font-size: 2rem;
  margin-bottom: 10px;
}

.mandatory-notice {
  text-align: left;
  font-size: 0.8rem;
  margin-bottom: 15px;
  color: #333;
}

/* Riquadri */
.section-box {
  background-color: #f2f2f2;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
}

.section-title {
  font-size: 0.9rem;
  font-weight: bold;
  color: #333;
  margin-bottom: 20px;
}

/* Floating Label Logic */
.input-group {
  position: relative;
  margin-bottom: 20px;
}

.input-group input {
  width: 100%;
  padding: 20px 10px 10px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
  text-align: center;
  color: #003366;
  font-size: 1rem;
  outline: none;
}

.input-group label {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #003366;
  transition: all 0.2s ease;
  pointer-events: none;
  width: 100%;
  text-align: center;
}

/* Quando l'input è in focus o non vuoto */
.input-group input:focus + label,
.input-group input:not(:placeholder-shown) + label {
  top: 10px;
  left: 10px;
  transform: translate(0, 0);
  font-size: 0.75rem;
  text-align: left;
}

/* Layout Desktop */
@media (min-width: 768px) {
  .grid-layout {
    display: flex;
    flex-wrap: wrap;
    gap: 0;
  }
  
  .half-width {
    flex: 0 0 50%;
    padding-right: 10px;
    box-sizing: border-box;
  }
}

/* Layout Mobile */
@media (max-width: 767px) {
  .half-width {
    flex: 0 0 100%;
  }
}

.password-hint {
  font-size: 0.75rem;
  color: #666;
  width: 100%;
  margin-top: -10px;
  margin-bottom: 10px;
}

/* Captcha & Bottoni */
.captcha-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.captcha-box {
  display: flex;
  align-items: center;
  gap: 15px;
  background: #fff;
  border: 1px solid #d3d3d3;
  padding: 15px;
  margin-bottom: 20px;
  width: fit-content;
}

.button-group {
  display: flex;
  gap: 20px;
  width: 100%;
  justify-content: center;
}

button {
  padding: 12px 30px;
  border-radius: 25px;
  font-weight: bold;
  cursor: pointer;
  font-size: 0.9rem;
  min-width: 150px;
  transition: 0.3s;
}

.btn-cancel {
  background-color: #f2f2f2;
  color: #003366;
  border: 2px solid #003366;
}

.btn-submit {
  background-color: #003366;
  color: #f2f2f2;
  border: none;
}

.footer-text {
  text-align: center;
  font-size: 0.7rem;
  color: #666;
  margin-top: 20px;
  line-height: 1.5;
}
</style>