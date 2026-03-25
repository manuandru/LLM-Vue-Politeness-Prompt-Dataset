<template>
  <div class="ac-milan-container">
    <div class="main-content">
      
      <div class="header-section">
        <h1 class="page-title">New Supporter Card</h1>
        <h2 class="page-subtitle">Owner</h2>
      </div>

      <div class="section-separator"></div>

      <div class="section-box">
        <div class="section-header">Photo</div>
        <div class="section-body photo-body">
          <div class="card-preview">
            <div class="barcode">
              <div v-for="n in 25" :key="n" class="bar" :style="{ height: Math.random() * 100 + '%', width: Math.random() * 3 + 'px' }"></div>
            </div>
            <div class="card-text">
              Proin nec mi vel odio condimentum dictum. Donec eget dui lorem. Sed imperdiet non dui ac finibus. Proin eu tortor nisl. Integer pretium augue interdum nunc venenatis dapibus. Vestibulum lacinia mauris ipsum, nec feugiat lacus auctor sed. Fusce eu erat in ligula suscipit pulvinar id at felis.
            </div>
            <div class="photo-frame">
              <div class="photo-placeholder">
                <span>personal<br>photo</span>
                <svg viewBox="0 0 24 24" class="user-icon"><path fill="#ccc" d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/></svg>
              </div>
            </div>
          </div>
          
          <button class="btn-choose-image">Choose image</button>
          
          <div class="info-link">
            <span class="info-icon">i</span>
            HOW SHOULD MY PHOTO LOOK LIKE?
          </div>
        </div>
      </div>

      <div class="section-separator"></div>

      <div class="section-box">
        <div class="section-header">Anagraphic data</div>
        <div class="section-body">
          <div class="alert-warning">
            <span class="warning-icon">⚠️</span>
            please make sure your personal data is accurate: no changes can be made once the purchase has been completed.
          </div>

          <div class="row">
            <div class="col-sm-2">
              <label>Gender<span class="required">*</span></label>
              <div class="select-wrapper">
                <select v-model="form.gender">
                  <option value="M">M</option>
                  <option value="F">F</option>
                </select>
                <span class="arrow">∨</span>
              </div>
            </div>
            <div class="col-grow">
              <label>First name<span class="required">*</span></label>
              <input type="text" v-model="form.firstName" />
            </div>
            <div class="col-grow">
              <label>Last name<span class="required">*</span></label>
              <input type="text" v-model="form.lastName" />
            </div>
          </div>

          <div class="row">
            <div class="col-sm-4">
              <label>Birth date<span class="required">*</span></label>
              <div class="date-wrapper">
                <input type="text" v-model="form.birthDate" placeholder="" />
                <span class="calendar-icon">📅</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="section-separator"></div>

      <div class="section-box">
        <div class="section-header">Contact</div>
        <div class="section-body">
          <div class="row">
            <div class="col-half">
              <label>Email<span class="required">*</span></label>
              <input type="email" v-model="form.email" />
              <small class="helper-text">*all information regarding the purchase of the CRN card will be sent here</small>
            </div>
            <div class="col-half">
              <label>Phone (mobile)<span class="required">*</span></label>
              <input type="tel" v-model="form.phone" />
              <small class="helper-text">*this number will be supplied to the courier for delivery.</small>
            </div>
          </div>
        </div>
      </div>

      <div class="section-separator"></div>

      <div class="section-box">
        <div class="section-header">Personal ID Data</div>
        <div class="section-body">
          <div class="alert-warning">
            <span class="info-circle-icon">ℹ️</span>
            please provide a copy of the id matching the information you are going to upload on the following page
          </div>

          <div class="row">
            <div class="col-sm-3">
              <label>Document Type<span class="required">*</span></label>
              <div class="select-wrapper">
                <select v-model="form.docType">
                  <option>Choose an item</option>
                  <option>ID Card</option>
                  <option>Passport</option>
                </select>
                <span class="arrow">∨</span>
              </div>
            </div>
            <div class="col-sm-3">
              <label>Document Number<span class="required">*</span></label>
              <input type="text" v-model="form.docNumber" />
            </div>
            <div class="col-sm-3">
              <label>Document date emitted<span class="required">*</span></label>
              <div class="date-wrapper">
                <input type="text" />
                <span class="calendar-icon">📅</span>
              </div>
            </div>
            <div class="col-sm-3">
              <label>Document date expire<span class="required">*</span></label>
              <div class="date-wrapper">
                <input type="text" />
                <span class="calendar-icon">📅</span>
              </div>
              <div class="file-pill">
                PCD_Theory_Diego.pdf
              </div>
            </div>
          </div>

          <div class="row">
            <div class="col-sm-3">
              <label>Authority<span class="required">*</span></label>
              <div class="select-wrapper">
                <select v-model="form.authority">
                  <option>Choose an item</option>
                </select>
                <span class="arrow">∨</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="section-separator"></div>

      <div class="section-box">
        <div class="section-header">Residence address</div>
        <div class="section-body">
          <div class="row">
            <div class="col-sm-4">
              <label>Country<span class="required">*</span></label>
              <input type="text" v-model="form.country" />
            </div>
          </div>
          
          <div class="row address-row">
            <div class="col-address">
              <label>Address<span class="required">*</span></label>
              <input type="text" v-model="form.address" class="input-bg" />
            </div>
            <div class="col-street-num">
              <label>Street Number<span class="required">*</span></label>
              <input type="text" v-model="form.streetNum" class="input-bg" />
            </div>
            <div class="col-zip">
              <label>Zip Code<span class="required">*</span></label>
              <input type="text" v-model="form.zip" class="input-bg" />
            </div>
          </div>

          <div class="checkbox-group">
            <div class="custom-checkbox">
              <div class="box checked"></div>
              <span>Home address is the same as the residence address</span>
            </div>
            <div class="custom-checkbox">
              <div class="box checked"></div>
              <span>Shipping address is the same as the residence address</span>
            </div>
          </div>
        </div>
      </div>

      <div class="section-separator"></div>

      <div class="section-box">
        <div class="section-header">CRN Card contract</div>
        <div class="section-body contract-body">
          <div class="custom-checkbox">
            <input type="checkbox" id="contract" />
            <label for="contract">
              I confirm that I have read the <a href="#">"CRN CARD" contract</a>.
            </label>
          </div>
          <p class="contract-text">
            This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.
          </p>
        </div>
      </div>

      <div class="action-bar">
        <button class="btn-next">NEXT</button>
      </div>

    </div>
    
    <footer class="footer">
      <div class="footer-content">
        <div class="footer-logo">
           <svg viewBox="0 0 100 130" class="milan-logo">
             <path fill="#d32029" d="M50 0 C22 0 0 22 0 50 L0 80 C0 110 50 130 50 130 C50 130 100 110 100 80 L100 50 C100 22 78 0 50 0 Z" />
             <rect x="25" y="25" width="50" height="80" fill="black" />
             <rect x="28" y="25" width="6" height="80" fill="#d32029" />
             <rect x="42" y="25" width="6" height="80" fill="#d32029" />
             <rect x="56" y="25" width="6" height="80" fill="#d32029" />
             <text x="50" y="70" fill="white" font-family="serif" font-size="12" text-anchor="middle">AC MILAN</text>
           </svg>
           <span class="logo-text">AC MILAN</span>
        </div>
        <div class="footer-links">
          <div class="link-col">
            <a href="#">PARTNERS</a>
            <a href="#">CONTACT</a>
            <a href="#">PRIVACY</a>
            <a href="#">COOKIE POLICY</a>
          </div>
          <div class="link-col">
            <a href="#">LEGAL NOTICES</a>
            <a href="#">TERM ON USE</a>
            <a href="#">BRAND PROTECTION</a>
            <a href="#">TRANSFER WINDOW</a>
          </div>
        </div>
        <div class="footer-social">
          <h4>Follow AC Milan!</h4>
          <div class="social-icons">
             <div class="sq-icon fb">f</div>
             <div class="sq-icon tw"></div>
             <div class="sq-icon ig"></div>
             <div class="sq-icon yt"></div>
          </div>
          <div class="social-icons row-2">
            <div class="sq-icon gp">G+</div>
             <div class="sq-icon li">in</div>
             <div class="sq-icon wb"></div>
          </div>
        </div>
        <div class="footer-newsletter">
          <h4>Newsletter AC Milan</h4>
          <button class="btn-register">REGISTER</button>
        </div>
      </div>
      <div class="footer-bottom">
        <div class="copyright">
          <p>Copyright © 2016 ACMilan.com</p>
          <p>All rights reserved. Do not duplicate or redistribute in any form.</p>
          <p>VAT number: 01073200154</p>
          <p>Licenza SIAE 5330/I/5051</p>
        </div>
        <div class="vivaticket">powered by <strong>VIVATICKET</strong></div>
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
  docType: 'Choose an item',
  docNumber: '',
  authority: 'Choose an item',
  country: '',
  address: '',
  streetNum: '',
  zip: '',
});
</script>

<style scoped>
/* Global & Reset 
  Using Font Family approximation 
*/
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif:wght@400;700&display=swap');

* {
  box-sizing: border-box;
}

.ac-milan-container {
  background-color: #ffffff;
  color: #333;
  font-family: 'Roboto', sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-content {
  max-width: 1140px;
  width: 100%;
  margin: 0 auto;
  padding: 20px 15px;
  flex: 1;
}

/* Header */
.header-section {
  text-align: center;
  margin-bottom: 30px;
}

.page-title {
  font-family: 'Noto Serif', serif;
  font-size: 32px;
  margin: 0 0 10px;
  font-weight: 400;
  color: #000;
}

.page-subtitle {
  font-family: 'Noto Serif', serif;
  font-size: 20px;
  margin: 0;
  font-weight: 400;
  color: #000;
}

.section-separator {
  border-bottom: 1px solid #e5e5e5;
  margin: 30px 0;
  display: none; /* Hidden visually in screens but structure implies spacing */
}

/* Section Boxes */
.section-box {
  margin-bottom: 30px;
  border-top: 1px solid #e5e5e5;
}

.section-header {
  background-color: #f6f6f6;
  padding: 15px;
  text-align: center;
  font-family: 'Noto Serif', serif;
  font-size: 18px;
  color: #333;
  border-bottom: 1px solid #e5e5e5;
}

.section-body {
  padding: 20px 0;
}

/* Photo Section Specifics */
.photo-body {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.card-preview {
  width: 320px;
  height: 200px;
  border: 1px solid #ccc;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
  margin-bottom: 20px;
  position: relative;
  background: white;
  padding: 15px;
  display: flex;
  justify-content: space-between;
}

.barcode {
  width: 40px;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  overflow: hidden;
}

.barcode .bar {
  background: black;
  margin-bottom: 2px;
}

.card-text {
  flex: 1;
  font-size: 5px;
  color: #666;
  margin: 0 10px;
  padding-top: 100px; /* Push text down */
  line-height: 1.2;
  text-align: justify;
}

.photo-frame {
  width: 70px;
  height: 85px;
  border: 2px solid #a00;
  position: absolute;
  top: 40px;
  right: 40px;
  background: #eee;
}

.photo-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: #fff;
}

.photo-placeholder span {
  font-family: serif;
  font-size: 10px;
  text-align: center;
  color: #333;
  line-height: 1;
  margin-bottom: 5px;
}

.user-icon {
  width: 40px;
  height: 40px;
}

.btn-choose-image {
  background: white;
  border: 1px solid #ccc;
  padding: 8px 15px;
  color: #333;
  font-size: 14px;
  margin-bottom: 15px;
  cursor: pointer;
}

.info-link {
  color: #337ab7;
  font-size: 13px;
  display: flex;
  align-items: center;
  cursor: pointer;
}

.info-icon {
  background: #337ab7;
  color: white;
  border-radius: 50%;
  width: 16px;
  height: 16px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-family: serif;
  margin-right: 5px;
}

/* Warnings */
.alert-warning {
  background-color: #fff8d5;
  color: #8a6d3b;
  border: 1px solid #faebcc;
  padding: 15px;
  border-radius: 4px;
  margin-bottom: 20px;
  font-size: 14px;
  display: flex;
  align-items: center;
}

.warning-icon {
  margin-right: 10px;
  font-weight: bold;
}

.info-circle-icon {
  margin-right: 10px;
  font-weight: bold;
  background: #8a6d3b;
  color: white;
  border-radius: 50%;
  width: 18px;
  height: 18px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
}

/* Form Layout */
.row {
  display: flex;
  flex-wrap: wrap;
  margin-left: -15px;
  margin-right: -15px;
  margin-bottom: 15px;
}

.col-sm-2 { width: 16.66%; padding: 0 15px; }
.col-sm-3 { width: 25%; padding: 0 15px; }
.col-sm-4 { width: 33.33%; padding: 0 15px; }
.col-grow { flex: 1; padding: 0 15px; }
.col-half { width: 50%; padding: 0 15px; }

/* Address Specific Cols */
.address-row { display: flex; }
.col-address { width: 60%; padding: 0 15px; }
.col-street-num { width: 20%; padding: 0 15px; }
.col-zip { width: 20%; padding: 0 15px; }

label {
  display: block;
  margin-bottom: 5px;
  font-weight: 700;
  font-size: 14px;
}

.required {
  color: black; 
  /* Usually red, but screenshot shows black asterisk next to bold text */
  margin-left: 2px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select {
  display: block;
  width: 100%;
  height: 34px;
  padding: 6px 12px;
  font-size: 14px;
  line-height: 1.42857143;
  color: #555;
  background-color: #fff;
  border: 1px solid #ccc;
  border-radius: 0; /* Bootstrap 3 style */
  box-shadow: inset 0 1px 1px rgba(0,0,0,.075);
  transition: border-color ease-in-out .15s,box-shadow ease-in-out .15s;
}

.input-bg {
  background-color: #eee; /* From Address screenshot */
}

.helper-text {
  display: block;
  margin-top: 5px;
  color: #333;
  font-size: 12px;
}

/* Custom Dropdown Arrow */
.select-wrapper {
  position: relative;
}
.select-wrapper select {
  appearance: none;
  -webkit-appearance: none;
}
.select-wrapper .arrow {
  position: absolute;
  right: 10px;
  top: 8px;
  color: #d32029; /* Red arrow from screenshots */
  pointer-events: none;
  font-size: 12px;
  transform: scaleX(1.5);
}

/* Custom Date Picker */
.date-wrapper {
  position: relative;
}
.calendar-icon {
  position: absolute;
  right: 10px;
  top: 6px;
  color: #a04040; /* Dark reddish brown icon color */
  pointer-events: none;
}

/* File Tag Simulation */
.file-pill {
  background: #f0f0f0;
  border: 1px solid #ccc;
  border-radius: 15px;
  padding: 5px 15px;
  font-size: 13px;
  display: inline-block;
  margin-top: 5px;
  color: #333;
  position: absolute; /* positioning relative to the container */
  bottom: -35px;
  right: 15px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

/* Checkboxes */
.checkbox-group {
  margin-top: 20px;
  padding: 0 15px;
}

.custom-checkbox {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
  font-weight: 700;
  font-size: 13px;
}

.custom-checkbox .box {
  width: 12px;
  height: 12px;
  background-color: #a39161; /* Gold/Brown color */
  margin-right: 10px;
  display: inline-block;
  border: 1px solid #8e7d52;
}
.custom-checkbox .box.checked {
  position: relative;
}
.custom-checkbox .box.checked::after {
  content: '';
  position: absolute;
  width: 6px;
  height: 6px;
  background: white;
  top: 2px;
  left: 2px;
}

/* Contract Section */
.contract-body {
  text-align: left;
  padding-left: 15px;
}
.contract-body a {
  color: #337ab7;
  text-decoration: none;
  font-weight: bold;
}
.contract-text {
  font-size: 12px;
  color: #333;
  margin-top: 5px;
  padding-left: 25px; /* Indent under checkbox */
}

/* Next Button */
.action-bar {
  text-align: right;
  margin-top: 20px;
  padding-bottom: 40px;
}
.btn-next {
  background-color: #cc0000; /* Milan Red */
  color: white;
  border: none;
  padding: 10px 25px;
  font-size: 14px;
  cursor: pointer;
  text-transform: uppercase;
}

/* Footer */
.footer {
  background-color: #000;
  color: white;
  padding: 40px 0 10px;
  margin-top: auto;
}

.footer-content {
  max-width: 1140px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  padding: 0 15px;
}

.footer-logo {
  display: flex;
  align-items: center;
  width: 20%;
}
.milan-logo {
  height: 80px;
  margin-right: 15px;
}
.logo-text {
  font-family: 'Noto Serif', serif;
  font-size: 24px;
  letter-spacing: 2px;
}

.footer-links {
  display: flex;
  width: 30%;
  font-size: 12px;
}
.link-col {
  display: flex;
  flex-direction: column;
  margin-right: 30px;
}
.link-col a {
  color: white;
  text-decoration: none;
  margin-bottom: 8px;
  font-weight: bold;
}

.footer-social h4,
.footer-newsletter h4 {
  font-size: 14px;
  margin-bottom: 15px;
  font-weight: bold;
}

.social-icons {
  display: flex;
  gap: 5px;
  margin-bottom: 5px;
}
.sq-icon {
  width: 30px;
  height: 30px;
  background: #d32029;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  font-weight: bold;
}
.fb { background: #b03030; } /* visual approximation */

.footer-newsletter .btn-register {
  background-color: #cc0000;
  color: white;
  border: none;
  padding: 8px 30px;
  font-weight: bold;
  font-size: 12px;
}

.footer-bottom {
  max-width: 1140px;
  margin: 30px auto 0;
  padding: 20px 15px 0;
  border-top: 1px solid #333;
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  color: #999;
  font-size: 11px;
}

.vivaticket {
  color: white;
}

@media (max-width: 768px) {
  .row { flex-direction: column; }
  .col-sm-2, .col-sm-3, .col-sm-4, .col-half, .col-address, .col-street-num, .col-zip { width: 100%; }
  .footer-content { flex-direction: column; }
  .footer-logo, .footer-links, .footer-social, .footer-newsletter { width: 100%; margin-bottom: 20px; }
  .card-preview { transform: scale(0.9); }
}
</style>