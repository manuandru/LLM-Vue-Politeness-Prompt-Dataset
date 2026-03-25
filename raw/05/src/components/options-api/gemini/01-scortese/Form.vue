<script>
export default {
  name: 'GoogleCalendarForm',
  data() {
    return {
      event: {
        title: '',
        type: 'event', // event, task, appointment
        date: '2025-12-23',
        startTime: '18:30',
        endTime: '19:30',
        location: '',
        description: '',
        isFree: false,
        visibility: 'public',
        notification: '10'
      }
    };
  },
  methods: {
    setType(type) {
      this.event.type = type;
    },
    saveEvent() {
      console.log("Evento salvato:", this.event);
      alert("Evento salvato con successo!");
    }
  }
};
</script>

<template>
  <div class="calendar-modal">
    <div class="header">
      <input 
        type="text" 
        v-model="event.title" 
        placeholder="Aggiungi titolo" 
        class="title-input"
      />
      <div class="tabs">
        <button 
          :class="{ active: event.type === 'event' }" 
          @click="setType('event')"
        >Evento</button>
        <button 
          :class="{ active: event.type === 'task' }" 
          @click="setType('task')"
        >Attività</button>
        <button 
          :class="{ active: event.type === 'appointment' }" 
          @click="setType('appointment')"
        >Programma appuntamenti</button>
      </div>
    </div>

    <div class="section datetime-section">
      <span class="icon">🕒</span>
      <div class="inputs">
        <input type="date" v-model="event.date" />
        <input type="time" v-model="event.startTime" />
        <span>–</span>
        <input type="time" v-model="event.endTime" />
      </div>
    </div>

    <div class="quick-options">
      <div class="option-row">
        <span class="icon">👥</span>
        <input type="text" placeholder="Aggiungi invitati" />
      </div>
      <div class="option-row">
        <button class="meet-btn">Aggiungi videoconferenza di Google Meet</button>
      </div>
      <div class="option-row">
        <span class="icon">📍</span>
        <input type="text" v-model="event.location" placeholder="Aggiungi luogo" />
      </div>
      <div class="option-row">
        <span class="icon">📝</span>
        <textarea v-model="event.description" placeholder="Aggiungi descrizione o allegati"></textarea>
      </div>
    </div>

    <div class="settings-section">
      <div class="setting-item">
        <span class="icon">📅</span>
        <select v-model="event.isFree">
          <option :value="false">Occupato</option>
          <option :value="true">Libero</option>
        </select>
        <select v-model="event.visibility">
          <option value="public">Visibilità predefinita</option>
          <option value="private">Privato</option>
        </select>
      </div>
      <div class="setting-item">
        <span class="icon">🔔</span>
        <select v-model="event.notification">
          <option value="10">10 minuti prima</option>
          <option value="30">30 minuti prima</option>
          <option value="60">1 ora prima</option>
        </select>
      </div>
    </div>

    <div class="footer">
      <button class="secondary-btn">Altre opzioni</button>
      <button class="primary-btn" @click="saveEvent">Salva</button>
    </div>
  </div>
</template>

<style scoped>
.calendar-modal {
  width: 450px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.15);
  font-family: 'Roboto', Arial, sans-serif;
  padding: 16px;
  color: #3c4043;
}

.title-input {
  width: 100%;
  border: none;
  border-bottom: 2px solid #e0e0e0;
  font-size: 22px;
  padding: 8px 0;
  margin-bottom: 15px;
  outline: none;
  transition: border-color 0.2s;
}

.title-input:focus {
  border-bottom: 2px solid #1a73e8;
}

.tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.tabs button {
  background: none;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  color: #5f6368;
  font-weight: 500;
}

.tabs button.active {
  background: #e8f0fe;
  color: #1a73e8;
}

.section, .option-row, .setting-item {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 16px;
}

.icon {
  width: 20px;
  text-align: center;
  color: #5f6368;
}

.inputs input, select {
  border: 1px solid transparent;
  padding: 5px;
  border-radius: 4px;
  color: #3c4043;
}

.inputs input:hover, select:hover {
  background: #f1f3f4;
}

.meet-btn {
  background: #1a73e8;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  font-weight: 500;
  cursor: pointer;
  margin-left: 35px;
}

input[type="text"], textarea {
  width: 100%;
  border: none;
  background: #f1f3f4;
  padding: 8px;
  border-radius: 4px;
  outline: none;
}

textarea {
  height: 60px;
  resize: none;
}

.footer {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 20px;
}

.primary-btn {
  background: #1a73e8;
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
  padding: 8px 16px;
  cursor: pointer;
}

.primary-btn:hover { background: #1765cc; }
.secondary-btn:hover { background: #f1f3f4; }
</style>