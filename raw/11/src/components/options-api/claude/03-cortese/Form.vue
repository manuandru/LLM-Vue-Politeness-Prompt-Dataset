<template>
  <div class="container">
    <div class="facebook-logo">facebook</div>
    
    <div class="form-card">
      <h1 class="title">Crea un nuovo account</h1>
      <p class="subtitle">È facile e veloce.</p>
      
      <div class="form-container">
        <div class="name-row">
          <input 
            type="text" 
            v-model="formData.firstName"
            placeholder="Nome"
            class="input-field"
          />
          <input 
            type="text" 
            v-model="formData.lastName"
            placeholder="Cognome"
            class="input-field"
          />
        </div>

        <div class="birthday-section">
          <label class="label">
            Data di nascita
            <span class="info-icon">ⓘ</span>
          </label>
          <div class="birthday-row">
            <select v-model="formData.birthMonth" class="select-field">
              <option value="">Dic</option>
              <option value="1">Gen</option>
              <option value="2">Feb</option>
              <option value="3">Mar</option>
              <option value="4">Apr</option>
              <option value="5">Mag</option>
              <option value="6">Giu</option>
              <option value="7">Lug</option>
              <option value="8">Ago</option>
              <option value="9">Set</option>
              <option value="10">Ott</option>
              <option value="11">Nov</option>
              <option value="12">Dic</option>
            </select>
            
            <select v-model="formData.birthDay" class="select-field">
              <option value="">4</option>
              <option v-for="day in 31" :key="day" :value="day">{{ day }}</option>
            </select>
            
            <select v-model="formData.birthYear" class="select-field">
              <option value="">2025</option>
              <option v-for="year in years" :key="year" :value="year">{{ year }}</option>
            </select>
          </div>
        </div>

        <div class="gender-section">
          <label class="label">
            Sesso
            <span class="info-icon">ⓘ</span>
          </label>
          <div class="gender-row">
            <label class="gender-option">
              <span>Femmina</span>
              <input 
                type="radio" 
                v-model="formData.gender" 
                value="female"
                class="radio-input"
              />
            </label>
            
            <label class="gender-option">
              <span>Maschio</span>
              <input 
                type="radio" 
                v-model="formData.gender" 
                value="male"
                class="radio-input"
              />
            </label>
            
            <label class="gender-option">
              <span>Personalizzato</span>
              <input 
                type="radio" 
                v-model="formData.gender" 
                value="custom"
                class="radio-input"
              />
            </label>
          </div>
        </div>

        <input 
          type="text" 
          v-model="formData.contact"
          placeholder="Numero di cellulare o e-mail"
          class="input-field full-width"
        />

        <input 
          type="password" 
          v-model="formData.password"
          placeholder="Nuova password"
          class="input-field full-width"
        />

        <p class="disclaimer">
          Le persone che usano il nostro servizio potrebbero aver caricato le tue informazioni di contatto su Facebook.
          <a href="#" class="link">Scopri di più</a>
        </p>

        <p class="terms">
          Cliccando su Iscriviti, accetti i nostri <a href="#" class="link">Termini</a>. 
          Scopri come raccogliamo, utilizziamo e condividiamo i tuoi dati nella nostra 
          <a href="#" class="link">Normativa sui dati</a> e come utilizziamo i cookie e 
          tecnologie simili nella nostra <a href="#" class="link">Normativa sui cookie</a>. 
          Potresti ricevere notifiche via SMS da noi e puoi disattivare questa opzione in qualsiasi momento.
        </p>

        <button @click="handleSubmit" class="submit-button">Iscriviti</button>

        <a href="#" class="login-link">Hai già un account?</a>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FacebookSignUpForm',
  
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        birthMonth: '',
        birthDay: '',
        birthYear: '',
        gender: '',
        contact: '',
        password: ''
      }
    };
  },
  
  computed: {
    // Genera un array di anni dal 2025 al 1905
    years() {
      const currentYear = 2025;
      const years = [];
      for (let year = currentYear; year >= 1905; year--) {
        years.push(year);
      }
      return years;
    }
  },
  
  methods: {
    // Gestisce l'invio del form
    handleSubmit() {
      console.log('Dati del form:', this.formData);
      alert('Registrazione completata!');
    }
  }
};
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.container {
  min-height: 100vh;
  background-color: #f0f2f5;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

.facebook-logo {
  font-size: 56px;
  font-weight: bold;
  color: #1877f2;
  margin-bottom: 30px;
  font-family: 'Klavika', sans-serif;
}

.form-card {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 20px;
  width: 100%;
  max-width: 432px;
}

.title {
  font-size: 32px;
  font-weight: bold;
  color: #1c1e21;
  text-align: center;
  margin-bottom: 8px;
}

.subtitle {
  font-size: 15px;
  color: #606770;
  text-align: center;
  margin-bottom: 20px;
}

.form-container {
  width: 100%;
}

.name-row {
  display: flex;
  gap: 12px;
  margin-bottom: 12px;
}

.input-field {
  width: 100%;
  padding: 11px;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  font-size: 15px;
  background-color: #f5f6f7;
}

.input-field:focus {
  outline: none;
  border-color: #1877f2;
  background-color: white;
}

.full-width {
  margin-bottom: 12px;
}

.birthday-section,
.gender-section {
  margin-bottom: 12px;
}

.label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: #606770;
  margin-bottom: 6px;
}

.info-icon {
  color: #606770;
  font-size: 12px;
}

.birthday-row {
  display: flex;
  gap: 12px;
}

.select-field {
  flex: 1;
  padding: 11px;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  font-size: 15px;
  background-color: white;
  cursor: pointer;
}

.select-field:focus {
  outline: none;
  border-color: #1877f2;
}

.gender-row {
  display: flex;
  gap: 12px;
}

.gender-option {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 11px;
  border: 1px solid #dddfe2;
  border-radius: 5px;
  font-size: 15px;
  cursor: pointer;
}

.gender-option:hover {
  border-color: #ccd0d5;
}

.radio-input {
  cursor: pointer;
  width: 20px;
  height: 20px;
}

.disclaimer {
  font-size: 11px;
  color: #606770;
  margin-bottom: 12px;
}

.terms {
  font-size: 11px;
  color: #606770;
  line-height: 14px;
  margin-bottom: 20px;
}

.link {
  color: #385898;
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

.submit-button {
  width: 194px;
  padding: 11px 20px;
  margin: 0 auto 20px;
  display: block;
  background: linear-gradient(#67ae55, #578843);
  border: none;
  border-radius: 6px;
  font-size: 18px;
  font-weight: bold;
  color: white;
  cursor: pointer;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}

.submit-button:hover {
  background: linear-gradient(#5d9c4a, #4e7838);
}

.login-link {
  display: block;
  text-align: center;
  color: #1877f2;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
}

.login-link:hover {
  text-decoration: underline;
}
</style>