<template>
  <div id="app">
    <div class="container">
      <h1>Registrazione</h1>
      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <label for="fullName">Full Name</label>
          <input
            id="fullName"
            v-model="form.fullName"
            type="text"
            :class="{ error: errors.fullName }"
            @blur="validateField('fullName')"
          />
          <span v-if="errors.fullName" class="error-msg">{{ errors.fullName }}</span>
        </div>

        <div class="form-group">
          <label for="email">Email Address</label>
          <input
            id="email"
            v-model="form.email"
            type="email"
            :class="{ error: errors.email }"
            @blur="validateField('email')"
          />
          <span v-if="errors.email" class="error-msg">{{ errors.email }}</span>
        </div>

        <div class="form-group">
          <label for="confirmEmail">Confirm Email Address</label>
          <input
            id="confirmEmail"
            v-model="form.confirmEmail"
            type="email"
            :class="{ error: errors.confirmEmail }"
            @blur="validateField('confirmEmail')"
          />
          <span v-if="errors.confirmEmail" class="error-msg">{{ errors.confirmEmail }}</span>
        </div>

        <div class="form-group">
          <label for="password">Password</label>
          <input
            id="password"
            v-model="form.password"
            type="password"
            :class="{ error: errors.password }"
            @blur="validateField('password')"
          />
          <span v-if="errors.password" class="error-msg">{{ errors.password }}</span>
        </div>

        <div class="form-group">
          <label for="confirmPassword">Confirm Password</label>
          <input
            id="confirmPassword"
            v-model="form.confirmPassword"
            type="password"
            :class="{ error: errors.confirmPassword }"
            @blur="validateField('confirmPassword')"
          />
          <span v-if="errors.confirmPassword" class="error-msg">{{ errors.confirmPassword }}</span>
        </div>

        <div class="form-group">
          <label for="referrerCode">Referrer Code</label>
          <input
            id="referrerCode"
            v-model="form.referrerCode"
            type="text"
          />
        </div>

        <div class="form-group">
          <label for="dob">Date of Birth (yyyy/mm/dd)</label>
          <input
            id="dob"
            v-model="form.dob"
            type="text"
            placeholder="yyyy/mm/dd"
            :class="{ error: errors.dob }"
            @blur="validateField('dob')"
          />
          <span v-if="errors.dob" class="error-msg">{{ errors.dob }}</span>
        </div>

        <div class="form-group">
          <label for="phonePrefix">Phone Number</label>
          <div class="phone-group">
            <select
              id="phonePrefix"
              v-model="form.phonePrefix"
              class="phone-prefix"
            >
              <option value="+39">+39 (IT)</option>
              <option value="+1">+1 (US/CA)</option>
              <option value="+44">+44 (UK)</option>
              <option value="+33">+33 (FR)</option>
              <option value="+49">+49 (DE)</option>
              <option value="+34">+34 (ES)</option>
            </select>
            <input
              id="phoneNumber"
              v-model="form.phoneNumber"
              type="tel"
              class="phone-number"
              :class="{ error: errors.phoneNumber }"
              @blur="validateField('phoneNumber')"
            />
          </div>
          <span v-if="errors.phoneNumber" class="error-msg">{{ errors.phoneNumber }}</span>
        </div>

        <div class="form-group checkbox-group">
          <label>
            <input
              v-model="form.exclusiveOffers"
              type="checkbox"
            />
            Opt-in per offerte esclusive
          </label>
        </div>

        <div class="form-group checkbox-group">
          <label>
            <input
              v-model="form.loyaltyProgram"
              type="checkbox"
            />
            Opt-in per programmi fedeltà
          </label>
        </div>

        <button type="submit" :disabled="isSubmitting">
          {{ isSubmitting ? 'Registrazione...' : 'Registrati' }}
        </button>

        <div v-if="submitSuccess" class="success-msg">
          Registrazione completata con successo!
        </div>
      </form>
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
        dob: '',
        phonePrefix: '+39',
        phoneNumber: '',
        exclusiveOffers: false,
        loyaltyProgram: false
      },
      errors: {
        fullName: '',
        email: '',
        confirmEmail: '',
        password: '',
        confirmPassword: '',
        dob: '',
        phoneNumber: ''
      },
      isSubmitting: false,
      submitSuccess: false
    };
  },
  methods: {
    validateField(field) {
      this.errors[field] = '';

      switch (field) {
        case 'fullName':
          if (!this.form.fullName.trim()) {
            this.errors.fullName = 'Campo obbligatorio';
          } else if (this.form.fullName.trim().length < 2) {
            this.errors.fullName = 'Inserire nome completo';
          }
          break;

        case 'email':
          const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
          if (!this.form.email) {
            this.errors.email = 'Campo obbligatorio';
          } else if (!emailRegex.test(this.form.email)) {
            this.errors.email = 'Email non valida';
          }
          break;

        case 'confirmEmail':
          if (!this.form.confirmEmail) {
            this.errors.confirmEmail = 'Campo obbligatorio';
          } else if (this.form.email !== this.form.confirmEmail) {
            this.errors.confirmEmail = 'Le email non corrispondono';
          }
          break;

        case 'password':
          const minLength = this.form.password.length >= 8;
          const hasUpper = /[A-Z]/.test(this.form.password);
          const hasLower = /[a-z]/.test(this.form.password);
          const hasSpecial = /[!@#$%^&*(),.?":{}|<>]/.test(this.form.password);

          if (!this.form.password) {
            this.errors.password = 'Campo obbligatorio';
          } else if (!minLength) {
            this.errors.password = 'Minimo 8 caratteri richiesti';
          } else if (!hasUpper || !hasLower || !hasSpecial) {
            this.errors.password = 'Deve contenere maiuscole, minuscole e caratteri speciali';
          }
          break;

        case 'confirmPassword':
          if (!this.form.confirmPassword) {
            this.errors.confirmPassword = 'Campo obbligatorio';
          } else if (this.form.password !== this.form.confirmPassword) {
            this.errors.confirmPassword = 'Le password non corrispondono';
          }
          break;

        case 'dob':
          const dobRegex = /^\d{4}\/\d{2}\/\d{2}$/;
          if (!this.form.dob) {
            this.errors.dob = 'Campo obbligatorio';
          } else if (!dobRegex.test(this.form.dob)) {
            this.errors.dob = 'Formato non valido (yyyy/mm/dd)';
          } else {
            const [year, month, day] = this.form.dob.split('/').map(Number);
            const date = new Date(year, month - 1, day);
            if (date.getFullYear() !== year || date.getMonth() !== month - 1 || date.getDate() !== day) {
              this.errors.dob = 'Data non valida';
            }
          }
          break;

        case 'phoneNumber':
          const phoneRegex = /^\d{6,15}$/;
          if (!this.form.phoneNumber) {
            this.errors.phoneNumber = 'Campo obbligatorio';
          } else if (!phoneRegex.test(this.form.phoneNumber)) {
            this.errors.phoneNumber = 'Numero non valido (solo cifre, 6-15 caratteri)';
          }
          break;
      }
    },

    validateAll() {
      const fields = ['fullName', 'email', 'confirmEmail', 'password', 'confirmPassword', 'dob', 'phoneNumber'];
      fields.forEach(field => this.validateField(field));
      return !Object.values(this.errors).some(error => error !== '');
    },

    handleSubmit() {
      if (!this.validateAll()) {
        return;
      }

      this.isSubmitting = true;
      this.submitSuccess = false;

      setTimeout(() => {
        console.log('Dati registrazione:', {
          ...this.form,
          phone: `${this.form.phonePrefix}${this.form.phoneNumber}`
        });
        
        this.isSubmitting = false;
        this.submitSuccess = true;

        setTimeout(() => {
          this.submitSuccess = false;
        }, 3000);
      }, 1500);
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
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: #f5f5f5;
  min-height: 100vh;
  padding: 40px 20px;
}

.container {
  max-width: 600px;
  margin: 0 auto;
  background: white;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

h1 {
  font-size: 28px;
  margin-bottom: 30px;
  color: #333;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 6px;
  font-weight: 500;
  color: #555;
  font-size: 14px;
}

input[type="text"],
input[type="email"],
input[type="password"],
input[type="tel"],
select {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  transition: border-color 0.3s;
}

input:focus,
select:focus {
  outline: none;
  border-color: #007bff;
}

input.error {
  border-color: #dc3545;
}

.error-msg {
  display: block;
  color: #dc3545;
  font-size: 12px;
  margin-top: 4px;
}

.phone-group {
  display: flex;
  gap: 10px;
}

.phone-prefix {
  width: 140px;
  flex-shrink: 0;
}

.phone-number {
  flex: 1;
}

.checkbox-group label {
  display: flex;
  align-items: center;
  font-weight: 400;
  cursor: pointer;
}

.checkbox-group input[type="checkbox"] {
  width: auto;
  margin-right: 8px;
  cursor: pointer;
}

button {
  width: 100%;
  padding: 14px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
  margin-top: 10px;
}

button:hover:not(:disabled) {
  background: #0056b3;
}

button:disabled {
  background: #6c757d;
  cursor: not-allowed;
}

.success-msg {
  margin-top: 20px;
  padding: 12px;
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
  border-radius: 4px;
  text-align: center;
}
</style>