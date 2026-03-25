<template>
  <div class="page">
    <!-- HEADER -->
    <header class="hero">
      <div class="overlay"></div>
      <div class="hero-content">
        <img
          class="logo"
          src="https://upload.wikimedia.org/wikipedia/commons/3/32/OpenCV_Logo_with_text_svg_version.svg"
          alt="OpenCV Logo"
        />
        <h1>Contact Us</h1>
      </div>
    </header>

    <!-- CONTENT -->
    <main class="content">
      <!-- FORM -->
      <section class="form-section">
        <form @submit.prevent>
          <div class="row">
            <div class="field">
              <label for="name">Name</label>
              <input id="name" type="text" />
            </div>
            <div class="field">
              <label for="subject">Subject</label>
              <input id="subject" type="text" />
            </div>
          </div>

          <div class="field">
            <label for="email">Email</label>
            <input id="email" type="email" />
          </div>

          <div class="field">
            <label for="message">Message</label>
            <textarea id="message"></textarea>
          </div>

          <button type="submit">SEND</button>
        </form>
      </section>

      <!-- MAP -->
      <section class="map-section">
        <iframe
          title="Map"
          src="https://www.google.com/maps?q=445%20Sherman%20Ave%2C%20Palo%20Alto%2C%20CA&output=embed"
          loading="lazy"
        ></iframe>
      </section>
    </main>
  </div>
</template>

<script setup>
// Nessuna logica richiesta, SPA statica come da istruzioni
</script>

<style scoped>
/* RESET BASE */
* {
  box-sizing: border-box;
}

.page {
  font-family: Arial, Helvetica, sans-serif;
  color: #222;
}

/* HEADER */
.hero {
  position: relative;
  height: 300px;
  background-image: url("https://images.unsplash.com/photo-1521737604893-d14cc237f11d");
  background-size: cover;
  background-position: center;
}

.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    135deg,
    rgba(98, 0, 234, 0.8),
    rgba(0, 176, 255, 0.8),
    rgba(0, 191, 165, 0.8)
  );
}

.hero-content {
  position: relative;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo {
  position: absolute;
  top: 20px;
  left: 30px;
  height: 40px;
  background: white;
  padding: 6px 10px;
  border-radius: 4px;
}

.hero h1 {
  color: white;
  font-size: 48px;
  margin: 0;
}

/* CONTENT */
.content {
  display: flex;
  gap: 40px;
  padding: 60px;
  background: #fff;
}

/* FORM */
.form-section {
  flex: 1;
}

form {
  width: 100%;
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
  margin-bottom: 6px;
  font-size: 14px;
}

input,
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  font-size: 14px;
}

textarea {
  min-height: 160px;
  resize: vertical;
}

button {
  background: #1976d2;
  color: white;
  border: none;
  padding: 12px 30px;
  font-size: 14px;
  cursor: pointer;
}

button:hover {
  background: #155fa0;
}

/* MAP */
.map-section {
  flex: 1;
  display: flex;
  align-items: center;
}

.map-section iframe {
  width: 100%;
  height: 350px;
  border: none;
}
</style>
