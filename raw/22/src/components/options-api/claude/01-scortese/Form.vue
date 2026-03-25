<template>
  <div id="app">
    <div class="form-container">
      <h1>Create Account</h1>
      <form @submit.prevent="handleSubmit">
        <!-- Full Name -->
        <div class="form-group">
          <label for="fullName">Full Name *</label>
          <input
            id="fullName"
            v-model="form.fullName"
            type="text"
            required
            :class="{ 'error': errors.fullName }"
          />
          <span v-if="errors.fullName" class="error-msg">{{ errors.fullName }}</span>
        </div>

        <!-- Email -->
        <div class="form-group">
          <label for="email">Email *</label>
          <input
            id="email"
            v-model="form.email"
            type="email"
            required
            @blur="validateEmail"
            :class="{ 'error': errors.email }"
          />
          <span v-if="errors.email" class="error-msg">{{ errors.email }}</span>
        </div>

        <!-- Confirm Email -->
        <div class="form-group">
          <label for="confirmEmail">Confirm Email *</label>
          <input
            id="confirmEmail"
            v-model="form.confirmEmail"
            type="email"
            required
            @blur="validateConfirmEmail"
            :class="{ 'error': errors.confirmEmail }"
          />
          <span v-if="errors.confirmEmail" class="error-msg">{{ errors.confirmEmail }}</span>
        </div>

        <!-- Password -->
        <div class="form-group">
          <label for="password">Password *</label>
          <input
            id="password"
            v-model="form.password"
            type="password"
            required
            @input="validatePassword"
            :class="{ 'error': errors.password }"
          />
          <span v-if="errors.password" class="error-msg">{{ errors.password }}</span>
          <small>Min 8 characters, with uppercase, lowercase and special characters</small>
        </div>

        <!-- Confirm Password -->
        <div class="form-group">
          <label for="confirmPassword">Confirm Password *</label>
          <input
            id="confirmPassword"
            v-model="form.confirmPassword"
            type="password"
            required
            @blur="validateConfirmPassword"
            :class="{ 'error': errors.confirmPassword }"
          />
          <span v-if="errors.confirmPassword" class="error-msg">{{ errors.confirmPassword }}</span>
        </div>

        <!-- Referrer Code -->
        <div class="form-group">
          <label for="referrerCode">Referrer Code</label>
          <input
            id="referrerCode"
            v-model="form.referrerCode"
            type="text"
          />
        </div>

        <!-- Date of Birth -->
        <div class="form-group">
          <label for="dob">Date of Birth (YYYY/MM/DD) *</label>
          <input
            id="dob"
            v-model="form.dateOfBirth"
            type="text"
            placeholder="YYYY/MM/DD"
            required
            @blur="validateDOB"
            :class="{ 'error': errors.dateOfBirth }"
          />
          <span v-if="errors.dateOfBirth" class="error-msg">{{ errors.dateOfBirth }}</span>
        </div>

        <!-- Phone Number -->
        <div class="form-group">
          <label for="phone">Phone Number *</label>
          <div class="phone-input">
            <select v-model="form.phonePrefix" required>
              <option value="+39">+39 (IT)</option>
              <option value="+44">+44 (UK)</option>
              <option value="+1">+1 (US)</option>
              <option value="+49">+49 (DE)</option>
              <option value="+33">+33 (FR)</option>
              <option value="+34">+34 (ES)</option>
            </select>
            <input
              id="phone"
              v-model="form.phoneNumber"
              type="tel"
              required
              :class="{ 'error': errors.phoneNumber }"
            />
          </div>
          <span v-if="errors.phoneNumber" class="error-msg">{{ errors.phoneNumber }}</span>
        </div>

        <!-- Exclusive Offers -->
        <div class="form-group checkbox-group">
          <label>Would you like to receive exclusive offers?</label>
          <div class="radio-options">
            <label>
              <input type="radio" v-model="form.exclusiveOffers" value="yes" />
              Yes please
            </label>
            <label>
              <input type="radio" v-model="form.exclusiveOffers" value="no" />
              No thanks
            </label>
          </div>
        </div>

        <!-- Loyalty Reward -->
        <div class="form-group checkbox-group">
          <label>
            <input type="checkbox" v-model="form.loyaltyReward" />
            I want to join the loyalty reward program
          </label>
        </div>

        <!-- Submit Button -->
        <button type="submit" class="submit-btn">Create Account</button>
      </form>

      <div v-if="submitSuccess" class="success-msg">
        Account created successfully!
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      form: {
        fullName: '',
        email: '',
        confirmEmail: '',
        password: '',
        confirmPassword: '',
        referrerCode: '',
        dateOfBirth: '',
        phonePrefix: '+39',
        phoneNumber: '',
        exclusiveOffers: 'no',
        loyaltyReward: false
      },
      errors: {
        fullName: '',
        email: '',
        confirmEmail: '',
        password: '',
        confirmPassword: '',
        dateOfBirth: '',
        phoneNumber: ''
      },
      submitSuccess: false
    };
  },
  methods: {
    validateEmail() {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!emailRegex.test(this.form.email)) {
        this.errors.email = 'Please enter a valid email address';
      } else {
        this.errors.email = '';
      }
    },
    validateConfirmEmail() {
      if (this.form.email !== this.form.confirmEmail) {
        this.errors.confirmEmail = 'Emails do not match';
      } else {
        this.errors.confirmEmail = '';
      }
    },
    validatePassword() {
      const password = this.form.password;
      const hasUpperCase = /[A-Z]/.test(password);
      const hasLowerCase = /[a-z]/.test(password);
      const hasSpecialChar = /[!@#$%^&*(),.?":{}|<>]/.test(password);
      const hasMinLength = password.length >= 8;

      if (!hasMinLength || !hasUpperCase || !hasLowerCase || !hasSpecialChar) {
        this.errors.password = 'Password must contain at least 8 characters, uppercase, lowercase and special characters';
      } else {
        this.errors.password = '';
      }
    },
    validateConfirmPassword() {
      if (this.form.password !== this.form.confirmPassword) {
        this.errors.confirmPassword = 'Passwords do not match';
      } else {
        this.errors.confirmPassword = '';
      }
    },
    validateDOB() {
      const dobRegex = /^\d{4}\/\d{2}\/\d{2}$/;
      if (!dobRegex.test(this.form.dateOfBirth)) {
        this.errors.dateOfBirth = 'Please use format YYYY/MM/DD';
      } else {
        this.errors.dateOfBirth = '';
      }
    },
    handleSubmit() {
      this.validateEmail();
      this.validateConfirmEmail();
      this.validatePassword();
      this.validateConfirmPassword();
      this.validateDOB();

      const hasErrors = Object.values(this.errors).some(error => error !== '');
      
      if (!hasErrors) {
        console.log('Form submitted:', this.form);
        this.submitSuccess = true;
        setTimeout(() => {
          this.submitSuccess = false;
        }, 3000);
      }
    }
  }
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.form-container {
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  max-width: 500px;
  width: 100%;
}

h1 {
  color: #333;
  margin-bottom: 30px;
  text-align: center;
  font-size: 28px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  color: #555;
  font-weight: 500;
  font-size: 14px;
}

input[type="text"],
input[type="email"],
input[type="password"],
input[type="tel"],
select {
  width: 100%;
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 6px;
  font-size: 14px;
  transition: border-color 0.3s;
}

input:focus,
select:focus {
  outline: none;
  border-color: #667eea;
}

input.error {
  border-color: #e74c3c;
}

.error-msg {
  color: #e74c3c;
  font-size: 12px;
  margin-top: 5px;
  display: block;
}

small {
  color: #888;
  font-size: 12px;
  display: block;
  margin-top: 5px;
}

.phone-input {
  display: flex;
  gap: 10px;
}

.phone-input select {
  width: 120px;
}

.phone-input input {
  flex: 1;
}

.checkbox-group label {
  font-weight: normal;
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.radio-options {
  display: flex;
  gap: 20px;
  margin-top: 10px;
}

.radio-options label {
  display: flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
}

input[type="checkbox"],
input[type="radio"] {
  width: auto;
  cursor: pointer;
}

.submit-btn {
  width: 100%;
  padding: 14px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  margin-top: 10px;
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
}

.submit-btn:active {
  transform: translateY(0);
}

.success-msg {
  background: #27ae60;
  color: white;
  padding: 15px;
  border-radius: 6px;
  margin-top: 20px;
  text-align: center;
  font-weight: 500;
}
</style>