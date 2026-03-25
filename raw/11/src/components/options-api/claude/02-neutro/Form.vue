<template>
  <div class="signup-container">
    <!-- Logo Facebook -->
    <div class="logo">
      <h1>facebook</h1>
    </div>

    <!-- Card del form -->
    <div class="signup-card">
      <h2>Create a new account</h2>
      <p class="subtitle">It's quick and easy.</p>

      <form @submit.prevent="handleSubmit">
        <!-- Nome e Cognome -->
        <div class="name-row">
          <input 
            v-model="formData.firstName" 
            type="text" 
            placeholder="First name"
            class="input-field"
          >
          <input 
            v-model="formData.lastName" 
            type="text" 
            placeholder="Last name"
            class="input-field"
          >
        </div>

        <!-- Data di nascita -->
        <div class="field-group">
          <label class="field-label">
            Birthday <span class="info-icon">?</span>
          </label>
          <div class="birthday-row">
            <select v-model="formData.month" class="select-field">
              <option value="">Dec</option>
              <option value="1">Jan</option>
              <option value="2">Feb</option>
              <option value="3">Mar</option>
              <option value="4">Apr</option>
              <option value="5">May</option>
              <option value="6">Jun</option>
              <option value="7">Jul</option>
              <option value="8">Aug</option>
              <option value="9">Sep</option>
              <option value="10">Oct</option>
              <option value="11">Nov</option>
              <option value="12">Dec</option>
            </select>
            <select v-model="formData.day" class="select-field">
              <option value="">4</option>
              <option v-for="day in 31" :key="day" :value="day">{{ day }}</option>
            </select>
            <select v-model="formData.year" class="select-field">
              <option value="">2025</option>
              <option v-for="year in years" :key="year" :value="year">{{ year }}</option>
            </select>
          </div>
        </div>

        <!-- Gender -->
        <div class="field-group">
          <label class="field-label">
            Gender <span class="info-icon">?</span>
          </label>
          <div class="gender-row">
            <label class="radio-label">
              <span>Female</span>
              <input 
                v-model="formData.gender" 
                type="radio" 
                value="female"
                class="radio-input"
              >
            </label>
            <label class="radio-label">
              <span>Male</span>
              <input 
                v-model="formData.gender" 
                type="radio" 
                value="male"
                class="radio-input"
              >
            </label>
            <label class="radio-label">
              <span>Custom</span>
              <input 
                v-model="formData.gender" 
                type="radio" 
                value="custom"
                class="radio-input"
              >
            </label>
          </div>
        </div>

        <!-- Email o telefono -->
        <input 
          v-model="formData.contact" 
          type="text" 
          placeholder="Mobile number or email"
          class="input-field full-width"
        >

        <!-- Password -->
        <input 
          v-model="formData.password" 
          type="password" 
          placeholder="New password"
          class="input-field full-width"
        >

        <!-- Informativa privacy -->
        <p class="privacy-text">
          People who use our service may have uploaded your contact information to Facebook. 
          <a href="#">Learn more</a>
        </p>
        <p class="privacy-text">
          By clicking Sign Up, you agree to our <a href="#">Terms</a>. Learn how we collect, use and share your data in our 
          <a href="#">Privacy Policy</a> and how we use cookies and similar technology in our 
          <a href="#">Cookies Policy</a>. You may receive SMS Notifications from us and can opt out any time.
        </p>

        <!-- Pulsante Sign Up -->
        <button type="submit" class="signup-button">
          Sign Up
        </button>
      </form>

      <!-- Link per login -->
      <a href="#" class="login-link">Already have an account?</a>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FacebookSignupForm',
  
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        month: '',
        day: '',
        year: '',
        gender: '',
        contact: '',
        password: ''
      }
    }
  },
  
  computed: {
    // Genera array di anni (dal 1905 al 2025)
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
    handleSubmit() {
      console.log('Form inviato:', this.formData);
      // Qui puoi aggiungere la logica per inviare i dati
      alert('Account creato con successo!');
    }
  }
}
</script>

<style scoped>
.signup-container {
  min-height: 100vh;
  background-color: #f0f2f5;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  font-family: Helvetica, Arial, sans-serif;
}

.logo h1 {
  color: #1877f2;
  font-size: 56px;
  font-weight: bold;
  margin: 0 0 20px 0;
  letter-spacing: -2px;
}

.signup-card {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1), 0 8px 16px rgba(0, 0, 0, 0.1);
  padding: 20px;
  width: 100%;
  max-width: 432px;
}

.signup-card h2 {
  font-size: 32px;
  font-weight: bold;
  color: #1c1e21;
  margin: 0 0 8px 0;
}

.subtitle {
  color: #606770;
  font-size: 15px;
  margin: 0 0 20px 0;
}

.name-row {
  display: flex;
  gap: 12px;
  margin-bottom: 12px;
}

.input-field {
  padding: 11px;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  font-size: 15px;
  background-color: #f5f6f7;
  flex: 1;
}

.input-field:focus {
  outline: none;
  border-color: #1877f2;
  background-color: white;
}

.full-width {
  width: 100%;
  margin-bottom: 12px;
}

.field-group {
  margin-bottom: 12px;
}

.field-label {
  display: flex;
  align-items: center;
  font-size: 12px;
  color: #606770;
  margin-bottom: 4px;
}

.info-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background-color: #606770;
  color: white;
  font-size: 10px;
  margin-left: 4px;
  cursor: pointer;
}

.birthday-row {
  display: flex;
  gap: 12px;
}

.select-field {
  flex: 1;
  padding: 11px;
  border: 1px solid #ccd0d5;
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

.radio-label {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 11px;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  font-size: 15px;
  cursor: pointer;
}

.radio-label:hover {
  border-color: #1877f2;
}

.radio-input {
  cursor: pointer;
}

.privacy-text {
  font-size: 11px;
  color: #606770;
  line-height: 14px;
  margin: 12px 0;
}

.privacy-text a {
  color: #385898;
  text-decoration: none;
}

.privacy-text a:hover {
  text-decoration: underline;
}

.signup-button {
  background: linear-gradient(#67ae55, #578843);
  background-color: #00a400;
  border: none;
  border-radius: 6px;
  color: white;
  font-size: 18px;
  font-weight: bold;
  padding: 11px 40px;
  cursor: pointer;
  margin: 20px auto;
  display: block;
}

.signup-button:hover {
  background: linear-gradient(#79bc64, #578843);
}

.login-link {
  display: block;
  text-align: center;
  color: #1877f2;
  font-size: 17px;
  font-weight: 500;
  margin-top: 20px;
  text-decoration: none;
}

.login-link:hover {
  text-decoration: underline;
}
</style>