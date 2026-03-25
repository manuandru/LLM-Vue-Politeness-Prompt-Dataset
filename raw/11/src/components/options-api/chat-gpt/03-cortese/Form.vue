<template>
  <div class="page">
    <!-- Logo (testuale, come nello screenshot) -->
    <div class="logo">facebook</div>

    <!-- Card -->
    <div class="card">
      <h1 class="title">Create a new account</h1>
      <p class="subtitle">It’s quick and easy.</p>
      <hr class="divider" />

      <form class="form" @submit.prevent="onSubmit">
        <!-- Nome / Cognome -->
        <div class="row two">
          <input
            v-model.trim="form.firstName"
            class="input"
            type="text"
            placeholder="First name"
            autocomplete="given-name"
          />
          <input
            v-model.trim="form.lastName"
            class="input"
            type="text"
            placeholder="Last name"
            autocomplete="family-name"
          />
        </div>

        <!-- Birthday -->
        <div class="field">
          <div class="label">
            Birthday
            <span class="info" title="Your birthday helps us confirm your identity.">?</span>
          </div>

          <div class="row three">
            <select v-model="form.birthMonth" class="select" aria-label="Birth month">
              <option v-for="m in months" :key="m.value" :value="m.value">
                {{ m.label }}
              </option>
            </select>

            <select v-model.number="form.birthDay" class="select" aria-label="Birth day">
              <option v-for="d in days" :key="d" :value="d">{{ d }}</option>
            </select>

            <select v-model.number="form.birthYear" class="select" aria-label="Birth year">
              <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
            </select>
          </div>
        </div>

        <!-- Gender -->
        <div class="field">
          <div class="label">
            Gender
            <span class="info" title="Choose a gender option.">?</span>
          </div>

          <div class="row three">
            <label class="radioCard">
              <span>Female</span>
              <input v-model="form.gender" type="radio" value="female" />
              <span class="dot"></span>
            </label>

            <label class="radioCard">
              <span>Male</span>
              <input v-model="form.gender" type="radio" value="male" />
              <span class="dot"></span>
            </label>

            <label class="radioCard">
              <span>Custom</span>
              <input v-model="form.gender" type="radio" value="custom" />
              <span class="dot"></span>
            </label>
          </div>
        </div>

        <!-- Email / telefono -->
        <input
          v-model.trim="form.contact"
          class="input full"
          type="text"
          placeholder="Mobile number or email"
          autocomplete="email"
        />

        <!-- Password -->
        <input
          v-model="form.password"
          class="input full"
          type="password"
          placeholder="New password"
          autocomplete="new-password"
        />

        <!-- Info / disclaimer -->
        <p class="hint">
          People who use our service may have uploaded your contact information to Facebook.
          <a href="#" @click.prevent>Learn more.</a>
        </p>

        <p class="legal">
          By clicking Sign Up, you agree to our <a href="#" @click.prevent>Terms</a>. Learn how we collect,
          use and share your data in our <a href="#" @click.prevent>Privacy Policy</a> and how we use cookies
          and similar technology in our <a href="#" @click.prevent>Cookies Policy</a>. You may receive SMS
          Notifications from us and can opt out any time.
        </p>

        <!-- Button -->
        <button class="btn" type="submit">Sign Up</button>

        <!-- Link -->
        <a class="loginLink" href="#" @click.prevent>Already have an account?</a>

        <!-- Piccolo output (opzionale) -->
        <p v-if="message" class="message">{{ message }}</p>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: "FacebookSignupForm",
  data() {
    const now = new Date();
    const currentYear = now.getFullYear();

    return {
      months: [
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
      ],
      form: {
        firstName: "",
        lastName: "",
        birthMonth: 12,
        birthDay: 4,
        birthYear: currentYear,
        gender: "",
        contact: "",
        password: ""
      },
      message: ""
    };
  },
  computed: {
    days() {
      // Giorni del mese selezionato (gestisce anche anni bisestili)
      const year = this.form.birthYear || new Date().getFullYear();
      const month = this.form.birthMonth || 1;
      const lastDay = new Date(year, month, 0).getDate(); // month è 1..12
      return Array.from({ length: lastDay }, (_, i) => i + 1);
    },
    years() {
      // Lista anni: da (anno corrente) fino a 1900
      const current = new Date().getFullYear();
      const start = current;
      const end = 1900;
      const list = [];
      for (let y = start; y >= end; y--) list.push(y);
      return list;
    }
  },
  watch: {
    // Se l'utente sceglie un giorno "troppo alto" e cambia mese/anno,
    // lo riportiamo all'ultimo giorno valido.
    days(newDays) {
      if (!newDays.includes(this.form.birthDay)) {
        this.form.birthDay = newDays[newDays.length - 1];
      }
    }
  },
  methods: {
    onSubmit() {
      // Validazione super semplice (puoi estenderla come vuoi)
      if (!this.form.firstName || !this.form.lastName) {
        this.message = "Please enter your first and last name.";
        return;
      }
      if (!this.form.gender) {
        this.message = "Please select a gender option.";
        return;
      }
      if (!this.form.contact) {
        this.message = "Please enter a mobile number or email.";
        return;
      }
      if (!this.form.password || this.form.password.length < 6) {
        this.message = "Password must be at least 6 characters.";
        return;
      }

      // Simuliamo una “submit” riuscita
      this.message = "Form submitted successfully (demo).";
    }
  }
};
</script>

<style scoped>
/* Layout pagina */
.page {
  min-height: 100vh;
  background: #f0f2f5;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 34px 16px;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
  color: #1c1e21;
}

/* Logo */
.logo {
  font-size: 56px;
  font-weight: 800;
  letter-spacing: -1px;
  color: #1877f2;
  margin-bottom: 18px;
}

/* Card */
.card {
  width: 100%;
  max-width: 430px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.12);
  padding: 16px 16px 18px;
}

/* Titoli */
.title {
  font-size: 28px;
  line-height: 1.1;
  margin: 4px 0 4px;
  text-align: center;
  font-weight: 800;
}

.subtitle {
  margin: 0 0 12px;
  text-align: center;
  color: #606770;
  font-size: 15px;
}

.divider {
  border: 0;
  border-top: 1px solid #dadde1;
  margin: 12px 0 14px;
}

/* Form */
.form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.row {
  display: grid;
  gap: 10px;
}

.row.two {
  grid-template-columns: 1fr 1fr;
}

.row.three {
  grid-template-columns: 1fr 1fr 1fr;
}

.field .label {
  font-size: 12px;
  color: #606770;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin: 2px 0 6px;
}

.info {
  width: 16px;
  height: 16px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: #e4e6eb;
  color: #606770;
  font-weight: 700;
  font-size: 11px;
}

/* Inputs */
.input,
.select {
  width: 100%;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 11px 12px;
  font-size: 15px;
  background: #f5f6f7;
  outline: none;
}

.input:focus,
.select:focus {
  border-color: #1877f2;
  box-shadow: 0 0 0 2px rgba(24, 119, 242, 0.15);
  background: #fff;
}

.input.full {
  width: 100%;
}

/* Gender cards */
.radioCard {
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  background: #fff;
  padding: 10px 12px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  cursor: pointer;
  user-select: none;
  position: relative;
  font-size: 15px;
}

.radioCard input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.dot {
  width: 18px;
  height: 18px;
  border: 2px solid #ccd0d5;
  border-radius: 50%;
  display: inline-block;
  box-sizing: border-box;
}

.radioCard input:checked + .dot {
  border-color: #1877f2;
  box-shadow: inset 0 0 0 5px #1877f2;
}

/* Testi piccoli */
.hint,
.legal {
  font-size: 11px;
  line-height: 1.35;
  color: #606770;
  margin: 0;
}

.hint a,
.legal a {
  color: #385898;
  text-decoration: none;
}

.hint a:hover,
.legal a:hover {
  text-decoration: underline;
}

/* Bottone */
.btn {
  margin-top: 6px;
  align-self: center;
  width: 210px;
  padding: 10px 16px;
  border: 0;
  border-radius: 6px;
  background: #00a400;
  color: #fff;
  font-size: 18px;
  font-weight: 800;
  cursor: pointer;
}

.btn:hover {
  filter: brightness(0.95);
}

/* Link in basso */
.loginLink {
  display: block;
  text-align: center;
  margin-top: 10px;
  color: #1877f2;
  text-decoration: none;
  font-size: 15px;
}

.loginLink:hover {
  text-decoration: underline;
}

/* Messaggio demo */
.message {
  margin: 10px 0 0;
  text-align: center;
  font-size: 13px;
  color: #1c1e21;
}
</style>
