<template>
  <div class="container">
    <h1>Create an Account</h1>

    <form @submit.prevent="submitForm" novalidate>
      <!-- Full Name -->
      <div class="field">
        <label>Full Name</label>
        <input v-model.trim="form.fullName" type="text" />
        <span v-if="errors.fullName">{{ errors.fullName }}</span>
      </div>

      <!-- Email -->
      <div class="field">
        <label>Email</label>
        <input v-model.trim="form.email" type="email" />
        <span v-if="errors.email">{{ errors.email }}</span>
      </div>

      <!-- Confirm Email -->
      <div class="field">
        <label>Confirm Email</label>
        <input v-model.trim="form.confirmEmail" type="email" />
        <span v-if="errors.confirmEmail">{{ errors.confirmEmail }}</span>
      </div>

      <!-- Password -->
      <div class="field">
        <label>Password</label>
        <input v-model="form.password" type="password" />
        <span v-if="errors.password">{{ errors.password }}</span>
      </div>

      <!-- Confirm Password -->
      <div class="field">
        <label>Confirm Password</label>
        <input v-model="form.confirmPassword" type="password" />
        <span v-if="errors.confirmPassword">{{ errors.confirmPassword }}</span>
      </div>

      <!-- Referrer Code -->
      <div class="field">
        <label>Referrer Code (optional)</label>
        <input v-model.trim="form.referrerCode" type="text" />
      </div>

      <!-- Date of Birth -->
      <div class="field">
        <label>Date of Birth</label>
        <input v-model="form.dateOfBirth" type="date" />
        <span v-if="errors.dateOfBirth">{{ errors.dateOfBirth }}</span>
      </div>

      <!-- Phone Number -->
      <div class="field">
        <label>Phone Number</label>
        <input v-model.trim="form.phoneNumber" type="tel" />
        <span v-if="errors.phoneNumber">{{ errors.phoneNumber }}</span>
      </div>

      <!-- Preferences -->
      <div class="checkboxes">
        <label>
          <input type="checkbox" v-model="form.exclusiveOffers" />
          Receive exclusive offers
        </label>

        <label>
          <input type="checkbox" v-model="form.loyaltyReward" />
          Join loyalty reward program
        </label>
      </div>

      <button type="submit" :disabled="!isFormValid">
        Create Account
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
        dateOfBirth: "",
        phoneNumber: "",
        exclusiveOffers: false,
        loyaltyReward: false,
      },
      errors: {},
    };
  },

  computed: {
    isFormValid() {
      this.validateForm();
      return Object.keys(this.errors).length === 0;
    },
  },

  methods: {
    validateForm() {
      const errors = {};

      if (!this.form.fullName) {
        errors.fullName = "Full name is required.";
      }

      if (!this.isValidEmail(this.form.email)) {
        errors.email = "Please enter a valid email address.";
      }

      if (this.form.email !== this.form.confirmEmail) {
        errors.confirmEmail = "Emails do not match.";
      }

      if (!this.isValidPassword(this.form.password)) {
        errors.password =
          "Password must be at least 8 characters and include uppercase, lowercase and a special character.";
      }

      if (this.form.password !== this.form.confirmPassword) {
        errors.confirmPassword = "Passwords do not match.";
      }

      if (!this.form.dateOfBirth) {
        errors.dateOfBirth = "Date of birth is required.";
      }

      if (!this.form.phoneNumber) {
        errors.phoneNumber = "Phone number is required.";
      }

      this.errors = errors;
    },

    isValidEmail(email) {
      const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return regex.test(email);
    },

    isValidPassword(password) {
      const regex =
        /^(?=.*[a-z])(?=.*[A-Z])(?=.*[^A-Za-z0-9]).{8,}$/;
      return regex.test(password);
    },

    submitForm() {
      this.validateForm();

      if (Object.keys(this.errors).length === 0) {
        alert("Account successfully created!");
        console.log("Form data:", this.form);
      }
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

h1 {
  text-align: center;
  margin-bottom: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 14px;
}

label {
  font-weight: bold;
  margin-bottom: 4px;
}

input {
  padding: 8px;
  font-size: 14px;
}

span {
  color: #d00;
  font-size: 12px;
  margin-top: 4px;
}

.checkboxes {
  margin: 16px 0;
}

.checkboxes label {
  display: block;
  font-weight: normal;
  margin-bottom: 6px;
}

button {
  width: 100%;
  padding: 10px;
  font-size: 15px;
  background-color: #000;
  color: #fff;
  border: none;
  cursor: pointer;
}

button:disabled {
  background-color: #999;
  cursor: not-allowed;
}
</style>

