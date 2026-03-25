<template>
  <div class="registration-container">
    <div class="form-card">
      <h2>Crea il tuo Account</h2>
      <p class="subtitle">Iscriviti per offerte esclusive e premi fedeltà.</p>

      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <label for="fullName">Nome Completo</label>
          <input 
            type="text" 
            id="fullName" 
            v-model="formData.fullName" 
            placeholder="Esempio: Mario Rossi"
            required
          />
        </div>

        <div class="row">
          <div class="form-group">
            <label for="email">Email</label>
            <input type="email" id="email" v-model="formData.email" required />
          </div>
          <div class="form-group">
            <label for="confirmEmail">Conferma Email</label>
            <input 
              type="email" 
              id="confirmEmail" 
              v-model="formData.confirmEmail" 
              :class="{ 'input-error': emailMismatch }"
              required 
            />
            <span v-if="emailMismatch" class="error-text">Le email non corrispondono</span>
          </div>
        </div>

        <div class="row">
          <div class="form-group">
            <label for="password">Password</label>
            <input type="password" id="password" v-model="formData.password" required />
            <ul class="password-check">
              <li :class="{ 'valid': passValidation.length }">Min. 8 caratteri</li>
              <li :class="{ 'valid': passValidation.upper }">Maiuscola</li>
              <li :class="{ 'valid': passValidation.lower }">Minuscola</li>
              <li :class="{ 'valid': passValidation.special }">Carattere speciale (@$!%*?&)</li>
            </ul>
          </div>
          <div class="form-group">
            <label for="confirmPassword">Conferma Password</label>
            <input 
              type="password" 
              id="confirmPassword" 
              v-model="formData.confirmPassword" 
              :class="{ 'input-error': passMismatch }"
              required 
            />
            <span v-if="passMismatch" class="error-text">Le password non corrispondono</span>
          </div>
        </div>

        <hr />

        <div class="row">
          <div class="form-group">
            <label for="dob">Data di Nascita</label>
            <input type="date" id="dob" v-model="formData.dob" />
          </div>
          <div class="form-group">
            <label for="phone">Numero di Telefono</label>
            <input type="tel" id="phone" v-model="formData.phone" placeholder="+39..." />
          </div>
        </div>

        <div class="form-group">
          <label for="referrer">Codice Referrer (Opzionale)</label>
          <input type="text" id="referrer" v-model="formData.referrerCode" />
        </div>

        <div class="checkbox-group">
          <label class="checkbox-container">
            <input type="checkbox" v-model="formData.offers">
            Desidero ricevere offerte esclusive e novità via email.
          </label>
          <label class="checkbox-container">
            <input type="checkbox" v-model="formData.loyalty">
            Iscrivimi al programma Loyalty Reward per accumulare punti.
          </label>
        </div>

        <button type="submit" :disabled="!isFormValid">Registrati</button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue';

// Stato del modulo
const formData = reactive({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  dob: '',
  phone: '',
  referrerCode: '',
  offers: false,
  loyalty: false
});

// Validazione Password (Requisiti di sicurezza)
const passValidation = computed(() => {
  const p = formData.password;
  return {
    length: p.length >= 8,
    upper: /[A-Z]/.test(p),
    lower: /[a-z]/.test(p),
    special: /[@$!%*?&]/.test(p)
  };
});

// Controlli di corrispondenza
const emailMismatch = computed(() => {
  return formData.confirmEmail !== '' && formData.email !== formData.confirmEmail;
});

const passMismatch = computed(() => {
  return formData.confirmPassword !== '' && formData.password !== formData.confirmPassword;
});

// Validazione totale del form
const isFormValid = computed(() => {
  const v = passValidation.value;
  return (
    formData.fullName &&
    formData.email &&
    !emailMismatch.value &&
    v.length && v.upper && v.lower && v.special &&
    !passMismatch.value
  );
});

const handleSubmit = () => {
  if (isFormValid.value) {
    console.log('Dati inviati con successo:', JSON.parse(JSON.stringify(formData)));
    alert('Registrazione completata!');
  } else {
    alert('Per favore, correggi gli errori nel modulo.');
  }
};
</script>

<style scoped>
.registration-container {
  font-family: 'Inter', sans-serif;
  display: flex;
  justify-content: center;
  padding: 40px 20px;
  background-color: #f9f9f9;
  min-height: 100vh;
}

.form-card {
  background: white;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  max-width: 600px;
  width: 100%;
}

h2 { color: #333; margin-bottom: 5px; }
.subtitle { color: #666; margin-bottom: 25px; font-size: 0.9rem; }

.form-group { margin-bottom: 15px; display: flex; flex-direction: column; }
label { font-weight: 600; margin-bottom: 5px; font-size: 0.85rem; }

input[type="text"], input[type="email"], input[type="password"], input[type="date"], input[type="tel"] {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.row { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }

.password-check {
  list-style: none;
  padding: 0;
  margin-top: 8px;
  font-size: 0.75rem;
  color: #999;
}

.password-check li.valid { color: #2ecc71; text-decoration: line-through; }

.input-error { border-color: #e74c3c !important; }
.error-text { color: #e74c3c; font-size: 0.75rem; margin-top: 5px; }

.checkbox-group { margin: 20px 0; }
.checkbox-container { display: flex; align-items: center; gap: 10px; font-size: 0.85rem; margin-bottom: 10px; cursor: pointer; }

button {
  width: 100%;
  padding: 12px;
  background-color: #2c3e50;
  color: white;
  border: none;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
}

button:disabled { background-color: #bdc3c7; cursor: not-allowed; }
button:hover:not(:disabled) { background-color: #34495e; }

hr { border: 0; border-top: 1px solid #eee; margin: 20px 0; }
</style>