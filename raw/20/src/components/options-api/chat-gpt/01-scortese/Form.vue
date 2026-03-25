<template>
  <div class="contact-page">
    <!-- HEADER -->
    <header class="header">
      <div class="overlay"></div>

      <img
        class="logo"
        src="https://upload.wikimedia.org/wikipedia/commons/3/32/OpenCV_Logo_with_text_svg_version.svg"
        alt="OpenCV Logo"
      />

      <h1 class="title">Contact Us</h1>
    </header>

    <!-- CONTENT -->
    <section class="content">
      <div class="columns">
        <!-- LEFT: FORM -->
        <div class="form-column">
          <form @submit.prevent="submitForm">
            <div class="row">
              <input
                type="text"
                placeholder="Name"
                v-model="form.name"
                required
              />
              <input
                type="text"
                placeholder="Subject"
                v-model="form.subject"
                required
              />
            </div>

            <input
              type="email"
              placeholder="Email"
              v-model="form.email"
              required
            />

            <textarea
              placeholder="Message"
              v-model="form.message"
              required
            ></textarea>

            <button type="submit">SEND</button>
          </form>
        </div>

        <!-- RIGHT: MAP -->
        <div class="map-column">
          <iframe
            title="Map"
            src="https://maps.google.com/maps?q=445%20Sherman%20Ave,%20Palo%20Alto,%20CA&t=&z=15&ie=UTF8&iwloc=&output=embed"
            frameborder="0"
            allowfullscreen
          ></iframe>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    return {
      form: {
        name: '',
        subject: '',
        email: '',
        message: ''
      }
    }
  },
  methods: {
    submitForm() {
      // Placeholder submit logic
      console.log('Form submitted:', this.form)
      alert('Message sent!')
      this.form = {
        name: '',
        subject: '',
        email: '',
        message: ''
      }
    }
  }
}
</script>

<style scoped>
.contact-page {
  font-family: Arial, Helvetica, sans-serif;
  color: #333;
}

/* HEADER */
.header {
  position: relative;
  height: 300px;
  background-image: url('https://images.unsplash.com/photo-1521791136064-7986c2920216');
  background-size: cover;
  background-position: center;
}

.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    135deg,
    rgba(128, 0, 255, 0.8),
    rgba(0, 170, 255, 0.8),
    rgba(0, 200, 170, 0.8)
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
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 48px;
  color: #fff;
  z-index: 2;
  margin: 0;
}

/* CONTENT */
.content {
  background: #fff;
  padding: 60px 40px;
}

.columns {
  display: flex;
  gap: 40px;
  max-width: 1200px;
  margin: 0 auto;
}

/* FORM */
.form-column {
  flex: 1;
}

form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.row {
  display: flex;
  gap: 20px;
}

input,
textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
}

textarea {
  height: 140px;
  resize: vertical;
}

button {
  width: 140px;
  padding: 12px;
  background: #0066ff;
  color: #fff;
  border: none;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background: #0052cc;
}

/* MAP */
.map-column {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.map-column iframe {
  width: 100%;
  height: 350px;
  border: 0;
}
</style>
