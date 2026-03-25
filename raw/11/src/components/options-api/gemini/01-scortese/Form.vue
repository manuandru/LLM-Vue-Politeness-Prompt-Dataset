<template>
  <div id="app" class="container">
    <div class="card">
      <div class="header">
        <h1>facebook</h1>
      </div>
      
      <div class="form-container">
        <h2>Crea un nuovo account</h2>
        <p>È facile e veloce.</p>
        <hr />

        <form @submit.prevent="handleSubmit">
          <div class="row">
            <input type="text" v-model="formData.firstName" placeholder="Nome" required />
            <input type="text" v-model="formData.lastName" placeholder="Cognome" required />
          </div>

          <label class="section-label">Data di nascita</label>
          <div class="row">
            <select v-model="formData.birthDay">
              <option v-for="d in 31" :key="d" :value="d">{{ d }}</option>
            </select>
            <select v-model="formData.birthMonth">
              <option v-for="(m, index) in months" :key="index" :value="index">{{ m }}</option>
            </select>
            <select v-model="formData.birthYear">
              <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
            </select>
          </div>

          <label class="section-label">Genere</label>
          <div class="row gender-row">
            <label class="radio-container">Donna 
              <input type="radio" value="female" v-model="formData.gender" />
            </label>
            <label class="radio-container">Uomo 
              <input type="radio" value="male" v-model="formData.gender" />
            </label>
            <label class="radio-container">Altro 
              <input type="radio" value="custom" v-model="formData.gender" />
            </label>
          </div>

          <input type="text" v-model="formData.contact" placeholder="Numero di cellulare o indirizzo e-mail" required />
          <input type="password" v-model="formData.password" placeholder="Nuova password" required />

          <p class="disclaimer">
            Facendo clic su Iscriviti, accetti i nostri Termini, l'Informativa sulla privacy e l'Informativa sui cookie.
          </p>

          <button type="submit" class="btn-signup">Iscriviti</button>
        </form>

        <a href="#" class="already-account">Hai già un account?</a>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  // Dati reattivi (Options API)
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        birthDay: 24,
        birthMonth: 11, // Dicembre (index 11)
        birthYear: 2025,
        gender: '',
        contact: '',
        password: ''
      },
      months: [
        'Gen', 'Feb', 'Mar', 'Apr', 'Mag', 'Giu', 
        'Lug', 'Ago', 'Set', 'Ott', 'Nov', 'Dic'
      ]
    };
  },
  
  // Logica calcolata per gli anni (es. ultimi 100 anni)
  computed: {
    years() {
      const currentYear = new Date().getFullYear();
      const yearsArray = [];
      for (let i = currentYear; i >= currentYear - 100; i--) {
        yearsArray.push(i);
      }
      return yearsArray;
    }
  },

  // Metodi
  methods: {
    handleSubmit() {
      console.log("Dati inviati:", this.formData);
      alert("Registrazione completata (controlla la console)!");
    }
  }
};
</script>

<style scoped>
/* CSS di base per emulare il design */
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #f0f2f5;
  font-family: Arial, sans-serif;
}

.header h1 {
  color: #1877f2;
  font-size: 40px;
  text-align: center;
  margin-bottom: 20px;
}

.card {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  width: 432px;
}

h2 { margin-bottom: 0; }
p { color: #606770; font-size: 15px; }

.row {
  display: flex;
  gap: 10px;
  margin-bottom: 12px;
}

input[type="text"], input[type="password"], select {
  width: 100%;
  padding: 11px;
  background-color: #f5f6f7;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  box-sizing: border-box;
}

.section-label {
  display: block;
  font-size: 12px;
  color: #606770;
  margin-bottom: 5px;
}

.gender-row {
  border: 1px solid #dddfe2;
  border-radius: 5px;
  padding: 8px;
  justify-content: space-between;
}

.radio-container {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 15px;
}

.disclaimer {
  font-size: 11px;
  color: #777;
  margin: 15px 0;
}

.btn-signup {
  background-color: #00a400;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 18px;
  padding: 10px 40px;
  font-weight: bold;
  cursor: pointer;
  display: block;
  margin: 0 auto;
}

.already-account {
  display: block;
  text-align: center;
  margin-top: 15px;
  color: #1877f2;
  text-decoration: none;
}
</style>