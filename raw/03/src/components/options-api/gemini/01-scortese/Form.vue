<template>
  <div class="page-wrapper">
    <div class="booking-card">
      
      <div class="tabs-header">
        <ul>
          <li class="active">Prenota un volo</li>
          <li class="disabled">Accedi alle mie prenotazioni</li>
          <li class="disabled">Check-in</li>
          <li class="disabled">Stato del volo</li>
        </ul>
      </div>

      <div class="form-body">
        
        <div class="row route-row">
          <div class="input-group grow">
            <input type="text" v-model="fromLocation" placeholder="Città/Aeroporto di partenza" class="input-underline">
            <span class="icon-plane">✈</span>
          </div>
          
          <button class="btn-swap" @click="swapLocations" title="Scambia destinazioni">
            <svg viewBox="0 0 24 24" width="20" height="20" stroke="currentColor" stroke-width="2" fill="none">
              <path d="M7 16V4M7 4L3 8M7 4L11 8M17 8V20M17 20L21 16M17 20L13 16" />
            </svg>
          </button>
          
          <div class="input-group grow">
            <input type="text" v-model="toLocation" placeholder="Città/Aeroporto di arrivo" class="input-underline">
            <span class="icon-plane">✈</span>
          </div>
        </div>

        <div class="row trip-type-row">
          <div class="btn-group">
            <button 
              :class="['btn-option', { active: tripType === 'roundtrip' }]" 
              @click="setTripType('roundtrip')">
              ⇄ Andata e ritorno
            </button>
            <button 
              :class="['btn-option', { active: tripType === 'oneway' }]" 
              @click="setTripType('oneway')">
              → Andata
            </button>
            <button class="btn-option disabled" disabled>
              ⇶ Multidestinazione ->
            </button>
          </div>
        </div>

        <div class="row dates-row">
          <div class="dates-inputs">
            <div class="input-date-wrapper">
              <input 
                :type="isDepartFocus || departDate ? 'date' : 'text'" 
                v-model="departDate"
                @focus="isDepartFocus = true"
                @blur="isDepartFocus = false"
                @change="validateDates"
                placeholder="Data Partenza"
                class="input-underline date-field"
              >
            </div>

            <div class="input-date-wrapper" v-if="tripType === 'roundtrip'">
              <input 
                :type="isReturnFocus || returnDate ? 'date' : 'text'" 
                v-model="returnDate"
                :min="departDate"
                @focus="isReturnFocus = true"
                @blur="isReturnFocus = false"
                placeholder="Data Ritorno"
                class="input-underline date-field"
              >
            </div>
          </div>

          <div class="flex-checkbox">
            <label>
              <input type="checkbox" v-model="flexibleDates">
              {{ flexibleText }}
            </label>
          </div>
        </div>

        <div class="row passengers-row">
          <div class="passenger-selector-container">
            <div class="input-group" @click="showPassengerModal = true">
              <input type="text" readonly :value="passengersSummary" class="input-underline pointer-cursor">
              <span class="dropdown-arrow">▼</span>
            </div>

            <div v-if="showPassengerModal" class="passenger-modal">
              <div class="modal-header">Who is flying?</div>
              
              <div class="modal-row">
                <span>Adulti (12+)</span>
                <div class="counter-controls">
                  <button @click.stop="updatePassenger('adults', -1)" :disabled="passengers.adults <= 1">-</button>
                  <span>{{ passengers.adults }}</span>
                  <button @click.stop="updatePassenger('adults', 1)" :disabled="passengers.adults >= 4">+</button>
                </div>
              </div>

              <div class="modal-row">
                <span>Bambini (2-11)</span>
                <div class="counter-controls">
                  <button @click.stop="updatePassenger('children', -1)" :disabled="passengers.children <= 0">-</button>
                  <span>{{ passengers.children }}</span>
                  <button @click.stop="updatePassenger('children', 1)" :disabled="passengers.children >= 3">+</button>
                </div>
              </div>

              <div class="modal-row">
                <span>Neonati (<2)</span>
                <div class="counter-controls">
                  <button @click.stop="updatePassenger('infants', -1)" :disabled="passengers.infants <= 0">-</button>
                  <span>{{ passengers.infants }}</span>
                  <button @click.stop="updatePassenger('infants', 1)" :disabled="passengers.infants >= 3">+</button>
                </div>
              </div>

              <button class="btn-close-modal" @click.stop="showPassengerModal = false">OK</button>
            </div>
          </div>
        </div>

        <div class="row class-row">
           <div class="btn-group">
            <button :class="['btn-option', { active: travelClass === 'economy' }]" @click="travelClass = 'economy'">Economy</button>
            <button :class="['btn-option', { active: travelClass === 'business' }]" @click="travelClass = 'business'">Business</button>
            <button :class="['btn-option', { active: travelClass === 'first' }]" @click="travelClass = 'first'">Prima</button>
          </div>
        </div>

        <div class="footer-row">
          <div class="promo-section">
            <div class="input-group">
              <input type="text" v-model="promoCode" placeholder="Codice promozionale" class="input-underline">
              <span class="icon-percent">%</span>
            </div>
            <a href="#" class="help-link">Procedura guidata e domande frequenti</a>
          </div>

          <button class="btn-search" @click="searchFlights">
            Cerca Voli
          </button>
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "FlightForm",
  // Options API come richiesto
  data() {
    return {
      tripType: "roundtrip", // 'roundtrip' | 'oneway'
      fromLocation: "",
      toLocation: "",
      
      // Gestione Date
      departDate: "",
      returnDate: "",
      isDepartFocus: false,
      isReturnFocus: false,
      flexibleDates: false,
      
      // Gestione Passeggeri
      passengers: {
        adults: 1,
        children: 0,
        infants: 0
      },
      showPassengerModal: false,
      
      // Classe
      travelClass: "economy",
      
      // Footer
      promoCode: ""
    };
  },
  computed: {
    // Logica flessibilità date richiesta
    flexibleText() {
      if (this.tripType === "oneway") {
        return "Date di viaggio flessibili (+ / - 7 giorni)";
      }
      return "Date di viaggio flessibili (+ / - 3 giorni)";
    },
    // Riepilogo passeggeri per l'input
    passengersSummary() {
      const p = this.passengers;
      return `${p.adults} Adulti, ${p.children} Bambini, ${p.infants} Neonati`;
    }
  },
  methods: {
    setTripType(type) {
      this.tripType = type;
      if (type === "oneway") {
        this.returnDate = ""; // Pulisce il ritorno se si passa a sola andata
      }
    },
    swapLocations() {
      const temp = this.fromLocation;
      this.fromLocation = this.toLocation;
      this.toLocation = temp;
    },
    validateDates() {
      // Se esiste una data di ritorno e la partenza è successiva, resetta il ritorno
      if (this.returnDate && this.departDate > this.returnDate) {
        this.returnDate = this.departDate;
      }
    },
    updatePassenger(type, delta) {
      const current = this.passengers[type];
      let max = 0;
      let min = 0;

      // Limiti richiesti
      if (type === 'adults') { max = 4; min = 1; }
      if (type === 'children') { max = 3; min = 0; }
      if (type === 'infants') { max = 3; min = 0; }

      const newVal = current + delta;
      if (newVal >= min && newVal <= max) {
        this.passengers[type] = newVal;
      }
    },
    searchFlights() {
      // Implementazione submit non richiesta, solo log
      console.log("Ricerca voli avviata con i dati:", this.$data);
    }
  }
};
</script>

<style scoped>
/* REGOLE GENERALI LAYOUT */
.page-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #333; /* Sfondo scuro come richiesto */
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.booking-card {
  background-color: white;
  min-width: 900px;
  max-width: 1000px;
  padding: 3rem; /* Padding ampio */
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.3);
}

/* HEADER TABS */
.tabs-header ul {
  list-style: none;
  padding: 0;
  margin: 0 0 2rem 0;
  display: flex;
  gap: 2rem;
  border-bottom: 1px solid #eee;
}

.tabs-header li {
  padding-bottom: 10px;
  font-size: 1rem;
  cursor: default;
}

.tabs-header li.active {
  font-weight: bold;
  color: #000;
  border-bottom: 2px solid #E3000F;
}

.tabs-header li.disabled {
  color: #ccc;
  pointer-events: none;
}

/* GRIGLIA FORM */
.form-body {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.row {
  display: flex;
  align-items: center;
}

/* STILI INPUT CONDIVISI */
.input-group {
  position: relative;
  display: flex;
  align-items: center;
}

.input-underline {
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 10px 0;
  font-size: 1rem;
  width: 100%;
  outline: none;
  transition: border-color 0.3s;
}

.input-underline:focus {
  border-bottom-color: #002F6C;
}

.icon-plane, .icon-percent, .dropdown-arrow {
  position: absolute;
  right: 5px;
  color: #666;
  pointer-events: none;
}

/* TRATTA ROW */
.route-row {
  justify-content: space-between;
  gap: 1rem;
}

.grow {
  flex-grow: 1;
}

.btn-swap {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
  color: #002F6C;
}

.btn-swap:hover {
  background: #f5f5f5;
}

/* BOTTONI GRUPPO (Trip Type & Class) */
.btn-group {
  display: flex;
  gap: 0; 
}

.btn-option {
  background: white;
  border: 1px solid #ccc;
  color: #000;
  padding: 10px 20px;
  font-size: 0.9rem;
  cursor: pointer;
  outline: none;
  margin-right: -1px; /* Per unire i bordi */
}

.btn-option:first-child {
  border-top-left-radius: 4px;
  border-bottom-left-radius: 4px;
}

.btn-option:last-child {
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
}

.btn-option.active {
  background-color: #002F6C;
  color: white;
  border-color: #002F6C;
  z-index: 1;
}

.btn-option.disabled {
  color: #ccc;
  cursor: not-allowed;
  background: #f9f9f9;
}

/* DATE ROW */
.dates-row {
  justify-content: space-between;
}

.dates-inputs {
  display: flex;
  gap: 2rem;
  width: 50%;
}

.input-date-wrapper {
  flex: 1;
}

.flex-checkbox {
  display: flex;
  align-items: center;
}

.flex-checkbox label {
  cursor: pointer;
  font-size: 0.9rem;
  user-select: none;
}

.flex-checkbox input {
  margin-right: 10px;
}

/* PASSEGGERI & MODALE */
.passengers-row {
  position: relative; /* Anchor per modale */
}

.passenger-selector-container {
  width: 40%;
  position: relative;
}

.pointer-cursor {
  cursor: pointer;
}

.passenger-modal {
  position: absolute;
  top: 100%;
  left: 0;
  width: 300px;
  background: white;
  border: 1px solid #ddd;
  box-shadow: 0 8px 16px rgba(0,0,0,0.2);
  z-index: 10;
  padding: 1rem;
  border-radius: 4px;
  margin-top: 5px;
}

.modal-header {
  background: #333;
  color: white;
  padding: 10px;
  margin: -1rem -1rem 1rem -1rem;
  border-radius: 4px 4px 0 0;
  font-weight: bold;
}

.modal-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.counter-controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.counter-controls button {
  width: 30px;
  height: 30px;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
}

.counter-controls button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.btn-close-modal {
  width: 100%;
  padding: 8px;
  background: #002F6C;
  color: white;
  border: none;
  cursor: pointer;
  border-radius: 4px;
}

/* FOOTER ROW */
.footer-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-end; /* Allinea bottone e input al fondo */
  margin-top: 1rem;
}

.promo-section {
  width: 40%;
  display: flex;
  flex-direction: column;
}

.help-link {
  margin-top: 8px;
  font-size: 0.8rem;
  color: #002F6C;
  text-decoration: none;
}
.help-link:hover {
  text-decoration: underline;
}

.btn-search {
  background-color: #E3000F;
  color: white;
  border: none;
  padding: 15px 40px;
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-search:hover {
  background-color: #c2000d;
}
</style>