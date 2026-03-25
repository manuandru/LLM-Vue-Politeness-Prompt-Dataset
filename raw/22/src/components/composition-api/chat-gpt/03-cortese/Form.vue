<template>
  <div class="container">
    <h1>Create an Account</h1>

    <form @submit.prevent="submitForm" novalidate>
      <!-- Full Name -->
      <div class="field">
        <label>Full Name</label>
        <input v-model="form.fullName" type="text" />
        <span v-if="errors.fullName">{{ errors.fullName }}</span>
      </div>

      <!-- Email -->
      <div class="field">
        <label>Email</label>
        <input v-model="form.email" type="email" />
        <span v-if="errors.email">{{ errors.email }}</span>
      </div>

      <!-- Confirm Email -->
      <div class="field">
        <label>Confirm Email</label>
        <input v-model="form.confirmEmail" type="email" />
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
        <label>Referrer Code (optional)</label>
        <input v-model="form.referrerCode" type="text" />
      </div>

      <!-- Date of Birth -->
      <div class="field">
        <label>Date of Birth</label>
        <input v-model="form.dob" type="date" />
        <span v-if="errors.dob">{{ errors.dob }}</span>
      </div>

      <!-- Phone Number -->
      <div class="field">
        <label>Phone Number</label>
        <input v-model="form.phone" type="tel" />
        <span v-if="errors.phone">{{ errors.phone }}</span>
      </div>

      <!-- Preferences -->
      <div class="checkbox">
        <input v-model="form.offers" type="checkbox" />
        <label>Receive exclusive offers</label>
      </div>

      <div class="checkbox">
        <input v-model="form.loyalty" type="checkbox" />
        <label>Join loyalty rewards program</label>
      </div>

      <button type="submit">Create Account</button>
    </form>
  </div>
</template>

<script setup>
import { reactive } from "vue"

/**
 * Form state
 */
const form = reactive({
  fullName: "",
  email: "",
  confirmEmail: "",
  password: "",
  confirmPassword: "",
  referrerCode: "",
  dob: "",
  phone: "",
  offers: false,
  loyalty: false,
})

/**
 * Error messages
 */
const errors = reactive({})

/**
 * Password validation rule
 */
const passwordRegex =
  /^(?=.*[a-z])(?=.*[A-Z])(?=.*[\W_]).{8,}$/

/**
 * Form validation
 */
function validateForm() {
  Object.keys(errors).forEach(key => delete errors[key])

  if (!form.fullName) {
    errors.fullName = "Full name is required"
  }

  if (!form.email) {
    errors.email = "Email is required"
  } else if (!form.email.includes("@")) {
    errors.email = "Invalid email format"
  }

  if (form.email !== form.confirmEmail) {
    errors.confirmEmail = "Emails do not match"
  }

  if (!passwordRegex.test(form.password)) {
    errors.password =
      "Password must be at least 8 characters and include uppercase, lowercase and special characters"
  }

  if (form.password !== form.confirmPassword) {
    errors.confirmPassword = "Passwords do not match"
  }

  if (!form.dob) {
    errors.dob = "Date of birth is required"
  }

  if (!form.phone) {
    errors.phone = "Phone number is required"
  }

  return Object.keys(errors).length === 0
}

/**
 * Submit handler
 */
function submitForm() {
  if (!validateForm()) return

  // Simulated submit
  console.log("Form submitted:", { ...form })
  alert("Account created successfully!")
}
</script>

<style scoped>
.container {
  max-width: 420px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 14px;
}

label {
  font-weight: 600;
  margin-bottom: 4px;
}

input {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

span {
  color: #d32f2f;
  font-size: 0.85rem;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
}

button {
  width: 100%;
  padding: 10px;
  background-color: #000;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}
</style>
