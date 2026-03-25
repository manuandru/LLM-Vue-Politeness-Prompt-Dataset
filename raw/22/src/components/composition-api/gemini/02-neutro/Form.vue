<template>
  <div class="registration-container">
    <form @submit.prevent="handleSubmit" class="registration-form">
      <h2>Registration Form</h2>

      <div class="form-group">
        <label>Full Name</label>
        <input v-model="form.fullName" type="text" required />
      </div>

      <div class="form-group">
        <label>Email Address</label>
        <input v-model="form.email" type="email" required />
      </div>

      <div class="form-group">
        <label>Confirm Email Address</label>
        <input v-model="form.confirmEmail" type="email" required />
        <span v-if="emailMismatch" class="error">Emails do not match</span>
      </div>

      <div class="form-group">
        <label>Password</label>
        <input v-model="form.password" type="password" required />
        <small>Min 8 chars, 1 uppercase, 1 lowercase, 1 special char.</small>
        <span v-if="passwordInvalid && form.password" class="error">Invalid password format</span>
      </div>

      <div class="form-group">
        <label>Confirm Password</label>
        <input v-model="form.confirmPassword" type="password" required />
        <span v-if="passwordMismatch" class="error">Passwords do not match</span>
      </div>

      <div class="form-group">
        <label>Referrer Code</label>
        <input v-model="form.referrerCode" type="text" />
      </div>

      <div class="form-group">
        <label>Date of Birth (YYYY/MM/DD)</label>
        <input v-model="form.dob" type="text" placeholder="1990/01/01" pattern="\d{4}/\d{2}/\d{2}" required />
      </div>

      <div class="form-group">
        <label>Phone Number (Intl. Prefix)</label>
        <input v-model="form.phone" type="tel" placeholder="+39 333 1234567" required />
      </div>

      <div class="checkbox-group">
        <label>
          <input v-model="form.optInOffers" type="checkbox" /> Exclusive Offers
        </label>
        <label>
          <input v-model="form.optInLoyalty" type="checkbox" /> Loyalty Program
        </label>
      </div>

      <button type="submit" :disabled="isFormInvalid">Register</button>
    </form>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue';

const form = reactive({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  referrerCode: '',
  dob: '',
  phone: '',
  optInOffers: false,
  optInLoyalty: false
});

// Validation Logic
const emailMismatch = computed(() => {
  return form.confirmEmail !== '' && form.email !== form.confirmEmail;
});

const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*[!@#$%^&*(),.?":{}|<>]).{8,}$/;

const passwordInvalid = computed(() => {
  return !passwordRegex.test(form.password);
});

const passwordMismatch = computed(() => {
  return form.confirmPassword !== '' && form.password !== form.confirmPassword;
});

const isFormInvalid = computed(() => {
  return (
    emailMismatch.value ||
    passwordInvalid.value ||
    passwordMismatch.value ||
    !form.fullName ||
    !form.dob ||
    !form.phone
  );
});

const handleSubmit = () => {
  if (!isFormInvalid.value) {
    console.log('Form Submitted Payload:', JSON.stringify(form, null, 2));
    alert('Registration Successful');
  }
};
</script>

<style scoped>
.registration-container {
  max-width: 500px;
  margin: 2rem auto;
  font-family: sans-serif;
}
.registration-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 2rem;
  border: 1px solid #ccc;
  border-radius: 8px;
}
.form-group {
  display: flex;
  flex-direction: column;
}
.checkbox-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
.error {
  color: red;
  font-size: 0.8rem;
}
button {
  padding: 0.8rem;
  background-color: #42b883;
  color: white;
  border: none;
  cursor: pointer;
}
button:disabled {
  background-color: #ccc;
}
</style>
