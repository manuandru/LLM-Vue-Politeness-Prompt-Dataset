<script>
export default {
  name: 'FidatyForm',
  data() {
    return {
      nome: '',
      cognome: '',
      numeroFidaty: '',
      username: '',
      password: '',
      confermaPassword: '',
      captchaVerified: false
    }
  },
  methods: {
    handleSubmit() {
      console.log('Form submitted');
    },
    handleCancel() {
      this.nome = '';
      this.cognome = '';
      this.numeroFidaty = '';
      this.username = '';
      this.password = '';
      this.confermaPassword = '';
      this.captchaVerified = false;
    }
  }
}
</script>

<template>
  <div class="form-container">
    <h1 class="title">Carta Fìdaty</h1>
    <p class="required-note">* I campi contrassegnati con asterisco sono obbligatori.</p>
    
    <div class="section">
      <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
      <div class="form-row">
        <div class="form-field">
          <input 
            type="text" 
            v-model="nome" 
            id="nome"
            class="input-field"
            :class="{ 'has-value': nome }"
          />
          <label for="nome" class="floating-label">Nome:*</label>
        </div>
        <div class="form-field">
          <input 
            type="text" 
            v-model="cognome" 
            id="cognome"
            class="input-field"
            :class="{ 'has-value': cognome }"
          />
          <label for="cognome" class="floating-label">Cognome:*</label>
        </div>
      </div>
      <div class="form-row">
        <div class="form-field full-width">
          <input 
            type="text" 
            v-model="numeroFidaty" 
            id="numeroFidaty"
            class="input-field"
            :class="{ 'has-value': numeroFidaty }"
          />
          <label for="numeroFidaty" class="floating-label">Inserisci numero carta fidaty</label>
        </div>
      </div>
    </div>

    <div class="section">
      <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
      <div class="form-row">
        <div class="form-field">
          <input 
            type="text" 
            v-model="username" 
            id="username"
            class="input-field"
            :class="{ 'has-value': username }"
          />
          <label for="username" class="floating-label">Nome Utente:*</label>
        </div>
        <div class="form-field">
          <input 
            type="password" 
            v-model="password" 
            id="password"
            class="input-field"
            :class="{ 'has-value': password }"
          />
          <label for="password" class="floating-label">Password:*</label>
        </div>
      </div>
      <div class="form-row">
        <div class="form-field full-width">
          <input 
            type="password" 
            v-model="confermaPassword" 
            id="confermaPassword"
            class="input-field"
            :class="{ 'has-value': confermaPassword }"
          />
          <label for="confermaPassword" class="floating-label">Conferma Password:*</label>
        </div>
      </div>
      <p class="password-hint">Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale</p>
    </div>

    <div class="section">
      <div class="captcha-container">
        <div class="recaptcha">
          <input 
            type="checkbox" 
            v-model="captchaVerified" 
            id="captcha"
          />
          <label for="captcha">Non sono un robot</label>
        </div>
      </div>
      <div class="button-row">
        <button class="btn btn-cancel" @click="handleCancel">ANNULLA</button>
        <button class="btn btn-submit" @click="handleSubmit">REGISTRATI</button>
      </div>
    </div>

    <p class="copyright">Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie</p>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.form-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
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
  color: #333;
}

.section {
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
  text-align: left;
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
  min-width: 200px;
}

.form-field.full-width {
  flex: 0 0 calc(50% - 7.5px);
}

.input-field {
  width: 100%;
  padding: 20px 12px 8px 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
  background-color: white;
  transition: all 0.2s;
}

.input-field:focus {
  outline: none;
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
  transition: all 0.2s;
  background-color: white;
  padding: 0 4px;
}

.input-field:focus + .floating-label,
.input-field.has-value + .floating-label {
  top: 8px;
  font-size: 12px;
  transform: translateY(0);
}

.password-hint {
  font-size: 12px;
  color: #666;
  margin-top: -10px;
  text-align: left;
  line-height: 1.4;
}

.captcha-container {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.recaptcha {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 15px 20px;
  background-color: white;
  border: 1px solid #ccc;
  border-radius: 8px;
}

.recaptcha input[type="checkbox"] {
  width: 24px;
  height: 24px;
  cursor: pointer;
}

.recaptcha label {
  font-size: 14px;
  color: #333;
  cursor: pointer;
}

.button-row {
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
}

.btn-submit:hover {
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
  .form-row {
    flex-direction: column;
  }
  
  .form-field,
  .form-field.full-width {
    flex: 1 1 100%;
    min-width: 100%;
  }
  
  .button-row {
    flex-direction: column;
  }
  
  .btn {
    width: 100%;
  }
}
</style>