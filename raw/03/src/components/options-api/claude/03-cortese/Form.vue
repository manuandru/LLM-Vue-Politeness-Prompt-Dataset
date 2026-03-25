<template>
  <div class="page-container">
    <div class="form-card">
      <!-- Header con Tabs -->
      <div class="header-tabs">
        <div class="tab active">Prenota un volo</div>
        <div class="tab disabled">Accedi alle mie prenotazioni</div>
        <div class="tab disabled">Check-in</div>
        <div class="tab disabled">Stato del volo</div>
      </div>

      <!-- Sezione Tratta (Partenza/Destinazione) -->
      <div class="route-section">
        <div class="input-with-icon">
          <input 
            type="text" 
            v-model="partenza" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="icon">✈</span>
        </div>

        <button class="swap-button" @click="swapCities" title="Scambia città">
          ⇄
        </button>

        <div class="input-with-icon">
          <input 
            type="text" 
            v-model="destinazione" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- Tipo di Viaggio -->
      <div class="travel-type-section">
        <button 
          :class="['travel-button', { active: tipoViaggio === 'andata-ritorno' }]"
          @click="tipoViaggio = 'andata-ritorno'"
        >
          ⇄ Andata e ritorno
        </button>
        <button 
          :class="['travel-button', { active: tipoViaggio === 'andata' }]"
          @click="tipoViaggio = 'andata'"
        >
          → Andata
        </button>
        <button class="travel-button disabled" disabled>
          ⇶ Multidestinazione →
        </button>
      </div>

      <!-- Date e Checkbox -->
      <div class="date-section">
        <div class="date-inputs">
          <div class="date-input-wrapper">
            <input 
              :type="dataPartenzaFocused ? 'date' : 'text'"
              v-model="dataPartenza"
              :placeholder="dataPartenzaFocused ? '' : 'Data Partenza'"
              class="underline-input date-input"
              @focus="dataPartenzaFocused = true"
              @blur="handlePartenzaBlur"
            />
          </div>

          <div class="date-input-wrapper" v-if="tipoViaggio === 'andata-ritorno'">
            <input 
              :type="dataRitornoFocused ? 'date' : 'text'"
              v-model="dataRitorno"
              :placeholder="dataRitornoFocused ? '' : 'Data Ritorno'"
              :min="dataPartenza"
              class="underline-input date-input"
              @focus="dataRitornoFocused = true"
              @blur="handleRitornoBlur"
            />
          </div>
        </div>

        <div class="checkbox-wrapper">
          <label class="checkbox-label">
            <input type="checkbox" v-model="dateFlessibili" />
            <span>{{ testoDateFlessibili }}</span>
          </label>
        </div>
      </div>

      <!-- Selettore Passeggeri e Classe -->
      <div class="passengers-class-section">
        <div class="passengers-selector">
          <div class="input-with-icon passengers-input-wrapper">
            <input 
              type="text" 
              :value="riepilogoPasseggeri"
              readonly
              class="underline-input passengers-input"
              @click="togglePassengersPanel"
            />
            <span class="icon">👤</span>
          </div>

          <!-- Pannello Passeggeri -->
          <div v-if="showPassengersPanel" class="passengers-panel">
            <div class="panel-header">Who is flying?</div>
            
            <div class="passenger-row">
              <span class="passenger-label">Adulti (16+)</span>
              <div class="counter">
                <button @click="decrementAdulti" :disabled="adulti <= 1">-</button>
                <span class="count">{{ adulti }}</span>
                <button @click="incrementAdulti" :disabled="adulti >= 4">+</button>
              </div>
            </div>

            <div class="passenger-row">
              <span class="passenger-label">Bambini (2-15)</span>
              <div class="counter">
                <button @click="decrementBambini" :disabled="bambini <= 0">-</button>
                <span class="count">{{ bambini }}</span>
                <button @click="incrementBambini" :disabled="bambini >= 3">+</button>
              </div>
            </div>

            <div class="passenger-row">
              <span class="passenger-label">Neonati (0-23 mesi)</span>
              <div class="counter">
                <button @click="decrementNeonati" :disabled="neonati <= 0">-</button>
                <span class="count">{{ neonati }}</span>
                <button @click="incrementNeonati" :disabled="neonati >= 3">+</button>
              </div>
            </div>

            <button class="ok-button" @click="closePassengersPanel">OK</button>
          </div>
        </div>

        <!-- Classe di Viaggio -->
        <div class="travel-class-section">
          <button 
            :class="['class-button', { active: classeViaggio === 'economy' }]"
            @click="classeViaggio = 'economy'"
          >
            Economy
          </button>
          <button 
            :class="['class-button', { active: classeViaggio === 'business' }]"
            @click="classeViaggio = 'business'"
          >
            Business
          </button>
          <button 
            :class="['class-button', { active: classeViaggio === 'prima' }]"
            @click="classeViaggio = 'prima'"
          >
            Prima
          </button>
        </div>
      </div>

      <!-- Footer -->
      <div class="footer-section">
        <div class="promo-section">
          <div class="input-with-icon">
            <input 
              type="text" 
              v-model="codicePromozionale" 
              placeholder="Codice promozionale"
              class="underline-input"
            />
            <span class="icon">%</span>
          </div>
          <a href="#" class="help-link">Procedura guidata e domande frequenti</a>
        </div>

        <button class="search-button">Cerca Voli</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Form',
  
  data() {
    return {
      // Campi tratta
      partenza: '',
      destinazione: '',
      
      // Tipo di viaggio
      tipoViaggio: 'andata-ritorno', // 'andata-ritorno' | 'andata'
      
      // Date
      dataPartenza: '',
      dataRitorno: '',
      dataPartenzaFocused: false,
      dataRitornoFocused: false,
      dateFlessibili: false,
      
      // Passeggeri
      adulti: 1,
      bambini: 0,
      neonati: 0,
      showPassengersPanel: false,
      
      // Classe
      classeViaggio: 'economy', // 'economy' | 'business' | 'prima'
      
      // Codice promozionale
      codicePromozionale: ''
    };
  },
  
  computed: {
    // Testo dinamico per checkbox date flessibili
    testoDateFlessibili() {
      if (this.tipoViaggio === 'andata') {
        return 'Date di viaggio flessibili (+ / - 7 giorni)';
      }
      return 'Date di viaggio flessibili (+ / - 3 giorni)';
    },
    
    // Riepilogo passeggeri
    riepilogoPasseggeri() {
      const parti = [];
      if (this.adulti > 0) parti.push(`${this.adulti} Adult${this.adulti > 1 ? 'i' : 'o'}`);
      if (this.bambini > 0) parti.push(`${this.bambini} Bambin${this.bambini > 1 ? 'i' : 'o'}`);
      if (this.neonati > 0) parti.push(`${this.neonati} Neonat${this.neonati > 1 ? 'i' : 'o'}`);
      return parti.join(', ');
    }
  },
  
  watch: {
    // Se la data di partenza supera quella di ritorno, aggiorna il ritorno
    dataPartenza(nuovaPartenza) {
      if (this.dataRitorno && nuovaPartenza > this.dataRitorno) {
        this.dataRitorno = nuovaPartenza;
      }
    }
  },
  
  methods: {
    // Scambia le città di partenza e destinazione
    swapCities() {
      const temp = this.partenza;
      this.partenza = this.destinazione;
      this.destinazione = temp;
    },
    
    // Gestione focus/blur per input data partenza
    handlePartenzaBlur() {
      if (!this.dataPartenza) {
        this.dataPartenzaFocused = false;
      }
    },
    
    // Gestione focus/blur per input data ritorno
    handleRitornoBlur() {
      if (!this.dataRitorno) {
        this.dataRitornoFocused = false;
      }
    },
    
    // Toggle pannello passeggeri
    togglePassengersPanel() {
      this.showPassengersPanel = !this.showPassengersPanel;
    },
    
    closePassengersPanel() {
      this.showPassengersPanel = false;
    },
    
    // Metodi contatori adulti
    incrementAdulti() {
      if (this.adulti < 4) this.adulti++;
    },
    decrementAdulti() {
      if (this.adulti > 1) this.adulti--;
    },
    
    // Metodi contatori bambini
    incrementBambini() {
      if (this.bambini < 3) this.bambini++;
    },
    decrementBambini() {
      if (this.bambini > 0) this.bambini--;
    },
    
    // Metodi contatori neonati
    incrementNeonati() {
      if (this.neonati < 3) this.neonati++;
    },
    decrementNeonati() {
      if (this.neonati > 0) this.neonati--;
    }
  }
};
</script>

<style scoped>
/* Reset e configurazione base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Container principale della pagina */
.page-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* Card principale del form */
.form-card {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  width: 100%;
  padding: 3rem;
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
}

/* Header Tabs */
.header-tabs {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  border-bottom: 1px solid #e0e0e0;
}

.tab {
  padding-bottom: 1rem;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.3s;
}

.tab.active {
  font-weight: bold;
  color: #000;
  border-bottom: 2px solid #E3000F;
  position: relative;
  bottom: -1px;
}

.tab.disabled {
  color: #999;
  cursor: not-allowed;
}

/* Sezione Tratta */
.route-section {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

/* Input con icona */
.input-with-icon {
  position: relative;
  flex: 1;
}

.underline-input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 0.75rem 2rem 0.75rem 0.5rem;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

.underline-input:focus {
  border-bottom-color: #002F6C;
}

.input-with-icon .icon {
  position: absolute;
  right: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  color: #666;
  pointer-events: none;
}

/* Bottone Swap */
.swap-button {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  font-size: 1.3rem;
  cursor: pointer;
  transition: all 0.3s;
  flex-shrink: 0;
}

.swap-button:hover {
  background: #f0f0f0;
  transform: rotate(180deg);
}

/* Tipo di Viaggio */
.travel-type-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.travel-button {
  flex: 1;
  padding: 0.75rem 1.5rem;
  border: 1px solid #ccc;
  background: white;
  color: #000;
  font-size: 0.95rem;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s;
}

.travel-button.active {
  background: #002F6C;
  color: white;
  border-color: #002F6C;
}

.travel-button.disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.travel-button:not(.active):not(.disabled):hover {
  background: #f5f5f5;
}

/* Sezione Date e Checkbox */
.date-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 2rem;
  gap: 2rem;
}

.date-inputs {
  display: flex;
  gap: 2rem;
  flex: 1;
}

.date-input-wrapper {
  flex: 1;
}

.date-input {
  width: 100%;
}

.checkbox-wrapper {
  flex-shrink: 0;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

/* Sezione Passeggeri e Classe */
.passengers-class-section {
  margin-bottom: 2rem;
}

.passengers-selector {
  position: relative;
  margin-bottom: 1rem;
}

.passengers-input-wrapper {
  width: 40%;
}

.passengers-input {
  cursor: pointer;
  background: white;
}

/* Pannello Passeggeri */
.passengers-panel {
  position: absolute;
  right: 0;
  top: 100%;
  margin-top: 0.5rem;
  background: white;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 100;
  min-width: 350px;
}

.panel-header {
  background: #2c3e50;
  color: white;
  padding: 1rem;
  margin: -1.5rem -1.5rem 1rem -1.5rem;
  border-radius: 8px 8px 0 0;
  font-weight: bold;
}

.passenger-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
  border-bottom: 1px solid #eee;
}

.passenger-row:last-of-type {
  border-bottom: none;
}

.passenger-label {
  font-size: 0.95rem;
}

.counter {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.counter button {
  width: 32px;
  height: 32px;
  border: 1px solid #ccc;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1.2rem;
  transition: all 0.3s;
}

.counter button:hover:not(:disabled) {
  background: #f0f0f0;
}

.counter button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.count {
  min-width: 30px;
  text-align: center;
  font-weight: bold;
}

.ok-button {
  width: 100%;
  margin-top: 1rem;
  padding: 0.75rem;
  background: #002F6C;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background 0.3s;
}

.ok-button:hover {
  background: #001a3d;
}

/* Classe di Viaggio */
.travel-class-section {
  display: flex;
  gap: 1rem;
}

.class-button {
  flex: 1;
  padding: 0.75rem 1.5rem;
  border: 1px solid #ccc;
  background: white;
  color: #000;
  font-size: 0.95rem;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s;
}

.class-button.active {
  background: #002F6C;
  color: white;
  border-color: #002F6C;
}

.class-button:not(.active):hover {
  background: #f5f5f5;
}

/* Footer */
.footer-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: 2.5rem;
  gap: 2rem;
}

.promo-section {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.help-link {
  color: #002F6C;
  text-decoration: none;
  font-size: 0.85rem;
  transition: color 0.3s;
}

.help-link:hover {
  color: #E3000F;
  text-decoration: underline;
}

.search-button {
  padding: 1rem 3rem;
  background: #E3000F;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s;
  flex-shrink: 0;
}

.search-button:hover {
  background: #c00000;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(227, 0, 15, 0.3);
}
</style>