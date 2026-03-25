<template>
  <div class="page">
    <div class="form-card">
      <h2 class="title">How can our team help you?</h2>
      <p class="subtitle">
        Fill out the form below and our team will get in touch.
      </p>

      <form class="form-grid">
        <div class="row">
          <div class="field">
            <label>First name</label>
            <input type="text" />
          </div>
          <div class="field">
            <label>Last name</label>
            <input type="text" />
          </div>
        </div>

        <div class="row">
          <div class="field">
            <label>Work email</label>
            <input type="email" />
          </div>
          <div class="field">
            <label>Company</label>
            <input type="text" />
          </div>
        </div>

        <div class="field">
          <label>Do you already have a StreamYard subscription?</label>
          <select>
            <option selected disabled>Please select</option>
          </select>
        </div>

        <div class="row">
          <div class="field">
            <label>Company size</label>
            <select>
              <option selected disabled>Please select</option>
            </select>
          </div>
          <div class="field">
            <label>How many licenses do you need?</label>
            <select>
              <option selected disabled>Please select</option>
            </select>
          </div>
        </div>

        <div class="row">
          <div class="field">
            <label>Job title</label>
            <input type="text" />
          </div>
          <div class="field">
            <label>Your region</label>
            <select>
              <option selected disabled>Please select</option>
            </select>
          </div>
        </div>

        <div class="field">
          <label>
            Phone number
            <span class="optional">Optional</span>
          </label>
          <input type="tel" />
        </div>

        <div class="field">
          <label>
            How can we help?
            <span class="optional">Optional</span>
          </label>
          <textarea rows="4" placeholder="Tell us about your team and how you plan to use StreamYard."></textarea>
        </div>

        <div class="checkbox">
          <input type="checkbox" id="marketing" />
          <label for="marketing">
            I agree to receive product updates and marketing communications from StreamYard
          </label>
        </div>

        <p class="privacy">
          By continuing, you confirm that you have read and understood our
          <a href="#">Privacy Policy</a>.
        </p>

        <button type="button" class="submit-button">
          Submit
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const formData = ref({})
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #0b4dbb;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  padding: 40px;
  box-sizing: border-box;
}

.form-card {
  width: 420px;
  background: #ffffff;
  border-radius: 8px;
  padding: 24px;
  box-sizing: border-box;
}

.title {
  margin: 0 0 8px;
  font-size: 20px;
  font-weight: 600;
}

.subtitle {
  margin: 0 0 20px;
  font-size: 14px;
  color: #5f6368;
}

.form-grid {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.row {
  display: flex;
  gap: 12px;
}

.field {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

label {
  font-size: 13px;
  font-weight: 500;
  color: #202124;
}

.optional {
  font-size: 12px;
  font-weight: 400;
  color: #80868b;
  margin-left: 4px;
}

input,
select,
textarea {
  width: 100%;
  padding: 8px 10px;
  font-size: 14px;
  border: 1px solid #dadce0;
  border-radius: 4px;
  box-sizing: border-box;
}

textarea {
  resize: none;
}

.checkbox {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  font-size: 13px;
  color: #202124;
}

.checkbox input {
  margin-top: 3px;
}

.privacy {
  font-size: 12px;
  color: #5f6368;
  line-height: 1.4;
}

.privacy a {
  color: #1a73e8;
  text-decoration: none;
}

.submit-button {
  margin-top: 8px;
  width: 100%;
  padding: 10px 0;
  background: #1a73e8;
  color: #ffffff;
  font-size: 14px;
  font-weight: 600;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>
