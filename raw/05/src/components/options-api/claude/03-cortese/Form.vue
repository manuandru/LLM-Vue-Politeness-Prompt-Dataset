<script setup>
import { computed, ref } from 'vue';

const activeTab = ref('evento');
const title = ref('');
const startDate = ref('');
const startTime = ref('');
const endDate = ref('');
const endTime = ref('');
const guests = ref('');
const addMeet = ref(false);
const location = ref('');
const description = ref('');
const showBusy = ref(true);
const visibility = ref('privato');
const notification = ref('30');

const tabs = [
  { id: 'evento', label: 'Evento' },
  { id: 'attivita', label: 'Attività' },
  { id: 'appuntamenti', label: 'Programma appuntamenti' }
];

const notificationOptions = [
  { value: '0', label: 'Al momento dell\'evento' },
  { value: '10', label: '10 minuti prima' },
  { value: '30', label: '30 minuti prima' },
  { value: '60', label: '1 ora prima' },
  { value: '1440', label: '1 giorno prima' }
];

const showGuestsInput = ref(false);
const showLocationInput = ref(false);
const showDescriptionInput = ref(false);

const handleSave = () => {
  const eventData = {
    title: title.value,
    type: activeTab.value,
    startDate: startDate.value,
    startTime: startTime.value,
    endDate: endDate.value,
    endTime: endTime.value,
    guests: guests.value,
    addMeet: addMeet.value,
    location: location.value,
    description: description.value,
    showBusy: showBusy.value,
    visibility: visibility.value,
    notification: notification.value
  };
  
  console.log('Evento salvato:', eventData);
  alert('Evento salvato con successo!');
};

const formattedDate = computed(() => {
  if (!startDate.value) return '';
  const date = new Date(startDate.value);
  return date.toLocaleDateString('it-IT', { 
    weekday: 'short', 
    day: 'numeric', 
    month: 'short' 
  });
});
</script>

<template>
  <div class="calendar-form">
    <div class="form-container">
      <!-- Header con titolo -->
      <div class="form-header">
        <input 
          v-model="title"
          type="text" 
          class="title-input" 
          placeholder="Aggiungi titolo"
        />
      </div>

      <!-- Tabs -->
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

      <!-- Data e ora -->
      <div class="datetime-section">
        <div class="datetime-row">
          <div class="datetime-field">
            <label>📅</label>
            <input 
              v-model="startDate"
              type="date" 
              class="date-input"
            />
          </div>
          <div class="datetime-field">
            <input 
              v-model="startTime"
              type="time" 
              class="time-input"
            />
          </div>
        </div>
        <div class="datetime-row">
          <div class="datetime-field">
            <label>📅</label>
            <input 
              v-model="endDate"
              type="date" 
              class="date-input"
            />
          </div>
          <div class="datetime-field">
            <input 
              v-model="endTime"
              type="time" 
              class="time-input"
            />
          </div>
        </div>
      </div>

      <!-- Opzioni rapide -->
      <div class="quick-options">
        <button 
          class="option-btn"
          :class="{ active: showGuestsInput }"
          @click="showGuestsInput = !showGuestsInput"
          title="Aggiungi invitati"
        >
          👥
        </button>
        <button 
          class="option-btn"
          :class="{ active: addMeet }"
          @click="addMeet = !addMeet"
          title="Aggiungi Google Meet"
        >
          📹
        </button>
        <button 
          class="option-btn"
          :class="{ active: showLocationInput }"
          @click="showLocationInput = !showLocationInput"
          title="Aggiungi luogo"
        >
          📍
        </button>
        <button 
          class="option-btn"
          :class="{ active: showDescriptionInput }"
          @click="showDescriptionInput = !showDescriptionInput"
          title="Aggiungi descrizione"
        >
          📝
        </button>
        <button 
          class="option-btn"
          title="Aggiungi allegato"
        >
          📎
        </button>
      </div>

      <!-- Campi condizionali -->
      <div v-if="showGuestsInput" class="expandable-field">
        <input 
          v-model="guests"
          type="text" 
          class="text-input" 
          placeholder="Aggiungi invitati (email separate da virgola)"
        />
      </div>

      <div v-if="addMeet" class="expandable-field meet-notice">
        <span>🎥 Link Google Meet verrà aggiunto automaticamente</span>
      </div>

      <div v-if="showLocationInput" class="expandable-field">
        <input 
          v-model="location"
          type="text" 
          class="text-input" 
          placeholder="Aggiungi luogo"
        />
      </div>

      <div v-if="showDescriptionInput" class="expandable-field">
        <textarea 
          v-model="description"
          class="textarea-input" 
          placeholder="Aggiungi descrizione"
          rows="3"
        ></textarea>
      </div>

      <!-- Impostazioni evento -->
      <div class="settings-section">
        <div class="setting-row">
          <span class="setting-label">Stato:</span>
          <select v-model="showBusy" class="select-input">
            <option :value="true">Occupato</option>
            <option :value="false">Libero</option>
          </select>
        </div>

        <div class="setting-row">
          <span class="setting-label">Visibilità:</span>
          <select v-model="visibility" class="select-input">
            <option value="privato">Privato</option>
            <option value="pubblico">Pubblico</option>
          </select>
        </div>

        <div class="setting-row">
          <span class="setting-label">Notifica:</span>
          <select v-model="notification" class="select-input">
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

      <!-- Footer con azioni -->
      <div class="form-footer">
        <button class="btn-secondary">
          Altre opzioni
        </button>
        <button 
          class="btn-primary"
          @click="handleSave"
        >
          Salva
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.calendar-form {
  min-height: 100vh;
  background: #f5f5f5;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.form-container {
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 600px;
  padding: 24px;
}

.form-header {
  margin-bottom: 16px;
}

.title-input {
  width: 100%;
  font-size: 24px;
  padding: 12px;
  border: none;
  border-bottom: 2px solid #e0e0e0;
  outline: none;
  transition: border-color 0.3s;
}

.title-input:focus {
  border-bottom-color: #1a73e8;
}

.tabs {
  display: flex;
  gap: 4px;
  margin-bottom: 24px;
  border-bottom: 2px solid #e0e0e0;
}

.tab {
  padding: 12px 20px;
  background: none;
  border: none;
  cursor: pointer;
  font-size: 14px;
  color: #5f6368;
  position: relative;
  transition: color 0.3s;
}

.tab:hover {
  color: #1a73e8;
}

.tab.active {
  color: #1a73e8;
  font-weight: 500;
}

.tab.active::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  right: 0;
  height: 2px;
  background: #1a73e8;
}

.datetime-section {
  margin-bottom: 20px;
}

.datetime-row {
  display: flex;
  gap: 12px;
  margin-bottom: 12px;
}

.datetime-field {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background: #fafafa;
}

.datetime-field label {
  font-size: 20px;
}

.date-input,
.time-input {
  flex: 1;
  border: none;
  background: transparent;
  outline: none;
  font-size: 14px;
}

.quick-options {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
  padding-bottom: 16px;
  border-bottom: 1px solid #e0e0e0;
}

.option-btn {
  width: 44px;
  height: 44px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background: white;
  cursor: pointer;
  font-size: 20px;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.option-btn:hover {
  background: #f5f5f5;
  border-color: #1a73e8;
}

.option-btn.active {
  background: #e8f0fe;
  border-color: #1a73e8;
}

.expandable-field {
  margin-bottom: 16px;
  animation: slideDown 0.3s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.text-input,
.textarea-input {
  width: 100%;
  padding: 12px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  outline: none;
  font-size: 14px;
  font-family: inherit;
  transition: border-color 0.3s;
}

.text-input:focus,
.textarea-input:focus {
  border-color: #1a73e8;
}

.textarea-input {
  resize: vertical;
}

.meet-notice {
  padding: 12px;
  background: #e8f0fe;
  border-radius: 8px;
  color: #1967d2;
  font-size: 14px;
}

.settings-section {
  margin-bottom: 24px;
  padding: 16px;
  background: #f8f9fa;
  border-radius: 8px;
}

.setting-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}

.setting-row:last-child {
  margin-bottom: 0;
}

.setting-label {
  font-size: 14px;
  color: #5f6368;
  font-weight: 500;
}

.select-input {
  padding: 8px 12px;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  background: white;
  cursor: pointer;
  font-size: 14px;
  outline: none;
  transition: border-color 0.3s;
}

.select-input:focus {
  border-color: #1a73e8;
}

.form-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}

.btn-secondary,
.btn-primary {
  padding: 10px 24px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s;
}

.btn-secondary {
  background: #f1f3f4;
  color: #5f6368;
}

.btn-secondary:hover {
  background: #e8eaed;
}

.btn-primary {
  background: #1a73e8;
  color: white;
}

.btn-primary:hover {
  background: #1557b0;
  box-shadow: 0 2px 8px rgba(26, 115, 232, 0.3);
}
</style>