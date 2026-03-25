<template>
  <div
    style="
      max-width: 800px;
      margin: 0 auto;
      padding: 20px;
      font-family: Arial, sans-serif;
    "
  >
    <!-- Header con linea rossa -->
    <div
      style="
        border-top: 3px solid #dc143c;
        padding-top: 10px;
        margin-bottom: 20px;
      "
    >
      <h2 style="color: #dc143c; text-align: center; margin: 0">
        Modulo di pre-iscrizione
      </h2>
    </div>

    <!-- Nota informativa -->
    <div
      style="
        margin-bottom: 25px;
        font-size: 14px;
        line-height: 1.6;
        color: #333;
      "
    >
      <p>
        L'asterisco rosso
        <span style="color: #dc143c; font-weight: bold">*</span> indica che il
        campo è obbligatorio per poter effettuare questa pre-iscrizione online
        ed essere contattato. Tutte le informazioni sul trattamento dei dati
        personali che inserisci sono presenti nell'<a
          href="#"
          style="color: #0066cc; text-decoration: underline"
          >informativa specifica</a
        >, che puoi leggere
        <a href="#" style="color: #0066cc; text-decoration: underline">QUI</a>.
      </p>
    </div>

    <!-- Form -->
    <form @submit.prevent="handleSubmit">
      <!-- Prima riga: Nome, Cognome, Età -->
      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Nome <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.nome"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Cognome <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.cognome"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Età (da 18 a 59) <span style="color: #dc143c">*</span>
          </label>
          <input
            type="number"
            v-model="formData.eta"
            min="18"
            max="59"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
      </div>

      <!-- Seconda riga: Data di nascita, Luogo di nascita -->
      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Data di nascita (anno-mese-giorno)
            <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.dataNascita"
            placeholder="Scrivi AAAA-MM-GG o seleziona sotto"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 13px;
              box-sizing: border-box;
            "
          />
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Luogo di nascita <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.luogoNascita"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
      </div>

      <!-- Terza riga: Codice Fiscale, Telefono, Email -->
      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Codice Fiscale <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.codiceFiscale"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Telefono <span style="color: #dc143c">*</span>
          </label>
          <input
            type="tel"
            v-model="formData.telefono"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Email <span style="color: #dc143c">*</span>
          </label>
          <input
            type="email"
            v-model="formData.email"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
      </div>

      <!-- Quarta riga: Indirizzo, CAP, N. civico -->
      <div
        style="
          display: grid;
          grid-template-columns: 2fr 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Indirizzo <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.indirizzo"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            CAP <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.cap"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            n. civico <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.civico"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
      </div>

      <!-- Quinta riga: Comune, Provincia -->
      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Comune di <span style="color: #dc143c">*</span>
          </label>
          <input
            type="text"
            v-model="formData.comune"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              box-sizing: border-box;
            "
          />
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Provincia / Comprensorio in cui vorresti donare
            <span style="color: #dc143c">*</span>
          </label>
          <select
            v-model="formData.provincia"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              background-color: white;
              box-sizing: border-box;
            "
          >
            <option value="BOLOGNA">BOLOGNA</option>
            <option value="MODENA">MODENA</option>
            <option value="FERRARA">FERRARA</option>
            <option value="REGGIO EMILIA">REGGIO EMILIA</option>
          </select>
        </div>
      </div>

      <!-- Sesta riga: Genere, Come ci hai conosciuto -->
      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            maschio o femmina? <span style="color: #dc143c">*</span>
          </label>
          <select
            v-model="formData.genere"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              background-color: white;
              box-sizing: border-box;
            "
          >
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>
        <div>
          <label
            style="
              display: block;
              font-size: 13px;
              color: #666;
              margin-bottom: 5px;
            "
          >
            Come ci hai conosciuto? (utile a fini statistici)
            <span style="color: #dc143c">*</span>
          </label>
          <select
            v-model="formData.conoscenza"
            required
            style="
              width: 100%;
              padding: 8px;
              border: 1px solid #ccc;
              border-radius: 3px;
              font-size: 14px;
              background-color: white;
              box-sizing: border-box;
            "
          >
            <option value="">Seleziona...</option>
            <option value="amici">Amici/Conoscenti</option>
            <option value="social">Social Media</option>
            <option value="web">Sito Web</option>
            <option value="evento">Eventi/Stand</option>
            <option value="altro">Altro</option>
          </select>
        </div>
      </div>

      <!-- Settima riga: Centro di Raccolta -->
      <div style="margin-bottom: 15px">
        <label
          style="
            display: block;
            font-size: 13px;
            color: #666;
            margin-bottom: 5px;
          "
        >
          Centro di Raccolta in cui vorresti donare
          <span style="color: #dc143c">*</span>
        </label>
        <select
          v-model="formData.centroRaccolta"
          required
          style="
            width: 100%;
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 3px;
            font-size: 14px;
            background-color: white;
            box-sizing: border-box;
          "
        >
          <option value="BAZZANO - Ospedale Don Dossetti">
            BAZZANO - Ospedale Don Dossetti
          </option>
          <option value="BOLOGNA - Centro Trasfusionale">
            BOLOGNA - Centro Trasfusionale
          </option>
          <option value="IMOLA - Ospedale Santa Maria della Scaletta">
            IMOLA - Ospedale Santa Maria della Scaletta
          </option>
        </select>
      </div>

      <!-- Accettazione GDPR -->
      <div style="margin-bottom: 15px">
        <label
          style="
            display: block;
            font-size: 13px;
            color: #666;
            margin-bottom: 8px;
          "
        >
          Accettazione (GDPR) <span style="color: #dc143c">*</span>
        </label>
        <div style="display: flex; align-items: flex-start">
          <input
            type="checkbox"
            v-model="formData.gdprAccepted"
            required
            style="margin-top: 3px; margin-right: 8px; cursor: pointer"
          />
          <span style="font-size: 13px; color: #333; line-height: 1.5">
            Ho preso visione e accetto quanto contenuto nell'<a
              href="#"
              style="color: #0066cc; text-decoration: underline"
              >Informativa sulla Privacy</a
            >
            e pertanto autorizzo l'Avis alla raccolta e al trattamento dei dati
            presenti nella domanda.
          </span>
        </div>
      </div>

      <!-- reCAPTCHA -->
      <div style="margin-bottom: 25px">
        <div
          style="
            display: flex;
            align-items: center;
            border: 1px solid #ccc;
            border-radius: 3px;
            padding: 12px;
            background-color: #f9f9f9;
          "
        >
          <input
            type="checkbox"
            v-model="formData.captchaAccepted"
            required
            style="margin-right: 10px; cursor: pointer"
          />
          <span style="font-size: 14px; color: #333"
            >Je ne suis pas un robot</span
          >
          <div
            style="
              margin-left: auto;
              text-align: right;
              font-size: 10px;
              color: #999;
            "
          >
            <div style="margin-bottom: 2px">reCAPTCHA</div>
            <div>
              <a href="#" style="color: #0066cc; text-decoration: none"
                >Privacy</a
              >
              <span style="margin: 0 3px">-</span>
              <a href="#" style="color: #0066cc; text-decoration: none"
                >Condizioni</a
              >
            </div>
          </div>
        </div>
      </div>

      <!-- Submit Button -->
      <div style="text-align: center">
        <button
          type="submit"
          style="
            background-color: #0066cc;
            color: white;
            font-weight: bold;
            padding: 12px 30px;
            border: none;
            border-radius: 3px;
            cursor: pointer;
            font-size: 15px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
          "
          @mouseover="$event.target.style.backgroundColor = '#0052a3'"
          @mouseout="$event.target.style.backgroundColor = '#0066cc'"
        >
          <span style="font-size: 18px">👍</span>
          <span>Invio</span>
        </button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "AvisForm",
  data() {
    return {
      formData: {
        nome: "",
        cognome: "",
        eta: "",
        dataNascita: "",
        luogoNascita: "",
        codiceFiscale: "",
        telefono: "",
        email: "",
        indirizzo: "",
        cap: "40121",
        civico: "",
        comune: "",
        provincia: "BOLOGNA",
        genere: "maschio",
        conoscenza: "",
        centroRaccolta: "BAZZANO - Ospedale Don Dossetti",
        gdprAccepted: false,
        captchaAccepted: false,
      },
    };
  },
  methods: {
    handleSubmit() {
      console.log("Form data:", this.formData);
      alert("Modulo inviato! (Vedi console per i dati)");
    },
  },
};
</script>
