<template>
  <div class="contact-page">
    <!-- Header -->
    <header class="header">
      <div class="overlay"></div>

      <div class="header-content">
        <img
          class="logo"
          src="https://upload.wikimedia.org/wikipedia/commons/3/32/OpenCV_Logo_with_text_svg_version.svg"
          alt="OpenCV Logo"
        />
        <h1>Contact Us</h1>
      </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <section class="container">
        <!-- Left Column: Form -->
        <article class="form-column">
          <form @submit.prevent="handleSubmit">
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
                  placeholder="Write your message"
                ></textarea>
              </div>
            </div>

            <div class="form-footer">
              <button type="submit">SEND</button>
            </div>
          </form>
        </article>

        <!-- Right Column: Map -->
        <aside class="map-column">
          <iframe
            title="OpenCV Location"
            src="https://maps.google.com/maps?q=445%20Sherman%20Ave,%20Palo%20Alto,%20CA%2094306,%20USA&t=&z=15&ie=UTF8&iwloc=&output=embed"
            frameborder="0"
            loading="lazy"
          ></iframe>
        </aside>
      </section>
    </main>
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
    handleSubmit() {
      // Placeholder submit logic
      console.log("Form submitted:", this.form);
      alert("Message sent!");
      this.form = {
        name: "",
        subject: "",
        email: "",
        message: ""
      };
    }
  }
};
</script>

<style scoped>
/* General Layout */
.contact-page {
  font-family: Arial, Helvetica, sans-serif;
  color: #333;
}

/* Header */
.header {
  position: relative;
  height: 280px;
  background-image: url("https://images.unsplash.com/photo-1521737604893-d14cc237f11d");
  background-size: cover;
  background-position: center;
}

.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to right,
    rgba(128, 0, 128, 0.7),
    rgba(0, 180, 255, 0.7),
    rgba(0, 200, 170, 0.7)
  );
}

.header-content {
  position: relative;
  z-index: 1;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.logo {
  position: absolute;
  top: 20px;
  left: 20px;
  width: 120px;
}

.header h1 {
  color: #fff;
  font-size: 42px;
  margin: 0;
}

/* Main Content */
.main-content {
  background-color: #fff;
  padding: 50px 20px;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  gap: 40px;
}

/* Form Column */
.form-column {
  flex: 1;
}

form {
  width: 100%;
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
  font-weight: bold;
}

.field input,
.field textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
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
  margin-top: 10px;
}

.form-footer button {
  background-color: #007bff;
  color: #fff;
  border: none;
  padding: 12px 30px;
  font-size: 14px;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
}

.form-footer button:hover {
  background-color: #0056b3;
}

/* Map Column */
.map-column {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.map-column iframe {
  width: 100%;
  height: 350px;
  border-radius: 6px;
  border: 1px solid #ddd;
}

/* Responsive */
@media (max-width: 768px) {
  .container {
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
