<template>
  <div class="registration-container">
    <h1>Create Your Account</h1>
    <form @submit.prevent="handleSubmit" class="beauty-form">
      
      <div class="field">
        <label>Full Name</label>
        <input v-model="form.fullName" type="text" placeholder="John Doe" required>
      </div>

      <div class="field-group">
        <div class="field">
          <label>Email Address</label>
          <input v-model="form.email" type="email" required>
        </div>
        <div class="field">
          <label>Confirm Email</label>
          <input v-model="form.confirmEmail" type="email" required>
        </div>
      </div>

      <div class="field-group">
        <div class="field">
          <label>Password</label>
          <input v-model="form.password" type="password" required @input="validatePassword">
          <small class="hint">Min 8 chars, 1 uppercase, 1 lowercase, 1 special char.</small>
        </div>
        <div class="field">
          <label>Confirm Password</label>
          <input v-model="form.confirmPassword" type="password" required>
        </div>
      </div>

      <div class="field-group">
        <div class="field">
          <label>Referrer Code (Optional)</label>
          <input v-model="form.referrerCode" type="text">
        </div>
        <div class="field">
          <label>Date of Birth</label>
          <input v-model="form.dob" type="date" required>
        </div>
      </div>

      <div class="field">
        <label>Phone Number (with country code)</label>
        <input v-model="form.phone" type="tel" placeholder="+44 7123 456789" required>
      </div>

      <div class="field">
        <p>Would you like to receive exclusive offers?</p>
        <label><input type="radio" v-model="form.offers" value="yes"> Yes please!</label>
        <label><input type="radio" v-model="form.offers" value="no"> No thanks</label>
      </div>

      <div class="field checkbox">
        <input type="checkbox" id="loyalty" v-model="form.loyalty">
        <label for="loyalty">Sign me up for the Loyalty Reward program</label>
      </div>

      <button type="submit" :disabled="!isFormValid">Register Now</button>
      
      <p v-if="errorMsg" class="error">{{ errorMsg }}</p>
    </form>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue';

const form = reactive({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  referrerCode: '',
  dob: '',
  phone: '',
  offers: 'no',
  loyalty: false
});

const errorMsg = ref('');

// Regex per la password: min 8, 1 maiusc, 1 minusc, 1 num o spec
const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#$%^&*])(?=.{8,})/;

const isFormValid = computed(() => {
  return (
    form.fullName &&
    form.email === form.confirmEmail &&
    passwordRegex.test(form.password) &&
    form.password === form.confirmPassword &&
    form.dob &&
    form.phone
  );
});

const handleSubmit = () => {
  if (!isFormValid.value) {
    errorMsg.value = "Please check your details. Passwords must match and meet requirements.";
    return;
  }
  
  errorMsg.value = "";
  console.log("Form submitted successfully:", { ...form });
  alert("Registration Successful!");
};
</script>

<style scoped>
.registration-container {
  max-width: 600px;
  margin: 2rem auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  border: 1px solid #ddd;
}
.field { margin-bottom: 1.2rem; display: flex; flex-direction: column; }
.field-group { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
label { font-weight: bold; margin-bottom: 5px; }
input[type="text"], input[type="email"], input[type="password"], input[type="date"], input[type="tel"] {
  padding: 8px; border: 1px solid #ccc; border-radius: 4px;
}
button {
  background-color: #222; color: white; padding: 10px 20px; border: none; cursor: pointer; width: 100%;
}
button:disabled { background-color: #ccc; cursor: not-allowed; }
.hint { font-size: 0.8rem; color: #666; }
.error { color: red; margin-top: 10px; font-weight: bold; }
</style>