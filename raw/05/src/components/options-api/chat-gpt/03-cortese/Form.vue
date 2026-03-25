<script setup>
import { reactive } from 'vue'

// Stato principale dell'evento
const event = reactive({
  title: '',
  type: 'event', // event | task | appointment
  startDate: '',
  startTime: '',
  endDate: '',
  endTime: '',
  guests: [],
  meetLink: false,
  location: '',
  description: '',
  attachments: [],
  availability: 'busy', // busy | free
  visibility: 'private', // private | public
  notifications: 10 // minuti prima
})

// Tipi di evento
const eventTypes = ['event', 'task', 'appointment']

// Funzioni
function addGuest(email) {
  if(email && !event.guests.includes(email)) {
    event.guests.push(email)
  }
}

function removeGuest(index) {
  event.guests.splice(index, 1)
}

function toggleMeetLink() {
  event.meetLink = !event.meetLink
}

function saveEvent() {
  console.log('Evento salvato:', JSON.parse(JSON.stringify(event)))
  // qui potresti aggiungere chiamata API a Google Calendar
}
</script>

<template>
  <div class="calendar-form">
    <!-- Titolo -->
    <input 
      v-model="event.title" 
      placeholder="Titolo dell'impegno" 
      class="title-input"
    />

    <!-- Tipo evento -->
    <div class="event-types">
      <button 
        v-for="type in eventTypes" 
        :key="type" 
        :class="{ active: event.type === type }"
        @click="event.type = type"
      >{{ type }}</button>
    </div>

    <!-- Data e orario -->
    <div class="date-time">
      <input type="date" v-model="event.startDate" />
      <input type="time" v-model="event.startTime" />
      <span> - </span>
      <input type="date" v-model="event.endDate" />
      <input type="time" v-model="event.endTime" />
    </div>

    <!-- Opzioni rapide -->
    <div class="quick-options">
      <div>
        <label>Invitati:</label>
        <input type="email" v-model="newGuest" placeholder="Email invitato" @keyup.enter="addGuest(newGuest); newGuest=''" />
        <ul>
          <li v-for="(guest, index) in event.guests" :key="index">
            {{ guest }} <button @click="removeGuest(index)">x</button>
          </li>
        </ul>
      </div>
      <div>
        <label>
          <input type="checkbox" v-model="event.meetLink" /> Google Meet
        </label>
      </div>
      <div>
        <input type="text" v-model="event.location" placeholder="Luogo" />
      </div>
      <div>
        <textarea v-model="event.description" placeholder="Descrizione / allegati"></textarea>
      </div>
    </div>

    <!-- Impostazioni -->
    <div class="settings">
      <label>
        Disponibilità:
        <select v-model="event.availability">
          <option value="busy">Occupato</option>
          <option value="free">Libero</option>
        </select>
      </label>
      <label>
        Visibilità:
        <select v-model="event.visibility">
          <option value="private">Privato</option>
          <option value="public">Pubblico</option>
        </select>
      </label>
      <label>
        Notifica (minuti prima):
        <input type="number" v-model="event.notifications" min="0" />
      </label>
    </div>

    <!-- Azioni -->
    <div class="actions">
      <button>Più opzioni</button>
      <button @click="saveEvent">Salva</button>
    </div>
  </div>
</template>

<style scoped>
.calendar-form {
  max-width: 600px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.title-input {
  font-size: 1.2em;
  padding: 8px;
}
.event-types button {
  margin-right: 8px;
}
.event-types .active {
  font-weight: bold;
  background-color: #4285f4;
  color: white;
}
.date-time input {
  margin-right: 4px;
}
.quick-options div {
  margin-top: 8px;
}
.settings label {
  display: block;
  margin-top: 4px;
}
.actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 12px;
}
</style>
