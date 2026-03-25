<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Nuovo Evento - Google Calendar</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Google Sans', 'Roboto', Arial, sans-serif;
      background: #f8f9fa;
      padding: 20px;
      color: #202124;
    }

    .container {
      max-width: 600px;
      margin: 0 auto;
      background: white;
      border-radius: 8px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.24);
      overflow: hidden;
    }

    .header {
      padding: 20px 24px 0;
    }

    .title-input {
      width: 100%;
      border: none;
      outline: none;
      font-size: 22px;
      color: #202124;
      padding: 8px 0;
      font-weight: 400;
      margin-bottom: 8px;
    }

    .title-input::placeholder {
      color: #5f6368;
    }

    .tabs {
      display: flex;
      gap: 0;
      border-bottom: 1px solid #dadce0;
    }

    .tab {
      padding: 12px 16px;
      cursor: pointer;
      color: #5f6368;
      font-size: 14px;
      border-bottom: 2px solid transparent;
      transition: all 0.2s;
      background: none;
      border-top: none;
      border-left: none;
      border-right: none;
    }

    .tab:hover {
      background: #f1f3f4;
    }

    .tab.active {
      color: #1967d2;
      border-bottom-color: #1967d2;
    }

    .content {
      padding: 24px;
    }

    .form-row {
      display: flex;
      align-items: center;
      gap: 16px;
      margin-bottom: 20px;
    }

    .icon {
      width: 20px;
      height: 20px;
      fill: #5f6368;
      flex-shrink: 0;
    }

    .form-group {
      flex: 1;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .date-input, .time-input, select {
      padding: 8px 12px;
      border: 1px solid #dadce0;
      border-radius: 4px;
      font-size: 14px;
      color: #202124;
      outline: none;
      background: white;
      cursor: pointer;
      transition: border-color 0.2s;
    }

    .date-input:hover, .time-input:hover, select:hover {
      border-color: #1967d2;
    }

    .date-input:focus, .time-input:focus, select:focus {
      border-color: #1967d2;
      box-shadow: 0 0 0 2px rgba(25, 103, 210, 0.1);
    }

    .time-input {
      width: 110px;
    }

    .checkbox-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 16px;
    }

    .checkbox {
      width: 18px;
      height: 18px;
      cursor: pointer;
      accent-color: #1967d2;
    }

    .checkbox-label {
      font-size: 14px;
      color: #202124;
      cursor: pointer;
    }

    .action-buttons {
      display: flex;
      gap: 12px;
      margin: 24px 0;
      flex-wrap: wrap;
    }

    .action-btn {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 8px 16px;
      border: 1px solid #dadce0;
      border-radius: 4px;
      background: white;
      color: #202124;
      font-size: 14px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .action-btn:hover {
      background: #f1f3f4;
      border-color: #5f6368;
    }

    .action-btn svg {
      width: 18px;
      height: 18px;
      fill: #5f6368;
    }

    .settings-section {
      padding-top: 20px;
      border-top: 1px solid #dadce0;
    }

    .setting-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    .setting-label {
      font-size: 14px;
      color: #5f6368;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .setting-value {
      font-size: 14px;
      color: #202124;
      padding: 6px 12px;
      border: 1px solid #dadce0;
      border-radius: 4px;
      background: white;
      cursor: pointer;
      outline: none;
      transition: border-color 0.2s;
    }

    .setting-value:hover {
      border-color: #1967d2;
    }

    .footer {
      display: flex;
      justify-content: flex-end;
      gap: 12px;
      padding: 16px 24px;
      border-top: 1px solid #dadce0;
    }

    .btn {
      padding: 8px 24px;
      border: none;
      border-radius: 4px;
      font-size: 14px;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.2s;
    }

    .btn-secondary {
      background: white;
      color: #1967d2;
      border: 1px solid #dadce0;
    }

    .btn-secondary:hover {
      background: #f1f3f4;
    }

    .btn-primary {
      background: #1967d2;
      color: white;
    }

    .btn-primary:hover {
      background: #1557b0;
      box-shadow: 0 1px 3px rgba(0,0,0,0.2);
    }

    .divider {
      width: 100%;
      height: 1px;
      background: #dadce0;
      margin: 20px 0;
    }
  </style>
</head>
<body>
  <div class="container" id="app">
    <div class="header">
      <input 
        type="text" 
        class="title-input" 
        placeholder="Aggiungi titolo"
        v-model="title"
      >
      <div class="tabs">
        <button 
          class="tab" 
          :class="{ active: activeTab === 'evento' }"
          @click="activeTab = 'evento'"
        >
          Evento
        </button>
        <button 
          class="tab"
          :class="{ active: activeTab === 'attivita' }"
          @click="activeTab = 'attivita'"
        >
          Attività
        </button>
        <button 
          class="tab"
          :class="{ active: activeTab === 'programma' }"
          @click="activeTab = 'programma'"
        >
          Programma di appuntamenti
        </button>
      </div>
    </div>

    <div class="content">
      <div class="form-row">
        <svg class="icon" viewBox="0 0 24 24">
          <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm.5-13H11v6l5.25 3.15.75-1.23-4.5-2.67z"/>
        </svg>
        <div class="form-group">
          <input 
            type="date" 
            class="date-input"
            v-model="startDate"
          >
          <input 
            type="time" 
            class="time-input"
            v-model="startTime"
          >
          <span style="color: #5f6368;">–</span>
          <input 
            type="time" 
            class="time-input"
            v-model="endTime"
          >
        </div>
      </div>

      <div class="checkbox-row">
        <input 
          type="checkbox" 
          class="checkbox" 
          id="allDay"
          v-model="allDay"
        >
        <label for="allDay" class="checkbox-label">Tutto il giorno</label>
      </div>

      <div class="action-buttons">
        <button class="action-btn" @click="showMessage('Aggiungi invitati')">
          <svg viewBox="0 0 24 24">
            <path d="M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z"/>
          </svg>
          Aggiungi invitati
        </button>
        <button class="action-btn" @click="showMessage('Aggiungi Google Meet')">
          <svg viewBox="0 0 24 24">
            <path d="M17 10.5V7c0-.55-.45-1-1-1H4c-.55 0-1 .45-1 1v10c0 .55.45 1 1 1h12c.55 0 1-.45 1-1v-3.5l4 4v-11l-4 4z"/>
          </svg>
          Aggiungi Google Meet
        </button>
        <button class="action-btn" @click="showMessage('Aggiungi luogo')">
          <svg viewBox="0 0 24 24">
            <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
          </svg>
          Aggiungi luogo
        </button>
        <button class="action-btn" @click="showMessage('Aggiungi descrizione')">
          <svg viewBox="0 0 24 24">
            <path d="M14 2H6c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z"/>
          </svg>
          Aggiungi descrizione
        </button>
      </div>

      <div class="settings-section">
        <div class="setting-row">
          <span class="setting-label">
            <svg class="icon" style="width: 16px; height: 16px;" viewBox="0 0 24 24">
              <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8z"/>
            </svg>
            Libero/Occupato
          </span>
          <select class="setting-value" v-model="availability">
            <option value="occupato">Occupato</option>
            <option value="libero">Libero</option>
          </select>
        </div>

        <div class="setting-row">
          <span class="setting-label">
            <svg class="icon" style="width: 16px; height: 16px;" viewBox="0 0 24 24">
              <path d="M12 4.5C7 4.5 2.73 7.61 1 12c1.73 4.39 6 7.5 11 7.5s9.27-3.11 11-7.5c-1.73-4.39-6-7.5-11-7.5zM12 17c-2.76 0-5-2.24-5-5s2.24-5 5-5 5 2.24 5 5-2.24 5-5 5zm0-8c-1.66 0-3 1.34-3 3s1.34 3 3 3 3-1.34 3-3-1.34-3-3-3z"/>
            </svg>
            Visibilità
          </span>
          <select class="setting-value" v-model="visibility">
            <option value="predefinita">Predefinita</option>
            <option value="pubblica">Pubblica</option>
            <option value="privata">Privata</option>
          </select>
        </div>

        <div class="setting-row">
          <span class="setting-label">
            <svg class="icon" style="width: 16px; height: 16px;" viewBox="0 0 24 24">
              <path d="M12 22c1.1 0 2-.9 2-2h-4c0 1.1.9 2 2 2zm6-6v-5c0-3.07-1.63-5.64-4.5-6.32V4c0-.83-.67-1.5-1.5-1.5s-1.5.67-1.5 1.5v.68C7.64 5.36 6 7.92 6 11v5l-2 2v1h16v-1l-2-2zm-2 1H8v-6c0-2.48 1.51-4.5 4-4.5s4 2.02 4 4.5v6z"/>
            </svg>
            Notifica
          </span>
          <select class="setting-value" v-model="notification">
            <option value="10">10 minuti prima</option>
            <option value="30">30 minuti prima</option>
            <option value="60">1 ora prima</option>
            <option value="1440">1 giorno prima</option>
          </select>
        </div>
      </div>
    </div>

    <div class="footer">
      <button class="btn btn-secondary" @click="showMessage('Più opzioni')">
        Più opzioni
      </button>
      <button class="btn btn-primary" @click="saveEvent">
        Salva
      </button>
    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/vue@3/dist/vue.global.js"></script>
  <script>
    const { createApp } = Vue;

    createApp({
      data() {
        return {
          title: '',
          activeTab: 'evento',
          startDate: this.getTodayDate(),
          startTime: '09:00',
          endTime: '10:00',
          allDay: false,
          availability: 'occupato',
          visibility: 'predefinita',
          notification: '10'
        };
      },
      methods: {
        getTodayDate() {
          const today = new Date();
          const year = today.getFullYear();
          const month = String(today.getMonth() + 1).padStart(2, '0');
          const day = String(today.getDate()).padStart(2, '0');
          return `${year}-${month}-${day}`;
        },
        showMessage(action) {
          alert(`Azione: ${action}`);
        },
        saveEvent() {
          const event = {
            title: this.title || 'Senza titolo',
            type: this.activeTab,
            startDate: this.startDate,
            startTime: this.allDay ? null : this.startTime,
            endTime: this.allDay ? null : this.endTime,
            allDay: this.allDay,
            availability: this.availability,
            visibility: this.visibility,
            notification: this.notification
          };
          console.log('Evento salvato:', event);
          alert('Evento salvato con successo!');
        }
      }
    }).mount('#app');
  </script>
</body>
</html>