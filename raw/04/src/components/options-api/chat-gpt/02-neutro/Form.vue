<template>
	<div class="page">
		<div class="container">
			<h1 class="page-title">New Supporter Card</h1>
			<div class="subtitle">Owner</div>

			<!-- Photo -->
			<section class="panel">
				<div class="panel-header">Photo</div>
				<div class="photo-row">
					<div class="card-preview">
						<div class="card">
							<div class="barcode"></div>
							<div class="photo-box">
								<span>personal<br />photo</span>
							</div>
							<div class="card-text"></div>
						</div>
					</div>
					<div class="photo-actions">
						<button class="btn" type="button" @click="onChooseImage">Choose image</button>
						<div class="help-link">
							<span class="i">i</span>
							<a href="#" @click.prevent>HOW SHOULD MY PHOTO LOOK LIKE?</a>
						</div>
						<input ref="fileInput" type="file" accept="image/*" class="hidden" @change="onFileChange" />
					</div>
				</div>
			</section>

			<!-- Warning -->
			<div class="warning">
				<span class="icon">⚠️</span>
				<span>please make sure your personal data is accurate: no changes can be made once the purchase has been completed.</span>
			</div>

			<!-- Anagraphic data -->
			<section class="panel">
				<div class="panel-header">Anagraphic data</div>
				<div class="grid grid-2">
					<div class="form-field select">
						<label>Gender<span class="req">*</span></label>
						<div class="select-wrap">
							<select v-model="form.gender">
								<option value="">Select</option>
								<option value="M">M</option>
								<option value="F">F</option>
							</select>
							<span class="caret"></span>
						</div>
					</div>
					<div class="form-field">
						<label>First name<span class="req">*</span></label>
						<input type="text" v-model="form.firstName" />
					</div>
					<div class="form-field">
						<label>Last name<span class="req">*</span></label>
						<input type="text" v-model="form.lastName" />
					</div>
					<div class="form-field date">
						<label>Birth date<span class="req">*</span></label>
						<div class="date-wrap">
							<input type="date" v-model="form.birthDate" />
							<span class="calendar"></span>
						</div>
					</div>
				</div>
			</section>

			<!-- Contact -->
			<section class="panel">
				<div class="panel-header">Contact</div>
				<div class="grid grid-2">
					<div class="form-field">
						<label>Email<span class="req">*</span></label>
						<input type="email" v-model="form.email" />
						<div class="hint">*all information regarding the purchase of the CRN card will be sent here</div>
					</div>
					<div class="form-field">
						<label>Phone (mobile)<span class="req">*</span></label>
						<input type="tel" v-model="form.phone" />
						<div class="hint">*this number will be supplied to the courier for delivery.</div>
					</div>
				</div>
			</section>

			<!-- Personal ID Data -->
			<section class="panel">
				<div class="panel-header">Personal ID Data</div>
				<div class="info-banner">
					<span class="icon">⚠️</span>
					<span>please provide a copy of the id matching the information you are going to upload on the following page</span>
				</div>
				<div class="grid grid-4">
					<div class="form-field select">
						<label>Document Type<span class="req">*</span></label>
						<div class="select-wrap">
							<select v-model="form.documentType">
								<option value="">Choose an item</option>
								<option>Identity Card</option>
								<option>Passport</option>
								<option>Driver's License</option>
							</select>
							<span class="caret"></span>
						</div>
					</div>
					<div class="form-field">
						<label>Document Number<span class="req">*</span></label>
						<input type="text" v-model="form.documentNumber" />
					</div>
					<div class="form-field date">
						<label>Document date emitted<span class="req">*</span></label>
						<div class="date-wrap">
							<input type="date" v-model="form.documentDateEmitted" />
							<span class="calendar"></span>
						</div>
					</div>
					<div class="form-field date">
						<label>Document date expire<span class="req">*</span></label>
						<div class="date-wrap">
							<input type="date" v-model="form.documentDateExpire" />
							<span class="calendar"></span>
						</div>
					</div>
				</div>
				<div class="grid grid-4">
					<div class="form-field select">
						<label>Authority<span class="req">*</span></label>
						<div class="select-wrap">
							<select v-model="form.authority">
								<option value="">Choose an item</option>
								<option>Municipality</option>
								<option>Police</option>
								<option>Consulate</option>
							</select>
							<span class="caret"></span>
						</div>
					</div>
				</div>
			</section>

			<!-- Residence address -->
			<section class="panel">
				<div class="panel-header">Residence address</div>
				<div class="grid grid-4">
					<div class="form-field">
						<label>Country<span class="req">*</span></label>
						<input type="text" v-model="form.country" />
					</div>
					<div class="form-field wide">
						<label>Address<span class="req">*</span></label>
						<input type="text" v-model="form.address" />
					</div>
					<div class="form-field">
						<label>Street Number<span class="req">*</span></label>
						<input type="text" v-model="form.streetNumber" />
					</div>
					<div class="form-field">
						<label>Zip Code<span class="req">*</span></label>
						<input type="text" v-model="form.zipCode" />
					</div>
				</div>
				<div class="checks">
					<label class="check">
						<input type="checkbox" v-model="form.homeSameAsResidence" />
						<span>Home address is the same as the residence address</span>
					</label>
					<label class="check">
						<input type="checkbox" v-model="form.shippingSameAsResidence" />
						<span>Shipping address is the same as the residence address</span>
					</label>
				</div>
			</section>

			<!-- CRN Card contract -->
			<section class="panel">
				<div class="panel-header">CRN Card contract</div>
				<div class="contract">
					<label class="check">
						<input type="checkbox" v-model="form.contractRead" />
						<span>
							I confirm that I have read the <a href="#" @click.prevent>"CRN CARD" contract</a>.
						</span>
					</label>
					<div class="hint small">
						This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.
					</div>
				</div>
				<div class="actions">
					<button class="btn primary" type="button" @click="onNext">NEXT</button>
				</div>
			</section>
		</div>
	</div>
	<div class="footer-space"></div>
	<footer class="footer">
		<div class="footer-inner">
			<div class="brand">
				<img alt="AC Milan"  v-if="false" />
				<span class="ac">AC MILAN</span>
			</div>
			<div class="links">
				<a href="#">PARTNERS</a>
				<a href="#">CONTACT</a>
				<a href="#">PRIVACY</a>
				<a href="#">COOKIE POLICY</a>
			</div>
		</div>
	</footer>
</template>

<script>
export default {
	name: 'NewSuppCard',
	data() {
		return {
			form: {
				gender: '',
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
				homeSameAsResidence: false,
				shippingSameAsResidence: false,
				contractRead: false,
				photoFile: null,
			},
		};
	},
	methods: {
		onChooseImage() {
			this.$refs.fileInput && this.$refs.fileInput.click();
		},
		onFileChange(e) {
			const file = e.target.files && e.target.files[0];
			if (file) {
				this.form.photoFile = file;
			}
		},
		onNext() {
			// Minimal validation to reflect required states
			const required = [
				'gender',
				'firstName',
				'lastName',
				'birthDate',
				'email',
				'phone',
				'documentType',
				'documentNumber',
				'documentDateEmitted',
				'documentDateExpire',
				'authority',
				'country',
				'address',
				'streetNumber',
				'zipCode',
			];
			const missing = required.filter((k) => !this.form[k]);
			if (missing.length || !this.form.contractRead) {
				alert('Please complete all required fields and confirm the contract.');
				return;
			}
			alert('Form valido – procedere al passo successivo.');
		},
	},
};
</script>

<style scoped>
/* Layout */
.page {
	background: #fff;
}
.container {
	max-width: 1100px;
	margin: 0 auto;
	padding: 32px 24px 120px;
}
.page-title {
	font-size: 36px;
	font-weight: 600;
	color: #1a1a1a;
	margin: 12px 0 8px;
}
.subtitle {
	font-size: 22px;
	color: #222;
	margin-bottom: 12px;
}

/* Panels */
.panel {
	border: 1px solid #e5e5e5;
	border-radius: 4px;
	margin-bottom: 24px;
	background: #fafafa;
}
.panel-header {
	background: #f0f0f0;
	border-bottom: 1px solid #e5e5e5;
	padding: 12px 16px;
	font-size: 18px;
	color: #333;
}

/* Photo */
.photo-row {
	display: flex;
	gap: 24px;
	padding: 20px;
	align-items: center;
}
.card-preview {
	flex: 0 0 340px;
}
.card {
	width: 320px;
	height: 200px;
	background: #fff;
	border-radius: 8px;
	box-shadow: 0 8px 16px rgba(0,0,0,0.2);
	border: 1px solid #ddd;
	position: relative;
	padding: 14px;
}
.barcode {
	position: absolute;
	left: 12px;
	top: 14px;
	bottom: 14px;
	width: 18px;
	background: repeating-linear-gradient(
		to bottom,
		#000 0,
		#000 3px,
		#fff 3px,
		#fff 6px
	);
}
.photo-box {
	position: absolute;
	right: 14px;
	top: 14px;
	width: 80px;
	height: 90px;
	border: 2px solid #c00;
	display: grid;
	place-items: center;
	text-align: center;
	font-size: 12px;
	color: #333;
}
.card-text {
	position: absolute;
	left: 40px;
	right: 14px;
	bottom: 14px;
	height: 48px;
	background: #f4f4f4;
}
.photo-actions .btn {
	padding: 10px 16px;
	border: 1px solid #ccc;
	background: #fff;
	color: #333;
	border-radius: 4px;
	cursor: pointer;
}
.photo-actions .btn:hover { background: #f6f6f6; }
.hidden { display: none; }
.help-link { margin-top: 12px; display: flex; align-items: center; gap: 8px; }
.help-link .i {
	width: 20px; height: 20px; border-radius: 50%; background: #2b7; color: #fff;
	display: grid; place-items: center; font-weight: 700; font-size: 12px;
}
.help-link a { color: #2b7; text-decoration: none; font-weight: 600; }

/* Warning */
.warning {
	display: flex;
	gap: 8px;
	align-items: center;
	background: #fff5d6;
	border: 1px solid #f3d48a;
	color: #8a6d3b;
	padding: 12px 14px;
	border-radius: 4px;
	margin: 12px 0 16px;
}
.warning .icon { font-size: 18px; }

/* Grid & fields */
.grid { padding: 16px; display: grid; gap: 16px; }
.grid-2 { grid-template-columns: 1fr 1fr; }
.grid-4 { grid-template-columns: 1fr 2fr 1fr 1fr; }
.grid .wide { grid-column: span 2; }

.form-field label {
	display: block;
	font-size: 14px;
	color: #333;
	margin-bottom: 6px;
}
.req { color: #c00; margin-left: 4px; }
.form-field input, .form-field select {
	width: 100%;
	height: 40px;
	border: 1px solid #d7d7d7;
	border-radius: 2px;
	background: #fff;
	padding: 8px 10px;
	font-size: 14px;
}
.hint { font-size: 12px; color: #777; margin-top: 6px; }
.hint.small { font-size: 11px; }

/* Select */
.select-wrap { position: relative; }
.select-wrap select { appearance: none; -webkit-appearance: none; }
.select-wrap .caret {
	position: absolute; right: 10px; top: 50%; transform: translateY(-50%);
	width: 0; height: 0; border-left: 6px solid transparent; border-right: 6px solid transparent; border-top: 6px solid #999;
}

/* Date */
.date-wrap { position: relative; }
.date-wrap .calendar {
	position: absolute; right: 10px; top: 50%; transform: translateY(-50%);
	width: 18px; height: 18px; background: #c00; border-radius: 2px;
}

/* Info banner */
.info-banner {
	display: flex; gap: 8px; align-items: center; margin: 14px; padding: 10px 12px;
	background: #fff5d6; border: 1px solid #f3d48a; color: #8a6d3b; border-radius: 4px;
}

/* Checks */
.checks { padding: 0 16px 16px; display: grid; gap: 10px; }
.check { display: flex; gap: 8px; align-items: flex-start; color: #333; }
.check input { margin-top: 4px; }

/* Actions */
.actions { display: flex; justify-content: flex-end; padding: 16px; }
.btn.primary {
	background: #c00; color: #fff; border: none; border-radius: 2px; padding: 10px 18px; cursor: pointer; font-weight: 600;
}
.btn.primary:hover { background: #a00; }

/* Footer (approximation) */
.footer-space { height: 60px; }
.footer {
	background: #111; color: #fff; padding: 24px 0; border-top: 4px solid #c00;
}
.footer-inner { max-width: 1100px; margin: 0 auto; padding: 0 24px; display: flex; justify-content: space-between; align-items: center; }
.footer .links a { color: #ccc; text-decoration: none; margin-right: 16px; }
.footer .links a:hover { color: #fff; }
.brand .ac { font-weight: 700; letter-spacing: 1px; }

/* Responsive tweaks */
@media (max-width: 900px) {
	.grid-4 { grid-template-columns: 1fr 1fr; }
	.grid .wide { grid-column: span 2; }
	.photo-row { flex-direction: column; align-items: flex-start; }
}
</style>

