<script setup>
import { computed, reactive } from 'vue'

const event = reactive({
  title: '',
  type: 'event', // event | task | schedule
  startDate: '',
  startTime: '',
  endDate: '',
  endTime: '',
  guests: '',
  meet: false,
  location: '',
  description: '',
  busy: true,
  visibility: 'default', // default | private
  notification: '30' // minutes
})

const isValid = computed(() => {
  return event.title && event.startDate && event.startTime
})

function saveEvent() {
  if (!isValid.value) return
  console.log('Evento salvato:', { ...event })
}
</script>

<template>
  <form class="calendar-form" @submit.prevent="saveEvent">
    <!-- Titolo -->
    <input
      v-model="event.title"
      class="title-input"
      type="text"
      placeholder="Aggiungi titolo"
    />

    <!-- Tipo -->
    <div class="tabs">
      <button
        v-for="t in ['event', 'task', 'schedule']"
        :key="t"
        :class="{ active: event.type === t }"
        type="button"
        @click="event.type = t"
      >
        {{ t }}
      </button>
    </div>

    <!-- Data e ora -->
    <div class="datetime">
      <input type="date" v-model="event.startDate" />
      <input type="time" v-model="event.startTime" />
      <span>—</span>
      <input type="date" v-model="event.endDate" />
      <input type="time" v-model="event.endTime" />
    </div>

    <!-- Opzioni rapide -->
    <div class="options">
      <input
        type="text"
        v-model="event.guests"
        placeholder="Aggiungi invitati"
      />
      <label>
        <input type="checkbox" v-model="event.meet" />
        Google Meet
      </label>
      <input
        type="text"
        v-model="event.location"
        placeholder="Aggiungi luogo"
      />
    </div>

    <!-- Descrizione -->
    <textarea
      v-model="event.description"
      placeholder="Aggiungi descrizione"
    />

    <!-- Impostazioni -->
    <div class="settings">
      <select v-model="event.busy">
        <option :value="true">Occupato</option>
        <option :value="false">Libero</option>
      </select>

      <select v-model="event.visibility">
        <option value="default">Visibilità predefinita</option>
        <option value="private">Privato</option>
      </select>

      <select v-model="event.notification">
        <option value="10">10 min prima</option>
        <option value="30">30 min prima</option>
        <option value="60">1 ora prima</option>
      </select>
    </div>

    <!-- Azioni -->
    <div class="actions">
      <button type="button">Altre opzioni</button>
      <button type="submit" :disabled="!isValid">Salva</button>
    </div>
  </form>
</template>

<style scoped>
.calendar-form {
  max-width: 600px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.title-input {
  font-size: 1.4rem;
  border: none;
  border-bottom: 1px solid #ccc;
}
.tabs button {
  margin-right: 8px;
}
.tabs .active {
  font-weight: bold;
}
.datetime,
.options,
.settings,
.actions {
  display: flex;
  gap: 8px;
  align-items: center;
}
textarea {
  resize: vertical;
}
.actions {
  justify-content: flex-end;
}
</style>
