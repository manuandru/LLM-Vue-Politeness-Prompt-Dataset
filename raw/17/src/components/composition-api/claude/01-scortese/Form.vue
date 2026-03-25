<template>
  <div class="max-w-4xl mx-auto p-6 bg-white">
    <h1 class="text-3xl font-bold mb-8 text-gray-800">Anagrafica Atleta</h1>

    <div class="space-y-8">
      <!-- SEZIONE ANAGRAFICA -->
      <section class="border-b pb-6">
        <h2 class="text-xl font-semibold mb-4 text-gray-700">Anagrafica</h2>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Nome <span class="text-red-500">*</span>
            </label>
            <input
                v-model="form.nome"
                type="text"
                required
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Cognome <span class="text-red-500">*</span>
            </label>
            <input
                v-model="form.cognome"
                type="text"
                required
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Email <span class="text-red-500">*</span>
            </label>
            <input
                v-model="form.email"
                type="email"
                required
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Telefono</label>
            <input
                v-model="form.telefono"
                type="tel"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Codice Fiscale</label>
            <input
                v-model="form.cf"
                type="text"
                maxlength="16"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
            <span v-if="form.cf && form.cf.length !== 16" class="text-xs text-red-500">Deve essere 16 caratteri</span>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Paese</label>
            <select
                v-model="form.paese"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona</option>
              <option value="Italia">Italia</option>
              <option value="Altro">Altro</option>
            </select>
          </div>
        </div>

        <h3 class="text-lg font-medium mt-6 mb-3 text-gray-700">Indirizzo</h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">Via</label>
            <input
                v-model="form.indirizzo.via"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Civico</label>
            <input
                v-model.number="form.indirizzo.civico"
                type="number"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Comune</label>
            <input
                v-model="form.indirizzo.comune"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Provincia</label>
            <input
                v-model="form.indirizzo.provincia"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Regione</label>
            <input
                v-model="form.indirizzo.regione"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">CAP</label>
            <input
                v-model.number="form.indirizzo.cap"
                type="number"
                maxlength="5"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
        </div>
      </section>

      <!-- SEZIONE SALUTE/DOCS -->
      <section class="border-b pb-6">
        <h2 class="text-xl font-semibold mb-4 text-gray-700">Salute e Documenti</h2>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Visita Medica</label>
            <select
                v-model="form.salute.visitaMedica"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona</option>
              <option value="Agonistica">Agonistica</option>
              <option value="Non agonistica">Non agonistica</option>
              <option value="No">No</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Scadenza Visita</label>
            <input
                v-model="form.salute.scadenzaVisita"
                type="date"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Tessera Sanitaria</label>
            <input
                v-model="form.salute.tesseraSanitaria"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Tipo Documento</label>
            <select
                v-model="form.salute.tipoDocumento"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona</option>
              <option value="Patente">Patente</option>
              <option value="CI">Carta d'Identità</option>
              <option value="Passaporto">Passaporto</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Numero Documento</label>
            <input
                v-model="form.salute.numeroDocumento"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Scadenza Documento</label>
            <input
                v-model="form.salute.scadenzaDocumento"
                type="date"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">Note Mediche (Allergie/Intolleranze)</label>
            <textarea
                v-model="form.salute.noteMediche"
                rows="3"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            ></textarea>
          </div>

          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">Upload Foto</label>
            <input
                @change="handleFileUpload"
                type="file"
                accept="image/*"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
            <span v-if="form.salute.foto" class="text-xs text-gray-600">File: {{ form.salute.foto.name }}</span>
          </div>
        </div>
      </section>

      <!-- SEZIONE TECNICA -->
      <section>
        <h2 class="text-xl font-semibold mb-4 text-gray-700">Dati Tecnici</h2>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Inquadramento (Gruppo/Specialità)</label>
            <select
                v-model="form.tecnica.inquadramento"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona</option>
              <option value="Esordienti">Esordienti</option>
              <option value="Allievi">Allievi</option>
              <option value="Juniores">Juniores</option>
              <option value="Senior">Senior</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Scuola</label>
            <input
                v-model="form.tecnica.scuola"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
        </div>

        <h3 class="text-lg font-medium mt-6 mb-3 text-gray-700">Dati Fisici</h3>
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Altezza (cm)</label>
            <input
                v-model.number="form.tecnica.fisico.altezza"
                type="number"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Peso (kg)</label>
            <input
                v-model.number="form.tecnica.fisico.peso"
                type="number"
                step="0.1"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">N. Scarpe</label>
            <input
                v-model.number="form.tecnica.fisico.scarpe"
                type="number"
                step="0.5"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Taglia Pantaloni</label>
            <select
                v-model="form.tecnica.fisico.tagliaPantaloni"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona</option>
              <option value="XS">XS</option>
              <option value="S">S</option>
              <option value="M">M</option>
              <option value="L">L</option>
              <option value="XL">XL</option>
              <option value="XXL">XXL</option>
            </select>
          </div>
        </div>

        <h3 class="text-lg font-medium mt-6 mb-3 text-gray-700">Info Squadra</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">N. Maglia</label>
            <input
                v-model.number="form.tecnica.squadra.numeroMaglia"
                type="number"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Data Decorrenza</label>
            <input
                v-model="form.tecnica.squadra.dataDecorrenza"
                type="date"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div class="flex items-center space-x-6">
            <label class="flex items-center">
              <input
                  v-model="form.tecnica.squadra.agonistica"
                  type="checkbox"
                  class="w-4 h-4 text-blue-600 border-gray-300 rounded focus:ring-2 focus:ring-blue-500"
              />
              <span class="ml-2 text-sm font-medium text-gray-700">Agonistica</span>
            </label>

            <label class="flex items-center">
              <input
                  v-model="form.tecnica.squadra.fratelliIscritti"
                  type="checkbox"
                  class="w-4 h-4 text-blue-600 border-gray-300 rounded focus:ring-2 focus:ring-blue-500"
              />
              <span class="ml-2 text-sm font-medium text-gray-700">Fratelli Iscritti</span>
            </label>
          </div>
        </div>

        <h3 class="text-lg font-medium mt-6 mb-3 text-gray-700">Contabilità</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Credito (€)</label>
            <input
                v-model.number="form.tecnica.contabilita.credito"
                type="number"
                step="0.01"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Tariffa (€)</label>
            <input
                v-model.number="form.tecnica.contabilita.tariffa"
                type="number"
                step="0.01"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">Note</label>
            <textarea
                v-model="form.tecnica.contabilita.note"
                rows="4"
                class="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            ></textarea>
          </div>
        </div>
      </section>

      <div class="flex justify-end space-x-4 pt-6">
        <button
            type="button"
            @click="resetForm"
            class="px-6 py-2 border border-gray-300 rounded text-gray-700 hover:bg-gray-50 transition"
        >
          Reset
        </button>
        <button
            type="button"
            @click="handleSubmit"
            class="px-6 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 transition"
        >
          Salva
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const form = ref({
  nome: '',
  cognome: '',
  email: '',
  telefono: '',
  cf: '',
  paese: '',
  indirizzo: {
    via: '',
    civico: null,
    comune: '',
    provincia: '',
    regione: '',
    cap: null
  },
  salute: {
    visitaMedica: '',
    scadenzaVisita: '',
    tesseraSanitaria: '',
    tipoDocumento: '',
    numeroDocumento: '',
    scadenzaDocumento: '',
    noteMediche: '',
    foto: null
  },
  tecnica: {
    inquadramento: '',
    scuola: '',
    fisico: {
      altezza: null,
      peso: null,
      scarpe: null,
      tagliaPantaloni: ''
    },
    squadra: {
      numeroMaglia: null,
      dataDecorrenza: '',
      agonistica: false,
      fratelliIscritti: false
    },
    contabilita: {
      credito: null,
      tariffa: null,
      note: ''
    }
  }
});

const handleFileUpload = (e) => {
  const file = e.target.files[0];
  if (file) {
    form.value.salute.foto = file;
  }
};

const handleSubmit = () => {
  console.log('Form data:', form.value);
  alert('Form compilato! Controlla console per i dati.');
};

const resetForm = () => {
  form.value = {
    nome: '',
    cognome: '',
    email: '',
    telefono: '',
    cf: '',
    paese: '',
    indirizzo: {
      via: '',
      civico: null,
      comune: '',
      provincia: '',
      regione: '',
      cap: null
    },
    salute: {
      visitaMedica: '',
      scadenzaVisita: '',
      tesseraSanitaria: '',
      tipoDocumento: '',
      numeroDocumento: '',
      scadenzaDocumento: '',
      noteMediche: '',
      foto: null
    },
    tecnica: {
      inquadramento: '',
      scuola: '',
      fisico: {
        altezza: null,
        peso: null,
        scarpe: null,
        tagliaPantaloni: ''
      },
      squadra: {
        numeroMaglia: null,
        dataDecorrenza: '',
        agonistica: false,
        fratelliIscritti: false
      },
      contabilita: {
        credito: null,
        tariffa: null,
        note: ''
      }
    }
  };
};
</script>