<script setup>
import { ref, reactive } from 'vue';

const formData = reactive({
  nome: '',
  cognome: '',
  numeroCarta: '',
  username: '',
  password: '',
  confirmPassword: ''
});

const handleSubmit = () => {
  console.log('Dati inviati:', formData);
  alert('Registrazione inviata con successo!');
};

const handleReset = () => {
  Object.keys(formData).forEach(key => formData[key] = '');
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
          <div class="grid-container">
            <div class="input-group half">
              <input type="text" id="nome" v-model="formData.nome" placeholder=" " required />
              <label for="nome">Nome:*</label>
            </div>
            <div class="input-group half">
              <input type="text" id="cognome" v-model="formData.cognome" placeholder=" " required />
              <label for="cognome">Cognome:*</label>
            </div>
            <div class="input-group half">
              <input type="text" id="numeroCarta" v-model="formData.numeroCarta" placeholder=" " />
              <label for="numeroCarta">Inserisci numero carta fidaty</label>
            </div>
          </div>
        </div>

        <div class="section-box">
          <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
          <div class="grid-container">
            <div class="input-group half">
              <input type="text" id="username" v-model="formData.username" placeholder=" " required />
              <label for="username">Nome Utente:*</label>
            </div>
            <div class="input-group half">
              <input type="password" id="password" v-model="formData.password" placeholder=" " required />
              <label for="password">Password:*</label>
            </div>
            <div class="input-group half">
              <input type="password" id="confirmPassword" v-model="formData.confirmPassword" placeholder=" " required />
              <label for="confirmPassword">Conferma Password:*</label>
            </div>
          </div>
          <p class="password-info">
            Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
          </p>
        </div>

        <div class="section-box captcha-section">
          <div class="recaptcha-mock">
            <div class="checkbox-box"></div>
            <span>Non sono un robot</span>
            <img src="https://upload.wikimedia.org/wikipedia/commons/a/ad/RecaptchaLogo.svg" alt="Recaptcha" width="30">
          </div>

          <div class="button-group">
            <button type="button" class="btn btn-cancel" @click="handleReset">ANNULLA</button>
            <button type="submit" class="btn btn-submit">REGISTRATI</button>
          </div>
        </div>
      </form>

      <footer class="footer">
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie
      </footer>
    </div>
  </div>
</template>

<style scoped>
/* Colori e Variabili */
:root {
  --esselunga-blue: #003366;
  --light-grey: #f2f2f2;
  --dark-grey: #666666;
}

.page-container {
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  min-height: 100vh;
  padding: 20px;
  background-color: #ffffff;
}

.form-wrapper {
  width: 100%;
  max-width: 800px;
}

.main-title {
  text-align: center;
  color: #333;
  margin-bottom: 5px;
  font-size: 2rem;
}

.mandatory-notice {
  text-align: left;
  font-size: 0.85rem;
  color: #333;
  margin-bottom: 20px;
}

/* Riquadri */
.section-box {
  background-color: #f2f2f2;
  border-radius: 15px;
  padding: 25px;
  margin-bottom: 20px;
}

.section-title {
  font-size: 1rem;
  color: #333;
  margin-bottom: 20px;
  font-weight: bold;
}

/* Griglia e Input */
.grid-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.input-group {
  position: relative;
  width: 100%;
  height: 50px;
  background: white;
  border-radius: 4px;
}

.input-group input {
  width: 100%;
  height: 100%;
  padding: 0 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  text-align: center;
  color: #003366; /* Blu Scuro */
  outline: none;
  background: transparent;
}

.input-group label {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #003366;
  pointer-events: none;
  transition: all 0.2s ease;
  font-size: 1rem;
  white-space: nowrap;
}

/* Animazione Label Floating */
.input-group input:focus + label,
.input-group input:not(:placeholder-shown) + label {
  top: 10px;
  left: 10px;
  transform: translate(0, 0);
  font-size: 0.7rem;
  font-weight: bold;
}

.input-group input:focus,
.input-group input:not(:placeholder-shown) {
  padding-top: 15px;
  text-align: left;
}

/* Password Info */
.password-info {
  font-size: 0.75rem;
  color: #555;
  margin-top: 10px;
  line-height: 1.4;
}

/* ReCAPTCHA Mock */
.captcha-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.recaptcha-mock {
  background: #f9f9f9;
  border: 1px solid #d3d3d3;
  padding: 10px 15px;
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 25px;
  width: fit-content;
}

.checkbox-box {
  width: 24px;
  height: 24px;
  border: 2px solid #c1c1c1;
  background: #fff;
}

/* Pulsanti */
.button-group {
  display: flex;
  gap: 20px;
  width: 100%;
  justify-content: center;
  margin-top: 10px;
}

.btn {
  padding: 12px 40px;
  border-radius: 25px;
  cursor: pointer;
  font-weight: bold;
  font-size: 0.9rem;
  transition: opacity 0.2s;
  min-width: 150px;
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

.btn:hover {
  opacity: 0.8;
}

/* Footer */
.footer {
  text-align: center;
  font-size: 0.75rem;
  color: #666;
  margin-top: 30px;
  line-height: 1.6;
}

/* Desktop Styles */
@media (min-width: 768px) {
  .half {
    width: calc(50% - 10px);
  }
}

/* Mobile Styles */
@media (max-width: 767px) {
  .half {
    width: 100%;
  }
  
  .button-group {
    flex-direction: column;
    align-items: center;
  }
  
  .btn {
    width: 100%;
  }
}
</style>