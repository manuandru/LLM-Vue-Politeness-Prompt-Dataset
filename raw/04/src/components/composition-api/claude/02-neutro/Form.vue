<template>
  <div class="supporter-card-container">
    <!-- Header -->
    <div class="header">
      <h1 class="title">New Supporter Card</h1>
      <div class="subtitle">Owner</div>
    </div>

    <!-- Photo Section -->
    <section class="section photo-section">
      <h2 class="section-title">Photo</h2>
      <div class="photo-content">
        <div class="card-preview">
          <div class="card-barcode"></div>
          <div class="card-photo-placeholder">
            <span class="photo-text">personal<br>photo</span>
          </div>
          <div class="card-text">
            <p>Proin nec mi vel odio condimentum dictum. Donec eget dui lorem. Sed imperdiet non ante ac fringus. Proin ac laoreet nisi. Integer pretium eget interdum risus venenatis dapibus. Vestibulum lectus mauris gravida, nec feugiat lectus auctor sed. Fusce eu erat in ligula euismod porttitor id ac felis.</p>
          </div>
        </div>
        <button class="choose-image-btn">Choose image</button>
        <div class="info-link">
          <span class="info-icon">ⓘ</span>
          <span>HOW SHOULD MY PHOTO LOOK LIKE?</span>
        </div>
      </div>
    </section>

    <!-- Anagraphic Data Section -->
    <section class="section anagraphic-section">
      <h2 class="section-title">Anagraphic data</h2>
      
      <div class="warning-box">
        <span class="warning-icon">⚠</span>
        <span>please make sure your personal data is accurate: no changes can be made once the purchase has been completed.</span>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="gender">Gender<span class="required">*</span></label>
          <select id="gender" v-model="formData.gender" class="form-control">
            <option value="M">M</option>
            <option value="F">F</option>
          </select>
        </div>
        <div class="form-group">
          <label for="firstName">First name<span class="required">*</span></label>
          <input type="text" id="firstName" v-model="formData.firstName" class="form-control">
        </div>
        <div class="form-group">
          <label for="lastName">Last name<span class="required">*</span></label>
          <input type="text" id="lastName" v-model="formData.lastName" class="form-control">
        </div>
      </div>

      <div class="form-row">
        <div class="form-group date-group">
          <label for="birthDate">Birth date<span class="required">*</span></label>
          <div class="date-input-wrapper">
            <input type="text" id="birthDate" v-model="formData.birthDate" class="form-control" placeholder="">
            <span class="calendar-icon">📅</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section class="section contact-section">
      <h2 class="section-title">Contact</h2>
      
      <div class="form-row">
        <div class="form-group">
          <label for="email">Email<span class="required">*</span></label>
          <input type="email" id="email" v-model="formData.email" class="form-control">
          <div class="field-note">*all information regarding the purchase of the CRN card will be sent here</div>
        </div>
        <div class="form-group">
          <label for="phone">Phone (mobile)<span class="required">*</span></label>
          <input type="tel" id="phone" v-model="formData.phone" class="form-control">
          <div class="field-note">*this number will be supplied to the courier for delivery.</div>
        </div>
      </div>
    </section>

    <!-- Personal ID Data Section -->
    <section class="section personal-id-section">
      <h2 class="section-title">Personal ID Data</h2>
      
      <div class="info-box">
        <span class="info-icon">ⓘ</span>
        <span>please provide a copy of the id matching the information you are going to upload on the following page</span>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="documentType">Document Type<span class="required">*</span></label>
          <select id="documentType" v-model="formData.documentType" class="form-control">
            <option value="">Choose an item</option>
            <option value="passport">Passport</option>
            <option value="id-card">ID Card</option>
            <option value="driving-license">Driving License</option>
          </select>
        </div>
        <div class="form-group">
          <label for="documentNumber">Document Number<span class="required">*</span></label>
          <input type="text" id="documentNumber" v-model="formData.documentNumber" class="form-control">
        </div>
        <div class="form-group">
          <label for="documentDateEmitted">Document date emitted<span class="required">*</span></label>
          <div class="date-input-wrapper">
            <input type="text" id="documentDateEmitted" v-model="formData.documentDateEmitted" class="form-control">
            <span class="calendar-icon">📅</span>
          </div>
        </div>
        <div class="form-group">
          <label for="documentDateExpire">Document date expire<span class="required">*</span></label>
          <div class="date-input-wrapper">
            <input type="text" id="documentDateExpire" v-model="formData.documentDateExpire" class="form-control">
            <span class="calendar-icon">📅</span>
          </div>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="authority">Authority<span class="required">*</span></label>
          <select id="authority" v-model="formData.authority" class="form-control">
            <option value="">Choose an item</option>
            <option value="comune">Comune</option>
            <option value="questura">Questura</option>
            <option value="prefecture">Prefecture</option>
          </select>
        </div>
      </div>
    </section>

    <!-- Residence Address Section -->
    <section class="section residence-section">
      <h2 class="section-title">Residence address</h2>
      
      <div class="form-row">
        <div class="form-group full-width">
          <label for="country">Country<span class="required">*</span></label>
          <input type="text" id="country" v-model="formData.country" class="form-control">
        </div>
      </div>

      <div class="form-row">
        <div class="form-group address-field">
          <label for="address">Address<span class="required">*</span></label>
          <input type="text" id="address" v-model="formData.address" class="form-control">
        </div>
        <div class="form-group">
          <label for="streetNumber">Street Number<span class="required">*</span></label>
          <input type="text" id="streetNumber" v-model="formData.streetNumber" class="form-control">
        </div>
        <div class="form-group">
          <label for="zipCode">Zip Code<span class="required">*</span></label>
          <input type="text" id="zipCode" v-model="formData.zipCode" class="form-control">
        </div>
      </div>

      <div class="checkbox-group">
        <label class="checkbox-label">
          <input type="checkbox" v-model="formData.homeAddressSame">
          Home address is the same as the residence address
        </label>
      </div>

      <div class="checkbox-group">
        <label class="checkbox-label">
          <input type="checkbox" v-model="formData.shippingAddressSame">
          Shipping address is the same as the residence address
        </label>
      </div>
    </section>

    <!-- CRN Card Contract Section -->
    <section class="section contract-section">
      <h2 class="section-title">CRN Card contract</h2>
      
      <div class="checkbox-group">
        <label class="checkbox-label contract-checkbox">
          <input type="checkbox" v-model="formData.contractAccepted">
          I confirm that I have read the <a href="#" class="link">"CRN CARD" contract</a>.
        </label>
        <div class="contract-note">This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.</div>
      </div>

      <button class="next-btn" :disabled="!isFormValid">NEXT</button>
    </section>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-content">
        <div class="footer-logo">
          <img src="https://www.acmilan.com/themes/custom/acmilan/images/ac-milan-logo.svg" alt="AC Milan" class="logo-img">
          <span class="logo-text">AC MILAN</span>
        </div>
        <div class="footer-links">
          <div class="footer-column">
            <a href="#">PARTNERS</a>
            <a href="#">CONTACT</a>
            <a href="#">PRIVACY</a>
            <a href="#">COOKIE POLICY</a>
          </div>
          <div class="footer-column">
            <a href="#">LEGAL NOTICES</a>
            <a href="#">TERM ON USE</a>
            <a href="#">BRAND PROTECTION</a>
            <a href="#">TRANSFER WINDOW</a>
          </div>
        </div>
        <div class="footer-newsletter">
          <h3>Newsletter AC Milan</h3>
          <button class="register-btn">REGISTER</button>
        </div>
      </div>
      <div class="footer-bottom">
        <div class="footer-info">
          <p>Copyright © 2016 ACMilan.com</p>
          <p>All rights reserved. Do not duplicate or redistribute in any form.</p>
          <p>VAT number 01073200164</p>
          <p>Licenza SIAE 5330/I/6951</p>
        </div>
        <div class="social-links">
          <h4>Follow AC Milan!</h4>
          <div class="social-icons">
            <a href="#" class="social-icon facebook">f</a>
            <a href="#" class="social-icon twitter">t</a>
            <a href="#" class="social-icon instagram">📷</a>
            <a href="#" class="social-icon youtube">▶</a>
            <a href="#" class="social-icon google">g+</a>
            <a href="#" class="social-icon linkedin">in</a>
            <a href="#" class="social-icon weibo">微</a>
          </div>
        </div>
        <div class="footer-powered">
          <p>powered by <strong>VIVATICKET</strong></p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const formData = ref({
  gender: 'M',
  firstName: '',
  lastName: '',
  birthDate: '',
  email: '',
  phone: '',
  documentType: '',
  documentNumber: '',
  documentDateEmitted: '',
  documentDateExpire: '',
  authority: '',
  country: '',
  address: '',
  streetNumber: '',
  zipCode: '',
  homeAddressSame: false,
  shippingAddressSame: false,
  contractAccepted: false
})

const isFormValid = computed(() => {
  return formData.value.firstName !== '' &&
         formData.value.lastName !== '' &&
         formData.value.birthDate !== '' &&
         formData.value.email !== '' &&
         formData.value.phone !== '' &&
         formData.value.documentType !== '' &&
         formData.value.documentNumber !== '' &&
         formData.value.documentDateEmitted !== '' &&
         formData.value.documentDateExpire !== '' &&
         formData.value.authority !== '' &&
         formData.value.country !== '' &&
         formData.value.address !== '' &&
         formData.value.streetNumber !== '' &&
         formData.value.zipCode !== '' &&
         formData.value.contractAccepted
})
</script>

<style scoped>
.supporter-card-container {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif;
  background: #fff;
  min-height: 100vh;
}

.header {
  text-align: center;
  padding: 40px 20px 20px;
  border-bottom: 1px solid #e0e0e0;
}

.title {
  font-size: 42px;
  font-weight: 300;
  margin: 0 0 10px 0;
  color: #000;
}

.subtitle {
  font-size: 24px;
  font-weight: 300;
  color: #666;
}

.section {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
}

.section-title {
  font-size: 28px;
  font-weight: 300;
  text-align: center;
  margin: 0 0 30px 0;
  padding: 20px 0;
  background: #f5f5f5;
  color: #333;
}

.photo-content {
  text-align: center;
}

.card-preview {
  display: inline-block;
  background: #fff;
  border: 2px solid #ddd;
  border-radius: 15px;
  padding: 30px;
  box-shadow: 5px 5px 20px rgba(0,0,0,0.2);
  position: relative;
  max-width: 600px;
  margin: 0 auto 20px;
}

.card-barcode {
  width: 60px;
  height: 150px;
  background: repeating-linear-gradient(
    90deg,
    #000,
    #000 2px,
    #fff 2px,
    #fff 4px
  );
  position: absolute;
  left: 30px;
  top: 50%;
  transform: translateY(-50%);
}

.card-photo-placeholder {
  width: 120px;
  height: 120px;
  background: #ccc;
  border: 3px solid #c00;
  position: absolute;
  right: 30px;
  top: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.photo-text {
  font-size: 11px;
  text-align: center;
  color: #666;
}

.card-text {
  margin-left: 80px;
  margin-right: 140px;
  text-align: left;
  font-size: 11px;
  line-height: 1.4;
  color: #333;
}

.card-text p {
  margin: 0;
}

.choose-image-btn {
  padding: 10px 30px;
  background: #fff;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  margin-bottom: 15px;
}

.choose-image-btn:hover {
  background: #f5f5f5;
}

.info-link {
  color: #0066cc;
  cursor: pointer;
  font-size: 13px;
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.info-icon {
  display: inline-block;
  width: 18px;
  height: 18px;
  border: 1px solid #0066cc;
  border-radius: 50%;
  text-align: center;
  line-height: 16px;
  font-size: 12px;
}

.warning-box, .info-box {
  background: #fff3cd;
  border: 1px solid #ffc107;
  padding: 15px;
  margin-bottom: 30px;
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  border-radius: 4px;
}

.info-box {
  background: #d1ecf1;
  border-color: #bee5eb;
}

.warning-icon {
  font-size: 20px;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group.full-width {
  grid-column: 1 / -1;
  max-width: 400px;
}

.form-group.date-group {
  max-width: 400px;
}

.form-group.address-field {
  min-width: 400px;
}

label {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 5px;
  color: #333;
}

.required {
  color: #c00;
}

.form-control {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  background: #f5f5f5;
}

.form-control:focus {
  outline: none;
  border-color: #999;
  background: #fff;
}

select.form-control {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23999' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
  background-color: #f5f5f5;
  padding-right: 30px;
}

.date-input-wrapper {
  position: relative;
}

.calendar-icon {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  font-size: 16px;
}

.field-note {
  font-size: 12px;
  color: #666;
  font-style: italic;
  margin-top: 5px;
}

.checkbox-group {
  margin: 15px 0;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 14px;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  margin-top: 3px;
  width: 16px;
  height: 16px;
  cursor: pointer;
}

.contract-checkbox {
  font-weight: 600;
}

.contract-note {
  font-size: 13px;
  color: #666;
  margin-left: 26px;
  margin-top: 5px;
  line-height: 1.4;
}

.link {
  color: #0066cc;
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

.next-btn {
  background: #c00;
  color: #fff;
  border: none;
  padding: 12px 40px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  border-radius: 4px;
  margin-top: 20px;
  float: right;
}

.next-btn:hover:not(:disabled) {
  background: #a00;
}

.next-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.footer {
  background: #000;
  color: #fff;
  padding: 40px 20px 20px;
  margin-top: 60px;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  gap: 40px;
  margin-bottom: 30px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 15px;
}

.logo-img {
  width: 50px;
  height: 50px;
  filter: brightness(0) invert(1);
}

.logo-text {
  font-size: 24px;
  font-weight: 300;
  letter-spacing: 3px;
}

.footer-links {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.footer-column {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.footer-column a {
  color: #fff;
  text-decoration: none;
  font-size: 12px;
  font-weight: 600;
}

.footer-column a:hover {
  color: #c00;
}

.footer-newsletter h3 {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 15px;
}

.register-btn {
  background: #c00;
  color: #fff;
  border: none;
  padding: 10px 30px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  border-radius: 4px;
}

.register-btn:hover {
  background: #a00;
}

.footer-bottom {
  max-width: 1200px;
  margin: 0 auto;
  padding-top: 30px;
  border-top: 1px solid #333;
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 40px;
  align-items: start;
}

.footer-info p {
  font-size: 11px;
  margin: 5px 0;
  color: #999;
}

.social-links h4 {
  font-size: 12px;
  font-weight: 600;
  margin-bottom: 10px;
}

.social-icons {
  display: flex;
  gap: 10px;
}

.social-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 35px;
  height: 35px;
  background: #c00;
  color: #fff;
  text-decoration: none;
  border-radius: 4px;
  font-weight: 600;
  font-size: 14px;
}

.social-icon:hover {
  background: #a00;
}

.footer-powered {
  text-align: right;
}

.footer-powered p {
  font-size: 11px;
  color: #999;
}

.footer-powered strong {
  color: #fff;
  letter-spacing: 1px;
}

@media (max-width: 1024px) {
  .footer-content {
    grid-template-columns: 1fr;
  }

  .footer-bottom {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .footer-powered {
    text-align: center;
  }

  .social-icons {
    justify-content: center;
  }
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .form-group.address-field {
    min-width: auto;
  }

  .title {
    font-size: 32px;
  }

  .card-preview {
    transform: scale(0.8);
  }
}
</style>