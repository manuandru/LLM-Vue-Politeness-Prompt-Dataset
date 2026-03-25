<template>
  <div class="container">
    <h1>Register</h1>

    <form @submit.prevent="submitForm">
      <!-- Full Name -->
      <div class="field">
        <label>Full Name</label>
        <input v-model.trim="form.fullName" required />
      </div>

      <!-- Email -->
      <div class="field">
        <label>Email</label>
        <input type="email" v-model.trim="form.email" required />
      </div>

      <!-- Confirm Email -->
      <div class="field">
        <label>Confirm Email</label>
        <input type="email" v-model.trim="form.confirmEmail" required />
        <span v-if="errors.email">{{ errors.email }}</span>
      </div>

      <!-- Password -->
      <div class="field">
        <label>Password</label>
        <input type="password" v-model="form.password" required />
        <small>
          Min 8 chars, uppercase, lowercase, special char
        </small>
        <span v-if="errors.password">{{ errors.password }}</span>
      </div>

      <!-- Confirm Password -->
      <div class="field">
        <label>Confirm Password</label>
        <input type="password" v-model="form.confirmPassword" required />
        <span v-if="errors.confirmPassword">{{ errors.confirmPassword }}</span>
      </div>

      <!-- Referrer Code -->
      <div class="field">
        <label>Referrer Code</label>
        <input v-model.trim="form.referrerCode" />
      </div>

      <!-- Date of Birth -->
      <div class="field">
        <label>Date of Birth (yyyy/mm/dd)</label>
        <input
          v-model="form.dob"
          placeholder="YYYY/MM/DD"
          required
        />
        <span v-if="errors.dob">{{ errors.dob }}</span>
      </div>

      <!-- Phone -->
      <div class="field phone">
        <label>Phone Number</label>
        <div class="phone-row">
          <input
            class="prefix"
            v-model="form.phonePrefix"
            placeholder="+39"
            required
          />
          <input
            v-model="form.phoneNumber"
            placeholder="Phone number"
            required
          />
        </div>
      </div>

      <!-- Exclusive offers -->
      <div class="field">
        <label>Exclusive offers</label>
        <div class="checkbox-row">
          <label>
            <input
              type="radio"
              value="yes"
              v-model="form.offers"
            />
            Yes please
          </label>
          <label>
            <input
              type="radio"
              value="no"
              v-model="form.offers"
            />
            No thanks
          </label>
        </div>
      </div>

      <!-- Loyalty reward -->
      <div class="field">
        <label>
          <input
            type="checkbox"
            v-model="form.loyalty"
          />
          Join loyalty reward program
        </label>
      </div>

      <button type="submit">Create Account</button>
    </form>

    <pre v-if="submitted">{{ form }}</pre>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'

const submitted = ref(false)

const form = reactive({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  referrerCode: '',
  dob: '',
  phonePrefix: '+',
  phoneNumber: '',
  offers: 'yes',
  loyalty: false
})

const errors = reactive({
  email: '',
  password: '',
  confirmPassword: '',
  dob: ''
})

function validatePassword(pwd) {
  return (
    pwd.length >= 8 &&
    /[A-Z]/.test(pwd) &&
    /[a-z]/.test(pwd) &&
    /[^A-Za-z0-9]/.test(pwd)
  )
}

function validateDate(date) {
  return /^\d{4}\/\d{2}\/\d{2}$/.test(date)
}

function submitForm() {
  errors.email = ''
  errors.password = ''
  errors.confirmPassword = ''
  errors.dob = ''

  if (form.email !== form.confirmEmail) {
    errors.email = 'Emails do not match'
    return
  }

  if (!validatePassword(form.password)) {
    errors.password = 'Password does not meet requirements'
    return
  }

  if (form.password !== form.confirmPassword) {
    errors.confirmPassword = 'Passwords do not match'
    return
  }

  if (!validateDate(form.dob)) {
    errors.dob = 'Invalid date format'
    return
  }

  submitted.value = true
  alert('Registration form valid ✔️')
}
</script>

<style scoped>
.container {
  max-width: 480px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

.field {
  margin-bottom: 16px;
}

label {
  display: block;
  margin-bottom: 6px;
  font-weight: 600;
}

input {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
}

.phone-row {
  display: flex;
  gap: 8px;
}

.prefix {
  width: 80px;
}

.checkbox-row {
  display: flex;
  gap: 16px;
}

button {
  width: 100%;
  padding: 12px;
  background: black;
  color: white;
  border: none;
  cursor: pointer;
}

span {
  color: red;
  font-size: 12px;
}

small {
  font-size: 11px;
  color: #555;
}
</style>


