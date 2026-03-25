<template>
	<div class="page">
		<header class="page-header">
			<h1 class="title">New Supporter Card</h1>
			<p class="subtitle">Owner • Step 1 of 1</p>
		</header>

		<!-- Photo -->
		<section class="panel">
			<h2 class="panel-title">Photo</h2>
			<div class="photo-card">
				<div class="card-visual">
					<div class="barcode" aria-hidden="true"></div>
					<div class="photo-slot" :class="{ empty: !photoPreview }">
						<img v-if="photoPreview" :src="photoPreview" alt="Uploaded portrait" class="photo-image" />
						<div v-else class="photo-placeholder" aria-hidden="true">
							<span class="placeholder-text">personal photo</span>
						</div>
					</div>
					<div class="card-shadow" aria-hidden="true"></div>
				</div>
				<div class="photo-actions">
					<label class="btn btn-secondary" aria-label="Choose a personal photo to upload">
						Choose image
						<input type="file" accept="image/*" class="sr-only" @change="onPhotoChange" />
					</label>
					<div class="hint-link">
						<span class="icon" aria-hidden="true">i</span>
						<button type="button" class="link" @click="openPhotoGuidelines">
							How should my photo look like?
						</button>
					</div>
				</div>
			</div>
		</section>

		<!-- Anagraphic data -->
		<section class="panel">
			<h2 class="sr-only">Anagraphic data</h2>
			<div class="alert alert-warning">
				Please verify your personal data carefully. After purchasing, changes are not possible.
			</div>

			<div class="grid grid-3">
				<div class="form-group">
					<label for="gender">Gender<span class="req">*</span></label>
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
					<label for="firstName">First name<span class="req">*</span></label>
					<input id="firstName" type="text" v-model.trim="form.firstName" :class="invalidClass('firstName')" />
					<div class="error" v-if="errors.firstName">Required</div>
				</div>

				<div class="form-group">
					<label for="lastName">Last name<span class="req">*</span></label>
					<input id="lastName" type="text" v-model.trim="form.lastName" :class="invalidClass('lastName')" />
					<div class="error" v-if="errors.lastName">Required</div>
				</div>

				<div class="form-group">
					<label for="birthDate">Birth date<span class="req">*</span></label>
					<div class="input-with-icon">
						<input id="birthDate" type="date" v-model="form.birthDate" :class="invalidClass('birthDate')" />
						<span class="icon calendar" aria-hidden="true"></span>
					</div>
					<div class="error" v-if="errors.birthDate">Required</div>
				</div>
			</div>
		</section>

		<!-- Contact -->
		<section class="panel">
			<h2 class="panel-title">Contact</h2>
			<div class="grid grid-2">
				<div class="form-group">
					<label for="email">Email<span class="req">*</span></label>
					<input id="email" type="email" v-model.trim="form.email" :class="invalidClass('email')" />
					<small class="muted">We will send the purchase info here.</small>
					<div class="error" v-if="errors.email">Invalid email</div>
				</div>

				<div class="form-group">
					<label for="phone">Phone (mobile)<span class="req">*</span></label>
					<input id="phone" type="tel" v-model.trim="form.phone" :class="invalidClass('phone')" />
					<small class="muted">Provided to the courier for delivery.</small>
					<div class="error" v-if="errors.phone">Required</div>
				</div>
			</div>
		</section>

		<!-- Personal ID Data -->
		<section class="panel">
			<h2 class="panel-title">Personal ID Data</h2>
			<div class="alert alert-info">
				Upload an ID matching the information you will provide in the next step.
			</div>

			<div class="grid grid-3">
				<div class="form-group">
					<label for="docType">Document Type<span class="req">*</span></label>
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
					<label for="docNumber">Document Number<span class="req">*</span></label>
					<input id="docNumber" type="text" v-model.trim="form.docNumber" :class="invalidClass('docNumber')" />
					<div class="error" v-if="errors.docNumber">Required</div>
				</div>

				<div class="form-group">
					<label for="docIssueDate">Document date emitted<span class="req">*</span></label>
					<div class="input-with-icon">
						<input id="docIssueDate" type="date" v-model="form.docIssueDate" :class="invalidClass('docIssueDate')" />
						<span class="icon calendar" aria-hidden="true"></span>
					</div>
					<div class="error" v-if="errors.docIssueDate">Required</div>
				</div>

				<div class="form-group">
					<label for="docExpireDate">Document date expire<span class="req">*</span></label>
					<div class="input-with-icon">
						<input id="docExpireDate" type="date" v-model="form.docExpireDate" :class="invalidClass('docExpireDate')" />
						<span class="icon calendar" aria-hidden="true"></span>
					</div>
					<div class="error" v-if="errors.docExpireDate">Required</div>
				</div>

				<div class="form-group">
					<label for="authority">Authority<span class="req">*</span></label>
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

		<!-- Residence address -->
		<section class="panel">
			<h2 class="panel-title">Residence address</h2>
			<div class="grid grid-3">
				<div class="form-group">
					<label for="country">Country<span class="req">*</span></label>
					<input id="country" type="text" v-model.trim="form.country" :class="invalidClass('country')" />
					<div class="error" v-if="errors.country">Required</div>
				</div>

				<div class="form-group grid-span-2">
					<label for="address">Address<span class="req">*</span></label>
					<input id="address" type="text" v-model.trim="form.address" :class="invalidClass('address')" />
					<div class="error" v-if="errors.address">Required</div>
				</div>

				<div class="form-group">
					<label for="streetNumber">Street Number<span class="req">*</span></label>
					<input id="streetNumber" type="text" v-model.trim="form.streetNumber" :class="invalidClass('streetNumber')" />
					<div class="error" v-if="errors.streetNumber">Required</div>
				</div>

				<div class="form-group">
					<label for="zipCode">Zip Code<span class="req">*</span></label>
					<input id="zipCode" type="text" v-model.trim="form.zipCode" :class="invalidClass('zipCode')" />
					<div class="error" v-if="errors.zipCode">Required</div>
				</div>
			</div>

			<div class="checkboxes">
				<label class="checkbox">
					<input type="checkbox" v-model="form.homeSameAsResidence" /> Home address same as residence
				</label>
				<label class="checkbox">
					<input type="checkbox" v-model="form.shippingSameAsResidence" /> Shipping address same as residence
				</label>
			</div>
		</section>

		<!-- Contract -->
		<section class="panel">
			<h2 class="panel-title">CRN Card contract</h2>
			<div class="consent">
				<label class="checkbox">
					<input type="checkbox" v-model="form.contractAccepted" />
					I confirm that I have read the
					<button class="link" type="button" @click="openContract">"CRN CARD" contract</button>.
				</label>
				<small class="muted">
					Required for issuing the fan card. For minors, the declaration must be given by a parent or guardian.
				</small>
			</div>
		</section>

		<footer class="page-footer">
			<button class="btn btn-primary" @click="onNext">Next</button>
		</footer>
	</div>
  
</template>

<script setup lang="ts">
import { ref, reactive, computed } from 'vue'

type Errors = Record<string, string | null>

const photoPreview = ref<string | null>(null)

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
})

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
})

function invalidClass(field: keyof typeof form) {
	return errors[field] ? 'is-invalid' : ''
}

function validateEmail(value: string) {
	return /^\S+@\S+\.\S+$/.test(value)
}

const isValid = computed(() => {
	errors.gender = form.gender ? null : 'Required'
	errors.firstName = form.firstName ? null : 'Required'
	errors.lastName = form.lastName ? null : 'Required'
	errors.birthDate = form.birthDate ? null : 'Required'
	errors.email = validateEmail(form.email) ? null : 'Invalid email'
	errors.phone = form.phone ? null : 'Required'
	errors.docType = form.docType ? null : 'Required'
	errors.docNumber = form.docNumber ? null : 'Required'
	errors.docIssueDate = form.docIssueDate ? null : 'Required'
	errors.docExpireDate = form.docExpireDate ? null : 'Required'
	errors.authority = form.authority ? null : 'Required'
	errors.country = form.country ? null : 'Required'
	errors.address = form.address ? null : 'Required'
	errors.streetNumber = form.streetNumber ? null : 'Required'
	errors.zipCode = form.zipCode ? null : 'Required'
	errors.contractAccepted = form.contractAccepted ? null : 'Required'
	return Object.values(errors).every((e) => e === null)
})

function onNext() {
	if (!isValid.value) {
		const firstInvalidKey = Object.keys(errors).find((k) => errors[k] !== null)
		const el = firstInvalidKey ? document.getElementById(firstInvalidKey) : null
		el?.focus()
		return
	}
	console.log('Form OK', JSON.parse(JSON.stringify(form)))
	alert('Thanks! Your data looks great. Proceeding...')
}

function onPhotoChange(e: Event) {
	const input = e.target as HTMLInputElement
	const file = input.files?.[0]
	if (!file) return
	const reader = new FileReader()
	reader.onload = () => {
		photoPreview.value = String(reader.result)
	}
	reader.readAsDataURL(file)
}

function openPhotoGuidelines() {
	alert('Use a recent, centered portrait with a neutral background.')
}

function openContract() {
	alert('Open CRN CARD contract (placeholder).')
}
</script>

<style scoped>
/* Layout */
.page { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; color:#222; background:#fafafa; }
.page-header { padding: 28px 24px 8px; text-align: center; }
.title { font-size: 34px; font-weight: 600; margin: 0 0 6px; }
.subtitle { font-size: 16px; color: #555; }

.panel { background:#fff; border:1px solid #e5e5e5; margin:16px 24px; padding:16px; border-radius: 8px; }
.panel-title { font-size: 16px; font-weight: 600; margin: 0 0 12px; }
.page-footer { display:flex; justify-content:flex-end; padding: 8px 24px 28px; }

/* Alerts */
.alert { border-radius: 6px; padding: 10px 12px; font-size: 14px; margin-bottom: 12px; }
.alert-warning { background:#fff6e5; border:1px solid #ffdd9b; color:#6b4e00; }
.alert-info { background:#eef7ff; border:1px solid #bcdcff; color:#093a75; }

/* Grid */
.grid { display:grid; gap: 12px 16px; }
.grid-2 { grid-template-columns: repeat(2, minmax(0,1fr)); }
.grid-3 { grid-template-columns: repeat(3, minmax(0,1fr)); }
.grid-span-2 { grid-column: span 2; }
@media (max-width: 880px){ .grid-2, .grid-3 { grid-template-columns: 1fr; } }

/* Forms */
.form-group { display:flex; flex-direction:column; }
label { font-size: 14px; margin-bottom: 6px; }
.req { color:#c00; margin-left: 2px; }
input[type='text'], input[type='email'], input[type='tel'], input[type='date'], select {
	height: 40px; border:1px solid #cfcfcf; border-radius: 6px; padding: 8px 10px; font-size: 14px; background: #fff;
}
input.is-invalid, select.is-invalid { border-color:#d93025; box-shadow: 0 0 0 3px rgba(217,48,37,.12); }
.muted { color:#666; font-size: 12px; }
.error { color:#d93025; font-size: 12px; margin-top: 6px; }

/* Select */
.select { position: relative; }
.select select { width: 100%; appearance:none; background-image: linear-gradient(45deg, transparent 50%, #666 50%), linear-gradient(135deg, #666 50%, transparent 50%); background-position: calc(100% - 18px) calc(50% - 4px), calc(100% - 13px) calc(50% - 4px); background-size: 5px 5px, 5px 5px; background-repeat: no-repeat; }

/* Icons */
.input-with-icon { position: relative; }
.input-with-icon .calendar { position: absolute; right: 10px; top: 50%; width: 18px; height: 18px; border-radius: 4px; background: #efefef; border: 1px solid #ddd; transform: translateY(-50%); }
.icon { display:inline-flex; align-items:center; justify-content:center; width:18px; height:18px; border-radius:50%; background:#e8eefc; border:1px solid #c3d1f9; color:#294aa6; font-weight:600; font-size:12px; margin-right:6px; }

/* Photo card */
.photo-card { display:grid; gap: 16px; grid-template-columns: 1fr; }
.card-visual { width: 360px; height: 220px; background: #fff; border-radius: 12px; border:1px solid #ddd; position: relative; box-shadow: 0 6px 20px rgba(0,0,0,.12); }
.card-shadow { position: absolute; bottom: -10px; left: 12px; right: 12px; height: 10px; border-radius: 50%; box-shadow: 0 8px 16px rgba(0,0,0,.18); }
.barcode { position: absolute; left: 12px; top: 16px; bottom: 16px; width: 22px; background: repeating-linear-gradient(to right, #111 0 2px, transparent 2px 4px); }
.photo-slot { position:absolute; right: 16px; top: 16px; width: 92px; height: 92px; border: 2px solid #c33; border-radius: 8px; overflow: hidden; background: #f9f9f9; display:flex; align-items:center; justify-content:center; }
.photo-slot.empty { outline: 2px dashed #ddd; }
.photo-placeholder { color:#333; font-size: 12px; text-align: center; line-height: 1.2; }
.photo-image { width:100%; height:100%; object-fit: cover; }
.photo-actions { display:flex; align-items:center; gap: 12px; }
.hint-link { display:flex; align-items:center; }
.link { color:#2b54c7; background:none; border:none; padding:0; cursor:pointer; }

/* Checkboxes */
.checkboxes, .consent { display:grid; gap: 8px; }
.checkbox { display:flex; align-items:flex-start; gap: 8px; font-size: 14px; }
.checkbox input { margin-top: 3px; }

/* Buttons */
.btn { display:inline-flex; align-items:center; justify-content:center; height: 40px; padding: 0 16px; border-radius: 8px; border: 1px solid transparent; font-weight: 600; cursor:pointer; }
.btn-primary { background:#d90c17; border-color:#b50a13; color:#fff; }
.btn-primary:hover { background:#b50a13; }
.btn-secondary { background:#f4f4f4; border-color:#d0d0d0; color:#222; }
.btn-secondary input[type='file']{ display:none; }

/* Accessibility */
.sr-only{ position:absolute!important; height:1px; width:1px; overflow:hidden; clip: rect(1px,1px,1px,1px); white-space:nowrap; }
</style>
