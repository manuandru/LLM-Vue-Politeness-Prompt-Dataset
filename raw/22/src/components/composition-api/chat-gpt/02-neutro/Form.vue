<template>
  <div class="container">
    <h1>Registration</h1>

    <form @submit.prevent="submitForm" novalidate>
      <!-- Full Name -->
      <div class="field">
        <label>Full Name</label>
        <input v-model.trim="form.fullName" type="text" />
        <span v-if="errors.fullName">{{ errors.fullName }}</span>
      </div>

      <!-- Email -->
      <div class="field">
        <label>Email Address</label>
        <input v-model.trim="form.email" type="email" />
        <span v-if="errors.email">{{ errors.email }}</span>
      </div>

      <!-- Confirm Email -->
      <div class="field">
        <label>Confirm Email Address</label>
        <input v-model.trim="form.confirmEmail" type="email" />
        <span v-if="errors.confirmEmail">{{ errors.confirmEmail }}</span>
      </div>

      <!-- Password -->
      <div class="field">
        <label>Password</label>
        <input v-model="form.password" type="password" />
        <span v-if="errors.password">{{ errors.password }}</span>
      </div>

      <!-- Confirm Password -->
      <div class="field">
        <label>Confirm Password</label>
        <input v-model="form.confirmPassword" type="password" />
        <span v-if="errors.confirmPassword">{{ errors.confirmPassword }}</span>
      </div>

      <!-- Referrer Code -->
      <div class="field">
        <label>Referrer Code</label>
        <input v-model.trim="form.referrerCode" type="text" />
      </div>

      <!-- Date of Birth -->
      <div class="field">
        <label>Date of Birth (yyyy/mm/dd)</label>
        <input v-model="form.dateOfBirth" type="text" placeholder="yyyy/mm/dd" />
        <span v-if="errors.dateOfBirth">{{ errors.dateOfBirth }}</span>
      </div>

      <!-- Phone Number -->
      <div class="field">
        <label>Phone Number</label>
        <input v-model.trim="form.phone" type="tel" placeholder="+39XXXXXXXXX" />
        <span v-if="errors.phone">{{ errors.phone }}</span>
      </div>

      <!-- Opt-in -->
      <div class="checkbox">
        <input id="offers" type="checkbox" v-model="form.optInOffers" />
        <label for="offers">Exclusive Offers</label>
      </div>

      <div class="checkbox">
        <input id="loyalty" type="checkbox" v-model="form.optInLoyalty" />
        <label for="loyalty">Loyalty Program</label>
      </div>

      <button type="submit">Register</button>
    </form>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  referrerCode: '',
  dateOfBirth: '',
  phone: '',
  optInOffers: false,
  optInLoyalty: false
})

const errors = reactive({})

const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
const passwordRegex =
  /^(?=.*[a-z])(?=.*[A-Z])(?=.*[\W_]).{8,}$/
const dateRegex =
  /^\d{4}\/(0[1-9]|1[0-2])\/(0[1-9]|[12]\d|3[01])$/
const phoneRegex =
  /^\+\d{6,15}$/

function validate() {
  Object.keys(errors).forEach(k => delete errors[k])

  if (!form.fullName) {
    errors.fullName = 'Required'
  }

  if (!emailRegex.test(form.email)) {
    errors.email = 'Invalid email'
  }

  if (form.email !== form.confirmEmail) {
    errors.confirmEmail = 'Emails do not match'
  }

  if (!passwordRegex.test(form.password)) {
    errors.password =
      'Min 8 chars, upper, lower, special'
  }

  if (form.password !== form.confirmPassword) {
    errors.confirmPassword = 'Passwords do not match'
  }

  if (!dateRegex.test(form.dateOfBirth)) {
    errors.dateOfBirth = 'Invalid date format'
  }

  if (!phoneRegex.test(form.phone)) {
    errors.phone = 'Invalid phone number'
  }

  return Object.keys(errors).length === 0
}

function submitForm() {
  if (!validate()) return

  const payload = { ...form }
  console.log('Registration payload:', payload)
}
</script>

<style scoped>
.container {
  max-width: 420px;
  margin: 40px auto;
  font-family: system-ui, sans-serif;
}

.field {
  margin-bottom: 14px;
  display: flex;
  flex-direction: column;
}

label {
  font-size: 0.9rem;
  margin-bottom: 4px;
}

input[type='text'],
input[type='email'],
input[type='password'],
input[type='tel'] {
  padding: 8px;
  font-size: 0.9rem;
}

span {
  color: #c00;
  font-size: 0.75rem;
}

.checkbox {
  margin: 10px 0;
}

button {
  width: 100%;
  padding: 10px;
  margin-top: 12px;
  font-size: 1rem;
  cursor: pointer;
}
</style>

