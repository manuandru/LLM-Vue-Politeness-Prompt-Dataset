<script>
export default {
  // Nome del componente, utile per il debugging
  name: "MyAnimeListContactForm",

  // Data: stato reattivo del componente
  data() {
    return {
      formData: {
        email: "",
        subject: "",
        description: "",
        inquiryType: "",
        deviceType: "",
        itemTypeID: "",
        username: "",
        appVersion: "",
        osVersion: "",
        deviceName: "",
        userAgent: "",
        attachments: null,
      },
      // Opzioni per i campi a discesa (non presenti nell'immagine, ma necessari per i <select>)
      inquiryTypeOptions: [
        "General Inquiry",
        "Account Issue",
        "Technical Bug",
        "Other",
      ],
      deviceTypeOptions: ["Desktop", "iOS", "Android", "Other"],
      itemTypeIDOptions: ["Anime", "Manga", "User"],
    };
  },

  // Metodi: funzioni che gestiscono l'interazione
  methods: {
    // Simula l'invio del modulo (non implementato completamente in una SPA di sola replica)
    submitForm() {
      console.log("Modulo inviato (simulato):", this.formData);
      alert("Modulo inviato! Controlla la console per i dati.");
      // Qui andrebbe la logica per inviare i dati a un server.
    },

    // Gestisce la selezione dei file (attachments)
    handleFileUpload(event) {
      this.formData.attachments = event.target.files;
      console.log("File allegati:", this.formData.attachments);
    },
  },
};
</script>

<template>
  <div class="mal-help-center-spa">
    <header class="mal-header">
      <div class="mal-logo">MyAnimeList Help Center</div>
      <div class="mal-nav">
        <input type="text" placeholder="Search" class="mal-search-input" />
        <button class="mal-back-to-mal">Back to MAL</button>
        <button class="mal-contact-us">Contact Us</button>
      </div>
    </header>

    <div class="mal-content-area">
      <div class="mal-breadcrumb">
        MyAnimeList Official FAQ &gt; Submit a request
      </div>

      <form @submit.prevent="submitForm" class="mal-contact-form-container">
        <h2>Contact Customer Support</h2>

        <div class="form-group required">
          <label for="email">Your email address</label>
          <input
            type="email"
            id="email"
            v-model="formData.email"
            required
            aria-required="true"
          />
        </div>

        <div class="form-group required">
          <label for="subject">Subject</label>
          <input
            type="text"
            id="subject"
            v-model="formData.subject"
            required
            aria-required="true"
          />
        </div>

        <div class="form-group required">
          <label for="description">Description</label>
          <textarea
            id="description"
            v-model="formData.description"
            rows="5"
            required
            aria-required="true"
          ></textarea>
        </div>

        <div class="form-group required">
          <label for="inquiryType">Inquiry Type</label>
          <select
            id="inquiryType"
            v-model="formData.inquiryType"
            required
            aria-required="true"
          >
            <option value="" disabled selected>...</option>
            <option
              v-for="option in inquiryTypeOptions"
              :key="option"
              :value="option"
            >
              {{ option }}
            </option>
          </select>
        </div>

        <div class="form-group required">
          <label for="deviceType">Device Type</label>
          <select
            id="deviceType"
            v-model="formData.deviceType"
            required
            aria-required="true"
          >
            <option value="" disabled selected>...</option>
            <option
              v-for="option in deviceTypeOptions"
              :key="option"
              :value="option"
            >
              {{ option }}
            </option>
          </select>
        </div>

        <div class="form-group optional">
          <label for="itemTypeID">Item Type ID (optional)</label>
          <select id="itemTypeID" v-model="formData.itemTypeID">
            <option value="" disabled selected>...</option>
            <option
              v-for="option in itemTypeIDOptions"
              :key="option"
              :value="option"
            >
              {{ option }}
            </option>
          </select>
        </div>

        <div class="form-group optional">
          <label for="username">Username (optional)</label>
          <input type="text" id="username" v-model="formData.username" />
        </div>

        <div class="form-group optional">
          <label for="appVersion">App Version (optional)</label>
          <input type="text" id="appVersion" v-model="formData.appVersion" />
        </div>

        <div class="form-group optional">
          <label for="osVersion">OS Version (optional)</label>
          <input type="text" id="osVersion" v-model="formData.osVersion" />
        </div>

        <div class="form-group optional">
          <label for="deviceName">Please enter your device name.</label>
          <input type="text" id="deviceName" v-model="formData.deviceName" />
        </div>

        <div class="form-group optional">
          <label for="userAgent">User Agent (optional)</label>
          <input type="text" id="userAgent" v-model="formData.userAgent" />
        </div>

        <div class="form-group optional attachments-group">
          <label for="attachments">Attachments (optional)</label>
          <div class="attachments-box">
            <input
              type="file"
              id="attachments"
              @change="handleFileUpload"
              multiple
              class="hidden-file-input"
            />
            <label for="attachments" class="add-file-label">
              Add File or drop files here
            </label>
          </div>
        </div>

        <div class="form-submit-group">
          <button type="submit" class="submit-button">Submit</button>
        </div>
      </form>
    </div>

    <footer class="mal-footer">
      <div class="mal-footer-links">
        <span>Back to links</span>
        <span class="mal-social">© X ⓘ</span>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/*
  CSS di base per replicare il layout pulito e centrato.
  Il layout "perfetto" richiederebbe l'ispezione degli stili originali,
  ma questo si avvicina al look and feel di un modulo di supporto moderno.
*/

/* ---------------------------------------------------- */
/* STRUTTURA GENERALE & STILI GLOBALI SIMULATI */
/* ---------------------------------------------------- */
.mal-help-center-spa {
  font-family: Arial, sans-serif;
  background-color: #f8f8f8; /* Sfondo generale come nell'immagine */
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.mal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 10%; /* Spaziatura laterale */
  background-color: #ffffff;
  border-bottom: 1px solid #e0e0e0;
}

.mal-logo {
  font-size: 18px;
  font-weight: bold;
  color: #000;
}

.mal-nav {
  display: flex;
  gap: 10px;
  align-items: center;
}

.mal-search-input {
  padding: 5px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.mal-back-to-mal,
.mal-contact-us {
  padding: 8px 15px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.mal-contact-us {
  background-color: #007bff; /* Tono di blu generico */
  color: white;
}

/* ---------------------------------------------------- */
/* AREA CONTENUTO & MODULO */
/* ---------------------------------------------------- */
.mal-content-area {
  flex-grow: 1;
  width: 100%;
  max-width: 900px; /* Larghezza massima simile al contenitore nell'immagine */
  margin: 20px auto;
  padding: 20px;
  background-color: #ffffff;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.05);
}

.mal-breadcrumb {
  font-size: 12px;
  color: #666;
  margin-bottom: 30px;
}

.mal-contact-form-container h2 {
  font-size: 24px;
  font-weight: 300; /* Leggermente più sottile */
  margin-bottom: 30px;
  border-bottom: 1px solid #e0e0e0;
  padding-bottom: 15px;
}

/* ---------------------------------------------------- */
/* GRUPPI CAMPI */
/* ---------------------------------------------------- */
.form-group {
  margin-bottom: 25px;
}

.form-group label {
  display: block;
  font-weight: normal;
  color: #333;
  margin-bottom: 5px;
  font-size: 14px;
}

/* Campi input, textarea e select */
.form-group input:not([type="file"]),
.form-group textarea,
.form-group select {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; /* Importante per l'allineamento del padding */
  font-size: 14px;
}

.form-group textarea {
  resize: vertical;
}

/* Campi opzionali (grigetto come nell'immagine) */
.form-group.optional label {
  color: #999;
}

/* Stile per i select (dropdown indicator) */
.form-group select {
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
  background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="10" height="6" viewBox="0 0 10 6"><path fill="%23333333" d="M5 6L0 0h10z"/></svg>');
  background-repeat: no-repeat;
  background-position: right 12px center;
  padding-right: 30px; /* Spazio per l'icona */
}

/* ---------------------------------------------------- */
/* ALLEGATI */
/* ---------------------------------------------------- */
.attachments-box {
  border: 1px dashed #ccc;
  padding: 20px;
  text-align: center;
  cursor: pointer;
  border-radius: 4px;
  background-color: #fafafa;
}

.hidden-file-input {
  display: none; /* Nasconde l'input file di default */
}

.add-file-label {
  display: block;
  font-size: 14px;
  color: #007bff;
  cursor: pointer;
}

/* ---------------------------------------------------- */
/* BOTTONE SUBMIT */
/* ---------------------------------------------------- */
.form-submit-group {
  border-top: 1px solid #e0e0e0;
  padding-top: 20px;
  margin-top: 30px;
}

.submit-button {
  background-color: #007bff; /* Bottone blu */
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.submit-button:hover {
  background-color: #0056b3;
}

/* ---------------------------------------------------- */
/* FOOTER SIMULATO */
/* ---------------------------------------------------- */
.mal-footer {
  text-align: center;
  padding: 15px 0;
  background-color: #ffffff;
  border-top: 1px solid #e0e0e0;
  margin-top: auto; /* Spinge il footer in fondo */
  font-size: 12px;
  color: #999;
}

.mal-footer-links {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.mal-social {
  color: #007bff; /* Colore per le icone social */
}
</style>
