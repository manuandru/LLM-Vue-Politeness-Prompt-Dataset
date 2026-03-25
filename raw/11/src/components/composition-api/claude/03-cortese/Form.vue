<template>
  <div class="min-h-screen bg-gray-100 flex flex-col items-center justify-center p-4">
    <!-- Logo -->
    <h1 class="text-5xl font-bold text-blue-600 mb-8">facebook</h1>

    <!-- Form Card -->
    <div class="bg-white rounded-lg shadow-lg p-8 w-full max-w-md">
      <!-- Header -->
      <div class="text-center mb-6">
        <h2 class="text-3xl font-bold text-gray-800 mb-2">Create a new account</h2>
        <p class="text-gray-500">It's quick and easy.</p>
      </div>

      <hr class="mb-4" />

      <!-- Form Fields -->
      <div>
        <!-- Name Fields -->
        <div class="flex gap-3 mb-3">
          <input
            v-model="formData.firstName"
            type="text"
            placeholder="First name"
            class="flex-1 px-4 py-3 border border-gray-300 rounded-md focus:outline-none focus:border-blue-500"
          />
          <input
            v-model="formData.lastName"
            type="text"
            placeholder="Last name"
            class="flex-1 px-4 py-3 border border-gray-300 rounded-md focus:outline-none focus:border-blue-500"
          />
        </div>

        <!-- Birthday -->
        <div class="mb-3">
          <label class="text-sm text-gray-600 mb-2 flex items-center">
            Birthday
            <span class="ml-1 text-gray-400 cursor-help" title="Birthday info">ⓘ</span>
          </label>
          <div class="flex gap-3">
            <select
              v-model="formData.month"
              class="flex-1 px-4 py-3 border border-gray-300 rounded-md focus:outline-none focus:border-blue-500 bg-white"
            >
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
            <select
              v-model="formData.day"
              class="flex-1 px-4 py-3 border border-gray-300 rounded-md focus:outline-none focus:border-blue-500 bg-white"
            >
              <option value="">4</option>
              <option v-for="day in 31" :key="day" :value="day">{{ day }}</option>
            </select>
            <select
              v-model="formData.year"
              class="flex-1 px-4 py-3 border border-gray-300 rounded-md focus:outline-none focus:border-blue-500 bg-white"
            >
              <option value="">2025</option>
              <option v-for="year in years" :key="year" :value="year">{{ year }}</option>
            </select>
          </div>
        </div>

        <!-- Gender -->
        <div class="mb-3">
          <label class="text-sm text-gray-600 mb-2 flex items-center">
            Gender
            <span class="ml-1 text-gray-400 cursor-help" title="Gender info">ⓘ</span>
          </label>
          <div class="flex gap-3">
            <label class="flex-1 flex items-center justify-between px-4 py-3 border border-gray-300 rounded-md cursor-pointer hover:bg-gray-50">
              <span class="text-gray-700">Female</span>
              <input
                v-model="formData.gender"
                type="radio"
                value="female"
                class="w-5 h-5"
              />
            </label>
            <label class="flex-1 flex items-center justify-between px-4 py-3 border border-gray-300 rounded-md cursor-pointer hover:bg-gray-50">
              <span class="text-gray-700">Male</span>
              <input
                v-model="formData.gender"
                type="radio"
                value="male"
                class="w-5 h-5"
              />
            </label>
            <label class="flex-1 flex items-center justify-between px-4 py-3 border border-gray-300 rounded-md cursor-pointer hover:bg-gray-50">
              <span class="text-gray-700">Custom</span>
              <input
                v-model="formData.gender"
                type="radio"
                value="custom"
                class="w-5 h-5"
              />
            </label>
          </div>
        </div>

        <!-- Mobile or Email -->
        <input
          v-model="formData.contact"
          type="text"
          placeholder="Mobile number or email"
          class="w-full px-4 py-3 border border-gray-300 rounded-md mb-3 focus:outline-none focus:border-blue-500"
        />

        <!-- Password -->
        <input
          v-model="formData.password"
          type="password"
          placeholder="New password"
          class="w-full px-4 py-3 border border-gray-300 rounded-md mb-3 focus:outline-none focus:border-blue-500"
        />

        <!-- Terms Text -->
        <p class="text-xs text-gray-500 mb-3">
          People who use our service may have uploaded your contact information to
          Facebook.
          <a href="#" class="text-blue-600 hover:underline">Learn more</a>
        </p>

        <p class="text-xs text-gray-500 mb-6">
          By clicking Sign Up, you agree to our
          <a href="#" class="text-blue-600 hover:underline">Terms</a>. Learn how we collect, use and share
          your data in our
          <a href="#" class="text-blue-600 hover:underline">Privacy Policy</a> and how we use cookies and similar technology in
          our <a href="#" class="text-blue-600 hover:underline">Cookies Policy</a>. You may receive SMS Notifications from us and can opt out
          any time.
        </p>

        <!-- Sign Up Button -->
        <div class="flex justify-center mb-4">
          <button
            @click="handleSubmit"
            class="bg-green-600 hover:bg-green-700 text-white font-bold py-3 px-16 rounded-md text-lg transition-colors"
          >
            Sign Up
          </button>
        </div>
      </div>

      <!-- Login Link -->
      <div class="text-center">
        <a href="#" class="text-blue-600 hover:underline font-medium">Already have an account?</a>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FacebookSignupForm',
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        month: '',
        day: '',
        year: '',
        gender: '',
        contact: '',
        password: ''
      }
    };
  },
  computed: {
    // Genera un array di anni da 2025 a 1925
    years() {
      const currentYear = 2025;
      const years = [];
      for (let i = currentYear; i >= currentYear - 100; i--) {
        years.push(i);
      }
      return years;
    }
  },
  methods: {
    // Gestisce l'invio del form
    handleSubmit() {
      console.log('Dati del form:', this.formData);
      alert('Form di registrazione inviato! Controlla la console per i dettagli.');
    }
  }
};
</script>