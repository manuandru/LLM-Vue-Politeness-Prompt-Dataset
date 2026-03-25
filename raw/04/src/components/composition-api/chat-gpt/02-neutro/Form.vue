<template>
  <div class="page">
    <header class="page-header">
      <h1 class="title">New Supporter Card</h1>
      <div class="subtitle">Owner</div>
    </header>

    <section class="panel">
      <h2 class="panel-title">Photo</h2>

      <div class="photo-card">
        <div class="card-visual">
          <div class="barcode"></div>
          <div class="photo-slot">
            <div v-if="!photoPreview" class="photo-placeholder">
              <span class="placeholder-text">personal photo</span>
            </div>
            <img v-else :src="photoPreview" alt="Uploaded" class="photo-image" />
          </div>
          <div class="card-shadow"></div>
        </div>

        <div class="photo-actions">
          <label class="btn btn-secondary">
            Choose image
            <input type="file" accept="image/*" class="sr-only" @change="onPhotoChange" />
          </label>
          <div class="hint-link">
            <span class="icon">i</span>
            <button type="button" class="link" @click="openPhotoGuidelines">
              HOW SHOULD MY PHOTO LOOK LIKE?
            </button>
          </div>
        </div>
      </div>
    </section>

    <section class="panel">
      <h2 class="sr-only">Anagraphic data</h2>

      <div class="alert alert-warning">
        please make sure your personal data is accurate: no changes can be made once the purchase has been completed.
      </div>

      <div class="grid grid-2">
        <div class="form-group">
          <label for="gender">Gender*</label>
          <div class="select">
            <select id="gender" v-model="form.gender" :class="invalidClass('gender')">
              <option value="">Choose an item</option>
              <option value="M">M</option>
              <option value="F">F</option>
              <option value="X">X</option>
            </select>
          </div>
          <div class="error" v-if="errors.gender">Required</div>
        </div>

        <div class="form-group">
          <label for="firstName">First name*</label>
          <input id="firstName" type="text" v-model.trim="form.firstName" :class="invalidClass('firstName')" />
          <div class="error" v-if="errors.firstName">Required</div>
        </div>

        <div class="form-group">
          <label for="lastName">Last name*</label>
          <input id="lastName" type="text" v-model.trim="form.lastName" :class="invalidClass('lastName')" />
          <div class="error" v-if="errors.lastName">Required</div>
        </div>

        <div class="form-group">
          <label for="birthDate">Birth date*</label>
          <div class="input-with-icon">
            <input id="birthDate" type="date" v-model="form.birthDate" :class="invalidClass('birthDate')" />
            <span class="icon calendar" aria-hidden="true"></span>
          </div>
          <div class="error" v-if="errors.birthDate">Required</div>
        </div>
      </div>
    </section>

    <section class="panel">
      <h2 class="panel-title">Contact</h2>

      <div class="grid grid-2">
        <div class="form-group">
          <label for="email">Email*</label>
          <input id="email" type="email" v-model.trim="form.email" :class="invalidClass('email')" />
          <small class="muted">all information regarding the purchase of the CRN card will be sent here</small>
          <div class="error" v-if="errors.email">Invalid email</div>
        </div>

        <div class="form-group">
          <label for="phone">Phone (mobile)*</label>
          <input id="phone" type="tel" v-model.trim="form.phone" :class="invalidClass('phone')" />
          <small class="muted">this number will be supplied to the courier for delivery.</small>
          <div class="error" v-if="errors.phone">Required</div>
        </div>
      </div>
    </section>

    <section class="panel">
      <h2 class="panel-title">Personal ID Data</h2>

      <div class="alert alert-info">
        please provide a copy of the id matching the information you are going to upload on the following page
      </div>

      <div class="grid grid-3">
        <div class="form-group">
          <label for="docType">Document Type*</label>
          <div class="select">
            <select id="docType" v-model="form.docType" :class="invalidClass('docType')">
              <option value="">Choose an item</option>
              <option value="ID">Identity Card</option>
              <option value="PASS">Passport</option>
              <option value="DL">Driver License</option>
            </select>
          </div>
          <div class="error" v-if="errors.docType">Required</div>
        </div>

        <div class="form-group">
          <label for="docNumber">Document Number*</label>
          <input id="docNumber" type="text" v-model.trim="form.docNumber" :class="invalidClass('docNumber')" />
          <div class="error" v-if="errors.docNumber">Required</div>
        </div>

        <div class="form-group">
          <label for="docIssueDate">Document date emitted*</label>
          <div class="input-with-icon">
            <input id="docIssueDate" type="date" v-model="form.docIssueDate" :class="invalidClass('docIssueDate')" />
            <span class="icon calendar" aria-hidden="true"></span>
          </div>
          <div class="error" v-if="errors.docIssueDate">Required</div>
        </div>

        <div class="form-group">
          <label for="docExpireDate">Document date expire*</label>
          <div class="input-with-icon">
            <input id="docExpireDate" type="date" v-model="form.docExpireDate" :class="invalidClass('docExpireDate')" />
            <span class="icon calendar" aria-hidden="true"></span>
          </div>
          <div class="error" v-if="errors.docExpireDate">Required</div>
        </div>

        <div class="form-group">
          <label for="authority">Authority*</label>
          <div class="select">
            <select id="authority" v-model="form.authority" :class="invalidClass('authority')">
              <option value="">Choose an item</option>
              <option value="POLICE">Police</option>
              <option value="MUNICIPAL">Municipal Office</option>
              <option value="CONSULATE">Consulate</option>
            </select>
          </div>
          <div class="error" v-if="errors.authority">Required</div>
        </div>
      </div>
    </section>

    <section class="panel">
      <h2 class="panel-title">Residence address</h2>

      <div class="grid grid-3">
        <div class="form-group">
          <label for="country">Country*</label>
          <input id="country" type="text" v-model.trim="form.country" :class="invalidClass('country')" />
          <div class="error" v-if="errors.country">Required</div>
        </div>

        <div class="form-group grid-span-2">
          <label for="address">Address*</label>
          <input id="address" type="text" v-model.trim="form.address" :class="invalidClass('address')" />
          <div class="error" v-if="errors.address">Required</div>
        </div>

        <div class="form-group">
          <label for="streetNumber">Street Number*</label>
          <input id="streetNumber" type="text" v-model.trim="form.streetNumber" :class="invalidClass('streetNumber')" />
          <div class="error" v-if="errors.streetNumber">Required</div>
        </div>

        <div class="form-group">
          <label for="zipCode">Zip Code*</label>
          <input id="zipCode" type="text" v-model.trim="form.zipCode" :class="invalidClass('zipCode')" />
          <div class="error" v-if="errors.zipCode">Required</div>
        </div>
      </div>

      <div class="checkboxes">
        <label class="checkbox">
          <input type="checkbox" v-model="form.homeSameAsResidence" /> Home address is the same as the residence address
        </label>
        <label class="checkbox">
          <input type="checkbox" v-model="form.shippingSameAsResidence" /> Shipping address is the same as the residence address
        </label>
      </div>
    </section>

    <section class="panel">
      <h2 class="panel-title">CRN Card contract</h2>

      <div class="consent">
        <label class="checkbox">
          <input type="checkbox" v-model="form.contractAccepted" />
          I confirm that I have read the
          <button class="link" type="button" @click="openContract">"CRN CARD" contract</button>.
        </label>
        <small class="muted">
          This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.
        </small>
      </div>
    </section>

    <footer class="page-footer">
      <button class="btn btn-primary" @click="onNext">NEXT</button>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed } from 'vue';

type Errors = Record<string, string | null>;

const photoPreview = ref<string | null>(null);

const form = reactive({
  gender: '',
  firstName: '',
  lastName: '',
  birthDate: '',
  email: '',
  phone: '',
  docType: '',
  docNumber: '',
  docIssueDate: '',
  docExpireDate: '',
  authority: '',
  country: '',
  address: '',
  streetNumber: '',
  zipCode: '',
  homeSameAsResidence: false,
  shippingSameAsResidence: false,
  contractAccepted: false,
});

const errors = reactive<Errors>({
  gender: null,
  firstName: null,
  lastName: null,
  birthDate: null,
  email: null,
  phone: null,
  docType: null,
  docNumber: null,
  docIssueDate: null,
  docExpireDate: null,
  authority: null,
  country: null,
  address: null,
  streetNumber: null,
  zipCode: null,
  contractAccepted: null,
});

function invalidClass(field: keyof typeof form) {
  return errors[field] ? 'is-invalid' : '';
}

function validateEmail(value: string) {
  return /^\S+@\S+\.\S+$/.test(value);
}

const isValid = computed(() => {
  // Simple required validations
  errors.gender = form.gender ? null : 'Required';
  errors.firstName = form.firstName ? null : 'Required';
  errors.lastName = form.lastName ? null : 'Required';
  errors.birthDate = form.birthDate ? null : 'Required';
  errors.email = validateEmail(form.email) ? null : 'Invalid email';
  errors.phone = form.phone ? null : 'Required';
  errors.docType = form.docType ? null : 'Required';
  errors.docNumber = form.docNumber ? null : 'Required';
  errors.docIssueDate = form.docIssueDate ? null : 'Required';
  errors.docExpireDate = form.docExpireDate ? null : 'Required';
  errors.authority = form.authority ? null : 'Required';
  errors.country = form.country ? null : 'Required';
  errors.address = form.address ? null : 'Required';
  errors.streetNumber = form.streetNumber ? null : 'Required';
  errors.zipCode = form.zipCode ? null : 'Required';
  errors.contractAccepted = form.contractAccepted ? null : 'Required';
  // All must be null to be valid
  return Object.values(errors).every((e) => e === null);
});

function onNext() {
  if (!isValid.value) {
    // Focus first invalid element (basic)
    const firstInvalidKey = Object.keys(errors).find((k) => errors[k] !== null);
    const el = firstInvalidKey ? document.getElementById(firstInvalidKey) : null;
    el?.focus();
    return;
  }
  // Simulate submit
  console.log('Form OK', JSON.parse(JSON.stringify(form)));
  alert('Form valid. Proceeding to next step.');
}

function onPhotoChange(e: Event) {
  const input = e.target as HTMLInputElement;
  const file = input.files?.[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = () => {
    photoPreview.value = String(reader.result);
  };
  reader.readAsDataURL(file);
}

function openPhotoGuidelines() {
  alert('Photo guidelines: use a recent, centered portrait with neutral background.');
}

function openContract() {
  alert('Open CRN CARD contract (stub).');
}
</script>

<style scoped>
/* Layout */
.page {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  color: #222;
  background: #fafafa;
}

.page-header {
  padding: 24px 24px 8px;
}

.title {
  font-size: 28px;
  font-weight: 600;
  margin: 0 0 6px;
}

.subtitle {
  font-size: 18px;
  color: #333;
}

.panel {
  background: #fff;
  border: 1px solid #e0e0e0;
  margin: 16px 24px;
  padding: 16px;
  border-radius: 2px;
}

.panel-title {
  font-size: 16px;
  font-weight: 600;
  margin: 0 0 12px;
}

.page-footer {
  display: flex;
  justify-content: flex-end;
  padding: 16px 24px 32px;
}

/* Alerts */
.alert {
  border-radius: 3px;
  padding: 10px 12px;
  font-size: 14px;
  margin-bottom: 12px;
}
.alert-warning {
  background: #fff6e5;
  border: 1px solid #ffdd9b;
  color: #6b4e00;
}
.alert-info {
  background: #eef7ff;
  border: 1px solid #bcdcff;
  color: #093a75;
}

/* Grid */
.grid {
  display: grid;
  gap: 12px 16px;
}
.grid-2 {
  grid-template-columns: repeat(2, minmax(0, 1fr));
}
.grid-3 {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}
.grid-span-2 {
  grid-column: span 2;
}

@media (max-width: 880px) {
  .grid-2,
  .grid-3 {
    grid-template-columns: 1fr;
  }
}

/* Forms */
.form-group {
  display: flex;
  flex-direction: column;
}
label {
  font-size: 14px;
  margin-bottom: 6px;
}
input[type='text'],
input[type='email'],
input[type='tel'],
input[type='date'],
select {
  height: 40px;
  border: 1px solid #cfcfcf;
  border-radius: 2px;
  padding: 8px 10px;
  font-size: 14px;
  background: #fff;
}
input.is-invalid,
select.is-invalid {
  border-color: #d93025;
  box-shadow: 0 0 0 3px rgba(217, 48, 37, 0.12);
}
.small {
  font-size: 12px;
}
.muted {
  color: #666;
  font-size: 12px;
}
.error {
  color: #d93025;
  font-size: 12px;
  margin-top: 6px;
}

/* Select wrapper */
.select {
  position: relative;
}
.select select {
  width: 100%;
  appearance: none;
  background-image: linear-gradient(45deg, transparent 50%, #666 50%), linear-gradient(135deg, #666 50%, transparent 50%);
  background-position: calc(100% - 18px) calc(50% - 4px), calc(100% - 13px) calc(50% - 4px);
  background-size: 5px 5px, 5px 5px;
  background-repeat: no-repeat;
}

/* Icons */
.input-with-icon {
  position: relative;
}
.input-with-icon .calendar {
  position: absolute;
  right: 10px;
  top: 50%;
  width: 18px;
  height: 18px;
  border-radius: 2px;
  background: #efefef;
  border: 1px solid #ddd;
  transform: translateY(-50%);
}
.icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #e8eefc;
  border: 1px solid #c3d1f9;
  color: #294aa6;
  font-weight: 600;
  font-size: 12px;
  margin-right: 6px;
}

/* Photo card */
.photo-card {
  display: grid;
  gap: 16px;
  grid-template-columns: 1fr;
}
.card-visual {
  width: 340px;
  height: 210px;
  background: #fff;
  border-radius: 8px;
  border: 1px solid #ddd;
  position: relative;
  box-shadow: 0 2px 0 rgba(0, 0, 0, 0.06);
}
.card-shadow {
  position: absolute;
  bottom: -10px;
  left: 12px;
  right: 12px;
  height: 10px;
  border-radius: 50%;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.25);
}
.barcode {
  position: absolute;
  left: 12px;
  top: 16px;
  bottom: 16px;
  width: 22px;
  background: repeating-linear-gradient(
    to right,
    #111 0 2px,
    transparent 2px 4px
  );
}
.photo-slot {
  position: absolute;
  right: 16px;
  top: 16px;
  width: 84px;
  height: 84px;
  border: 2px solid #c33;
  border-radius: 4px;
  overflow: hidden;
  background: #f9f9f9;
  display: flex;
  align-items: center;
  justify-content: center;
}
.photo-placeholder {
  color: #333;
  font-size: 12px;
  text-align: center;
  line-height: 1.2;
}
.photo-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.photo-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}
.hint-link {
  display: flex;
  align-items: center;
}
.link {
  color: #2b54c7;
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
}

/* Checkboxes */
.checkboxes,
.consent {
  display: grid;
  gap: 8px;
}
.checkbox {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  font-size: 14px;
}
.checkbox input {
  margin-top: 3px;
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 40px;
  padding: 0 16px;
  border-radius: 3px;
  border: 1px solid transparent;
  font-weight: 600;
  cursor: pointer;
}
.btn-primary {
  background: #d90c17;
  border-color: #b50a13;
  color: #fff;
}
.btn-primary:hover {
  background: #b50a13;
}
.btn-secondary {
  background: #f4f4f4;
  border-color: #d0d0d0;
  color: #222;
}
.btn-secondary input[type='file'] {
  display: none;
}

/* Accessibility */
.sr-only {
  position: absolute !important;
  height: 1px; width: 1px;
  overflow: hidden;
  clip: rect(1px, 1px, 1px, 1px);
  white-space: nowrap;
}
</style>