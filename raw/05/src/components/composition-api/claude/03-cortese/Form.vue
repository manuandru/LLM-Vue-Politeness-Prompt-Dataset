<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Nuovo Evento - Google Calendar</title>
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Roboto', 'Arial', sans-serif;
      background-color: #f5f5f5;
      padding: 20px;
    }

    .calendar-form {
      max-width: 700px;
      margin: 0 auto;
      background: white;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
      overflow: hidden;
    }

    .form-header {
      padding: 20px 24px;
      border-bottom: 1px solid #e0e0e0;
    }

    .title-input {
      width: 100%;
      border: none;
      font-size: 22px;
      padding: 8px 0;
      outline: none;
      color: #202124;
    }

    .title-input::placeholder {
      color: #9aa0a6;
    }

    .tabs {
      display: flex;
      gap: 24px;
      margin-top: 16px;
    }

    .tab {
      background: none;
      border: none;
      padding: 8px 0;
      font-size: 14px;
      color: #5f6368;
      cursor: pointer;
      border-bottom: 2px solid transparent;
      transition: all 0.2s;
    }

    .tab.active {
      color: #1a73e8;
      border-bottom-color: #1a73e8;
    }

    .form-body {
      padding: 24px;
    }

    .form-section {
      margin-bottom: 24px;
    }

    .date-time-section {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 0;
    }

    .date-time-icon {
      color: #5f6368;
      font-size: 20px;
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
      align-items: center;
    }

    .date-input, .time-input {
      padding: 8px 12px;
      border: 1px solid #dadce0;
      border-radius: 4px;
      font-size: 14px;
      outline: none;
    }

    .date-input:focus, .time-input:focus {
      border-color: #1a73e8;
    }

    .date-input {
      flex: 1;
    }

    .time-input {
      width: 120px;
    }

    .all-day-toggle {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 14px;
      color: #5f6368;
    }

    .quick-actions {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      padding: 12px 0;
    }

    .quick-action-btn {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 8px 16px;
      border: 1px solid #dadce0;
      border-radius: 20px;
      background: white;
      font-size: 14px;
      color: #5f6368;
      cursor: pointer;
      transition: all 0.2s;
    }

    .quick-action-btn:hover {
      background: #f8f9fa;
      border-color: #5f6368;
    }

    .settings-section {
      display: flex;
      flex-direction: column;
      gap: 16px;
      padding: 12px 0;
      border-top: 1px solid #e0e0e0;
      margin-top: 16px;
    }

    .setting-row {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .setting-label {
      font-size: 14px;
      color: #5f6368;
      min-width: 120px;
    }

    .select-input {
      padding: 8px 12px;
      border: 1px solid #dadce0;
      border-radius: 4px;
      font-size: 14px;
      outline: none;
      background: white;
      cursor: pointer;
    }

    .select-input:focus {
      border-color: #1a73e8;
    }

    .form-footer {
      display: flex;
      justify-content: flex-end;
      gap: 12px;
      padding: 16px 24px;
      border-top: 1px solid #e0e0e0;
    }

    .btn {
      padding: 10px 24px;
      border: none;
      border-radius: 4px;
      font-size: 14px;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.2s;
    }

    .btn-text {
      background: none;
      color: #1a73e8;
    }

    .btn-text:hover {
      background: #e8f0fe;
    }

    .btn-primary {
      background: #1a73e8;
      color: white;
    }

    .btn-primary:hover {
      background: #1557b0;
    }

    .checkbox {
      width: 16px;
      height: 16px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div id="app"></div>

  <script>
    const { createApp, ref, computed } = Vue;

    createApp({
      setup() {
        // State reattivo
        const title = ref('');
        const activeTab = ref('evento');
        const startDate = ref(new Date().toISOString().split('T')[0]);
        const endDate = ref(new Date().toISOString().split('T')[0]);
        const startTime = ref('09:00');
        const endTime = ref('10:00');
        const isAllDay = ref(false);
        const availability = ref('occupato');
        const visibility = ref('predefinita');
        const notification = ref('30');

        // Methods
        const setTab = (tab) => {
          activeTab.value = tab;
        };

        const toggleAllDay = () => {
          isAllDay.value = !isAllDay.value;
        };

        const saveEvent = () => {
          const event = {
            title: title.value,
            type: activeTab.value,
            startDate: startDate.value,
            endDate: endDate.value,
            startTime: isAllDay.value ? null : startTime.value,
            endTime: isAllDay.value ? null : endTime.value,
            isAllDay: isAllDay.value,
            availability: availability.value,
            visibility: visibility.value,
            notification: notification.value
          };
          console.log('Evento salvato:', event);
          alert('Evento salvato! Controlla la console per i dettagli.');
        };

        const showMoreOptions = () => {
          alert('Apri pannello opzioni avanzate');
        };

        return {
          title,
          activeTab,
          startDate,
          endDate,
          startTime,
          endTime,
          isAllDay,
          availability,
          visibility,
          notification,
          setTab,
          toggleAllDay,
          saveEvent,
          showMoreOptions
        };
      },

      template: `
        <div class="calendar-form">
          <div class="form-header">
            <input 
              v-model="title"
              type="text" 
              class="title-input" 
              placeholder="Aggiungi titolo"
            />
            <div class="tabs">
              <button 
                class="tab"
                :class="{ active: activeTab === 'evento' }"
                @click="setTab('evento')"
              >
                Evento
              </button>
              <button 
                class="tab"
                :class="{ active: activeTab === 'attivita' }"
                @click="setTab('attivita')"
              >
                Attività
              </button>
              <button 
                class="tab"
                :class="{ active: activeTab === 'programma' }"
                @click="setTab('programma')"
              >
                Programma di appuntamenti
              </button>
            </div>
          </div>

          <div class="form-body">
            <div class="form-section date-time-section">
              <div class="date-time-icon">🕐</div>
              <div class="date-time-inputs">
                <div class="date-row">
                  <input 
                    v-model="startDate"
                    type="date" 
                    class="date-input"
                  />
                  <input 
                    v-if="!isAllDay"
                    v-model="startTime"
                    type="time" 
                    class="time-input"
                  />
                </div>
                <div class="date-row">
                  <input 
                    v-model="endDate"
                    type="date" 
                    class="date-input"
                  />
                  <input 
                    v-if="!isAllDay"
                    v-model="endTime"
                    type="time" 
                    class="time-input"
                  />
                </div>
                <label class="all-day-toggle">
                  <input 
                    type="checkbox" 
                    class="checkbox"
                    :checked="isAllDay"
                    @change="toggleAllDay"
                  />
                  <span>Tutto il giorno</span>
                </label>
              </div>
            </div>

            <div class="form-section">
              <div class="quick-actions">
                <button class="quick-action-btn">
                  👥 Aggiungi invitati
                </button>
                <button class="quick-action-btn">
                  📹 Aggiungi Google Meet
                </button>
                <button class="quick-action-btn">
                  📍 Aggiungi luogo
                </button>
                <button class="quick-action-btn">
                  📝 Aggiungi descrizione
                </button>
                <button class="quick-action-btn">
                  📎 Allega file
                </button>
              </div>
            </div>

            <div class="settings-section">
              <div class="setting-row">
                <span class="setting-label">Stato:</span>
                <select v-model="availability" class="select-input">
                  <option value="occupato">Occupato</option>
                  <option value="libero">Libero</option>
                </select>
              </div>

              <div class="setting-row">
                <span class="setting-label">Visibilità:</span>
                <select v-model="visibility" class="select-input">
                  <option value="predefinita">Predefinita</option>
                  <option value="pubblica">Pubblica</option>
                  <option value="privata">Privata</option>
                </select>
              </div>

              <div class="setting-row">
                <span class="setting-label">Notifica:</span>
                <select v-model="notification" class="select-input">
                  <option value="0">Al momento dell'evento</option>
                  <option value="5">5 minuti prima</option>
                  <option value="10">10 minuti prima</option>
                  <option value="30">30 minuti prima</option>
                  <option value="60">1 ora prima</option>
                  <option value="1440">1 giorno prima</option>
                </select>
              </div>
            </div>
          </div>

          <div class="form-footer">
            <button class="btn btn-text" @click="showMoreOptions">
              Altre opzioni
            </button>
            <button class="btn btn-primary" @click="saveEvent">
              Salva
            </button>
          </div>
        </div>
      `
    }).mount('#app');
  </script>
</body>
</html>