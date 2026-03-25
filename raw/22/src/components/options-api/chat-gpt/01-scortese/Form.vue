<template>
  <div class="container">
    <h1>AllBeauty Registration</h1>

    <form @submit.prevent="submitForm">
      <!-- Full Name -->
      <div class="field">
        <label>Full Name</label>
        <input v-model="form.fullName" type="text" required />
      </div>

      <!-- Email -->
      <div class="field">
        <label>Email Address</label>
        <input v-model="form.email" type="email" required />
      </div>

      <!-- Confirm Email -->
      <div class="field">
        <label>Confirm Email Address</label>
        <input v-model="form.confirmEmail" type="email" required />
        <span v-if="emailError" class="error">{{ emailError }}</span>
      </div>

      <!-- Password -->
      <div class="field">
        <label>Password</label>
        <input v-model="form.password" type="password" required />
        <span v-if="passwordError" class="error">{{ passwordError }}</span>
      </div>

      <!-- Confirm Password -->
      <div class="field">
        <label>Confirm Password</label>
        <input v-model="form.confirmPassword" type="password" required />
        <span v-if="confirmPasswordError" class="error">
          {{ confirmPasswordError }}
        </span>
      </div>

      <!-- Referrer Code -->
      <div class="field">
        <label>Referrer Code</label>
        <input v-model="form.referrerCode" type="text" />
      </div>

      <!-- Date of Birth -->
      <div class="field">
        <label>Date of Birth (yyyy/mm/dd)</label>
        <input v-model="form.dob" type="text" placeholder="yyyy/mm/dd" />
        <span v-if="dobError" class="error">{{ dobError }}</span>
      </div>

      <!-- Phone Number -->
      <div class="field">
        <label>Phone Number (with international prefix)</label>
        <input v-model="form.phone" type="tel" placeholder="+39 123456789" />
        <span v-if="phoneError" class="error">{{ phoneError }}</span>
      </div>

      <!-- Exclusive Offers -->
      <div class="field">
        <label>Exclusive Offers</label>
        <div class="inline">
          <label>
            <input type="radio" value="yes" v-model="form.offers" />
            Yes please
          </label>
          <label>
            <input type="radio" value="no" v-model="form.offers" />
            No thanks
          </label>
        </div>
      </div>

      <!-- Loyalty Reward -->
      <div class="field checkbox">
        <label>
          <input type="checkbox" v-model="form.loyalty" />
          Join loyalty reward program
        </label>
      </div>

      <button type="submit" :disabled="!isFormValid">
        Register
      </button>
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
        dob: "",
        phone: "",
        offers: "",
        loyalty: false,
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
      const p = this.form.password;
      if (!p) return "";

      const regex =
        /^(?=.*[a-z])(?=.*[A-Z])(?=.*[\W_]).{8,}$/;

      return regex.test(p)
        ? ""
        : "Password must be at least 8 characters and include uppercase, lowercase and special characters";
    },
    confirmPasswordError() {
      if (!this.form.confirmPassword) return "";
      return this.form.password !== this.form.confirmPassword
        ? "Passwords do not match"
        : "";
    },
    dobError() {
      if (!this.form.dob) return "";
      return /^\d{4}\/\d{2}\/\d{2}$/.test(this.form.dob)
        ? ""
        : "Date format must be yyyy/mm/dd";
    },
    phoneError() {
      if (!this.form.phone) return "";
      return /^\+\d{1,4}\s?\d{6,14}$/.test(this.form.phone)
        ? ""
        : "Phone number must include international prefix";
    },
    isFormValid() {
      return (
        this.form.fullName &&
        this.form.email &&
        !this.emailError &&
        !this.passwordError &&
        !this.confirmPasswordError &&
        !this.dobError &&
        !this.phoneError &&
        this.form.offers !== ""
      );
    },
  },
  methods: {
    submitForm() {
      if (!this.isFormValid) return;
      alert("Registration successful");
      console.log(this.form);
    },
  },
};
</script>

<style scoped>
.container {
  max-width: 500px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

.field {
  margin-bottom: 16px;
}

.inline {
  display: flex;
  gap: 20px;
}

.checkbox {
  margin-top: 10px;
}

label {
  display: block;
  margin-bottom: 6px;
}

input {
  width: 100%;
  padding: 8px;
}

button {
  width: 100%;
  padding: 10px;
  font-weight: bold;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.error {
  color: red;
  font-size: 0.85em;
}
</style>
