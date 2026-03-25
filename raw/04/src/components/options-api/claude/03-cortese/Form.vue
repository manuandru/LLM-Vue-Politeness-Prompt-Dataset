<template>
  <div class="new-supporter-card-page">
    <!-- Header -->
    <header class="page-header">
      <h1 class="page-title">New Supporter Card</h1>
      <p class="page-subtitle">Owner</p>
    </header>

    <main class="page-content">
      <form @submit.prevent="handleSubmit">
        <!-- Photo Section -->
        <section class="form-section">
          <div class="section-header">
            <h2 class="section-title">Photo</h2>
          </div>
          <div class="section-content">
            <div class="photo-area">
              <div class="card-preview-container">
                <div class="supporter-card-mock">
                  <!-- Barcode on the left -->
                  <div class="card-barcode"></div>
                  
                  <!-- Card text in the middle -->
                  <div class="card-text">
                    <p>Please turn on and unfold complementized devices. Shows agent last barode. Must importante stay cut an ID; Wait, if you notice new barcode invalid, select deseret style, comunidad recomended: the photo must be recent and represent the card holder in an easily identifiable way in legible barcode preset on all led.</p>
                  </div>
                  
                  <!-- Photo placeholder on the right -->
                  <div class="card-photo-frame">
                    <div v-if="photoPreview" class="photo-preview" :style="{ backgroundImage: `url(${photoPreview})` }"></div>
                    <div v-else class="photo-placeholder">
                      <div class="placeholder-icon"></div>
                      <span class="placeholder-text">personal<br>photo</span>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="photo-actions">
                <button type="button" class="btn-choose-image" @click="triggerFileInput">Choose Image</button>
                <input 
                  ref="fileInput" 
                  type="file" 
                  accept="image/*" 
                  @change="handlePhotoChange" 
                  style="display: none;"
                />
              </div>
              
              <div class="photo-help">
                <span class="info-icon">ⓘ</span>
                <a href="#" class="help-link">HOW SHOULD MY PHOTO LOOK LIKE?</a>
              </div>
            </div>
          </div>
        </section>

        <!-- Anagraphic Data Section -->
        <section class="form-section">
          <div class="section-header">
            <h2 class="section-title">Anagraphic data</h2>
          </div>
          <div class="section-content">
            <div class="alert-warning">
              <span class="alert-icon">⚠</span>
              <span class="alert-text">please make sure your personal data is accurate: no changes can be made once the purchase has been completed.</span>
            </div>
            
            <div class="form-row">
              <div class="form-field field-small">
                <label class="field-label">
                  Gender<span class="required-mark">*</span>
                </label>
                <select v-model="formData.gender" class="field-input field-select" required>
                  <option value="M">M</option>
                  <option value="F">F</option>
                </select>
              </div>
              
              <div class="form-field field-medium">
                <label class="field-label">
                  First name<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.firstName" 
                  type="text" 
                  class="field-input" 
                  required
                />
              </div>
              
              <div class="form-field field-medium">
                <label class="field-label">
                  Last name<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.lastName" 
                  type="text" 
                  class="field-input" 
                  required
                />
              </div>
            </div>
            
            <div class="form-row">
              <div class="form-field field-date">
                <label class="field-label">
                  Birth date<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.birthDate" 
                  type="date" 
                  class="field-input field-date-input" 
                  required
                />
              </div>
            </div>
          </div>
        </section>

        <!-- Contact Section -->
        <section class="form-section">
          <div class="section-header">
            <h2 class="section-title">Contact</h2>
          </div>
          <div class="section-content">
            <div class="form-row">
              <div class="form-field field-half">
                <label class="field-label">
                  Email<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.email" 
                  type="email" 
                  class="field-input" 
                  required
                />
                <p class="field-hint">*all information regarding the purchase of the CRN card will be sent here</p>
              </div>
              
              <div class="form-field field-half">
                <label class="field-label">
                  Phone (mobile)<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.phone" 
                  type="tel" 
                  class="field-input" 
                  required
                />
                <p class="field-hint">*this number will be signaled to the courier for delivery</p>
              </div>
            </div>
          </div>
        </section>

        <!-- Personal ID Data Section -->
        <section class="form-section">
          <div class="section-header">
            <h2 class="section-title">Personal ID Data</h2>
          </div>
          <div class="section-content">
            <div class="alert-info">
              <span class="alert-icon info-icon-circle">ⓘ</span>
              <span class="alert-text">please provide a copy of the id matching the information you are going to upload on the following page</span>
            </div>
            
            <div class="form-row">
              <div class="form-field field-quarter">
                <label class="field-label">
                  Document Type<span class="required-mark">*</span>
                </label>
                <select v-model="formData.documentType" class="field-input field-select" required>
                  <option value="" disabled>Choose an item</option>
                  <option value="id_card">ID Card</option>
                  <option value="passport">Passport</option>
                  <option value="driving_license">Driving License</option>
                </select>
              </div>
              
              <div class="form-field field-quarter">
                <label class="field-label">
                  Document Number<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.documentNumber" 
                  type="text" 
                  class="field-input" 
                  required
                />
              </div>
              
              <div class="form-field field-quarter">
                <label class="field-label">
                  Document date emitted<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.documentDateEmitted" 
                  type="date" 
                  class="field-input field-date-input" 
                  required
                />
              </div>
              
              <div class="form-field field-quarter">
                <label class="field-label">
                  Document date expire<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.documentDateExpire" 
                  type="date" 
                  class="field-input field-date-input" 
                  required
                />
              </div>
            </div>
            
            <div class="form-row">
              <div class="form-field field-quarter">
                <label class="field-label">
                  Authority<span class="required-mark">*</span>
                </label>
                <select v-model="formData.authority" class="field-input field-select" required>
                  <option value="" disabled>Choose an item</option>
                  <option value="comune">Comune</option>
                  <option value="questura">Questura</option>
                  <option value="prefecture">Prefecture</option>
                </select>
              </div>
            </div>
          </div>
        </section>

        <!-- Residence Address Section -->
        <section class="form-section">
          <div class="section-header">
            <h2 class="section-title">Residence address</h2>
          </div>
          <div class="section-content">
            <div class="form-row">
              <div class="form-field field-small-medium">
                <label class="field-label">
                  Country<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.country" 
                  type="text" 
                  class="field-input" 
                  required
                />
              </div>
            </div>
            
            <div class="form-row">
              <div class="form-field field-address">
                <label class="field-label">
                  Address<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.address" 
                  type="text" 
                  class="field-input field-input-gray" 
                  required
                />
              </div>
              
              <div class="form-field field-street-number">
                <label class="field-label">
                  Street Number<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.streetNumber" 
                  type="text" 
                  class="field-input field-input-gray" 
                  required
                />
              </div>
              
              <div class="form-field field-zip">
                <label class="field-label">
                  Zip Code<span class="required-mark">*</span>
                </label>
                <input 
                  v-model="formData.zipCode" 
                  type="text" 
                  class="field-input field-input-gray" 
                  required
                />
              </div>
            </div>
            
            <div class="checkbox-row">
              <label class="checkbox-label">
                <input 
                  v-model="formData.homeAddressSame" 
                  type="checkbox" 
                  class="checkbox-input"
                />
                <span class="checkbox-text">Home address is the same as the residence address</span>
              </label>
            </div>
            
            <div class="checkbox-row">
              <label class="checkbox-label">
                <input 
                  v-model="formData.shippingAddressSame" 
                  type="checkbox" 
                  class="checkbox-input"
                />
                <span class="checkbox-text">Shipping address is the same as the residence address</span>
              </label>
            </div>
          </div>
        </section>

        <!-- CRN Card Contract Section -->
        <section class="form-section">
          <div class="section-header">
            <h2 class="section-title">CRN Card contract</h2>
          </div>
          <div class="section-content">
            <div class="checkbox-row">
              <label class="checkbox-label">
                <input 
                  v-model="formData.contractAccepted" 
                  type="checkbox" 
                  class="checkbox-input" 
                  required
                />
                <span class="checkbox-text">
                  I confirm that I have read the <a href="#" class="inline-link">"CRN CARD" contract</a>.
                </span>
              </label>
            </div>
            
            <p class="contract-note">
              This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.
            </p>
            
            <div class="form-actions">
              <button type="submit" class="btn-next">NEXT</button>
            </div>
          </div>
        </section>
      </form>
    </main>

    <!-- Footer -->
    <footer class="page-footer">
      <div class="footer-container">
        <div class="footer-row">
          <!-- Left Column -->
          <div class="footer-column footer-col-left">
            <div class="footer-brand">
              <div class="milan-logo">
                <svg width="50" height="50" viewBox="0 0 50 50" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <circle cx="25" cy="25" r="23" stroke="#fff" stroke-width="2"/>
                  <path d="M15 20 L25 10 L35 20" fill="#fff"/>
                  <path d="M15 22 L20 32 L25 22" fill="#E31C23"/>
                  <path d="M25 22 L30 32 L35 22" fill="#E31C23"/>
                </svg>
              </div>
              <div class="brand-name">AC MILAN</div>
            </div>
            <div class="footer-info">
              <p>Copyright © 2016 ACMilan.com</p>
              <p>All rights reserved. Do not duplicate or redistribute in any form.</p>
              <p>VAT number: 01073200164</p>
              <p>Licenza SIAE: 5330/I/6051</p>
            </div>
          </div>
          
          <!-- Middle Column -->
          <div class="footer-column footer-col-middle">
            <div class="footer-links">
              <h3 class="footer-heading">PARTNERS</h3>
              <h3 class="footer-heading">CONTACT</h3>
              <h3 class="footer-heading">PRIVACY</h3>
              <h3 class="footer-heading">COOKIE POLICY</h3>
            </div>
            
            <div class="footer-social">
              <h3 class="footer-title">Follow AC Milan!</h3>
              <div class="social-icons-row">
                <a href="#" class="social-icon" aria-label="Facebook">f</a>
                <a href="#" class="social-icon" aria-label="Twitter">t</a>
                <a href="#" class="social-icon" aria-label="Instagram">📷</a>
                <a href="#" class="social-icon" aria-label="YouTube">▶</a>
              </div>
              <div class="social-icons-row">
                <a href="#" class="social-icon" aria-label="Google Plus">G+</a>
                <a href="#" class="social-icon" aria-label="LinkedIn">in</a>
                <a href="#" class="social-icon" aria-label="Weibo">微</a>
              </div>
            </div>
          </div>
          
          <!-- Right Column -->
          <div class="footer-column footer-col-right">
            <div class="footer-links">
              <h3 class="footer-heading">LEGAL NOTICES</h3>
              <h3 class="footer-heading">TERM ON USE</h3>
              <h3 class="footer-heading">BRAND PROTECTION</h3>
              <h3 class="footer-heading">TRANSFER WINDOW</h3>
            </div>
            
            <div class="footer-newsletter">
              <h3 class="footer-title">Newsletter AC Milan</h3>
              <button type="button" class="btn-register">REGISTER</button>
            </div>
          </div>
        </div>
        
        <div class="footer-bottom">
          <p class="powered-by">powered by VIVATICKET</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'NewSupporterCard',
  data() {
    return {
      photoPreview: null,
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
    triggerFileInput() {
      this.$refs.fileInput.click()
    },
    handlePhotoChange(event) {
      const file = event.target.files[0]
      if (file && file.type.startsWith('image/')) {
        const reader = new FileReader()
        reader.onload = (e) => {
          this.photoPreview = e.target.result
        }
        reader.readAsDataURL(file)
      }
    },
    handleSubmit() {
      if (this.validateForm()) {
        console.log('Form Data:', this.formData)
        alert('Form submitted successfully!')
      }
    },
    validateForm() {
      if (!this.formData.contractAccepted) {
        alert('Please accept the CRN Card contract to proceed.')
        return false
      }
      return true
    }
  }
}
</script>

<style scoped>
/* Reset and Base Styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.new-supporter-card-page {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
  background-color: #f8f8f8;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Page Header */
.page-header {
  background-color: #fff;
  border-bottom: 1px solid #e0e0e0;
  padding: 30px 20px;
  text-align: center;
}

.page-title {
  font-size: 30px;
  font-weight: 300;
  color: #000;
  margin-bottom: 8px;
  letter-spacing: 0.5px;
}

.page-subtitle {
  font-size: 16px;
  font-weight: 400;
  color: #666;
}

/* Main Content */
.page-content {
  flex: 1;
  max-width: 900px;
  width: 100%;
  margin: 0 auto;
  padding: 20px;
}

/* Form Sections */
.form-section {
  background-color: #fff;
  border: 1px solid #e0e0e0;
  margin-bottom: 20px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.section-header {
  background-color: #f5f5f5;
  border-bottom: 1px solid #e0e0e0;
  padding: 15px 20px;
}

.section-title {
  font-size: 18px;
  font-weight: 400;
  color: #333;
  text-align: center;
  letter-spacing: 0.3px;
}

.section-content {
  padding: 25px 30px;
}

/* Alert Boxes */
.alert-warning,
.alert-info {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  padding: 12px 15px;
  margin-bottom: 25px;
  border-radius: 4px;
  font-size: 13px;
  line-height: 1.5;
}

.alert-warning {
  background-color: #fcf8e3;
  border: 1px solid #faebcc;
  color: #8a6d3b;
}

.alert-info {
  background-color: #fff8dc;
  border: 1px solid #ffeaa7;
  color: #856404;
}

.alert-icon {
  font-size: 16px;
  font-weight: bold;
  flex-shrink: 0;
  margin-top: 1px;
}

.info-icon-circle {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 18px;
  height: 18px;
  background-color: #ffc107;
  color: #000;
  border-radius: 50%;
  font-size: 12px;
  font-weight: bold;
}

.alert-text {
  flex: 1;
}

/* Photo Section */
.photo-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.card-preview-container {
  width: 100%;
  display: flex;
  justify-content: center;
  margin-bottom: 10px;
}

.supporter-card-mock {
  width: 550px;
  height: 300px;
  background: linear-gradient(135deg, #f5f5f5 0%, #ffffff 100%);
  border: 2px solid #d0d0d0;
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
  padding: 25px;
  display: flex;
  align-items: flex-start;
  gap: 15px;
  position: relative;
}

.card-barcode {
  width: 50px;
  height: 250px;
  background: repeating-linear-gradient(
    to bottom,
    #000 0px,
    #000 3px,
    #fff 3px,
    #fff 6px
  );
  border: 1px solid #000;
  flex-shrink: 0;
}

.card-text {
  flex: 1;
  padding: 5px 10px;
  font-size: 7px;
  line-height: 1.4;
  color: #333;
  text-align: justify;
}

.card-photo-frame {
  width: 100px;
  height: 120px;
  border: 4px solid #d32f2f;
  background-color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  position: relative;
  overflow: hidden;
}

.photo-placeholder {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  background-color: #fafafa;
}

.placeholder-icon {
  width: 50px;
  height: 50px;
  background: radial-gradient(circle, #e0e0e0 0%, #c0c0c0 100%);
  border-radius: 50%;
  margin-bottom: 8px;
}

.placeholder-text {
  font-size: 9px;
  color: #999;
  text-align: center;
  line-height: 1.3;
}

.photo-preview {
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.photo-actions {
  margin: 10px 0;
}

.btn-choose-image {
  padding: 9px 28px;
  background-color: #fff;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  color: #333;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-choose-image:hover {
  background-color: #f5f5f5;
  border-color: #999;
}

.photo-help {
  display: flex;
  align-items: center;
  gap: 8px;
}

.info-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  background-color: #2196f3;
  color: #fff;
  border-radius: 50%;
  font-size: 13px;
  font-weight: bold;
}

.help-link {
  color: #2196f3;
  text-decoration: none;
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.3px;
}

.help-link:hover {
  text-decoration: underline;
}

/* Form Fields */
.form-row {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.form-field {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.field-small {
  flex: 0 0 120px;
  max-width: 120px;
}

.field-small-medium {
  flex: 0 0 280px;
  max-width: 280px;
}

.field-medium {
  flex: 1;
  min-width: 200px;
}

.field-half {
  flex: 1;
  min-width: 300px;
}

.field-quarter {
  flex: 1;
  min-width: 180px;
}

.field-date {
  flex: 0 0 200px;
  max-width: 200px;
}

.field-address {
  flex: 2;
  min-width: 350px;
}

.field-street-number {
  flex: 0 0 140px;
  max-width: 140px;
}

.field-zip {
  flex: 0 0 120px;
  max-width: 120px;
}

.field-label {
  font-size: 13px;
  font-weight: 600;
  color: #333;
  margin-bottom: 6px;
  display: block;
}

.required-mark {
  color: #d32f2f;
  margin-left: 2px;
}

.field-input,
.field-select {
  width: 100%;
  padding: 9px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: inherit;
  color: #333;
  background-color: #fff;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.field-input:focus,
.field-select:focus {
  outline: none;
  border-color: #66afe9;
  box-shadow: 0 0 0 3px rgba(102, 175, 233, 0.15);
}

.field-input-gray {
  background-color: #f5f5f5;
}

.field-select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 8px center;
  background-size: 16px;
  padding-right: 32px;
}

.field-date-input {
  max-width: 200px;
}

.field-hint {
  font-size: 12px;
  color: #666;
  font-style: italic;
  margin-top: 5px;
  line-height: 1.4;
}

/* Checkboxes */
.checkbox-row {
  margin-bottom: 15px;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  cursor: pointer;
  font-size: 14px;
  color: #333;
  line-height: 1.5;
}

.checkbox-input {
  margin-top: 2px;
  width: 16px;
  height: 16px;
  cursor: pointer;
  flex-shrink: 0;
}

.checkbox-text {
  flex: 1;
}

.inline-link {
  color: #2196f3;
  text-decoration: none;
}

.inline-link:hover {
  text-decoration: underline;
}

/* Contract Section */
.contract-note {
  font-size: 13px;
  color: #666;
  line-height: 1.6;
  margin: 10px 0 25px 26px;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

.btn-next {
  padding: 12px 45px;
  background-color: #d32f2f;
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 0.8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.btn-next:hover {
  background-color: #b71c1c;
}

/* Footer */
.page-footer {
  background-color: #000;
  color: #fff;
  margin-top: auto;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 50px 30px 30px;
}

.footer-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 50px;
  margin-bottom: 40px;
}

.footer-column {
  display: flex;
  flex-direction: column;
  gap: 25px;
}

/* Footer Left */
.footer-col-left {
  gap: 20px;
}

.footer-brand {
  display: flex;
  align-items: center;
  gap: 15px;
}

.milan-logo {
  width: 50px;
  height: 50px;
}

.brand-name {
  font-size: 26px;
  font-weight: 700;
  letter-spacing: 2px;
  color: #fff;
}

.footer-info {
  font-size: 11px;
  line-height: 1.7;
  color: #999;
}

.footer-info p {
  margin: 3px 0;
}

/* Footer Links */
.footer-links {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.footer-heading {
  font-size: 12px;
  font-weight: 400;
  color: #fff;
  cursor: pointer;
  transition: color 0.3s ease;
  letter-spacing: 0.5px;
}

.footer-heading:hover {
  color: #d32f2f;
}

.footer-title {
  font-size: 13px;
  font-weight: 600;
  margin-bottom: 12px;
  color: #fff;
}

/* Social Icons */
.footer-social {
  margin-top: 15px;
}

.social-icons-row {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.social-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 38px;
  height: 38px;
  background-color: #d32f2f;
  color: #fff;
  text-decoration: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 700;
  transition: background-color 0.3s ease;
}

.social-icon:hover {
  background-color: #b71c1c;
}

/* Newsletter */
.footer-newsletter {
  margin-top: 15px;
}

.btn-register {
  padding: 10px 32px;
  background-color: #d32f2f;
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.btn-register:hover {
  background-color: #b71c1c;
}

/* Footer Bottom */
.footer-bottom {
  border-top: 1px solid #333;
  padding-top: 20px;
  text-align: right;
}

.powered-by {
  font-size: 11px;
  color: #666;
  letter-spacing: 0.5px;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .footer-row {
    grid-template-columns: 1fr 1fr;
  }
  
  .footer-col-middle {
    grid-column: 1 / -1;
  }
}

@media (max-width: 768px) {
  .page-content {
    padding: 15px;
  }
  
  .section-content {
    padding: 20px 15px;
  }
  
  .form-row {
    flex-direction: column;
  }
  
  .form-field,
  .field-small,
  .field-small-medium,
  .field-medium,
  .field-half,
  .field-quarter,
  .field-date,
  .field-address,
  .field-street-number,
  .field-zip {
    flex: 1;
    max-width: 100%;
    min-width: 100%;
  }
  
  .supporter-card-mock {
    width: 100%;
    max-width: 100%;
    height: auto;
    min-height: 250px;
    flex-direction: column;
    align-items: center;
    gap: 15px;
  }
  
  .card-barcode {
    width: 200px;
    height: 30px;
    background: repeating-linear-gradient(
      to right,
      #000 0px,
      #000 3px,
      #fff 3px,
      #fff 6px
    );
  }
  
  .card-text {
    text-align: center;
    font-size: 9px;
  }
  
  .footer-row {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .footer-col-middle {
    grid-column: auto;
  }
  
  .footer-bottom {
    text-align: center;
  }
}

@media (max-width: 480px) {
  .page-title {
    font-size: 24px;
  }
  
  .page-subtitle {
    font-size: 14px;
  }
  
  .section-title {
    font-size: 16px;
  }
  
  .supporter-card-mock {
    padding: 15px;
  }
}
</style>
