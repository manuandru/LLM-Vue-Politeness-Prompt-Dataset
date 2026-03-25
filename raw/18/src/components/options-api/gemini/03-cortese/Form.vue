<script>
export default {
  data() {
    return {
      formData: {
        nome: '',
        cognome: '',
        numeroCarta: '',
        username: '',
        password: '',
        confirmPassword: ''
      },
      recaptchaChecked: false
    };
  },
  methods: {
    handleRegister() {
      console.log("Dati inviati:", this.formData);
    },
    handleCancel() {
      Object.keys(this.formData).forEach(key => this.formData[key] = '');
      this.recaptchaChecked = false;
    }
  }
};
</script>

<template>
  <div class="page-container">
    <div class="form-wrapper">
      <h1 class="main-title"><strong>Carta Fìdaty</strong></h1>
      <p class="mandatory-notice">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <form @submit.prevent="handleRegister">
        <div class="section-box">
          <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
          <div class="grid-container">
            <div class="floating-label-group half-width">
              <input type="text" v-model="formData.nome" id="nome" required placeholder=" ">
              <label for="nome">Nome:*</label>
            </div>
            <div class="floating-label-group half-width">
              <input type="text" v-model="formData.cognome" id="cognome" required placeholder=" ">
              <label for="cognome">Cognome:*</label>
            </div>
            <div class="floating-label-group half-width">
              <input type="text" v-model="formData.numeroCarta" id="numeroCarta" placeholder=" ">
              <label for="numeroCarta">Inserisci numero carta fidaty</label>
            </div>
          </div>
        </div>

        <div class="section-box">
          <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
          <div class="grid-container">
            <div class="floating-label-group half-width">
              <input type="text" v-model="formData.username" id="username" required placeholder=" ">
              <label for="username">Nome Utente:*</label>
            </div>
            <div class="floating-label-group half-width">
              <input type="password" v-model="formData.password" id="password" required placeholder=" ">
              <label for="password">Password:*</label>
            </div>
            <div class="floating-label-group half-width">
              <input type="password" v-model="formData.confirmPassword" id="confirmPassword" required placeholder=" ">
              <label for="confirmPassword">Conferma Password:*</label>
            </div>
          </div>
          <p class="password-hint">
            Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
          </p>
        </div>

        <div class="section-box recaptcha-section">
          <div class="recaptcha-mock">
            <input type="checkbox" v-model="recaptchaChecked" id="robot">
            <label for="robot">Non sono un robot</label>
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
  --text-gray: #666;
}

.page-container {
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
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
  margin-bottom: 10px;
}

.mandatory-notice {
  font-size: 0.85rem;
  color: #333;
  margin-bottom: 20px;
  text-align: left;
}

.section-box {
  background-color: #f2f2f2;
  border-radius: 15px;
  padding: 20px;
  margin-bottom: 25px;
}

.section-title {
  color: #333;
  font-size: 1rem;
  font-weight: bold;
  margin-bottom: 20px;
}

/* Floating Labels Logic */
.grid-container {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.floating-label-group {
  position: relative;
  width: 100%; /* Default mobile */
}

.floating-label-group input {
  width: 100%;
  padding: 20px 10px 10px 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  font-size: 1rem;
  color: #003366;
  text-align: center;
  box-sizing: border-box;
}

.floating-label-group label {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #003366;
  transition: all 0.2s ease;
  pointer-events: none;
}

/* Move label up on focus or when input not empty */
.floating-label-group input:focus + label,
.floating-label-group input:not(:placeholder-shown) + label {
  top: 10px;
  left: 10px;
  transform: translate(0, 0);
  font-size: 0.75rem;
  color: #003366;
  text-align: left;
}

.password-hint {
  font-size: 0.75rem;
  color: #555;
  margin-top: 15px;
  line-height: 1.4;
}

/* ReCaptcha Mock */
.recaptcha-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.recaptcha-mock {
  background: #fff;
  border: 1px solid #d3d3d3;
  padding: 15px;
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 20px;
  width: auto;
}

/* Buttons */
.button-group {
  display: flex;
  gap: 20px;
  width: 100%;
  justify-content: center;
}

.btn-cancel {
  flex: 1;
  max-width: 200px;
  padding: 12px;
  background-color: #f2f2f2;
  color: #003366;
  border: 2px solid #003366;
  border-radius: 25px;
  font-weight: bold;
  cursor: pointer;
}

.btn-submit {
  flex: 1;
  max-width: 200px;
  padding: 12px;
  background-color: #003366;
  color: #f2f2f2;
  border: none;
  border-radius: 25px;
  font-weight: bold;
  cursor: pointer;
}

.footer-text {
  text-align: center;
  font-size: 0.75rem;
  color: #666;
  margin-top: 30px;
  line-height: 1.6;
}

/* Desktop Responsiveness */
@media (min-width: 768px) {
  .half-width {
    width: calc(50% - 7.5px); /* Divide in 2 minus half of the gap */
  }
}
</style>