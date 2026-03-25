<template>
  <div class="page">
    <h1>Come posso aiutarti?</h1>
    <p class="subtitle">
      Avete una domanda o siete interessati a lavorare con me e il mio team?<br />
      Compilate i campi del modulo sottostante.
    </p>

    <form @submit.prevent="submitForm" class="form">
      <!-- Select -->
      <select v-model="form.topic" required>
        <option value="" disabled>Vorrei informazioni che riguardano…</option>
        <option value="consulenza">Consulenza</option>
        <option value="collaborazione">Collaborazione</option>
        <option value="supporto">Supporto</option>
      </select>

      <!-- Name / Surname -->
      <div class="row">
        <input v-model="form.name" type="text" placeholder="Nome" required />
        <input v-model="form.surname" type="text" placeholder="Cognome" required />
      </div>

      <!-- Email -->
      <input v-model="form.email" type="email" placeholder="Email" required />

      <!-- Message -->
      <textarea
        v-model="form.message"
        placeholder="Messaggio (Breve e dolce per cortesia)"
        required
      ></textarea>

      <p class="privacy">
        Facendo clic sul pulsante sottostante, l’utente acconsente all’utilizzo dei
        dati forniti per essere ricontattato. Informativa sulla privacy.
      </p>

      <button type="submit">INVIA</button>
    </form>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  topic: '',
  name: '',
  surname: '',
  email: '',
  message: ''
})

const submitForm = () => {
  console.log('Dati inviati:', { ...form })
  alert('Messaggio inviato con successo!')

  // reset
  form.topic = ''
  form.name = ''
  form.surname = ''
  form.email = ''
  form.message = ''
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #f26b3a;
  color: white;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
}

h1 {
  font-size: 3rem;
  margin-bottom: 10px;
}

.subtitle {
  text-align: center;
  margin-bottom: 40px;
}

.form {
  width: 100%;
  max-width: 700px;
}

select,
input,
textarea {
  width: 100%;
  background: transparent;
  border: none;
  border-bottom: 1px solid white;
  color: white;
  padding: 12px 0;
  margin-bottom: 30px;
  font-size: 1rem;
}

select option {
  color: black;
}

.row {
  display: flex;
  gap: 40px;
}

textarea {
  border: 1px solid rgba(255, 255, 255, 0.4);
  padding: 15px;
  min-height: 120px;
  resize: vertical;
}

::placeholder {
  color: rgba(255, 255, 255, 0.7);
}

.privacy {
  font-size: 0.75rem;
  margin-bottom: 30px;
}

button {
  background: white;
  color: #f26b3a;
  border: none;
  padding: 12px 40px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}
</style>
