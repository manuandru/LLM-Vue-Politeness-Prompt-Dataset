<!-- FacebookSignupForm.vue -->
<template>
  <div class="page">
    <div class="brand">facebook</div>

    <section class="card" aria-label="Crea un nuovo account">
      <header class="card__header">
        <h1 class="title">Create a new account</h1>
        <p class="subtitle">It’s quick and easy.</p>
      </header>

      <form class="form" @submit.prevent="onSubmit" novalidate>
        <!-- Nome / Cognome -->
        <div class="row row--2">
          <div class="field">
            <label class="sr-only" for="firstName">First name</label>
            <input
              id="firstName"
              v-model.trim="form.firstName"
              class="input"
              type="text"
              autocomplete="given-name"
              placeholder="First name"
              :aria-invalid="!!errors.firstName"
            />
            <p v-if="errors.firstName" class="error">{{ errors.firstName }}</p>
          </div>

          <div class="field">
            <label class="sr-only" for="lastName">Last name</label>
            <input
              id="lastName"
              v-model.trim="form.lastName"
              class="input"
              type="text"
              autocomplete="family-name"
              placeholder="Last name"
              :aria-invalid="!!errors.lastName"
            />
            <p v-if="errors.lastName" class="error">{{ errors.lastName }}</p>
          </div>
        </div>

        <!-- Birthday -->
        <div class="group">
          <div class="group__label">
            <span>Birthday</span>
            <span class="help" title="Seleziona la tua data di nascita">?</span>
          </div>

          <div class="row row--3">
            <div class="field">
              <label class="sr-only" for="birthMonth">Month</label>
              <select
                id="birthMonth"
                v-model.number="form.birthMonth"
                class="select"
                :aria-invalid="!!errors.birthday"
              >
                <option v-for="m in months" :key="m.value" :value="m.value">
                  {{ m.label }}
                </option>
              </select>
            </div>

            <div class="field">
              <label class="sr-only" for="birthDay">Day</label>
              <select
                id="birthDay"
                v-model.number="form.birthDay"
                class="select"
                :aria-invalid="!!errors.birthday"
              >
                <option v-for="d in daysInSelectedMonth" :key="d" :value="d">
                  {{ d }}
                </option>
              </select>
            </div>

            <div class="field">
              <label class="sr-only" for="birthYear">Year</label>
              <select
                id="birthYear"
                v-model.number="form.birthYear"
                class="select"
                :aria-invalid="!!errors.birthday"
              >
                <option v-for="y in years" :key="y" :value="y">
                  {{ y }}
                </option>
              </select>
            </div>
          </div>

          <p v-if="errors.birthday" class="error">{{ errors.birthday }}</p>
        </div>

        <!-- Gender -->
        <div class="group">
          <div class="group__label">
            <span>Gender</span>
            <span class="help" title="Seleziona il tuo genere">?</span>
          </div>

          <div class="row row--3">
            <label class="radio">
              <span>Female</span>
              <input type="radio" name="gender" value="female" v-model="form.gender" />
              <span class="radio__dot" aria-hidden="true"></span>
            </label>

            <label class="radio">
              <span>Male</span>
              <input type="radio" name="gender" value="male" v-model="form.gender" />
              <span class="radio__dot" aria-hidden="true"></span>
            </label>

            <label class="radio">
              <span>Custom</span>
              <input type="radio" name="gender" value="custom" v-model="form.gender" />
              <span class="radio__dot" aria-hidden="true"></span>
            </label>
          </div>

          <p v-if="errors.gender" class="error">{{ errors.gender }}</p>
        </div>

        <!-- Email / telefono -->
        <div class="field">
          <label class="sr-only" for="contact">Mobile number or email</label>
          <input
            id="contact"
            v-model.trim="form.contact"
            class="input"
            type="text"
            autocomplete="email"
            placeholder="Mobile number or email"
            :aria-invalid="!!errors.contact"
          />
          <p v-if="errors.contact" class="error">{{ errors.contact }}</p>
        </div>

        <!-- Password -->
        <div class="field">
          <label class="sr-only" for="password">New password</label>
          <input
            id="password"
            v-model="form.password"
            class="input"
            type="password"
            autocomplete="new-password"
            placeholder="New password"
            :aria-invalid="!!errors.password"
          />
          <p v-if="errors.password" class="error">{{ errors.password }}</p>
        </div>

        <!-- Info -->
        <p class="fineprint">
          People who use our service may have uploaded your contact information to Facebook.
          <a href="#" @click.prevent>Learn more.</a>
        </p>

        <p class="fineprint">
          By clicking Sign Up, you agree to our <a href="#" @click.prevent>Terms</a>.
          Learn how we collect, use and share your data in our <a href="#" @click.prevent>Privacy Policy</a>
          and how we use cookies and similar technology in our <a href="#" @click.prevent>Cookies Policy</a>.
          You may receive SMS Notifications from us and can opt out any time.
        </p>

        <button class="btn" type="submit">Sign Up</button>

        <a class="link" href="#" @click.prevent>Already have an account?</a>

        <!-- Solo per demo: mostra cosa invieresti -->
        <pre v-if="submitted" class="debug" aria-label="Dati inviati">{{ submitted }}</pre>
      </form>
    </section>
  </div>
</template>

<script setup>
import { computed, reactive, ref } from "vue";

/**
 * Stato del form: semplice e leggibile.
 * Nota: questo componente non fa chiamate API; "onSubmit" simula un invio.
 */
const form = reactive({
  firstName: "",
  lastName: "",
  birthMonth: 12, // 1-12
  birthDay: 4, // 1-31
  birthYear: new Date().getFullYear(), // default: anno corrente
  gender: "", // "female" | "male" | "custom"
  contact: "",
  password: "",
});

const errors = reactive({
  firstName: "",
  lastName: "",
  birthday: "",
  gender: "",
  contact: "",
  password: "",
});

const submitted = ref("");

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
  const min = current - 120; // range realistico
  const list = [];
  for (let y = current; y >= min; y--) list.push(y);
  return list;
});

function isLeapYear(year) {
  return (year % 4 === 0 && year % 100 !== 0) || year % 400 === 0;
}

const daysInSelectedMonth = computed(() => {
  const m = form.birthMonth;
  const y = form.birthYear;

  const daysByMonth = {
    1: 31,
    2: isLeapYear(y) ? 29 : 28,
    3: 31,
    4: 30,
    5: 31,
    6: 30,
    7: 31,
    8: 31,
    9: 30,
    10: 31,
    11: 30,
    12: 31,
  };

  const total = daysByMonth[m] ?? 31;

  // Se cambi mese/anno e il giorno non esiste più (es. 31 -> 30), lo correggiamo
  if (form.birthDay > total) form.birthDay = total;

  return Array.from({ length: total }, (_, i) => i + 1);
});

function clearErrors() {
  for (const key of Object.keys(errors)) errors[key] = "";
}

function looksLikeEmail(value) {
  // regex minimale (solo per demo)
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
}

function validate() {
  clearErrors();

  if (!form.firstName) errors.firstName = "Inserisci il nome.";
  if (!form.lastName) errors.lastName = "Inserisci il cognome.";

  // Validazione birthday
  const date = new Date(form.birthYear, form.birthMonth - 1, form.birthDay);
  const validDate =
    date.getFullYear() === form.birthYear &&
    date.getMonth() === form.birthMonth - 1 &&
    date.getDate() === form.birthDay;

  if (!validDate) errors.birthday = "Data di nascita non valida.";

  // Validazione genere
  if (!form.gender) errors.gender = "Seleziona un'opzione.";

  // Contact: accettiamo email o numero (molto basic)
  if (!form.contact) {
    errors.contact = "Inserisci email o numero di telefono.";
  } else {
    const isPhone = /^[0-9+\s-]{6,}$/.test(form.contact);
    const isEmail = looksLikeEmail(form.contact);
    if (!isPhone && !isEmail) errors.contact = "Inserisci un'email o un numero valido.";
  }

  // Password
  if (!form.password) {
    errors.password = "Inserisci una password.";
  } else if (form.password.length < 8) {
    errors.password = "La password deve avere almeno 8 caratteri.";
  }

  return Object.values(errors).every((v) => !v);
}

function onSubmit() {
  if (!validate()) {
    submitted.value = "";
    return;
  }

  // Simulazione invio: qui potresti chiamare una API
  submitted.value = JSON.stringify(
    {
      firstName: form.firstName,
      lastName: form.lastName,
      birthday: `${form.birthYear}-${String(form.birthMonth).padStart(2, "0")}-${String(
        form.birthDay
      ).padStart(2, "0")}`,
      gender: form.gender,
      contact: form.contact,
      password: "********", // non loggare mai la password reale
    },
    null,
    2
  );
}
</script>

<style scoped>
/* Layout generale */
.page {
  min-height: 100vh;
  background: #f0f2f5;
  display: grid;
  place-items: start center;
  padding: 44px 16px;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
  color: #1c1e21;
}

.brand {
  font-weight: 800;
  font-size: 48px;
  letter-spacing: -0.5px;
  color: #1877f2;
  margin-bottom: 18px;
}

/* Card */
.card {
  width: min(430px, 100%);
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.12);
  overflow: hidden;
}

.card__header {
  text-align: center;
  padding: 16px 16px 12px;
  border-bottom: 1px solid #dadde1;
}

.title {
  font-size: 24px;
  margin: 0;
  font-weight: 750;
}

.subtitle {
  margin: 4px 0 0;
  color: #606770;
  font-size: 15px;
}

/* Form */
.form {
  padding: 14px 16px 16px;
}

.row {
  display: grid;
  gap: 10px;
  margin-bottom: 10px;
}

.row--2 {
  grid-template-columns: 1fr 1fr;
}

.row--3 {
  grid-template-columns: 1fr 1fr 1fr;
}

.field {
  display: grid;
  gap: 6px;
}

.input,
.select {
  width: 100%;
  height: 40px;
  padding: 0 12px;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  background: #f5f6f7;
  outline: none;
  font-size: 15px;
  color: #1c1e21;
}

.input:focus,
.select:focus {
  border-color: #1877f2;
  box-shadow: 0 0 0 3px rgba(24, 119, 242, 0.15);
  background: #fff;
}

/* Gruppi con label (Birthday / Gender) */
.group {
  margin-bottom: 10px;
}

.group__label {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin: 6px 0 8px;
  color: #606770;
  font-size: 12px;
}

.help {
  width: 16px;
  height: 16px;
  display: inline-grid;
  place-items: center;
  border-radius: 999px;
  background: #e4e6eb;
  color: #606770;
  font-weight: 700;
  font-size: 12px;
  line-height: 1;
}

/* Radio stile "Facebook-like" */
.radio {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  height: 40px;
  padding: 0 12px;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  background: #fff;
  cursor: pointer;
  user-select: none;
  font-size: 15px;
}

.radio input {
  opacity: 0;
  position: absolute;
  inset: 0;
  cursor: pointer;
}

.radio__dot {
  width: 16px;
  height: 16px;
  border-radius: 999px;
  border: 2px solid #ccd0d5;
  display: inline-block;
}

.radio:has(input:checked) {
  border-color: #1877f2;
  box-shadow: 0 0 0 3px rgba(24, 119, 242, 0.12);
}

.radio:has(input:checked) .radio__dot {
  border-color: #1877f2;
  box-shadow: inset 0 0 0 4px #1877f2;
}

/* Testi piccoli */
.fineprint {
  margin: 10px 0;
  font-size: 11px;
  color: #777;
  line-height: 1.35;
}

.fineprint a {
  color: #385898;
  text-decoration: none;
}

.fineprint a:hover {
  text-decoration: underline;
}

/* Bottoni / link */
.btn {
  width: 200px;
  height: 36px;
  margin: 12px auto 10px;
  display: block;
  border: 0;
  border-radius: 6px;
  background: #00a400;
  color: #fff;
  font-weight: 800;
  font-size: 18px;
  cursor: pointer;
}

.btn:hover {
  filter: brightness(0.96);
}

.link {
  display: block;
  text-align: center;
  color: #1877f2;
  text-decoration: none;
  font-size: 14px;
  padding-top: 4px;
}

.link:hover {
  text-decoration: underline;
}

/* Errori */
.error {
  margin: 0;
  color: #d93025;
  font-size: 12px;
}

/* Accessibilità: label solo per screen reader */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* Debug (facoltativo) */
.debug {
  margin-top: 12px;
  padding: 10px;
  background: #f5f6f7;
  border: 1px solid #e4e6eb;
  border-radius: 8px;
  font-size: 12px;
  overflow: auto;
}
</style>
