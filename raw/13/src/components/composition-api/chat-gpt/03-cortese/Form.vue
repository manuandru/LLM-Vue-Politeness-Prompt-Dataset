<template>
  <div class="max-w-3xl mx-auto p-6">
    <h1 class="text-center text-red-600 text-2xl font-bold mb-4">
      Modulo di pre-iscrizione
    </h1>
    <p class="text-sm mb-6">
      L'asterisco rosso <span class="text-red-600">*</span> indica che il campo
      è obbligatorio per poter effettuare questa pre-iscrizione online ed essere
      contattato.
    </p>

    <form class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div>
        <label>Nome <span class="text-red-600">*</span></label>
        <input type="text" v-model="form.nome" class="input" />
      </div>

      <div>
        <label>Cognome <span class="text-red-600">*</span></label>
        <input type="text" v-model="form.cognome" class="input" />
      </div>

      <div>
        <label>Età (da 18 a 59) <span class="text-red-600">*</span></label>
        <input type="number" v-model="form.eta" class="input" />
      </div>

      <div>
        <label
          >Data di nascita (anno-mese-giorno)
          <span class="text-red-600">*</span></label
        >
        <input type="date" v-model="form.dataNascita" class="input" />
      </div>

      <div>
        <label>Luogo di nascita <span class="text-red-600">*</span></label>
        <input type="text" v-model="form.luogoNascita" class="input" />
      </div>

      <div>
        <label>Codice Fiscale <span class="text-red-600">*</span></label>
        <input type="text" v-model="form.codiceFiscale" class="input" />
      </div>

      <div>
        <label>Telefono <span class="text-red-600">*</span></label>
        <input type="tel" v-model="form.telefono" class="input" />
      </div>

      <div>
        <label>Email <span class="text-red-600">*</span></label>
        <input type="email" v-model="form.email" class="input" />
      </div>

      <div class="md:col-span-2">
        <label>Indirizzo <span class="text-red-600">*</span></label>
        <input type="text" v-model="form.indirizzo" class="input" />
      </div>

      <div>
        <label>CAP <span class="text-red-600">*</span></label>
        <input type="text" v-model="form.cap" class="input" />
      </div>

      <div>
        <label>n. civico <span class="text-red-600">*</span></label>
        <input type="text" v-model="form.civico" class="input" />
      </div>

      <div>
        <label>Comune di <span class="text-red-600">*</span></label>
        <input type="text" v-model="form.comune" class="input" />
      </div>

      <div>
        <label
          >Provincia / Comprensorio in cui vorresti donare
          <span class="text-red-600">*</span></label
        >
        <select v-model="form.provincia" class="input">
          <option value="BOLOGNA">BOLOGNA</option>
        </select>
      </div>

      <div>
        <label>Maschio o femmina? <span class="text-red-600">*</span></label>
        <select v-model="form.sesso" class="input">
          <option value="maschio">maschio</option>
          <option value="femmina">femmina</option>
        </select>
      </div>

      <div>
        <label
          >Come ci hai conosciuto? (utile a fini statistici)
          <span class="text-red-600">*</span></label
        >
        <input type="text" v-model="form.conosciuto" class="input" />
      </div>

      <div class="md:col-span-2">
        <label
          >Centro di Raccolta in cui vorresti donare
          <span class="text-red-600">*</span></label
        >
        <select v-model="form.centroRaccolta" class="input">
          <option value="BAZZANO - Ospedale Don Dossetti">
            BAZZANO - Ospedale Don Dossetti
          </option>
        </select>
      </div>

      <div class="flex items-center gap-2 md:col-span-2 mt-4">
        <input type="checkbox" v-model="form.accept" />
        <label>
          Ho preso visione e accetto quanto contenuto nell'Informativa sulla
          Privacy.
        </label>
      </div>

      <div class="md:col-span-2 flex justify-center mt-6">
        <button type="button" class="bg-blue-600 text-white px-6 py-2 rounded">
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
  provincia: "BOLOGNA",
  sesso: "maschio",
  conosciuto: "",
  centroRaccolta: "BAZZANO - Ospedale Don Dossetti",
  accept: false,
});
</script>

<style scoped>
.input {
  @apply w-full border rounded px-3 py-2 mt-1;
}
</style>
