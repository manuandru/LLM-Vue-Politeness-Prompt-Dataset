<template>
  <div id="app" class="container">
    <div class="card">
      <h1 class="logo">facebook</h1>

      <div class="form-container">
        <h2>Crea un nuovo account</h2>
        <p class="subtitle">È veloce e facile.</p>
        <hr />

        <form @submit.prevent="handleSubmit">
          <div class="row">
            <input type="text" v-model="formData.firstName" placeholder="Nome" required />
            <input type="text" v-model="formData.lastName" placeholder="Cognome" required />
          </div>

          <label class="label-title">Compleanno <span class="info-icon">?</span></label>
          <div class="row">
            <select v-model="formData.birthDay">
              <option v-for="d in 31" :key="d" :value="d">{{ d }}</option>
            </select>
            <select v-model="formData.birthMonth">
              <option v-for="(m, index) in months" :key="index" :value="index + 1">{{ m }}</option>
            </select>
            <select v-model="formData.birthYear">
              <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
            </select>
          </div>

          <label class="label-title">Genere <span class="info-icon">?</span></label>
          <div class="row gender-container">
            <div class="gender-box">
              <label>Donna</label>
              <input type="radio" value="Donna" v-model="formData.gender" />
            </div>
            <div class="gender-box">
              <label>Uomo</label>
              <input type="radio" value="Uomo" v-model="formData.gender" />
            </div>
            <div class="gender-box">
              <label>Altro</label>
              <input type="radio" value="Altro" v-model="formData.gender" />
            </div>
          </div>

          <input type="text" v-model="formData.emailOrPhone" placeholder="Numero di cellulare o indirizzo e-mail" required />
          <input type="password" v-model="formData.password" placeholder="Nuova password" required />

          <p class="legal-text">
            Le persone che usano i nostri servizi potrebbero aver caricato le tue informazioni di contatto su Facebook. <a href="#">Scopri di più.</a>
          </p>
          <p class="legal-text">
            Cliccando su Iscriviti, accetti i nostri <a href="#">Termini</a>, l'Informativa sulla privacy e l'Informativa sui cookie.
          </p>

          <button type="submit" class="signup-btn">Iscriviti</button>
        </form>

        <div class="footer-link">
          <a href="#">Hai già un account?</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  // Dati dell'applicazione (Options API)
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        birthDay: 4,
        birthMonth: 12,
        birthYear: 2025,
        gender: '',
        emailOrPhone: '',
        password: ''
      },
      months: ['Gen', 'Feb', 'Mar', 'Apr', 'Mag', 'Giu', 'Lug', 'Ago', 'Set', 'Ott', 'Nov', 'Dic']
    };
  },
  
  // Logica per calcolare gli anni dinamicamente
  computed: {
    years() {
      const currentYear = new Date().getFullYear();
      const yearsArray = [];
      for (let i = currentYear; i >= 1905; i--) {
        yearsArray.push(i);
      }
      return yearsArray;
    }
  },

  // Azioni
  methods: {
    handleSubmit() {
      console.log("Dati inviati:", this.formData);
      alert("Registrazione inviata con successo!");
    }
  }
};
</script>

<style scoped>
/* Stili per replicare il design dell'immagine */
.container {
  font-family: Arial, Helvetica, sans-serif;
  background-color: #f0f2f5;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.logo {
  color: #1877f2;
  font-size: 50px;
  text-align: center;
  margin-bottom: 20px;
}

.card {
  width: 432px;
}

.form-container {
  background: #fff;
  padding: 16px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1), 0 8px 16px rgba(0, 0, 0, 0.1);
}

h2 { margin: 0; font-size: 25px; }
.subtitle { color: #606770; font-size: 15px; margin-bottom: 10px; }
hr { border: 0; border-top: 1px solid #dadde1; margin: 15px 0; }

.row { display: flex; gap: 10px; margin-bottom: 12px; }

input[type="text"], 
input[type="password"], 
select {
  width: 100%;
  padding: 11px;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  background-color: #f5f6f7;
  font-size: 15px;
}

.label-title {
  display: block;
  font-size: 12px;
  color: #606770;
  margin-bottom: 5px;
}

.info-icon {
  background: #606770;
  color: white;
  border-radius: 50%;
  width: 14px;
  height: 14px;
  display: inline-block;
  text-align: center;
  font-size: 10px;
}

.gender-box {
  flex: 1;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  padding: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.legal-text {
  font-size: 11px;
  color: #777;
  margin-top: 10px;
}

.signup-btn {
  background-color: #00a400;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 18px;
  font-weight: bold;
  padding: 10px 60px;
  display: block;
  margin: 20px auto;
  cursor: pointer;
}

.footer-link {
  text-align: center;
  margin-top: 10px;
}

.footer-link a {
  color: #1877f2;
  text-decoration: none;
}
</style>