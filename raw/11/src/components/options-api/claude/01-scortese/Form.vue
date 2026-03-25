<template>
  <div class="container">
    <div class="logo">facebook</div>
    
    <div class="form-card">
      <h1>Create a new account</h1>
      <p class="subtitle">It's quick and easy.</p>
      
      <div class="divider"></div>
      
      <div class="name-row">
        <input 
          type="text" 
          v-model="form.firstName" 
          placeholder="First name"
          class="input-field half"
        />
        <input 
          type="text" 
          v-model="form.lastName" 
          placeholder="Last name"
          class="input-field half"
        />
      </div>
      
      <div class="label-with-icon">
        Birthday <span class="info-icon">ⓘ</span>
      </div>
      
      <div class="birthday-row">
        <select v-model="form.month" class="select-field">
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
        
        <select v-model="form.day" class="select-field">
          <option value="">4</option>
          <option v-for="d in 31" :key="d" :value="d">{{ d }}</option>
        </select>
        
        <select v-model="form.year" class="select-field">
          <option value="">2025</option>
          <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
        </select>
      </div>
      
      <div class="label-with-icon">
        Gender <span class="info-icon">ⓘ</span>
      </div>
      
      <div class="gender-row">
        <label class="gender-option">
          <span>Female</span>
          <input type="radio" v-model="form.gender" value="female" />
        </label>
        <label class="gender-option">
          <span>Male</span>
          <input type="radio" v-model="form.gender" value="male" />
        </label>
        <label class="gender-option">
          <span>Custom</span>
          <input type="radio" v-model="form.gender" value="custom" />
        </label>
      </div>
      
      <input 
        type="text" 
        v-model="form.contact" 
        placeholder="Mobile number or email"
        class="input-field full"
      />
      
      <input 
        type="password" 
        v-model="form.password" 
        placeholder="New password"
        class="input-field full"
      />
      
      <p class="info-text">
        People who use our service may have uploaded your contact information to Facebook. 
        <a href="#" class="link">Learn more</a>
      </p>
      
      <p class="terms-text">
        By clicking Sign Up, you agree to our <a href="#" class="link">Terms</a>. 
        Learn how we collect, use and share your data in our 
        <a href="#" class="link">Privacy Policy</a> and how we use cookies and similar technology in our 
        <a href="#" class="link">Cookies Policy</a>. You may receive SMS Notifications from us and can opt out any time.
      </p>
      
      <button @click="handleSignUp" class="sign-up-btn">Sign Up</button>
      
      <a href="#" class="login-link">Already have an account?</a>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FacebookSignUpForm',
  data() {
    return {
      form: {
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
    years() {
      const currentYear = 2025;
      const years = [];
      for (let i = currentYear; i >= currentYear - 100; i--) {
        years.push(i);
      }
      return years;
    }
  },
  methods: {
    handleSignUp() {
      console.log('Form Data:', this.form);
      alert('Sign Up clicked! Check console for form data.');
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  min-height: 100vh;
  background-color: #f0f2f5;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  font-family: Helvetica, Arial, sans-serif;
}

.logo {
  font-size: 60px;
  font-weight: bold;
  color: #1877f2;
  margin-bottom: 20px;
}

.form-card {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1), 0 8px 16px rgba(0, 0, 0, 0.1);
  padding: 20px;
  width: 100%;
  max-width: 432px;
}

h1 {
  font-size: 32px;
  font-weight: bold;
  color: #1c1e21;
  margin: 0 0 8px 0;
  text-align: center;
}

.subtitle {
  color: #606770;
  font-size: 15px;
  text-align: center;
  margin: 0 0 20px 0;
}

.divider {
  height: 1px;
  background-color: #dadde1;
  margin-bottom: 16px;
}

.name-row {
  display: flex;
  gap: 12px;
  margin-bottom: 10px;
}

.input-field {
  padding: 11px;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  font-size: 15px;
  background-color: #f5f6f7;
}

.input-field:focus {
  outline: none;
  border-color: #1877f2;
  background-color: white;
}

.input-field.half {
  flex: 1;
}

.input-field.full {
  width: 100%;
  margin-bottom: 10px;
}

.label-with-icon {
  color: #606770;
  font-size: 12px;
  margin: 10px 0 6px 0;
  font-weight: 600;
}

.info-icon {
  color: #8a8d91;
  cursor: pointer;
}

.birthday-row {
  display: flex;
  gap: 12px;
  margin-bottom: 10px;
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
  margin-bottom: 10px;
}

.gender-option {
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

.gender-option:hover {
  border-color: #1877f2;
}

.gender-option input[type="radio"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.info-text {
  font-size: 11px;
  color: #606770;
  line-height: 1.4;
  margin: 10px 0;
}

.terms-text {
  font-size: 11px;
  color: #777;
  line-height: 1.4;
  margin: 10px 0 20px 0;
}

.link {
  color: #385898;
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

.sign-up-btn {
  background: linear-gradient(#67ae55, #578843);
  background-color: #00a400;
  border: none;
  border-radius: 6px;
  color: white;
  font-size: 18px;
  font-weight: bold;
  padding: 10px 60px;
  cursor: pointer;
  display: block;
  margin: 0 auto 20px auto;
}

.sign-up-btn:hover {
  background: linear-gradient(#79bc64, #578843);
}

.login-link {
  display: block;
  text-align: center;
  color: #1877f2;
  font-size: 17px;
  font-weight: 600;
  text-decoration: none;
}

.login-link:hover {
  text-decoration: underline;
}
</style>