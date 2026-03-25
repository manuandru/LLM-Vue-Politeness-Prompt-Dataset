<template>
  <div id="app" class="container">
    <div class="form-wrapper">
      <h2>Crea un Account</h2>
      <p class="subtitle">Registrati per offerte esclusive e premi fedeltà.</p>

      <form @submit.prevent="handleSubmit">
        <div class="field">
          <label for="fullName">Nome Completo</label>
          <input type="text" id="fullName" v-model="form.fullName" required placeholder="Mario Rossi" />
        </div>

        <div class="row">
          <div class="field">
            <label for="email">Email</label>
            <input type="email" id="email" v-model="form.email" required />
          </div>
          <div class="field">
            <label for="confirmEmail">Conferma Email</label>
            <input type="email" id="confirmEmail" v-model="form.confirmEmail" required />
            <span v-if="emailMismatch" class="error">Le email non corrispondono</span>
          </div>
        </div>

        <div class="row">
          <div class="field">
            <label for="password">Password</label>
            <input type="password" id="password" v-model="form.password" @input="validatePassword" required />
            <ul class="password-requirements">
              <li :class="{ met: passwordValid.length }">Minimo 8 caratteri</li>
              <li :class="{ met: passwordValid.capital }">Almeno una maiuscola</li>
              <li :class="{ met: passwordValid.special }">Un carattere speciale</li>
            </ul>
          </div>
          <div class="field">
            <label for="confirmPassword">Conferma Password</label>
            <input type="password" id="confirmPassword" v-model="form.confirmPassword" required />
            <span v-if="passwordMismatch" class="error">Le password non corrispondono</span>
          </div>
        </div>

        <div class="row">
          <div class="field">
            <label for="dob">Data di Nascita</label>
            <input type="date" id="dob" v-model="form.dob" />
          </div>
          <div class="field">
            <label for="phone">Numero di Telefono</label>
            <input type="tel" id="phone" v-model="form.phone" placeholder="+39..." />
          </div>
        </div>

        <div class="field">
          <label for="referrer">Codice Referrer (Opzionale)</label>
          <input type="text" id="referrer" v-model="form.referrer" placeholder="Inserisci codice" />
        </div>

        <div class="checkbox-group">
          <label class="checkbox-label">
            <input type="checkbox" v-model="form.offers">
            Desidero ricevere offerte esclusive e novità via email.
          </label>
          <label class="checkbox-label">
            <input type="checkbox" v-model="form.loyalty">
            Iscrivimi al programma Loyalty Reward per accumulare punti.
          </label>
        </div>

        <button type="submit" :disabled="!isFormValid" class="submit-btn">
          Registrati
        </button>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      form: {
        fullName: '',
        email: '',
        confirmEmail: '',
        password: '',
        confirmPassword: '',
        dob: '',
        phone: '',
        referrer: '',
        offers: false,
        loyalty: false
      },
      passwordValid: {
        length: false,
        capital: false,
        special: false
      }
    };
  },
  computed: {
    emailMismatch() {
      return this.form.confirmEmail !== '' && this.form.email !== this.form.confirmEmail;
    },
    passwordMismatch() {
      return this.form.confirmPassword !== '' && this.form.password !== this.form.confirmPassword;
    },
    isFormValid() {
      return (
        this.form.fullName &&
        this.form.email &&
        !this.emailMismatch &&
        this.passwordValid.length &&
        this.passwordValid.capital &&
        this.passwordValid.special &&
        !this.passwordMismatch
      );
    }
  },
  methods: {
    validatePassword() {
      const pwd = this.form.password;
      this.passwordValid.length = pwd.length >= 8;
      this.passwordValid.capital = /[A-Z]/.test(pwd) && /[a-z]/.test(pwd);
      this.passwordValid.special = /[!@#$%^&*(),.?":{}|<>]/.test(pwd);
    },
    handleSubmit() {
      if (this.isFormValid) {
        console.log("Dati inviati con successo:", this.form);
        alert("Registrazione completata!");
      } else {
        alert("Per favore, controlla i campi del modulo.");
      }
    }
  }
};
</script>

<style scoped>
.container {
  font-family: 'Helvetica Neue', Arial, sans-serif;
  display: flex;
  justify-content: center;
  background-color: #f9f9f9;
  padding: 40px 20px;
}

.form-wrapper {
  background: white;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  max-width: 600px;
  width: 100%;
}

h2 { color: #333; margin-bottom: 5px; }
.subtitle { color: #666; margin-bottom: 25px; font-size: 0.9em; }

.field { margin-bottom: 20px; display: flex; flex-direction: column; }
.row { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }

label { font-weight: bold; margin-bottom: 8px; font-size: 0.85em; color: #444; }
input {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1em;
}

.checkbox-group { margin: 20px 0; }
.checkbox-label { display: block; margin-bottom: 10px; font-size: 0.9em; cursor: pointer; }

.error { color: #d9534f; font-size: 0.75em; margin-top: 5px; }
.password-requirements {
  list-style: none;
  padding: 0;
  margin-top: 10px;
  font-size: 0.75em;
  color: #999;
}
.password-requirements li.met { color: #28a745; text-decoration: line-through; }

.submit-btn {
  width: 100%;
  padding: 15px;
  background-color: #000;
  color: white;
  border: none;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
}
.submit-btn:disabled { background-color: #ccc; cursor: not-allowed; }
.submit-btn:hover:not(:disabled) { background-color: #333; }

@media (max-width: 480px) {
  .row { grid-template-columns: 1fr; }
}
</style>
