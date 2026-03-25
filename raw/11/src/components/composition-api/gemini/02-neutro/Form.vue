<template>
  <div class="registration-container">
    <div class="card">
      <header>
        <h1>Crea un nuovo account</h1>
        <p>È facile e veloce.</p>
      </header>

      <hr />

      <form @submit.prevent="handleSubmit">
        <div class="row">
          <input v-model="form.firstName" type="text" placeholder="Nome" required />
          <input v-model="form.lastName" type="text" placeholder="Cognome" required />
        </div>

        <label class="field-label">Data di nascita <span class="help-icon">?</span></label>
        <div class="row date-selectors">
          <select v-model="form.birthDay">
            <option v-for="d in 31" :key="d" :value="d">{{ d }}</option>
          </select>
          <select v-model="form.birthMonth">
            <option v-for="(m, index) in months" :key="index" :value="index + 1">{{ m }}</option>
          </select>
          <select v-model="form.birthYear">
            <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
          </select>
        </div>

        <label class="field-label">Genere <span class="help-icon">?</span></label>
        <div class="row gender-selectors">
          <div class="radio-box">
            <label>Donna</label>
            <input type="radio" v-model="form.gender" value="female" />
          </div>
          <div class="radio-box">
            <label>Uomo</label>
            <input type="radio" v-model="form.gender" value="male" />
          </div>
          <div class="radio-box">
            <label>Altro</label>
            <input type="radio" v-model="form.gender" value="custom" />
          </div>
        </div>

        <input v-model="form.contact" type="text" placeholder="Numero di cellulare o indirizzo e-mail" required />
        <input v-model="form.password" type="password" placeholder="Nuova password" required />

        <p class="disclaimer">
          Facendo clic su Iscriviti, accetti le nostre <a href="#">Condizioni</a>. 
          Scopri in che modo raccogliamo, usiamo e condividiamo i tuoi dati nella nostra 
          <a href="#">Informativa sulla privacy</a>.
        </p>

        <div class="button-container">
          <button type="submit" class="signup-button">Iscriviti</button>
        </div>
      </form>

      <div class="footer-link">
        <a href="#">Hai già un account?</a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue';

// Stato reattivo del modulo
const form = reactive({
  firstName: '',
  lastName: '',
  birthDay: 24,
  birthMonth: 12,
  birthYear: 2025,
  gender: '',
  contact: '',
  password: ''
});

const months = [
  'Gen', 'Feb', 'Mar', 'Apr', 'Mag', 'Giu', 
  'Lug', 'Ago', 'Set', 'Ott', 'Nov', 'Dic'
];

// Genera una lista di anni (dal 2025 a scendere)
const years = computed(() => {
  const currentYear = new Date().getFullYear();
  const yearsArray = [];
  for (let i = currentYear; i >= 1905; i--) {
    yearsArray.push(i);
  }
  return yearsArray;
});

const handleSubmit = () => {
  console.log('Dati inviati:', { ...form });
  alert('Registrazione inviata! Controlla la console.');
};
</script>

<style scoped>
.registration-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #f0f2f5;
  font-family: Arial, sans-serif;
}

.card {
  background: white;
  padding: 16px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1), 0 8px 16px rgba(0, 0, 0, 0.1);
  width: 432px;
}

header h1 {
  font-size: 32px;
  margin-bottom: 0;
}

header p {
  color: #606770;
  margin-top: 4px;
}

hr {
  border: 0;
  border-top: 1px solid #dadde1;
  margin: 15px 0;
}

form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.row {
  display: flex;
  gap: 10px;
}

input[type="text"],
input[type="password"],
select {
  padding: 11px;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  background-color: #f5f6f7;
  font-size: 15px;
  width: 100%;
}

.field-label {
  font-size: 12px;
  color: #606770;
  margin-bottom: -5px;
}

.help-icon {
  background: #606770;
  color: white;
  border-radius: 50%;
  padding: 0 4px;
  font-size: 10px;
  cursor: pointer;
}

.radio-box {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  padding: 8px 10px;
}

.disclaimer {
  font-size: 11px;
  color: #777;
  line-height: 1.4;
}

.button-container {
  text-align: center;
}

.signup-button {
  background-color: #00a400;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 18px;
  font-weight: bold;
  padding: 10px 60px;
  cursor: pointer;
  margin: 10px 0;
}

.signup-button:hover {
  background-color: #008c00;
}

.footer-link {
  text-align: center;
  margin-top: 10px;
}

.footer-link a {
  color: #1877f2;
  text-decoration: none;
  font-size: 17px;
}
</style>