<template>
  <div class="contact-page">
    <!-- HEADER -->
    <header class="hero">
      <div class="hero-overlay"></div>

      <div class="hero-content">
        <div class="logo">OpenCV</div>
        <h1>Contact Us</h1>
      </div>
    </header>

    <!-- CONTENT -->
    <section class="content">
      <!-- FORM -->
      <form class="contact-form" @submit.prevent="handleSubmit">
        <div class="row">
          <div class="field">
            <label>Name</label>
            <input v-model="form.name" type="text" placeholder="Your name" />
          </div>

          <div class="field">
            <label>Subject</label>
            <input v-model="form.subject" type="text" placeholder="Subject" />
          </div>
        </div>

        <div class="field">
          <label>Email</label>
          <input v-model="form.email" type="email" placeholder="you@example.com" />
        </div>

        <div class="field">
          <label>Message</label>
          <textarea
            v-model="form.message"
            rows="5"
            placeholder="Write your message..."
          ></textarea>
        </div>

        <button type="submit" class="send-btn">
          SEND
        </button>
      </form>

      <!-- MAP -->
      <div class="map">
        <iframe
          title="Palo Alto Map"
          src="https://www.openstreetmap.org/export/embed.html?bbox=-122.1635%2C37.4445%2C-122.1565%2C37.4485&layer=mapnik&marker=37.4465%2C-122.1600"
          loading="lazy"
        ></iframe>
      </div>
    </section>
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

function handleSubmit() {
  console.log('Form submitted:', { ...form })
  alert('Message sent! 🚀')

  form.name = ''
  form.subject = ''
  form.email = ''
  form.message = ''
}
</script>

<style scoped>
/* RESET */
* {
  box-sizing: border-box;
  font-family: 'Segoe UI', system-ui, sans-serif;
}

/* PAGE */
.contact-page {
  min-height: 100vh;
  background: #f5f7fb;
}

/* HERO */
.hero {
  position: relative;
  height: 280px;
  background:
    linear-gradient(
      120deg,
      rgba(124, 58, 237, 0.85),
      rgba(56, 189, 248, 0.85),
      rgba(34, 197, 94, 0.85)
    ),
    repeating-linear-gradient(
      45deg,
      #e5e7eb,
      #e5e7eb 10px,
      #f3f4f6 10px,
      #f3f4f6 20px
    );
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-content {
  position: relative;
  text-align: center;
  color: white;
}

.logo {
  font-weight: 700;
  font-size: 1.2rem;
  letter-spacing: 2px;
  margin-bottom: 0.5rem;
}

.hero h1 {
  font-size: 3rem;
  margin: 0;
}

/* CONTENT */
.content {
  max-width: 1100px;
  margin: -80px auto 0;
  padding: 2rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

/* FORM */
.contact-form {
  background: white;
  padding: 2rem;
  border-radius: 14px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
}

.row {
  display: flex;
  gap: 1rem;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 1.2rem;
  flex: 1;
}

label {
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 0.4rem;
  color: #374151;
}

input,
textarea {
  padding: 0.7rem 0.8rem;
  border-radius: 8px;
  border: 1px solid #d1d5db;
  font-size: 0.9rem;
  transition: border 0.2s, box-shadow 0.2s;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
}

/* BUTTON */
.send-btn {
  margin-top: 0.5rem;
  width: 140px;
  padding: 0.75rem;
  border: none;
  border-radius: 999px;
  background: linear-gradient(135deg, #2563eb, #3b82f6);
  color: white;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: transform 0.15s, box-shadow 0.15s;
}

.send-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(37, 99, 235, 0.35);
}

/* MAP */
.map {
  background: white;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
}

.map iframe {
  width: 100%;
  height: 100%;
  min-height: 420px;
  border: none;
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .content {
    grid-template-columns: 1fr;
  }

  .row {
    flex-direction: column;
  }
}
</style>
