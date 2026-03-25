<template>
  <div class="page">
    <form class="form-card">
      <h2 class="form-title">How can our team help you?</h2>
      <p class="form-subtitle">
        Fill out the form below and our team will contact you.
      </p>

      <div class="form-grid">
        <div class="field">
          <label for="firstName">First name</label>
          <input id="firstName" type="text" />
        </div>

        <div class="field">
          <label for="lastName">Last name</label>
          <input id="lastName" type="text" />
        </div>

        <div class="field">
          <label for="email">Work email address</label>
          <input id="email" type="email" />
        </div>

        <div class="field">
          <label for="company">Company</label>
          <input id="company" type="text" />
        </div>

        <div class="field full">
          <label for="existingCustomer">
            Do you already have a StreamYard subscription?
          </label>
          <select id="existingCustomer">
            <option value="" disabled selected>Please select</option>
            <option>Yes</option>
            <option>No</option>
          </select>
        </div>

        <div class="field">
          <label for="companySize">Company size</label>
          <select id="companySize">
            <option value="" disabled selected>Please select</option>
            <option>1–10</option>
            <option>11–50</option>
            <option>51–200</option>
            <option>200+</option>
          </select>
        </div>

        <div class="field">
          <label for="licenses">How many licenses do you need?</label>
          <select id="licenses">
            <option value="" disabled selected>Please select</option>
            <option>1–5</option>
            <option>6–10</option>
            <option>10+</option>
          </select>
        </div>

        <div class="field">
          <label for="jobTitle">Job title</label>
          <input id="jobTitle" type="text" />
        </div>

        <div class="field">
          <label for="region">Your region</label>
          <select id="region">
            <option value="" disabled selected>Please select</option>
            <option>Europe</option>
            <option>North America</option>
            <option>South America</option>
            <option>Asia</option>
            <option>Other</option>
          </select>
        </div>

        <div class="field full">
          <label for="phone">
            Phone number <span class="optional">Optional</span>
          </label>
          <input id="phone" type="tel" />
        </div>

        <div class="field full">
          <label for="message">
            How can we help? <span class="optional">Optional</span>
          </label>
          <textarea
            id="message"
            rows="4"
            placeholder="Tell us about your team and how you plan to use StreamYard."
          />
        </div>

        <div class="field full checkbox-field">
          <label>
            <input type="checkbox" />
            I agree to receive product updates and marketing communications
            from StreamYard
          </label>
        </div>

        <p class="privacy-text">
          By continuing, you confirm that you have read and agree to our
          <a href="#">Privacy Policy</a>.
        </p>

        <div class="field full">
          <button type="button" class="submit-button">Submit</button>
        </div>
      </div>
    </form>
  </div>
</template>

<script setup>
</script>

<style>
.page {
  min-height: 100vh;
  padding: 16px;
  background: #f5f7fb;
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

.form-card {
  width: 100%;
  max-width: 520px;
  background: #ffffff;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
}

.form-title {
  font-size: 20px;
  margin-bottom: 8px;
}

.form-subtitle {
  font-size: 14px;
  color: #555;
  margin-bottom: 24px;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

.field {
  display: flex;
  flex-direction: column;
}

.field.full {
  grid-column: 1 / -1;
}

label {
  font-size: 13px;
  margin-bottom: 6px;
  color: #222;
}

.optional {
  font-size: 12px;
  color: #888;
}

input,
select,
textarea {
  padding: 10px 12px;
  font-size: 14px;
  border-radius: 4px;
  border: 1px solid #ccc;
}

textarea {
  resize: vertical;
}

.checkbox-field label {
  font-size: 13px;
  display: flex;
  gap: 8px;
  align-items: flex-start;
}

.privacy-text {
  font-size: 12px;
  color: #666;
}

.privacy-text a {
  color: #2563eb;
  text-decoration: none;
}

.submit-button {
  width: 100%;
  padding: 12px;
  background: #2563eb;
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

@media (min-width: 768px) {
  .form-grid {
    grid-template-columns: 1fr 1fr;
  }
}
</style>

