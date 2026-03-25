<template>
	<div class="page">
		<header class="page-header">
			<h1 class="title">New Supporter Card</h1>
			<div class="subtitle">Owner</div>
		</header>

		<section class="panel">
			<div class="panel-title">Photo</div>
			<div class="photo-area">
				<div class="card-mock">
					<div class="barcode" />
					<div class="photo-slot">
						<div v-if="!photoPreview" class="photo-placeholder">personal<br />photo</div>
						<img v-else :src="photoPreview" alt="Uploaded" />
					</div>
				</div>
				<label class="btn btn-outline">
					<input type="file" accept="image/*" @change="onPhotoChange" hidden />
					Choose image
				</label>
			</div>
			<a class="help-link" href="#" @click.prevent>HOW SHOULD MY PHOTO LOOK LIKE?</a>
		</section>

		<section class="panel">
			<div class="panel-title">Anagraphic data</div>
			<div class="alert">please make sure your personal data is accurate: no changes can be made once the purchase has been completed.</div>
			<div class="grid grid-3">
				<div class="field">
					<label>Gender*</label>
					<select v-model="form.gender">
						<option value="">Select</option>
						<option value="M">M</option>
						<option value="F">F</option>
						<option value="X">X</option>
					</select>
				</div>
				<div class="field">
					<label>First name*</label>
					<input v-model="form.firstName" type="text" />
				</div>
				<div class="field">
					<label>Last name*</label>
					<input v-model="form.lastName" type="text" />
				</div>
			</div>
			<div class="grid grid-3">
				<div class="field">
					<label>Birth date*</label>
					<input v-model="form.birthDate" type="date" />
				</div>
				<div class="spacer" />
				<div class="spacer" />
			</div>
		</section>

		<section class="panel">
			<div class="panel-title">Contact</div>
			<div class="grid grid-2">
				<div class="field">
					<label>Email*</label>
					<input v-model="form.email" type="email" />
					<small class="hint">all information regarding the purchase of the card will be sent here</small>
				</div>
				<div class="field">
					<label>Phone (mobile)*</label>
					<input v-model="form.phone" type="tel" />
					<small class="hint">this number will be supplied to the courier for delivery.</small>
				</div>
			</div>
		</section>

		<section class="panel">
			<div class="panel-title">Personal ID Data</div>
			<div class="alert">please provide a copy of the id matching the information you are going to upload on the following page</div>
			<div class="grid grid-4">
				<div class="field">
					<label>Document Type*</label>
					<select v-model="form.docType">
						<option value="">Choose an item</option>
						<option>Identity Card</option>
						<option>Passport</option>
						<option>Driving License</option>
					</select>
				</div>
				<div class="field">
					<label>Document Number*</label>
					<input v-model="form.docNumber" type="text" />
				</div>
				<div class="field">
					<label>Document date emitted*</label>
					<input v-model="form.docIssued" type="date" />
				</div>
				<div class="field">
					<label>Document date expire*</label>
					<input v-model="form.docExpire" type="date" />
				</div>
			</div>
			<div class="grid grid-2">
				<div class="field">
					<label>Authority*</label>
					<select v-model="form.docAuthority">
						<option value="">Choose an item</option>
						<option>Comune di Milano</option>
						<option>Questura di Roma</option>
						<option>Authority Other</option>
					</select>
				</div>
				<div class="spacer" />
			</div>
		</section>

		<section class="panel">
			<div class="panel-title">Residence address</div>
			<div class="grid grid-3">
				<div class="field">
					<label>Country*</label>
					<input v-model="form.country" type="text" />
				</div>
				<div class="field wide">
					<label>Address*</label>
					<input v-model="form.address" type="text" />
				</div>
				<div class="spacer" />
			</div>
			<div class="grid grid-3">
				<div class="field">
					<label>Street Number*</label>
					<input v-model="form.streetNumber" type="text" />
				</div>
				<div class="field">
					<label>Zip Code*</label>
					<input v-model="form.zipCode" type="text" />
				</div>
				<div class="spacer" />
			</div>
			<div class="checks">
				<label class="check">
					<input type="checkbox" v-model="form.homeSame" />
					Home address is the same as the residence address
				</label>
				<label class="check">
					<input type="checkbox" v-model="form.shippingSame" />
					Shipping address is the same as the residence address
				</label>
			</div>
		</section>

		<section class="panel">
			<div class="panel-title">CRN Card contract</div>
			<label class="check">
				<input type="checkbox" v-model="form.contractAccepted" />
				I confirm that I have read the <a href="#" @click.prevent>"CRN CARD" contract</a>.
			</label>
			<p class="hint">This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.</p>
			<div class="actions">
				<button class="btn btn-primary" :disabled="!canProceed" @click="submit">NEXT</button>
			</div>
		</section>

		<footer class="page-footer">
			<div class="footer-note">This demo replicates the layout without using third-party assets or trademarks.</div>
		</footer>
	</div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
	name: 'NewSuppCard',
	data() {
		return {
			photoPreview: '' as string,
			form: {
				gender: '',
				firstName: '',
				lastName: '',
				birthDate: '',
				email: '',
				phone: '',
				docType: '',
				docNumber: '',
				docIssued: '',
				docExpire: '',
				docAuthority: '',
				country: '',
				address: '',
				streetNumber: '',
				zipCode: '',
				homeSame: false,
				shippingSame: false,
				contractAccepted: false,
			},
		}
	},
	computed: {
		canProceed(): boolean {
			const f = this.form
			const requiredFilled = [
				f.gender,
				f.firstName,
				f.lastName,
				f.birthDate,
				f.email,
				f.phone,
				f.docType,
				f.docNumber,
				f.docIssued,
				f.docExpire,
				f.docAuthority,
				f.country,
				f.address,
				f.streetNumber,
				f.zipCode,
			].every((v) => !!v)
			return requiredFilled && f.contractAccepted
		},
	},
	methods: {
		onPhotoChange(e: Event) {
			const input = e.target as HTMLInputElement
			const file = input.files?.[0]
			if (!file) return
			const reader = new FileReader()
			reader.onload = () => {
				this.photoPreview = String(reader.result || '')
			}
			reader.readAsDataURL(file)
		},
		submit() {
			// Simula invio: in un'app reale, chiameresti un'API.
			const payload = { ...this.form, photo: this.photoPreview }
			// Per ora, logghiamo e mostriamo un alert.
			// eslint-disable-next-line no-console
			console.log('Submitting payload', payload)
			alert('Form inviato! (demo)')
		},
	},
})
</script>

<style scoped>
/* Layout base */
.page {
	max-width: 980px;
	margin: 0 auto;
	padding: 24px 16px 48px;
	font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
	color: #333;
}
.page-header {
	text-align: center;
	margin-bottom: 24px;
}
.title {
	font-size: 32px;
	font-weight: 600;
	letter-spacing: 0.3px;
}
.subtitle {
	margin-top: 4px;
	font-size: 18px;
	color: #111;
}

/* Pannelli */
.panel {
	background: #fff;
	border: 1px solid #ddd;
	border-radius: 4px;
	margin: 16px 0;
	padding: 16px;
	box-shadow: 0 1px 2px rgba(0,0,0,0.04);
}
.panel-title {
	background: #f2f2f2;
	border: 1px solid #e2e2e2;
	border-radius: 3px;
	padding: 10px 12px;
	margin: -6px -6px 12px;
	font-weight: 600;
}
.alert {
	background: #fff8e5;
	border: 1px solid #f1d78c;
	color: #6a4d0f;
	padding: 10px 12px;
	border-radius: 3px;
	margin-bottom: 12px;
}

/* Foto */
.photo-area {
	display: flex;
	align-items: center;
	gap: 16px;
}
.card-mock {
	width: 360px;
	height: 220px;
	border-radius: 8px;
	background: #fafafa;
	border: 1px solid #ddd;
	box-shadow: 0 2px 6px rgba(0,0,0,0.08);
	position: relative;
	padding: 16px;
}
.barcode {
	position: absolute;
	left: 16px;
	top: 16px;
	width: 24px;
	height: 160px;
	background: repeating-linear-gradient(
		to bottom,
		#222, #222 3px,
		transparent 3px, transparent 6px
	);
	opacity: 0.18;
}
.photo-slot {
	position: absolute;
	right: 20px;
	top: 32px;
	width: 90px;
	height: 110px;
	border: 2px solid #c33;
	border-radius: 4px;
	display: flex;
	align-items: center;
	justify-content: center;
	overflow: hidden;
}
.photo-slot img {
	width: 100%;
	height: 100%;
	object-fit: cover;
}
.photo-placeholder {
	text-transform: lowercase;
	text-align: center;
	font-size: 12px;
	color: #666;
}
.help-link {
	display: inline-block;
	margin-top: 8px;
	font-size: 14px;
	color: #2b6cb0;
	text-decoration: none;
}
.help-link:hover { text-decoration: underline; }

/* Griglie e campi */
.grid { display: grid; gap: 12px; }
.grid-2 { grid-template-columns: 1fr 1fr; }
.grid-3 { grid-template-columns: 1fr 1fr 1fr; }
.grid-4 { grid-template-columns: 1fr 1fr 1fr 1fr; }
.field { display: flex; flex-direction: column; }
.field.wide { grid-column: span 2; }
.field label { font-weight: 600; margin-bottom: 6px; }
.field input,
.field select {
	height: 38px;
	border: 1px solid #d7d7d7;
	border-radius: 3px;
	padding: 6px 10px;
	background: #f9f9f9;
}
.hint { color: #666; font-size: 12px; margin-top: 4px; }
.spacer { visibility: hidden; }

/* Checkbox e azioni */
.checks { display: flex; flex-direction: column; gap: 8px; }
.check { display: flex; align-items: center; gap: 8px; }
.actions { display: flex; justify-content: flex-end; margin-top: 12px; }

/* Bottoni */
.btn {
	display: inline-flex;
	align-items: center;
	justify-content: center;
	height: 38px;
	padding: 0 14px;
	border-radius: 3px;
	border: 1px solid transparent;
	cursor: pointer;
	user-select: none;
}
.btn-primary {
	background: #c00;
	color: #fff;
	border-color: #a00;
}
.btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
.btn-outline {
	background: #fff;
	color: #333;
	border-color: #ccc;
}

.page-footer {
	margin-top: 24px;
	text-align: center;
	color: #888;
	font-size: 12px;
}

/* Responsivo */
@media (max-width: 900px) {
	.grid-4 { grid-template-columns: 1fr 1fr; }
}
@media (max-width: 640px) {
	.grid-3, .grid-2, .grid-4 { grid-template-columns: 1fr; }
	.photo-area { flex-direction: column; align-items: flex-start; }
}
</style>
