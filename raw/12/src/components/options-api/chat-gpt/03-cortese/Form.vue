<script>
export default {
  name: "ContactSupport",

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
        attachments: [],
      },
    };
  },

  methods: {
    handleFileUpload(event) {
      this.form.attachments = [...event.target.files];
    },

    submitForm() {
      console.log("FORM DATA:", this.form);
      alert("Richiesta inviata! (vedi console)");
    },
  },
};
</script>

<template>
  <div class="container">
    <h2>Contact Customer Support</h2>

    <form class="form" @submit.prevent="submitForm">
      <label>Email address*</label>
      <input v-model="form.email" type="email" required />

      <label>Subject*</label>
      <input v-model="form.subject" type="text" required />

      <label>Description*</label>
      <textarea v-model="form.description" required></textarea>

      <label>Inquiry Type*</label>
      <select v-model="form.inquiryType" required>
        <option disabled value="">Select…</option>
        <option>Account</option>
        <option>Technical</option>
        <option>Report</option>
        <option>Other</option>
      </select>

      <label>Device Type*</label>
      <select v-model="form.deviceType" required>
        <option disabled value="">Select…</option>
        <option>Desktop</option>
        <option>Mobile</option>
        <option>Tablet</option>
      </select>

      <label>Ban Type ID (optional)</label>
      <input v-model="form.banType" type="text" />

      <label>Username (optional)</label>
      <input v-model="form.username" type="text" />

      <label>App Version (optional)</label>
      <input v-model="form.appVersion" type="text" />

      <label>OS Version (optional)</label>
      <input v-model="form.osVersion" type="text" />

      <label>Device Name (optional)</label>
      <input v-model="form.deviceName" type="text" />

      <label>User Agent (optional)</label>
      <input v-model="form.userAgent" type="text" />

      <label>Attachments (optional)</label>
      <input type="file" multiple @change="handleFileUpload" />

      <button type="submit">Submit</button>
    </form>
  </div>
</template>

<style scoped>
.container {
  max-width: 700px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h2 {
  margin-bottom: 25px;
  color: #2a2a2a;
  font-size: 24px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

label {
  font-size: 14px;
  font-weight: bold;
  margin-top: 8px;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #bdbdbd;
  border-radius: 4px;
  font-size: 14px;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

button {
  margin-top: 12px;
  padding: 10px;
  background-color: #3b5ea9;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 15px;
}

button:hover {
  background-color: #2f4f8c;
}
</style>
