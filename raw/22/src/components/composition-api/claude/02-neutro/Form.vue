<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900 py-12 px-4">
    <div class="max-w-2xl mx-auto">
      <div class="bg-white/10 backdrop-blur-lg rounded-2xl shadow-2xl p-8 border border-white/20">
        <h1 class="text-3xl font-bold text-white mb-8">Registrazione</h1>
        
        <form @submit.prevent="handleSubmit" class="space-y-6">
          <!-- Full Name -->
          <div>
            <label class="block text-sm font-medium text-white mb-2">Full Name</label>
            <input
              v-model="form.fullName"
              type="text"
              class="w-full px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
              :class="{'border-red-500': errors.fullName}"
              placeholder="Mario Rossi"
            />
            <p v-if="errors.fullName" class="mt-1 text-sm text-red-400">{{ errors.fullName }}</p>
          </div>

          <!-- Email Address -->
          <div>
            <label class="block text-sm font-medium text-white mb-2">Email Address</label>
            <input
              v-model="form.email"
              type="email"
              class="w-full px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
              :class="{'border-red-500': errors.email}"
              placeholder="mario.rossi@example.com"
            />
            <p v-if="errors.email" class="mt-1 text-sm text-red-400">{{ errors.email }}</p>
          </div>

          <!-- Confirm Email Address -->
          <div>
            <label class="block text-sm font-medium text-white mb-2">Confirm Email Address</label>
            <input
              v-model="form.confirmEmail"
              type="email"
              class="w-full px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
              :class="{'border-red-500': errors.confirmEmail}"
              placeholder="mario.rossi@example.com"
            />
            <p v-if="errors.confirmEmail" class="mt-1 text-sm text-red-400">{{ errors.confirmEmail }}</p>
          </div>

          <!-- Password -->
          <div>
            <label class="block text-sm font-medium text-white mb-2">Password</label>
            <div class="relative">
              <input
                v-model="form.password"
                :type="showPassword ? 'text' : 'password'"
                class="w-full px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent pr-12"
                :class="{'border-red-500': errors.password}"
                placeholder="••••••••"
              />
              <button
                type="button"
                @click="showPassword = !showPassword"
                class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-white"
              >
                {{ showPassword ? '👁️' : '👁️‍🗨️' }}
              </button>
            </div>
            <p v-if="errors.password" class="mt-1 text-sm text-red-400">{{ errors.password }}</p>
            <p class="mt-1 text-xs text-gray-400">Minimo 8 caratteri, maiuscole, minuscole e caratteri speciali</p>
          </div>

          <!-- Confirm Password -->
          <div>
            <label class="block text-sm font-medium text-white mb-2">Confirm Password</label>
            <div class="relative">
              <input
                v-model="form.confirmPassword"
                :type="showConfirmPassword ? 'text' : 'password'"
                class="w-full px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent pr-12"
                :class="{'border-red-500': errors.confirmPassword}"
                placeholder="••••••••"
              />
              <button
                type="button"
                @click="showConfirmPassword = !showConfirmPassword"
                class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-white"
              >
                {{ showConfirmPassword ? '👁️' : '👁️‍🗨️' }}
              </button>
            </div>
            <p v-if="errors.confirmPassword" class="mt-1 text-sm text-red-400">{{ errors.confirmPassword }}</p>
          </div>

          <!-- Referrer Code -->
          <div>
            <label class="block text-sm font-medium text-white mb-2">Referrer Code (opzionale)</label>
            <input
              v-model="form.referrerCode"
              type="text"
              class="w-full px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
              placeholder="ABC123"
            />
          </div>

          <!-- Date of Birth -->
          <div>
            <label class="block text-sm font-medium text-white mb-2">Date of Birth</label>
            <input
              v-model="form.dateOfBirth"
              type="text"
              class="w-full px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
              :class="{'border-red-500': errors.dateOfBirth}"
              placeholder="1990/12/31"
            />
            <p v-if="errors.dateOfBirth" class="mt-1 text-sm text-red-400">{{ errors.dateOfBirth }}</p>
            <p class="mt-1 text-xs text-gray-400">Formato: yyyy/mm/dd</p>
          </div>

          <!-- Phone Number -->
          <div>
            <label class="block text-sm font-medium text-white mb-2">Phone Number</label>
            <div class="flex gap-2">
              <select
                v-model="form.phonePrefix"
                class="w-32 px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
              >
                <option value="+39">🇮🇹 +39</option>
                <option value="+1">🇺🇸 +1</option>
                <option value="+44">🇬🇧 +44</option>
                <option value="+33">🇫🇷 +33</option>
                <option value="+49">🇩🇪 +49</option>
                <option value="+34">🇪🇸 +34</option>
              </select>
              <input
                v-model="form.phoneNumber"
                type="tel"
                class="flex-1 px-4 py-3 bg-white/10 border border-white/30 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
                :class="{'border-red-500': errors.phoneNumber}"
                placeholder="3331234567"
              />
            </div>
            <p v-if="errors.phoneNumber" class="mt-1 text-sm text-red-400">{{ errors.phoneNumber }}</p>
          </div>

          <!-- Opt-in Options -->
          <div class="space-y-3 pt-4">
            <div class="flex items-start">
              <input
                v-model="form.optInOffers"
                type="checkbox"
                id="offers"
                class="w-5 h-5 mt-0.5 rounded border-white/30 bg-white/10 text-purple-600 focus:ring-2 focus:ring-purple-500"
              />
              <label for="offers" class="ml-3 text-sm text-white cursor-pointer">
                Desidero ricevere offerte esclusive e promozioni
              </label>
            </div>
            
            <div class="flex items-start">
              <input
                v-model="form.optInLoyalty"
                type="checkbox"
                id="loyalty"
                class="w-5 h-5 mt-0.5 rounded border-white/30 bg-white/10 text-purple-600 focus:ring-2 focus:ring-purple-500"
              />
              <label for="loyalty" class="ml-3 text-sm text-white cursor-pointer">
                Voglio partecipare ai programmi fedeltà
              </label>
            </div>
          </div>

          <!-- Submit Button -->
          <button
            type="submit"
            class="w-full bg-gradient-to-r from-purple-600 to-pink-600 text-white font-semibold py-4 rounded-lg hover:from-purple-700 hover:to-pink-700 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:ring-offset-2 focus:ring-offset-slate-900 transform transition-all hover:scale-[1.02] active:scale-[0.98]"
          >
            Registrati
          </button>
        </form>

        <!-- Success Message -->
        <div v-if="submitted" class="mt-6 p-4 bg-green-500/20 border border-green-500/50 rounded-lg">
          <p class="text-green-400 text-center font-medium">✓ Registrazione completata con successo!</p>
        </div>
      </div>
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
  dateOfBirth: '',
  phonePrefix: '+39',
  phoneNumber: '',
  optInOffers: false,
  optInLoyalty: false
});

const errors = reactive({
  fullName: '',
  email: '',
  confirmEmail: '',
  password: '',
  confirmPassword: '',
  dateOfBirth: '',
  phoneNumber: ''
});

const showPassword = ref(false);
const showConfirmPassword = ref(false);
const submitted = ref(false);

const validatePassword = (pwd) => {
  const hasMinLength = pwd.length >= 8;
  const hasUpperCase = /[A-Z]/.test(pwd);
  const hasLowerCase = /[a-z]/.test(pwd);
  const hasSpecialChar = /[!@#$%^&*(),.?":{}|<>]/.test(pwd);
  
  return hasMinLength && hasUpperCase && hasLowerCase && hasSpecialChar;
};

const validateEmail = (email) => {
  const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return re.test(email);
};

const validateDateOfBirth = (dob) => {
  const re = /^\d{4}\/\d{2}\/\d{2}$/;
  if (!re.test(dob)) return false;
  
  const [year, month, day] = dob.split('/').map(Number);
  const date = new Date(year, month - 1, day);
  
  return date.getFullYear() === year && 
         date.getMonth() === month - 1 && 
         date.getDate() === day;
};

const validatePhoneNumber = (phone) => {
  const re = /^\d{6,15}$/;
  return re.test(phone);
};

const resetErrors = () => {
  Object.keys(errors).forEach(key => errors[key] = '');
};

const handleSubmit = () => {
  resetErrors();
  submitted.value = false;
  let isValid = true;

  if (!form.fullName.trim()) {
    errors.fullName = 'Il nome completo è obbligatorio';
    isValid = false;
  }

  if (!form.email.trim()) {
    errors.email = 'L\'email è obbligatoria';
    isValid = false;
  } else if (!validateEmail(form.email)) {
    errors.email = 'Email non valida';
    isValid = false;
  }

  if (!form.confirmEmail.trim()) {
    errors.confirmEmail = 'Conferma email è obbligatoria';
    isValid = false;
  } else if (form.email !== form.confirmEmail) {
    errors.confirmEmail = 'Le email non corrispondono';
    isValid = false;
  }

  if (!form.password) {
    errors.password = 'La password è obbligatoria';
    isValid = false;
  } else if (!validatePassword(form.password)) {
    errors.password = 'Password non valida. Verifica i requisiti.';
    isValid = false;
  }

  if (!form.confirmPassword) {
    errors.confirmPassword = 'Conferma password è obbligatoria';
    isValid = false;
  } else if (form.password !== form.confirmPassword) {
    errors.confirmPassword = 'Le password non corrispondono';
    isValid = false;
  }

  if (!form.dateOfBirth.trim()) {
    errors.dateOfBirth = 'La data di nascita è obbligatoria';
    isValid = false;
  } else if (!validateDateOfBirth(form.dateOfBirth)) {
    errors.dateOfBirth = 'Formato data non valido (yyyy/mm/dd)';
    isValid = false;
  }

  if (!form.phoneNumber.trim()) {
    errors.phoneNumber = 'Il numero di telefono è obbligatorio';
    isValid = false;
  } else if (!validatePhoneNumber(form.phoneNumber)) {
    errors.phoneNumber = 'Numero di telefono non valido (6-15 cifre)';
    isValid = false;
  }

  if (isValid) {
    console.log('Form submitted:', {
      ...form,
      fullPhone: `${form.phonePrefix}${form.phoneNumber}`
    });
    submitted.value = true;
    
    setTimeout(() => {
      Object.keys(form).forEach(key => {
        if (typeof form[key] === 'boolean') form[key] = false;
        else if (key === 'phonePrefix') form[key] = '+39';
        else form[key] = '';
      });
      submitted.value = false;
    }, 3000);
  }
};
</script>