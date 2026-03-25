<template>
  <div id="app" class="registration-container">
    <h2>Registrazione Utente</h2>
    <form @submit.prevent="handleSubmit">
      
      <div class="form-group">
        <label>Full Name</label>
        <input type="text" v-model="formData.fullName" required />
      </div>

      <div class="form-group">
        <label>Email Address</label>
        <input type="email" v-model="formData.email" required />
      </div>
      <div class="form-group">
        <label>Confirm Email Address</label>
        <input type="email" v-model="formData.confirmEmail" required />
        <span v-if="emailMismatch" class="error">Le email non corrispondono</span>
      </div>

      <div class="form-group">
        <label>Password</label>
        <input type="password" v-model="formData.password" @input="validatePassword" required />
        <ul class="password-requirements">
          <li :class="{ met: passwordValidation.length }">Minimo 8 caratteri</li>
          <li :class="{ met: passwordValidation.caps }">Almeno una maiuscola</li>
          <li :class="{ met: passwordValidation.special }">Carattere speciale e numero</li>
        </ul>
      </div>
      <div class="form-group">
        <label>Confirm Password</label>
        <input type="password" v-model="formData.confirmPassword" required />
        <span v-if="passwordMismatch" class="error">Le password non corrispondono</span>
      </div>

      <div class="form-group">
        <label>Referrer Code</label>
        <input type="text" v-model="formData.referrerCode" />
      </div>

      <div class="form-group">
        <label>Date of Birth (YYYY/MM/DD)</label>
        <input type="text" v-model="formData.dob" placeholder="1990/01/01" @blur="formatDOB" required />
      </div>

      <div class="form-group">
        <label>Phone Number (e.g. +39 3331234567)</label>
        <input type="tel" v-model="formData.phone" placeholder="+00 0000000000" required />
      </div>

      <div class="checkbox-group">
        <label>
          <input type="checkbox" v-model="formData.optInOffers" />
          Ricevi offerte esclusive
        </label>
      </div>
      <div class="checkbox-group">
        <label>
          <input type="checkbox" v-model="formData.optInLoyalty" />
          Iscriviti al programma fedeltà
        </label>
      </div>

      <button type="submit" :disabled="!isFormValid">Registrati</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      formData: {
        fullName: '',
        email: '',
        confirmEmail: '',
        password: '',
        confirmPassword: '',
        referrerCode: '',
        dob: '',
        phone: '',
        optInOffers: false,
        optInLoyalty: false
      },
      passwordValidation: {
        length: false,
        caps: false,
        special: false
      }
    };
  },
  computed: {
    emailMismatch() {
      return this.formData.confirmEmail && this.formData.email !== this.formData.confirmEmail;
    },
    passwordMismatch() {
      return this.formData.confirmPassword && this.formData.password !== this.formData.confirmPassword;
    },
    isFormValid() {
      return (
        this.formData.fullName &&
        this.formData.email &&
        !this.emailMismatch &&
        this.passwordValidation.length &&
        this.passwordValidation.caps &&
        this.passwordValidation.special &&
        !this.passwordMismatch &&
        this.formData.dob &&
        this.formData.phone
      );
    }
  },
  methods: {
    validatePassword() {
      const p = this.formData.password;
      this.passwordValidation.length = p.length >= 8;
      this.passwordValidation.caps = /[A-Z]/.test(p) && /[a-z]/.test(p);
      this.passwordValidation.special = /[0-9]/.test(p) && /[^A-Za-z0-9]/.test(p);
    },
    formatDOB() {
      const regex = /^\d{4}\/\d{2}\/\d{2}$/;
      if (this.formData.dob && !regex.test(this.formData.dob)) {
        alert("Formato data non valido. Usa YYYY/MM/DD");
        this.formData.dob = '';
      }
    },
    handleSubmit() {
      if (this.isFormValid) {
        console.log("Dati inviati:", JSON.parse(JSON.stringify(this.formData)));
        alert("Registrazione completata con successo.");
      }
    }
  }
};
</script>

<style scoped>
.registration-container {
  max-width: 500px;
  margin: 2rem auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  border: 1px solid #ccc;
  border-radius: 8px;
}
.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}
.form-group label {
  font-weight: bold;
  margin-bottom: 5px;
}
.error {
  color: red;
  font-size: 0.8rem;
  margin-top: 5px;
}
.password-requirements {
  font-size: 0.75rem;
  list-style: none;
  padding: 0;
  margin-top: 5px;
}
.password-requirements li {
  color: red;
}
.password-requirements li.met {
  color: green;
}
.checkbox-group {
  margin-bottom: 10px;
}
button {
  width: 100%;
  padding: 10px;
  background-color: #42b983;
  color: white;
  border: none;
  cursor: pointer;
}
button:disabled {
  background-color: #ccc;
}
</style>
