<!-- SignupForm.vue -->
<template>
  <div class="page">
    <div class="brand">facebook</div>

    <div class="card">
      <h1 class="title">Create a new account</h1>
      <p class="subtitle">It’s quick and easy.</p>

      <div class="divider"></div>

      <form @submit.prevent="onSubmit" novalidate>
        <!-- Nome / Cognome -->
        <div class="row two">
          <div class="field">
            <input
              v-model.trim="form.firstName"
              type="text"
              placeholder="First name"
              autocomplete="given-name"
              :class="{ invalid: !!errors.firstName }"
            />
            <p v-if="errors.firstName" class="error">{{ errors.firstName }}</p>
          </div>

          <div class="field">
            <input
              v-model.trim="form.lastName"
              type="text"
              placeholder="Last name"
              autocomplete="family-name"
              :class="{ invalid: !!errors.lastName }"
            />
            <p v-if="errors.lastName" class="error">{{ errors.lastName }}</p>
          </div>
        </div>

        <!-- Birthday -->
        <div class="label-row">
          <label class="label">Birthday</label>
          <span class="help" title="Select your birth date">?</span>
        </div>

        <div class="row three">
          <div class="field">
            <select v-model.number="form.birthMonth" :class="{ invalid: !!errors.birthDate }">
              <option v-for="m in months" :key="m.value" :value="m.value">{{ m.label }}</option>
            </select>
          </div>

          <div class="field">
            <select v-model.number="form.birthDay" :class="{ invalid: !!errors.birthDate }">
              <option v-for="d in daysInSelectedMonth" :key="d" :value="d">{{ d }}</option>
            </select>
          </div>

          <div class="field">
            <select v-model.number="form.birthYear" :class="{ invalid: !!errors.birthDate }">
              <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
            </select>
          </div>
        </div>
        <p v-if="errors.birthDate" class="error">{{ errors.birthDate }}</p>

        <!-- Gender -->
        <div class="label-row">
          <label class="label">Gender</label>
          <span class="help" title="Choose the option that best describes you">?</span>
        </div>

        <div class="row three gender">
          <label class="radio-card" :class="{ selected: form.gender === 'female' }">
            <span>Female</span>
            <input v-model="form.gender" type="radio" value="female" />
          </label>

          <label class="radio-card" :class="{ selected: form.gender === 'male' }">
            <span>Male</span>
            <input v-model="form.gender" type="radio" value="male" />
          </label>

          <label class="radio-card" :class="{ selected: form.gender === 'custom' }">
            <span>Custom</span>
            <input v-model="form.gender" type="radio" value="custom" />
          </label>
        </div>
        <p v-if="errors.gender" class="error">{{ errors.gender }}</p>

        <!-- Email / Phone -->
        <div class="row one">
          <div class="field">
            <input
              v-model.trim="form.contact"
              type="text"
              placeholder="Mobile number or email"
              autocomplete="email"
              :class="{ invalid: !!errors.contact }"
            />
            <p v-if="errors.contact" class="error">{{ errors.contact }}</p>
          </div>
        </div>

        <!-- Password -->
        <div class="row one">
          <div class="field">
            <input
              v-model="form.password"
              type="password"
              placeholder="New password"
              autocomplete="new-password"
              :class="{ invalid: !!errors.password }"
            />
            <p v-if="errors.password" class="error">{{ errors.password }}</p>
          </div>
        </div>

        <!-- Info / Terms -->
        <p class="hint">
          People who use our service may have uploaded your contact information to Facebook.
          <a href="#" @click.prevent>Learn more.</a>
        </p>

        <p class="terms">
          By clicking Sign Up, you agree to our
          <a href="#" @click.prevent>Terms</a>. Learn how we collect, use and share your data in our
          <a href="#" @click.prevent>Privacy Policy</a> and how we use cookies and similar technology in our
          <a href="#" @click.prevent>Cookies Policy</a>. You may receive SMS Notifications from us and can opt out any
          time.
        </p>

        <!-- Submit -->
        <button class="btn" type="submit" :disabled="isSubmitting">
          {{ isSubmitting ? "Signing Up..." : "Sign Up" }}
        </button>

        <a class="login" href="#" @click.prevent>Already have an account?</a>

        <!-- Output demo -->
        <div v-if="submitted" class="success">
          ✅ Form inviato! (Demo) Controlla la console per i dati.
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { computed, reactive, ref, watch } from "vue";

/**
 * Stato del form (semplice e leggibile)
 */
const form = reactive({
  firstName: "",
  lastName: "",
  birthMonth: 12, // 1-12
  birthDay: 4, // 1-31
  birthYear: new Date().getFullYear() - 20,
  gender: "", // 'female' | 'male' | 'custom'
  contact: "",
  password: "",
});

const errors = reactive({
  firstName: "",
  lastName: "",
  birthDate: "",
  gender: "",
  contact: "",
  password: "",
});

const isSubmitting = ref(false);
const submitted = ref(false);

/**
 * Dati per select (mesi / anni / giorni dinamici)
 */
const months = [
  { value: 1, label: "Jan" },
  { value: 2, label: "Feb" },
  { value: 3, label: "Mar" },
  { value: 4, label: "Apr" },
  { value: 5, label: "May" },
  { value: 6, label: "Jun" },
  { value: 7, label: "Jul" },
  { value: 8, label: "Aug" },
  { value: 9, label: "Sep" },
  { value: 10, label: "Oct" },
  { value: 11, label: "Nov" },
  { value: 12, label: "Dec" },
];

const years = computed(() => {
  const current = new Date().getFullYear();
  const min = current - 120; // range ragionevole
  const list = [];
  for (let y = current; y >= min; y--) list.push(y);
  return list;
});

function daysInMonth(year, month) {
  // month: 1-12
  return new Date(year, month, 0).getDate();
}

const daysInSelectedMonth = computed(() => {
  const max = daysInMonth(form.birthYear, form.birthMonth);
  return Array.from({ length: max }, (_, i) => i + 1);
});

// Se cambio mese/anno e il giorno non esiste più (es. 31 -> Feb), lo correggo
watch(
  () => [form.birthYear, form.birthMonth],
  () => {
    const max = daysInMonth(form.birthYear, form.birthMonth);
    if (form.birthDay > max) form.birthDay = max;
  }
);

/**
 * Validazione (chiara, minimale)
 */
function resetErrors() {
  errors.firstName = "";
  errors.lastName = "";
  errors.birthDate = "";
  errors.gender = "";
  errors.contact = "";
  errors.password = "";
}

function isValidEmail(value) {
  // Non perfetta, ma ok per demo
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
}

function isValidPhone(value) {
  // Semplice: cifre + simboli comuni, almeno 7 cifre
  const digits = value.replace(/\D/g, "");
  return digits.length >= 7 && /^[0-9+\-() ]+$/.test(value);
}

function validate() {
  resetErrors();

  if (!form.firstName) errors.firstName = "First name is required.";
  if (!form.lastName) errors.lastName = "Last name is required.";

  // Birthdate: deve essere una data valida e non nel futuro
  const birth = new Date(form.birthYear, form.birthMonth - 1, form.birthDay);
  const isRealDate =
    birth.getFullYear() === form.birthYear &&
    birth.getMonth() === form.birthMonth - 1 &&
    birth.getDate() === form.birthDay;

  if (!isRealDate) {
    errors.birthDate = "Please choose a valid date.";
  } else if (birth > new Date()) {
    errors.birthDate = "Birthday cannot be in the future.";
  }

  if (!form.gender) errors.gender = "Please select a gender.";

  if (!form.contact) {
    errors.contact = "Mobile number or email is required.";
  } else if (!isValidEmail(form.contact) && !isValidPhone(form.contact)) {
    errors.contact = "Enter a valid email or phone number.";
  }

  if (!form.password) {
    errors.password = "Password is required.";
  } else if (form.password.length < 8) {
    errors.password = "Password must be at least 8 characters.";
  }

  // true se non ci sono errori
  return Object.values(errors).every((e) => !e);
}

/**
 * Submit
 */
async function onSubmit() {
  submitted.value = false;

  if (!validate()) return;

  isSubmitting.value = true;
  try {
    // Simulo una chiamata API
    await new Promise((r) => setTimeout(r, 500));

    const payload = {
      firstName: form.firstName,
      lastName: form.lastName,
      birthday: `${form.birthYear}-${String(form.birthMonth).padStart(2, "0")}-${String(
        form.birthDay
      ).padStart(2, "0")}`,
      gender: form.gender,
      contact: form.contact,
      password: form.password, // in reale: MAI loggare password
    };

    // Demo: stampa in console (in produzione: invia a backend)
    // eslint-disable-next-line no-console
    console.log("SIGNUP PAYLOAD (demo):", { ...payload, password: "********" });

    submitted.value = true;
  } finally {
    isSubmitting.value = false;
  }
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  display: grid;
  place-items: start center;
  padding: 32px 16px;
  background: #f0f2f5;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
}

.brand {
  color: #1877f2;
  font-size: 56px;
  font-weight: 800;
  letter-spacing: -1px;
  margin: 8px 0 18px;
}

.card {
  width: min(420px, 100%);
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.12);
  padding: 16px;
}

.title {
  margin: 0;
  text-align: center;
  font-size: 28px;
}

.subtitle {
  margin: 4px 0 12px;
  text-align: center;
  color: #606770;
  font-size: 15px;
}

.divider {
  height: 1px;
  background: #dadde1;
  margin: 8px 0 14px;
}

.row {
  display: grid;
  gap: 10px;
  margin-bottom: 10px;
}

.row.two {
  grid-template-columns: 1fr 1fr;
}

.row.three {
  grid-template-columns: 1fr 1fr 1fr;
}

.row.one {
  grid-template-columns: 1fr;
}

.field input,
.field select {
  width: 100%;
  height: 40px;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 0 12px;
  background: #f5f6f7;
  font-size: 14px;
  outline: none;
}

.field input:focus,
.field select:focus {
  border-color: #1877f2;
  box-shadow: 0 0 0 2px rgba(24, 119, 242, 0.15);
  background: #fff;
}

.invalid {
  border-color: #e00034 !important;
  box-shadow: 0 0 0 2px rgba(224, 0, 52, 0.12) !important;
  background: #fff;
}

.label-row {
  display: flex;
  align-items: center;
  gap: 6px;
  margin: 6px 0 6px;
}

.label {
  font-size: 12px;
  color: #606770;
}

.help {
  width: 16px;
  height: 16px;
  border-radius: 999px;
  display: inline-grid;
  place-items: center;
  font-size: 12px;
  color: #fff;
  background: #606770;
  cursor: default;
}

.gender .radio-card {
  height: 40px;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 0 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #fff;
  cursor: pointer;
  user-select: none;
}

.gender .radio-card input {
  margin: 0;
}

.gender .radio-card.selected {
  border-color: #1877f2;
  box-shadow: 0 0 0 2px rgba(24, 119, 242, 0.12);
}

.hint,
.terms {
  margin: 10px 0 0;
  font-size: 11px;
  color: #777;
  line-height: 1.35;
}

.hint a,
.terms a,
.login {
  color: #1877f2;
  text-decoration: none;
}

.hint a:hover,
.terms a:hover,
.login:hover {
  text-decoration: underline;
}

.btn {
  width: 200px;
  height: 40px;
  margin: 14px auto 10px;
  display: block;
  border: none;
  border-radius: 6px;
  background: #00a400;
  color: #fff;
  font-weight: 700;
  font-size: 16px;
  cursor: pointer;
}

.btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.login {
  display: block;
  text-align: center;
  margin-bottom: 2px;
}

.error {
  margin: 6px 0 0;
  font-size: 12px;
  color: #e00034;
}

.success {
  margin-top: 10px;
  padding: 10px 12px;
  border-radius: 8px;
  background: #ecfdf3;
  color: #036b26;
  font-size: 13px;
}
</style>
