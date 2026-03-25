<script setup>
import { reactive } from 'vue';

// --- STATO DEL FORM ---
const eventData = reactive({
  title: '',
  type: 'evento', // evento, attività, programma
  date: new Date().toISOString().substr(0, 10),
  startTime: '10:00',
  endTime: '11:00',
  isAllDay: false,
  guests: '',
  hasMeetLink: false,
  location: '',
  description: '',
  isOccupied: true,
  visibility: 'predefinita',
  reminder: '30'
});

// --- LOGICA ---
const saveEvent = () => {
  console.log('Evento salvato:', { ...eventData });
  alert('Evento salvato con successo!');
};

const setType = (type) => {
  eventData.type = type;
};
</script>

<template>
  <div class="calendar-modal">
    <header class="header">
      <input 
        v-model="eventData.title" 
        type="text" 
        placeholder="Aggiungi titolo" 
        class="title-input"
        autofocus
      />
    </header>

    <nav class="tabs">
      <button 
        v-for="t in ['evento', 'attività', 'programma di appuntamenti']" 
        :key="t"
        :class="['tab-btn', { active: eventData.type === t }]"
        @click="setType(t)"
      >
        {{ t.charAt(0).toUpperCase() + t.slice(1) }}
      </button>
    </nav>

    <section class="section date-time">
      <span class="icon">🕒</span>
      <div class="inputs">
        <input type="date" v-model="eventData.date" />
        <template v-if="!eventData.isAllDay">
          <input type="time" v-model="eventData.startTime" />
          <span>–</span>
          <input type="time" v-model="eventData.endTime" />
        </template>
        <label class="checkbox-label">
          <input type="checkbox" v-model="eventData.isAllDay" /> Tutto il giorno
        </label>
      </div>
    </section>

    <section class="quick-options">
      <div class="option-row">
        <span class="icon">👥</span>
        <input type="text" v-model="eventData.guests" placeholder="Aggiungi invitati" />
      </div>
      
      <div class="option-row">
        <span class="icon">📹</span>
        <button 
          @click="eventData.hasMeetLink = !eventData.hasMeetLink" 
          :class="['btn-meet', { active: eventData.hasMeetLink }]"
        >
          {{ eventData.hasMeetLink ? 'Link Google Meet aggiunto' : 'Aggiungi videoconferenza di Google Meet' }}
        </button>
      </div>

      <div class="option-row">
        <span class="icon">📍</span>
        <input type="text" v-model="eventData.location" placeholder="Aggiungi posizione" />
      </div>

      <div class="option-row">
        <span class="icon">📝</span>
        <textarea v-model="eventData.description" placeholder="Aggiungi descrizione o allegati"></textarea>
      </div>
    </section>

    <section class="settings-row">
      <div class="setting">
        <span class="icon">👤</span>
        <select v-model="eventData.isOccupied">
          <option :value="true">Occupato</option>
          <option :value="false">Libero</option>
        </select>
        <select v-model="eventData.visibility">
          <option value="predefinita">Visibilità predefinita</option>
          <option value="pubblico">Pubblico</option>
          <option value="privato">Privato</option>
        </select>
      </div>
      
      <div class="setting">
        <span class="icon">🔔</span>
        <select v-model="eventData.reminder">
          <option value="10">10 minuti prima</option>
          <option value="30">30 minuti prima</option>
          <option value="60">1 ora prima</option>
        </select>
      </div>
    </section>

    <footer class="footer">
      <button class="btn-text">Altre opzioni</button>
      <button class="btn-save" @click="saveEvent">Salva</button>
    </footer>
  </div>
</template>

<style scoped>
/* Reset e Variabili */
:host {
  --primary-blue: #1a73e8;
  --text-gray: #3c4043;
  --border-color: #dadce0;
}

.calendar-modal {
  width: 100%;
  max-width: 500px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 24px 38px 3px rgba(0,0,0,0.14);
  padding: 16px;
  font-family: 'Roboto', Arial, sans-serif;
  color: var(--text-gray);
  margin: 20px auto;
}

/* Header */
.header {
  margin-bottom: 8px;
  padding-left: 40px;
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
  border-bottom-color: var(--primary-blue);
}

/* Tabs */
.tabs {
  display: flex;
  gap: 8px;
  margin-left: 40px;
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
  background: #e8f0fe;
  color: var(--primary-blue);
}

/* Form Sections */
.section, .option-row, .setting {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 16px;
}

.icon {
  width: 24px;
  font-size: 18px;
  text-align: center;
  color: #70757a;
}

.inputs {
  display: flex;
  align-items: center;
  gap: 8px;
}

input[type="date"], input[type="time"], select, textarea {
  border: 1px solid transparent;
  padding: 6px;
  border-radius: 4px;
  font-size: 14px;
}

input:hover, select:hover, textarea:hover {
  background: #f1f3f4;
}

input[type="text"], textarea {
  width: 100%;
  border: none;
  background: #f1f3f4;
  padding: 10px;
}

textarea {
  resize: vertical;
  min-height: 60px;
}

.btn-meet {
  background: var(--primary-blue);
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
}

.btn-meet.active {
  background: #188038;
}

/* Footer */
.footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
  padding-top: 16px;
  border-top: 1px solid #eee;
}

.btn-text {
  background: none;
  border: none;
  color: var(--text-gray);
  cursor: pointer;
  padding: 8px 16px;
  border-radius: 4px;
}

.btn-save {
  background: var(--primary-blue);
  color: white;
  border: none;
  padding: 8px 24px;
  border-radius: 4px;
  font-weight: 500;
  cursor: pointer;
  box-shadow: 0 1px 2px rgba(0,0,0,0.1);
}

.btn-save:hover {
  background: #1967d2;
  box-shadow: 0 1px 3px rgba(0,0,0,0.2);
}

.checkbox-label {
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 4px;
  cursor: pointer;
}
</style>