<template>
  <section class="contact-section">
    <h1>Come posso aiutarti?</h1>
    <p class="subtitle">
      Avete una domanda o siete interessati a lavorare con me e il mio team?<br />
      Compilate i campi del modulo sottostante.
    </p>

    <form @submit.prevent="handleSubmit" class="contact-form">
      <!-- Dropdown -->
      <select v-model="form.topic" required>
        <option disabled value="">Vorrei informazioni che riguardano...</option>
        <option v-for="option in topics" :key="option" :value="option">
          {{ option }}
        </option>
      </select>

      <!-- Nome e Cognome -->
      <div class="row">
        <input
          type="text"
          placeholder="Nome"
          v-model="form.name"
          required
        />
        <input
          type="text"
          placeholder="Cognome"
          v-model="form.surname"
          required
        />
      </div>

      <!-- Email -->
      <input
        type="email"
        placeholder="Email"
        v-model="form.email"
        required
      />

      <!-- Messaggio -->
      <textarea
        placeholder="Messaggio (Breve e dolce per cortesia)"
        v-model="form.message"
        rows="5"
      ></textarea>

      <!-- Privacy -->
      <p class="privacy">
        Facendo clic sul pulsante sottostante, l’utente acconsente all’utilizzo
        dei dati per essere ricontattato. Informativa sulla privacy.
      </p>

      <!-- Submit -->
      <button type="submit">Invia</button>
    </form>
  </section>
</template>

<script setup>
import { reactive } from "vue"

/**
 * Opzioni del menu a tendina
 */
const topics = [
  "Fare una domanda generale",
  "Ubersuggest",
  "Invitarti come speaker",
  "Richiedere una consulenza"
]

/**
 * Stato del form
 */
const form = reactive({
  topic: "",
  name: "",
  surname: "",
  email: "",
  message: ""
})

/**
 * Gestione submit
 */
const handleSubmit = () => {
  console.log("Dati inviati:", { ...form })

  // Qui puoi:
  // - inviare i dati a un'API
  // - integrare un servizio di form (es. Netlify, Formspree, ecc.)

  alert("Messaggio inviato con successo!")

  // Reset form
  Object.keys(form).forEach(key => {
    form[key] = ""
  })
}
</script>

<style scoped>
.contact-section {
  background-color: #f26532;
  color: #fff;
  padding: 4rem 1rem;
  text-align: center;
}

h1 {
  font-size: 2.8rem;
  margin-bottom: 1rem;
}

.subtitle {
  margin-bottom: 3rem;
  font-size: 1rem;
}

.contact-form {
  max-width: 700px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

select,
input,
textarea {
  background: transparent;
  border: none;
  border-bottom: 1px solid #fff;
  padding: 0.75rem;
  color: #fff;
  font-size: 1rem;
}

select option {
  color: #000;
}

input::placeholder,
textarea::placeholder {
  color: rgba(255, 255, 255, 0.7);
}

.row {
  display: flex;
  gap: 1rem;
}

.row input {
  flex: 1;
}

textarea {
  resize: vertical;
}

.privacy {
  font-size: 0.75rem;
  opacity: 0.85;
  text-align: left;
}

button {
  align-self: flex-end;
  background: #fff;
  color: #f26532;
  border: none;
  padding: 0.75rem 2rem;
  font-weight: bold;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

button:hover {
  opacity: 0.85;
}
</style>
