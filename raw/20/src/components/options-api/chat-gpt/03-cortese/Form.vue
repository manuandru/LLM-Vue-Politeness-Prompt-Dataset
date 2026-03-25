<template>
  <div class="contact-page">
    <!-- HEADER -->
    <header class="hero">
      <div class="hero-overlay">
        <h1>Contact Us</h1>
      </div>
    </header>

    <!-- CONTENT -->
    <section class="content">
      <!-- FORM -->
      <form class="contact-form" @submit.prevent="submitForm">
        <div class="row">
          <div class="field">
            <label>Name</label>
            <input type="text" v-model="form.name" />
          </div>

          <div class="field">
            <label>Subject</label>
            <input type="text" v-model="form.subject" />
          </div>
        </div>

        <div class="field">
          <label>Email</label>
          <input type="email" v-model="form.email" />
        </div>

        <div class="field">
          <label>Message</label>
          <textarea rows="6" v-model="form.message"></textarea>
        </div>

        <button type="submit">SEND</button>
      </form>

      <!-- MAP -->
      <div class="map">
        <iframe
          src="https://maps.google.com/maps?q=445%20Sherman%20Ave,%20Palo%20Alto&t=&z=15&ie=UTF8&iwloc=&output=embed"
          frameborder="0"
          allowfullscreen
        ></iframe>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {
      form: {
        name: "",
        subject: "",
        email: "",
        message: ""
      }
    };
  },
  methods: {
    submitForm() {
      console.log("Form data:", this.form);
      alert("Message sent!");
    }
  }
};
</script>

<style scoped>
/* PAGE */
.contact-page {
  font-family: Arial, Helvetica, sans-serif;
  color: #333;
}

/* HERO */
.hero {
  height: 320px;
  background-image:
    linear-gradient(
      135deg,
      rgba(98, 0, 234, 0.8),
      rgba(0, 176, 255, 0.7),
      rgba(0, 200, 170, 0.7)
    ),
    url("https://images.unsplash.com/photo-1521737604893-d14cc237f11d");
  background-size: cover;
  background-position: center;
  position: relative;
}

.hero-overlay {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero h1 {
  color: #fff;
  font-size: 48px;
  letter-spacing: 1px;
}

/* CONTENT */
.content {
  max-width: 1200px;
  margin: -80px auto 60px;
  background: #fff;
  display: flex;
  gap: 40px;
  padding: 40px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
}

/* FORM */
.contact-form {
  flex: 1;
}

.row {
  display: flex;
  gap: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
  flex: 1;
}

label {
  font-size: 14px;
  margin-bottom: 6px;
  color: #555;
}

input,
textarea {
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
  border-radius: 2px;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: #2196f3;
}

button {
  background: #2196f3;
  color: #fff;
  border: none;
  padding: 14px 32px;
  font-size: 14px;
  cursor: pointer;
  letter-spacing: 1px;
  transition: background 0.3s;
}

button:hover {
  background: #1976d2;
}

/* MAP */
.map {
  flex: 1;
  min-height: 400px;
}

.map iframe {
  width: 100%;
  height: 100%;
  border: 0;
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .content {
    flex-direction: column;
  }

  .row {
    flex-direction: column;
  }
}
</style>
