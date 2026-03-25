<script>
export default {
  data() {
    return {
      activeTab: 'evento',
      title: '',
      startDate: '',
      startTime: '',
      endDate: '',
      endTime: '',
      allDay: false,
      guests: '',
      location: '',
      description: '',
      meetLink: false,
      availability: 'occupato',
      visibility: 'predefinito',
      notification: '30',
      color: '#1a73e8'
    }
  },
  methods: {
    saveEvent() {
      console.log('Evento salvato:', {
        title: this.title,
        startDate: this.startDate,
        startTime: this.startTime,
        endDate: this.endDate,
        endTime: this.endTime,
        allDay: this.allDay,
        guests: this.guests,
        location: this.location,
        description: this.description,
        meetLink: this.meetLink,
        availability: this.availability,
        visibility: this.visibility,
        notification: this.notification
      })
    },
    cancel() {
      this.$emit('close')
    },
    toggleAllDay() {
      this.allDay = !this.allDay
    }
  }
}
</script>

<template>
  <div class="calendar-modal">
    <div class="modal-content">
      <div class="header">
        <input 
          v-model="title"
          type="text" 
          class="title-input" 
          placeholder="Aggiungi titolo"
        >
      </div>

      <div class="tabs">
        <button 
          :class="['tab', { active: activeTab === 'evento' }]"
          @click="activeTab = 'evento'"
        >
          <span class="icon">📅</span>
          Evento
        </button>
        <button 
          :class="['tab', { active: activeTab === 'attivita' }]"
          @click="activeTab = 'attivita'"
        >
          <span class="icon">✓</span>
          Attività
        </button>
        <button 
          :class="['tab', { active: activeTab === 'programma' }]"
          @click="activeTab = 'programma'"
        >
          <span class="icon">🔄</span>
          Programma di appuntamenti
        </button>
      </div>

      <div class="form-section">
        <div class="date-time-row">
          <span class="icon-label">🕐</span>
          <div class="date-time-inputs">
            <div class="date-row">
              <input v-model="startDate" type="date" class="date-input">
              <input v-if="!allDay" v-model="startTime" type="time" class="time-input">
            </div>
            <div class="date-row">
              <input v-model="endDate" type="date" class="date-input">
              <input v-if="!allDay" v-model="endTime" type="time" class="time-input">
            </div>
            <label class="checkbox-label">
              <input type="checkbox" v-model="allDay" @change="toggleAllDay">
              <span>Tutto il giorno</span>
            </label>
          </div>
        </div>

        <div class="quick-actions">
          <button class="action-btn" title="Aggiungi invitati">
            <span class="icon">👥</span>
          </button>
          <button class="action-btn" :class="{ active: meetLink }" @click="meetLink = !meetLink" title="Aggiungi videoconferenza Google Meet">
            <span class="icon">📹</span>
          </button>
          <button class="action-btn" title="Aggiungi luogo">
            <span class="icon">📍</span>
          </button>
          <button class="action-btn" title="Aggiungi descrizione">
            <span class="icon">📝</span>
          </button>
          <button class="action-btn" title="Allega file">
            <span class="icon">📎</span>
          </button>
        </div>

        <div class="expandable-section">
          <div class="input-row">
            <span class="icon-label">👥</span>
            <input 
              v-model="guests"
              type="text" 
              class="text-input" 
              placeholder="Aggiungi invitati"
            >
          </div>

          <div class="input-row">
            <span class="icon-label">📍</span>
            <input 
              v-model="location"
              type="text" 
              class="text-input" 
              placeholder="Aggiungi luogo"
            >
          </div>

          <div class="input-row">
            <span class="icon-label">📝</span>
            <textarea 
              v-model="description"
              class="text-input textarea" 
              placeholder="Aggiungi descrizione"
              rows="3"
            ></textarea>
          </div>
        </div>

        <div class="settings-row">
          <div class="setting-item">
            <span class="icon-label">⏰</span>
            <select v-model="availability" class="select-input">
              <option value="occupato">Occupato</option>
              <option value="libero">Libero</option>
            </select>
          </div>

          <div class="setting-item">
            <span class="icon-label">👁️</span>
            <select v-model="visibility" class="select-input">
              <option value="predefinito">Predefinito</option>
              <option value="pubblico">Pubblico</option>
              <option value="privato">Privato</option>
            </select>
          </div>

          <div class="setting-item">
            <span class="icon-label">🔔</span>
            <select v-model="notification" class="select-input">
              <option value="0">Al momento dell'evento</option>
              <option value="15">15 minuti prima</option>
              <option value="30">30 minuti prima</option>
              <option value="60">1 ora prima</option>
              <option value="1440">1 giorno prima</option>
            </select>
          </div>
        </div>
      </div>

      <div class="footer">
        <button class="btn-text" @click="cancel">Altre opzioni</button>
        <button class="btn-primary" @click="saveEvent">Salva</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.calendar-modal {
  font-family: 'Google Sans', 'Roboto', Arial, sans-serif;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 8px 10px 1px rgba(0,0,0,0.14), 0 3px 14px 2px rgba(0,0,0,0.12), 0 5px 5px -3px rgba(0,0,0,0.2);
  width: 100%;
  max-width: 720px;
  margin: 20px auto;
}

.modal-content {
  padding: 0;
}

.header {
  padding: 24px 24px 16px;
  border-bottom: 1px solid #e0e0e0;
}

.title-input {
  width: 100%;
  border: none;
  font-size: 22px;
  font-weight: 400;
  padding: 8px 0;
  outline: none;
  color: #3c4043;
}

.title-input::placeholder {
  color: #5f6368;
}

.tabs {
  display: flex;
  border-bottom: 1px solid #e0e0e0;
  padding: 0 24px;
  gap: 4px;
}

.tab {
  background: none;
  border: none;
  padding: 12px 16px;
  cursor: pointer;
  font-size: 14px;
  color: #5f6368;
  display: flex;
  align-items: center;
  gap: 8px;
  border-bottom: 2px solid transparent;
  transition: all 0.2s;
}

.tab:hover {
  background: #f1f3f4;
  border-radius: 4px 4px 0 0;
}

.tab.active {
  color: #1a73e8;
  border-bottom-color: #1a73e8;
}

.tab .icon {
  font-size: 18px;
}

.form-section {
  padding: 24px;
}

.date-time-row {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
}

.icon-label {
  font-size: 20px;
  min-width: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #5f6368;
  margin-top: 8px;
}

.date-time-inputs {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.date-row {
  display: flex;
  gap: 12px;
}

.date-input,
.time-input {
  border: 1px solid #dadce0;
  border-radius: 4px;
  padding: 10px 12px;
  font-size: 14px;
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
  font-size: 14px;
  color: #3c4043;
  cursor: pointer;
  user-select: none;
}

.checkbox-label input[type="checkbox"] {
  cursor: pointer;
  width: 18px;
  height: 18px;
  accent-color: #1a73e8;
}

.quick-actions {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid #e0e0e0;
}

.action-btn {
  width: 40px;
  height: 40px;
  border: 1px solid #dadce0;
  border-radius: 50%;
  background: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  transition: all 0.2s;
}

.action-btn:hover {
  background: #f1f3f4;
  border-color: #1a73e8;
}

.action-btn.active {
  background: #e8f0fe;
  border-color: #1a73e8;
}

.expandable-section {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 24px;
}

.input-row {
  display: flex;
  gap: 16px;
}

.text-input {
  flex: 1;
  border: none;
  border-bottom: 1px solid #dadce0;
  padding: 8px 0;
  font-size: 14px;
  outline: none;
  font-family: inherit;
  transition: border-color 0.2s;
}

.text-input:focus {
  border-bottom-color: #1a73e8;
}

.text-input::placeholder {
  color: #5f6368;
}

.textarea {
  border: 1px solid #dadce0;
  border-radius: 4px;
  padding: 10px 12px;
  resize: vertical;
}

.settings-row {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding-top: 16px;
  border-top: 1px solid #e0e0e0;
}

.setting-item {
  display: flex;
  gap: 16px;
  align-items: center;
}

.select-input {
  flex: 1;
  border: 1px solid #dadce0;
  border-radius: 4px;
  padding: 10px 12px;
  font-size: 14px;
  outline: none;
  cursor: pointer;
  background: #fff;
  transition: border-color 0.2s;
}

.select-input:focus {
  border-color: #1a73e8;
}

.footer {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  padding: 16px 24px;
  border-top: 1px solid #e0e0e0;
}

.btn-text {
  background: none;
  border: none;
  color: #1a73e8;
  padding: 8px 16px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  border-radius: 4px;
  transition: background 0.2s;
}

.btn-text:hover {
  background: #f1f3f4;
}

.btn-primary {
  background: #1a73e8;
  color: #fff;
  border: none;
  padding: 8px 24px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  border-radius: 4px;
  transition: background 0.2s;
}

.btn-primary:hover {
  background: #1765cc;
  box-shadow: 0 1px 2px 0 rgba(60,64,67,0.3), 0 1px 3px 1px rgba(60,64,67,0.15);
}

.btn-primary:active {
  background: #1557b0;
}

@media (max-width: 768px) {
  .calendar-modal {
    max-width: 100%;
    margin: 0;
    border-radius: 0;
  }
  
  .tabs {
    overflow-x: auto;
  }
  
  .date-row {
    flex-direction: column;
  }
  
  .time-input {
    width: 100%;
  }
}
</style>