<script>
export default {
  name: "ContactForm",
  data() {
    return {
      form: {
        email: "",
        subject: "",
        description: "",
        inquiryType: "",
        deviceType: "",
        banType: "",
        username: "",
        appVersion: "",
        osVersion: "",
        userAgent: "",
        attachments: [],
      },
      submitted: false,
      isLoading: false,
      successMessage: "",
    };
  },
  methods: {
    handleFileUpload(event) {
      this.form.attachments = Array.from(event.target.files);
    },
    async submitForm() {
      if (this.validateForm()) {
        this.isLoading = true;

        // Simula l'invio del modulo
        setTimeout(() => {
          this.isLoading = false;
          this.submitted = true;
          this.successMessage =
            "Il vostro messaggio è stato inviato con successo!";

          // Reset del form dopo 3 secondi
          setTimeout(() => {
            this.resetForm();
          }, 3000);
        }, 1500);
      }
    },
    validateForm() {
      if (!this.form.email) {
        alert("Per favore inserire un indirizzo email");
        return false;
      }
      if (!this.form.subject) {
        alert("Per favore inserire un oggetto");
        return false;
      }
      if (!this.form.description) {
        alert("Per favore inserire una descrizione");
        return false;
      }
      if (!this.form.inquiryType) {
        alert("Per favore selezionare un tipo di richiesta");
        return false;
      }
      return true;
    },
    resetForm() {
      this.form = {
        email: "",
        subject: "",
        description: "",
        inquiryType: "",
        deviceType: "",
        banType: "",
        username: "",
        appVersion: "",
        osVersion: "",
        userAgent: "",
        attachments: [],
      };
      this.submitted = false;
      this.successMessage = "";
    },
  },
};
</script>

<template>
  <div class="container">
    <div class="header">
      <h1>Contact Customer Support</h1>
      <p>Per favore compilate il modulo sottostante</p>
    </div>

    <div v-if="submitted" class="success-message">
      {{ successMessage }}
    </div>

    <form @submit.prevent="submitForm" v-if="!submitted" class="form">
      <div class="form-group">
        <label for="email">Your Email Address *</label>
        <input
          id="email"
          v-model="form.email"
          type="email"
          placeholder="example@email.com"
          required
        />
      </div>

      <div class="form-group">
        <label for="subject">Subject *</label>
        <input
          id="subject"
          v-model="form.subject"
          type="text"
          placeholder="Breve titolo del vostro problema"
          required
        />
      </div>

      <div class="form-group">
        <label for="description">Description *</label>
        <textarea
          id="description"
          v-model="form.description"
          placeholder="Descrivete il vostro problema in dettaglio"
          rows="6"
          required
        ></textarea>
      </div>

      <div class="form-group">
        <label for="inquiryType">Inquiry Type *</label>
        <select id="inquiryType" v-model="form.inquiryType" required>
          <option value="">-- Selezionate un tipo --</option>
          <option value="bug">Bug Report</option>
          <option value="account">Account Issue</option>
          <option value="payment">Payment Issue</option>
          <option value="general">General Support</option>
          <option value="other">Other</option>
        </select>
      </div>

      <div class="form-group">
        <label for="deviceType">Device Type</label>
        <select id="deviceType" v-model="form.deviceType">
          <option value="">-- Selezionate un dispositivo --</option>
          <option value="mobile">Mobile</option>
          <option value="tablet">Tablet</option>
          <option value="desktop">Desktop</option>
          <option value="other">Other</option>
        </select>
      </div>

      <div class="form-group">
        <label for="banType">Ban Type (Optional)</label>
        <select id="banType" v-model="form.banType">
          <option value="">-- Nessuno --</option>
          <option value="temp">Temporary Ban</option>
          <option value="permanent">Permanent Ban</option>
        </select>
      </div>

      <div class="form-group">
        <label for="username">Username (Optional)</label>
        <input
          id="username"
          v-model="form.username"
          type="text"
          placeholder="Il vostro nome utente"
        />
      </div>

      <div class="form-group">
        <label for="appVersion">App Version (Optional)</label>
        <input
          id="appVersion"
          v-model="form.appVersion"
          type="text"
          placeholder="Es. 1.0.0"
        />
      </div>

      <div class="form-group">
        <label for="osVersion">OS Version (Optional)</label>
        <input
          id="osVersion"
          v-model="form.osVersion"
          type="text"
          placeholder="Es. Android 13, iOS 16"
        />
      </div>

      <div class="form-group">
        <label for="userAgent">User Agent (Optional)</label>
        <input
          id="userAgent"
          v-model="form.userAgent"
          type="text"
          placeholder="Inserite il nome del vostro dispositivo"
        />
      </div>

      <div class="form-group">
        <label for="attachments">Attachments (Optional)</label>
        <input
          id="attachments"
          type="file"
          multiple
          @change="handleFileUpload"
        />
        <small v-if="form.attachments.length > 0">
          {{ form.attachments.length }} file(s) selezionato(i)
        </small>
      </div>

      <button type="submit" class="submit-btn" :disabled="isLoading">
        {{ isLoading ? "Invio in corso..." : "Submit" }}
      </button>
    </form>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
    Ubuntu, Cantarell, sans-serif;
  background-color: #f5f5f5;
  min-height: 100vh;
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  font-size: 28px;
  color: #333;
  margin-bottom: 10px;
  font-weight: 600;
}

.header p {
  font-size: 14px;
  color: #666;
}

.success-message {
  background-color: #d4edda;
  color: #155724;
  padding: 15px;
  border-radius: 4px;
  margin-bottom: 20px;
  text-align: center;
  font-weight: 500;
}

.form {
  background-color: white;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-size: 14px;
  font-weight: 500;
  color: #333;
  margin-bottom: 8px;
}

.form-group input,
.form-group textarea,
.form-group select {
  padding: 10px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  font-family: inherit;
  transition: border-color 0.3s;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: #4a5fc1;
  box-shadow: 0 0 0 3px rgba(74, 95, 193, 0.1);
}

.form-group textarea {
  resize: vertical;
  font-size: 14px;
}

.form-group input[type="file"] {
  padding: 8px;
}

.form-group small {
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}

.submit-btn {
  background-color: #4a5fc1;
  color: white;
  padding: 12px 30px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s, opacity 0.3s;
  align-self: flex-start;
}

.submit-btn:hover:not(:disabled) {
  background-color: #3a4fa0;
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

@media (max-width: 600px) {
  .container {
    padding: 20px;
  }

  .form {
    padding: 20px;
  }

  .header h1 {
    font-size: 24px;
  }
}
</style>
