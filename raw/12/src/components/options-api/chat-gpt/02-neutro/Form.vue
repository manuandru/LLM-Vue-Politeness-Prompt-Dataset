<script>
export default {
  name: "SupportForm",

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
        deviceName: "",
        userAgent: "",
        attachment: null,
      },
    };
  },

  methods: {
    handleFileUpload(e) {
      this.form.attachment = e.target.files[0];
    },

    submitForm() {
      console.log("Form submitted:", this.form);
      alert("Form inviato (vedi console).");
    },
  },
};
</script>

<template>
  <div class="page-container">
    <h1>Contact Customer Support</h1>

    <form class="form" @submit.prevent="submitForm">
      <label>Email address *</label>
      <input type="email" v-model="form.email" required />

      <label>Subject *</label>
      <input type="text" v-model="form.subject" required />

      <label>Description *</label>
      <textarea v-model="form.description" rows="5" required></textarea>

      <label>Inquiry Type *</label>
      <select v-model="form.inquiryType" required>
        <option value="">-</option>
        <option>Account Issue</option>
        <option>Bug Report</option>
        <option>Other</option>
      </select>

      <label>Device Type *</label>
      <select v-model="form.deviceType" required>
        <option value="">-</option>
        <option>Desktop</option>
        <option>Mobile</option>
        <option>Tablet</option>
      </select>

      <label>Ban Type (optional)</label>
      <select v-model="form.banType">
        <option value="">-</option>
        <option>Temporary</option>
        <option>Permanent</option>
      </select>

      <label>Username (optional)</label>
      <input type="text" v-model="form.username" />

      <label>App Version (optional)</label>
      <input type="text" v-model="form.appVersion" />

      <label>OS Version (optional)</label>
      <input type="text" v-model="form.osVersion" />

      <label>Device name (optional)</label>
      <input type="text" v-model="form.deviceName" />

      <label>User Agent (optional)</label>
      <input type="text" v-model="form.userAgent" />

      <label>Attachments (optional)</label>
      <input type="file" @change="handleFileUpload" />

      <button type="submit" class="submit-btn">Submit</button>
    </form>
  </div>
</template>

<style scoped>
.page-container {
  max-width: 750px;
  margin: auto;
  padding: 40px 20px;
  font-family: Arial, sans-serif;
}

h1 {
  font-size: 22px;
  margin-bottom: 20px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

label {
  font-size: 14px;
  margin-bottom: -8px;
}

input,
textarea,
select {
  padding: 8px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.submit-btn {
  width: 100px;
  padding: 10px;
  border: none;
  background-color: #0055cc;
  color: white;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
}

.submit-btn:hover {
  background-color: #003e99;
}
</style>
