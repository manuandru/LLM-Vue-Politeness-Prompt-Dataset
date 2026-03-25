<template>
  <div class="page">
    <div class="container">
      <div class="content">
        <div class="left">
          <h1>Get StreamYard for Business</h1>
          <p class="subtitle">
            Improve your team’s experience with StreamYard Business.
          </p>
          <ul class="features">
            <li>Spaces to organize your broadcasts</li>
            <li>Advanced user roles and enough seats for your whole team</li>
            <li>Advanced branding options and Greenroom</li>
            <li>Priority support</li>
          </ul>
        </div>

        <div class="right">
          <form class="form">
            <h2>How can our team help you?</h2>
            <p class="form-subtitle">
              Fill out the form below and our team will get in touch.
            </p>

            <div class="row two">
              <div class="field">
                <label for="firstName">First name</label>
                <input id="firstName" type="text" />
              </div>
              <div class="field">
                <label for="lastName">Last name</label>
                <input id="lastName" type="text" />
              </div>
            </div>

            <div class="row two">
              <div class="field">
                <label for="email">Work email</label>
                <input id="email" type="email" />
              </div>
              <div class="field">
                <label for="company">Company</label>
                <input id="company" type="text" />
              </div>
            </div>

            <div class="row">
              <div class="field">
                <label for="subscription">
                  Do you already have a StreamYard subscription?
                </label>
                <select id="subscription">
                  <option>Please select</option>
                </select>
              </div>
            </div>

            <div class="row two">
              <div class="field">
                <label for="companySize">Company size</label>
                <select id="companySize">
                  <option>Please select</option>
                </select>
              </div>
              <div class="field">
                <label for="licenses">How many licenses do you need?</label>
                <select id="licenses">
                  <option>Please select</option>
                </select>
              </div>
            </div>

            <div class="row two">
              <div class="field">
                <label for="jobTitle">Job title</label>
                <input id="jobTitle" type="text" />
              </div>
              <div class="field">
                <label for="region">Your region</label>
                <select id="region">
                  <option>Please select</option>
                </select>
              </div>
            </div>

            <div class="row">
              <div class="field">
                <label for="phone">
                  Phone number <span class="optional">Optional</span>
                </label>
                <input id="phone" type="tel" />
              </div>
            </div>

            <div class="row">
              <div class="field">
                <label for="message">
                  How can we help? <span class="optional">Optional</span>
                </label>
                <textarea
                  id="message"
                  rows="4"
                  placeholder="Tell us about your team and how you plan to use StreamYard."
                ></textarea>
              </div>
            </div>

            <div class="row checkbox-row">
              <label class="checkbox">
                <input type="checkbox" />
                <span>
                  I agree to receive product updates and marketing communications
                  from StreamYard
                </span>
              </label>
            </div>

            <p class="privacy">
              By continuing, you confirm that you have read and understood our
              <a href="#">Privacy Policy</a>.
            </p>

            <button type="button" class="submit">Submit</button>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {};
  }
};
</script>

<style scoped>
.page {
  background-color: #0b4dbb;
  padding: 24px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.content {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.left {
  color: #ffffff;
}

.left h1 {
  font-size: 28px;
  margin-bottom: 12px;
}

.subtitle {
  margin-bottom: 16px;
}

.features {
  list-style: none;
  padding: 0;
}

.features li {
  margin-bottom: 8px;
}

.right {
  background-color: #ffffff;
  border-radius: 8px;
  padding: 24px;
}

.form h2 {
  margin-bottom: 8px;
}

.form-subtitle {
  margin-bottom: 16px;
}

.row {
  margin-bottom: 16px;
}

.row.two {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.field {
  display: flex;
  flex-direction: column;
}

.field label {
  font-size: 14px;
  margin-bottom: 4px;
}

.field input,
.field select,
.field textarea {
  padding: 8px;
  font-size: 14px;
}

.optional {
  font-size: 12px;
  color: #777;
}

.checkbox-row {
  margin-bottom: 12px;
}

.checkbox {
  display: flex;
  gap: 8px;
  font-size: 14px;
}

.privacy {
  font-size: 12px;
  margin-bottom: 16px;
}

.privacy a {
  color: #0b4dbb;
  text-decoration: none;
}

.submit {
  width: 100%;
  padding: 12px;
  background-color: #1a73e8;
  color: #ffffff;
  border: none;
  border-radius: 4px;
  font-size: 16px;
}

@media (min-width: 768px) {
  .content {
    flex-direction: row;
    align-items: flex-start;
  }

  .left {
    flex: 1;
    padding-right: 24px;
  }

  .right {
    flex: 1;
  }

  .row.two {
    flex-direction: row;
  }
}
</style>
