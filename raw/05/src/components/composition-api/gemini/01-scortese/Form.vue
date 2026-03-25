<script setup>
import { ref } from 'vue';

// Stato del form
const title = ref('');
const type = ref('event'); // event, task, appointment
const startDate = ref('2025-12-23');
const startTime = ref('18:30');
const endDate = ref('2025-12-23');
const endTime = ref('19:30');
const isBusy = ref(true);
const visibility = ref('default');
const notificationTime = ref(30);

// Funzioni di azione
const saveEvent = () => {
  const eventData = {
    title: title.value,
    type: type.value,
    start: `${startDate.value}T${startTime.value}`,
    end: `${endDate.value}T${endTime.value}`,
    isBusy: isBusy.value,
    visibility: visibility.value,
    notification: notificationTime.value
  };
  console.log('Evento salvato:', eventData);
};
</script>

<template>
  <div class="calendar-card">
    <header class="form-header">
      <input 
        v-model="title" 
        type="text" 
        placeholder="Aggiungi titolo" 
        class="title-input"
      />
    </header>

    <div class="tab-container">
      <button 
        :class="['tab', { active: type === 'event' }]" 
        @click="type = 'event'"
      >Evento</button>
      <button 
        :class="['tab', { active: type === 'task' }]" 
        @click="type = 'task'"
      >Attività</button>
      <button 
        :class="['tab', { active: type === 'appointment' }]" 
        @click="type = 'appointment'"
      >Programma appuntamenti</button>
    </div>

    <section class="datetime-section">
      <div class="row">
        <span class="icon">🕒</span>
        <div class="inputs">
          <input type="date" v-model="startDate" />
          <input type="time" v-model="startTime" />
          <span>–</span>
          <input type="time" v-model="endTime" />
          <input type="date" v-model="endDate" />
        </div>
      </div>
    </section>

    <section class="quick-actions">
      <div class="action-item">
        <span class="icon">👥</span>
        <span class="label">Aggiungi invitati</span>
      </div>
      <div class="action-item">
        <button class="meet-btn">Aggiungi videoconferenza di Google Meet</button>
      </div>
      <div class="action-item">
        <span class="icon">📍</span>
        <span class="label">Aggiungi luogo</span>
      </div>
      <div class="action-item">
        <span class="icon">📝</span>
        <span class="label">Aggiungi descrizione o allegati</span>
      </div>
    </section>

    <section class="settings-section">
      <div class="row">
        <span class="icon">👤</span>
        <div class="settings-group">
          <select v-model="isBusy">
            <option :value="true">Occupato</option>
            <option :value="false">Libero</option>
          </select>
          <select v-model="visibility">
            <option value="default">Visibilità predefinita</option>
            <option value="public">Pubblico</option>
            <option value="private">Privato</option>
          </select>
        </div>
      </div>
      <div class="row">
        <span class="icon">🔔</span>
        <span>{{ notificationTime }} minuti prima</span>
      </div>
    </section>

    <footer class="form-footer">
      <button class="secondary-btn">Altre opzioni</button>
      <button class="primary-btn" @click="saveEvent">Salva</button>
    </footer>
  </div>
</template>

<style scoped>
.calendar-card {
  width: 480px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.2);
  padding: 16px;
  font-family: 'Roboto', Arial, sans-serif;
  color: #3c4043;
}

.title-input {
  width: 100%;
  border: none;
  border-bottom: 2px solid #e0e0e0;
  font-size: 22px;
  padding: 8px 0;
  margin-bottom: 12px;
  outline: none;
  transition: border-color 0.2s;
}

.title-input:focus {
  border-bottom-color: #1a73e8;
}

.tab-container {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.tab {
  background: none;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  color: #5f6368;
}

.tab.active {
  background: #e8f0fe;
  color: #1a73e8;
}

.datetime-section, .settings-section {
  margin-bottom: 16px;
}

.row {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 12px;
  font-size: 14px;
}

.inputs {
  display: flex;
  gap: 8px;
  align-items: center;
}

input[type="date"], input[type="time"], select {
  border: 1px solid transparent;
  padding: 4px;
  border-radius: 4px;
  cursor: pointer;
}

input:hover, select:hover {
  background: #f1f3f4;
}

.quick-actions {
  border-top: 1px solid #e0e0e0;
  padding-top: 16px;
  margin-bottom: 16px;
}

.action-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 8px 0;
  cursor: pointer;
  font-size: 14px;
}

.meet-btn {
  background: #1a73e8;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  font-weight: 500;
  cursor: pointer;
}

.form-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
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
  padding: 8px 12px;
  font-weight: 500;
  cursor: pointer;
}

.icon {
  width: 20px;
  text-align: center;
  color: #5f6368;
}
</style>