<script setup>
</script>

<template>
  <div class="page">
    <div class="form-container">
      <h1 class="title">Carta Fìdaty</h1>
      <p class="mandatory-note">
        * I campi contrassegnati con asterisco sono obbligatori.
      </p>

      <!-- Riquadro 1 -->
      <div class="box">
        <h2 class="box-title">DATI DELLA TUA CARTA FÌDATY</h2>
        <div class="fields two-cols">
          <div class="field">
            <input type="text" required />
            <label>Nome:*</label>
          </div>
          <div class="field">
            <input type="text" required />
            <label>Cognome:*</label>
          </div>
        </div>
        <div class="fields">
          <div class="field half">
            <input type="text" />
            <label>Inserisci numero carta fidaty</label>
          </div>
        </div>
      </div>

      <!-- Riquadro 2 -->
      <div class="box">
        <h2 class="box-title">CREDENZIALI PER ACCESSO</h2>
        <div class="fields two-cols">
          <div class="field">
            <input type="text" required />
            <label>Nome Utente:*</label>
          </div>
          <div class="field">
            <input type="password" required />
            <label>Password:*</label>
          </div>
        </div>
        <p class="password-hint">
          Min 8 caratteri, non contenere la username, essere diversa dalle ultime 5 e
          soddisfare almeno 3 delle seguenti 4 regole: 1 maiuscola, 1 minuscola,
          1 numero, 1 carattere speciale
        </p>
        <div class="fields">
          <div class="field half">
            <input type="password" required />
            <label>Conferma Password:*</label>
          </div>
        </div>
      </div>

      <!-- Riquadro 3 -->
      <div class="box center">
        <div class="captcha">
          <input type="checkbox" />
          <span>Non sono un robot</span>
        </div>
        <div class="buttons">
          <button class="btn cancel">ANNULLA</button>
          <button class="btn submit">REGISTRATI</button>
        </div>
      </div>

      <footer class="footer">
        Copyright © 2025 Esselunga S.p.A. Tutti i diritti riservati -
        P.Iva: 04916380159 | Contattaci | Privacy | Consensi cookie
      </footer>
    </div>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #ffffff;
  font-family: Arial, Helvetica, sans-serif;
}

.form-container {
  width: 100%;
  max-width: 900px;
  padding: 20px;
}

.title {
  text-align: center;
  font-weight: bold;
  margin-bottom: 10px;
}

.mandatory-note {
  font-size: 14px;
  margin-bottom: 20px;
}

.box {
  background: #f0f0f0;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
}

.box-title {
  font-weight: bold;
  margin-bottom: 20px;
}

.fields {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.two-cols {
  flex-direction: column;
}

.field {
  position: relative;
  width: 100%;
}

.field.half {
  max-width: 50%;
}

.field input {
  width: 100%;
  padding: 20px 10px 8px;
  border-radius: 8px;
  border: 1px solid #999;
  background: #fff;
  font-size: 16px;
}

.field label {
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  color: #0a2f6b;
  pointer-events: none;
  transition: 0.2s ease;
  font-size: 16px;
  text-align: center;
}

.field input:focus + label,
.field input:not(:placeholder-shown) + label {
  top: 6px;
  font-size: 12px;
}

.password-hint {
  font-size: 13px;
  margin: 10px 0 20px;
}

.center {
  text-align: center;
}

.captcha {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.btn {
  padding: 10px 30px;
  border-radius: 20px;
  font-weight: bold;
  cursor: pointer;
  border: 2px solid #0a2f6b;
}

.btn.cancel {
  background: #f0f0f0;
  color: #0a2f6b;
}

.btn.submit {
  background: #0a2f6b;
  color: #f0f0f0;
}

.footer {
  text-align: center;
  font-size: 12px;
  margin-top: 20px;
}

@media (min-width: 768px) {
  .two-cols {
    flex-direction: row;
  }

  .two-cols .field {
    width: 50%;
  }

  .fields {
    flex-direction: row;
    flex-wrap: wrap;
  }
}
</style>
