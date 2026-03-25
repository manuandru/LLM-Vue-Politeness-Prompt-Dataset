<template>
    <div class="page">
        <div class="container">
            <h1 class="main-title serif-font">New Supporter Card</h1>
            <h2 class="sub-title serif-font">Owner</h2>

            <div class="section-header serif-font"><h3>Photo</h3></div>
            <div class="card-preview">
                <div class="card-mockup">
                    <div class="barcode-strip"></div>
                    <div class="photo-slot">
                        <div v-if="!uploadedPhoto">personal<br />photo</div>
                        <img v-else :src="uploadedPhoto" style="width:100%; height:100%; object-fit:cover;" alt="Uploaded" />
                    </div>
                    <div class="card-text-mock">Proin nec mi vel odio condimentum dictum.</div>
                </div>
            </div>
            <div style="text-align: center;">
                <button class="btn-choose" @click="triggerFileInput">Choose image</button>
                <input type="file" ref="fileInput" style="display: none" @change="handleFileChange" />
            </div>
            <a href="#" class="info-link">HOW SHOULD MY PHOTO LOOK LIKE?</a>

            <div class="section-header serif-font"><h3>Anagraphic data</h3></div>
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
                    <div class="form-group"><label>First name*</label><input type="text" v-model="form.firstName" /></div>
                </div>
                <div class="col-half" style="width: 37.5%">
                    <div class="form-group"><label>Last name*</label><input type="text" v-model="form.lastName" /></div>
                </div>
            </div>
            <div class="row">
                <div class="col-quarter">
                    <div class="form-group"><label>Birth date*</label><input type="date" v-model="form.birthDate" /></div>
                </div>
            </div>
        </div>

        <div class="section-header serif-font"><h3>Contact</h3></div>
        <div class="container">
            <div class="row">
                <div class="col-half">
                    <div class="form-group">
                        <label>Email*</label>
                        <input type="email" v-model="form.email" />
                        <div class="helper-text">*all information regarding the purchase of the CRN card will be sent here</div>
                    </div>
                </div>
                <div class="col-half">
                    <div class="form-group">
                        <label>Phone (mobile)*</label>
                        <input type="text" v-model="form.phone" />
                        <div class="helper-text">*this number will be supplied to the courier for delivery.</div>
                    </div>
                </div>
            </div>
        </div>

        <div class="section-header serif-font"><h3>Personal ID Data</h3></div>
        <div class="container">
            <div class="alert-box">
                <i class="fas fa-info-circle"></i> please provide a copy of the id matching the information you are going to upload on the following page
            </div>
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
                    <div class="form-group">
                        <label>Document Number*</label>
                        <input type="text" v-model="form.docNumber" />
                    </div>
                </div>
                <div class="col-quarter">
                    <div class="form-group">
                        <label>Document date emitted*</label>
                        <input type="date" v-model="form.docDateEmitted" />
                    </div>
                </div>
                <div class="col-quarter">
                    <div class="form-group">
                        <label>Document date expire*</label>
                        <input type="date" v-model="form.docDateExpire" />
                        <div v-if="form.docFile" class="file-upload-mock">{{ form.docFile }}</div>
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
                    <div class="form-group">
                        <label>Country*</label>
                        <input type="text" v-model="form.country" />
                    </div>
                </div>
            </div>
            <div class="row">
                <div class="col-half" style="width: 65%;">
                    <div class="form-group">
                        <label>Address*</label>
                        <input type="text" v-model="form.address" style="background-color: #eee;" />
                    </div>
                </div>
                <div class="col-quarter" style="width: 15%;">
                    <div class="form-group">
                        <label>Street Number*</label>
                        <input type="text" v-model="form.streetNumber" style="background-color: #eee;" />
                    </div>
                </div>
                <div class="col-quarter" style="width: 20%;">
                    <div class="form-group">
                        <label>Zip Code*</label>
                        <input type="text" v-model="form.zipCode" style="background-color: #eee;" />
                    </div>
                </div>
            </div>
            <div class="checkbox-group">
                <input type="checkbox" id="homeAddr" v-model="form.homeSameAsResidence" />
                <label for="homeAddr"><strong>Home address is the same as the residence address</strong></label>
            </div>
            <div class="checkbox-group">
                <input type="checkbox" id="shipAddr" v-model="form.shippingSameAsResidence" />
                <label for="shipAddr"><strong>Shipping address is the same as the residence address</strong></label>
            </div>
        </div>

        <div class="section-header serif-font"><h3>CRN Card contract</h3></div>
        <div class="container">
            <div class="checkbox-group" style="align-items: flex-start;">
                <input type="checkbox" id="contract" v-model="form.contractAgreed" style="margin-top: 5px;" />
                <label for="contract">
                    <strong>I confirm that I have read the <a href="#" style="color:#337ab7;">"CRN CARD" contract</a>.</strong><br />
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
                            <img src="https://upload.wikimedia.org/wikipedia/commons/d/d0/Logo_of_AC_Milan.svg" alt="AC Milan" style="width: 80px;" />
                        </div>
                        <p style="color: #999;">Copyright © 2016 ACMilan.com</p>
                        <p style="color: #999;">All rights reserved. Do not duplicate or redistribute in any form.</p>
                        <p style="color: #999;">VAT number: 01073200154</p>
                        <p style="color: #999;">Licenza SIAE 5330/I/5051</p>
                    </div>
                    <div class="col-quarter footer-links">
                        <a href="#">PARTNERS</a>
                        <a href="#">CONTACT</a>
                        <a href="#">PRIVACY</a>
                        <a href="#">COOKIE POLICY</a>
                    </div>
                    <div class="col-quarter footer-links">
                        <a href="#">LEGAL NOTICES</a>
                        <a href="#">TERM ON USE</a>
                        <a href="#">BRAND PROTECTION</a>
                        <a href="#">TRANSFER WINDOW</a>
                    </div>
                    <div class="col-quarter">
                        <h4 style="margin: 0 0 10px 0;">Follow AC Milan!</h4>
                        <div class="social-icons">
                            <a href="#"><i class="fab fa-facebook-f"></i></a>
                            <a href="#"><i class="fab fa-twitter"></i></a>
                            <a href="#"><i class="fab fa-instagram"></i></a>
                            <a href="#"><i class="fab fa-youtube"></i></a>
                        </div>
                        <div class="social-icons" style="margin-top: 5px;">
                            <a href="#"><i class="fab fa-google-plus-g"></i></a>
                            <a href="#"><i class="fab fa-linkedin-in"></i></a>
                            <a href="#"><i class="fas fa-camera"></i></a>
                        </div>
                        <h4 style="margin: 20px 0 10px 0;">Newsletter AC Milan</h4>
                        <button class="newsletter-btn">REGISTER</button>
                    </div>
                </div>
                <div style="text-align: right; margin-top: 30px; font-style: italic; color: #777;">powered by <strong style="color: white;">VIVATICKET</strong></div>
            </div>
        </footer>
    </div>
</template>

<script>
export default {
    name: 'NewSuppCardGeminiOptionsGentile',
    data() {
        return {
            uploadedPhoto: null,
            form: {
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
            },
        };
    },
    methods: {
        triggerFileInput() {
            const el = this.$refs.fileInput;
            if (el && typeof el.click === 'function') el.click();
        },
        handleFileChange(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                this.uploadedPhoto = e.target && e.target.result ? e.target.result : null;
            };
            reader.readAsDataURL(file);
            this.form.docFile = file.name;
        },
        submitForm() {
            if (!this.form.contractAgreed) {
                alert('Please accept the contract to proceed.');
                return;
            }
            console.log('Form submitted', this.form);
        },
    },
};
</script>

<style scoped>
.page { padding-bottom: 40px; }
.container { width: 95%; max-width: 1100px; margin: 0 auto; }
.main-title { font-size: 28px; margin-bottom: 5px; font-weight: 700; color: #333; }
.sub-title { font-size: 18px; color: #666; margin-bottom: 20px; }
.section-header { border-bottom: 2px solid #ddd; padding: 10px 0; margin: 30px 0 15px; }
.section-header h3 { margin: 0; font-size: 18px; color: #333; }
.row { display: flex; gap: 20px; margin-bottom: 15px; flex-wrap: wrap; }
.col-half { width: 48%; }
.col-quarter { width: 22%; }
.form-group { display: flex; flex-direction: column; }
.form-group label { font-weight: 700; margin-bottom: 5px; font-size: 12px; color: #333; }
.form-group input, .form-group select { border: 1px solid #ccc; padding: 8px; font-size: 14px; }
.helper-text { font-size: 12px; color: #333; margin-top: 5px; }
.alert-box { background-color: #fff3cd; color: #856404; border: 1px solid #ffeeba; padding: 15px; margin-bottom: 30px; font-size: 14px; border-radius: 2px; }
.alert-box i { margin-right: 8px; }
.card-preview { display: flex; justify-content: center; margin-bottom: 20px; }
.card-mockup { width: 400px; height: 250px; border: 1px solid #ccc; border-radius: 15px; position: relative; background: white; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
.barcode-strip { position: absolute; left: 20px; top: 40px; bottom: 40px; width: 40px; background: repeating-linear-gradient(to bottom,#000,#000 2px,#fff 2px,#fff 4px); }
.photo-slot { position: absolute; top: 40px; right: 40px; width: 80px; height: 100px; border: 2px solid #a00; display: flex; align-items: center; justify-content: center; background-color: #eee; color: #555; font-size: 10px; text-align: center; }
.card-text-mock { position: absolute; bottom: 40px; left: 80px; right: 40px; font-size: 8px; color: #777; text-align: justify; }
.btn-choose { display: block; margin: 0 auto; background: #fff; border: 1px solid #ccc; padding: 10px 20px; cursor: pointer; font-size: 14px; }
.info-link { display: block; text-align: center; margin-top: 15px; color: #337ab7; text-decoration: none; font-size: 13px; }
.checkbox-group { display: flex; align-items: center; margin-bottom: 15px; }
.checkbox-group input { margin-right: 10px; }
.checkbox-group label { margin-bottom: 0; font-weight: 400; }
footer { background-color: #000; color: #fff; padding: 40px 0; margin-top: 50px; font-size: 12px; }
.footer-links a { color: #fff; text-decoration: none; display: block; margin-bottom: 5px; font-weight: 700; }
.social-icons a { color: #fff; background-color: #dd0000; width: 30px; height: 30px; display: inline-flex; align-items: center; justify-content: center; margin-right: 5px; text-decoration: none; }
.newsletter-btn { background-color: #dd0000; color: white; border: none; padding: 10px 20px; font-weight: 700; cursor: pointer; width: 100%; margin-top: 10px; }
.next-btn-container { text-align: right; padding: 20px 0; }
.next-btn { background-color: #c00; color: white; border: none; padding: 12px 30px; font-size: 14px; cursor: pointer; }
.file-upload-mock { border: 1px solid #ccc; padding: 8px; background: #f9f9f9; display: inline-block; }
@media (max-width: 768px) { .col-half, .col-quarter { width: 100%; } }
</style>