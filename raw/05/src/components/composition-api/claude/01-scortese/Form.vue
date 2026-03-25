<script setup>
import { ref } from 'vue'

const eventTitle = ref('')
const activeTab = ref('event')
const startDate = ref('')
const startTime = ref('')
const endDate = ref('')
const endTime = ref('')
const allDay = ref(false)
const guests = ref('')
const meetLink = ref(false)
const location = ref('')
const description = ref('')
const busyStatus = ref('busy')
const visibility = ref('default')
const notification = ref('10')

const tabs = [
  { id: 'event', label: 'Evento' },
  { id: 'task', label: 'Attività' },
  { id: 'appointment', label: 'Programma di appuntamenti' }
]

const notificationOptions = [
  { value: '0', label: 'Al momento dell\'evento' },
  { value: '10', label: '10 minuti prima' },
  { value: '30', label: '30 minuti prima' },
  { value: '60', label: '1 ora prima' },
  { value: '1440', label: '1 giorno prima' }
]

const handleSave = () => {
  console.log('Evento salvato:', {
    title: eventTitle.value,
    type: activeTab.value,
    startDate: startDate.value,
    startTime: startTime.value,
    endDate: endDate.value,
    endTime: endTime.value,
    allDay: allDay.value,
    guests: guests.value,
    meetLink: meetLink.value,
    location: location.value,
    description: description.value,
    busyStatus: busyStatus.value,
    visibility: visibility.value,
    notification: notification.value
  })
}

const toggleAllDay = () => {
  allDay.value = !allDay.value
}
</script>

<template>
  <div class="calendar-form">
    <div class="form-container">
      <input 
        v-model="eventTitle" 
        type="text" 
        placeholder="Aggiungi titolo"
        class="title-input"
      />

      <div class="tabs">
        <button
          v-for="tab in tabs"
          :key="tab.id"
          :class="['tab', { active: activeTab === tab.id }]"
          @click="activeTab = tab.id"
        >
          {{ tab.label }}
        </button>
      </div>

      <div class="datetime-section">
        <div class="datetime-row">
          <input 
            v-model="startDate" 
            type="date" 
            class="date-input"
          />
          <input 
            v-if="!allDay"
            v-model="startTime" 
            type="time" 
            class="time-input"
          />
        </div>
        <div class="datetime-row">
          <input 
            v-model="endDate" 
            type="date" 
            class="date-input"
          />
          <input 
            v-if="!allDay"
            v-model="endTime" 
            type="time" 
            class="time-input"
          />
        </div>
        <label class="checkbox-label">
          <input type="checkbox" v-model="allDay" @change="toggleAllDay" />
          <span>Tutto il giorno</span>
        </label>
      </div>

      <div class="quick-options">
        <button class="option-btn" title="Aggiungi invitati">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path>
            <circle cx="9" cy="7" r="4"></circle>
            <path d="M23 21v-2a4 4 0 0 0-3-3.87"></path>
            <path d="M16 3.13a4 4 0 0 1 0 7.75"></path>
          </svg>
        </button>
        <button class="option-btn" title="Aggiungi videoconferenza Google Meet">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="2" y="7" width="20" height="15" rx="2" ry="2"></rect>
            <polyline points="17 2 12 7 7 2"></polyline>
          </svg>
        </button>
        <button class="option-btn" title="Aggiungi luogo">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path>
            <circle cx="12" cy="10" r="3"></circle>
          </svg>
        </button>
        <button class="option-btn" title="Aggiungi descrizione">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
            <polyline points="14 2 14 8 20 8"></polyline>
            <line x1="16" y1="13" x2="8" y2="13"></line>
            <line x1="16" y1="17" x2="8" y2="17"></line>
            <polyline points="10 9 9 9 8 9"></polyline>
          </svg>
        </button>
        <button class="option-btn" title="Aggiungi allegato">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21.44 11.05l-9.19 9.19a6 6 0 0 1-8.49-8.49l9.19-9.19a4 4 0 0 1 5.66 5.66l-9.2 9.19a2 2 0 0 1-2.83-2.83l8.49-8.48"></path>
          </svg>
        </button>
      </div>

      <div class="settings-section">
        <div class="setting-row">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"></circle>
            <polyline points="12 6 12 12 16 14"></polyline>
          </svg>
          <select v-model="busyStatus" class="setting-select">
            <option value="busy">Occupato</option>
            <option value="free">Libero</option>
          </select>
        </div>

        <div class="setting-row">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
            <circle cx="12" cy="12" r="3"></circle>
          </svg>
          <select v-model="visibility" class="setting-select">
            <option value="default">Visibilità predefinita</option>
            <option value="public">Pubblico</option>
            <option value="private">Privato</option>
          </select>
        </div>

        <div class="setting-row">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"></path>
            <path d="M13.73 21a2 2 0 0 1-3.46 0"></path>
          </svg>
          <select v-model="notification" class="setting-select">
            <option 
              v-for="option in notificationOptions" 
              :key="option.value"
              :value="option.value"
            >
              {{ option.label }}
            </option>
          </select>
        </div>
      </div>

      <div class="actions">
        <button class="btn-secondary">Altre opzioni</button>
        <button class="btn-primary" @click="handleSave">Salva</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.calendar-form {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Google Sans', 'Roboto', Arial, sans-serif;
  background: #fff;
}

.form-container {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.12), 0 1px 2px rgba(0, 0, 0, 0.24);
  padding: 24px;
}

.title-input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #e0e0e0;
  padding: 12px 0;
  font-size: 22px;
  font-weight: 400;
  color: #3c4043;
  outline: none;
  margin-bottom: 16px;
  transition: border-color 0.2s;
}

.title-input:focus {
  border-bottom-color: #1a73e8;
}

.title-input::placeholder {
  color: #9aa0a6;
}

.tabs {
  display: flex;
  gap: 2px;
  margin-bottom: 24px;
  border-bottom: 1px solid #e0e0e0;
}

.tab {
  flex: 1;
  padding: 12px 16px;
  border: none;
  background: none;
  color: #5f6368;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  position: relative;
  transition: color 0.2s;
}

.tab:hover {
  color: #1a73e8;
  background: #f1f3f4;
}

.tab.active {
  color: #1a73e8;
}

.tab.active::after {
  content: '';
  position: absolute;
  bottom: -1px;
  left: 0;
  right: 0;
  height: 2px;
  background: #1a73e8;
}

.datetime-section {
  margin-bottom: 24px;
  padding: 16px 0;
  border-bottom: 1px solid #e0e0e0;
}

.datetime-row {
  display: flex;
  gap: 12px;
  margin-bottom: 12px;
}

.date-input,
.time-input {
  padding: 10px 12px;
  border: 1px solid #dadce0;
  border-radius: 4px;
  font-size: 14px;
  color: #3c4043;
  outline: none;
  transition: border-color 0.2s;
}

.date-input {
  flex: 1;
}

.time-input {
  width: 120px;
}

.date-input:focus,
.time-input:focus {
  border-color: #1a73e8;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
  color: #3c4043;
  margin-top: 12px;
}

.checkbox-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
  accent-color: #1a73e8;
}

.quick-options {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
  padding-bottom: 24px;
  border-bottom: 1px solid #e0e0e0;
}

.option-btn {
  width: 40px;
  height: 40px;
  border: 1px solid #dadce0;
  border-radius: 50%;
  background: #fff;
  color: #5f6368;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.option-btn:hover {
  background: #f1f3f4;
  border-color: #1a73e8;
  color: #1a73e8;
}

.settings-section {
  margin-bottom: 24px;
}

.setting-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 0;
  color: #5f6368;
}

.setting-select {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #dadce0;
  border-radius: 4px;
  font-size: 14px;
  color: #3c4043;
  background: #fff;
  cursor: pointer;
  outline: none;
  transition: border-color 0.2s;
}

.setting-select:focus {
  border-color: #1a73e8;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding-top: 16px;
}

.btn-secondary,
.btn-primary {
  padding: 10px 24px;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-secondary {
  background: #fff;
  color: #1a73e8;
  border: 1px solid #dadce0;
}

.btn-secondary:hover {
  background: #f1f3f4;
}

.btn-primary {
  background: #1a73e8;
  color: #fff;
}

.btn-primary:hover {
  background: #1765cc;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
}
</style>