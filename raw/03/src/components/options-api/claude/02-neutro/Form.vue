<template>
  <div class="page-container">
    <div class="form-card">
      <!-- Header Tabs -->
      <div class="tabs-header">
        <div class="tab active">Prenota un volo</div>
        <div class="tab disabled">Accedi alle mie prenotazioni</div>
        <div class="tab disabled">Check-in</div>
        <div class="tab disabled">Stato del volo</div>
      </div>

      <!-- Tratta (Partenza/Destinazione) -->
      <div class="route-section">
        <div class="input-with-icon">
          <input 
            type="text" 
            v-model="departure" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="icon-plane">✈</span>
        </div>

        <button class="swap-button" @click="swapLocations" type="button">
          <span class="swap-icon">⇄</span>
        </button>

        <div class="input-with-icon">
          <input 
            type="text" 
            v-model="destination" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="icon-plane">✈</span>
        </div>
      </div>

      <!-- Tipo Viaggio (Bottoni) -->
      <div class="trip-type-section">
        <button 
          :class="['trip-button', { active: tripType === 'roundtrip' }]"
          @click="tripType = 'roundtrip'"
          type="button"
        >
          ⇄ Andata e ritorno
        </button>
        <button 
          :class="['trip-button', { active: tripType === 'oneway' }]"
          @click="tripType = 'oneway'"
          type="button"
        >
          → Andata
        </button>
        <button 
          class="trip-button disabled"
          disabled
          type="button"
        >
          ⇶ Multidestinazione →
        </button>
      </div>

      <!-- Date e Checkbox -->
      <div class="dates-section">
        <div class="dates-inputs">
          <div class="input-with-icon">
            <input 
              :type="departureFocused ? 'date' : 'text'"
              v-model="departureDate"
              @focus="departureFocused = true"
              @blur="handleDepartureBlur"
              :placeholder="departureDate ? '' : 'Data Partenza'"
              class="underline-input date-input"
            />
          </div>

          <div class="input-with-icon" v-if="tripType === 'roundtrip'">
            <input 
              :type="returnFocused ? 'date' : 'text'"
              v-model="returnDate"
              @focus="returnFocused = true"
              @blur="handleReturnBlur"
              :placeholder="returnDate ? '' : 'Data Ritorno'"
              class="underline-input date-input"
              :min="departureDate"
            />
          </div>
        </div>

        <div class="flexible-dates">
          <label class="checkbox-label">
            <input type="checkbox" v-model="flexibleDates" />
            <span>{{ flexibleDatesText }}</span>
          </label>
        </div>
      </div>

      <!-- Selettore Passeggeri -->
      <div class="passengers-section">
        <div class="input-with-icon passengers-input-wrapper">
          <input 
            type="text" 
            :value="passengersText"
            @click="togglePassengerModal"
            readonly
            placeholder="Passeggeri"
            class="underline-input passengers-input"
          />
        </div>

        <!-- Modale Passeggeri -->
        <div v-if="showPassengerModal" class="passenger-modal">
          <div class="modal-header">Who is flying?</div>
          
          <div class="passenger-row">
            <span class="passenger-label">Adulti (12+ anni)</span>
            <div class="counter-controls">
              <button 
                @click="decrementPassenger('adults')" 
                :disabled="passengers.adults <= 1"
                type="button"
              >
                -
              </button>
              <span class="counter-value">{{ passengers.adults }}</span>
              <button 
                @click="incrementPassenger('adults')" 
                :disabled="passengers.adults >= 4"
                type="button"
              >
                +
              </button>
            </div>
          </div>

          <div class="passenger-row">
            <span class="passenger-label">Bambini (2-11 anni)</span>
            <div class="counter-controls">
              <button 
                @click="decrementPassenger('children')" 
                :disabled="passengers.children <= 0"
                type="button"
              >
                -
              </button>
              <span class="counter-value">{{ passengers.children }}</span>
              <button 
                @click="incrementPassenger('children')" 
                :disabled="passengers.children >= 3"
                type="button"
              >
                +
              </button>
            </div>
          </div>

          <div class="passenger-row">
            <span class="passenger-label">Neonati (0-23 mesi)</span>
            <div class="counter-controls">
              <button 
                @click="decrementPassenger('infants')" 
                :disabled="passengers.infants <= 0"
                type="button"
              >
                -
              </button>
              <span class="counter-value">{{ passengers.infants }}</span>
              <button 
                @click="incrementPassenger('infants')" 
                :disabled="passengers.infants >= 3"
                type="button"
              >
                +
              </button>
            </div>
          </div>

          <button class="modal-ok-button" @click="closePassengerModal" type="button">
            OK
          </button>
        </div>
      </div>

      <!-- Classe di Viaggio -->
      <div class="travel-class-section">
        <button 
          :class="['class-button', { active: travelClass === 'economy' }]"
          @click="travelClass = 'economy'"
          type="button"
        >
          Economy
        </button>
        <button 
          :class="['class-button', { active: travelClass === 'business' }]"
          @click="travelClass = 'business'"
          type="button"
        >
          Business
        </button>
        <button 
          :class="['class-button', { active: travelClass === 'first' }]"
          @click="travelClass = 'first'"
          type="button"
        >
          Prima
        </button>
      </div>

      <!-- Footer (Codice e Submit) -->
      <div class="footer-section">
        <div class="promo-code-wrapper">
          <div class="input-with-icon">
            <input 
              type="text" 
              v-model="promoCode" 
              placeholder="Codice promozionale"
              class="underline-input"
            />
            <span class="icon-percent">%</span>
          </div>
        </div>

        <button class="search-button" type="button">
          Cerca Voli
        </button>
      </div>

      <!-- Link FAQ -->
      <div class="faq-link">
        <a href="#" @click.prevent>Procedura guidata e domande frequenti</a>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    return {
      // Tratta
      departure: '',
      destination: '',
      
      // Tipo viaggio
      tripType: 'roundtrip', // 'roundtrip', 'oneway'
      
      // Date
      departureDate: '',
      returnDate: '',
      departureFocused: false,
      returnFocused: false,
      flexibleDates: false,
      
      // Passeggeri
      passengers: {
        adults: 1,
        children: 0,
        infants: 0
      },
      showPassengerModal: false,
      
      // Classe
      travelClass: 'economy', // 'economy', 'business', 'first'
      
      // Codice promozionale
      promoCode: ''
    };
  },
  computed: {
    // Testo dinamico per date flessibili
    flexibleDatesText() {
      const days = this.tripType === 'oneway' ? 7 : 3;
      return `Date di viaggio flessibili (+ / - ${days} giorni)`;
    },
    
    // Testo riepilogo passeggeri
    passengersText() {
      const total = this.passengers.adults + this.passengers.children + this.passengers.infants;
      let text = `${total} Passeggero`;
      if (total > 1) text += 'i';
      
      const details = [];
      if (this.passengers.adults > 0) details.push(`${this.passengers.adults} Adulto${this.passengers.adults > 1 ? 'i' : ''}`);
      if (this.passengers.children > 0) details.push(`${this.passengers.children} Bambino${this.passengers.children > 1 ? 'i' : ''}`);
      if (this.passengers.infants > 0) details.push(`${this.passengers.infants} Neonato${this.passengers.infants > 1 ? 'i' : ''}`);
      
      return `${text} (${details.join(', ')})`;
    }
  },
  watch: {
    // Validazione date: se partenza > ritorno, aggiorna ritorno
    departureDate(newVal) {
      if (newVal && this.returnDate && newVal > this.returnDate) {
        this.returnDate = newVal;
      }
    }
  },
  methods: {
    // Scambia partenza e destinazione
    swapLocations() {
      const temp = this.departure;
      this.departure = this.destination;
      this.destination = temp;
    },
    
    // Gestione focus/blur per input date
    handleDepartureBlur() {
      if (!this.departureDate) {
        this.departureFocused = false;
      }
    },
    
    handleReturnBlur() {
      if (!this.returnDate) {
        this.returnFocused = false;
      }
    },
    
    // Toggle modale passeggeri
    togglePassengerModal() {
      this.showPassengerModal = !this.showPassengerModal;
    },
    
    closePassengerModal() {
      this.showPassengerModal = false;
    },
    
    // Incrementa/decrementa passeggeri
    incrementPassenger(type) {
      if (type === 'adults' && this.passengers.adults < 4) {
        this.passengers.adults++;
      } else if (type === 'children' && this.passengers.children < 3) {
        this.passengers.children++;
      } else if (type === 'infants' && this.passengers.infants < 3) {
        this.passengers.infants++;
      }
    },
    
    decrementPassenger(type) {
      if (type === 'adults' && this.passengers.adults > 1) {
        this.passengers.adults--;
      } else if (type === 'children' && this.passengers.children > 0) {
        this.passengers.children--;
      } else if (type === 'infants' && this.passengers.infants > 0) {
        this.passengers.infants--;
      }
    }
  }
};
</script>

<style scoped>
/* Reset e base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Container pagina */
.page-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

/* Card principale */
.form-card {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  width: 100%;
  padding: 3rem;
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  position: relative;
}

/* Header Tabs */
.tabs-header {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  border-bottom: 1px solid #e0e0e0;
}

.tab {
  padding: 0.75rem 0;
  cursor: pointer;
  font-size: 0.95rem;
  position: relative;
}

.tab.active {
  font-weight: bold;
  color: #000;
  border-bottom: 2px solid #E3000F;
  margin-bottom: -1px;
}

.tab.disabled {
  color: #999;
  cursor: not-allowed;
}

/* Tratta (Partenza/Destinazione) */
.route-section {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.input-with-icon {
  position: relative;
  flex: 1;
}

.underline-input {
  width: 100%;
  padding: 0.75rem 2.5rem 0.75rem 0;
  border: none;
  border-bottom: 1px solid #ccc;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

.underline-input:focus {
  border-bottom-color: #002F6C;
}

.icon-plane {
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  font-size: 1.2rem;
  color: #666;
}

.icon-percent {
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  font-size: 1.2rem;
  font-weight: bold;
  color: #E3000F;
}

.swap-button {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  flex-shrink: 0;
}

.swap-button:hover {
  background: #f5f5f5;
  border-color: #002F6C;
}

.swap-icon {
  font-size: 1.3rem;
  color: #002F6C;
}

/* Tipo Viaggio */
.trip-type-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.trip-button {
  flex: 1;
  padding: 0.9rem 1.5rem;
  border: 1px solid #d0d0d0;
  background: white;
  color: #000;
  font-size: 0.95rem;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s;
  font-weight: 500;
}

.trip-button.active {
  background: #002F6C;
  color: white;
  border: none;
}

.trip-button.disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.trip-button:not(.active):not(.disabled):hover {
  border-color: #002F6C;
}

/* Date e Checkbox */
.dates-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 2rem;
  gap: 2rem;
}

.dates-inputs {
  display: flex;
  gap: 1.5rem;
  flex: 1;
}

.date-input {
  min-width: 200px;
}

.flexible-dates {
  flex-shrink: 0;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  font-size: 0.9rem;
  color: #333;
}

.checkbox-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

/* Passeggeri */
.passengers-section {
  margin-bottom: 2rem;
  position: relative;
}

.passengers-input-wrapper {
  width: 40%;
}

.passengers-input {
  cursor: pointer;
}

.passenger-modal {
  position: absolute;
  right: 0;
  top: 100%;
  margin-top: 0.5rem;
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  width: 350px;
  z-index: 100;
}

.modal-header {
  background: #2c3e50;
  color: white;
  padding: 1rem 1.5rem;
  font-weight: bold;
  border-radius: 8px 8px 0 0;
}

.passenger-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.2rem 1.5rem;
  border-bottom: 1px solid #eee;
}

.passenger-row:last-of-type {
  border-bottom: none;
}

.passenger-label {
  font-size: 0.95rem;
  color: #333;
}

.counter-controls {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.counter-controls button {
  width: 32px;
  height: 32px;
  border: 1px solid #002F6C;
  background: white;
  color: #002F6C;
  font-size: 1.2rem;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s;
}

.counter-controls button:hover:not(:disabled) {
  background: #002F6C;
  color: white;
}

.counter-controls button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.counter-value {
  min-width: 30px;
  text-align: center;
  font-weight: bold;
  font-size: 1.1rem;
}

.modal-ok-button {
  width: 100%;
  padding: 0.9rem;
  background: #002F6C;
  color: white;
  border: none;
  border-radius: 0 0 8px 8px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background 0.3s;
}

.modal-ok-button:hover {
  background: #001a3d;
}

/* Classe di Viaggio */
.travel-class-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2.5rem;
}

.class-button {
  flex: 1;
  padding: 0.9rem 1.5rem;
  border: 1px solid #d0d0d0;
  background: white;
  color: #000;
  font-size: 0.95rem;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s;
  font-weight: 500;
}

.class-button.active {
  background: #002F6C;
  color: white;
  border: none;
}

.class-button:not(.active):hover {
  border-color: #002F6C;
}

/* Footer */
.footer-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 2rem;
  margin-bottom: 1.5rem;
}

.promo-code-wrapper {
  width: 40%;
}

.search-button {
  padding: 1rem 3rem;
  background: #E3000F;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1.05rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
  flex-shrink: 0;
}

.search-button:hover {
  background: #c00000;
}

/* Link FAQ */
.faq-link {
  text-align: left;
}

.faq-link a {
  color: #002F6C;
  text-decoration: none;
  font-size: 0.9rem;
}

.faq-link a:hover {
  text-decoration: underline;
}

/* Responsive adjustments */
@media (max-width: 1024px) {
  .form-card {
    min-width: auto;
    max-width: 100%;
  }
}
</style>