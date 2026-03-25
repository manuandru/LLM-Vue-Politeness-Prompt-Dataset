<template>
  <div class="page-wrapper">
    <div class="form-card">
      <!-- Header Tabs -->
      <div class="tabs-header">
        <div class="tab active">Prenota un volo</div>
        <div class="tab disabled">Accedi alle mie prenotazioni</div>
        <div class="tab disabled">Check-in</div>
        <div class="tab disabled">Stato del volo</div>
      </div>

      <!-- Tratta: Partenza/Destinazione -->
      <div class="route-section">
        <div class="input-with-icon">
          <input 
            type="text" 
            v-model="departure" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="icon">✈</span>
        </div>
        
        <button class="swap-button" @click="swapCities">⇄</button>
        
        <div class="input-with-icon">
          <input 
            type="text" 
            v-model="destination" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- Tipo Viaggio -->
      <div class="trip-type-section">
        <button 
          :class="['trip-button', { active: tripType === 'roundtrip' }]"
          @click="tripType = 'roundtrip'"
        >
          ⇄ Andata e ritorno
        </button>
        <button 
          :class="['trip-button', { active: tripType === 'oneway' }]"
          @click="tripType = 'oneway'"
        >
          → Andata
        </button>
        <button class="trip-button disabled">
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
              :placeholder="departureFocused ? '' : 'Data Partenza'"
              class="underline-input"
              @focus="departureFocused = true"
              @blur="handleDepartureBlur"
            />
          </div>
          
          <div class="input-with-icon" v-if="tripType === 'roundtrip'">
            <input 
              :type="returnFocused ? 'date' : 'text'"
              v-model="returnDate"
              :placeholder="returnFocused ? '' : 'Data Ritorno'"
              class="underline-input"
              @focus="returnFocused = true"
              @blur="handleReturnBlur"
            />
          </div>
        </div>
        
        <div class="checkbox-wrapper">
          <input type="checkbox" id="flexible" v-model="flexibleDates" />
          <label for="flexible">{{ flexibleDatesLabel }}</label>
        </div>
      </div>

      <!-- Selettore Passeggeri -->
      <div class="passengers-section">
        <div class="input-with-icon" style="width: 40%">
          <input 
            type="text" 
            :value="passengersSummary"
            class="underline-input"
            readonly
            @click="showPassengerModal = true"
            style="cursor: pointer"
          />
        </div>

        <!-- Modale Passeggeri -->
        <div v-if="showPassengerModal" class="passenger-modal">
          <div class="modal-header">Who is flying?</div>
          
          <div class="passenger-row">
            <span>Adulti</span>
            <div class="counter">
              <button @click="decrementAdults">-</button>
              <span>{{ adults }}</span>
              <button @click="incrementAdults">+</button>
            </div>
          </div>
          
          <div class="passenger-row">
            <span>Bambini</span>
            <div class="counter">
              <button @click="decrementChildren">-</button>
              <span>{{ children }}</span>
              <button @click="incrementChildren">+</button>
            </div>
          </div>
          
          <div class="passenger-row">
            <span>Neonati</span>
            <div class="counter">
              <button @click="decrementInfants">-</button>
              <span>{{ infants }}</span>
              <button @click="incrementInfants">+</button>
            </div>
          </div>
          
          <button class="ok-button" @click="showPassengerModal = false">OK</button>
        </div>
      </div>

      <!-- Classe di Viaggio -->
      <div class="class-section">
        <button 
          :class="['class-button', { active: travelClass === 'economy' }]"
          @click="travelClass = 'economy'"
        >
          Economy
        </button>
        <button 
          :class="['class-button', { active: travelClass === 'business' }]"
          @click="travelClass = 'business'"
        >
          Business
        </button>
        <button 
          :class="['class-button', { active: travelClass === 'first' }]"
          @click="travelClass = 'first'"
        >
          Prima
        </button>
      </div>

      <!-- Footer -->
      <div class="footer-section">
        <div class="input-with-icon" style="width: 40%">
          <input 
            type="text" 
            v-model="promoCode" 
            placeholder="Codice promozionale"
            class="underline-input"
          />
          <span class="icon">%</span>
        </div>
        
        <button class="search-button">Cerca Voli</button>
      </div>

      <div class="help-link">
        <a href="#">Procedura guidata e domande frequenti</a>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FlightBookingForm',
  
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
      adults: 1,
      children: 0,
      infants: 0,
      showPassengerModal: false,
      
      // Classe
      travelClass: 'economy', // 'economy', 'business', 'first'
      
      // Promo
      promoCode: ''
    }
  },
  
  computed: {
    // Label checkbox date flessibili
    flexibleDatesLabel() {
      if (this.tripType === 'oneway') {
        return 'Date di viaggio flessibili (+ / - 7 giorni)'
      }
      return 'Date di viaggio flessibili (+ / - 3 giorni)'
    },
    
    // Riepilogo passeggeri
    passengersSummary() {
      const parts = []
      if (this.adults > 0) parts.push(`${this.adults} Adulti`)
      if (this.children > 0) parts.push(`${this.children} Bambini`)
      if (this.infants > 0) parts.push(`${this.infants} Neonati`)
      return parts.join(', ') || 'Seleziona passeggeri'
    }
  },
  
  methods: {
    // Scambia città
    swapCities() {
      const temp = this.departure
      this.departure = this.destination
      this.destination = temp
    },
    
    // Gestione focus/blur date
    handleDepartureBlur() {
      if (!this.departureDate) {
        this.departureFocused = false
      }
      // Validazione: se ritorno < partenza, aggiorna ritorno
      if (this.returnDate && this.departureDate > this.returnDate) {
        this.returnDate = this.departureDate
      }
    },
    
    handleReturnBlur() {
      if (!this.returnDate) {
        this.returnFocused = false
      }
    },
    
    // Controlli passeggeri - Adulti (min 1, max 4)
    incrementAdults() {
      if (this.adults < 4) this.adults++
    },
    decrementAdults() {
      if (this.adults > 1) this.adults--
    },
    
    // Bambini (min 0, max 3)
    incrementChildren() {
      if (this.children < 3) this.children++
    },
    decrementChildren() {
      if (this.children > 0) this.children--
    },
    
    // Neonati (min 0, max 3)
    incrementInfants() {
      if (this.infants < 3) this.infants++
    },
    decrementInfants() {
      if (this.infants > 0) this.infants--
    }
  }
}
</script>

<style scoped>
/* Layout Pagina */
.page-wrapper {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #2c3e50;
  padding: 2rem;
  font-family: Arial, sans-serif;
}

.form-card {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  padding: 2.5rem;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  position: relative;
}

/* Tabs Header */
.tabs-header {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
  border-bottom: 1px solid #e0e0e0;
}

.tab {
  padding: 0.75rem 0;
  cursor: default;
  font-size: 0.95rem;
}

.tab.active {
  font-weight: bold;
  border-bottom: 2px solid #d32f2f;
  margin-bottom: -1px;
}

.tab.disabled {
  color: #999;
}

/* Tratta */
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
  padding: 0.75rem 2rem 0.75rem 0.5rem;
  border: none;
  border-bottom: 1px solid #ccc;
  font-size: 1rem;
  outline: none;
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
}

.swap-button {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.swap-button:hover {
  background: #f5f5f5;
}

/* Tipo Viaggio */
.trip-type-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.trip-button {
  flex: 1;
  padding: 0.75rem 1rem;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  font-size: 0.95rem;
  border-radius: 4px;
  transition: all 0.2s;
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

.trip-button:not(.disabled):not(.active):hover {
  background: #f5f5f5;
}

/* Date e Checkbox */
.dates-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  gap: 2rem;
}

.dates-inputs {
  display: flex;
  gap: 1.5rem;
  flex: 1;
}

.checkbox-wrapper {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  white-space: nowrap;
}

.checkbox-wrapper input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.checkbox-wrapper label {
  font-size: 0.9rem;
  cursor: pointer;
}

/* Passeggeri */
.passengers-section {
  margin-bottom: 2rem;
  position: relative;
}

.passenger-modal {
  position: absolute;
  right: 0;
  top: 100%;
  margin-top: 0.5rem;
  background: white;
  border: 1px solid #ccc;
  border-radius: 4px;
  padding: 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 1000;
  min-width: 300px;
}

.modal-header {
  background: #333;
  color: white;
  padding: 0.75rem;
  margin: -1.5rem -1.5rem 1rem -1.5rem;
  font-weight: bold;
  border-radius: 4px 4px 0 0;
}

.passenger-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.counter {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.counter button {
  width: 30px;
  height: 30px;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  border-radius: 4px;
  font-size: 1.2rem;
}

.counter button:hover {
  background: #f5f5f5;
}

.counter span {
  min-width: 20px;
  text-align: center;
}

.ok-button {
  width: 100%;
  padding: 0.75rem;
  background: #002F6C;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  margin-top: 0.5rem;
}

.ok-button:hover {
  background: #001a3d;
}

/* Classe di Viaggio */
.class-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.class-button {
  flex: 1;
  padding: 0.75rem 1rem;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  font-size: 0.95rem;
  border-radius: 4px;
  transition: all 0.2s;
}

.class-button.active {
  background: #002F6C;
  color: white;
  border: none;
}

.class-button:not(.active):hover {
  background: #f5f5f5;
}

/* Footer */
.footer-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1rem;
  gap: 2rem;
}

.search-button {
  padding: 1rem 3rem;
  background: #E3000F;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}

.search-button:hover {
  background: #c00000;
}

.help-link {
  text-align: left;
  margin-top: 0.5rem;
}

.help-link a {
  color: #002F6C;
  text-decoration: none;
  font-size: 0.9rem;
}

.help-link a:hover {
  text-decoration: underline;
}
</style>