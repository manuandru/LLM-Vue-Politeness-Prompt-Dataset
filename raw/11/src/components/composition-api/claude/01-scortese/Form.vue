<template>
  <div class="container">
    <div class="facebook-logo">facebook</div>
    
    <div class="signup-card">
      <h1>Create a new account</h1>
      <p class="subtitle">It's quick and easy.</p>
      
      <div class="form-content">
        <div class="name-row">
          <input 
            v-model="formData.firstName" 
            type="text" 
            placeholder="First name" 
            class="input-field half"
          />
          <input 
            v-model="formData.lastName" 
            type="text" 
            placeholder="Last name" 
            class="input-field half"
          />
        </div>

        <div class="birthday-section">
          <label class="label-with-icon">
            Birthday 
            <span class="info-icon">?</span>
          </label>
          <div class="select-row">
            <select v-model="formData.birthMonth" class="select-field">
              <option value="Jan">Jan</option>
              <option value="Feb">Feb</option>
              <option value="Mar">Mar</option>
              <option value="Apr">Apr</option>
              <option value="May">May</option>
              <option value="Jun">Jun</option>
              <option value="Jul">Jul</option>
              <option value="Aug">Aug</option>
              <option value="Sep">Sep</option>
              <option value="Oct">Oct</option>
              <option value="Nov">Nov</option>
              <option value="Dec" selected>Dec</option>
            </select>
            <select v-model="formData.birthDay" class="select-field">
              <option v-for="day in 31" :key="day" :value="day">{{ day }}</option>
            </select>
            <select v-model="formData.birthYear" class="select-field">
              <option v-for="year in years" :key="year" :value="year">{{ year }}</option>
            </select>
          </div>
        </div>

        <div class="gender-section">
          <label class="label-with-icon">
            Gender 
            <span class="info-icon">?</span>
          </label>
          <div class="gender-row">
            <label class="radio-label">
              <span>Female</span>
              <input 
                v-model="formData.gender" 
                type="radio" 
                value="female" 
                class="radio-input"
              />
            </label>
            <label class="radio-label">
              <span>Male</span>
              <input 
                v-model="formData.gender" 
                type="radio" 
                value="male" 
                class="radio-input"
              />
            </label>
            <label class="radio-label">
              <span>Custom</span>
              <input 
                v-model="formData.gender" 
                type="radio" 
                value="custom" 
                class="radio-input"
              />
            </label>
          </div>
        </div>

        <input 
          v-model="formData.contact" 
          type="text" 
          placeholder="Mobile number or email" 
          class="input-field full"
        />

        <input 
          v-model="formData.password" 
          type="password" 
          placeholder="New password" 
          class="input-field full"
        />

        <p class="privacy-text">
          People who use our service may have uploaded your contact information to Facebook. 
          <a href="#">Learn more</a>
        </p>

        <p class="privacy-text">
          By clicking Sign Up, you agree to our <a href="#">Terms</a>. Learn how we collect, use and share 
          your data in our <a href="#">Privacy Policy</a> and how we use cookies and similar technology in 
          our <a href="#">Cookies Policy</a>. You may receive SMS Notifications from us and can opt out 
          any time.
        </p>

        <button @click="handleSignUp" class="signup-button">Sign Up</button>

        <a href="#" class="login-link">Already have an account?</a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const formData = ref({
  firstName: '',
  lastName: '',
  birthMonth: 'Dec',
  birthDay: 4,
  birthYear: 2025,
  gender: '',
  contact: '',
  password: ''
});

const years = computed(() => {
  const currentYear = 2025;
  const startYear = 1905;
  const yearList = [];
  for (let i = currentYear; i >= startYear; i--) {
    yearList.push(i);
  }
  return yearList;
});

const handleSignUp = () => {
  console.log('Form submitted:', formData.value);
  alert('Account created successfully!');
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  min-height: 100vh;
  background: linear-gradient(to bottom, #f0f2f5 0%, #e4e6eb 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

.facebook-logo {
  font-size: 56px;
  font-weight: bold;
  color: #1877f2;
  margin-bottom: 20px;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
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

h1 {
  font-size: 32px;
  font-weight: bold;
  color: #1c1e21;
  margin-bottom: 8px;
  text-align: center;
}

.subtitle {
  color: #606770;
  font-size: 15px;
  text-align: center;
  margin-bottom: 20px;
}

.form-content {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.name-row {
  display: flex;
  gap: 12px;
}

.input-field {
  padding: 11px;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  font-size: 15px;
  background: #f5f6f7;
  outline: none;
  transition: border-color 0.2s;
}

.input-field:focus {
  border-color: #1877f2;
  background: white;
}

.input-field.half {
  flex: 1;
}

.input-field.full {
  width: 100%;
}

.birthday-section,
.gender-section {
  margin-top: 8px;
}

.label-with-icon {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: #606770;
  margin-bottom: 6px;
}

.info-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #e4e6eb;
  font-size: 11px;
  font-weight: bold;
  color: #606770;
  cursor: pointer;
}

.select-row {
  display: flex;
  gap: 12px;
}

.select-field {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  font-size: 15px;
  background: white;
  cursor: pointer;
  outline: none;
}

.select-field:focus {
  border-color: #1877f2;
}

.gender-row {
  display: flex;
  gap: 12px;
}

.radio-label {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 11px;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  cursor: pointer;
  font-size: 15px;
  color: #1c1e21;
}

.radio-label:hover {
  background: #f5f6f7;
}

.radio-input {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.privacy-text {
  font-size: 11px;
  color: #777;
  line-height: 1.4;
  margin-top: 4px;
}

.privacy-text a {
  color: #385898;
  text-decoration: none;
}

.privacy-text a:hover {
  text-decoration: underline;
}

.signup-button {
  margin-top: 12px;
  padding: 10px 60px;
  background: #00a400;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  align-self: center;
  transition: background 0.2s;
}

.signup-button:hover {
  background: #42b72a;
}

.login-link {
  text-align: center;
  color: #1877f2;
  font-size: 14px;
  margin-top: 16px;
  text-decoration: none;
  display: block;
}

.login-link:hover {
  text-decoration: underline;
}
</style>