<template>
  <div class="page">
    <div class="brand">facebook</div>

    <div class="card">
      <header class="card__header">
        <h1>Create a new account</h1>
        <p>It's quick and easy.</p>
      </header>

      <div class="divider"></div>

      <form class="form" @submit.prevent="onSubmit">
        <!-- Nome / Cognome -->
        <div class="row">
          <div class="field">
            <input
              v-model.trim="form.firstName"
              type="text"
              placeholder="First name"
              :class="{ invalid: touched.firstName && !!errors.firstName }"
              @blur="touched.firstName = true"
              autocomplete="given-name"
            />
            <small v-if="touched.firstName && errors.firstName" class="error">{{ errors.firstName }}</small>
          </div>

          <div class="field">
            <input
              v-model.trim="form.lastName"
              type="text"
              placeholder="Last name"
              :class="{ invalid: touched.lastName && !!errors.lastName }"
              @blur="touched.lastName = true"
              autocomplete="family-name"
            />
            <small v-if="touched.lastName && errors.lastName" class="error">{{ errors.lastName }}</small>
          </div>
        </div>

        <!-- Birthday -->
        <div class="label">
          Birthday <span class="info" title="Inserisci la tua data di nascita">?</span>
        </div>

        <div class="row">
          <div class="field">
            <select v-model="form.birthMonth" @blur="touched.birth = true">
              <option v-for="m in months" :key="m.value" :value="m.value">
                {{ m.label }}
              </option>
            </select>
          </div>

          <div class="field">
            <select v-model.number="form.birthDay" @blur="touched.birth = true">
              <option v-for="d in daysInMonth" :key="d" :value="d">{{ d }}</option>
            </select>
          </div>

          <div class="field">
            <select v-model.number="form.birthYear" @blur="touched.birth = true">
              <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
            </select>
          </div>
        </div>
        <small v-if="touched.birth && errors.birth" class="error">{{ errors.birth }}</small>

        <!-- Gender -->
        <div class="label">
          Gender <span class="info" title="Seleziona un'opzione">?</span>
        </div>

        <div class="row">
          <label class="radio">
            <span>Female</span>
            <input v-model="form.gender" type="radio" value="female" @change="touched.gender = true" />
          </label>

          <label class="radio">
            <span>Male</span>
            <input v-model="form.gender" type="radio" value="male" @change="touched.gender = true" />
          </label>

          <label class="radio">
            <span>Custom</span>
            <input v-model="form.gender" type="radio" value="custom" @change="touched.gender = true" />
          </label>
        </div>
        <small v-if="touched.gender && errors.gender" class="error">{{ errors.gender }}</small>

        <!-- Email / telefono -->
        <div class="field">
          <input
            v-model.trim="form.contact"
            type="text"
            placeholder="Mobile number or email"
            :class="{ invalid: touched.contact && !!errors.contact }"
            @blur="touched.contact = true"
            autocomplete="email"
          />
          <small v-if="touched.contact && errors.contact" class="error">{{ errors.contact }}</small>
        </div>

        <!-- Password -->
        <div class="field">
          <input
            v-model="form.password"
            :type="showPassword ? 'text' : 'password'"
            placeholder="New password"
            :class="{ invalid: touched.password && !!errors.password }"
            @blur="touched.password = true"
            autocomplete="new-password"
          />
          <button type="button" class="toggle" @click="showPassword = !showPassword">
            {{ showPassword ? 'Hide' : 'Show' }}
          </button>
          <small v-if="touched.password && errors.password" class="error">{{ errors.password }}</small>
        </div>

        <!-- Testo informativo -->
        <p class="fineprint">
          People who use our service may have uploaded your contact information to Facebook.
          <a href="#" @click.prevent>Learn more.</a>
        </p>

        <p class="fineprint">
          By clicking Sign Up, you agree to our <a href="#" @click.prevent>Terms</a>.
          Learn how we collect, use and share your data in our
          <a href="#" @click.prevent>Privacy Policy</a> and how we use cookies and similar technology in our
          <a href="#" @click.prevent>Cookies Policy</a>. You may receive SMS Notifications from us and can opt out any time.
        </p>

        <!-- Submit -->
        <div class="actions">
          <button class="submit" type="submit">Sign Up</button>
        </div>

        <a class="link" href="#" @click.prevent>Already have an account?</a>
      </form>
    </div>
  </div>
</template>

<script setup>
import { computed, reactive, ref, watch } from "vue";

/**
 * Stato del form (semplice e chiaro)
 */
const form = reactive({
  firstName: "",
  lastName: "",
  birthMonth: 12, // Dec
  birthDay: 4,
  birthYear: new Date().getFullYear(),
  gender: "",
  contact: "",
  password: ""
});

const touched = reactive({
  firstName: false,
  lastName: false,
  birth: false,
  gender: false,
  contact: false,
  password: false
});

const showPassword = ref(false);

/**
 * Mesi (come nell'immagine: Dec, ecc.)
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
  { value: 12, label: "Dec" }
];

/**
 * Lista anni (ultimi 120 anni circa)
 */
const years = computed(() => {
  const current = new Date().getFullYear();
  const out = [];
  for (let y = current; y >= current - 120; y--) out.push(y);
  return out;
});

/**
 * Giorni in base a mese/anno selezionati
 */
const daysInMonth = computed(() => {
  const y = form.birthYear;
  const m = form.birthMonth;
  const lastDay = new Date(y, m, 0).getDate(); // m è 1-12, qui funziona bene
  return Array.from({ length: lastDay }, (_, i) => i + 1);
});

// se cambi mese/anno e il giorno non esiste più (es. 31 -> Feb), lo correggiamo
watch(daysInMonth, (days) => {
  if (!days.includes(form.birthDay)) form.birthDay = days[days.length - 1];
});

/**
 * Validazione minimale (chiara)
 */
const errors = computed(() => {
  const e = {};

  if (!form.firstName) e.firstName = "First name is required.";
  if (!form.lastName) e.lastName = "Last name is required.";

  // Data di nascita: esempio di controllo base
  const birthDate = new Date(form.birthYear, form.birthMonth - 1, form.birthDay);
  const now = new Date();
  if (Number.isNaN(birthDate.getTime()) || birthDate > now) e.birth = "Please enter a valid birthday.";

  if (!form.gender) e.gender = "Please choose a gender.";

  // Contact: accettiamo email o numero (validazione semplice)
  const looksLikeEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.contact);
  const looksLikePhone = /^[+]?[\d\s().-]{7,}$/.test(form.contact);
  if (!form.contact) e.contact = "Mobile number or email is required.";
  else if (!looksLikeEmail && !looksLikePhone) e.contact = "Enter a valid email or phone number.";

  if (!form.password) e.password = "Password is required.";
  else if (form.password.length < 8) e.password = "Password must be at least 8 characters.";

  return e;
});

const isValid = computed(() => Object.keys(errors.value).length === 0);

/**
 * Submit
 */
function onSubmit() {
  // marca tutto come "toccato" per mostrare errori
  Object.keys(touched).forEach((k) => (touched[k] = true));

  if (!isValid.value) return;

  // qui puoi chiamare API, emettere event, ecc.
  // per esempio: emit('submit', structuredClone(form))
  console.log("Form submit:", { ...form });
  alert("Account created (demo)!");
}
</script>

<style scoped>
/* sfondo come nell'immagine */
.page {
  min-height: 100vh;
  display: grid;
  place-items: start center;
  padding: 40px 16px;
  background: #f0f2f5;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
}

/* logo */
.brand {
  font-weight: 800;
  color: #1877f2;
  font-size: 56px;
  letter-spacing: -1px;
  margin: 12px 0 22px;
  user-select: none;
}

/* card centrale */
.card {
  width: 100%;
  max-width: 430px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.12);
  overflow: hidden;
}

.card__header {
  padding: 18px 16px 10px;
  text-align: center;
}

.card__header h1 {
  margin: 0;
  font-size: 24px;
  font-weight: 800;
  color: #1c1e21;
}

.card__header p {
  margin: 6px 0 0;
  color: #606770;
  font-size: 14px;
}

.divider {
  height: 1px;
  background: #dadde1;
}

.form {
  padding: 14px 16px 18px;
}

.row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 10px;
}

.label {
  display: flex;
  align-items: center;
  gap: 6px;
  margin: 10px 0 6px;
  font-size: 12px;
  color: #606770;
}

.info {
  display: inline-grid;
  place-items: center;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #e4e6eb;
  color: #606770;
  font-size: 11px;
  line-height: 1;
}

.field {
  position: relative;
  display: grid;
  gap: 6px;
}

input,
select {
  width: 100%;
  height: 40px;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 0 12px;
  font-size: 14px;
  outline: none;
  background: #fff;
}

input:focus,
select:focus {
  border-color: #1877f2;
  box-shadow: 0 0 0 3px rgba(24, 119, 242, 0.15);
}

.invalid {
  border-color: #d93025 !important;
  box-shadow: 0 0 0 3px rgba(217, 48, 37, 0.12) !important;
}

.error {
  color: #d93025;
  font-size: 12px;
  margin-top: -2px;
}

/* 3 radio in riga */
.row:has(.radio) {
  grid-template-columns: 1fr 1fr 1fr;
}

.radio {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 0 10px;
  height: 40px;
  font-size: 14px;
  color: #1c1e21;
  background: #fff;
}

.radio input {
  width: 16px;
  height: 16px;
}

/* testo piccolo */
.fineprint {
  margin: 10px 0 0;
  font-size: 11px;
  color: #606770;
  line-height: 1.35;
}

.fineprint a {
  color: #385898;
  text-decoration: none;
}
.fineprint a:hover {
  text-decoration: underline;
}

.actions {
  display: grid;
  place-items: center;
  margin: 14px 0 10px;
}

.submit {
  width: 200px;
  height: 38px;
  border: none;
  border-radius: 6px;
  background: #00a400;
  color: #fff;
  font-weight: 800;
  font-size: 16px;
  cursor: pointer;
}

.submit:hover {
  filter: brightness(0.95);
}

.link {
  display: block;
  text-align: center;
  margin-top: 6px;
  color: #1877f2;
  text-decoration: none;
  font-size: 14px;
}

.link:hover {
  text-decoration: underline;
}

/* su mobile: 2 colonne -> 1 col se serve */
@media (max-width: 380px) {
  .row {
    grid-template-columns: 1fr;
  }
  .row:has(.radio) {
    grid-template-columns: 1fr;
  }
  .submit {
    width: 100%;
  }
}
</style>
