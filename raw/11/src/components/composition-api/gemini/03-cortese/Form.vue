<template>
  <div class="signup-container">
    <div class="card">
      <div class="header">
        <h1>Crea un nuovo account</h1>
        <p>È facile e veloce.</p>
      </div>
      
      <hr />

      <form @submit.prevent="handleSubmit">
        <div class="row">
          <input v-model="form.firstName" type="text" placeholder="Nome" required />
          <input v-model="form.lastName" type="text" placeholder="Cognome" required />
        </div>

        <label class="section-label">Data di nascita</label>
        <div class="row">
          <select v-model="form.birthDay">
            <option v-for="day in 31" :key="day" :value="day">{{ day }}</option>
          </select>
          <select v-model="form.birthMonth">
            <option v-for="(month, index) in months" :key="index" :value="index + 1">
              {{ month }}
            </option>
          </select>
          <select v-model="form.birthYear">
            <option v-for="year in years" :key="year" :value="year">{{ year }}</option>
          </select>
        </div>

        <label class="section-label">Genere</label>
        <div class="row gender-container">
          <div class="gender-box">
            <label>Donna</label>
            <input type="radio" value="female" v-model="form.gender" />
          </div>
          <div class="gender-box">
            <label>Uomo</label>
            <input type="radio" value="male" v-model="form.gender" />
          </div>
          <div class="gender-box">
            <label>Altro</label>
            <input type="radio" value="custom" v-model="form.gender" />
          </div>
        </div>

        <input v-model="form.email" type="text" placeholder="Numero di cellulare o indirizzo e-mail" required />
        <input v-model="form.password" type="password" placeholder="Nuova password" required />

        <p class="disclaimer">
          Le persone che usano il nostro servizio potrebbero aver caricato le tue informazioni di contatto su Facebook. <a href="#">Scopri di più</a>.
        </p>

        <button type="submit" class="btn-signup">Iscriviti</button>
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
  email: '',
  password: ''
});

// Dati per i selettori della data
const months = [
  'Gen', 'Feb', 'Mar', 'Apr', 'Mag', 'Giu', 
  'Lug', 'Ago', 'Set', 'Ott', 'Nov', 'Dic'
];

const years = computed(() => {
  const currentYear = new Date().getFullYear();
  const list = [];
  for (let i = currentYear; i >= 1905; i--) {
    list.push(i);
  }
  return list;
});

// Funzione di invio
const handleSubmit = () => {
  console.log('Dati inviati:', form);
  alert('Registrazione inviata con successo!');
};
</script>

<style scoped>
.signup-container {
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

.header h1 {
  font-size: 32px;
  margin: 0;
  color: #1c1e21;
}

.header p {
  color: #606770;
  font-size: 15px;
  margin-top: 5px;
}

hr {
  border: 0;
  border-top: 1px solid #dadde1;
  margin: 15px 0;
}

.row {
  display: flex;
  gap: 10px;
  margin-bottom: 12px;
}

input[type="text"],
input[type="password"],
select {
  width: 100%;
  padding: 11px;
  background-color: #f5f6f7;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  font-size: 15px;
  margin-bottom: 10px;
}

.section-label {
  display: block;
  font-size: 12px;
  color: #606770;
  margin-bottom: 5px;
}

.gender-box {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  padding: 8px 10px;
  font-size: 15px;
}

.disclaimer {
  font-size: 11px;
  color: #777;
  line-height: 1.4;
  margin: 15px 0;
}

.btn-signup {
  background-color: #00a400;
  color: white;
  border: none;
  width: 100%;
  padding: 10px;
  font-size: 18px;
  font-weight: bold;
  border-radius: 6px;
  cursor: pointer;
  max-width: 200px;
  display: block;
  margin: 20px auto;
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