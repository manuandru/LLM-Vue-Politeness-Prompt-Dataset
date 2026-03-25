<template>
  <div class="gc-form">
    <!-- Titolo -->
    <input
      v-model="title"
      class="title"
      type="text"
      placeholder="Aggiungi titolo"
    />

    <!-- Tipo -->
    <div class="tabs">
      <button
        v-for="t in types"
        :key="t"
        :class="{ active: type === t }"
        @click="type = t"
      >
        {{ t }}
      </button>
    </div>

    <!-- Data e ora -->
    <div class="row">
      <input type="date" v-model="startDate" />
      <input type="time" v-model="startTime" />
      <span>–</span>
      <input type="date" v-model="endDate" />
      <input type="time" v-model="endTime" />
    </div>

    <!-- Azioni rapide -->
    <div class="icons">
      <button title="Aggiungi invitati">👤</button>
      <button title="Aggiungi Google Meet">🎥</button>
      <button title="Aggiungi luogo">📍</button>
      <button title="Descrizione / Allegati">📝</button>
    </div>

    <!-- Opzioni -->
    <div class="row">
      <select v-model="availability">
        <option value="busy">Occupato</option>
        <option value="free">Libero</option>
      </select>

      <select v-model="visibility">
        <option value="default">Predefinita</option>
        <option value="public">Pubblica</option>
        <option value="private">Privata</option>
      </select>

      <select v-model="notification">
        <option value="10">10 minuti prima</option>
        <option value="30">30 minuti prima</option>
        <option value="60">1 ora prima</option>
      </select>
    </div>

    <!-- Azioni finali -->
    <div class="actions">
      <button class="secondary">Altre opzioni</button>
      <button class="primary" @click="saveEvent">Salva</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const title = ref('')
const type = ref('Evento')
const types = ['Evento', 'Attività', 'Programma appuntamenti']

const startDate = ref('')
const startTime = ref('')
const endDate = ref('')
const endTime = ref('')

const availability = ref('busy')
const visibility = ref('default')
const notification = ref('10')

function saveEvent() {
  const event = {
    title: title.value,
    type: type.value,
    start: `${startDate.value} ${startTime.value}`,
    end: `${endDate.value} ${endTime.value}`,
    availability: availability.value,
    visibility: visibility.value,
    notification: notification.value,
  }
  console.log('Evento salvato:', event)
}
</script>

<style scoped>
.gc-form {
  max-width: 600px;
  padding: 16px;
  font-family: Roboto, Arial, sans-serif;
}

.title {
  width: 100%;
  font-size: 22px;
  border: none;
  border-bottom: 1px solid #ccc;
  margin-bottom: 12px;
}

.tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
}

.tabs button {
  background: none;
  border: none;
  padding: 6px 10px;
  cursor: pointer;
}

.tabs .active {
  border-bottom: 2px solid #1a73e8;
  font-weight: 500;
}

.row {
  display: flex;
  gap: 8px;
  align-items: center;
  margin-bottom: 12px;
}

.icons {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}

.icons button {
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

.primary {
  background: #1a73e8;
  color: white;
  border: none;
  padding: 6px 14px;
  border-radius: 4px;
}

.secondary {
  background: none;
  border: none;
  color: #1a73e8;
}
</style>
