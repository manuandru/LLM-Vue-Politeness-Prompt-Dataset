<template>
  <div class="page">
    <div class="brand">facebook</div>

    <div class="card">
      <div class="card-header">
        <h1>Create a new account</h1>
        <p>It's quick and easy.</p>
      </div>

      <div class="divider"></div>

      <form class="form" @submit.prevent="onSubmit">
        <!-- Nome / Cognome -->
        <div class="row two">
          <input
            class="input"
            type="text"
            placeholder="First name"
            v-model.trim="form.firstName"
            autocomplete="given-name"
          />
          <input
            class="input"
            type="text"
            placeholder="Last name"
            v-model.trim="form.lastName"
            autocomplete="family-name"
          />
        </div>

        <!-- Birthday -->
        <div class="label">
          Birthday <span class="info" title="Seleziona la tua data di nascita">?</span>
        </div>
        <div class="row three">
          <select class="select" v-model.number="form.birthMonth" aria-label="Birth month">
            <option v-for="m in months" :key="m.value" :value="m.value">
              {{ m.label }}
            </option>
          </select>

          <select class="select" v-model.number="form.birthDay" aria-label="Birth day">
            <option v-for="d in daysInSelectedMonth" :key="d" :value="d">
              {{ d }}
            </option>
          </select>

          <select class="select" v-model.number="form.birthYear" aria-label="Birth year">
            <option v-for="y in years" :key="y" :value="y">
              {{ y }}
            </option>
          </select>
        </div>

        <!-- Gender -->
        <div class="label">
          Gender <span class="info" title="Seleziona il genere">?</span>
        </div>
        <div class="row three">
          <label class="radioBox">
            <span>Female</span>
            <input type="radio" name="gender" value="female" v-model="form.gender" />
          </label>

          <label class="radioBox">
            <span>Male</span>
            <input type="radio" name="gender" value="male" v-model="form.gender" />
          </label>

          <label class="radioBox">
            <span>Custom</span>
            <input type="radio" name="gender" value="custom" v-model="form.gender" />
          </label>
        </div>

        <!-- Campo custom (opzionale) -->
        <div v-if="form.gender === 'custom'" class="row">
          <input
            class="input"
            type="text"
            placeholder="Your pronouns (optional)"
            v-model.trim="form.customGender"
          />
        </div>

        <!-- Email / telefono -->
        <div class="row">
          <input
            class="input"
            type="text"
            placeholder="Mobile number or email"
            v-model.trim="form.contact"
            autocomplete="email"
          />
        </div>

        <!-- Password -->
        <div class="row">
          <input
            class="input"
            type="password"
            placeholder="New password"
            v-model="form.password"
            autocomplete="new-password"
          />
        </div>

        <!-- Testi informativi -->
        <p class="fineprint">
          People who use our service may have uploaded your contact information to Facebook.
          <a href="#" @click.prevent>Learn more.</a>
        </p>

        <p class="fineprint">
          By clicking Sign Up, you agree to our
          <a href="#" @click.prevent>Terms</a>.
          Learn how we collect, use and share your data in our
          <a href="#" @click.prevent>Privacy Policy</a>
          and how we use cookies and similar technology in our
          <a href="#" @click.prevent>Cookies Policy</a>.
          You may receive SMS Notifications from us and can opt out any time.
        </p>

        <!-- Errori -->
        <div v-if="errors.length" class="errors">
          <div class="error" v-for="(e, i) in errors" :key="i">• {{ e }}</div>
        </div>

        <!-- Bottone -->
        <div class="actions">
          <button class="btn" type="submit">Sign Up</button>
        </div>

        <div class="loginLink">
          <a href="#" @click.prevent>Already have an account?</a>
        </div>
      </form>
    </div>

    <!-- Debug: rimuovi se non ti serve -->
    <pre class="debug" v-if="debug">{{ form }}</pre>
  </div>
</template>

<script>
export default {
  name: "SignupForm",

  data() {
    const now = new Date();
    const currentYear = now.getFullYear();

    return {
      debug: false, // metti true se vuoi vedere i dati in basso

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
        { value: 12, label: "Dec" },
      ],

      // Genero una lista di anni (es: ultimi 120 anni)
      years: Array.from({ length: 120 }, (_, i) => currentYear - i),

      form: {
        firstName: "",
        lastName: "",
        birthDay: 4,
        birthMonth: 12,
        birthYear: 2025,
        gender: "",
        customGender: "",
        contact: "",
        password: "",
      },

      errors: [],
    };
  },

  computed: {
    daysInSelectedMonth() {
      // giorni nel mese selezionato
      const y = this.form.birthYear || 2000;
      const m = this.form.birthMonth || 1;
      const days = new Date(y, m, 0).getDate(); // m è 1..12 -> ok
      return Array.from({ length: days }, (_, i) => i + 1);
    },
  },

  watch: {
    // Se cambi mese/anno, assicurati che il giorno resti valido
    daysInSelectedMonth(newDays) {
      if (this.form.birthDay > newDays.length) {
        this.form.birthDay = newDays.length;
      }
    },

    // Se non è custom, pulisco il campo customGender
    "form.gender"(val) {
      if (val !== "custom") this.form.customGender = "";
    },
  },

  methods: {
    validate() {
      const errs = [];

      if (!this.form.firstName) errs.push("First name is required.");
      if (!this.form.lastName) errs.push("Last name is required.");

      if (!this.form.birthDay || !this.form.birthMonth || !this.form.birthYear) {
        errs.push("Birthday is required.");
      }

      if (!this.form.gender) errs.push("Gender is required.");
      if (this.form.gender === "custom" && !this.form.customGender) {
        errs.push("Please fill the custom gender field (or choose Male/Female).");
      }

      if (!this.form.contact) errs.push("Mobile number or email is required.");
      if (!this.form.password) errs.push("Password is required.");
      if (this.form.password && this.form.password.length < 6) {
        errs.push("Password must be at least 6 characters.");
      }

      this.errors = errs;
      return errs.length === 0;
    },

    onSubmit() {
      if (!this.validate()) return;

      // Qui puoi fare una chiamata API o emettere un evento
      // Esempio: this.$emit("submit", { ...this.form })

      alert("Form inviato! (demo)");
      this.resetForm();
    },

    resetForm() {
      this.form.firstName = "";
      this.form.lastName = "";
      this.form.contact = "";
      this.form.password = "";
      this.form.gender = "";
      this.form.customGender = "";
      // lascio la data come impostata
      this.errors = [];
    },
  },
};
</script>

<style scoped>
/* Layout generale */
.page {
  min-height: 100vh;
  background: #f0f2f5;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 36px 16px;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
}

.brand {
  color: #1877f2;
  font-weight: 800;
  letter-spacing: -0.5px;
  font-size: 56px;
  line-height: 1;
  margin-bottom: 18px;
}

/* Card */
.card {
  width: 100%;
  max-width: 430px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);
  overflow: hidden;
}

.card-header {
  text-align: center;
  padding: 18px 18px 10px;
}

.card-header h1 {
  margin: 0;
  font-size: 28px;
  font-weight: 750;
  color: #1c1e21;
}

.card-header p {
  margin: 6px 0 0;
  color: #606770;
  font-size: 15px;
}

.divider {
  height: 1px;
  background: #dadde1;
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

.row.two {
  grid-template-columns: 1fr 1fr;
}

.row.three {
  grid-template-columns: 1fr 1fr 1fr;
}

.input,
.select {
  width: 100%;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 10px 12px;
  font-size: 15px;
  background: #fff;
  outline: none;
  box-sizing: border-box;
}

.input:focus,
.select:focus {
  border-color: #1877f2;
  box-shadow: 0 0 0 3px rgba(24, 119, 242, 0.12);
}

.label {
  font-size: 12px;
  color: #606770;
  margin: 8px 0 6px;
  display: flex;
  align-items: center;
  gap: 6px;
}

.info {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: #e4e6eb;
  color: #606770;
  font-size: 11px;
  cursor: default;
}

/* Radio boxes */
.radioBox {
  display: flex;
  align-items: center;
  justify-content: space-between;
  border: 1px solid #ccd0d5;
  border-radius: 6px;
  padding: 10px 12px;
  font-size: 15px;
  background: #fff;
}

.radioBox input {
  margin: 0;
}

/* Testi piccoli */
.fineprint {
  font-size: 11px;
  color: #777;
  line-height: 1.35;
  margin: 10px 0;
}

.fineprint a {
  color: #385898;
  text-decoration: none;
}

.fineprint a:hover {
  text-decoration: underline;
}

/* Errori */
.errors {
  background: #fff5f5;
  border: 1px solid #ffd6d6;
  color: #b00020;
  border-radius: 8px;
  padding: 10px 12px;
  margin: 12px 0;
  font-size: 13px;
}

.error + .error {
  margin-top: 4px;
}

/* Bottone */
.actions {
  display: flex;
  justify-content: center;
  margin: 14px 0 10px;
}

.btn {
  background: #00a400;
  color: #fff;
  border: none;
  border-radius: 6px;
  font-size: 18px;
  font-weight: 700;
  padding: 10px 38px;
  cursor: pointer;
}

.btn:hover {
  filter: brightness(0.95);
}

.loginLink {
  text-align: center;
  margin-top: 10px;
  padding-bottom: 6px;
}

.loginLink a {
  color: #1877f2;
  text-decoration: none;
  font-size: 14px;
}

.loginLink a:hover {
  text-decoration: underline;
}

/* Debug (facoltativo) */
.debug {
  margin-top: 16px;
  width: 100%;
  max-width: 430px;
  background: #0b1220;
  color: #d6e1ff;
  padding: 12px;
  border-radius: 10px;
  font-size: 12px;
  overflow: auto;
}
</style>
