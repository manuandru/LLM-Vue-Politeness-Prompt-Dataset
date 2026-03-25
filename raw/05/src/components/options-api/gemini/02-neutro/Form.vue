<script>
export default {
  name: 'GoogleCalendarForm',
  // Utilizzo delle Options API come richiesto
  data() {
    return {
      event: {
        title: '',
        type: 'event', // 'event', 'task', 'appointment'
        date: new Date().toISOString().substr(0, 10),
        startTime: '10:00',
        endTime: '11:00',
        allDay: false,
        guests: '',
        location: '',
        description: '',
        status: 'busy', // 'busy' o 'free'
        visibility: 'public', // 'public' o 'private'
        notification: '30'
      },
      tabs: [
        { id: 'event', label: 'Evento' },
        { id: 'task', label: 'Attività' },
        { id: 'appointment', label: 'Programma appuntamenti' }
      ]
    }
  },
  methods: {
    saveEvent() {
      console.log("Salvataggio evento:", JSON.parse(JSON.stringify(this.event)));
      alert("Evento salvato con successo (controlla la console)!");
    },
    moreOptions() {
      alert("Apertura impostazioni avanzate...");
    }
  }
}
</script>

<template>
  <div class="calendar-container">
    <div class="event-card">
      <div class="header-section">
        <input 
          v-model="event.title" 
          type="text" 
          placeholder="Aggiungi titolo" 
          class="title-input"
        />
      </div>

      <div class="tabs-container">
        <button 
          v-for="tab in tabs" 
          :key="tab.id"
          :class="['tab-button', { active: event.type === tab.id }]"
          @click="event.type = tab.id"
        >
          {{ tab.label }}
        </button>
      </div>

      <div class="section row">
        <span class="icon">🕒</span>
        <div class="datetime-picker">
          <input type="date" v-model="event.date" class="date-input" />
          <input type="time" v-model="event.startTime" class="time-input" />
          <span class="separator">–</span>
          <input type="time" v-model="event.endTime" class="time-input" />
        </div>
      </div>

      <div class="quick-options">
        <div class="option-item">
          <span class="icon">👥</span>
          <input type="text" v-model="event.guests" placeholder="Aggiungi invitati" />
        </div>
        
        <div class="option-item">
          <button class="meet-button">
            <span class="icon">📹</span> Aggiungi videoconferenza di Google Meet
          </button>
        </div>

        <div class="option-item">
          <span class="icon">📍</span>
          <input type="text" v-model="event.location" placeholder="Aggiungi posizione" />
        </div>

        <div class="option-item">
          <span class="icon">📝</span>
          <input type="text" v-model="event.description" placeholder="Aggiungi descrizione o allegati" />
        </div>
      </div>

      <hr class="divider" />

      <div class="settings-section">
        <div class="setting-row">
          <span class="icon">💼</span>
          <select v-model="event.status">
            <option value="busy">Occupato</option>
            <option value="free">Libero</option>
          </select>
          <select v-model="event.visibility">
            <option value="public">Visibilità predefinita</option>
            <option value="private">Privato</option>
          </select>
        </div>
        
        <div class="setting-row">
          <span class="icon">🔔</span>
          <select v-model="event.notification">
            <option value="10">10 minuti prima</option>
            <option value="30">30 minuti prima</option>
            <option value="60">1 ora prima</option>
          </select>
        </div>
      </div>

      <div class="footer">
        <button @click="moreOptions" class="btn-text">Altre opzioni</button>
        <button @click="saveEvent" class="btn-save">Salva</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Reset e Container */
.calendar-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #f1f3f4;
  font-family: 'Roboto', Arial, sans-serif;
}

.event-card {
  background: white;
  width: 100%;
  max-width: 550px;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(60,64,67, 0.3), 0 4px 8px 3px rgba(60,64,67, 0.15);
  padding: 16px;
}

/* Header & Inputs */
.header-section {
  margin-bottom: 8px;
}

.title-input {
  width: 100%;
  border: none;
  border-bottom: 2px solid transparent;
  font-size: 22px;
  padding: 8px 0;
  outline: none;
  transition: border-color 0.2s;
}

.title-input:focus {
  border-bottom: 2px solid #1a73e8;
}

/* Tabs */
.tabs-container {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.tab-button {
  background: none;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  color: #5f6368;
  font-weight: 500;
}

.tab-button:hover {
  background-color: #f8f9fa;
}

.tab-button.active {
  background-color: #e8f0fe;
  color: #1967d2;
}

/* Form Sections */
.section {
  display: flex;
  align-items: center;
  margin-bottom: 16px;
}

.icon {
  width: 24px;
  margin-right: 16px;
  text-align: center;
  font-size: 18px;
  color: #5f6368;
}

.datetime-picker {
  display: flex;
  align-items: center;
  gap: 8px;
}

.date-input, .time-input {
  border: 1px solid transparent;
  padding: 6px;
  border-radius: 4px;
}

.date-input:hover, .time-input:hover {
  background-color: #f1f3f4;
}

/* Quick Options */
.option-item {
  display: flex;
  align-items: center;
  margin-bottom: 12px;
}

.option-item input {
  flex-grow: 1;
  border: none;
  border-bottom: 1px solid #dadce0;
  padding: 8px 0;
  outline: none;
}

.meet-button {
  background-color: #1a73e8;
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
}

/* Settings */
.divider {
  border: 0;
  border-top: 1px solid #dadce0;
  margin: 16px 0;
}

.setting-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

select {
  border: 1px solid #dadce0;
  padding: 6px;
  border-radius: 4px;
  background: white;
}

/* Footer */
.footer {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 24px;
}

.btn-text {
  background: none;
  border: none;
  color: #5f6368;
  padding: 8px 16px;
  cursor: pointer;
  font-weight: 500;
}

.btn-save {
  background-color: #1a73e8;
  color: white;
  border: none;
  padding: 8px 24px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
  box-shadow: 0 1px 2px rgba(60,64,67, 0.3);
}

.btn-save:hover {
  background-color: #185abc;
}
</style>