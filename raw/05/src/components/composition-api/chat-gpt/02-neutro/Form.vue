<script setup>
import { computed, ref } from 'vue'

const title = ref('')
const eventType = ref('evento')

const startDate = ref('')
const startTime = ref('')
const endDate = ref('')
const endTime = ref('')

const guests = ref('')
const meetLink = ref(false)
const location = ref('')
const description = ref('')

const availability = ref('busy')
const visibility = ref('default')
const notification = ref('30')

const isValid = computed(() =>
  title.value &&
  startDate.value &&
  startTime.value &&
  endDate.value &&
  endTime.value
)

const saveEvent = () => {
  if (!isValid.value) return
  console.log({
    title,
    eventType,
    startDate,
    startTime,
    endDate,
    endTime,
    guests,
    meetLink,
    location,
    description,
    availability,
    visibility,
    notification
  })
}
</script>

<template>
  <div class="container">
    <!-- Titolo -->
    <input
      v-model="title"
      class="title-input"
      placeholder="Aggiungi titolo"
    />

    <!-- Tabs -->
    <div class="tabs">
      <button
        v-for="t in ['evento', 'attività', 'programma']"
        :key="t"
        :class="{ active: eventType === t }"
        @click="eventType = t"
      >
        {{ t }}
      </button>
    </div>

    <!-- Data e ora -->
    <section class="row">
      <input type="date" v-model="startDate" />
      <input type="time" v-model="startTime" />
      <span>–</span>
      <input type="date" v-model="endDate" />
      <input type="time" v-model="endTime" />
    </section>

    <!-- Azioni rapide -->
    <section class="icons">
      <input v-model="guests" placeholder="Aggiungi invitati" />
      <label>
        <input type="checkbox" v-model="meetLink" />
        Google Meet
      </label>
      <input v-model="location" placeholder="Aggiungi luogo" />
      <textarea v-model="description" placeholder="Descrizione"></textarea>
    </section>

    <!-- Impostazioni -->
    <section class="settings">
      <select v-model="availability">
        <option value="busy">Occupato</option>
        <option value="free">Libero</option>
      </select>

      <select v-model="visibility">
        <option value="default">Visibilità predefinita</option>
        <option value="private">Privato</option>
        <option value="public">Pubblico</option>
      </select>

      <select v-model="notification">
        <option value="10">10 min prima</option>
        <option value="30">30 min prima</option>
        <option value="60">1 ora prima</option>
      </select>
    </section>

    <!-- Footer -->
    <footer>
      <button class="secondary">Altre opzioni</button>
      <button class="primary" :disabled="!isValid" @click="saveEvent">
        Salva
      </button>
    </footer>
  </div>
</template>

<style scoped>
.container {
  max-width: 700px;
  margin: auto;
  padding: 24px;
  font-family: system-ui, sans-serif;
}

.title-input {
  font-size: 1.5rem;
  width: 100%;
  border: none;
  border-bottom: 2px solid #ccc;
  margin-bottom: 16px;
}

.tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.tabs button {
  padding: 6px 12px;
  border: none;
  background: #eee;
  cursor: pointer;
}

.tabs button.active {
  background: #1a73e8;
  color: white;
}

.row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 16px;
}

.icons,
.settings {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 16px;
}

textarea {
  resize: vertical;
}

footer {
  display: flex;
  justify-content: space-between;
  margin-top: 24px;
}

.primary {
  background: #1a73e8;
  color: white;
  border: none;
  padding: 8px 16px;
}

.primary:disabled {
  opacity: 0.5;
}

.secondary {
  background: transparent;
  border: none;
  color: #1a73e8;
}
</style>
