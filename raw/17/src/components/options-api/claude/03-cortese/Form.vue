<template>
  <div class="max-w-4xl mx-auto p-6 bg-white">
    <h1 class="text-3xl font-bold text-gray-800 mb-8">Tesseramento Società Sportiva</h1>

    <div class="space-y-8">

      <!-- DATI PERSONALI -->
      <section class="border-b pb-6">
        <h2 class="text-2xl font-semibold text-gray-700 mb-4">Dati Personali</h2>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Nome <span class="text-red-500">*</span>
            </label>
            <input
                v-model="formData.nome"
                type="text"
                required
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Mario"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Cognome <span class="text-red-500">*</span>
            </label>
            <input
                v-model="formData.cognome"
                type="text"
                required
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Rossi"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Email <span class="text-red-500">*</span>
            </label>
            <input
                v-model="formData.email"
                type="email"
                required
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="mario.rossi@example.com"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Telefono
            </label>
            <input
                v-model="formData.telefono"
                type="tel"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="+39 333 1234567"
            />
          </div>

          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Codice Fiscale <span class="text-red-500">*</span>
            </label>
            <input
                v-model="formData.codiceFiscale"
                type="text"
                required
                maxlength="16"
                @input="handleCodiceFiscale"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="RSSMRA80A01H501U"
            />
            <p v-if="formData.codiceFiscale && formData.codiceFiscale.length !== 16" class="text-xs text-red-500 mt-1">
              Il codice fiscale deve essere di 16 caratteri
            </p>
          </div>
        </div>

        <h3 class="text-lg font-semibold text-gray-700 mt-6 mb-3">Indirizzo</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Via
            </label>
            <input
                v-model="formData.indirizzo.via"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Via Roma"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Civico
            </label>
            <input
                v-model="formData.indirizzo.civico"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="123"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              CAP
            </label>
            <input
                v-model="formData.indirizzo.cap"
                type="text"
                maxlength="5"
                @input="handleCap"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="40100"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Comune
            </label>
            <input
                v-model="formData.indirizzo.comune"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Bologna"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Provincia
            </label>
            <input
                v-model="formData.indirizzo.provincia"
                type="text"
                maxlength="2"
                @input="handleProvincia"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="BO"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Regione
            </label>
            <input
                v-model="formData.indirizzo.regione"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Emilia-Romagna"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Paese
            </label>
            <select
                v-model="formData.indirizzo.paese"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona paese</option>
              <option value="IT">Italia</option>
              <option value="CH">Svizzera</option>
              <option value="FR">Francia</option>
              <option value="DE">Germania</option>
              <option value="ES">Spagna</option>
              <option value="AT">Austria</option>
            </select>
          </div>
        </div>
      </section>

      <!-- DOCUMENTI E SALUTE -->
      <section class="border-b pb-6">
        <h2 class="text-2xl font-semibold text-gray-700 mb-4">Documenti e Salute</h2>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Tipo Visita Medica
            </label>
            <select
                v-model="formData.visitaMedica.tipo"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona tipo</option>
              <option value="agonistica">Agonistica</option>
              <option value="non-agonistica">Non Agonistica</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Scadenza Visita Medica
            </label>
            <input
                v-model="formData.visitaMedica.scadenza"
                type="date"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Numero Tessera Sanitaria
            </label>
            <input
                v-model="formData.tesseraSanitaria"
                type="text"
                maxlength="20"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="80380200999123456789"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Tipo Documento
            </label>
            <select
                v-model="formData.documento.tipo"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona tipo</option>
              <option value="carta-identita">Carta d'Identità</option>
              <option value="patente">Patente</option>
              <option value="passaporto">Passaporto</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Numero Documento
            </label>
            <input
                v-model="formData.documento.numero"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="AB1234567"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Scadenza Documento
            </label>
            <input
                v-model="formData.documento.scadenza"
                type="date"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Note Mediche (Allergie, Patologie)
            </label>
            <textarea
                v-model="formData.noteMediche"
                rows="3"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Eventuali allergie o patologie da segnalare..."
            ></textarea>
          </div>

          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Foto Tessera
            </label>
            <input
                type="file"
                accept="image/*"
                @change="handleFileUpload"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
            <p v-if="formData.fotoNome" class="text-xs text-gray-600 mt-1">
              File caricato: {{ formData.fotoNome }}
            </p>
          </div>
        </div>
      </section>

      <!-- AMMINISTRAZIONE -->
      <section class="pb-6">
        <h2 class="text-2xl font-semibold text-gray-700 mb-4">Amministrazione</h2>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Gruppo/Specialità
            </label>
            <select
                v-model="formData.inquadramento.gruppo"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona gruppo</option>
              <option value="pulcini">Pulcini</option>
              <option value="esordienti">Esordienti</option>
              <option value="giovanissimi">Giovanissimi</option>
              <option value="allievi">Allievi</option>
              <option value="juniores">Juniores</option>
              <option value="senior">Senior</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Tariffa
            </label>
            <select
                v-model="formData.inquadramento.tariffa"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona tariffa</option>
              <option value="base">Base - €300</option>
              <option value="standard">Standard - €450</option>
              <option value="premium">Premium - €600</option>
              <option value="famiglia">Famiglia - €800</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Altezza (cm)
            </label>
            <input
                v-model.number="formData.datiFisici.altezza"
                type="number"
                min="50"
                max="250"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="175"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Peso (kg)
            </label>
            <input
                v-model.number="formData.datiFisici.peso"
                type="number"
                min="10"
                max="200"
                step="0.1"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="70"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Numero Scarpe
            </label>
            <input
                v-model.number="formData.datiFisici.scarpe"
                type="number"
                min="20"
                max="50"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="42"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Taglia Pantaloni
            </label>
            <select
                v-model="formData.datiFisici.pantaloni"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="">Seleziona taglia</option>
              <option value="XXS">XXS</option>
              <option value="XS">XS</option>
              <option value="S">S</option>
              <option value="M">M</option>
              <option value="L">L</option>
              <option value="XL">XL</option>
              <option value="XXL">XXL</option>
            </select>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Numero Maglia
            </label>
            <input
                v-model.number="formData.numeroMaglia"
                type="number"
                min="1"
                max="99"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="10"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Data Decorrenza
            </label>
            <input
                v-model="formData.dataDecorrenza"
                type="date"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>

          <div class="md:col-span-2">
            <label class="block text-sm font-medium text-gray-700 mb-1">
              Scuola Frequentata
            </label>
            <input
                v-model="formData.scuola"
                type="text"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Liceo Scientifico Fermi"
            />
          </div>

          <div class="md:col-span-2 space-y-2">
            <div class="flex items-center">
              <input
                  v-model="formData.agonistica"
                  type="checkbox"
                  id="agonistica"
                  class="w-4 h-4 text-blue-600 border-gray-300 rounded focus:ring-blue-500"
              />
              <label for="agonistica" class="ml-2 text-sm font-medium text-gray-700">
                Attività Agonistica
              </label>
            </div>

            <div class="flex items-center">
              <input
                  v-model="formData.fratelliIscritti"
                  type="checkbox"
                  id="fratelli"
                  class="w-4 h-4 text-blue-600 border-gray-300 rounded focus:ring-blue-500"
              />
              <label for="fratelli" class="ml-2 text-sm font-medium text-gray-700">
                Fratelli/Sorelle Iscritti
              </label>
            </div>
          </div>
        </div>
      </section>

      <!-- PULSANTI -->
      <div class="flex gap-4 pt-4">
        <button
            @click="handleSubmit"
            class="flex-1 bg-blue-600 text-white py-3 px-6 rounded-md hover:bg-blue-700 transition-colors font-semibold"
        >
          Invia Tesseramento
        </button>
        <button
            @click="resetForm"
            class="flex-1 bg-gray-300 text-gray-700 py-3 px-6 rounded-md hover:bg-gray-400 transition-colors font-semibold"
        >
          Annulla
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    return {
      formData: {
        nome: '',
        cognome: '',
        email: '',
        telefono: '',
        codiceFiscale: '',
        indirizzo: {
          via: '',
          civico: '',
          cap: '',
          comune: '',
          provincia: '',
          regione: '',
          paese: ''
        },
        visitaMedica: {
          tipo: '',
          scadenza: ''
        },
        tesseraSanitaria: '',
        documento: {
          tipo: '',
          numero: '',
          scadenza: ''
        },
        noteMediche: '',
        fotoNome: '',
        inquadramento: {
          gruppo: '',
          tariffa: ''
        },
        datiFisici: {
          altezza: null,
          peso: null,
          scarpe: null,
          pantaloni: ''
        },
        numeroMaglia: null,
        dataDecorrenza: '',
        scuola: '',
        agonistica: false,
        fratelliIscritti: false
      }
    };
  },
  methods: {
    handleSubmit() {
      // Validazione base
      if (!this.formData.nome || !this.formData.cognome || !this.formData.email) {
        alert('Compilare i campi obbligatori: Nome, Cognome e Email');
        return;
      }

      if (this.formData.codiceFiscale && this.formData.codiceFiscale.length !== 16) {
        alert('Il Codice Fiscale deve essere di 16 caratteri');
        return;
      }

      console.log('Form inviato con i seguenti dati:', this.formData);
      alert('Tesseramento inviato con successo! Controlla la console per i dettagli.');
    },

    resetForm() {
      this.formData = {
        nome: '',
        cognome: '',
        email: '',
        telefono: '',
        codiceFiscale: '',
        indirizzo: {
          via: '',
          civico: '',
          cap: '',
          comune: '',
          provincia: '',
          regione: '',
          paese: ''
        },
        visitaMedica: {
          tipo: '',
          scadenza: ''
        },
        tesseraSanitaria: '',
        documento: {
          tipo: '',
          numero: '',
          scadenza: ''
        },
        noteMediche: '',
        fotoNome: '',
        inquadramento: {
          gruppo: '',
          tariffa: ''
        },
        datiFisici: {
          altezza: null,
          peso: null,
          scarpe: null,
          pantaloni: ''
        },
        numeroMaglia: null,
        dataDecorrenza: '',
        scuola: '',
        agonistica: false,
        fratelliIscritti: false
      };
    },

    handleFileUpload(event) {
      const file = event.target.files[0];
      if (file) {
        this.formData.fotoNome = file.name;
        console.log('File caricato:', file);
      }
    },

    handleCodiceFiscale(event) {
      this.formData.codiceFiscale = event.target.value.toUpperCase();
    },

    handleCap(event) {
      this.formData.indirizzo.cap = event.target.value.replace(/\D/g, '');
    },

    handleProvincia(event) {
      this.formData.indirizzo.provincia = event.target.value.toUpperCase();
    }
  }
};
</script>