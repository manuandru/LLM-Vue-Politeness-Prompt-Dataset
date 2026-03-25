<template>
  <div class="signup-container">
    <div class="header">
      <img src="https://static.xx.fbcdn.net/rsrc.php/y1/r/4l_v2qe4-ge.svg" alt="Facebook" class="fb-logo">
    </div>

    <div class="card">
      <div class="card-header">
        <h2>Crea un nuovo account</h2>
        <p>È facile e veloce.</p>
      </div>

      <hr>

      <form @submit.prevent="handleSubmit">
        <div class="row">
          <input type="text" v-model="formData.firstName" placeholder="Nome" required>
          <input type="text" v-model="formData.lastName" placeholder="Cognome" required>
        </div>

        <div class="field-label">Data di nascita <span class="help-icon">?</span></div>
        <div class="row">
          <select v-model="formData.birthMonth">
            <option v-for="month in months" :key="month" :value="month">{{ month }}</option>
          </select>
          <select v-model="formData.birthDay">
            <option v-for="day in 31" :key="day" :value="day">{{ day }}</option>
          </select>
          <select v-model="formData.birthYear">
            <option v-for="year in years" :key="year" :value="year">{{ year }}</option>
          </select>
        </div>

        <div class="field-label">Genere <span class="help-icon">?</span></div>
        <div class="row gender-container">
          <label class="gender-box">
            Donna <input type="radio" value="Female" v-model="formData.gender">
          </label>
          <label class="gender-box">
            Uomo <input type="radio" value="Male" v-model="formData.gender">
          </label>
          <label class="gender-box">
            Altro <input type="radio" value="Custom" v-model="formData.gender">
          </label>
        </div>

        <input type="text" v-model="formData.contact" placeholder="Numero di cellulare o e-mail" class="full-width">
        <input type="password" v-model="formData.password" placeholder="Nuova password" class="full-width">

        <p class="disclaimer">
          Le persone che usano il nostro servizio potrebbero aver caricato le tue informazioni di contatto su Facebook. <a href="#">Scopri di più</a>.
        </p>
        <p class="disclaimer">
          Cliccando su Iscriviti, accetti i nostri <a href="#">Termini</a>, l'Informativa sulla privacy e l'Informativa sui cookie.
        </p>

        <button type="submit" class="signup-btn">Iscriviti</button>
        
        <div class="login-link">
          <a href="#">Hai già un account?</a>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'RegisterForm',
  // Qui definiamo i dati del componente (Options API)
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        birthMonth: 'Dic',
        birthDay: 24,
        birthYear: 2025,
        gender: '',
        contact: '',
        password: ''
      },
      months: ['Gen', 'Feb', 'Mar', 'Apr', 'Mag', 'Giu', 'Lug', 'Ago', 'Set', 'Ott', 'Nov', 'Dic']
    };
  },
  // Calcoliamo la lista degli anni dinamicamente
  computed: {
    years() {
      const currentYear = new Date().getFullYear();
      const yearsList = [];
      for (let i = currentYear; i >= 1905; i--) {
        yearsList.push(i);
      }
      return yearsList;
    }
  },
  methods: {
    handleSubmit() {
      console.log("Dati inviati:", this.formData);
      alert("Registrazione effettuata con successo!");
    }
  }
};
</script>

<style scoped>
/* Reset e Sfondo */
.signup-container {
  background-color: #f0f2f5;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: Arial, sans-serif;
  padding-top: 20px;
}

.fb-logo { height: 40px; margin-bottom: 20px; }

/* Card Bianca */
.card {
  background: white;
  padding: 16px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1), 0 8px 16px rgba(0, 0, 0, 0.1);
  width: 432px;
}

.card-header { text-align: center; }
.card-header h2 { margin: 0; font-size: 25px; }
.card-header p { color: #606770; margin: 5px 0 15px; }

hr { border: 0; border-top: 1px solid #dadde1; margin-bottom: 16px; }

/* Input e Formattazione Row */
.row { display: flex; gap: 10px; margin-bottom: 12px; }

input[type="text"], 
input[type="password"], 
select {
  background: #f5f6f7;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  padding: 11px;
  font-size: 15px;
  width: 100%;
}

.full-width { margin-bottom: 12px; box-sizing: border-box; }

/* Etichette e Icone */
.field-label {
  font-size: 12px;
  color: #606770;
  margin-bottom: 5px;
}

.help-icon {
  display: inline-block;
  background: #606770;
  color: white;
  border-radius: 50%;
  width: 14px;
  height: 14px;
  text-align: center;
  font-size: 10px;
  cursor: pointer;
}

/* Radio Buttons Stile Facebook */
.gender-box {
  border: 1px solid #dddfe2;
  border-radius: 5px;
  padding: 10px;
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 15px;
}

/* Testi e Bottone */
.disclaimer { font-size: 11px; color: #777; line-height: 1.3; }
.disclaimer a { color: #385898; text-decoration: none; }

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

.login-link { text-align: center; margin-top: 10px; }
.login-link a { text-decoration: none; color: #1877f2; }
</style>