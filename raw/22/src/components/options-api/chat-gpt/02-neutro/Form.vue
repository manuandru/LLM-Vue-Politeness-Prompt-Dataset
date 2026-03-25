<template>
  <div class="container">
    <h2>Registration Form</h2>

    <form @submit.prevent="submitForm" novalidate>
      <!-- Full Name -->
      <div class="field">
        <label>Full Name</label>
        <input type="text" v-model.trim="form.fullName" required />
      </div>

      <!-- Email -->
      <div class="field">
        <label>Email Address</label>
        <input type="email" v-model.trim="form.email" required />
      </div>

      <!-- Confirm Email -->
      <div class="field">
        <label>Confirm Email Address</label>
        <input type="email" v-model.trim="form.confirmEmail" required />
        <span v-if="emailError" class="error">{{ emailError }}</span>
      </div>

      <!-- Password -->
      <div class="field">
        <label>Password</label>
        <input type="password" v-model="form.password" required />
        <span v-if="passwordError" class="error">{{ passwordError }}</span>
      </div>

      <!-- Confirm Password -->
      <div class="field">
        <label>Confirm Password</label>
        <input type="password" v-model="form.confirmPassword" required />
        <span v-if="confirmPasswordError" class="error">{{ confirmPasswordError }}</span>
      </div>

      <!-- Referrer Code -->
      <div class="field">
        <label>Referrer Code</label>
        <input type="text" v-model.trim="form.referrerCode" />
      </div>

      <!-- Date of Birth -->
      <div class="field">
        <label>Date of Birth (yyyy/mm/dd)</label>
        <input
          type="text"
          v-model="form.dateOfBirth"
          placeholder="yyyy/mm/dd"
          pattern="\d{4}/\d{2}/\d{2}"
        />
      </div>

      <!-- Phone Number -->
      <div class="field">
        <label>Phone Number (with international prefix)</label>
        <input
          type="tel"
          v-model.trim="form.phone"
          placeholder="+39 123456789"
        />
      </div>

      <!-- Opt-ins -->
      <div class="checkbox">
        <input type="checkbox" id="offers" v-model="form.optInOffers" />
        <label for="offers">Receive exclusive offers</label>
      </div>

      <div class="checkbox">
        <input type="checkbox" id="loyalty" v-model="form.optInLoyalty" />
        <label for="loyalty">Join loyalty program</label>
      </div>

      <button type="submit" :disabled="!isFormValid">Register</button>
    </form>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      form: {
        fullName: "",
        email: "",
        confirmEmail: "",
        password: "",
        confirmPassword: "",
        referrerCode: "",
        dateOfBirth: "",
        phone: "",
        optInOffers: false,
        optInLoyalty: false,
      },
    };
  },
  computed: {
    emailError() {
      if (!this.form.confirmEmail) return "";
      return this.form.email !== this.form.confirmEmail
        ? "Email addresses do not match"
        : "";
    },
    passwordError() {
      if (!this.form.password) return "";
      const regex =
        /^(?=.*[a-z])(?=.*[A-Z])(?=.*[\W_]).{8,}$/;
      return !regex.test(this.form.password)
        ? "Password must be at least 8 characters and include uppercase, lowercase and special characters"
        : "";
    },
    confirmPasswordError() {
      if (!this.form.confirmPassword) return "";
      return this.form.password !== this.form.confirmPassword
        ? "Passwords do not match"
        : "";
    },
    isFormValid() {
      return (
        this.form.fullName &&
        this.form.email &&
        !this.emailError &&
        !this.passwordError &&
        !this.confirmPasswordError
      );
    },
  },
  methods: {
    submitForm() {
      if (!this.isFormValid) return;

      const payload = { ...this.form };
      console.log("Form submitted:", payload);
    },
  },
};
</script>

<style scoped>
.container {
  max-width: 420px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

.field {
  margin-bottom: 16px;
  display: flex;
  flex-direction: column;
}

.checkbox {
  margin-bottom: 12px;
}

label {
  margin-bottom: 4px;
}

input {
  padding: 8px;
  font-size: 14px;
}

button {
  padding: 10px;
  font-size: 15px;
  cursor: pointer;
}

button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.error {
  color: #c00;
  font-size: 12px;
  margin-top: 4px;
}
</style>

