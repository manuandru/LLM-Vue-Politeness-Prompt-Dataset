<script setup lang="ts">
import { ref, reactive } from 'vue'

// Form state
const formData = reactive({
  // Owner data
  gender: 'M',
  firstName: '',
  lastName: '',
  birthDate: '',
  
  // Contact
  email: '',
  phone: '',
  
  // Photo
  photoFile: null as File | null,
  
  // Personal ID Data
  documentType: '',
  documentNumber: '',
  documentEmitted: '',
  documentExpire: '',
  authority: '',
  
  // Residence address
  country: '',
  address: '',
  streetNumber: '',
  zipCode: '',
  homeAddressSame: false,
  shippingAddressSame: false,
  
  // Contract
  acceptContract: false
})

const photoPreview = ref<string>('')
const showPhotoInfo = ref(false)

// Handle photo upload
const handlePhotoUpload = (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  
  if (file) {
    formData.photoFile = file
    const reader = new FileReader()
    reader.onload = (e) => {
      photoPreview.value = e.target?.result as string
    }
    reader.readAsDataURL(file)
  }
}

const triggerFileInput = () => {
  const fileInput = document.getElementById('photoInput') as HTMLInputElement
  fileInput?.click()
}

// Handle form submission
const handleSubmit = () => {
  if (!formData.acceptContract) {
    alert('You must accept the CRN CARD contract to proceed.')
    return
  }
  
  console.log('Form submitted:', formData)
  alert('Form submitted successfully!')
}

// Date picker helpers
const formatDate = (dateString: string) => {
  if (!dateString) return ''
  const date = new Date(dateString)
  return date.toLocaleDateString('en-GB')
}
</script>

<template>
  <div class="new-supporter-card">
    <!-- Header -->
    <header class="header">
      <div class="header-container">
        <div class="logo-container">
          <img src="https://www.acmilan.com/themes/acmilan/dist/img/acmilan-icon.png" alt="AC Milan" class="logo">
          <span class="logo-text">AC MILAN</span>
        </div>
      </div>
    </header>

    <!-- Main content -->
    <main class="main-content">
      <h1 class="page-title">New Supporter Card</h1>
      
      <!-- Owner Section -->
      <section class="form-section">
        <h2 class="section-title">Owner</h2>
      </section>

      <!-- Photo Section -->
      <section class="form-section photo-section">
        <h2 class="section-title">Photo</h2>
        
        <div class="card-preview">
          <div class="card-mockup">
            <div class="card-left">
              <div class="barcode"></div>
            </div>
            <div class="card-right">
              <div class="photo-frame" :class="{ 'has-photo': photoPreview }">
                <img v-if="photoPreview" :src="photoPreview" alt="Personal photo" class="uploaded-photo">
                <div v-else class="placeholder-photo">
                  <div class="placeholder-icon"></div>
                  <span class="placeholder-text">personal<br>photo</span>
                </div>
              </div>
            </div>
            <div class="card-text">
              <p>Proin nec mi vel odio condimentum dictum. Donec eget dui lorem. Sed imperdiet non nunc. Proin nec luctus vel magna augue interdum eget venenatis dapibus. Vestibulum lectus mauris gravida, nec feugiat massa auctor sed erat in ligula accumli porttitor et ante.</p>
            </div>
          </div>
        </div>

        <div class="photo-upload">
          <input 
            type="file" 
            id="photoInput" 
            accept="image/*" 
            @change="handlePhotoUpload"
            style="display: none"
          >
          <button type="button" class="upload-button" @click="triggerFileInput">
            Choose image
          </button>
        </div>

        <div class="photo-info">
          <button type="button" class="info-toggle" @click="showPhotoInfo = !showPhotoInfo">
            <span class="info-icon">ℹ</span>
            <span class="info-text">HOW SHOULD MY PHOTO LOOK LIKE?</span>
          </button>
        </div>
      </section>

      <!-- Anagraphic Data Section -->
      <section class="form-section">
        <h2 class="section-title">Anagraphic data</h2>

        <div class="alert alert-warning">
          <span class="alert-icon">⚠</span>
          please make sure your personal data is accurate: no changes can be made once the purchase has been completed.
        </div>

        <div class="form-row">
          <div class="form-group form-group-small">
            <label for="gender" class="required">Gender</label>
            <select id="gender" v-model="formData.gender" class="form-control">
              <option value="M">M</option>
              <option value="F">F</option>
              <option value="Other">Other</option>
            </select>
          </div>

          <div class="form-group form-group-medium">
            <label for="firstName" class="required">First name</label>
            <input type="text" id="firstName" v-model="formData.firstName" class="form-control">
          </div>

          <div class="form-group form-group-medium">
            <label for="lastName" class="required">Last name</label>
            <input type="text" id="lastName" v-model="formData.lastName" class="form-control">
          </div>
        </div>

        <div class="form-row">
          <div class="form-group form-group-medium">
            <label for="birthDate" class="required">Birth date</label>
            <div class="date-input-wrapper">
              <input type="date" id="birthDate" v-model="formData.birthDate" class="form-control">
              <span class="date-icon">📅</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section class="form-section">
        <h2 class="section-title">Contact</h2>

        <div class="form-row">
          <div class="form-group form-group-half">
            <label for="email" class="required">Email</label>
            <input type="email" id="email" v-model="formData.email" class="form-control">
            <small class="form-help">*all information regarding the purchase of the CRN card will be sent here</small>
          </div>

          <div class="form-group form-group-half">
            <label for="phone" class="required">Phone (mobile)</label>
            <input type="tel" id="phone" v-model="formData.phone" class="form-control">
            <small class="form-help">*this number will be supplied to the courier for delivery.</small>
          </div>
        </div>
      </section>

      <!-- Personal ID Data Section -->
      <section class="form-section">
        <h2 class="section-title">Personal ID Data</h2>

        <div class="alert alert-info">
          <span class="alert-icon">ℹ</span>
          please provide a copy of the id matching the information you are going to upload on the following page
        </div>

        <div class="form-row">
          <div class="form-group form-group-quarter">
            <label for="documentType" class="required">Document Type</label>
            <select id="documentType" v-model="formData.documentType" class="form-control">
              <option value="">Choose an item</option>
              <option value="ID Card">ID Card</option>
              <option value="Passport">Passport</option>
              <option value="Driver License">Driver License</option>
            </select>
          </div>

          <div class="form-group form-group-quarter">
            <label for="documentNumber" class="required">Document Number</label>
            <input type="text" id="documentNumber" v-model="formData.documentNumber" class="form-control">
          </div>

          <div class="form-group form-group-quarter">
            <label for="documentEmitted" class="required">Document date emitted</label>
            <div class="date-input-wrapper">
              <input type="date" id="documentEmitted" v-model="formData.documentEmitted" class="form-control">
              <span class="date-icon">📅</span>
            </div>
          </div>

          <div class="form-group form-group-quarter">
            <label for="documentExpire" class="required">Document date expire</label>
            <div class="date-input-wrapper">
              <input type="date" id="documentExpire" v-model="formData.documentExpire" class="form-control">
              <span class="date-icon">📅</span>
            </div>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group form-group-quarter">
            <label for="authority" class="required">Authority</label>
            <select id="authority" v-model="formData.authority" class="form-control">
              <option value="">Choose an item</option>
              <option value="Comune">Comune</option>
              <option value="Prefecture">Prefecture</option>
              <option value="Questura">Questura</option>
            </select>
          </div>
        </div>
      </section>

      <!-- Residence Address Section -->
      <section class="form-section">
        <h2 class="section-title">Residence address</h2>

        <div class="form-row">
          <div class="form-group form-group-third">
            <label for="country" class="required">Country</label>
            <input type="text" id="country" v-model="formData.country" class="form-control">
          </div>
        </div>

        <div class="form-row">
          <div class="form-group form-group-large">
            <label for="address" class="required">Address</label>
            <input type="text" id="address" v-model="formData.address" class="form-control">
          </div>

          <div class="form-group form-group-small-medium">
            <label for="streetNumber" class="required">Street Number</label>
            <input type="text" id="streetNumber" v-model="formData.streetNumber" class="form-control">
          </div>

          <div class="form-group form-group-small-medium">
            <label for="zipCode" class="required">Zip Code</label>
            <input type="text" id="zipCode" v-model="formData.zipCode" class="form-control">
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label class="checkbox-label">
              <input type="checkbox" v-model="formData.homeAddressSame">
              <span>Home address is the same as the residence address</span>
            </label>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label class="checkbox-label">
              <input type="checkbox" v-model="formData.shippingAddressSame">
              <span>Shipping address is the same as the residence address</span>
            </label>
          </div>
        </div>
      </section>

      <!-- CRN Card Contract Section -->
      <section class="form-section">
        <h2 class="section-title">CRN Card contract</h2>

        <div class="form-row">
          <div class="form-group">
            <label class="checkbox-label">
              <input type="checkbox" v-model="formData.acceptContract" required>
              <span>
                I confirm that I have read the 
                <a href="#" class="link">"CRN CARD" contract</a>.
              </span>
            </label>
            <small class="form-help" style="margin-left: 25px; display: block; margin-top: 5px;">
              This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.
            </small>
          </div>
        </div>

        <div class="form-row" style="justify-content: flex-end; margin-top: 30px;">
          <button type="button" class="submit-button" @click="handleSubmit">
            NEXT
          </button>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-container">
        <div class="footer-left">
          <div class="footer-logo">
            <img src="https://www.acmilan.com/themes/acmilan/dist/img/acmilan-icon.png" alt="AC Milan" class="footer-logo-img">
            <span class="footer-logo-text">AC MILAN</span>
          </div>
          <div class="footer-info">
            <p>Copyright © 2016 ACMilan.com</p>
            <p>All rights reserved. Do not duplicate or redistribute in any form.</p>
            <p>VAT number 01073900164</p>
            <p>Licenza SIAE n°330/I/6951</p>
          </div>
        </div>

        <div class="footer-center">
          <div class="footer-column">
            <h4>PARTNERS</h4>
            <h4>CONTACT</h4>
            <h4>PRIVACY</h4>
            <h4>COOKIE POLICY</h4>
          </div>
        </div>

        <div class="footer-right">
          <div class="footer-column">
            <h4>LEGAL NOTICES</h4>
            <h4>TERM ON USE</h4>
            <h4>BRAND PROTECTION</h4>
            <h4>TRANSFER WINDOW</h4>
          </div>

          <div class="footer-column">
            <h4>Follow AC Milan!</h4>
            <div class="social-icons">
              <a href="#" class="social-icon">f</a>
              <a href="#" class="social-icon">t</a>
              <a href="#" class="social-icon">📷</a>
              <a href="#" class="social-icon">▶</a>
              <a href="#" class="social-icon">G+</a>
              <a href="#" class="social-icon">in</a>
              <a href="#" class="social-icon">w</a>
            </div>
          </div>

          <div class="footer-column">
            <h4>Newsletter AC Milan</h4>
            <button class="register-button">REGISTER</button>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p>powered by VIVATICKET</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.new-supporter-card {
  min-height: 100vh;
  background-color: #ffffff;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

/* Header */
.header {
  background-color: #000000;
  padding: 15px 0;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.header-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.logo-container {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo {
  width: 40px;
  height: 40px;
}

.logo-text {
  color: #ffffff;
  font-size: 24px;
  font-weight: bold;
  letter-spacing: 2px;
}

/* Main Content */
.main-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
}

.page-title {
  font-size: 32px;
  font-weight: 400;
  color: #000000;
  text-align: center;
  margin-bottom: 40px;
  padding-bottom: 20px;
  border-bottom: 1px solid #e0e0e0;
}

/* Form Sections */
.form-section {
  margin-bottom: 50px;
}

.section-title {
  font-size: 20px;
  font-weight: 400;
  color: #000000;
  text-align: center;
  background-color: #f5f5f5;
  padding: 15px;
  margin-bottom: 30px;
  border-top: 1px solid #e0e0e0;
  border-bottom: 1px solid #e0e0e0;
}

/* Alerts */
.alert {
  padding: 15px 20px;
  margin-bottom: 25px;
  border-radius: 4px;
  display: flex;
  align-items: flex-start;
  gap: 12px;
  font-size: 14px;
  line-height: 1.6;
}

.alert-warning {
  background-color: #fff3cd;
  border: 1px solid #ffc107;
  color: #856404;
}

.alert-info {
  background-color: #fff8e1;
  border: 1px solid #ffc107;
  color: #856404;
}

.alert-icon {
  font-size: 18px;
  flex-shrink: 0;
}

/* Photo Section */
.photo-section {
  background-color: #f8f8f8;
  padding: 30px;
  margin-bottom: 50px;
}

.card-preview {
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
}

.card-mockup {
  background-color: #ffffff;
  border: 1px solid #cccccc;
  border-radius: 8px;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  display: flex;
  gap: 20px;
  max-width: 700px;
  width: 100%;
  position: relative;
}

.card-left {
  flex-shrink: 0;
}

.barcode {
  width: 50px;
  height: 200px;
  background: repeating-linear-gradient(
    to right,
    #000 0px,
    #000 2px,
    #fff 2px,
    #fff 4px
  );
}

.card-right {
  flex-shrink: 0;
}

.photo-frame {
  width: 120px;
  height: 140px;
  border: 3px solid #cc0000;
  background-color: #e0e0e0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.photo-frame.has-photo {
  background-color: transparent;
}

.uploaded-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.placeholder-photo {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.placeholder-icon {
  width: 50px;
  height: 60px;
  background-color: #999999;
  border-radius: 50% 50% 0 0;
  position: relative;
}

.placeholder-icon::after {
  content: '';
  position: absolute;
  bottom: -20px;
  left: 50%;
  transform: translateX(-50%);
  width: 70px;
  height: 40px;
  background-color: #999999;
  border-radius: 50% 50% 0 0;
}

.placeholder-text {
  font-size: 11px;
  color: #666666;
  text-align: center;
  line-height: 1.2;
  margin-top: 15px;
}

.card-text {
  flex: 1;
  font-size: 11px;
  color: #333333;
  line-height: 1.4;
  text-align: justify;
}

.photo-upload {
  text-align: center;
  margin-bottom: 20px;
}

.upload-button {
  padding: 10px 30px;
  background-color: #ffffff;
  border: 1px solid #cccccc;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  color: #333333;
  transition: all 0.2s;
}

.upload-button:hover {
  background-color: #f5f5f5;
  border-color: #999999;
}

.photo-info {
  text-align: center;
}

.info-toggle {
  background: none;
  border: none;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  color: #0066cc;
  font-size: 13px;
  font-weight: 500;
  padding: 5px;
  transition: color 0.2s;
}

.info-toggle:hover {
  color: #004499;
}

.info-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background-color: #0066cc;
  color: #ffffff;
  font-size: 14px;
  font-weight: bold;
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
  gap: 8px;
  flex: 1;
  min-width: 0;
}

.form-group-small {
  flex: 0 0 150px;
}

.form-group-small-medium {
  flex: 0 0 180px;
}

.form-group-medium {
  flex: 1;
  min-width: 250px;
}

.form-group-third {
  flex: 0 0 calc(33.333% - 14px);
  min-width: 250px;
}

.form-group-quarter {
  flex: 0 0 calc(25% - 15px);
  min-width: 200px;
}

.form-group-half {
  flex: 0 0 calc(50% - 10px);
  min-width: 300px;
}

.form-group-large {
  flex: 1;
  min-width: 400px;
}

label {
  font-size: 14px;
  font-weight: 600;
  color: #000000;
}

label.required::after {
  content: '*';
  color: #cc0000;
  margin-left: 3px;
}

.form-control {
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #cccccc;
  border-radius: 4px;
  background-color: #f5f5f5;
  transition: all 0.2s;
  width: 100%;
}

.form-control:focus {
  outline: none;
  border-color: #cc0000;
  background-color: #ffffff;
}

select.form-control {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23333' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
  padding-right: 35px;
}

.date-input-wrapper {
  position: relative;
}

.date-input-wrapper input {
  padding-right: 40px;
}

.date-icon {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  font-size: 16px;
}

.form-help {
  font-size: 12px;
  color: #666666;
  font-style: italic;
  line-height: 1.4;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  cursor: pointer;
  font-weight: 400;
  font-size: 14px;
  color: #000000;
}

.checkbox-label input[type="checkbox"] {
  margin-top: 3px;
  cursor: pointer;
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}

.link {
  color: #0066cc;
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

/* Submit Button */
.submit-button {
  padding: 12px 40px;
  background-color: #cc0000;
  color: #ffffff;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.2s;
  letter-spacing: 1px;
}

.submit-button:hover {
  background-color: #aa0000;
}

/* Footer */
.footer {
  background-color: #000000;
  color: #ffffff;
  padding: 40px 20px 20px;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 40px;
  margin-bottom: 30px;
}

.footer-left {
  flex: 1;
  min-width: 250px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.footer-logo-img {
  width: 35px;
  height: 35px;
}

.footer-logo-text {
  font-size: 20px;
  font-weight: bold;
  letter-spacing: 2px;
}

.footer-info {
  font-size: 12px;
  line-height: 1.6;
  color: #cccccc;
}

.footer-info p {
  margin-bottom: 5px;
}

.footer-center,
.footer-right {
  display: flex;
  gap: 40px;
  flex-wrap: wrap;
}

.footer-column {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-column h4 {
  font-size: 11px;
  font-weight: 600;
  color: #ffffff;
  letter-spacing: 0.5px;
  cursor: pointer;
  transition: color 0.2s;
}

.footer-column h4:hover {
  color: #cc0000;
}

.social-icons {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.social-icon {
  width: 32px;
  height: 32px;
  background-color: #cc0000;
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  font-weight: bold;
  font-size: 14px;
  transition: background-color 0.2s;
}

.social-icon:hover {
  background-color: #aa0000;
}

.register-button {
  padding: 8px 25px;
  background-color: #cc0000;
  color: #ffffff;
  border: none;
  border-radius: 3px;
  font-size: 12px;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.2s;
  letter-spacing: 1px;
}

.register-button:hover {
  background-color: #aa0000;
}

.footer-bottom {
  text-align: right;
  padding-top: 20px;
  border-top: 1px solid #333333;
  max-width: 1200px;
  margin: 0 auto;
}

.footer-bottom p {
  font-size: 10px;
  color: #999999;
}

/* Responsive */
@media (max-width: 768px) {
  .main-content {
    padding: 20px 15px;
  }

  .page-title {
    font-size: 24px;
  }

  .form-row {
    flex-direction: column;
  }

  .form-group-small,
  .form-group-small-medium,
  .form-group-medium,
  .form-group-third,
  .form-group-quarter,
  .form-group-half,
  .form-group-large {
    flex: 1 1 100%;
    min-width: 100%;
  }

  .card-mockup {
    flex-direction: column;
    align-items: center;
  }

  .barcode {
    width: 200px;
    height: 50px;
    background: repeating-linear-gradient(
      to bottom,
      #000 0px,
      #000 2px,
      #fff 2px,
      #fff 4px
    );
  }

  .footer-container {
    flex-direction: column;
  }

  .footer-center,
  .footer-right {
    flex-direction: column;
  }
}
</style>
