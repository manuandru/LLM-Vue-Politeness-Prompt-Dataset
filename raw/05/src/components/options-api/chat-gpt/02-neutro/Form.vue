<script>
export default {
  name: 'EventForm',
  data() {
    return {
      title: '',
      type: 'event', // event, task, appointment
      date: '',
      time: '',
      guests: '',
      meetLink: false,
      location: '',
      description: '',
      attachments: [],
      status: 'busy', // busy, free
      visibility: 'private', // private, public
      notification: 10 // minuti prima
    };
  },
  methods: {
    toggleType(type) {
      this.type = type;
    },
    toggleMeet() {
      this.meetLink = !this.meetLink;
    },
    addAttachment(event) {
      const files = Array.from(event.target.files);
      this.attachments.push(...files);
    },
    saveEvent() {
      // logica di salvataggio, qui puoi aggiungere API call
      console.log('Evento salvato:', this.$data);
      alert('Evento salvato!');
    }
  }
};
</script>

<template>
  <div class="event-form">
    <!-- Titolo -->
    <input
      type="text"
      v-model="title"
      placeholder="Titolo dell'evento"
      class="input-title"
    />

    <!-- Tipo evento -->
    <div class="type-tabs">
      <button :class="{active: type==='event'}" @click="toggleType('event')">Evento</button>
      <button :class="{active: type==='task'}" @click="toggleType('task')">Attività</button>
      <button :class="{active: type==='appointment'}" @click="toggleType('appointment')">Programma</button>
    </div>

    <!-- Data e orario -->
    <div class="datetime">
      <input type="date" v-model="date" />
      <input type="time" v-model="time" />
    </div>

    <!-- Opzioni rapide -->
    <div class="quick-options">
      <input
        type="text"
        v-model="guests"
        placeholder="Aggiungi invitati"
        class="quick-input"
      />
      <button @click="toggleMeet">{{ meetLink ? 'Rimuovi Google Meet' : 'Aggiungi Google Meet' }}</button>
      <input
        type="text"
        v-model="location"
        placeholder="Aggiungi luogo"
        class="quick-input"
      />
      <textarea
        v-model="description"
        placeholder="Aggiungi descrizione"
        class="quick-input"
      ></textarea>
      <input type="file" @change="addAttachment" multiple />
    </div>

    <!-- Impostazioni evento -->
    <div class="settings">
      <label>
        Stato:
        <select v-model="status">
          <option value="busy">Occupato</option>
          <option value="free">Libero</option>
        </select>
      </label>
      <label>
        Visibilità:
        <select v-model="visibility">
          <option value="private">Privato</option>
          <option value="public">Pubblico</option>
        </select>
      </label>
      <label>
        Notifica (minuti prima):
        <input type="number" v-model.number="notification" min="0" />
      </label>
    </div>

    <!-- Pulsanti -->
    <div class="actions">
      <button class="more-options">Più opzioni</button>
      <button class="save-event" @click="saveEvent">Salva</button>
    </div>
  </div>
</template>

<style scoped>
.event-form {
  max-width: 600px;
  margin: auto;
  padding: 16px;
  font-family: Arial, sans-serif;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.input-title {
  font-size: 18px;
  padding: 8px;
  width: 100%;
  box-sizing: border-box;
}

.type-tabs {
  display: flex;
  gap: 8px;
}

.type-tabs button {
  flex: 1;
  padding: 8px;
  cursor: pointer;
  background-color: #f0f0f0;
  border: 1px solid #ccc;
}

.type-tabs button.active {
  background-color: #4285f4;
  color: white;
  border-color: #4285f4;
}

.datetime {
  display: flex;
  gap: 8px;
}

.quick-options {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.quick-input {
  padding: 6px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.settings {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.settings label {
  display: flex;
  flex-direction: column;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

.save-event {
  background-color: #4285f4;
  color: white;
  border: none;
  padding: 8px 16px;
  cursor: pointer;
}

.more-options {
  background-color: #f0f0f0;
  border: 1px solid #ccc;
  padding: 8px 16px;
  cursor: pointer;
}
</style>
