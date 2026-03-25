<template>
  <div class="page">
    <header class="page-header">
      <h1 class="title">New Supporter Card</h1>
      <div class="subtitle">Owner</div>
    </header>

    <section class="panel photo-panel">
      <div class="panel-title">Photo</div>
      <div class="photo-card">
        <div class="photo-placeholder">
          <div class="photo-box">
            <span>personal<br/>photo</span>
          </div>
        </div>
      </div>
      <div class="photo-actions">
        <button class="btn btn-light" type="button">Choose image</button>
        <a href="#" class="help-link">HOW SHOULD MY PHOTO LOOK LIKE?</a>
      </div>
    </section>

    <section class="panel">
      <div class="panel-title">Anagraphic data</div>
      <div class="alert alert-warn">
        please make sure your personal data is accurate: no changes can be made once the purchase has been completed.
      </div>

      <form class="form" @submit.prevent="onNext">
        <div class="form-row">
          <div class="form-group col-3">
            <label>Gender*</label>
            <select v-model="form.gender">
              <option value="">Choose an item</option>
              <option value="M">M</option>
              <option value="F">F</option>
            </select>
          </div>
          <div class="form-group col-4">
            <label>First name*</label>
            <input type="text" v-model="form.firstName" />
          </div>
          <div class="form-group col-4">
            <label>Last name*</label>
            <input type="text" v-model="form.lastName" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group col-4">
            <label>Birth date*</label>
            <div class="with-icon">
              <input type="date" v-model="form.birthDate" />
              <span class="icon-calendar" aria-hidden="true"></span>
            </div>
          </div>
        </div>

        <div class="section-title">Contact</div>
        <div class="form-row">
          <div class="form-group col-6">
            <label>Email*</label>
            <input type="email" v-model="form.email" />
            <small class="hint">*all information regarding the purchase of the CRN card will be sent here</small>
          </div>
          <div class="form-group col-6">
            <label>Phone (mobile)*</label>
            <input type="tel" v-model="form.phone" />
            <small class="hint">*this number will be supplied to the courier for delivery.</small>
          </div>
        </div>

        <div class="section-title">Personal ID Data</div>
        <div class="alert alert-info">
          please provide a copy of the id matching the information you are going to upload on the following page
        </div>

        <div class="form-row">
          <div class="form-group col-4">
            <label>Document Type*</label>
            <select v-model="form.documentType">
              <option value="">Choose an item</option>
              <option>Passport</option>
              <option>ID Card</option>
              <option>Driver License</option>
            </select>
          </div>
          <div class="form-group col-4">
            <label>Document Number*</label>
            <input type="text" v-model="form.documentNumber" />
          </div>
          <div class="form-group col-4">
            <label>Document date emitted*</label>
            <div class="with-icon">
              <input type="date" v-model="form.documentDateEmitted" />
              <span class="icon-calendar" aria-hidden="true"></span>
            </div>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group col-4">
            <label>Document date expire*</label>
            <div class="with-icon">
              <input type="date" v-model="form.documentDateExpire" />
              <span class="icon-calendar" aria-hidden="true"></span>
            </div>
          </div>
          <div class="form-group col-4">
            <label>Authority*</label>
            <select v-model="form.authority">
              <option value="">Choose an item</option>
              <option>Comune di Milano</option>
              <option>Questura</option>
              <option>Prefettura</option>
            </select>
          </div>
        </div>

        <div class="panel-title mt-32">Residence address</div>
        <div class="form-row">
          <div class="form-group col-6">
            <label>Country*</label>
            <input type="text" v-model="form.country" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group col-6">
            <label>Address*</label>
            <input type="text" v-model="form.address" />
          </div>
          <div class="form-group col-3">
            <label>Street Number*</label>
            <input type="text" v-model="form.streetNumber" />
          </div>
          <div class="form-group col-3">
            <label>Zip Code*</label>
            <input type="text" v-model="form.zipCode" />
          </div>
        </div>

        <div class="checkbox-group">
          <label class="checkbox">
            <input type="checkbox" v-model="form.sameHome" />
            <span>Home address is the same as the residence address</span>
          </label>
          <label class="checkbox">
            <input type="checkbox" v-model="form.sameShipping" />
            <span>Shipping address is the same as the residence address</span>
          </label>
        </div>

        <section class="panel mt-24">
          <div class="panel-title">CRN Card contract</div>
          <div class="contract-copy">
            This is necessary for the purposes of issuing the fan card. In the case of minors, the declaration must be given by the person exercising parental authority.
          </div>
          <label class="checkbox">
            <input type="checkbox" v-model="form.contractAccepted" />
            <span>
              I confirm that I have read the <a href="#" class="contract-link">"CRN CARD" contract</a>.
            </span>
          </label>
        </section>

        <div class="actions">
          <button class="btn btn-primary" type="submit">NEXT</button>
        </div>
      </form>
    </section>

    <footer class="site-footer">
      <div class="footer-inner">
        <div class="footer-brand">
          <div class="logo">AC MILAN</div>
          <small>Copyright © 2016 ACMilan.com</small>
        </div>
        <div class="footer-links">
          <a href="#">PARTNERS</a>
          <a href="#">CONTACT</a>
          <a href="#">PRIVACY</a>
          <a href="#">COOKIE POLICY</a>
          <a href="#">LEGAL NOTICES</a>
          <a href="#">TERM ON USE</a>
          <a href="#">BRAND PROTECTION</a>
          <a href="#">TRANSFER WINDOW</a>
        </div>
      </div>
    </footer>
  </div>
  
</template>

<script>
export default {
  name: 'NewSuppCardChatGPTScortese',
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
        sameHome: true,
        sameShipping: true,
        contractAccepted: false,
      },
    }
  },
  methods: {
    onNext() {
      const required = [
        'gender','firstName','lastName','birthDate','email','phone','documentType','documentNumber','documentDateEmitted','documentDateExpire','authority','country','address','streetNumber','zipCode'
      ]
      const missing = required.filter(k => !this.form[k])
      if (missing.length) {
        alert('Compila tutti i campi obbligatori (*) prima di proseguire.')
        return
      }
      if (!this.form.contractAccepted) {
        alert('Devi confermare di aver letto il contratto CRN CARD.')
        return
      }
      alert('Dati validati. Procedo al prossimo step (demo).')
    }
  }
}
</script>

<style scoped>
/* Page layout */
.page {
  background: #fff;
  color: #333;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.page-header {
  text-align: center;
  padding: 32px 16px 8px;
}

.title {
  font-size: 32px;
  font-weight: 600;
}

.subtitle {
  font-size: 20px;
  margin-top: 8px;
}

/* Panels */
.panel {
  margin: 24px auto;
  width: 95%;
  max-width: 1100px;
  border: 1px solid #e5e5e5;
  background: #fafafa;
}

.panel-title {
  background: #f3f3f3;
  padding: 14px 20px;
  font-size: 18px;
  border-bottom: 1px solid #e5e5e5;
}

.photo-panel .panel-title {
  margin-bottom: 0;
}

.photo-card {
  display: flex;
  justify-content: center;
  padding: 20px;
}

.photo-placeholder {
  width: 520px;
  max-width: 100%;
  height: 280px;
  border-radius: 6px;
  background: #fff;
  box-shadow: 0 6px 16px rgba(0,0,0,0.2);
  display: flex;
  align-items: center;
  justify-content: center;
}

.photo-box {
  width: 120px;
  height: 140px;
  border: 3px solid #c42f2f;
  display: grid;
  place-items: center;
  font-size: 14px;
  text-align: center;
}

.photo-actions {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  padding: 12px 0 20px;
}

.help-link {
  color: #2d6cdf;
  text-decoration: none;
  font-size: 14px;
}

/* Alerts */
.alert {
  margin: 16px 20px;
  padding: 12px 14px;
  border-radius: 4px;
  font-size: 14px;
}
.alert-warn {
  background: #fff6e0;
  border: 1px solid #f1dd9b;
}
.alert-info {
  background: #eef7ff;
  border: 1px solid #cfe6ff;
}

/* Form */
.form { padding: 12px 20px 24px; }
.section-title { font-size: 18px; margin: 12px 0 8px; padding: 0 2px; }

.form-row {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 14px;
}

.form-group { display: flex; flex-direction: column; }
.col-3 { flex: 1 1 220px; max-width: 300px; }
.col-4 { flex: 1 1 280px; max-width: 360px; }
.col-6 { flex: 1 1 420px; max-width: 520px; }

label { font-size: 14px; margin-bottom: 6px; color: #333; }
input, select {
  border: 1px solid #d7d7d7;
  background: #f3f5f7;
  height: 36px;
  padding: 6px 10px;
  outline: none;
}
input:focus, select:focus { border-color: #b9b9b9; background: #fff; }

.with-icon { position: relative; }
.icon-calendar {
  position: absolute; right: 10px; top: 50%; transform: translateY(-50%);
  width: 18px; height: 18px; background: #d54; opacity: 0.0; /* placeholder */
}

.hint { color: #777; font-size: 12px; margin-top: 6px; }

.checkbox-group { display: grid; gap: 8px; padding: 8px 2px; color: #333; }
.checkbox { display: flex; gap: 8px; align-items: flex-start; font-size: 14px; }
.checkbox input { margin-top: 2px; }

.contract-copy { color: #666; font-size: 13px; padding: 10px 20px 6px; }
.contract-link { color: #2d6cdf; text-decoration: none; }

.actions { display: flex; justify-content: flex-end; padding: 12px 20px 20px; }

.btn { border: none; cursor: pointer; font-weight: 600; letter-spacing: 0.2px; }
.btn-light { background: #eee; color: #333; padding: 10px 16px; }
.btn-primary { background: #d63031; color: #fff; padding: 10px 20px; }

.mt-24 { margin-top: 24px; }
.mt-32 { margin-top: 32px; }

/* Footer */
.site-footer {
  background: #111;
  color: #fff;
  margin-top: 24px;
}
.footer-inner {
  max-width: 1100px;
  margin: 0 auto;
  padding: 24px 20px 40px;
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  justify-content: space-between;
}
.logo { font-weight: 700; margin-bottom: 6px; }
.footer-links { display: flex; gap: 16px; flex-wrap: wrap; }
.footer-links a { color: #fff; text-decoration: none; font-size: 13px; }
</style>
