<template>
  <div class="page">
    <div class="card">
      <h1 class="title">Create a new account</h1>
      <p class="subtitle">It’s quick and easy.</p>

      <form @submit.prevent="onSubmit" novalidate>
        <!-- Nome / Cognome -->
        <div class="row">
          <div class="field">
            <input
              v-model.trim="form.firstName"
              type="text"
              placeholder="First name"
              :class="{ invalid: touched.firstName && errors.firstName }"
              @blur="touched.firstName = true"
              autocomplete="given-name"
            />
            <p v-if="touched.firstName && errors.firstName" class="error">{{ errors.firstName }}</p>
          </div>

          <div class="field">
            <input
              v-model.trim="form.lastName"
              type="text"
              placeholder="Last name"
              :class="{ invalid: touched.lastName && errors.lastName }"
              @blur="touched.lastName = true"
              autocomplete="family-name"
            />
            <p v-if="touched.lastName && errors.lastName" class="error">{{ errors.lastName }}</p>
          </div>
        </div>

        <!-- Birthday -->
        <div class="section">
          <div class="label">
            Birthday <span class="hint" title="Seleziona la tua data di nascita">?</span>
          </div>

          <div class="row">
            <div class="field">
              <select
                v-model.number="form.birthMonth"
                :class="{ invalid: touched.birthday && errors.birthday }"
                @blur="touched.birthday = true"
              >
                <option disabled :value="0">Month</option>
                <option v-for="m in months" :key="m.value" :value="m.value">
                  {{ m.label }}
                </option>
              </select>
            </div>

            <div class="field">
              <select
                v-model.number="form.birthDay"
                :class="{ invalid: touched.birthday && errors.birthday }"
                @blur="touched.birthday = true"
              >
                <option disabled :value="0">Day</option>
                <option v-for="d in dayOptions" :key="d" :value="d">{{ d }}</option>
              </select>
            </div>

            <div class="field">
              <select
                v-model.number="form.birthYear"
                :class="{ invalid: touched.birthday && errors.birthday }"
                @blur="touched.birthday = true"
              >
                <option disabled :value="0">Year</option>
                <option v-for="y in yearOptions" :key="y" :value="y">{{ y }}</option>
              </select>
            </div>
          </div>

          <p v-if="touched.birthday && errors.birthday" class="error">{{ errors.birthday }}</p>
        </div>

        <!-- Gender -->
        <div class="section">
          <div class="label">
            Gender <span class="hint" title="Scegli il genere">?</span>
          </div>

          <div class="row gender">
            <label class="radio" :class="{ selected: form.gender === 'female' }">
              <span>Female</span>
              <input type="radio" value="female" v-model="form.gender" />
            </label>

            <label class="radio" :class="{ selected: form.gender === 'male' }">
              <span>Male</span>
              <input type="radio" value="male" v-model="form.gender" />
            </label>

            <label class="radio" :class="{ selected: form.gender === 'custom' }">
              <span>Custom</span>
              <input type="radio" value="custom" v-model="form.gender" />
            </label>
          </div>

          <div v-if="form.gender === 'custom'" class="field">
            <select v-model="form.customPronoun">
              <option disabled value="">Select your pronoun</option>
              <option value="she">She: “Wish her a happy birthday!”</option>
              <option value="he">He: “Wish him a happy birthday!”</option>
              <option value="they">They: “Wish them a happy birthday!”</option>
            </select>
            <p class="muted">Your pronoun is visible to everyone.</p>
          </div>

          <p v-if="touched.gender && errors.gender" class="error">{{ errors.gender }}</p>
        </div>

        <!-- Mobile/email -->
        <div class="section">
          <div class="field">
            <input
              v-model.trim="form.contact"
              type="text"
              placeholder="Mobile number or email"
              :class="{ invalid: touched.contact && errors.contact }"
              @blur="touched.contact = true"
              autocomplete="email"
            />
            <p v-if="touched.contact && errors.contact" class="error">{{ errors.contact }}</p>
          </div>

          <div class="field">
            <input
              v-model="form.password"
              type="password"
              placeholder="New password"
              :class="{ invalid: touched.password && errors.password }"
              @blur="touched.password = true"
              autocomplete="new-password"
            />
            <p v-if="touched.password && errors.password" class="error">{{ errors.password }}</p>
          </div>
        </div>

        <!-- Termini -->
        <div class="terms">
          <label class="checkbox">
            <input type="checkbox" v-model="form.acceptTerms" />
            <span>
              I agree to the <a href="#" @click.prevent>Terms</a>,
              <a href="#" @click.prevent>Privacy Policy</a> and
              <a href="#" @click.prevent>Cookies Policy</a>.
            </span>
          </label>
          <p v-if="touched.terms && errors.terms" class="error">{{ errors.terms }}</p>
        </div>

        <button class="btn" type="submit">Sign Up</button>

        <p v-if="successMessage" class="success">{{ successMessage }}</p>
        <p v-if="serverMessage" class="server">{{ serverMessage }}</p>

        <a class="login" href="#" @click.prevent>Already have an account?</a>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: "SignupForm",
  data() {
    return {
      form: {
        firstName: "",
        lastName: "",
        birthMonth: 0,
        birthDay: 0,
        birthYear: 0,
        gender: "", // 'female' | 'male' | 'custom'
        customPronoun: "",
        contact: "", // email o telefono
        password: "",
        acceptTerms: false,
      },
      touched: {
        firstName: false,
        lastName: false,
        birthday: false,
        gender: false,
        contact: false,
        password: false,
        terms: false,
      },
      serverMessage: "",
      successMessage: "",
      isSubmitting: false,
    };
  },
  computed: {
    months() {
      return [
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
    },
    dayOptions() {
      const days = this.daysInSelectedMonth();
      const out = [];
      for (let d = 1; d <= days; d++) out.push(d);
      return out;
    },
    yearOptions() {
      // Range semplice: ultimi 120 anni fino all'anno corrente
      const currentYear = new Date().getFullYear();
      const out = [];
      for (let y = currentYear; y >= currentYear - 120; y--) out.push(y);
      return out;
    },
    errors() {
      const e = {};

      // first / last
      if (!this.form.firstName) e.firstName = "First name is required.";
      if (!this.form.lastName) e.lastName = "Last name is required.";

      // birthday
      if (!this.form.birthMonth || !this.form.birthDay || !this.form.birthYear) {
        e.birthday = "Please select a valid birthday.";
      } else if (!this.isValidDate(this.form.birthYear, this.form.birthMonth, this.form.birthDay)) {
        e.birthday = "Birthday is not a valid date.";
      } else if (!this.isAgeAllowed(this.form.birthYear, this.form.birthMonth, this.form.birthDay)) {
        e.birthday = "You must be at least 13 years old.";
      }

      // gender
      if (!this.form.gender) e.gender = "Please select a gender.";
      if (this.form.gender === "custom" && !this.form.customPronoun) {
        e.gender = "Please select a pronoun (Custom).";
      }

      // contact
      if (!this.form.contact) {
        e.contact = "Mobile number or email is required.";
      } else if (!this.isEmail(this.form.contact) && !this.isPhone(this.form.contact)) {
        e.contact = "Enter a valid email or phone number.";
      }

      // password
      if (!this.form.password) {
        e.password = "Password is required.";
      } else if (this.form.password.length < 8) {
        e.password = "Password must be at least 8 characters.";
      }

      // terms
      if (!this.form.acceptTerms) e.terms = "You must accept the terms to continue.";

      return e;
    },
    isValid() {
      return Object.keys(this.errors).length === 0;
    },
  },
  watch: {
    // Se cambi mese/anno e il giorno diventa invalido, lo resetto
    "form.birthMonth"() {
      this.normalizeDay();
    },
    "form.birthYear"() {
      this.normalizeDay();
    },
  },
  methods: {
    daysInSelectedMonth() {
      // Se mese/anno non scelti, default 31 (per non bloccare la select)
      const m = this.form.birthMonth || 1;
      const y = this.form.birthYear || 2000;
      // new Date(y, m, 0) -> ultimo giorno del mese m (1-12)
      return new Date(y, m, 0).getDate();
    },
    normalizeDay() {
      const max = this.daysInSelectedMonth();
      if (this.form.birthDay > max) this.form.birthDay = 0;
    },
    isValidDate(y, m, d) {
      const dt = new Date(y, m - 1, d);
      return (
        dt.getFullYear() === y &&
        dt.getMonth() === m - 1 &&
        dt.getDate() === d
      );
    },
    isAgeAllowed(y, m, d) {
      // regola base: almeno 13 anni
      const today = new Date();
      const birth = new Date(y, m - 1, d);
      let age = today.getFullYear() - birth.getFullYear();
      const hasHadBirthdayThisYear =
        today.getMonth() > birth.getMonth() ||
        (today.getMonth() === birth.getMonth() && today.getDate() >= birth.getDate());
      if (!hasHadBirthdayThisYear) age -= 1;
      return age >= 13;
    },
    isEmail(value) {
      // regex semplice e leggibile
      return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
    },
    isPhone(value) {
      // accetta numeri, spazi, +, -, parentesi; min 7 cifre
      const cleaned = value.replace(/[^\d]/g, "");
      return cleaned.length >= 7 && /^[\d\s()+-]+$/.test(value);
    },
    touchAll() {
      this.touched.firstName = true;
      this.touched.lastName = true;
      this.touched.birthday = true;
      this.touched.gender = true;
      this.touched.contact = true;
      this.touched.password = true;
      this.touched.terms = true;
    },
    async onSubmit() {
      this.serverMessage = "";
      this.successMessage = "";

      this.touchAll();

      if (!this.isValid) {
        this.serverMessage = "Please fix the errors and try again.";
        return;
      }

      // Simulazione "invio" (qui NON chiamiamo API reali)
      this.isSubmitting = true;
      try {
        await new Promise((r) => setTimeout(r, 350));

        this.successMessage = "Account created! (Demo submission)";
        // Reset minimo (tieni i select coerenti)
        this.form.password = "";
        this.form.acceptTerms = false;
        this.touched.terms = false;
      } finally {
        this.isSubmitting = false;
      }
    },
  },
};
</script>

<style scoped>
.page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 24px;
  background: #f0f2f5;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
}

.card {
  width: 100%;
  max-width: 430px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 6px 18px rgba(0,0,0,0.12);
  padding: 18px;
}

.title {
  margin: 0;
  font-size: 28px;
  font-weight: 800;
  text-align: center;
}

.subtitle {
  margin: 6px 0 14px;
  text-align: center;
  color: #606770;
}

.row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.section {
  margin-top: 10px;
}

.label {
  font-size: 12px;
  color: #606770;
  display: flex;
  align-items: center;
  gap: 6px;
  margin: 6px 0;
}

.hint {
  display: inline-grid;
  place-items: center;
  width: 16px;
  height: 16px;
  border-radius: 999px;
  background: #e4e6eb;
  color: #333;
  font-size: 12px;
  cursor: default;
}

.field {
  display: flex;
  flex-direction: column;
}

input, select {
  height: 40px;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 0 10px;
  font-size: 14px;
  outline: none;
  background: #fff;
}

input:focus, select:focus {
  border-color: #1877f2;
  box-shadow: 0 0 0 3px rgba(24,119,242,0.15);
}

.invalid {
  border-color: #e53935 !important;
  box-shadow: 0 0 0 3px rgba(229,57,53,0.12) !important;
}

.error {
  margin: 6px 0 0;
  font-size: 12px;
  color: #e53935;
}

.muted {
  margin: 6px 0 0;
  font-size: 12px;
  color: #606770;
}

.gender {
  grid-template-columns: 1fr 1fr 1fr;
}

.radio {
  height: 40px;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 0 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  cursor: pointer;
  user-select: none;
}

.radio input {
  height: auto;
}

.radio.selected {
  border-color: #1877f2;
}

.terms {
  margin: 12px 0 10px;
  font-size: 12px;
  color: #606770;
}

.checkbox {
  display: flex;
  gap: 10px;
  align-items: flex-start;
}

.checkbox input {
  margin-top: 2px;
}

.terms a {
  color: #385898;
  text-decoration: none;
}

.terms a:hover {
  text-decoration: underline;
}

.btn {
  width: 100%;
  height: 44px;
  border: 0;
  border-radius: 6px;
  background: #00a400;
  color: #fff;
  font-weight: 800;
  font-size: 16px;
  cursor: pointer;
}

.btn:active {
  transform: translateY(1px);
}

.success {
  margin: 10px 0 0;
  font-size: 13px;
  color: #1b5e20;
}

.server {
  margin: 10px 0 0;
  font-size: 13px;
  color: #606770;
}

.login {
  display: block;
  text-align: center;
  margin-top: 12px;
  color: #1877f2;
  text-decoration: none;
  font-weight: 600;
}
</style>
