<script>
export default {
  name: 'FidatyForm',
  data() {
    return {
      nome: '',
      cognome: '',
      numeroFidaty: '',
      nomeUtente: '',
      password: '',
      confermaPassword: '',
      recaptchaChecked: false
    }
  },
  methods: {
    handleSubmit() {
      console.log('Form submitted', {
        nome: this.nome,
        cognome: this.cognome,
        numeroFidaty: this.numeroFidaty,
        nomeUtente: this.nomeUtente,
        password: this.password,
        confermaPassword: this.confermaPassword
      })
    },
    handleCancel() {
      this.nome = ''
      this.cognome = ''
      this.numeroFidaty = ''
      this.nomeUtente = ''
      this.password = ''
      this.confermaPassword = ''
      this.recaptchaChecked = false
    }
  }
}
</script>

<template>
  <div class="page-container">
    <div class="form-wrapper">
      <h1 class="title">Carta Fìdaty</h1>
      <p class="required-info">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <!-- Sezione 1: Dati della carta -->
      <div class="form-section">
        <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="form-row">
          <div class="form-field">
            <input
              v-model="nome"
              type="text"
              id="nome"
              class="input-field"
              placeholder=" "
            />
            <label for="nome" class="floating-label">Nome:*</label>
          </div>
          <div class="form-field">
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
        <div class="form-row">
          <div class="form-field form-field-full">
            <input
              v-model="numeroFidaty"
              type="text"
              id="numeroFidaty"
              class="input-field"
              placeholder=" "
            />
            <label for="numeroFidaty" class="floating-label">Inserisci numero carta fidaty</label>
          </div>
        </div>
      </div>

      <!-- Sezione 2: Credenziali -->
      <div class="form-section">
        <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
        <div class="form-row">
          <div class="form-field">
            <input
              v-model="nomeUtente"
              type="text"
              id="nomeUtente"
              class="input-field"
              placeholder=" "
            />
            <label for="nomeUtente" class="floating-label">Nome Utente:*</label>
          </div>
          <div class="form-field">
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
        <div class="form-row">
          <div class="form-field form-field-full">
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

      <!-- Sezione 3: ReCAPTCHA e bottoni -->
      <div class="form-section">
        <div class="recaptcha-container">
          <label class="recaptcha-checkbox">
            <input type="checkbox" v-model="recaptchaChecked" />
            <span class="checkmark"></span>
            <span class="recaptcha-text">Non sono un robot</span>
          </label>
        </div>
        <div class="button-row">
          <button type="button" class="btn btn-cancel" @click="handleCancel">ANNULLA</button>
          <button type="button" class="btn btn-submit" @click="handleSubmit">REGISTRATI</button>
        </div>
      </div>

      <!-- Footer -->
      <p class="footer-text">
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie
      </p>
    </div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.page-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background-color: #ffffff;
  font-family: Arial, sans-serif;
}

.form-wrapper {
  width: 100%;
  max-width: 800px;
}

.title {
  text-align: center;
  font-size: 32px;
  font-weight: bold;
  color: #003d7a;
  margin-bottom: 10px;
}

.required-info {
  text-align: left;
  font-size: 14px;
  color: #333;
  margin-bottom: 30px;
}

.form-section {
  background-color: #f0f0f0;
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

.form-row {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.form-field {
  position: relative;
  flex: 1;
  min-width: 250px;
}

.form-field-full {
  flex: 0 0 calc(50% - 7.5px);
  min-width: 250px;
}

.input-field {
  width: 100%;
  padding: 20px 12px 8px 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
  background-color: white;
  outline: none;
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
  line-height: 1.5;
  margin-top: -10px;
}

.recaptcha-container {
  display: flex;
  justify-content: center;
  margin-bottom: 25px;
}

.recaptcha-checkbox {
  display: flex;
  align-items: center;
  cursor: pointer;
  user-select: none;
}

.recaptcha-checkbox input[type="checkbox"] {
  display: none;
}

.checkmark {
  width: 24px;
  height: 24px;
  border: 2px solid #003d7a;
  border-radius: 4px;
  background-color: white;
  margin-right: 10px;
  position: relative;
  transition: all 0.3s;
}

.recaptcha-checkbox input[type="checkbox"]:checked + .checkmark {
  background-color: #003d7a;
}

.recaptcha-checkbox input[type="checkbox"]:checked + .checkmark::after {
  content: '✓';
  position: absolute;
  color: white;
  font-size: 18px;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
}

.recaptcha-text {
  color: #003d7a;
  font-size: 16px;
}

.button-row {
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

.btn-cancel {
  background-color: #f0f0f0;
  color: #003d7a;
}

.btn-cancel:hover {
  background-color: #e0e0e0;
}

.btn-submit {
  background-color: #003d7a;
  color: #f0f0f0;
  border-color: #003d7a;
}

.btn-submit:hover {
  background-color: #002a5a;
}

.footer-text {
  text-align: center;
  font-size: 12px;
  color: #666;
  margin-top: 30px;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
  }

  .form-field,
  .form-field-full {
    flex: 1 1 100%;
    min-width: 100%;
  }

  .button-row {
    flex-direction: column;
  }

  .btn {
    width: 100%;
  }

  .title {
    font-size: 24px;
  }
}
</style>