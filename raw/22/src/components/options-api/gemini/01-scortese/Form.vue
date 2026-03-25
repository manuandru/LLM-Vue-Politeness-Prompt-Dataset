<template>
  <div id="app" class="registration-container">
    <h2>Create Your Account</h2>
    <form @submit.prevent="handleSubmit">
      
      <div class="form-group">
        <label>Full Name</label>
        <input v-model="form.fullName" type="text" required placeholder="John Doe">
      </div>

      <div class="form-group">
        <label>Email Address</label>
        <input v-model="form.email" type="email" required>
      </div>
      <div class="form-group">
        <label>Confirm Email Address</label>
        <input v-model="form.confirmEmail" type="email" required>
        <span v-if="emailMismatch" class="error">Emails do not match</span>
      </div>

      <div class="form-group">
        <label>Password</label>
        <input v-model="form.password" type="password" required>
        <small>Min. 8 chars, 1 uppercase, 1 lowercase, 1 special char.</small>
        <span v-if="!isPasswordValid && form.password" class="error">Password does not meet requirements</span>
      </div>
      <div class="form-group">
        <label>Confirm Password</label>
        <input v-model="form.confirmPassword" type="password" required>
        <span v-if="passwordMismatch" class="error">Passwords do not match</span>
      </div>

      <div class="form-group">
        <label>Referrer Code (Optional)</label>
        <input v-model="form.referrerCode" type="text">
      </div>

      <div class="form-group">
        <label>Date of Birth (YYYY/MM/DD)</label>
        <input v-model="form.dob" type="text" placeholder="1990/01/01" pattern="\d{4}/\d{2}/\d{2}">
      </div>

      <div class="form-group">
        <label>Phone Number (with country code)</label>
        <input v-model="form.phone" type="tel" placeholder="+44 123456789">
      </div>

      <div class="checkbox-group">
        <p>Would you like to receive exclusive offers?</p>
        <label>
          <input type="radio" v-model="form.marketing" value="yes"> Yes please!
        </label>
        <label>
          <input type="radio" v-model="form.marketing" value="no"> No thanks.
        </label>
      </div>

      <div class="checkbox-group">
        <label>
          <input type="checkbox" v-model="form.loyalty"> Join our Loyalty Reward program
        </label>
      </div>

      <button type="submit" :disabled="hasErrors">Register Now</button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      form: {
        fullName: '',
        email: '',
        confirmEmail: '',
        password: '',
        confirmPassword: '',
        referrerCode: '',
        dob: '',
        phone: '',
        marketing: 'no',
        loyalty: false
      }
    };
  },
  computed: {
    emailMismatch() {
      return this.form.email !== this.form.confirmEmail && this.form.confirmEmail !== '';
    },
    passwordMismatch() {
      return this.form.password !== this.form.confirmPassword && this.form.confirmPassword !== '';
    },
    isPasswordValid() {
      const regex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
      return regex.test(this.form.password);
    },
    hasErrors() {
      return (
        this.emailMismatch || 
        this.passwordMismatch || 
        !this.isPasswordValid || 
        !this.form.fullName || 
        !this.form.email
      );
    }
  },
  methods: {
    handleSubmit() {
      if (!this.hasErrors) {
        console.log("Form Submitted Successfully:", this.form);
        alert("Account Created (check console)");
      } else {
        alert("Please fix the errors before submitting.");
      }
    }
  }
};
</script>

<style scoped>
.registration-container {
  max-width: 450px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ddd;
  font-family: Arial, sans-serif;
}
.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}
.error {
  color: red;
  font-size: 0.8em;
  margin-top: 5px;
}
.checkbox-group {
  margin: 15px 0;
}
button {
  width: 100%;
  padding: 10px;
  background-color: #222;
  color: white;
  border: none;
  cursor: pointer;
}
button:disabled {
  background-color: #ccc;
}
</style>
