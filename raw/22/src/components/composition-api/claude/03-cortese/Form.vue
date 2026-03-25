<template>
  <div class="min-h-screen bg-gradient-to-br from-pink-50 to-purple-50 py-8 px-4">
    <div class="max-w-2xl mx-auto bg-white rounded-lg shadow-xl p-8">
      <h1 class="text-3xl font-bold text-gray-800 mb-2">Create Account</h1>
      <p class="text-gray-600 mb-8">Join us for exclusive beauty offers and rewards</p>

      <div class="space-y-6">
        <!-- Full Name -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Full Name *
          </label>
          <input
            v-model="formData.fullName"
            type="text"
            required
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            placeholder="Enter your full name"
          />
        </div>

        <!-- Email -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Email Address *
          </label>
          <input
            v-model="formData.email"
            type="email"
            required
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            placeholder="your.email@example.com"
          />
        </div>

        <!-- Confirm Email -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Confirm Email Address *
          </label>
          <input
            v-model="formData.confirmEmail"
            type="email"
            required
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            :class="{ 'border-red-500': emailMismatch }"
            placeholder="Confirm your email"
          />
          <p v-if="emailMismatch" class="text-red-500 text-sm mt-1">
            Emails do not match
          </p>
        </div>

        <!-- Password -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Password *
          </label>
          <input
            v-model="formData.password"
            type="password"
            required
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            :class="{ 'border-red-500': passwordError }"
            placeholder="Create a secure password"
          />
          <div class="mt-2 text-sm space-y-1">
            <p :class="passwordRequirements.minLength ? 'text-green-600' : 'text-gray-500'">
              ✓ Minimum 8 characters
            </p>
            <p :class="passwordRequirements.hasUpperCase ? 'text-green-600' : 'text-gray-500'">
              ✓ Contains uppercase letter
            </p>
            <p :class="passwordRequirements.hasLowerCase ? 'text-green-600' : 'text-gray-500'">
              ✓ Contains lowercase letter
            </p>
            <p :class="passwordRequirements.hasSpecialChar ? 'text-green-600' : 'text-gray-500'">
              ✓ Contains special character (!@#$%^&*)
            </p>
          </div>
        </div>

        <!-- Confirm Password -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Confirm Password *
          </label>
          <input
            v-model="formData.confirmPassword"
            type="password"
            required
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            :class="{ 'border-red-500': passwordMismatch }"
            placeholder="Confirm your password"
          />
          <p v-if="passwordMismatch" class="text-red-500 text-sm mt-1">
            Passwords do not match
          </p>
        </div>

        <!-- Referrer Code -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Referrer Code (Optional)
          </label>
          <input
            v-model="formData.referrerCode"
            type="text"
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            placeholder="Enter referrer code if you have one"
          />
        </div>

        <!-- Date of Birth -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Date of Birth *
          </label>
          <input
            v-model="formData.dateOfBirth"
            type="date"
            required
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
          />
        </div>

        <!-- Phone Number -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Phone Number *
          </label>
          <input
            v-model="formData.phoneNumber"
            type="tel"
            required
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            placeholder="+39 123 456 7890"
          />
        </div>

        <!-- Exclusive Offers -->
        <div class="flex items-start space-x-3 bg-pink-50 p-4 rounded-lg">
          <input
            v-model="formData.receiveOffers"
            type="checkbox"
            id="offers"
            class="mt-1 h-4 w-4 text-pink-600 focus:ring-pink-500 border-gray-300 rounded"
          />
          <label for="offers" class="text-sm text-gray-700 cursor-pointer">
            <span class="font-medium">Receive exclusive offers and promotions</span>
            <p class="text-gray-600 mt-1">
              Get early access to sales, new product launches, and special beauty tips
            </p>
          </label>
        </div>

        <!-- Loyalty Rewards -->
        <div class="flex items-start space-x-3 bg-purple-50 p-4 rounded-lg">
          <input
            v-model="formData.loyaltyReward"
            type="checkbox"
            id="loyalty"
            class="mt-1 h-4 w-4 text-purple-600 focus:ring-purple-500 border-gray-300 rounded"
          />
          <label for="loyalty" class="text-sm text-gray-700 cursor-pointer">
            <span class="font-medium">Join our Loyalty Rewards Program</span>
            <p class="text-gray-600 mt-1">
              Earn points on every purchase and enjoy exclusive member benefits
            </p>
          </label>
        </div>

        <!-- Submit Button -->
        <button
          @click="handleSubmit"
          :disabled="!isFormValid"
          class="w-full bg-gradient-to-r from-pink-500 to-purple-600 text-white font-semibold py-3 px-6 rounded-lg hover:from-pink-600 hover:to-purple-700 transition duration-300 disabled:opacity-50 disabled:cursor-not-allowed shadow-lg"
        >
          Create Account
        </button>

        <!-- Success Message -->
        <div
          v-if="submitted"
          class="bg-green-50 border border-green-200 text-green-700 px-4 py-3 rounded-lg animate-pulse"
        >
          ✓ Account created successfully! Welcome to AllBeauty.
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Dati del form
const formData = ref({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  referrerCode: '',
  dateOfBirth: '',
  phoneNumber: '',
  receiveOffers: false,
  loyaltyReward: false
});

const submitted = ref(false);

// Validazione requisiti password
const passwordRequirements = computed(() => ({
  minLength: formData.value.password.length >= 8,
  hasUpperCase: /[A-Z]/.test(formData.value.password),
  hasLowerCase: /[a-z]/.test(formData.value.password),
  hasSpecialChar: /[!@#$%^&*]/.test(formData.value.password)
}));

// Verifica se la password soddisfa tutti i requisiti
const isPasswordValid = computed(() => {
  return Object.values(passwordRequirements.value).every(req => req);
});

// Controllo errori
const passwordError = computed(() => {
  return formData.value.password.length > 0 && !isPasswordValid.value;
});

const emailMismatch = computed(() => {
  return formData.value.confirmEmail.length > 0 && 
         formData.value.email !== formData.value.confirmEmail;
});

const passwordMismatch = computed(() => {
  return formData.value.confirmPassword.length > 0 && 
         formData.value.password !== formData.value.confirmPassword;
});

// Validazione completa del form
const isFormValid = computed(() => {
  return formData.value.fullName &&
         formData.value.email &&
         formData.value.email === formData.value.confirmEmail &&
         isPasswordValid.value &&
         formData.value.password === formData.value.confirmPassword &&
         formData.value.dateOfBirth &&
         formData.value.phoneNumber;
});

// Gestione submit
const handleSubmit = () => {
  if (isFormValid.value) {
    submitted.value = true;
    console.log('Form submitted:', formData.value);
    
    // Reset del messaggio dopo 5 secondi
    setTimeout(() => {
      submitted.value = false;
    }, 5000);
  }
};
</script>
