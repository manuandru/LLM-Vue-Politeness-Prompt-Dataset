<script>
export default {
  data() {
    return {
      formData: {
        nome: '',
        cognome: '',
        numeroCarta: '',
        username: '',
        password: '',
        confirmPassword: ''
      },
      isRobotChecked: false
    };
  },
  methods: {
    handleRegister() {
      console.log("Dati inviati:", this.formData);
    },
    handleCancel() {
      Object.keys(this.formData).forEach(key => this.formData[key] = '');
      this.isRobotChecked = false;
    }
  }
};
</script>

<template>
  <div class="page-container">
    <div class="form-wrapper">
      <h1 class="main-title"><strong>Carta Fìdaty</strong></h1>
      <p class="mandatory-notice">* I campi contrassegnati con asterisco sono obbligatori.</p>

      <form @submit.prevent="handleRegister">
        <section class="form-section">
          <h2 class="section-title">DATI DELLA TUA CARTA FÌDATY</h2>
          <div class="grid-layout">
            <div class="input-group half-width">
              <input type="text" id="nome" v-model="formData.nome" placeholder=" " required />
              <label for="nome">Nome:*</label>
            </div>
            <div class="input-group half-width">
              <input type="text" id="cognome" v-model="formData.cognome" placeholder=" " required />
              <label for="cognome">Cognome:*</label>
            </div>
            <div class="input-group half-width">
              <input type="text" id="numero" v-model="formData.numeroCarta" placeholder=" " />
              <label for="numero">Inserisci numero carta fidaty</label>
            </div>
          </div>
        </section>

        <section class="form-section">
          <h2 class="section-title">CREDENZIALI PER ACCESSO</h2>
          <div class="grid-layout">
            <div class="input-group half-width">
              <input type="text" id="username" v-model="formData.username" placeholder=" " required />
              <label for="username">Nome Utente:*</label>
            </div>
            <div class="input-group half-width">
              <input type="password" id="password" v-model="formData.password" placeholder=" " required />
              <label for="password">Password:*</label>
            </div>
            <div class="input-group half-width">
              <input type="password" id="confirmPassword" v-model="formData.confirmPassword" placeholder=" " required />
              <label for="confirmPassword">Conferma Password:*</label>
            </div>
            <p class="password-hint">
              Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola, 1 numero, 1 carattere speciale
            </p>
          </div>
        </section>

        <section class="form-section captcha-section">
          <div class="captcha-box">
            <input type="checkbox" id="captcha" v-model="isRobotChecked" />
            <label for="captcha">Non sono un robot</label>
          </div>
          <div class="button-group">
            <button type="button" class="btn btn-cancel" @click="handleCancel">ANNULLA</button>
            <button type="submit" class="btn btn-submit">REGISTRATI</button>
          </div>
        </section>
      </form>

      <footer class="footer">
        <p>Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati - P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie</p>
      </footer>
    </div>
  </div>
</template>

<style scoped>
:root {
  --esselunga-blue: #003366;
  --light-grey: #f2f2f2;
  --dark-grey: #666;
}

.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
  font-family: Arial, sans-serif;
  background-color: #fff;
}

.form-wrapper {
  width: 100%;
  max-width: 800px;
}

.main-title {
  text-align: center;
  color: #333;
  font-size: 2rem;
  margin-bottom: 10px;
}

.mandatory-notice {
  text-align: left;
  font-size: 0.8rem;
  margin-bottom: 20px;
  color: #333;
}

.form-section {
  background-color: #f2f2f2;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 25px;
}

.section-title {
  font-size: 1rem;
  font-weight: bold;
  color: #333;
  margin-bottom: 20px;
}

.grid-layout {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.input-group {
  position: relative;
  width: 100%;
}

.input-group input {
  width: 100%;
  padding: 20px 10px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
  text-align: center;
  font-size: 1rem;
  color: #003366;
}

.input-group label {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #003366;
  pointer-events: none;
  transition: all 0.2s ease;
  font-size: 1rem;
  white-space: nowrap;
}

/* Effetto Floating Label */
.input-group input:focus + label,
.input-group input:not(:placeholder-shown) + label {
  top: 8px;
  left: 10px;
  transform: translate(0, 0);
  font-size: 0.75rem;
  font-weight: bold;
}

.input-group input:focus,
.input-group input:not(:placeholder-shown) {
  text-align: left;
}

.password-hint {
  font-size: 0.75rem;
  color: #555;
  width: 100%;
  margin-top: 5px;
}

.captcha-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.captcha-box {
  display: flex;
  align-items: center;
  background: white;
  padding: 15px 25px;
  border: 1px solid #d3d3d3;
  border-radius: 4px;
  margin-bottom: 20px;
}

.captcha-box input {
  margin-right: 15px;
  transform: scale(1.5);
}

.button-group {
  display: flex;
  gap: 20px;
  width: 100%;
  justify-content: center;
}

.btn {
  padding: 12px 30px;
  border-radius: 25px;
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #003366;
  min-width: 150px;
  transition: opacity 0.2s;
}

.btn-cancel {
  background-color: #f2f2f2;
  color: #003366;
}

.btn-submit {
  background-color: #003366;
  color: #f2f2f2;
}

.footer {
  margin-top: 30px;
  text-align: center;
  font-size: 0.75rem;
  color: #666;
}

/* Media Query per Desktop */
@media (min-width: 768px) {
  .half-width {
    width: calc(50% - 7.5px);
  }
}

/* Mobile specific labels should stay centered if preferred, but CSS above handles responsive stacking */
@media (max-width: 767px) {
  .button-group {
    flex-direction: column;
    align-items: center;
  }
  .btn {
    width: 100%;
  }
}
</style>