<template>
  <div class="facebook-container">
    <div class="card">
      <header>
        <h1>facebook</h1>
      </header>

      <div class="form-box">
        <h2>Crea un nuovo account</h2>
        <p>È facile e veloce.</p>
        <hr />

        <form @submit.prevent="handleSignUp">
          <div class="row">
            <input v-model="form.firstName" type="text" placeholder="Nome" required />
            <input v-model="form.lastName" type="text" placeholder="Cognome" required />
          </div>

          <label class="field-label">Compleanno <span class="help">?</span></label>
          <div class="row">
            <select v-model="form.birthDay">
              <option v-for="d in 31" :key="d" :value="d">{{ d }}</option>
            </select>
            <select v-model="form.birthMonth">
              <option v-for="(m, index) in months" :key="index" :value="index">{{ m }}</option>
            </select>
            <select v-model="form.birthYear">
              <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
            </select>
          </div>

          <label class="field-label">Genere <span class="help">?</span></label>
          <div class="row gender-row">
            <label class="radio-container">
              Donna
              <input type="radio" value="female" v-model="form.gender" />
            </label>
            <label class="radio-container">
              Uomo
              <input type="radio" value="male" v-model="form.gender" />
            </label>
            <label class="radio-container">
              Personalizzato
              <input type="radio" value="custom" v-model="form.gender" />
            </label>
          </div>

          <input v-model="form.emailOrPhone" type="text" placeholder="Numero di cellulare o e-mail" required />
          <input v-model="form.password" type="password" placeholder="Nuova password" required />

          <p class="disclaimer">
            Le persone che usano il nostro servizio potrebbero aver caricato le tue informazioni di contatto su Facebook. <a href="#">Scopri di più.</a>
          </p>
          <p class="disclaimer">
            Cliccando su Iscriviti, accetti i nostri <a href="#">Termini</a>, l' <a href="#">Informativa sulla privacy</a> e l' <a href="#">Informativa sui cookie</a>.
          </p>

          <button type="submit" class="btn-signup">Iscriviti</button>
        </form>

        <div class="footer-link">
          <a href="#">Hai già un account?</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

// Stato del modulo (Reattivo)
const form = reactive({
  firstName: '',
  lastName: '',
  birthDay: 24,
  birthMonth: 11, // Dicembre (0-indexed)
  birthYear: 2025,
  gender: '',
  emailOrPhone: '',
  password: ''
});

// Dati per i selettori
const months = ["Gen", "Feb", "Mar", "Apr", "Mag", "Giu", "Lug", "Ago", "Set", "Ott", "Nov", "Dic"];
const currentYear = new Date().getFullYear();
const years = Array.from({ length: 100 }, (_, i) => currentYear - i);

// Funzione di invio
const handleSignUp = () => {
  console.log("Dati inviati:", JSON.stringify(form, null, 2));
  alert("Registrazione inviata! Controlla la console.");
};
</script>

<style scoped>
/* Reset e Background */
.facebook-container {
  background-color: #f0f2f5;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: Helvetica, Arial, sans-serif;
  padding-top: 40px;
}

h1 { color: #1877f2; font-size: 60px; margin-bottom: 20px; }

/* Card Form */
.card {
  background: white;
  width: 432px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1), 0 8px 16px rgba(0, 0, 0, 0.1);
  padding: 16px;
}

h2 { font-size: 25px; margin-bottom: 0; }
p { color: #606770; font-size: 15px; margin-top: 5px; }
hr { border: 0; border-top: 1px solid #dadde1; margin: 15px 0; }

/* Campi Input */
input[type="text"], input[type="password"], select {
  width: 100%;
  padding: 11px;
  margin: 5px 0;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  background-color: #f5f6f7;
  font-size: 15px;
}

.row { display: flex; gap: 10px; margin-bottom: 10px; }

.field-label {
  display: block;
  font-size: 12px;
  color: #606770;
  margin-top: 10px;
}

.help {
  display: inline-block;
  width: 12px;
  height: 12px;
  background: #606770;
  color: white;
  border-radius: 50%;
  text-align: center;
  font-size: 10px;
  cursor: help;
}

/* Radio Buttons Estetica Facebook */
.radio-container {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  font-size: 15px;
}

/* Bottone Signup */
.btn-signup {
  background-color: #00a400;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 18px;
  font-weight: bold;
  padding: 10px 60px;
  margin: 20px auto;
  display: block;
  cursor: pointer;
}

.disclaimer { font-size: 11px; color: #777; line-height: 1.3; }
.footer-link { text-align: center; margin-top: 10px; }
.footer-link a { color: #1877f2; text-decoration: none; font-size: 17px; }
</style>