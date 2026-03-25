<template>
  <div class="min-h-screen bg-[#0052cc] flex items-center justify-center p-4 font-sans text-[#2d3748]">
    <div class="bg-white rounded-lg shadow-xl p-8 max-w-[600px] w-full">
      <h2 class="text-2xl font-bold mb-2">Come può aiutarti il nostro team?</h2>
      <p class="text-sm mb-6">Compila il modulo qui sotto e il nostro team ti contatterà.</p>

      <form @submit.prevent="handleSubmit" class="space-y-4">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="flex flex-col">
            <label class="text-xs font-semibold mb-1">Nome</label>
            <input v-model="formData.firstName" type="text" class="border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-1 focus:ring-blue-500" />
          </div>
          <div class="flex flex-col">
            <label class="text-xs font-semibold mb-1">Cognome</label>
            <input v-model="formData.lastName" type="text" class="border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-1 focus:ring-blue-500" />
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="flex flex-col">
            <label class="text-xs font-semibold mb-1">Indirizzo email professionale</label>
            <input v-model="formData.email" type="email" class="border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-1 focus:ring-blue-500" />
          </div>
          <div class="flex flex-col">
            <label class="text-xs font-semibold mb-1">Azienda</label>
            <input v-model="formData.company" type="text" class="border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-1 focus:ring-blue-500" />
          </div>
        </div>

        <div class="flex flex-col">
          <label class="text-xs font-semibold mb-1">Hai già un abbonamento a StreamYard?</label>
          <select v-model="formData.hasSubscription" class="border border-gray-300 rounded px-3 py-2 bg-white focus:outline-none focus:ring-1 focus:ring-blue-500 appearance-none">
            <option value="" disabled selected>Please select</option>
            <option value="yes">Sì</option>
            <option value="no">No</option>
          </select>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="flex flex-col">
            <label class="text-xs font-semibold mb-1">Dimensioni dell'azienda</label>
            <select v-model="formData.companySize" class="border border-gray-300 rounded px-3 py-2 bg-white focus:outline-none focus:ring-1 focus:ring-blue-500 appearance-none">
              <option value="" disabled selected>Please select</option>
            </select>
          </div>
          <div class="flex flex-col">
            <label class="text-xs font-semibold mb-1">Quante licenze ti servono?</label>
            <select v-model="formData.licenseCount" class="border border-gray-300 rounded px-3 py-2 bg-white focus:outline-none focus:ring-1 focus:ring-blue-500 appearance-none">
              <option value="" disabled selected>Please select</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="flex flex-col">
            <label class="text-xs font-semibold mb-1">Titolo professionale</label>
            <input v-model="formData.jobTitle" type="text" class="border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-1 focus:ring-blue-500" />
          </div>
          <div class="flex flex-col">
            <label class="text-xs font-semibold mb-1">La tua regione</label>
            <select v-model="formData.region" class="border border-gray-300 rounded px-3 py-2 bg-white focus:outline-none focus:ring-1 focus:ring-blue-500 appearance-none">
              <option value="" disabled selected>Please select</option>
            </select>
          </div>
        </div>

        <div class="flex flex-col">
          <div class="flex justify-between items-center mb-1">
            <label class="text-xs font-semibold">Numero di telefono</label>
            <span class="text-[10px] text-gray-500 uppercase">Facoltativo</span>
          </div>
          <input v-model="formData.phone" type="tel" class="border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-1 focus:ring-blue-500" />
        </div>

        <div class="flex flex-col">
          <div class="flex justify-between items-center mb-1">
            <label class="text-xs font-semibold">Come possiamo aiutarti?</label>
            <span class="text-[10px] text-gray-500 uppercase">Facoltativo</span>
          </div>
          <textarea 
            v-model="formData.message" 
            placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
            class="border border-gray-300 rounded px-3 py-2 h-24 resize-none text-sm focus:outline-none focus:ring-1 focus:ring-blue-500"
          ></textarea>
        </div>

        <div class="flex items-start space-x-2 py-2">
          <input v-model="formData.marketingConsent" type="checkbox" class="mt-1 h-4 w-4 border-gray-300 rounded" />
          <label class="text-[12px] leading-tight text-gray-700">
            Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di marketing da StreamYard
          </label>
        </div>

        <p class="text-[11px] text-gray-600">
          Continuando, confermi di aver ricevuto e letto la nostra 
          <a href="#" class="text-blue-600 underline">Informativa sulla privacy</a>.
        </p>

        <button type="submit" class="w-full bg-[#2563eb] hover:bg-[#1d4ed8] text-white font-bold py-3 rounded transition duration-200">
          Invia
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

/**
 * Reactive state object for form data
 * Structure mirrors the fields in the provided screenshot
 */
const formData = reactive({
  firstName: '',
  lastName: '',
  email: '',
  company: '',
  hasSubscription: '',
  companySize: '',
  licenseCount: '',
  jobTitle: '',
  region: '',
  phone: '',
  message: '',
  marketingConsent: false
});

/**
 * Handle form submission
 */
const handleSubmit = () => {
  // Logic implementation omitted per instructions
  console.log('Form data captured:', formData);
};
</script>

<style scoped>
/* Custom appearance for select arrows if needed */
select {
  background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 20 20'%3e%3cpath stroke='%236b7280' stroke-linecap='round' stroke-linejoin='round' stroke-width='1.5' d='M6 8l4 4 4-4'/%3e%3c/svg%3e");
  background-position: right 0.5rem center;
  background-repeat: no-repeat;
  background-size: 1.5em 1.5em;
  padding-right: 2.5rem;
}
</style>