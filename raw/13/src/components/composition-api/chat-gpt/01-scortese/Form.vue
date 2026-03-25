<template>
  <div class="p-6 max-w-3xl mx-auto font-sans">
    <h1 class="text-red-600 text-2xl font-bold mb-2">
      Modulo di pre-iscrizione
    </h1>
    <p class="text-sm mb-6">
      L'asterisco rosso <span class="text-red-600">*</span> indica che il campo
      è obbligatorio per poter effettuare questa pre-iscrizione online ed essere
      contattato. Tutte le informazioni sul trattamento dei dati personali che
      inserirai nel modulo sono presenti nell'
      <a href="#" class="text-blue-600 underline">Informativa specifica</a>.
    </p>

    <form @submit.prevent>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div>
          <label>Nome <span class="text-red-600">*</span></label>
          <input v-model="form.nome" type="text" required class="input" />
        </div>

        <div>
          <label>Cognome <span class="text-red-600">*</span></label>
          <input v-model="form.cognome" type="text" required class="input" />
        </div>

        <div>
          <label>Età (da 18 a 59) <span class="text-red-600">*</span></label>
          <input
            v-model="form.eta"
            type="number"
            min="18"
            max="59"
            required
            class="input"
          />
        </div>

        <div>
          <label
            >Data di nascita (anno-mese-giorno)
            <span class="text-red-600">*</span></label
          >
          <input
            v-model="form.dataNascita"
            type="date"
            required
            class="input"
          />
        </div>

        <div>
          <label>Luogo di nascita <span class="text-red-600">*</span></label>
          <input
            v-model="form.luogoNascita"
            type="text"
            required
            class="input"
          />
        </div>

        <div>
          <label>Codice Fiscale <span class="text-red-600">*</span></label>
          <input
            v-model="form.codiceFiscale"
            type="text"
            required
            class="input"
          />
        </div>

        <div>
          <label>Telefono <span class="text-red-600">*</span></label>
          <input v-model="form.telefono" type="tel" required class="input" />
        </div>

        <div>
          <label>Email <span class="text-red-600">*</span></label>
          <input v-model="form.email" type="email" required class="input" />
        </div>

        <div class="md:col-span-2">
          <label>Indirizzo <span class="text-red-600">*</span></label>
          <input v-model="form.indirizzo" type="text" required class="input" />
        </div>

        <div>
          <label>CAP <span class="text-red-600">*</span></label>
          <input v-model="form.cap" type="text" required class="input" />
        </div>

        <div>
          <label>n. civico <span class="text-red-600">*</span></label>
          <input v-model="form.civico" type="text" required class="input" />
        </div>

        <div>
          <label>Comune di <span class="text-red-600">*</span></label>
          <input v-model="form.comune" type="text" required class="input" />
        </div>

        <div>
          <label
            >Provincia / Comprensorio in cui vorresti donare
            <span class="text-red-600">*</span></label
          >
          <select v-model="form.provincia" required class="input">
            <option value="">Seleziona</option>
            <option>BOLOGNA</option>
          </select>
        </div>

        <div>
          <label>maschio o femmina? <span class="text-red-600">*</span></label>
          <select v-model="form.sesso" required class="input">
            <option>maschio</option>
            <option>femmina</option>
          </select>
        </div>

        <div>
          <label
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="text-red-600">*</span></label
          >
          <select v-model="form.conosciuto" required class="input">
            <option value="">Seleziona</option>
            <option>Social</option>
            <option>Amici</option>
            <option>Famiglia</option>
            <option>Eventi</option>
          </select>
        </div>

        <div class="md:col-span-2">
          <label
            >Centro di Raccolta in cui vorresti donare
            <span class="text-red-600">*</span></label
          >
          <select v-model="form.centro" required class="input">
            <option>BAZZANO - Ospedale Don Dossetti</option>
          </select>
        </div>
      </div>

      <div class="mt-4">
        <label class="flex items-center space-x-2">
          <input v-model="form.gdpr" type="checkbox" required />
          <span>
            Ho preso visione e accetto quanto contenuto nell'
            <a href="#" class="text-blue-600 underline"
              >Informativa sulla Privacy</a
            >
          </span>
        </label>
      </div>

      <div class="mt-6">
        <button type="submit" class="bg-blue-600 text-white px-4 py-2 rounded">
          Invio
        </button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive } from "vue";

const form = reactive({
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
  provincia: "",
  sesso: "maschio",
  conosciuto: "",
  centro: "BAZZANO - Ospedale Don Dossetti",
  gdpr: false,
});
</script>

<style scoped>
.input {
  @apply w-full border border-gray-300 p-2 rounded;
}
</style>
