<template>
  <div class="page-wrapper">
    <header class="main-header">
      <h1>New Supporter Card</h1>
      <h2>Owner</h2>
    </header>

    <div class="container">
      <section class="section-photo">
        <h3>Photo</h3>
        <div class="photo-card-container">
          <div class="card-graphic">
            <div class="barcode">|||||||||||||||</div>
            <div class="card-text">
              <p>Proin nec mi vel odio condimentum dictum. Donec eget dui lorem. Sed imperdiet non dui ac finibus.</p>
            </div>
            <div class="photo-placeholder">
              <span>personal photo</span>
              <div class="silhouette">👤</div>
            </div>
          </div>
        </div>
        <div class="photo-actions">
          <button class="btn-choose">Choose image</button>
        </div>
        <div class="photo-help">
          <i class="info-icon">i</i> HOW SHOULD MY PHOTO LOOK LIKE?
        </div>
      </section>

      <section class="section-anagraphic">
        <h3>Anagraphic data</h3>
        
        <div class="alert-warning">
          <span class="alert-icon">⚠️</span>
          please make sure your personal data is accurate: no changes can be made once the purchase has been completed.
        </div>

        <div class="form-row">
          <div class="form-group col-small">
            <label>Gender*</label>
            <div class="select-wrapper">
              <select v-model="form.gender">
                <option value="M">M</option>
                <option value="F">F</option>
              </select>
            </div>
          </div>
          <div class="form-group col-large">
            <label>First name*</label>
            <input type="text" v-model="form.firstName" />
          </div>
          <div class="form-group col-large">
            <label>Last name*</label>
            <input type="text" v-model="form.lastName" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group col-medium">
            <label>Birth date*</label>
            <div class="date-wrapper">
              <input type="date" v-model="form.birthDate" />
            </div>
          </div>
        </div>
      </section>

      <section class="section-contact">
        <h3>Contact</h3>
        <div class="form-row">
          <div class="form-group col-half">
            <label>Email*</label>
            <input type="email" v-model="form.email" />
            <small>*all information regarding the purchase of the CRN card will be sent here</small>
          </div>
          <div class="form-group col-half">
            <label>Phone (mobile)*</label>
            <input type="tel" v-model="form.phone" />
            <small>*this number will be supplied to the courier for delivery.</small>
          </div>
        </div>
      </section>

      <section class="section-id">
        <h3>Personal ID Data</h3>

        <div class="alert-warning">
          <span class="alert-icon">ℹ️</span>
          please provide a copy of the id matching the information you are going to upload on the following page
        </div>

        <div class="form-row">
          <div class="form-group col-quarter">
            <label>Document Type*</label>
            <div class="select-wrapper">
              <select v-model="form.docType">
                <option value="" disabled selected>Choose an item</option>
                <option value="ID">Identity Card</option>
                <option value="Passport">Passport</option>
              </select>
            </div>
          </div>
          <div class="form-group col-quarter">
            <label>Document Number*</label>
            <input type="text" v-model="form.docNumber" />
          </div>
          <div class="form-group col-quarter">
            <label>Document date emitted*</label>
            <div class="date-wrapper">
              <input type="date" v-model="form.docEmitted" />
            </div>
          </div>
          <div class="form-group col-quarter">
            <label>Document date expire*</label>
            <div class="date-wrapper">
              <input type="date" v-model="form.docExpire" />
            </div>
          </div>
        </div>
        
        <div class="form-row" v-if="form.docType">
           <div class="form-group col-quarter">
            <label>Authority*</label>
            <div class="select-wrapper">
                <select>
                    <option disabled selected>Choose an item</option>
                    <option>Comune</option>
                    <option>Prefettura</option>
                </select>
            </div>
           </div>
        </div>

        <div class="file-upload-preview">
            <span class="file-pill">PCD_Theory_Diego.pdf</span>
        </div>
      </section>

      <section class="section-address">
        <h3>Residence address</h3>
        
        <div class="form-row">
          <div class="form-group col-full">
            <label>Country*</label>
            <input type="text" v-model="form.country" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group col-wide">
            <label>Address*</label>
            <input type="text" v-model="form.address" />
          </div>
          <div class="form-group col-small">
            <label>Street Number*</label>
            <input type="text" v-model="form.streetNumber" />
          </div>
          <div class="form-group col-small">
            <label>Zip Code*</label>
            <input type="text" v-model="form.zipCode" />
          </div>
        </div>

        <div class="checkbox-group">
          <label class="checkbox-container">
            <input type="checkbox" v-model="form.homeSame" />
            <span class="checkmark"></span>
            Home address is the same as the residence address
          </label>
        </div>
        <div class="checkbox-group">
          <label class="checkbox-container">
            <input type="checkbox" v-model="form.shippingSame" />
            <span class="checkmark"></span>
            Shipping address is the same as the residence address
          </label>
        </div>
      </section>

      <section class="section-contract">
        <h3>CRN Card contract</h3>
        <div class="contract-box">
          <label class="checkbox-container">
            <input type="checkbox" v-model="form.contractAccepted" />
            <span class="checkmark"></span>
            I confirm that I have read the <a href="#">"CRN CARD" contract</a>.
          </label>
          <p class="contract-details">
            This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.
          </p>
        </div>
      </section>
      
      <div class="actions-footer">
          <button class="btn-next">NEXT</button>
      </div>

    </div> <footer class="main-footer">
      <div class="footer-content">
        <div class="footer-logo">
          <div class="acm-logo-placeholder">
            <img src="https://upload.wikimedia.org/wikipedia/commons/d/d0/Logo_of_AC_Milan.svg" alt="AC Milan" width="80">
            <span class="acm-text">AC MILAN</span>
          </div>
        </div>
        
        <div class="footer-links">
          <ul>
            <li>PARTNERS</li>
            <li>CONTACT</li>
            <li>PRIVACY</li>
            <li>COOKIE POLICY</li>
          </ul>
        </div>

        <div class="footer-links">
          <ul>
            <li>LEGAL NOTICES</li>
            <li>TERM ON USE</li>
            <li>BRAND PROTECTION</li>
            <li>TRANSFER WINDOW</li>
          </ul>
        </div>

        <div class="footer-social-news">
          <h4>Follow AC Milan!</h4>
          <div class="social-icons">
            <span class="icon facebook">f</span>
            <span class="icon twitter">t</span>
            <span class="icon insta">i</span>
            <span class="icon youtube">y</span>
            <br>
            <span class="icon gplus">g+</span>
            <span class="icon linkedin">in</span>
            <span class="icon weibo">w</span>
          </div>
          
          <h4>Newsletter AC Milan</h4>
          <button class="btn-register">REGISTER</button>
        </div>
      </div>
      <div class="footer-bottom">
          powered by <strong>VIVATICKET</strong>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const form = reactive({
  gender: 'M',
  firstName: '',
  lastName: '',
  birthDate: '',
  email: '',
  phone: '',
  docType: '', // Will default to placeholder in select
  docNumber: '',
  docEmitted: '',
  docExpire: '',
  authority: '',
  country: '',
  address: '',
  streetNumber: '',
  zipCode: '',
  homeSame: true, // Checkboxes checked in screenshot usually imply default or user action, setting defaults off to match unchecked boxes in screenshot 2
  shippingSame: true,
  contractAccepted: false
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap');

/* GLOBAL RESET & BASE */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.page-wrapper {
  font-family: 'Roboto', sans-serif;
  color: #333;
  background-color: #fff;
  width: 100%;
}

.container {
  max-width: 1140px;
  margin: 0 auto;
  padding: 0 15px;
}

/* HEADERS */
.main-header {
  text-align: center;
  padding: 20px 0;
  margin-bottom: 20px;
}

.main-header h1 {
  font-size: 28px;
  font-weight: 400;
  margin-bottom: 10px;
}

.main-header h2 {
  font-size: 18px;
  font-weight: 400;
  color: #000;
}

section h3 {
  text-align: center;
  font-size: 18px;
  font-weight: 400;
  color: #333;
  padding: 15px 0;
  margin-top: 20px;
  margin-bottom: 20px;
  background-color: #f9f9f9; /* Light grey bar background */
  border-top: 1px solid #e0e0e0;
  border-bottom: 1px solid #e0e0e0;
}

/* PHOTO SECTION SPECIFIC */
.photo-card-container {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.card-graphic {
  width: 400px;
  height: 250px;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 20px;
  display: flex;
  position: relative;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.barcode {
  writing-mode: vertical-rl;
  font-family: monospace;
  font-size: 24px;
  letter-spacing: 2px;
  margin-right: 15px;
}

.card-text {
  flex: 1;
  font-size: 8px;
  color: #777;
  align-self: flex-end;
  margin-bottom: 20px;
  margin-right: 10px;
}

.photo-placeholder {
  width: 100px;
  height: 120px;
  border: 2px solid #dd0000;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: #eee;
  position: absolute;
  top: 40px;
  right: 40px;
}

.photo-placeholder span {
  font-size: 10px;
  margin-bottom: 5px;
  text-align: center;
}

.silhouette {
  font-size: 40px;
  color: #aaa;
}

.photo-actions {
  text-align: center;
  margin-bottom: 10px;
}

.btn-choose {
  background: #fff;
  border: 1px solid #ccc;
  padding: 8px 20px;
  cursor: pointer;
  color: #555;
  font-size: 14px;
}

.photo-help {
  text-align: center;
  font-size: 12px;
  color: #333;
  cursor: pointer;
}

.info-icon {
  display: inline-block;
  width: 16px;
  height: 16px;
  background: #3c4d69;
  color: white;
  border-radius: 50%;
  text-align: center;
  line-height: 16px;
  font-style: normal;
  font-size: 11px;
  margin-right: 5px;
}

/* ALERTS */
.alert-warning {
  background-color: #fff3cd;
  color: #856404;
  padding: 12px 20px;
  margin-bottom: 25px;
  font-size: 14px;
  border-radius: 2px;
  display: flex;
  align-items: center;
}

.alert-icon {
  margin-right: 10px;
  font-size: 16px;
}

/* FORMS LAYOUT */
.form-row {
  display: flex;
  flex-wrap: wrap;
  margin: 0 -10px 15px -10px;
}

.form-group {
  padding: 0 10px;
  margin-bottom: 10px;
  display: flex;
  flex-direction: column;
}

/* Column sizing */
.col-small { width: 10%; min-width: 80px; }
.col-quarter { width: 25%; }
.col-large { width: 45%; }
.col-medium { width: 33.33%; }
.col-half { width: 50%; }
.col-wide { width: 60%; }
.col-full { width: 100%; }

/* INPUT STYLES */
label {
  font-weight: 700;
  font-size: 13px;
  margin-bottom: 5px;
  color: #000;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
input[type="date"] {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #ccc; /* Light grey border */
  background-color: #fff;
  font-size: 14px;
  border-radius: 0;
  height: 40px;
}

/* Focus state */
input:focus, select:focus {
  outline: none;
  border-color: #999;
}

/* Styling disabled/placeholder options */
select option[disabled] {
    color: #999;
}

/* Grey background for inputs in screenshot (Residence section looked like grey fills in some states, 
   but typically white is default. Following screenshot 3 exactly, fields are white, 
   but screenshot 2 shows light grey. Assuming focus/autofill styling or disabled. 
   I will use a very light grey for residence fields to match Screenshot 2) */
.section-address input {
    background-color: #eff0f2;
}

/* Small help text */
small {
  display: block;
  font-size: 11px;
  color: #333;
  margin-top: 4px;
}

/* Checkboxes */
.checkbox-group {
  margin-bottom: 10px;
}

.checkbox-container {
  display: flex;
  align-items: center;
  font-size: 13px;
  font-weight: 700;
  cursor: pointer;
  user-select: none;
}

.checkbox-container input {
  margin-right: 10px;
  width: 16px;
  height: 16px;
}

/* Contract Section */
.section-contract {
    border-top: none;
}

.contract-box {
  background-color: #f9f9f9; /* The specific grey bar for contract */
  padding: 20px;
  border-top: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}

.contract-box a {
  color: #007bff;
  text-decoration: none;
}

.contract-details {
  font-size: 12px;
  color: #555;
  margin-top: 5px;
  margin-left: 26px; /* Align with text start */
  font-weight: 400;
}

/* File pill */
.file-upload-preview {
    margin-top: -10px;
    margin-bottom: 20px;
    padding-left: 10px;
    text-align: right;
}
.file-pill {
    background: #f1f1f1;
    border: 1px solid #ccc;
    padding: 5px 15px;
    border-radius: 15px;
    font-size: 12px;
}

/* BUTTON NEXT */
.actions-footer {
    display: flex;
    justify-content: flex-end;
    margin: 20px 0 40px 0;
}
.btn-next {
    background-color: #c02925; /* Milan Red shade */
    color: white;
    border: none;
    padding: 10px 30px;
    font-size: 14px;
    font-weight: bold;
    cursor: pointer;
}

/* FOOTER */
.main-footer {
  background-color: #000;
  color: #fff;
  padding: 40px 0 10px 0;
  margin-top: 40px;
}

.footer-content {
  max-width: 1140px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  padding: 0 15px;
}

.footer-logo {
  flex: 1;
}
.acm-logo-placeholder {
    display: flex;
    align-items: center;
    gap: 10px;
}
.acm-text {
    font-size: 24px;
    font-weight: 300;
    letter-spacing: 2px;
}

.footer-links {
  flex: 1;
  font-size: 11px;
  line-height: 2;
}

.footer-links ul {
  list-style: none;
}

.footer-links li {
  font-weight: 700;
  cursor: pointer;
}

.footer-social-news {
  flex: 1.5;
}

.footer-social-news h4 {
  font-size: 14px;
  margin-bottom: 10px;
  font-weight: 500;
}

.social-icons {
    margin-bottom: 20px;
}

.icon {
  display: inline-block;
  width: 24px;
  height: 24px;
  background: #c02925;
  margin-right: 5px;
  margin-bottom: 5px;
  text-align: center;
  line-height: 24px;
  font-size: 12px;
  cursor: pointer;
}

.btn-register {
  background-color: #c02925;
  color: white;
  border: none;
  padding: 10px 20px;
  width: 100%;
  max-width: 200px;
  font-weight: bold;
  cursor: pointer;
}

.footer-bottom {
    text-align: right;
    font-size: 10px;
    padding: 20px 1140px 0 0; /* Align roughly container */
    margin: 20px auto 0 auto;
    width: 100%;
    max-width: 1140px;
}

/* Responsive fixes */
@media (max-width: 768px) {
  .col-small, .col-large, .col-quarter, .col-medium, .col-half, .col-wide {
    width: 100%;
  }
  .footer-content {
      flex-direction: column;
      gap: 20px;
  }
}
</style>