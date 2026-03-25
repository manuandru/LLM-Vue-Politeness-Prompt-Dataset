<template>
  <div class="supporter-card-page">
    <div class="page-header">
      <h1>New Supporter Card</h1>
      <p class="owner-label">Owner</p>
    </div>

    <form @submit.prevent="handleSubmit">
      <!-- Photo Section -->
      <section class="form-section photo-section">
        <h2 class="section-title">Photo</h2>
        <div class="photo-content">
          <div class="card-preview">
            <div class="card-mock">
              <div class="barcode"></div>
              <div class="card-info">
                <p class="card-text">Please use only card compliantdevice. Please input not names. Print supported card on Woven, Nylon, not others material. Images shouldn't be used otherwise yours requesting might be rejected and an additional cost in regards helvetti aranciat sit et leo.</p>
              </div>
              <div class="photo-placeholder">
                <div v-if="photoPreview" class="preview-image" :style="{ backgroundImage: `url(${photoPreview})` }"></div>
                <div v-else class="default-photo">
                  <span>personal photo</span>
                </div>
              </div>
            </div>
          </div>
          <div class="photo-actions">
            <button type="button" class="choose-image-btn" @click="triggerFileUpload">Choose Image</button>
            <input 
              type="file" 
              ref="fileInput" 
              accept="image/*" 
              @change="handleFileChange" 
              style="display: none"
            />
            <div class="photo-info">
              <span class="info-icon">ⓘ</span>
              <a href="#" class="photo-help-link">HOW SHOULD MY PHOTO LOOK LIKE?</a>
            </div>
          </div>
        </div>
      </section>

      <!-- Anagraphic Data Section -->
      <section class="form-section">
        <h2 class="section-title">Anagraphic data</h2>
        <div class="warning-box">
          <span class="warning-icon">⚠</span>
          <span>please make sure your personal data is accurate: no changes can be made once the purchase has been completed.</span>
        </div>
        <div class="form-row">
          <div class="form-group small">
            <label class="form-label">Gender<span class="required">*</span></label>
            <select v-model="formData.gender" class="form-control" required>
              <option value="M">M</option>
              <option value="F">F</option>
            </select>
          </div>
          <div class="form-group">
            <label class="form-label">First name<span class="required">*</span></label>
            <input v-model="formData.firstName" type="text" class="form-control" required />
          </div>
          <div class="form-group">
            <label class="form-label">Last name<span class="required">*</span></label>
            <input v-model="formData.lastName" type="text" class="form-control" required />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group medium">
            <label class="form-label">Birth date<span class="required">*</span></label>
            <input v-model="formData.birthDate" type="date" class="form-control date-input" required />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section class="form-section">
        <h2 class="section-title">Contact</h2>
        <div class="form-row">
          <div class="form-group">
            <label class="form-label">Email<span class="required">*</span></label>
            <input v-model="formData.email" type="email" class="form-control" required />
            <p class="field-note">*all information regarding the purchase of the CRN card will be sent here</p>
          </div>
          <div class="form-group">
            <label class="form-label">Phone (mobile)<span class="required">*</span></label>
            <input v-model="formData.phone" type="tel" class="form-control" required />
            <p class="field-note">*this number will be signaled to the courier for delivery</p>
          </div>
        </div>
      </section>

      <!-- Personal ID Data Section -->
      <section class="form-section">
        <h2 class="section-title">Personal ID Data</h2>
        <div class="info-box">
          <span class="info-icon">ⓘ</span>
          <span>please provide a copy of the id matching the information you are going to upload on the following page</span>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label class="form-label">Document Type<span class="required">*</span></label>
            <select v-model="formData.documentType" class="form-control" required>
              <option value="" disabled>Choose an item</option>
              <option value="id_card">ID Card</option>
              <option value="passport">Passport</option>
              <option value="driving_license">Driving License</option>
            </select>
          </div>
          <div class="form-group">
            <label class="form-label">Document Number<span class="required">*</span></label>
            <input v-model="formData.documentNumber" type="text" class="form-control" required />
          </div>
          <div class="form-group">
            <label class="form-label">Document date emitted<span class="required">*</span></label>
            <input v-model="formData.documentDateEmitted" type="date" class="form-control date-input" required />
          </div>
          <div class="form-group">
            <label class="form-label">Document date expire<span class="required">*</span></label>
            <input v-model="formData.documentDateExpire" type="date" class="form-control date-input" required />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label class="form-label">Authority<span class="required">*</span></label>
            <select v-model="formData.authority" class="form-control" required>
              <option value="" disabled>Choose an item</option>
              <option value="comune">Comune</option>
              <option value="questura">Questura</option>
              <option value="prefettura">Prefettura</option>
            </select>
          </div>
        </div>
      </section>

      <!-- Residence Address Section -->
      <section class="form-section">
        <h2 class="section-title">Residence address</h2>
        <div class="form-row">
          <div class="form-group medium">
            <label class="form-label">Country<span class="required">*</span></label>
            <input v-model="formData.country" type="text" class="form-control" required />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group large">
            <label class="form-label">Address<span class="required">*</span></label>
            <input v-model="formData.address" type="text" class="form-control" required />
          </div>
          <div class="form-group small">
            <label class="form-label">Street Number<span class="required">*</span></label>
            <input v-model="formData.streetNumber" type="text" class="form-control" required />
          </div>
          <div class="form-group small">
            <label class="form-label">Zip Code<span class="required">*</span></label>
            <input v-model="formData.zipCode" type="text" class="form-control" required />
          </div>
        </div>
        <div class="checkbox-group">
          <label class="checkbox-label">
            <input v-model="formData.homeAddressSame" type="checkbox" />
            <span>Home address is the same as the residence address</span>
          </label>
        </div>
        <div class="checkbox-group">
          <label class="checkbox-label">
            <input v-model="formData.shippingAddressSame" type="checkbox" />
            <span>Shipping address is the same as the residence address</span>
          </label>
        </div>
      </section>

      <!-- CRN Card Contract Section -->
      <section class="form-section contract-section">
        <h2 class="section-title">CRN Card contract</h2>
        <div class="checkbox-group">
          <label class="checkbox-label">
            <input v-model="formData.contractAccepted" type="checkbox" required />
            <span>I confirm that I have read the <a href="#" class="contract-link">"CRN CARD" contract</a>.</span>
          </label>
        </div>
        <p class="contract-note">This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.</p>
        <div class="submit-section">
          <button type="submit" class="next-btn">NEXT</button>
        </div>
      </section>
    </form>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-content">
        <div class="footer-left">
          <div class="footer-logo">
            <svg width="40" height="40" viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg">
              <circle cx="20" cy="20" r="19" stroke="white" stroke-width="2"/>
              <path d="M20 5L25 15H15L20 5Z" fill="white"/>
              <path d="M10 18L15 28L20 18H10Z" fill="#E31C23"/>
              <path d="M20 18L25 28L30 18H20Z" fill="#E31C23"/>
            </svg>
            <span class="footer-brand">AC MILAN</span>
          </div>
          <div class="footer-info">
            <p>Copyright © 2016 ACMilan.com</p>
            <p>All rights reserved. Do not duplicate or redistribute in any form.</p>
            <p>VAT number: 01073200154</p>
            <p>Licenza SIAE: 5330/I/6051</p>
          </div>
        </div>
        
        <div class="footer-center">
          <div class="footer-column">
            <h3>PARTNERS</h3>
            <h3>CONTACT</h3>
            <h3>PRIVACY</h3>
            <h3>COOKIE POLICY</h3>
          </div>
        </div>
        
        <div class="footer-right">
          <div class="footer-column">
            <h3>LEGAL NOTICES</h3>
            <h3>TERM ON USE</h3>
            <h3>BRAND PROTECTION</h3>
            <h3>TRANSFER WINDOW</h3>
          </div>
          
          <div class="footer-social">
            <h3>Follow AC Milan!</h3>
            <div class="social-icons">
              <a href="#" class="social-icon">f</a>
              <a href="#" class="social-icon">t</a>
              <a href="#" class="social-icon">📷</a>
              <a href="#" class="social-icon">▶</a>
            </div>
            <div class="social-icons">
              <a href="#" class="social-icon">G+</a>
              <a href="#" class="social-icon">in</a>
              <a href="#" class="social-icon">微</a>
            </div>
          </div>
          
          <div class="newsletter">
            <h3>Newsletter AC Milan</h3>
            <button class="register-btn">REGISTER</button>
          </div>
        </div>
      </div>
      <div class="footer-bottom">
        <p>powered by VIVATICKET</p>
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
    triggerFileUpload() {
      this.$refs.fileInput.click()
    },
    handleFileChange(event) {
      const file = event.target.files[0]
      if (file) {
        const reader = new FileReader()
        reader.onload = (e) => {
          this.photoPreview = e.target.result
        }
        reader.readAsDataURL(file)
      }
    },
    handleSubmit() {
      console.log('Form submitted:', this.formData)
      alert('Form submitted successfully!')
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.supporter-card-page {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, Helvetica, sans-serif;
  background-color: #fff;
}

.page-header {
  text-align: center;
  margin-bottom: 30px;
}

.page-header h1 {
  font-size: 28px;
  font-weight: normal;
  margin-bottom: 10px;
  color: #000;
}

.owner-label {
  font-size: 16px;
  color: #333;
  margin: 0;
}

/* Form Sections */
.form-section {
  background-color: #fff;
  border: 1px solid #e0e0e0;
  margin-bottom: 20px;
  padding: 0;
}

.section-title {
  background-color: #f5f5f5;
  padding: 15px 20px;
  margin: 0;
  font-size: 18px;
  font-weight: normal;
  color: #333;
  border-bottom: 1px solid #e0e0e0;
}

/* Photo Section */
.photo-section .section-title {
  text-align: center;
}

.photo-content {
  padding: 30px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.card-preview {
  display: flex;
  justify-content: center;
  width: 100%;
}

.card-mock {
  width: 450px;
  height: 280px;
  background: linear-gradient(135deg, #f0f0f0 0%, #ffffff 100%);
  border: 2px solid #ddd;
  border-radius: 15px;
  padding: 20px;
  position: relative;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
}

.barcode {
  width: 60px;
  height: 180px;
  background: repeating-linear-gradient(
    to bottom,
    #000 0px,
    #000 3px,
    #fff 3px,
    #fff 6px
  );
  position: absolute;
  left: 20px;
  top: 50px;
}

.card-info {
  position: absolute;
  left: 90px;
  top: 30px;
  right: 150px;
  font-size: 8px;
  line-height: 1.3;
  color: #666;
}

.photo-placeholder {
  position: absolute;
  right: 25px;
  top: 30px;
  width: 90px;
  height: 110px;
  border: 3px solid #d32f2f;
  background-color: #f5f5f5;
  display: flex;
  align-items: center;
  justify-content: center;
}

.default-photo {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #999;
  font-size: 12px;
}

.default-photo::before {
  content: '👤';
  font-size: 40px;
  color: #ccc;
  display: block;
  margin-bottom: 5px;
}

.preview-image {
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
}

.photo-actions {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.choose-image-btn {
  padding: 8px 24px;
  background-color: #f5f5f5;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  color: #333;
  transition: background-color 0.3s;
}

.choose-image-btn:hover {
  background-color: #e8e8e8;
}

.photo-info {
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
  background-color: #1976d2;
  color: white;
  border-radius: 50%;
  font-size: 14px;
  font-weight: bold;
}

.photo-help-link {
  color: #1976d2;
  text-decoration: none;
  font-size: 13px;
  font-weight: 500;
}

.photo-help-link:hover {
  text-decoration: underline;
}

/* Warning and Info Boxes */
.warning-box,
.info-box {
  background-color: #fff3cd;
  border: 1px solid #ffc107;
  padding: 12px 15px;
  margin: 20px;
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 13px;
  color: #856404;
}

.info-box {
  background-color: #e3f2fd;
  border: 1px solid #2196f3;
  color: #0d47a1;
}

.warning-icon,
.info-icon {
  font-weight: bold;
  flex-shrink: 0;
}

/* Form Fields */
.form-row {
  display: flex;
  gap: 15px;
  padding: 20px;
  flex-wrap: wrap;
}

.form-group {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-width: 200px;
}

.form-group.small {
  flex: 0 0 120px;
  min-width: 120px;
}

.form-group.medium {
  flex: 0 0 250px;
  min-width: 250px;
}

.form-group.large {
  flex: 2;
}

.form-label {
  font-size: 14px;
  color: #333;
  margin-bottom: 8px;
  font-weight: normal;
}

.required {
  color: #d32f2f;
  margin-left: 2px;
}

.form-control {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  background-color: #fff;
  transition: border-color 0.3s;
}

.form-control:focus {
  outline: none;
  border-color: #1976d2;
}

.form-control:disabled,
.form-control[readonly] {
  background-color: #e9ecef;
}

.date-input {
  max-width: 250px;
}

.field-note {
  margin: 5px 0 0 0;
  font-size: 12px;
  color: #666;
  font-style: italic;
}

/* Checkboxes */
.checkbox-group {
  padding: 10px 20px;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  cursor: pointer;
  font-size: 14px;
  color: #333;
}

.checkbox-label input[type="checkbox"] {
  margin-top: 3px;
  cursor: pointer;
  width: 16px;
  height: 16px;
}

/* Contract Section */
.contract-section {
  margin-bottom: 40px;
}

.contract-link {
  color: #1976d2;
  text-decoration: none;
}

.contract-link:hover {
  text-decoration: underline;
}

.contract-note {
  padding: 0 20px 20px 46px;
  margin: 0;
  font-size: 13px;
  color: #666;
  line-height: 1.5;
}

.submit-section {
  padding: 20px;
  display: flex;
  justify-content: flex-end;
}

.next-btn {
  background-color: #d32f2f;
  color: white;
  border: none;
  padding: 12px 40px;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.next-btn:hover {
  background-color: #b71c1c;
}

/* Footer */
.footer {
  background-color: #000;
  color: #fff;
  padding: 40px 20px 20px;
  margin-top: 60px;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 40px;
  margin-bottom: 30px;
}

.footer-left {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 15px;
}

.footer-brand {
  font-size: 24px;
  font-weight: bold;
  letter-spacing: 2px;
}

.footer-info {
  font-size: 12px;
  line-height: 1.6;
  color: #999;
}

.footer-info p {
  margin: 3px 0;
}

.footer-center,
.footer-right {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.footer-column h3 {
  font-size: 13px;
  font-weight: normal;
  margin: 8px 0;
  color: #fff;
  cursor: pointer;
  transition: color 0.3s;
}

.footer-column h3:hover {
  color: #d32f2f;
}

.footer-social h3 {
  font-size: 14px;
  margin-bottom: 15px;
}

.social-icons {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.social-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  background-color: #d32f2f;
  color: white;
  text-decoration: none;
  border-radius: 4px;
  font-weight: bold;
  font-size: 14px;
  transition: background-color 0.3s;
}

.social-icon:hover {
  background-color: #b71c1c;
}

.newsletter {
  margin-top: 20px;
}

.newsletter h3 {
  font-size: 14px;
  margin-bottom: 10px;
}

.register-btn {
  background-color: #d32f2f;
  color: white;
  border: none;
  padding: 10px 30px;
  font-size: 13px;
  font-weight: bold;
  cursor: pointer;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.register-btn:hover {
  background-color: #b71c1c;
}

.footer-bottom {
  text-align: right;
  padding-top: 20px;
  border-top: 1px solid #333;
  font-size: 11px;
  color: #666;
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
  }
  
  .form-row {
    flex-direction: column;
  }
  
  .form-group,
  .form-group.small,
  .form-group.medium,
  .form-group.large {
    flex: 1;
    min-width: 100%;
  }
  
  .card-mock {
    width: 100%;
    max-width: 450px;
  }
}
</style>
