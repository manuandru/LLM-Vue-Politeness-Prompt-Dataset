<template>
  <div class="new-supporter-card">
    <!-- Header -->
    <div class="page-header">
      <h1 class="page-title">New Supporter Card</h1>
      <p class="page-subtitle">Owner</p>
    </div>

    <!-- Photo Section -->
    <section class="form-section">
      <div class="section-header">
        <h2 class="section-title">Photo</h2>
      </div>
      <div class="photo-container">
        <div class="card-preview">
          <div class="card-barcode"></div>
          <div class="card-photo-wrapper">
            <div class="card-photo">
              <span class="photo-placeholder-text">personal<br>photo</span>
            </div>
          </div>
          <p class="card-instructions">
            Please turn on and unfold confidentialized devices. Shows agent last barode. Must importante stay<br>
            cut an ID; Wait, if you notice new barcode invalid, select deseret style, comunidad<br>
            recomended: the photo must be recent and represent the card holder in an easily identifiable way<br>
            in legible barcode preset on all led.
          </p>
        </div>
        <button class="choose-image-btn">Choose Image</button>
        <div class="photo-info">
          <span class="info-icon">ⓘ</span>
          <a href="#" class="photo-link">HOW SHOULD MY PHOTO LOOK LIKE?</a>
        </div>
      </div>
    </section>

    <!-- Anagraphic Data Section -->
    <section class="form-section">
      <div class="section-header">
        <h2 class="section-title">Anagraphic data</h2>
      </div>
      <div class="warning-box">
        <span class="warning-icon">⚠</span>
        <span class="warning-text">please make sure your personal data is accurate: no changes can be made once the purchase has been completed.</span>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">
            Gender<span class="required">*</span>
          </label>
          <select v-model="formData.gender" class="form-select">
            <option value="M">M</option>
            <option value="F">F</option>
          </select>
        </div>
        <div class="form-group flex-2">
          <label class="form-label">
            First name<span class="required">*</span>
          </label>
          <input v-model="formData.firstName" type="text" class="form-input" />
        </div>
        <div class="form-group flex-2">
          <label class="form-label">
            Last name<span class="required">*</span>
          </label>
          <input v-model="formData.lastName" type="text" class="form-input" />
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">
            Birth date<span class="required">*</span>
          </label>
          <input v-model="formData.birthDate" type="text" class="form-input date-input" placeholder="" />
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section class="form-section">
      <div class="section-header">
        <h2 class="section-title">Contact</h2>
      </div>
      <div class="form-row">
        <div class="form-group flex-1">
          <label class="form-label">
            Email<span class="required">*</span>
          </label>
          <input v-model="formData.email" type="email" class="form-input" />
          <p class="field-hint">*all information regarding the purchase of the CRN card will be sent here</p>
        </div>
        <div class="form-group flex-1">
          <label class="form-label">
            Phone (mobile)<span class="required">*</span>
          </label>
          <input v-model="formData.phone" type="tel" class="form-input" />
          <p class="field-hint">*this number will be signaled to the courier for delivery</p>
        </div>
      </div>
    </section>

    <!-- Personal ID Data Section -->
    <section class="form-section">
      <div class="section-header">
        <h2 class="section-title">Personal ID Data</h2>
      </div>
      <div class="info-box">
        <span class="info-icon">ⓘ</span>
        <span class="info-text">please provide a copy of the id matching the information you are going to upload on the following page</span>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">
            Document Type<span class="required">*</span>
          </label>
          <select v-model="formData.documentType" class="form-select">
            <option value="">Choose an item</option>
            <option value="id">ID Card</option>
            <option value="passport">Passport</option>
            <option value="driver">Driver License</option>
          </select>
        </div>
        <div class="form-group">
          <label class="form-label">
            Document Number<span class="required">*</span>
          </label>
          <input v-model="formData.documentNumber" type="text" class="form-input" />
        </div>
        <div class="form-group">
          <label class="form-label">
            Document date emitted<span class="required">*</span>
          </label>
          <input v-model="formData.documentDateEmitted" type="text" class="form-input date-input" />
        </div>
        <div class="form-group">
          <label class="form-label">
            Document date expire<span class="required">*</span>
          </label>
          <input v-model="formData.documentDateExpire" type="text" class="form-input date-input" />
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">
            Authority<span class="required">*</span>
          </label>
          <select v-model="formData.authority" class="form-select">
            <option value="">Choose an item</option>
            <option value="comune">Comune</option>
            <option value="questura">Questura</option>
            <option value="prefecture">Prefecture</option>
          </select>
        </div>
      </div>
    </section>

    <!-- Residence Address Section -->
    <section class="form-section">
      <div class="section-header">
        <h2 class="section-title">Residence address</h2>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">
            Country<span class="required">*</span>
          </label>
          <input v-model="formData.country" type="text" class="form-input" />
        </div>
      </div>
      <div class="form-row">
        <div class="form-group flex-3">
          <label class="form-label">
            Address<span class="required">*</span>
          </label>
          <input v-model="formData.address" type="text" class="form-input gray-bg" />
        </div>
        <div class="form-group flex-1">
          <label class="form-label">
            Street Number<span class="required">*</span>
          </label>
          <input v-model="formData.streetNumber" type="text" class="form-input gray-bg" />
        </div>
        <div class="form-group flex-1">
          <label class="form-label">
            Zip Code<span class="required">*</span>
          </label>
          <input v-model="formData.zipCode" type="text" class="form-input gray-bg" />
        </div>
      </div>
      <div class="checkbox-group">
        <label class="checkbox-label">
          <input v-model="formData.homeAddressSame" type="checkbox" class="form-checkbox" />
          <span class="checkbox-text">Home address is the same as the residence address</span>
        </label>
      </div>
      <div class="checkbox-group">
        <label class="checkbox-label">
          <input v-model="formData.shippingAddressSame" type="checkbox" class="form-checkbox" />
          <span class="checkbox-text">Shipping address is the same as the residence address</span>
        </label>
      </div>
    </section>

    <!-- CRN Card Contract Section -->
    <section class="form-section">
      <div class="section-header">
        <h2 class="section-title">CRN Card contract</h2>
      </div>
      <div class="contract-group">
        <label class="checkbox-label">
          <input v-model="formData.contractAccepted" type="checkbox" class="form-checkbox" />
          <span class="checkbox-text">
            I confirm that I have read the <a href="#" class="contract-link">"CRN CARD" contract</a>.
          </span>
        </label>
        <p class="contract-description">
          This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.
        </p>
      </div>
      <div class="button-container">
        <button class="next-btn">NEXT</button>
      </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-content">
        <div class="footer-left">
          <div class="footer-logo">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 80" width="150" height="60">
              <text x="10" y="45" font-family="Arial, sans-serif" font-size="36" font-weight="bold" fill="white">AC MILAN</text>
            </svg>
          </div>
          <div class="footer-info">
            <p>Copyright © 2016 ACMilan.com</p>
            <p>All rights reserved. Do not duplicate or redistribute in any form.</p>
            <p>VAT number 01073900164</p>
            <p>Licenza SIAE 5330/I/6051</p>
          </div>
        </div>
        <div class="footer-center">
          <div class="footer-links">
            <h3 class="footer-heading">PARTNERS</h3>
            <a href="#" class="footer-link">CONTACT</a>
            <a href="#" class="footer-link">PRIVACY</a>
            <a href="#" class="footer-link">COOKIE POLICY</a>
          </div>
          <div class="footer-social">
            <h3 class="footer-heading">Follow AC Milan!</h3>
            <div class="social-icons">
              <a href="#" class="social-icon facebook">f</a>
              <a href="#" class="social-icon twitter">t</a>
              <a href="#" class="social-icon instagram">📷</a>
              <a href="#" class="social-icon youtube">▶</a>
              <a href="#" class="social-icon google">G+</a>
              <a href="#" class="social-icon linkedin">in</a>
              <a href="#" class="social-icon weibo">W</a>
            </div>
          </div>
        </div>
        <div class="footer-right">
          <div class="footer-links">
            <h3 class="footer-heading">LEGAL NOTICES</h3>
            <a href="#" class="footer-link">TERM ON USE</a>
            <a href="#" class="footer-link">BRAND PROTECTION</a>
            <a href="#" class="footer-link">TRANSFER WINDOW</a>
          </div>
          <div class="newsletter">
            <h3 class="footer-heading">Newsletter AC Milan</h3>
            <button class="register-btn">REGISTER</button>
          </div>
        </div>
      </div>
      <div class="footer-powered">
        <span>powered by VIVATICKET</span>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'NewSupporterCard',
  data() {
    return {
      formData: {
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
      }
    }
  },
  methods: {
    handleSubmit() {
      console.log('Form submitted:', this.formData)
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.new-supporter-card {
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  color: #333;
  background-color: #fff;
  min-height: 100vh;
}

/* Header */
.page-header {
  text-align: center;
  padding: 40px 20px 20px;
  border-bottom: 1px solid #e5e5e5;
}

.page-title {
  font-size: 32px;
  font-weight: 300;
  margin-bottom: 10px;
  color: #000;
}

.page-subtitle {
  font-size: 18px;
  font-weight: 400;
  color: #666;
}

/* Sections */
.form-section {
  max-width: 900px;
  margin: 0 auto;
  padding: 30px 20px;
  border-bottom: 1px solid #e5e5e5;
}

.section-header {
  background-color: #f5f5f5;
  padding: 15px 20px;
  margin: 0 -20px 20px;
}

.section-title {
  font-size: 20px;
  font-weight: 400;
  text-align: center;
  color: #333;
}

/* Warning & Info Boxes */
.warning-box {
  background-color: #fcf8e3;
  border: 1px solid #faebcc;
  padding: 12px 15px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.warning-icon {
  color: #8a6d3b;
  font-size: 18px;
}

.warning-text {
  color: #8a6d3b;
  font-size: 14px;
}

.info-box {
  background-color: #fff3cd;
  border: 1px solid #ffeaa7;
  padding: 12px 15px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.info-icon {
  color: #856404;
  font-size: 18px;
  font-weight: bold;
}

.info-text {
  color: #856404;
  font-size: 14px;
}

/* Photo Section */
.photo-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 0;
}

.card-preview {
  background: linear-gradient(135deg, #e8e8e8 0%, #f5f5f5 100%);
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 20px;
  position: relative;
  max-width: 600px;
}

.card-barcode {
  width: 60px;
  height: 180px;
  background: repeating-linear-gradient(
    to bottom,
    #000 0px,
    #000 2px,
    #fff 2px,
    #fff 4px
  );
  border: 1px solid #000;
}

.card-photo-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.card-photo {
  width: 120px;
  height: 140px;
  border: 3px solid #d32f2f;
  background-color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.card-photo::before {
  content: '';
  position: absolute;
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #e0e0e0 0%, #bdbdbd 100%);
  border-radius: 50%;
  top: 30px;
}

.photo-placeholder-text {
  position: absolute;
  font-size: 10px;
  text-align: center;
  color: #666;
  z-index: 1;
}

.card-instructions {
  flex: 1;
  font-size: 8px;
  line-height: 1.4;
  color: #333;
  text-align: left;
}

.choose-image-btn {
  background-color: #fff;
  border: 1px solid #ccc;
  padding: 10px 30px;
  font-size: 14px;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s;
}

.choose-image-btn:hover {
  background-color: #f5f5f5;
  border-color: #999;
}

.photo-info {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-top: 15px;
}

.photo-link {
  color: #337ab7;
  text-decoration: none;
  font-size: 13px;
}

.photo-link:hover {
  text-decoration: underline;
}

/* Form Elements */
.form-row {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.form-group.flex-1 {
  flex: 1;
}

.form-group.flex-2 {
  flex: 2;
}

.form-group.flex-3 {
  flex: 3;
}

.form-label {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 5px;
  color: #333;
}

.required {
  color: #d32f2f;
  margin-left: 2px;
}

.form-input,
.form-select {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  transition: border-color 0.3s;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: #66afe9;
  box-shadow: 0 0 0 3px rgba(102, 175, 233, 0.1);
}

.form-input.gray-bg {
  background-color: #f5f5f5;
}

.form-select {
  background-color: #fff;
  cursor: pointer;
}

.date-input {
  position: relative;
}

.field-hint {
  font-size: 12px;
  color: #666;
  margin-top: 5px;
  font-style: italic;
}

/* Checkboxes */
.checkbox-group {
  margin-bottom: 15px;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  cursor: pointer;
  font-size: 14px;
}

.form-checkbox {
  margin-top: 2px;
  width: 16px;
  height: 16px;
  cursor: pointer;
}

.checkbox-text {
  color: #333;
}

/* Contract Section */
.contract-group {
  margin-bottom: 30px;
}

.contract-link {
  color: #337ab7;
  text-decoration: none;
}

.contract-link:hover {
  text-decoration: underline;
}

.contract-description {
  font-size: 13px;
  color: #666;
  margin-left: 26px;
  margin-top: 5px;
  line-height: 1.5;
}

/* Buttons */
.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

.next-btn {
  background-color: #d32f2f;
  color: #fff;
  border: none;
  padding: 12px 40px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  border-radius: 4px;
  transition: background-color 0.3s;
  letter-spacing: 0.5px;
}

.next-btn:hover {
  background-color: #b71c1c;
}

/* Footer */
.footer {
  background-color: #000;
  color: #fff;
  padding: 40px 20px 20px;
  margin-top: 0;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  gap: 40px;
  margin-bottom: 30px;
}

.footer-left,
.footer-center,
.footer-right {
  flex: 1;
}

.footer-logo {
  margin-bottom: 20px;
}

.footer-logo svg {
  display: block;
}

.footer-info {
  font-size: 12px;
  line-height: 1.6;
  color: #999;
}

.footer-info p {
  margin-bottom: 5px;
}

.footer-heading {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 15px;
  color: #fff;
}

.footer-links {
  margin-bottom: 25px;
}

.footer-link {
  display: block;
  color: #999;
  text-decoration: none;
  font-size: 12px;
  margin-bottom: 8px;
  transition: color 0.3s;
}

.footer-link:hover {
  color: #fff;
}

.footer-social {
  margin-top: 25px;
}

.social-icons {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.social-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  background-color: #d32f2f;
  color: #fff;
  text-decoration: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: bold;
  transition: background-color 0.3s;
}

.social-icon:hover {
  background-color: #b71c1c;
}

.newsletter {
  margin-top: 25px;
}

.register-btn {
  background-color: #d32f2f;
  color: #fff;
  border: none;
  padding: 10px 30px;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  border-radius: 4px;
  transition: background-color 0.3s;
  letter-spacing: 0.5px;
}

.register-btn:hover {
  background-color: #b71c1c;
}

.footer-powered {
  text-align: right;
  font-size: 11px;
  color: #666;
  padding-top: 20px;
  border-top: 1px solid #333;
  max-width: 1200px;
  margin: 0 auto;
}

/* Responsive */
@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
  }

  .footer-content {
    flex-direction: column;
  }

  .card-preview {
    flex-direction: column;
    padding: 20px;
  }

  .card-barcode {
    width: 180px;
    height: 40px;
    background: repeating-linear-gradient(
      to right,
      #000 0px,
      #000 2px,
      #fff 2px,
      #fff 4px
    );
  }

  .page-title {
    font-size: 24px;
  }
}
</style>
