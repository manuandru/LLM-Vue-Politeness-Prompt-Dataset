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
        attachment: null,
      },
      inquiryOptions: [
        "General Question",
        "Bug Report",
        "Account Issue",
        "Other",
      ],
      deviceOptions: ["Desktop", "Mobile", "Tablet"],
      banOptions: ["None", "Forum Ban", "Account Ban"],
    };
  },

  methods: {
    submitForm() {
      console.log("Submitted form:", this.form);
      alert("Form submitted (mock). Check console for output.");
    },

    handleFileUpload(e) {
      this.form.attachment = e.target.files[0];
    },
  },
};
</script>

<template>
  <div class="container">
    <h1>Contact Customer Support</h1>

    <form @submit.prevent="submitForm" class="form">
      <label>Email Address *</label>
      <input v-model="form.email" type="email" required />

      <label>Subject *</label>
      <input v-model="form.subject" type="text" required />

      <label>Description *</label>
      <textarea v-model="form.description" rows="6" required></textarea>

      <label>Inquiry Type *</label>
      <select v-model="form.inquiryType" required>
        <option disabled value="">Choose...</option>
        <option v-for="opt in inquiryOptions" :key="opt">{{ opt }}</option>
      </select>

      <label>Device Type *</label>
      <select v-model="form.deviceType" required>
        <option disabled value="">Choose...</option>
        <option v-for="opt in deviceOptions" :key="opt">{{ opt }}</option>
      </select>

      <label>Ban Type (optional)</label>
      <select v-model="form.banType">
        <option disabled value="">Choose...</option>
        <option v-for="opt in banOptions" :key="opt">{{ opt }}</option>
      </select>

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

      <label>Attachment (optional)</label>
      <input type="file" @change="handleFileUpload" />

      <button type="submit" class="submit-btn">Submit</button>
    </form>
  </div>
</template>

<style scoped>
.container {
  max-width: 720px;
  margin: 40px auto;
  padding: 24px;
  font-family: Arial, sans-serif;
}

h1 {
  margin-bottom: 24px;
  font-size: 26px;
  font-weight: bold;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

label {
  font-weight: bold;
  margin-top: 10px;
}

input,
textarea,
select {
  width: 100%;
  padding: 10px;
  font-size: 14px;
  border: 1px solid #d0d0d0;
  border-radius: 4px;
  background: white;
}

.submit-btn {
  width: 150px;
  margin-top: 20px;
  padding: 10px;
  background: #2f6bd8;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 15px;
  font-weight: bold;
  transition: 0.2s;
}

.submit-btn:hover {
  background: #2456ad;
}
</style>
