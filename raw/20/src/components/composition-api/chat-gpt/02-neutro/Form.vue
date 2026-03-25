<template>
  <div class="contact-page">
    <!-- HEADER -->
    <header class="header">
      <div class="overlay"></div>

      <!-- Logo -->
      <img
        src="https://upload.wikimedia.org/wikipedia/commons/3/32/OpenCV_Logo_with_text_svg_version.svg"
        alt="OpenCV Logo"
        class="logo"
      />

      <!-- Titolo -->
      <h1 class="title">Contact Us</h1>
    </header>

    <!-- MAIN CONTENT -->
    <main class="content">
      <!-- COLONNA SINISTRA: FORM -->
      <section class="form-section">
        <form @submit.prevent>
          <div class="row">
            <div class="field half">
              <label for="name">Name</label>
              <input
                id="name"
                type="text"
                v-model="form.name"
                placeholder="Your name"
              />
            </div>

            <div class="field half">
              <label for="subject">Subject</label>
              <input
                id="subject"
                type="text"
                v-model="form.subject"
                placeholder="Subject"
              />
            </div>
          </div>

          <div class="row">
            <div class="field full">
              <label for="email">Email</label>
              <input
                id="email"
                type="email"
                v-model="form.email"
                placeholder="Your email"
              />
            </div>
          </div>

          <div class="row">
            <div class="field full">
              <label for="message">Message</label>
              <textarea
                id="message"
                v-model="form.message"
                placeholder="Your message"
              ></textarea>
            </div>
          </div>

          <div class="form-footer">
            <button type="submit">SEND</button>
          </div>
        </form>
      </section>

      <!-- COLONNA DESTRA: MAPPA -->
      <section class="map-section">
        <iframe
          title="OpenCV Location"
          src="https://maps.google.com/maps?q=445%20Sherman%20Ave,%20Palo%20Alto,%20CA,%2094306,%20USA&z=15&output=embed"
          frameborder="0"
          allowfullscreen
        ></iframe>
      </section>
    </main>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  name: '',
  subject: '',
  email: '',
  message: ''
})
</script>

<style scoped>
/* RESET BASE */
* {
  box-sizing: border-box;
}

.contact-page {
  font-family: Arial, Helvetica, sans-serif;
  color: #333;
}

/* HEADER */
.header {
  position: relative;
  height: 280px;
  background-image: url('https://images.unsplash.com/photo-1521737604893-d14cc237f11d');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
}

.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to right,
    rgba(128, 0, 128, 0.8),
    rgba(0, 180, 255, 0.8),
    rgba(0, 200, 180, 0.8)
  );
}

.logo {
  position: absolute;
  top: 20px;
  left: 20px;
  height: 40px;
  z-index: 2;
}

.title {
  color: white;
  font-size: 42px;
  z-index: 2;
}

/* MAIN CONTENT */
.content {
  display: flex;
  gap: 40px;
  padding: 60px;
  background-color: #fff;
}

/* FORM */
.form-section {
  flex: 1;
}

.row {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

.field {
  display: flex;
  flex-direction: column;
}

.field label {
  margin-bottom: 6px;
  font-size: 14px;
}

.field input,
.field textarea {
  padding: 10px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.field textarea {
  min-height: 140px;
  resize: vertical;
}

.half {
  width: 50%;
}

.full {
  width: 100%;
}

.form-footer {
  margin-top: 20px;
}

.form-footer button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 12px 32px;
  font-size: 14px;
  cursor: pointer;
  border-radius: 4px;
}

.form-footer button:hover {
  background-color: #0056b3;
}

/* MAPPA */
.map-section {
  flex: 1;
  min-height: 400px;
}

.map-section iframe {
  width: 100%;
  height: 100%;
  border-radius: 6px;
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .content {
    flex-direction: column;
  }

  .row {
    flex-direction: column;
  }

  .half {
    width: 100%;
  }
}
</style>
