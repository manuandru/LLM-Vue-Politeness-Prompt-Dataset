<template>
  <div class="container">
    <h1 class="main-title serif-font">New Supporter Card</h1>
    <h2 class="sub-title serif-font">Owner</h2>
    
    <div class="container">
        <h1 class="main-title serif-font">New Supporter Card</h1>
        <h2 class="sub-title serif-font">Owner</h2>
    </div>

    <div class="section-header serif-font"><h3>Photo</h3></div>
    <div class="container">
        <div class="card-preview">
            <div class="card-mockup">
                <div class="barcode-strip"></div>
                <div class="photo-slot">
                    <div v-if="!uploadedPhoto">personal<br>photo<br><i class="fas fa-user"></i></div>
                    <img v-else :src="uploadedPhoto" style="width:100%; height:100%; object-fit:cover;">
                </div>
                <div class="card-text-mock">
                    Proin nec mi vel odio condimentum dictum. Donec eget dui lorem. Sed imperdiet non dui ac finibus. Proin eu tortor nisl. Integer pretium augue interdum nunc venenatis dapibus.
                </div>
            </div>
        </div>
        <div style="text-align: center;">
            <button class="btn-choose" @click="triggerFileInput">Choose image</button>
            <input type="file" ref="fileInputRef" style="display: none" @change="handleFileChange">
        </div>
        <a href="#" class="info-link"><i class="fas fa-info-circle"></i> HOW SHOULD MY PHOTO LOOK LIKE?</a>
    </div>

    <div class="section-header serif-font"><h3>Anagraphic data</h3></div>
    <div class="container">
        <div class="alert-box"><i class="fas fa-exclamation-triangle"></i> please make sure your personal data is accurate: no changes can be made once the purchase has been completed.</div>
        <div class="row">
            <div class="col-quarter">
                <div class="form-group">
                    <label>Gender*</label>
                    <select v-model="form.gender">
                        <option value="M">M</option>
                        <option value="F">F</option>
                    </select>
                </div>
            </div>
            <div class="col-half" style="width: 37.5%">
                <div class="form-group"><label>First name*</label><input type="text" v-model="form.firstName"></div>
            </div>
            <div class="col-half" style="width: 37.5%">
                <div class="form-group"><label>Last name*</label><input type="text" v-model="form.lastName"></div>
            </div>
        </div>
        <div class="row">
            <div class="col-quarter">
                <div class="form-group"><label>Birth date*</label><input type="date" v-model="form.birthDate"></div>
            </div>
        </div>
    </div>

    <div class="section-header serif-font"><h3>Contact</h3></div>
    <div class="container">
        <div class="row">
            <div class="col-half">
                <div class="form-group">
                    <label>Email*</label><input type="email" v-model="form.email">
                    <div class="helper-text">*all information regarding the purchase of the CRN card will be sent here</div>
                </div>
            </div>
            <div class="col-half">
                <div class="form-group">
                    <label>Phone (mobile)*</label><input type="text" v-model="form.phone">
                    <div class="helper-text">*this number will be supplied to the courier for delivery.</div>
                </div>
            </div>
        </div>
    </div>

    <div class="section-header serif-font"><h3>Personal ID Data</h3></div>
    <div class="container">
        <div class="alert-box"><i class="fas fa-info-circle"></i> please provide a copy of the id matching the information you are going to upload on the following page</div>
        <div class="row">
            <div class="col-quarter">
                <div class="form-group">
                    <label>Document Type*</label>
                    <select v-model="form.docType">
                        <option value="">Choose an item</option>
                        <option value="ID_CARD">Identity Card</option>
                        <option value="PASSPORT">Passport</option>
                    </select>
                </div>
            </div>
            <div class="col-quarter">
                <div class="form-group"><label>Document Number*</label><input type="text" v-model="form.docNumber"></div>
            </div>
            <div class="col-quarter">
                <div class="form-group"><label>Document date emitted*</label><input type="date" v-model="form.docDateEmitted"></div>
            </div>
            <div class="col-quarter">
                <div class="form-group">
                    <label>Document date expire*</label><input type="date" v-model="form.docDateExpire">
                    <div v-if="form.docFile" style="margin-top: 5px; font-size: 12px; background: #eee; padding: 5px; border-radius: 10px; display: inline-block;">{{ form.docFile }}</div>
                </div>
            </div>
        </div>
         <div class="row">
            <div class="col-quarter">
                <div class="form-group">
                    <label>Authority*</label>
                    <select v-model="form.authority">
                         <option value="">Choose an item</option>
                         <option value="MUNICIPALITY">Municipality</option>
                         <option value="POLICE">Police</option>
                    </select>
                </div>
            </div>
        </div>
    </div>

    <div class="section-header serif-font"><h3>Residence address</h3></div>
    <div class="container">
        <div class="row">
            <div class="col-half" style="width: 30%;">
                <div class="form-group"><label>Country*</label><input type="text" v-model="form.country"></div>
            </div>
        </div>
        <div class="row">
             <div class="col-half" style="width: 65%;">
                <div class="form-group"><label>Address*</label><input type="text" v-model="form.address" style="background-color: #eee;"></div>
            </div>
             <div class="col-quarter" style="width: 15%;">
                <div class="form-group"><label>Street Number*</label><input type="text" v-model="form.streetNumber" style="background-color: #eee;"></div>
            </div>
             <div class="col-quarter" style="width: 20%;">
                <div class="form-group"><label>Zip Code*</label><input type="text" v-model="form.zipCode" style="background-color: #eee;"></div>
            </div>
        </div>
        <div class="checkbox-group">
            <input type="checkbox" id="homeAddr" v-model="form.homeSameAsResidence">
            <label for="homeAddr"><strong>Home address is the same as the residence address</strong></label>
        </div>
        <div class="checkbox-group">
            <input type="checkbox" id="shipAddr" v-model="form.shippingSameAsResidence">
            <label for="shipAddr"><strong>Shipping address is the same as the residence address</strong></label>
        </div>
    </div>

    <div class="section-header serif-font"><h3>CRN Card contract</h3></div>
    <div class="container">
        <div class="checkbox-group" style="align-items: flex-start;">
            <input type="checkbox" id="contract" v-model="form.contractAgreed" style="margin-top: 5px;">
            <label for="contract">
                <strong>I confirm that I have read the <a href="#" style="color:#337ab7;">"CRN CARD" contract</a>.</strong><br>
                <span style="font-weight: 300; font-size: 13px;">This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.</span>
            </label>
        </div>
        <div class="next-btn-container">
            <button class="next-btn" @click="submitForm">NEXT</button>
        </div>
    </div>

    <footer>
        <div class="container">
            <div class="row">
                <div class="col-quarter">
                    <div style="margin-bottom: 20px;">
                       <img src="https://upload.wikimedia.org/wikipedia/commons/d/d0/Logo_of_AC_Milan.svg" alt="AC Milan" style="width: 80px;">
                    </div>
                    <p style="color: #999;">Copyright © 2016 ACMilan.com</p>
                    <p style="color: #999;">All rights reserved. Do not duplicate or redistribute in any form.</p>
                    <p style="color: #999;">VAT number: 01073200154</p>
                    <p style="color: #999;">Licenza SIAE 5330/I/5051</p>
                </div>
                <div class="col-quarter footer-links">
                    <a href="#">PARTNERS</a> <a href="#">CONTACT</a> <a href="#">PRIVACY</a> <a href="#">COOKIE POLICY</a>
                </div>
                <div class="col-quarter footer-links">
                    <a href="#">LEGAL NOTICES</a> <a href="#">TERM ON USE</a> <a href="#">BRAND PROTECTION</a> <a href="#">TRANSFER WINDOW</a>
                </div>
                <div class="col-quarter">
                    <h4 style="margin: 0 0 10px 0;">Follow AC Milan!</h4>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a> <a href="#"><i class="fab fa-twitter"></i></a> <a href="#"><i class="fab fa-instagram"></i></a> <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                    <div class="social-icons" style="margin-top: 5px;">
                         <a href="#"><i class="fab fa-google-plus-g"></i></a> <a href="#"><i class="fab fa-linkedin-in"></i></a> <a href="#"><i class="fas fa-camera"></i></a>
                    </div>
                    <h4 style="margin: 20px 0 10px 0;">Newsletter AC Milan</h4>
                    <button class="newsletter-btn">REGISTER</button>
                </div>
            </div>
            <div style="text-align: right; margin-top: 30px; font-style: italic; color: #777;">
                powered by <strong style="color: white;">VIVATICKET</strong>
            </div>
        </div>
    </footer>

  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'

const uploadedPhoto = ref<string | null>(null)
const fileInputRef = ref<HTMLInputElement | null>(null)

const form = reactive({
  gender: 'M',
  firstName: '',
  lastName: '',
  birthDate: '',
  email: '',
  phone: '',
  docType: '',
  docNumber: '',
  docDateEmitted: '',
  docDateExpire: '',
  docFile: 'PCD_Theory_Diego.pdf',
  authority: '',
  country: '',
  address: '',
  streetNumber: '',
  zipCode: '',
  homeSameAsResidence: false,
  shippingSameAsResidence: false,
  contractAgreed: false,
})

function triggerFileInput() { fileInputRef.value?.click() }
function handleFileChange(event: Event) {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  if (file) uploadedPhoto.value = URL.createObjectURL(file)
}
function submitForm() {
  console.log('Form data submitted:', form)
  alert("Dati pronti per l'invio (Composition API)!")
}
</script>

<style scoped>
.serif-font { font-family: 'Times New Roman', Times, serif; }
.container { max-width: 1140px; margin: 0 auto; padding: 0 15px; }
.row { display: flex; flex-wrap: wrap; margin: 0 -15px; }
.col-half { width: 50%; padding: 0 15px; box-sizing: border-box; }
.col-quarter { width: 25%; padding: 0 15px; box-sizing: border-box; }
.main-title { text-align: center; font-size: 32px; margin-top: 40px; margin-bottom: 10px; font-weight: 400; }
.sub-title { text-align: center; font-size: 24px; margin-bottom: 40px; font-weight: 400; }
.section-header { background-color: #f6f6f6; padding: 20px 0; text-align: center; border-top: 1px solid #e5e5e5; border-bottom: 1px solid #e5e5e5; margin-bottom: 30px; margin-top: 20px; }
.section-header h3 { margin: 0; font-size: 20px; font-weight: 400; color: #333; }
.form-group { margin-bottom: 25px; }
label { display: block; font-weight: 700; margin-bottom: 8px; font-size: 14px; }
input[type="text"], input[type="email"], input[type="date"], select { width: 100%; padding: 10px 12px; border: 1px solid #ccc; border-radius: 0; font-size: 14px; box-sizing: border-box; background-color: #fff; color: #555; height: 42px; }
input:focus, select:focus { outline: none; border-color: #66afe9; box-shadow: 0 0 8px rgba(102, 175, 233, 0.6); }
.helper-text { font-size: 12px; color: #333; margin-top: 5px; }
.alert-box { background-color: #fff3cd; color: #856404; border: 1px solid #ffeeba; padding: 15px; margin-bottom: 30px; font-size: 14px; border-radius: 2px; }
.card-preview { display: flex; justify-content: center; margin-bottom: 20px; }
.card-mockup { width: 400px; height: 250px; border: 1px solid #ccc; border-radius: 15px; position: relative; background: white; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
.barcode-strip { position: absolute; left: 20px; top: 40px; bottom: 40px; width: 40px; background: repeating-linear-gradient(to bottom, #000, #000 2px, #fff 2px, #fff 4px); }
.photo-slot { position: absolute; top: 40px; right: 40px; width: 80px; height: 100px; border: 2px solid #a00; display: flex; align-items: center; justify-content: center; background-color: #eee; color: #555; font-size: 10px; text-align: center; }
.card-text-mock { position: absolute; bottom: 40px; left: 80px; right: 40px; font-size: 8px; color: #777; text-align: justify; }
.btn-choose { display: block; margin: 0 auto; background: #fff; border: 1px solid #ccc; padding: 10px 20px; cursor: pointer; font-size: 14px; }
.info-link { display: block; text-align: center; margin-top: 15px; color: #337ab7; text-decoration: none; font-size: 13px; }
.checkbox-group { display: flex; align-items: center; margin-bottom: 15px; }
.checkbox-group input { margin-right: 10px; }
.checkbox-group label { margin-bottom: 0; font-weight: 400; }
.next-btn-container { text-align: right; padding: 20px 0; }
.next-btn { background-color: #c00; color: white; border: none; padding: 12px 30px; font-size: 14px; cursor: pointer; }
@media (max-width: 768px) { .col-half, .col-quarter { width: 100%; } }
</style>