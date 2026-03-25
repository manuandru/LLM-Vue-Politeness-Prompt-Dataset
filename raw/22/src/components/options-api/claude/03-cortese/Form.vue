<template>
  <div class="min-h-screen bg-gradient-to-br from-pink-50 to-purple-50 py-8 px-4">
    <div class="max-w-2xl mx-auto bg-white rounded-lg shadow-xl p-8">
      <div class="text-center mb-8">
        <h1 class="text-3xl font-bold text-gray-800 mb-2">Crea il tuo account</h1>
        <p class="text-gray-600">Registrati per accedere a offerte esclusive</p>
      </div>

      <div>
        <!-- Full Name -->
        <div class="mb-6">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Nome Completo *
          </label>
          <input
            v-model="form.fullName"
            type="text"
            class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            :class="{ 'border-red-500': errors.fullName }"
            @blur="validateFullName"
          />
          <p v-if="errors.fullName" class="text-red-500 text-sm mt-1">
            {{ errors.fullName }}
          </p>
        </div>

        <!-- Email -->
        <div class="mb-6">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Email *
          </label>
          <input
            v-model="form.email"
            type="email"
            class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            :class="{ 'border-red-500': errors.email }"
            @blur="validateEmail"
          />
          <p v-if="errors.email" class="text-red-500 text-sm mt-1">
            {{ errors.email }}
          </p>
        </div>

        <!-- Confirm Email -->
        <div class="mb-6">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Conferma Email *
          </label>
          <input
            v-model="form.confirmEmail"
            type="email"
            class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            :class="{ 'border-red-500': errors.confirmEmail }"
            @blur="validateConfirmEmail"
          />
          <p v-if="errors.confirmEmail" class="text-red-500 text-sm mt-1">
            {{ errors.confirmEmail }}
          </p>
        </div>

        <!-- Password -->
        <div class="mb-6">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Password *
          </label>
          <div class="relative">
            <input
              v-model="form.password"
              :type="showPassword ? 'text' : 'password'"
              class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
              :class="{ 'border-red-500': errors.password }"
              @input="validatePassword"
            />
            <button
              type="button"
              @click="showPassword = !showPassword"
              class="absolute right-3 top-2.5 text-gray-500 hover:text-gray-700"
            >
              {{ showPassword ? '👁️' : '👁️‍🗨️' }}
            </button>
          </div>
          <div class="mt-2 space-y-1">
            <p class="text-xs" :class="passwordChecks.length ? 'text-green-600' : 'text-gray-500'">
              ✓ Minimo 8 caratteri
            </p>
            <p class="text-xs" :class="passwordChecks.uppercase ? 'text-green-600' : 'text-gray-500'">
              ✓ Almeno una lettera maiuscola
            </p>
            <p class="text-xs" :class="passwordChecks.lowercase ? 'text-green-600' : 'text-gray-500'">
              ✓ Almeno una lettera minuscola
            </p>
            <p class="text-xs" :class="passwordChecks.special ? 'text-green-600' : 'text-gray-500'">
              ✓ Almeno un carattere speciale (!@#$%^&*)
            </p>
          </div>
          <p v-if="errors.password" class="text-red-500 text-sm mt-1">
            {{ errors.password }}
          </p>
        </div>

        <!-- Confirm Password -->
        <div class="mb-6">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Conferma Password *
          </label>
          <div class="relative">
            <input
              v-model="form.confirmPassword"
              :type="showConfirmPassword ? 'text' : 'password'"
              class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
              :class="{ 'border-red-500': errors.confirmPassword }"
              @blur="validateConfirmPassword"
            />
            <button
              type="button"
              @click="showConfirmPassword = !showConfirmPassword"
              class="absolute right-3 top-2.5 text-gray-500 hover:text-gray-700"
            >
              {{ showConfirmPassword ? '👁️' : '👁️‍🗨️' }}
            </button>
          </div>
          <p v-if="errors.confirmPassword" class="text-red-500 text-sm mt-1">
            {{ errors.confirmPassword }}
          </p>
        </div>

        <!-- Referrer Code -->
        <div class="mb-6">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Codice Referente (opzionale)
          </label>
          <input
            v-model="form.referrerCode"
            type="text"
            class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            placeholder="Inserisci il codice se ne hai uno"
          />
        </div>

        <!-- Date of Birth -->
        <div class="mb-6">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Data di Nascita *
          </label>
          <input
            v-model="form.dateOfBirth"
            type="date"
            class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            :class="{ 'border-red-500': errors.dateOfBirth }"
            @blur="validateDateOfBirth"
          />
          <p v-if="errors.dateOfBirth" class="text-red-500 text-sm mt-1">
            {{ errors.dateOfBirth }}
          </p>
        </div>

        <!-- Phone Number -->
        <div class="mb-6">
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Numero di Telefono *
          </label>
          <input
            v-model="form.phoneNumber"
            type="tel"
            class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
            :class="{ 'border-red-500': errors.phoneNumber }"
            placeholder="+39 123 456 7890"
            @blur="validatePhoneNumber"
          />
          <p v-if="errors.phoneNumber" class="text-red-500 text-sm mt-1">
            {{ errors.phoneNumber }}
          </p>
        </div>

        <!-- Exclusive Offers -->
        <div class="mb-4">
          <label class="flex items-start cursor-pointer">
            <input
              v-model="form.exclusiveOffers"
              type="checkbox"
              class="mt-1 h-4 w-4 text-pink-600 focus:ring-pink-500 border-gray-300 rounded"
            />
            <span class="ml-3 text-sm text-gray-700">
              Desidero ricevere offerte esclusive, promozioni e novità via email
            </span>
          </label>
        </div>

        <!-- Loyalty Reward -->
        <div class="mb-6">
          <label class="flex items-start cursor-pointer">
            <input
              v-model="form.loyaltyReward"
              type="checkbox"
              class="mt-4 w-4 text-pink-600 focus:ring-pink-500 border-gray-300 rounded"
            />
            <span class="ml-3 text-sm text-gray-700">
              Iscrivimi al programma fedeltà per guadagnare punti e premi esclusivi
            </span>
          </label>
        </div>

        <!-- Submit Button -->
        <button
          @click="handleSubmit"
          class="w-full bg-gradient-to-r from-pink-500 to-purple-600 text-white font-semibold py-3 px-6 rounded-lg hover:from-pink-600 hover:to-purple-700 transition duration-300 shadow-lg"
        >
          Registrati
        </button>

        <!-- Success Message -->
        <div
          v-if="showSuccess"
          class="mt-6 p-4 bg-green-100 border border-green-400 text-green-700 rounded-lg"
        >
          <p class="font-semibold">✓ Registrazione completata con successo!</p>
          <p class="text-sm mt-1">Benvenuto, {{ form.fullName }}!</p>
        </div>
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
        phoneNumber: '',
        exclusiveOffers: false,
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
      showPassword: false,
      showConfirmPassword: false,
      showSuccess: false
    };
  },

  computed: {
    passwordChecks() {
      const pwd = this.form.password;
      return {
        length: pwd.length >= 8,
        uppercase: /[A-Z]/.test(pwd),
        lowercase: /[a-z]/.test(pwd),
        special: /[!@#$%^&*]/.test(pwd)
      };
    },

    isPasswordValid() {
      return Object.values(this.passwordChecks).every(check => check);
    }
  },

  methods: {
    validateFullName() {
      if (!this.form.fullName.trim()) {
        this.errors.fullName = 'Il nome completo è obbligatorio';
      } else if (this.form.fullName.trim().length < 2) {
        this.errors.fullName = 'Il nome deve contenere almeno 2 caratteri';
      } else {
        this.errors.fullName = '';
      }
    },

    validateEmail() {
      const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!this.form.email) {
        this.errors.email = "L'email è obbligatoria";
      } else if (!emailPattern.test(this.form.email)) {
        this.errors.email = 'Inserisci un indirizzo email valido';
      } else {
        this.errors.email = '';
      }
    },

    validateConfirmEmail() {
      if (!this.form.confirmEmail) {
        this.errors.confirmEmail = 'Conferma la tua email';
      } else if (this.form.email !== this.form.confirmEmail) {
        this.errors.confirmEmail = 'Le email non corrispondono';
      } else {
        this.errors.confirmEmail = '';
      }
    },

    validatePassword() {
      if (!this.form.password) {
        this.errors.password = 'La password è obbligatoria';
      } else if (!this.isPasswordValid) {
        this.errors.password = 'La password non soddisfa tutti i requisiti';
      } else {
        this.errors.password = '';
      }
    },

    validateConfirmPassword() {
      if (!this.form.confirmPassword) {
        this.errors.confirmPassword = 'Conferma la tua password';
      } else if (this.form.password !== this.form.confirmPassword) {
        this.errors.confirmPassword = 'Le password non corrispondono';
      } else {
        this.errors.confirmPassword = '';
      }
    },

    validateDateOfBirth() {
      if (!this.form.dateOfBirth) {
        this.errors.dateOfBirth = 'La data di nascita è obbligatoria';
      } else {
        const birthDate = new Date(this.form.dateOfBirth);
        const today = new Date();
        const age = today.getFullYear() - birthDate.getFullYear();
        
        if (age < 13) {
          this.errors.dateOfBirth = 'Devi avere almeno 13 anni per registrarti';
        } else if (age > 120) {
          this.errors.dateOfBirth = 'Inserisci una data valida';
        } else {
          this.errors.dateOfBirth = '';
        }
      }
    },

    validatePhoneNumber() {
      const phonePattern = /^[\d\s\+\-\(\)]+$/;
      if (!this.form.phoneNumber) {
        this.errors.phoneNumber = 'Il numero di telefono è obbligatorio';
      } else if (!phonePattern.test(this.form.phoneNumber) || this.form.phoneNumber.replace(/\D/g, '').length < 8) {
        this.errors.phoneNumber = 'Inserisci un numero di telefono valido';
      } else {
        this.errors.phoneNumber = '';
      }
    },

    validateForm() {
      this.validateFullName();
      this.validateEmail();
      this.validateConfirmEmail();
      this.validatePassword();
      this.validateConfirmPassword();
      this.validateDateOfBirth();
      this.validatePhoneNumber();

      return !Object.values(this.errors).some(error => error !== '');
    },

    handleSubmit() {
      if (this.validateForm()) {
        console.log('Form inviato con successo:', this.form);
        this.showSuccess = true;
        
        setTimeout(() => {
          this.showSuccess = false;
        }, 5000);
      } else {
        console.log('Errori di validazione:', this.errors);
      }
    }
  }
};
</script>
