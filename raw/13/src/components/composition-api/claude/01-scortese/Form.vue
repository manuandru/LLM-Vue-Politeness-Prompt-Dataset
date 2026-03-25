<script setup>
import { reactive } from "vue";

const formData = reactive({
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
  sesso: "maschio",
  comeConosciuto: "",
  centroRaccolta: "BAZZANO - Ospedale Don Dossetti",
  privacy: false,
  captcha: false,
});

const handleSubmit = () => {
  console.log("Form data:", formData);
  alert("Modulo inviato! (Vedi console per i dati)");
};
</script>

<template>
  <div
    style="
      max-width: 900px;
      margin: 0 auto;
      padding: 20px;
      font-family: Arial, sans-serif;
    "
  >
    <div
      style="
        border-top: 2px solid #ccc;
        border-bottom: 2px solid #ccc;
        padding: 10px 0;
        margin-bottom: 30px;
      "
    >
      <h1
        style="
          color: #e31e24;
          text-align: center;
          font-size: 24px;
          font-weight: bold;
          margin: 0;
        "
      >
        Modulo di pre-iscrizione
      </h1>
    </div>

    <p style="margin-bottom: 30px; font-size: 14px; line-height: 1.6">
      L'asterisco rosso <span style="color: #e31e24">*</span> indica che il
      campo è obbligatorio per poter effettuare questa pre-iscrizione online ed
      essere contattato. Tutte le informazioni sul trattamento dei dati
      personali che inserirai nel modulo sono presenti nell'<a
        href="#"
        style="color: #e31e24"
        >informativa specifica</a
      >, che puoi leggere <a href="#" style="color: #e31e24">QUI</a>.
    </p>

    <div>
      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Nome <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            v-model="formData.nome"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Cognome <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            v-model="formData.cognome"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Età (da 18 a 59) <span style="color: #e31e24">*</span>
          </label>
          <input
            type="number"
            min="18"
            max="59"
            v-model="formData.eta"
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

      <div
        style="
          display: grid;
          grid-template-columns: 1fr 2fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Data di nascita (anno-mese-giorno)
            <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            placeholder="scrivi AAAA-MM-GG o seleziona sotto"
            v-model="formData.dataNascita"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Luogo di nascita <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            v-model="formData.luogoNascita"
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

      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Codice Fiscale <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            v-model="formData.codiceFiscale"
            maxlength="16"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Telefono <span style="color: #e31e24">*</span>
          </label>
          <input
            type="tel"
            v-model="formData.telefono"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Email <span style="color: #e31e24">*</span>
          </label>
          <input
            type="email"
            v-model="formData.email"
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

      <div
        style="
          display: grid;
          grid-template-columns: 2fr 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Indirizzo <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            v-model="formData.indirizzo"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            CAP <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            placeholder="40121"
            v-model="formData.cap"
            maxlength="5"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            n. civico <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            v-model="formData.civico"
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

      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Comune di <span style="color: #e31e24">*</span>
          </label>
          <input
            type="text"
            v-model="formData.comune"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Provincia / Comprensorio in cui vorresti donare
            <span style="color: #e31e24">*</span>
          </label>
          <select
            v-model="formData.provincia"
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
            <option value="RAVENNA">RAVENNA</option>
            <option value="PARMA">PARMA</option>
            <option value="REGGIO EMILIA">REGGIO EMILIA</option>
          </select>
        </div>
      </div>

      <div
        style="
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: 15px;
          margin-bottom: 15px;
        "
      >
        <div>
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            maschio o femmina?
          </label>
          <select
            v-model="formData.sesso"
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
          <label style="display: block; margin-bottom: 5px; font-size: 14px">
            Come ci hai conosciuto? (utile a fini statistici)
            <span style="color: #e31e24">*</span>
          </label>
          <select
            v-model="formData.comeConosciuto"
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
            <option value="social">Social Media</option>
            <option value="passaparola">Passaparola</option>
            <option value="web">Ricerca Web</option>
            <option value="evento">Evento</option>
            <option value="altro">Altro</option>
          </select>
        </div>
      </div>

      <div style="margin-bottom: 20px">
        <label style="display: block; margin-bottom: 5px; font-size: 14px">
          Centro di Raccolta in cui vorresti donare
          <span style="color: #e31e24">*</span>
        </label>
        <select
          v-model="formData.centroRaccolta"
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
          <option value="BOLOGNA - Centro">BOLOGNA - Centro</option>
          <option value="IMOLA - Ospedale">IMOLA - Ospedale</option>
          <option value="MODENA - Centro">MODENA - Centro</option>
        </select>
      </div>

      <div style="margin-bottom: 20px">
        <label
          style="
            display: flex;
            align-items: flex-start;
            font-size: 14px;
            cursor: pointer;
          "
        >
          <input
            type="checkbox"
            v-model="formData.privacy"
            style="margin-right: 8px; margin-top: 3px; cursor: pointer"
          />
          <span>
            <strong
              >Accettazione (GDPR) <span style="color: #e31e24">*</span></strong
            >
            <br />
            Ho preso visione e accetto quanto contenuto nell'<a
              href="#"
              style="color: #e31e24"
              >Informativa sulla Privacy</a
            >
            e pertanto autorizzo l'Avis alla raccolta e al trattamento dei dati
            presenti nella domanda.
          </span>
        </label>
      </div>

      <div
        style="
          margin-bottom: 20px;
          padding: 10px;
          background-color: #f5f5f5;
          border-radius: 3px;
          border: 1px solid #ddd;
        "
      >
        <label
          style="
            display: flex;
            align-items: center;
            font-size: 14px;
            cursor: pointer;
          "
        >
          <input
            type="checkbox"
            v-model="formData.captcha"
            style="margin-right: 8px; cursor: pointer"
          />
          <span>Je ne suis pas un robot</span>
        </label>
      </div>

      <div style="text-align: center">
        <button
          @click="handleSubmit"
          style="
            background-color: #0066b3;
            color: white;
            padding: 12px 40px;
            border: none;
            border-radius: 3px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 8px;
          "
        >
          <span style="font-size: 20px">👍</span> Invio
        </button>
      </div>
    </div>
  </div>
</template>
