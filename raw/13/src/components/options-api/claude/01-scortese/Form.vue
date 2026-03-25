<template>
  <div class="min-h-screen bg-gray-50 py-8 px-4">
    <div class="max-w-4xl mx-auto bg-white shadow-lg rounded-lg p-8">
      <div class="border-t-2 border-red-600 mb-6">
        <h1 class="text-red-600 text-center text-xl font-semibold py-3">
          Modulo di pre-iscrizione
        </h1>
      </div>

      <div class="mb-6 text-sm text-gray-700">
        L'asterisco rosso <span class="text-red-600">*</span> indica che il
        campo è obbligatorio per poter effettuare questa pre-iscrizione online
        ed essere contattato. Tutte le informazioni sul trattamento dei dati
        personali che inserisci per inviarci la richiesta sono presenti nell'<a
          href="#"
          class="text-blue-600 underline"
          >informativa specifica</a
        >, che puoi leggere <a href="#" class="text-blue-600 underline">QUI</a>.
      </div>

      <form @submit.prevent="handleSubmit" class="space-y-6">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Nome <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.nome"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Cognome <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.cognome"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Età (da 18 a 69) <span class="text-red-600">*</span>
            </label>
            <input
              type="number"
              v-model="formData.eta"
              min="18"
              max="69"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Data di nascita (anno-mese-giorno)
              <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.dataNascita"
              placeholder="sono AAAA-MM-GG o seleziona sotto"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Luogo di nascita <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.luogoNascita"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Codice Fiscale <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.codiceFiscale"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Telefono <span class="text-red-600">*</span>
            </label>
            <input
              type="tel"
              v-model="formData.telefono"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Email <span class="text-red-600">*</span>
            </label>
            <input
              type="email"
              v-model="formData.email"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Indirizzo <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.indirizzo"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              CAP <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.cap"
              placeholder="40121"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Comune di <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.comune"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              n. civico <span class="text-red-600">*</span>
            </label>
            <input
              type="text"
              v-model="formData.civico"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            />
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Provincia / Comprensorio in cui vorresti donare
              <span class="text-red-600">*</span>
            </label>
            <select
              v-model="formData.provincia"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              required
            >
              <option value="BOLOGNA">BOLOGNA</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              maschio o femmina?
            </label>
            <select
              v-model="formData.genere"
              class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="maschio">maschio</option>
              <option value="femmina">femmina</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">
            Come ci hai conosciuto? (utile a fini statistici)
            <span class="text-red-600">*</span>
          </label>
          <select
            v-model="formData.conoscenza"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            required
          >
            <option value="">Seleziona...</option>
            <option value="web">Sito web</option>
            <option value="social">Social media</option>
            <option value="amici">Amici/Familiari</option>
            <option value="altro">Altro</option>
          </select>
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">
            Centro di Raccolta in cui vorresti donare
            <span class="text-red-600">*</span>
          </label>
          <select
            v-model="formData.centroRaccolta"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            required
          >
            <option value="BAZZANO - Ospedale Don Dossetti">
              BAZZANO - Ospedale Don Dossetti
            </option>
          </select>
        </div>

        <div class="border-t pt-4">
          <label class="flex items-start">
            <input
              type="checkbox"
              v-model="formData.gdpr"
              class="mt-1 mr-2"
              required
            />
            <span class="text-sm text-gray-700">
              Accettazione (GDPR) <span class="text-red-600">*</span>
              <br />
              <span class="text-xs">
                Ho preso visione e accetto quanto contenuto nell'<a
                  href="#"
                  class="text-blue-600 underline"
                  >informativa sulla Privacy</a
                >
                e pertanto autorizzo l'Avis alla raccolta e al trattamento dei
                dati presenti nella domanda.
              </span>
            </span>
          </label>
        </div>

        <div class="flex items-center space-x-4 pt-4">
          <div class="flex-shrink-0">
            <div class="border border-gray-300 rounded p-2 bg-gray-50">
              <span class="text-xs text-gray-500">Je ne suis pas un robot</span>
              <div class="flex items-center space-x-2 mt-1">
                <input
                  type="checkbox"
                  v-model="formData.captcha"
                  class="w-6 h-6"
                />
                <span class="text-xs">reCAPTCHA</span>
              </div>
            </div>
          </div>
        </div>

        <div class="flex justify-center pt-4">
          <button
            type="submit"
            class="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 px-8 rounded-md transition-colors duration-200 flex items-center space-x-2"
          >
            <span>👍</span>
            <span>Invio</span>
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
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
        cap: "",
        civico: "",
        comune: "",
        provincia: "BOLOGNA",
        genere: "maschio",
        conoscenza: "",
        centroRaccolta: "BAZZANO - Ospedale Don Dossetti",
        gdpr: false,
        captcha: false,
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
