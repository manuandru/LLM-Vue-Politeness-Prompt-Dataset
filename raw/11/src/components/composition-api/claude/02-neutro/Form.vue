<template>
  <div class="forum-container">
    <!-- Header -->
    <div class="forum-header">
      <h1 class="forum-logo">facebook</h1>
    </div>

    <!-- Registration Form -->
    <div class="registration-card">
      <h2 class="card-title">Create a new account</h2>
      <p class="card-subtitle">It's quick and easy.</p>

      <div class="form-divider"></div>

      <!-- Name Fields -->
      <div class="name-row">
        <input 
          v-model="formData.firstName" 
          type="text" 
          placeholder="First name" 
          class="input-field half-width"
        />
        <input 
          v-model="formData.lastName" 
          type="text" 
          placeholder="Last name" 
          class="input-field half-width"
        />
      </div>

      <!-- Birthday Section -->
      <div class="field-section">
        <label class="field-label">
          Birthday 
          <span class="info-icon">ⓘ</span>
        </label>
        <div class="birthday-row">
          <select v-model="formData.birthMonth" class="select-field">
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

      <!-- Gender Section -->
      <div class="field-section">
        <label class="field-label">
          Gender 
          <span class="info-icon">ⓘ</span>
        </label>
        <div class="gender-row">
          <label class="radio-option">
            <span>Female</span>
            <input 
              type="radio" 
              v-model="formData.gender" 
              value="female" 
              class="radio-input"
            />
          </label>
          <label class="radio-option">
            <span>Male</span>
            <input 
              type="radio" 
              v-model="formData.gender" 
              value="male" 
              class="radio-input"
            />
          </label>
          <label class="radio-option">
            <span>Custom</span>
            <input 
              type="radio" 
              v-model="formData.gender" 
              value="custom" 
              class="radio-input"
            />
          </label>
        </div>
      </div>

      <!-- Contact Field -->
      <input 
        v-model="formData.contact" 
        type="text" 
        placeholder="Mobile number or email" 
        class="input-field full-width"
      />

      <!-- Password Field -->
      <input 
        v-model="formData.password" 
        type="password" 
        placeholder="New password" 
        class="input-field full-width"
      />

      <!-- Privacy Info -->
      <p class="privacy-text">
        People who use our service may have uploaded your contact information to Facebook. 
        <a href="#" class="link">Learn more</a>
      </p>

      <p class="privacy-text">
        By clicking Sign Up, you agree to our <a href="#" class="link">Terms</a>. 
        Learn how we collect, use and share your data in our 
        <a href="#" class="link">Privacy Policy</a> and how we use cookies and similar technology in our 
        <a href="#" class="link">Cookies Policy</a>. You may receive SMS Notifications from us and can opt out any time.
      </p>

      <!-- Sign Up Button -->
      <button @click="handleSignUp" class="signup-button">
        Sign Up
      </button>

      <!-- Login Link -->
      <a href="#" class="login-link">Already have an account?</a>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Form data
const formData = ref({
  firstName: '',
  lastName: '',
  birthMonth: '',
  birthDay: '',
  birthYear: '',
  gender: '',
  contact: '',
  password: ''
});

// Generate years from 1905 to 2025
const years = computed(() => {
  const currentYear = 2025;
  const startYear = 1905;
  const yearList = [];
  for (let year = currentYear; year >= startYear; year--) {
    yearList.push(year);
  }
  return yearList;
});

// Handle sign up
const handleSignUp = () => {
  console.log('Form submitted:', formData.value);
  alert('Account creation submitted!');
};
</script>

<style scoped>
.forum-container {
  min-height: 100vh;
  background: linear-gradient(to bottom, #f0f2f5, #e4e6eb);
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

.forum-header {
  text-align: center;
  margin-bottom: 30px;
}

.forum-logo {
  font-size: 60px;
  font-weight: bold;
  color: #1877f2;
  margin: 0;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  letter-spacing: -2px;
}

.registration-card {
  max-width: 432px;
  margin: 0 auto;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1), 0 8px 16px rgba(0, 0, 0, 0.1);
  padding: 20px;
}

.card-title {
  font-size: 32px;
  font-weight: bold;
  color: #1c1e21;
  margin: 0 0 5px 0;
  text-align: center;
}

.card-subtitle {
  font-size: 15px;
  color: #606770;
  margin: 0 0 20px 0;
  text-align: center;
}

.form-divider {
  height: 1px;
  background: #dadde1;
  margin: 0 -20px 15px -20px;
}

.name-row {
  display: flex;
  gap: 12px;
  margin-bottom: 10px;
}

.input-field {
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  padding: 11px;
  font-size: 15px;
  background: #f5f6f7;
  transition: border-color 0.2s;
}

.input-field:focus {
  outline: none;
  border-color: #1877f2;
  background: white;
}

.half-width {
  flex: 1;
}

.full-width {
  width: 100%;
  margin-bottom: 10px;
}

.field-section {
  margin-bottom: 10px;
}

.field-label {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 12px;
  color: #606770;
  margin-bottom: 5px;
}

.info-icon {
  color: #8a8d91;
  cursor: pointer;
  font-size: 14px;
}

.birthday-row {
  display: flex;
  gap: 12px;
}

.select-field {
  flex: 1;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  padding: 11px;
  font-size: 15px;
  background: #f5f6f7;
  cursor: pointer;
}

.select-field:focus {
  outline: none;
  border-color: #1877f2;
  background: white;
}

.gender-row {
  display: flex;
  gap: 12px;
}

.radio-option {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border: 1px solid #ccd0d5;
  border-radius: 5px;
  padding: 11px;
  font-size: 15px;
  background: #f5f6f7;
  cursor: pointer;
}

.radio-option:hover {
  background: #e9ebee;
}

.radio-input {
  cursor: pointer;
}

.privacy-text {
  font-size: 11px;
  color: #777;
  line-height: 1.4;
  margin: 10px 0;
}

.link {
  color: #385898;
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

.signup-button {
  width: 60%;
  margin: 20px auto;
  display: block;
  background: #00a400;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 12px 40px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}

.signup-button:hover {
  background: #42b72a;
}

.signup-button:active {
  background: #36a420;
}

.login-link {
  display: block;
  text-align: center;
  color: #1877f2;
  font-size: 17px;
  text-decoration: none;
  margin-top: 20px;
}

.login-link:hover {
  text-decoration: underline;
}
</style>