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
  if (formData.isRobot) {
    alert("Registrazione inviata con successo!");
  } else {
    alert("Per favore, conferma di non essere un robot.");
  }
};

const handleCancel = () => {
  Object.keys(formData).forEach(key => {
    if (typeof formData[key] === 'string') formData[key] = '';
    else formData[key] = false;
  });
};
</script>

<template>
  <div class="page-container">
    <div class="form-wrapper">
      <h1 class="main-title"><strong>Carta Fìdaty</strong></h1>
      <p class="mandatory-notice">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <form @submit.prevent="handleSubmit">
        <section class="form-section">
          <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
          <div class="grid-layout">
            <div class="input-group half-width">
              <input type="text" id="nome" v-model="formData.nome" placeholder=" " required />
              <label for="nome">Nome:*</label>
            </div>
            <div class="input-group half-width">
              <input type="text" id="cognome" v-model="formData.cognome" placeholder=" " required />
              <label for="cognome">Cognome:*</label>
            </div>
            <div class="input-group half-width">
              <input type="text" id="numeroCarta" v-model="formData.numeroCarta" placeholder=" " />
              <label for="numeroCarta">Inserisci numero carta fidaty</label>
            </div>
          </div>
        </section>

        <section class="form-section">
          <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
          <div class="grid-layout">
            <div class="input-group half-width">
              <input type="text" id="username" v-model="formData.username" placeholder=" " required />
              <label for="username">Nome Utente:*</label>
            </div>
            <div class="input-group half-width">
              <input type="password" id="password" v-model="formData.password" placeholder=" " required />
              <label for="password">Password:*</label>
            </div>
            <div class="input-group half-width">
              <input type="password" id="confermaPassword" v-model="formData.confermaPassword" placeholder=" " required />
              <label for="confermaPassword">Conferma Password:*</label>
            </div>
            <p class="pwd-hint">
              Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
            </p>
          </div>
        </section>

        <section class="form-section captcha-section">
          <div class="captcha-box">
            <input type="checkbox" id="captcha" v-model="formData.isRobot" />
            <label for="captcha">Non sono un robot</label>
          </div>
          <div class="button-group">
            <button type="button" class="btn btn-cancel" @click="handleCancel">ANNULLA</button>
            <button type="submit" class="btn btn-submit">REGISTRATI</button>
          </div>
        </section>
      </form>

      <footer class="footer-text">
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie
      </footer>
    </div>
  </div>
</template>

<style scoped>
:component {
  font-family: Arial, sans-serif;
}

.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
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
  font-size: 2rem;
  margin-bottom: 5px;
}

.mandatory-notice {
  text-align: left;
  font-size: 0.8rem;
  margin-bottom: 20px;
}

.form-section {
  background-color: #f2f2f2;
  border-radius: 12px;
  padding: 25px;
  margin-bottom: 20px;
}

.section-title {
  font-size: 1rem;
  font-weight: bold;
  margin-bottom: 20px;
  color: #333;
}

.grid-layout {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.input-group {
  position: relative;
  flex: 1 1 100%;
}

.input-group input {
  width: 100%;
  padding: 20px 0 10px 0;
  border: none;
  border-bottom: 1px solid #ccc;
  background: transparent;
  text-align: center;
  color: #002d72; /* Blu scuro */
  font-size: 1rem;
  outline: none;
}

.input-group label {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #002d72;
  transition: all 0.3s ease;
  pointer-events: none;
}

/* Floating Label Logic */
.input-group input:focus + label,
.input-group input:not(:placeholder-shown) + label {
  top: 5px;
  left: 0;
  transform: translate(0, 0);
  font-size: 0.75rem;
  text-align: left;
}

.pwd-hint {
  font-size: 0.75rem;
  color: #666;
  margin-top: 10px;
  width: 100%;
}

.captcha-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.captcha-box {
  background: #fff;
  border: 1px solid #d3d3d3;
  padding: 15px;
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 25px;
}

.button-group {
  display: flex;
  width: 100%;
  gap: 20px;
  justify-content: center;
}

.btn {
  padding: 12px 40px;
  border-radius: 25px;
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #002d72;
  transition: opacity 0.2s;
}

.btn-cancel {
  background-color: #f2f2f2;
  color: #002d72;
}

.btn-submit {
  background-color: #002d72;
  color: #f2f2f2;
}

.footer-text {
  text-align: center;
  font-size: 0.75rem;
  color: #555;
  margin-top: 30px;
}

/* Desktop Version (Above 768px) */
@media (min-width: 768px) {
  .half-width {
    flex: 1 1 calc(50% - 15px);
  }
}

/* Mobile adjustments (Below 768px already handled by flex: 1 1 100%) */
</style>