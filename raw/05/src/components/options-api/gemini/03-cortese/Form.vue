<script setup>
import { reactive } from 'vue'

// Stato del form
const eventData = reactive({
  title: '',
  type: 'event', // event, task, appointment
  startDate: new Date().toISOString().substr(0, 10),
  startTime: '10:00',
  endDate: new Date().toISOString().substr(0, 10),
  endTime: '11:00',
  guests: '',
  hasMeet: false,
  location: '',
  description: '',
  status: 'busy', // busy, free
  visibility: 'public', // public, private
  notification: 30
})

// Gestione dei tab
const tabs = [
  { id: 'event', label: 'Evento' },
  { id: 'task', label: 'Attività' },
  { id: 'appointment', label: 'Programma appuntamenti' }
]

const saveEvent = () => {
  console.log('Salvataggio evento in corso...', { ...eventData })
  alert('Evento salvato! Controlla la console per i dettagli.')
}
</script>

<template>
  <div class="calendar-modal">
    <div class="header">
      <input 
        v-model="eventData.title" 
        type="text" 
        placeholder="Aggiungi titolo" 
        class="title-input"
      />
    </div>

    <div class="tabs-container">
      <button 
        v-for="tab in tabs" 
        :key="tab.id"
        @click="eventData.type = tab.id"
        :class="['tab-btn', { active: eventData.type === tab.id }]"
      >
        {{ tab.label }}
      </button>
    </div>

    <div class="form-content">
      <div class="row section">
        <span class="icon">🕒</span>
        <div class="date-time-picker">
          <input type="date" v-model="eventData.startDate" />
          <input type="time" v-model="eventData.startTime" />
          <span>–</span>
          <input type="time" v-model="eventData.endTime" />
          <input type="date" v-model="eventData.endDate" />
        </div>
      </div>

      <div class="quick-options">
        <div class="row">
          <span class="icon">👥</span>
          <input v-model="eventData.guests" type="text" placeholder="Aggiungi invitati" />
        </div>

        <div class="row">
          <span class="icon">📹</span>
          <button 
            @click="eventData.hasMeet = !eventData.hasMeet" 
            :class="['meet-btn', { active: eventData.hasMeet }]"
          >
            {{ eventData.hasMeet ? 'Link Meet generato' : 'Aggiungi videoconferenza Google Meet' }}
          </button>
        </div>

        <div class="row">
          <span class="icon">📍</span>
          <input v-model="eventData.location" type="text" placeholder="Aggiungi posizione" />
        </div>

        <div class="row">
          <span class="icon">📝</span>
          <textarea v-model="eventData.description" placeholder="Aggiungi descrizione o allegati"></textarea>
        </div>
      </div>

      <hr />

      <div class="settings-row">
        <div class="setting-item">
          <span class="icon">💼</span>
          <select v-model="eventData.status">
            <option value="busy">Occupato</option>
            <option value="free">Libero</option>
          </select>
        </div>

        <div class="setting-item">
          <span class="icon">🔒</span>
          <select v-model="eventData.visibility">
            <option value="public">Visibilità predefinita</option>
            <option value="private">Privato</option>
          </select>
        </div>

        <div class="setting-item">
          <span class="icon">🔔</span>
          <select v-model="eventData.notification">
            <option :value="10">10 minuti prima</option>
            <option :value="30">30 minuti prima</option>
            <option :value="60">1 ora prima</option>
          </select>
        </div>
      </div>
    </div>

    <div class="footer">
      <button class="secondary-btn">Altre opzioni</button>
      <button @click="saveEvent" class="save-btn">Salva</button>
    </div>
  </div>
</template>

<style scoped>
.calendar-modal {
  max-width: 500px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.15);
  font-family: 'Roboto', Arial, sans-serif;
  padding: 16px;
  color: #3c4043;
}

.header {
  margin-bottom: 8px;
}

.title-input {
  width: 100%;
  border: none;
  border-bottom: 2px solid #e0e0e0;
  font-size: 22px;
  padding: 8px 0;
  outline: none;
  transition: border-color 0.2s;
}

.title-input:focus {
  border-bottom-color: #1a73e8;
}

.tabs-container {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.tab-btn {
  background: none;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
  color: #5f6368;
}

.tab-btn.active {
  background-color: #e8f0fe;
  color: #1a73e8;
}

.form-content {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.icon {
  width: 24px;
  font-size: 18px;
  color: #5f6368;
}

.date-time-picker {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 14px;
}

.date-time-picker input {
  border: 1px solid transparent;
  padding: 4px;
  border-radius: 4px;
}

.date-time-picker input:hover {
  background: #f1f3f4;
}

input[type="text"], textarea, select {
  flex-grow: 1;
  border: 1px solid transparent;
  padding: 8px;
  border-radius: 4px;
  background: #f1f3f4;
}

textarea {
  min-height: 60px;
  resize: vertical;
}

.meet-btn {
  background-color: #1a73e8;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
}

.meet-btn.active {
  background-color: #188038;
}

hr {
  border: 0;
  border-top: 1px solid #e0e0e0;
  margin: 12px 0;
}

.settings-row {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.setting-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.footer {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 24px;
}

.save-btn {
  background-color: #1a73e8;
  color: white;
  border: none;
  padding: 8px 24px;
  border-radius: 4px;
  font-weight: 500;
  cursor: pointer;
}

.secondary-btn {
  background: none;
  border: none;
  color: #5f6368;
  font-weight: 500;
  cursor: pointer;
  padding: 8px;
}

.save-btn:hover {
  background-color: #1765cc;
  box-shadow: 0 1px 3px rgba(0,0,0,0.2);
}
</style>