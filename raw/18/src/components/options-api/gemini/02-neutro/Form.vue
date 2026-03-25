<script>
export default {
  name: 'EsselungaFidatyForm',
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
      isRobotChecked: false
    };
  },
  methods: {
    handleRegister() {
      console.log('Dati inviati:', this.formData);
      alert('Registrazione inviata con successo!');
    },
    handleCancel() {
      if (confirm('Sei sicuro di voler annullare?')) {
        Object.keys(this.formData).forEach(key => this.formData[key] = '');
      }
    }
  }
};
</script>

<template>
  <div class="page-container">
    <div class="form-wrapper">
      <h1 class="main-title"><strong>CARTA FÌDATY</strong></h1>
      <p class="required-legend">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <form @submit.prevent="handleRegister">
        <section class="form-section">
          <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
          <div class="grid-container">
            <div class="floating-label half-width">
              <input type="text" id="nome" v-model="formData.nome" placeholder=" " required />
              <label for="nome">Nome:*</label>
            </div>
            <div class="floating-label half-width">
              <input type="text" id="cognome" v-model="formData.cognome" placeholder=" " required />
              <label for="cognome">Cognome:*</label>
            </div>
            <div class="floating-label half-width">
              <input type="text" id="carta" v-model="formData.numeroCarta" placeholder=" " />
              <label for="carta">Inserisci numero carta fidaty</label>
            </div>
          </div>
        </section>

        <section class="form-section">
          <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
          <div class="grid-container">
            <div class="floating-label half-width">
              <input type="text" id="username" v-model="formData.username" placeholder=" " required />
              <label for="username">Nome Utente:*</label>
            </div>
            <div class="floating-label half-width">
              <input type="password" id="password" v-model="formData.password" placeholder=" " required />
              <label for="password">Password:*</label>
            </div>
            <div class="floating-label half-width">
              <input type="password" id="confirm" v-model="formData.confirmPassword" placeholder=" " required />
              <label for="confirm">Conferma Password:*</label>
            </div>
          </div>
          <p class="password-hint">
            Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
          </p>
        </section>

        <section class="form-section captcha-section">
          <div class="captcha-box">
            <input type="checkbox" id="robot" v-model="isRobotChecked" />
            <label for="robot">Non sono un robot</label>
            <div class="captcha-logo"></div>
          </div>

          <div class="button-group">
            <button type="button" class="btn btn-secondary" @click="handleCancel">ANNULLA</button>
            <button type="submit" class="btn btn-primary">REGISTRATI</button>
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
/* Colori e Variabili */
:root {
  --esselunga-blue: #003366;
  --light-gray: #f2f2f2;
  --border-radius: 8px;
}

.page-container {
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #ffffff;
  padding: 20px;
}

.form-wrapper {
  max-width: 800px;
  width: 100%;
}

.main-title {
  text-align: center;
  color: #333;
  margin-bottom: 10px;
}

.required-legend {
  font-size: 0.85rem;
  color: #555;
  margin-bottom: 15px;
  text-align: left;
}

/* Riquadri */
.form-section {
  background-color: #f2f2f2;
  border-radius: 12px;
  padding: 25px;
  margin-bottom: 25px;
}

.section-title {
  font-size: 1rem;
  font-weight: bold;
  color: #333;
  margin-bottom: 20px;
  text-transform: uppercase;
}

/* Griglia e Layout */
.grid-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.half-width {
  flex: 0 0 calc(50% - 10px);
  min-width: 0;
}

@media (max-width: 768px) {
  .half-width {
    flex: 0 0 100%;
  }
}

/* Floating Labels - Material Style */
.floating-label {
  position: relative;
  background: white;
  border-radius: 4px;
}

.floating-label input {
  width: 100%;
  padding: 18px 10px 8px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  color: #003366;
  box-sizing: border-box;
  text-align: center;
  outline: none;
}

.floating-label label {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #003366;
  pointer-events: none;
  transition: all 0.2s ease;
  font-size: 1rem;
  width: 100%;
  text-align: center;
}

/* Animazione del Label all'attivazione */
.floating-label input:focus + label,
.floating-label input:not(:placeholder-shown) + label {
  top: 8px;
  font-size: 0.7rem;
  transform: translate(-50%, 0);
  font-weight: bold;
}

.password-hint {
  font-size: 0.75rem;
  color: #666;
  margin-top: 10px;
  line-height: 1.4;
}

/* CAPTCHA */
.captcha-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.captcha-box {
  background: white;
  border: 1px solid #d3d3d3;
  padding: 15px 25px;
  display: flex;
  align-items: center;
  gap: 15px;
  border-radius: 3px;
  margin-bottom: 25px;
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
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #003366;
  font-size: 0.9rem;
  transition: opacity 0.2s;
}

.btn-secondary {
  background-color: #f2f2f2;
  color: #003366;
}

.btn-primary {
  background-color: #003366;
  color: #f2f2f2;
}

.btn:hover {
  opacity: 0.8;
}

/* Footer */
.footer-text {
  text-align: center;
  font-size: 0.75rem;
  color: #666;
  margin-top: 30px;
  padding-bottom: 20px;
}
</style>
