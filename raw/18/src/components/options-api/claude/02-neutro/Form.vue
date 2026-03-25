<script>
export default {
  name: 'FidatyForm',
  data() {
    return {
      form: {
        nome: '',
        cognome: '',
        numeroFidaty: '',
        username: '',
        password: '',
        confermaPassword: ''
      },
      focused: {
        nome: false,
        cognome: false,
        numeroFidaty: false,
        username: false,
        password: false,
        confermaPassword: false
      }
    }
  },
  methods: {
    onFocus(field) {
      this.focused[field] = true;
    },
    onBlur(field) {
      if (!this.form[field]) {
        this.focused[field] = false;
      }
    },
    isActive(field) {
      return this.focused[field] || this.form[field];
    },
    annulla() {
      this.form = {
        nome: '',
        cognome: '',
        numeroFidaty: '',
        username: '',
        password: '',
        confermaPassword: ''
      };
      this.focused = {
        nome: false,
        cognome: false,
        numeroFidaty: false,
        username: false,
        password: false,
        confermaPassword: false
      };
    },
    registrati() {
      console.log('Form submitted:', this.form);
      alert('Registrazione completata!');
    }
  }
}
</script>

<template>
  <div class="fidaty-container">
    <div class="fidaty-form">
      <h1 class="title">Carta Fìdaty</h1>
      <p class="required-note">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <div class="section">
        <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="form-row">
          <div class="form-field">
            <label :class="{ active: isActive('nome') }">Nome:*</label>
            <input 
              type="text" 
              v-model="form.nome"
              @focus="onFocus('nome')"
              @blur="onBlur('nome')"
            />
          </div>
          <div class="form-field">
            <label :class="{ active: isActive('cognome') }">Cognome:*</label>
            <input 
              type="text" 
              v-model="form.cognome"
              @focus="onFocus('cognome')"
              @blur="onBlur('cognome')"
            />
          </div>
        </div>
        <div class="form-row">
          <div class="form-field half">
            <label :class="{ active: isActive('numeroFidaty') }">Inserisci numero carta fidaty</label>
            <input 
              type="text" 
              v-model="form.numeroFidaty"
              @focus="onFocus('numeroFidaty')"
              @blur="onBlur('numeroFidaty')"
            />
          </div>
        </div>
      </div>

      <div class="section">
        <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
        <div class="form-row">
          <div class="form-field">
            <label :class="{ active: isActive('username') }">Nome Utente:*</label>
            <input 
              type="text" 
              v-model="form.username"
              @focus="onFocus('username')"
              @blur="onBlur('username')"
            />
          </div>
          <div class="form-field">
            <label :class="{ active: isActive('password') }">Password:*</label>
            <input 
              type="password" 
              v-model="form.password"
              @focus="onFocus('password')"
              @blur="onBlur('password')"
            />
          </div>
        </div>
        <div class="form-row">
          <div class="form-field half">
            <label :class="{ active: isActive('confermaPassword') }">Conferma Password:*</label>
            <input 
              type="password" 
              v-model="form.confermaPassword"
              @focus="onFocus('confermaPassword')"
              @blur="onBlur('confermaPassword')"
            />
          </div>
        </div>
        <p class="password-hint">
          Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
        </p>
      </div>

      <div class="section">
        <div class="recaptcha">
          <input type="checkbox" id="recaptcha" />
          <label for="recaptcha">Non sono un robot</label>
        </div>
        <div class="buttons">
          <button class="btn-cancel" @click="annulla">ANNULLA</button>
          <button class="btn-submit" @click="registrati">REGISTRATI</button>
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

.fidaty-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background-color: #f5f5f5;
  font-family: Arial, sans-serif;
}

.fidaty-form {
  width: 100%;
  max-width: 800px;
  background-color: white;
  padding: 40px;
  border-radius: 8px;
}

.title {
  text-align: center;
  font-size: 32px;
  font-weight: bold;
  color: #1a3a5c;
  margin-bottom: 10px;
}

.required-note {
  text-align: left;
  font-size: 14px;
  color: #666;
  margin-bottom: 30px;
}

.section {
  background-color: #e8e8e8;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 20px;
}

.section-title {
  font-size: 16px;
  font-weight: bold;
  color: #1a3a5c;
  margin-bottom: 25px;
  letter-spacing: 0.5px;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

.form-field {
  flex: 1;
  position: relative;
}

.form-field.half {
  flex: 0 0 calc(50% - 10px);
}

.form-field label {
  position: absolute;
  left: 15px;
  top: 50%;
  transform: translateY(-50%);
  color: #1a3a5c;
  font-size: 16px;
  pointer-events: none;
  transition: all 0.3s ease;
  background-color: white;
  padding: 0 5px;
}

.form-field label.active {
  top: 0;
  font-size: 12px;
  transform: translateY(-50%);
}

.form-field input {
  width: 100%;
  padding: 18px 15px;
  border: 2px solid #1a3a5c;
  border-radius: 8px;
  font-size: 16px;
  outline: none;
  background-color: white;
}

.form-field input:focus {
  border-color: #2d5a8c;
}

.password-hint {
  font-size: 12px;
  color: #666;
  line-height: 1.5;
  margin-top: 10px;
}

.recaptcha {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-bottom: 30px;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  width: fit-content;
  margin-left: auto;
  margin-right: auto;
}

.recaptcha input[type="checkbox"] {
  width: 24px;
  height: 24px;
  cursor: pointer;
}

.recaptcha label {
  font-size: 16px;
  color: #333;
  cursor: pointer;
}

.buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
}

.btn-cancel,
.btn-submit {
  padding: 15px 40px;
  font-size: 16px;
  font-weight: bold;
  border-radius: 25px;
  cursor: pointer;
  border: 2px solid #1a3a5c;
  transition: all 0.3s ease;
}

.btn-cancel {
  background-color: #e8e8e8;
  color: #1a3a5c;
}

.btn-cancel:hover {
  background-color: #d8d8d8;
}

.btn-submit {
  background-color: #1a3a5c;
  color: #e8e8e8;
  border-color: #1a3a5c;
}

.btn-submit:hover {
  background-color: #2d5a8c;
}

.copyright {
  text-align: center;
  font-size: 12px;
  color: #666;
  margin-top: 30px;
  line-height: 1.5;
}

@media (max-width: 768px) {
  .fidaty-form {
    padding: 20px;
  }

  .form-row {
    flex-direction: column;
    gap: 20px;
  }

  .form-field.half {
    flex: 1;
  }

  .buttons {
    flex-direction: column;
  }

  .btn-cancel,
  .btn-submit {
    width: 100%;
  }
}
</style>