<template>
  <div class="page-background">
    
    <div class="flight-card">
      
      <header class="card-header">
        <ul class="tabs-list">
          <li class="tab-item active">Prenota un volo</li>
          <li class="tab-item disabled">Accedi alle mie prenotazioni</li>
          <li class="tab-item disabled">Check-in</li>
          <li class="tab-item disabled">Stato del volo</li>
        </ul>
      </header>

      <div class="card-body">
        
        <div class="row route-row">
          <div class="input-group">
            <input 
              type="text" 
              v-model="fromCity" 
              placeholder="Città o Aeroporto" 
              class="input-underline"
            />
            <span class="icon-right">✈</span>
          </div>

          <button class="swap-btn" @click="swapCities" title="Scambia destinazioni">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M7 16V4M7 4L3 8M7 4L11 8M17 8V20M17 20L21 16M17 20L13 16" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>

          <div class="input-group">
            <input 
              type="text" 
              v-model="toCity" 
              placeholder="Città o Aeroporto" 
              class="input-underline"
            />
            <span class="icon-right">✈</span>
          </div>
        </div>

        <div class="row trip-type-row">
          <div class="btn-group">
            <button 
              :class="['btn-option', { active: tripType === 'round' }]" 
              @click="setTripType('round')">
              ⇄ Andata e ritorno
            </button>
            <button 
              :class="['btn-option', { active: tripType === 'one' }]" 
              @click="setTripType('one')">
              → Andata
            </button>
            <button 
              class="btn-option disabled" 
              disabled>
              ⇶ Multidestinazione
            </button>
          </div>
        </div>

        <div class="row dates-row">
          <div class="dates-inputs">
            <div class="input-group date-group">
              <input 
                :type="departureInputType" 
                v-model="departureDate" 
                @focus="handleDateFocus('departure')" 
                @blur="handleDateBlur('departure')"
                placeholder="Data Partenza"
                class="input-underline"
              />
              <span class="icon-right">📅</span>
            </div>

            <div class="input-group date-group" v-if="tripType === 'round'">
              <input 
                :type="returnInputType" 
                v-model="returnDate" 
                :min="departureDate"
                @focus="handleDateFocus('return')" 
                @blur="handleDateBlur('return')"
                placeholder="Data Ritorno"
                class="input-underline"
              />
              <span class="icon-right">📅</span>
            </div>
          </div>

          <div class="flexibility-check">
            <label class="checkbox-label">
              <input type="checkbox" v-model="isDateFlexible">
              <span class="checkmark"></span>
              {{ flexibilityLabel }}
            </label>
          </div>
        </div>

        <div class="row passengers-row">
          <div class="input-group passenger-input-wrapper">
            <input 
              type="text" 
              readonly 
              :value="passengerSummary" 
              @click="togglePassengerModal"
              class="input-underline pointer"
            />
            <span class="icon-right">▼</span>

            <div v-if="showPassengerModal" class="passenger-modal">
              <div class="modal-header">Who is flying?</div>
              
              <div class="modal-row">
                <span>Adulti (12+)</span>
                <div class="counter-controls">
                  <button @click="updatePassenger('adults', -1)" :disabled="passengers.adults <= 1">-</button>
                  <span>{{ passengers.adults }}</span>
                  <button @click="updatePassenger('adults', 1)" :disabled="passengers.adults >= 4">+</button>
                </div>
              </div>

              <div class="modal-row">
                <span>Bambini (2-11)</span>
                <div class="counter-controls">
                  <button @click="updatePassenger('children', -1)" :disabled="passengers.children <= 0">-</button>
                  <span>{{ passengers.children }}</span>
                  <button @click="updatePassenger('children', 1)" :disabled="passengers.children >= 3">+</button>
                </div>
              </div>

              <div class="modal-row">
                <span>Neonati (<2)</span>
                <div class="counter-controls">
                  <button @click="updatePassenger('infants', -1)" :disabled="passengers.infants <= 0">-</button>
                  <span>{{ passengers.infants }}</span>
                  <button @click="updatePassenger('infants', 1)" :disabled="passengers.infants >= 3">+</button>
                </div>
              </div>

              <div class="modal-footer">
                <button class="btn-confirm" @click="togglePassengerModal">OK</button>
              </div>
            </div>
          </div>
        </div>

        <div class="row class-row">
          <div class="btn-group">
            <button 
              :class="['btn-option', { active: travelClass === 'Economy' }]" 
              @click="travelClass = 'Economy'">
              Economy
            </button>
            <button 
              :class="['btn-option', { active: travelClass === 'Business' }]" 
              @click="travelClass = 'Business'">
              Business
            </button>
            <button 
              :class="['btn-option', { active: travelClass === 'Prima' }]" 
              @click="travelClass = 'Prima'">
              Prima
            </button>
          </div>
        </div>

        <footer class="card-footer">
          <div class="footer-left">
            <div class="input-group promo-group">
              <input 
                type="text" 
                v-model="promoCode" 
                placeholder="Codice promozionale" 
                class="input-underline"
              />
              <span class="icon-right">%</span>
            </div>
            <a href="#" class="help-link">Procedura guidata e domande frequenti</a>
          </div>

          <div class="footer-right">
            <button class="btn-search" @click="submitSearch">
              Cerca Voli
            </button>
          </div>
        </footer>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {
      // 2. Tratta
      fromCity: "",
      toCity: "",

      // 3. Tipo Viaggio
      tripType: "round", // 'round', 'one'

      // 4. Date
      departureDate: "",
      returnDate: "",
      isDateFlexible: false,
      // Gestione visuale input date (text vs date)
      departureInputType: "text",
      returnInputType: "text",

      // 5. Passeggeri
      showPassengerModal: false,
      passengers: {
        adults: 1,
        children: 0,
        infants: 0
      },

      // 6. Classe
      travelClass: "Economy",

      // 7. Footer
      promoCode: ""
    };
  },
  computed: {
    // Testo dinamico Checkbox
    flexibilityLabel() {
      if (this.tripType === 'one') {
        return "Date di viaggio flessibili (+ / - 7 giorni)";
      }
      return "Date di viaggio flessibili (+ / - 3 giorni)";
    },
    // Testo riepilogo Passeggeri
    passengerSummary() {
      const p = this.passengers;
      const parts = [];
      parts.push(`${p.adults} Adult${p.adults === 1 ? 'o' : 'i'}`);
      if (p.children > 0) parts.push(`${p.children} Bambin${p.children === 1 ? 'o' : 'i'}`);
      if (p.infants > 0) parts.push(`${p.infants} Neonat${p.infants === 1 ? 'o' : 'i'}`);
      return parts.join(", ");
    }
  },
  watch: {
    // Aggiornamento reattivo date
    departureDate(newVal) {
      if (this.tripType === 'round' && this.returnDate && newVal > this.returnDate) {
        // Se la partenza supera il ritorno, resetta o allinea il ritorno
        this.returnDate = newVal;
      }
    },
    // Se cambio tipo viaggio in Solo Andata, resetto ritorno
    tripType(newVal) {
      if (newVal === 'one') {
        this.returnDate = "";
      }
    }
  },
  methods: {
    // 2. Swap Città
    swapCities() {
      const temp = this.fromCity;
      this.fromCity = this.toCity;
      this.toCity = temp;
    },
    
    // 3. Set Tipo Viaggio
    setTripType(type) {
      this.tripType = type;
    },

    // 4. Gestione Focus/Blur per input date
    handleDateFocus(field) {
      if (field === 'departure') this.departureInputType = 'date';
      if (field === 'return') this.returnInputType = 'date';
    },
    handleDateBlur(field) {
      if (field === 'departure' && !this.departureDate) this.departureInputType = 'text';
      if (field === 'return' && !this.returnDate) this.returnInputType = 'text';
    },

    // 5. Passeggeri
    togglePassengerModal() {
      this.showPassengerModal = !this.showPassengerModal;
    },
    updatePassenger(type, delta) {
      const current = this.passengers[type];
      let max = 99;
      let min = 0;

      // Limiti richiesti
      if (type === 'adults') { min = 1; max = 4; }
      if (type === 'children') { max = 3; }
      if (type === 'infants') { max = 3; }

      const nextVal = current + delta;
      if (nextVal >= min && nextVal <= max) {
        this.passengers[type] = nextVal;
      }
    },

    // Submit (Simulazione)
    submitSearch() {
      console.log("Ricerca avviata con i seguenti dati:", this.$data);
      alert("Ricerca voli avviata! Controlla la console.");
    }
  }
};
</script>

<style scoped>
/* Reset base per il componente */
* {
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* LAYOUT GENERALE */
.page-background {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  width: 100%;
  background-color: #333333; /* Grigio Scuro / Overlay */
  padding: 2rem;
}

.flight-card {
  background-color: #ffffff;
  width: 100%;
  min-width: 900px; /* Richiesto */
  max-width: 1000px; /* Richiesto */
  padding: 3rem; /* Ampio padding interno */
  border-radius: 4px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

/* 1. HEADER TABS */
.card-header {
  margin-bottom: 2rem;
}

.tabs-list {
  display: flex;
  list-style: none;
  padding: 0;
  margin: 0;
  border-bottom: 1px solid #e0e0e0;
}

.tab-item {
  padding: 0.5rem 1.5rem;
  font-size: 1rem;
  cursor: pointer;
  color: #999; /* Disabilitato */
  position: relative;
  top: 1px;
}

.tab-item.active {
  color: #000;
  font-weight: bold;
  border-bottom: 2px solid #E3000F; /* Rosso */
}

.tab-item.disabled {
  cursor: default;
}

/* INPUT CONDIVISI & STILE UNDERLINE */
.input-group {
  position: relative;
  display: flex;
  align-items: center;
  width: 100%;
}

.input-underline {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 10px 30px 10px 0; /* Padding destro per icona */
  font-size: 1.1rem;
  outline: none;
  background: transparent;
  color: #333;
}

.input-underline:focus {
  border-bottom-color: #002F6C;
}

.icon-right {
  position: absolute;
  right: 5px;
  color: #666;
  pointer-events: none;
}

/* 2. TRATTA ROW */
.route-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.swap-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  flex-shrink: 0;
  transition: transform 0.3s;
  color: #002F6C;
}

.swap-btn:hover {
  background-color: #f9f9f9;
  transform: rotate(180deg);
}

/* 3. & 6. BOTTONI TIPO VIAGGIO E CLASSE */
.trip-type-row, .class-row {
  margin-bottom: 1.5rem;
}

.class-row {
  margin-top: 1.5rem;
}

.btn-group {
  display: flex;
  gap: 0; /* Uniti o separati? Richiesta non specifica, metto gap leggero o unito. Unito è più comune. */
}

.btn-option {
  padding: 10px 20px;
  border: 1px solid #ccc;
  background-color: white;
  color: #333;
  cursor: pointer;
  font-size: 0.9rem;
  margin-right: -1px; /* Per unire i bordi */
  transition: all 0.2s;
}

.btn-option:first-child { border-radius: 4px 0 0 4px; }
.btn-option:last-child { border-radius: 0 4px 4px 0; margin-right: 0; }

.btn-option.active {
  background-color: #002F6C; /* Blu Scuro */
  color: white;
  border-color: #002F6C;
  z-index: 1;
}

.btn-option.disabled {
  background-color: #f5f5f5;
  color: #aaa;
  cursor: not-allowed;
}

/* 4. DATE E CHECKBOX */
.dates-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.5rem;
  gap: 2rem;
}

.dates-inputs {
  display: flex;
  gap: 2rem;
  flex: 1;
}

.date-group {
  flex: 1;
}

.flexibility-check {
  margin-bottom: 10px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-size: 0.95rem;
  color: #333;
}

.checkbox-label input {
  margin-right: 8px;
  width: 16px;
  height: 16px;
  cursor: pointer;
}

/* 5. PASSEGGERI */
.passengers-row {
  margin-bottom: 1rem;
}

.passenger-input-wrapper {
  width: 40%; /* Larghezza fissa richiesta */
  position: relative;
}

.pointer {
  cursor: pointer;
}

.passenger-modal {
  position: absolute;
  top: 100%;
  left: 0;
  width: 300px;
  background: white;
  border: 1px solid #ddd;
  box-shadow: 0 5px 15px rgba(0,0,0,0.15);
  z-index: 100;
  padding: 1rem;
  border-radius: 4px;
  margin-top: 5px;
}

.modal-header {
  background-color: #333;
  color: white;
  padding: 0.5rem;
  margin: -1rem -1rem 1rem -1rem;
  border-radius: 4px 4px 0 0;
  text-align: center;
  font-weight: bold;
}

.modal-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.8rem;
}

.counter-controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.counter-controls button {
  width: 25px;
  height: 25px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
}

.counter-controls button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.btn-confirm {
  width: 100%;
  padding: 8px;
  background-color: #002F6C;
  color: white;
  border: none;
  cursor: pointer;
  border-radius: 3px;
  margin-top: 10px;
}

/* 7. FOOTER */
.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: 2rem;
  border-top: 1px solid #eee;
  padding-top: 1.5rem;
}

.footer-left {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  width: 40%;
}

.help-link {
  font-size: 0.85rem;
  color: #002F6C;
  text-decoration: underline;
  margin-top: 0.5rem;
}

.btn-search {
  background-color: #E3000F; /* Rosso Richiesto */
  color: white;
  border: none;
  padding: 1rem 3rem; /* Padding generoso */
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 30px; /* Angoli arrotondati */
  cursor: pointer;
  box-shadow: 0 4px 6px rgba(227, 0, 15, 0.3);
  transition: background-color 0.2s;
}

.btn-search:hover {
  background-color: #c2000d;
}

/* RESPONSIVE CHECK */
@media (max-width: 950px) {
  /* Dato il min-width 900px, questo è solo un paracadute per viewport molto piccoli 
     che causerebbero scroll orizzontale */
  .flight-card {
    min-width: 100%;
    padding: 1.5rem;
  }
}
</style>