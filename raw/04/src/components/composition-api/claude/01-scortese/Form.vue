<template>
  <div class="new-supporter-card">
    <!-- Header Section -->
    <div class="page-header">
      <h1 class="page-title">New Supporter Card</h1>
      <p class="page-subtitle">Owner</p>
    </div>

    <!-- Photo Section -->
    <section class="form-section photo-section">
      <h2 class="section-title">Photo</h2>
      <div class="card-preview">
        <div class="barcode"></div>
        <div class="card-content">
          <p class="card-text">
            Proin nec mi vel odio condimentum dictum. Donec eget dui lorem. Sed imperdiet non
            dapibus. Vestibulum lacinia mauris gravida, nec feugiat lacus auctor sed. Fusce eu erat
            in ligula viverra porttitor ut felis.
          </p>
        </div>
        <div class="photo-placeholder">
          <span class="photo-label">personal<br>photo</span>
          <div class="placeholder-icon"></div>
        </div>
      </div>
      <button class="btn-choose-image" @click="triggerFileInput">Choose image</button>
      <input
        type="file"
        ref="fileInput"
        @change="handleFileChange"
        accept="image/*"
        style="display: none"
      />
      <div class="info-box">
        <span class="info-icon">ⓘ</span>
        <span class="info-text">HOW SHOULD MY PHOTO LOOK LIKE?</span>
      </div>
    </section>

    <!-- Anagraphic Data Section -->
    <section class="form-section anagraphic-section">
      <h2 class="section-title">Anagraphic data</h2>
      <div class="warning-box">
        <span class="warning-icon">⚠</span>
        <span class="warning-text"
          >please make sure your personal data is accurate: no changes can be made once the
          purchase has been completed.</span
        >
      </div>

      <div class="form-row">
        <div class="form-group form-group-small">
          <label class="form-label"
            >Gender<span class="required">*</span></label
          >
          <select v-model="formData.gender" class="form-select">
            <option value="M">M</option>
            <option value="F">F</option>
            <option value="Other">Other</option>
          </select>
        </div>

        <div class="form-group form-group-medium">
          <label class="form-label"
            >First name<span class="required">*</span></label
          >
          <input
            v-model="formData.firstName"
            type="text"
            class="form-input"
            placeholder=""
          />
        </div>

        <div class="form-group form-group-medium">
          <label class="form-label"
            >Last name<span class="required">*</span></label
          >
          <input
            v-model="formData.lastName"
            type="text"
            class="form-input"
            placeholder=""
          />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group form-group-medium">
          <label class="form-label"
            >Birth date<span class="required">*</span></label
          >
          <div class="date-input-wrapper">
            <input
              v-model="formData.birthDate"
              type="date"
              class="form-input date-input"
            />
            <span class="calendar-icon">📅</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section class="form-section contact-section">
      <h2 class="section-title">Contact</h2>

      <div class="form-row">
        <div class="form-group form-group-half">
          <label class="form-label"
            >Email<span class="required">*</span></label
          >
          <input
            v-model="formData.email"
            type="email"
            class="form-input"
            placeholder=""
          />
          <p class="field-hint">
            *all information regarding the purchase of the CRN card will be sent here
          </p>
        </div>

        <div class="form-group form-group-half">
          <label class="form-label"
            >Phone (mobile)<span class="required">*</span></label
          >
          <input
            v-model="formData.phone"
            type="tel"
            class="form-input"
            placeholder=""
          />
          <p class="field-hint">*this number will be supplied to the courier for delivery.</p>
        </div>
      </div>
    </section>

    <!-- Personal ID Data Section -->
    <section class="form-section personal-id-section">
      <h2 class="section-title">Personal ID Data</h2>

      <div class="info-box-yellow">
        <span class="info-icon">ⓘ</span>
        <span class="info-text"
          >please provide a copy of the id matching the information you are going to upload on the
          following page</span
        >
      </div>

      <div class="form-row">
        <div class="form-group form-group-small">
          <label class="form-label"
            >Document Type<span class="required">*</span></label
          >
          <select v-model="formData.documentType" class="form-select">
            <option value="" disabled>Choose an item</option>
            <option value="ID Card">ID Card</option>
            <option value="Passport">Passport</option>
            <option value="Driving License">Driving License</option>
          </select>
        </div>

        <div class="form-group form-group-medium">
          <label class="form-label"
            >Document Number<span class="required">*</span></label
          >
          <input
            v-model="formData.documentNumber"
            type="text"
            class="form-input"
            placeholder=""
          />
        </div>

        <div class="form-group form-group-small">
          <label class="form-label"
            >Document date emitted<span class="required">*</span></label
          >
          <div class="date-input-wrapper">
            <input
              v-model="formData.documentDateEmitted"
              type="date"
              class="form-input date-input"
            />
            <span class="calendar-icon">📅</span>
          </div>
        </div>

        <div class="form-group form-group-small">
          <label class="form-label"
            >Document date expire<span class="required">*</span></label
          >
          <div class="date-input-wrapper">
            <input
              v-model="formData.documentDateExpire"
              type="date"
              class="form-input date-input"
            />
            <span class="calendar-icon">📅</span>
          </div>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group form-group-small">
          <label class="form-label"
            >Authority<span class="required">*</span></label
          >
          <select v-model="formData.authority" class="form-select">
            <option value="" disabled>Choose an item</option>
            <option value="Authority 1">Authority 1</option>
            <option value="Authority 2">Authority 2</option>
          </select>
        </div>
      </div>
    </section>

    <!-- Residence Address Section -->
    <section class="form-section address-section">
      <h2 class="section-title">Residence address</h2>

      <div class="form-row">
        <div class="form-group form-group-medium">
          <label class="form-label"
            >Country<span class="required">*</span></label
          >
          <input
            v-model="formData.residenceCountry"
            type="text"
            class="form-input"
            placeholder=""
          />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group form-group-large">
          <label class="form-label"
            >Address<span class="required">*</span></label
          >
          <input
            v-model="formData.residenceAddress"
            type="text"
            class="form-input"
            placeholder=""
          />
        </div>

        <div class="form-group form-group-small">
          <label class="form-label"
            >Street Number<span class="required">*</span></label
          >
          <input
            v-model="formData.residenceStreetNumber"
            type="text"
            class="form-input"
            placeholder=""
          />
        </div>

        <div class="form-group form-group-small">
          <label class="form-label"
            >Zip Code<span class="required">*</span></label
          >
          <input
            v-model="formData.residenceZipCode"
            type="text"
            class="form-input"
            placeholder=""
          />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group checkbox-group">
          <label class="checkbox-label">
            <input v-model="formData.homeAddressSame" type="checkbox" class="form-checkbox" />
            <span class="checkbox-text">Home address is the same as the residence address</span>
          </label>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group checkbox-group">
          <label class="checkbox-label">
            <input v-model="formData.shippingAddressSame" type="checkbox" class="form-checkbox" />
            <span class="checkbox-text">Shipping address is the same as the residence address</span>
          </label>
        </div>
      </div>
    </section>

    <!-- CRN Card Contract Section -->
    <section class="form-section contract-section">
      <h2 class="section-title">CRN Card contract</h2>

      <div class="contract-box">
        <label class="checkbox-label">
          <input v-model="formData.contractAccepted" type="checkbox" class="form-checkbox" />
          <span class="checkbox-text">
            I confirm that I have read the
            <a href="#" class="contract-link">"CRN CARD" contract</a>.<br />
            <span class="contract-subtext"
              >This is necessary for the purposes of issuing the fan card. In the case of minors,
              the declaration must be given by the person exercising parental authority.</span
            >
          </span>
        </label>
      </div>

      <div class="button-wrapper">
        <button class="btn-next" @click="handleNext">NEXT</button>
      </div>
    </section>

    <!-- Footer Section -->
    <footer class="page-footer">
      <div class="footer-content">
        <div class="footer-left">
          <img
            src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Logo_A.C._Milan.svg/200px-Logo_A.C._Milan.svg.png"
            alt="AC Milan Logo"
            class="footer-logo"
          />
          <span class="footer-brand">AC MILAN</span>
        </div>

        <div class="footer-center">
          <div class="footer-info">
            <p>Copyright © 2016 ACMilan.com</p>
            <p>All rights reserved. Do not duplicate or redistribute in any form.</p>
            <p>VAT number 01073900164</p>
            <p>Licenza SIAE 5330/I/6051</p>
          </div>
        </div>

        <div class="footer-right">
          <div class="footer-links">
            <div class="footer-column">
              <a href="#" class="footer-link">PARTNERS</a>
              <a href="#" class="footer-link">CONTACT</a>
              <a href="#" class="footer-link">PRIVACY</a>
              <a href="#" class="footer-link">COOKIE POLICY</a>
            </div>
            <div class="footer-column">
              <a href="#" class="footer-link">LEGAL NOTICES</a>
              <a href="#" class="footer-link">TERM ON USE</a>
              <a href="#" class="footer-link">BRAND PROTECTION</a>
              <a href="#" class="footer-link">TRANSFER WINDOW</a>
            </div>
          </div>

          <div class="social-section">
            <p class="social-title">Follow AC Milan!</p>
            <div class="social-icons">
              <a href="#" class="social-icon facebook">f</a>
              <a href="#" class="social-icon twitter">🐦</a>
              <a href="#" class="social-icon instagram">📷</a>
              <a href="#" class="social-icon youtube">▶</a>
            </div>
            <div class="social-icons">
              <a href="#" class="social-icon google">G+</a>
              <a href="#" class="social-icon linkedin">in</a>
              <a href="#" class="social-icon weibo">微</a>
            </div>
          </div>

          <div class="newsletter-section">
            <p class="newsletter-title">Newsletter AC Milan</p>
            <button class="btn-register">REGISTER</button>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p class="footer-powered">powered by VIVATICKET</p>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue';

const fileInput = ref<HTMLInputElement | null>(null);

const formData = reactive({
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
  residenceCountry: '',
  residenceAddress: '',
  residenceStreetNumber: '',
  residenceZipCode: '',
  homeAddressSame: false,
  shippingAddressSame: false,
  contractAccepted: false,
  photoFile: null as File | null,
});

const triggerFileInput = () => {
  fileInput.value?.click();
};

const handleFileChange = (event: Event) => {
  const target = event.target as HTMLInputElement;
  if (target.files && target.files[0]) {
    formData.photoFile = target.files[0];
  }
};

const handleNext = () => {
  if (!formData.contractAccepted) {
    alert('Please accept the CRN Card contract to continue.');
    return;
  }
  
  // Validazione base
  const requiredFields = [
    'firstName',
    'lastName',
    'birthDate',
    'email',
    'phone',
    'documentType',
    'documentNumber',
    'documentDateEmitted',
    'documentDateExpire',
    'authority',
    'residenceCountry',
    'residenceAddress',
    'residenceStreetNumber',
    'residenceZipCode',
  ];

  const missingFields = requiredFields.filter(
    (field) => !formData[field as keyof typeof formData]
  );

  if (missingFields.length > 0) {
    alert('Please fill in all required fields.');
    return;
  }

  console.log('Form submitted:', formData);
  alert('Form submitted successfully!');
};
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.new-supporter-card {
  font-family: 'Helvetica Neue', Arial, sans-serif;
  background-color: #f5f5f5;
  min-height: 100vh;
  color: #333;
}

/* Header */
.page-header {
  background-color: #ffffff;
  padding: 40px 20px;
  text-align: center;
  border-bottom: 1px solid #e0e0e0;
}

.page-title {
  font-size: 32px;
  font-weight: 400;
  margin-bottom: 8px;
  color: #000;
}

.page-subtitle {
  font-size: 24px;
  font-weight: 300;
  color: #666;
}

/* Form Sections */
.form-section {
  background-color: #ffffff;
  margin: 20px auto;
  max-width: 1200px;
  padding: 40px 60px;
  border: 1px solid #e0e0e0;
}

.section-title {
  font-size: 22px;
  font-weight: 400;
  text-align: center;
  margin-bottom: 30px;
  color: #000;
  padding-bottom: 15px;
  border-bottom: 1px solid #e0e0e0;
}

/* Photo Section */
.photo-section {
  text-align: center;
}

.card-preview {
  display: inline-block;
  position: relative;
  width: 720px;
  height: 450px;
  background: linear-gradient(135deg, #ffffff 0%, #f5f5f5 100%);
  border: 2px solid #333;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  margin: 20px auto;
  padding: 30px;
}

.barcode {
  position: absolute;
  left: 30px;
  top: 50%;
  transform: translateY(-50%);
  width: 80px;
  height: 300px;
  background: repeating-linear-gradient(
    0deg,
    #000 0px,
    #000 2px,
    #fff 2px,
    #fff 4px
  );
}

.card-content {
  margin-left: 120px;
  margin-top: 40px;
  text-align: left;
}

.card-text {
  font-size: 11px;
  line-height: 1.4;
  color: #333;
  max-width: 350px;
}

.photo-placeholder {
  position: absolute;
  right: 40px;
  top: 50%;
  transform: translateY(-50%);
  width: 180px;
  height: 200px;
  border: 3px solid #c00;
  background-color: #e0e0e0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.photo-label {
  font-size: 12px;
  font-weight: 600;
  color: #666;
  text-align: center;
  margin-bottom: 10px;
}

.placeholder-icon {
  width: 80px;
  height: 80px;
  background-color: #fff;
  border-radius: 50%;
  position: relative;
}

.placeholder-icon::before {
  content: '👤';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 50px;
  color: #ccc;
}

.btn-choose-image {
  background-color: transparent;
  border: 2px solid #333;
  color: #333;
  padding: 12px 40px;
  font-size: 14px;
  cursor: pointer;
  margin-top: 30px;
  transition: all 0.3s;
}

.btn-choose-image:hover {
  background-color: #333;
  color: #fff;
}

.info-box {
  display: inline-flex;
  align-items: center;
  margin-top: 20px;
  color: #0066cc;
  font-size: 14px;
  cursor: pointer;
}

.info-icon {
  margin-right: 8px;
  font-size: 18px;
}

.info-text {
  text-decoration: underline;
}

/* Warning Box */
.warning-box {
  background-color: #fff3cd;
  border: 1px solid #ffc107;
  padding: 15px 20px;
  margin-bottom: 30px;
  display: flex;
  align-items: flex-start;
  border-radius: 4px;
}

.warning-icon {
  color: #856404;
  font-size: 20px;
  margin-right: 12px;
  flex-shrink: 0;
}

.warning-text {
  color: #856404;
  font-size: 13px;
  line-height: 1.5;
}

/* Info Box Yellow */
.info-box-yellow {
  background-color: #fff8e1;
  border: 1px solid #ffc107;
  padding: 15px 20px;
  margin-bottom: 30px;
  display: flex;
  align-items: flex-start;
  border-radius: 4px;
}

/* Form Elements */
.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 25px;
  flex-wrap: wrap;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group-small {
  flex: 0 0 calc(25% - 15px);
}

.form-group-medium {
  flex: 0 0 calc(33.333% - 14px);
}

.form-group-half {
  flex: 0 0 calc(50% - 10px);
}

.form-group-large {
  flex: 0 0 calc(60% - 14px);
}

.form-label {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 8px;
  color: #333;
}

.required {
  color: #c00;
  margin-left: 2px;
}

.form-input,
.form-select {
  padding: 12px 15px;
  font-size: 14px;
  border: 1px solid #ccc;
  background-color: #f9f9f9;
  border-radius: 0;
  outline: none;
  transition: border-color 0.3s;
}

.form-input:focus,
.form-select:focus {
  border-color: #666;
  background-color: #fff;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23333' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 15px center;
  padding-right: 40px;
  cursor: pointer;
}

.date-input-wrapper {
  position: relative;
}

.date-input {
  width: 100%;
  padding-right: 40px;
}

.calendar-icon {
  position: absolute;
  right: 15px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  font-size: 18px;
}

.field-hint {
  font-size: 12px;
  color: #666;
  margin-top: 8px;
  font-style: italic;
}

/* Checkbox */
.checkbox-group {
  flex: 1 1 100%;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  cursor: pointer;
  font-size: 14px;
}

.form-checkbox {
  width: 18px;
  height: 18px;
  margin-right: 12px;
  margin-top: 2px;
  flex-shrink: 0;
  cursor: pointer;
}

.checkbox-text {
  line-height: 1.5;
}

/* Contract Section */
.contract-box {
  margin-bottom: 30px;
}

.contract-link {
  color: #0066cc;
  text-decoration: none;
}

.contract-link:hover {
  text-decoration: underline;
}

.contract-subtext {
  font-size: 12px;
  color: #666;
  display: block;
  margin-top: 5px;
}

/* Buttons */
.button-wrapper {
  text-align: right;
  margin-top: 30px;
}

.btn-next {
  background-color: #c00;
  color: #fff;
  border: none;
  padding: 14px 50px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-next:hover {
  background-color: #a00;
}

/* Footer */
.page-footer {
  background-color: #000;
  color: #fff;
  padding: 60px 40px 30px;
  margin-top: 40px;
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 40px;
  margin-bottom: 40px;
}

.footer-left {
  display: flex;
  align-items: center;
  gap: 20px;
}

.footer-logo {
  width: 60px;
  height: 60px;
}

.footer-brand {
  font-size: 28px;
  font-weight: 700;
  letter-spacing: 2px;
}

.footer-center {
  flex: 1;
}

.footer-info {
  font-size: 12px;
  line-height: 1.8;
  color: #ccc;
}

.footer-right {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.footer-links {
  display: flex;
  gap: 40px;
}

.footer-column {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-link {
  color: #fff;
  text-decoration: none;
  font-size: 13px;
  font-weight: 600;
  transition: color 0.3s;
}

.footer-link:hover {
  color: #c00;
}

.social-section {
  text-align: left;
}

.social-title {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 12px;
}

.social-icons {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.social-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background-color: #c00;
  color: #fff;
  text-decoration: none;
  font-size: 18px;
  font-weight: bold;
  transition: background-color 0.3s;
}

.social-icon:hover {
  background-color: #a00;
}

.newsletter-section {
  text-align: left;
}

.newsletter-title {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 12px;
}

.btn-register {
  background-color: #c00;
  color: #fff;
  border: none;
  padding: 12px 30px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-register:hover {
  background-color: #a00;
}

.footer-bottom {
  text-align: right;
  border-top: 1px solid #333;
  padding-top: 20px;
}

.footer-powered {
  font-size: 11px;
  color: #999;
}

/* Responsive */
@media (max-width: 1024px) {
  .form-section {
    padding: 30px 40px;
  }

  .card-preview {
    width: 600px;
    height: 375px;
  }

  .form-group-small,
  .form-group-medium,
  .form-group-large {
    flex: 0 0 100%;
  }

  .form-group-half {
    flex: 0 0 100%;
  }
}

@media (max-width: 768px) {
  .form-section {
    padding: 20px;
    margin: 10px;
  }

  .card-preview {
    width: 100%;
    height: auto;
    aspect-ratio: 8/5;
  }

  .footer-content {
    flex-direction: column;
  }

  .footer-links {
    flex-direction: column;
  }
}
</style>
