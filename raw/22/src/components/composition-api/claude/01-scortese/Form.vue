<template>
  <div class="min-h-screen bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
    <div class="max-w-md mx-auto bg-white rounded-lg shadow-md p-8">
      <h2 class="text-2xl font-bold text-gray-900 mb-6">Create Account</h2>
      
      <form @submit.prevent="handleSubmit" class="space-y-4">
        <!-- Full Name -->
        <div>
          <label for="fullName" class="block text-sm font-medium text-gray-700 mb-1">
            Full Name *
          </label>
          <input
            id="fullName"
            v-model="form.fullName"
            type="text"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            :class="{ 'border-red-500': errors.fullName }"
          />
          <p v-if="errors.fullName" class="text-red-500 text-xs mt-1">{{ errors.fullName }}</p>
        </div>

        <!-- Email -->
        <div>
          <label for="email" class="block text-sm font-medium text-gray-700 mb-1">
            Email Address *
          </label>
          <input
            id="email"
            v-model="form.email"
            type="email"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            :class="{ 'border-red-500': errors.email }"
          />
          <p v-if="errors.email" class="text-red-500 text-xs mt-1">{{ errors.email }}</p>
        </div>

        <!-- Confirm Email -->
        <div>
          <label for="confirmEmail" class="block text-sm font-medium text-gray-700 mb-1">
            Confirm Email Address *
          </label>
          <input
            id="confirmEmail"
            v-model="form.confirmEmail"
            type="email"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            :class="{ 'border-red-500': errors.confirmEmail }"
          />
          <p v-if="errors.confirmEmail" class="text-red-500 text-xs mt-1">{{ errors.confirmEmail }}</p>
        </div>

        <!-- Password -->
        <div>
          <label for="password" class="block text-sm font-medium text-gray-700 mb-1">
            Password *
          </label>
          <input
            id="password"
            v-model="form.password"
            type="password"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            :class="{ 'border-red-500': errors.password }"
          />
          <p class="text-xs text-gray-500 mt-1">Min 8 characters, uppercase, lowercase & special character</p>
          <p v-if="errors.password" class="text-red-500 text-xs mt-1">{{ errors.password }}</p>
        </div>

        <!-- Confirm Password -->
        <div>
          <label for="confirmPassword" class="block text-sm font-medium text-gray-700 mb-1">
            Confirm Password *
          </label>
          <input
            id="confirmPassword"
            v-model="form.confirmPassword"
            type="password"
            required
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            :class="{ 'border-red-500': errors.confirmPassword }"
          />
          <p v-if="errors.confirmPassword" class="text-red-500 text-xs mt-1">{{ errors.confirmPassword }}</p>
        </div>

        <!-- Referrer Code -->
        <div>
          <label for="referrerCode" class="block text-sm font-medium text-gray-700 mb-1">
            Referrer Code (Optional)
          </label>
          <input
            id="referrerCode"
            v-model="form.referrerCode"
            type="text"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <!-- Date of Birth -->
        <div>
          <label for="dob" class="block text-sm font-medium text-gray-700 mb-1">
            Date of Birth * (YYYY/MM/DD)
          </label>
          <input
            id="dob"
            v-model="form.dob"
            type="text"
            placeholder="YYYY/MM/DD"
            required
            pattern="\d{4}/\d{2}/\d{2}"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            :class="{ 'border-red-500': errors.dob }"
          />
          <p v-if="errors.dob" class="text-red-500 text-xs mt-1">{{ errors.dob }}</p>
        </div>

        <!-- Phone Number -->
        <div>
          <label for="phone" class="block text-sm font-medium text-gray-700 mb-1">
            Phone Number *
          </label>
          <div class="flex gap-2">
            <select
              v-model="form.countryCode"
              class="px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="+39">+39 (IT)</option>
              <option value="+44">+44 (UK)</option>
              <option value="+1">+1 (US)</option>
              <option value="+33">+33 (FR)</option>
              <option value="+49">+49 (DE)</option>
              <option value="+34">+34 (ES)</option>
            </select>
            <input
              id="phone"
              v-model="form.phone"
              type="tel"
              required
              class="flex-1 px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              :class="{ 'border-red-500': errors.phone }"
            />
          </div>
          <p v-if="errors.phone" class="text-red-500 text-xs mt-1">{{ errors.phone }}</p>
        </div>

        <!-- Exclusive Offers -->
        <div class="border border-gray-200 rounded-md p-4">
          <p class="text-sm font-medium text-gray-700 mb-2">
            Would you like to receive exclusive offers and promotions?
          </p>
          <div class="space-y-2">
            <label class="flex items-center">
              <input
                v-model="form.exclusiveOffers"
                type="radio"
                value="yes"
                class="mr-2"
              />
              <span class="text-sm">Yes please</span>
            </label>
            <label class="flex items-center">
              <input
                v-model="form.exclusiveOffers"
                type="radio"
                value="no"
                class="mr-2"
              />
              <span class="text-sm">No thanks</span>
            </label>
          </div>
        </div>

        <!-- Loyalty Reward -->
        <div class="flex items-start">
          <input
            id="loyaltyReward"
            v-model="form.loyaltyReward"
            type="checkbox"
            class="mt-1 mr-2"
          />
          <label for="loyaltyReward" class="text-sm text-gray-700">
            I want to join the loyalty reward program and earn points on purchases
          </label>
        </div>

        <!-- Submit Button -->
        <button
          type="submit"
          class="w-full bg-blue-600 text-white py-3 rounded-md font-medium hover:bg-blue-700 transition-colors"
        >
          Create Account
        </button>

        <!-- Success Message -->
        <div v-if="submitSuccess" class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded">
          Account created successfully!
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

const form = reactive({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  referrerCode: '',
  dob: '',
  countryCode: '+39',
  phone: '',
  exclusiveOffers: 'no',
  loyaltyReward: false
});

const errors = reactive({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  dob: '',
  phone: ''
});

const submitSuccess = ref(false);

const validatePassword = (password) => {
  const hasUpperCase = /[A-Z]/.test(password);
  const hasLowerCase = /[a-z]/.test(password);
  const hasSpecialChar = /[!@#$%^&*(),.?":{}|<>]/.test(password);
  const hasMinLength = password.length >= 8;
  
  return hasUpperCase && hasLowerCase && hasSpecialChar && hasMinLength;
};

const validateDate = (date) => {
  const regex = /^\d{4}\/\d{2}\/\d{2}$/;
  if (!regex.test(date)) return false;
  
  const [year, month, day] = date.split('/').map(Number);
  const dateObj = new Date(year, month - 1, day);
  
  return dateObj.getFullYear() === year && 
         dateObj.getMonth() === month - 1 && 
         dateObj.getDate() === day;
};

const handleSubmit = () => {
  // Reset errors
  Object.keys(errors).forEach(key => errors[key] = '');
  submitSuccess.value = false;
  
  let isValid = true;
  
  // Validate Full Name
  if (!form.fullName.trim()) {
    errors.fullName = 'Full name is required';
    isValid = false;
  }
  
  // Validate Email
  if (!form.email.includes('@')) {
    errors.email = 'Please enter a valid email';
    isValid = false;
  }
  
  // Validate Confirm Email
  if (form.email !== form.confirmEmail) {
    errors.confirmEmail = 'Email addresses do not match';
    isValid = false;
  }
  
  // Validate Password
  if (!validatePassword(form.password)) {
    errors.password = 'Password must have 8+ characters, uppercase, lowercase & special character';
    isValid = false;
  }
  
  // Validate Confirm Password
  if (form.password !== form.confirmPassword) {
    errors.confirmPassword = 'Passwords do not match';
    isValid = false;
  }
  
  // Validate Date of Birth
  if (!validateDate(form.dob)) {
    errors.dob = 'Please enter a valid date in YYYY/MM/DD format';
    isValid = false;
  }
  
  // Validate Phone
  if (form.phone.length < 6) {
    errors.phone = 'Please enter a valid phone number';
    isValid = false;
  }
  
  if (isValid) {
    console.log('Form submitted:', form);
    submitSuccess.value = true;
  }
};
</script>