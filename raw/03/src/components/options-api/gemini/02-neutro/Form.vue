<template>
  <div class="page-container">
    <div class="booking-card">
      
      <div class="tabs-header">
        <div class="tab-item active">Prenota un volo</div>
        <div class="tab-item disabled">Accedi alle mie prenotazioni</div>
        <div class="tab-item disabled">Check-in</div>
        <div class="tab-item disabled">Stato del volo</div>
      </div>

      <div class="form-body">

        <div class="row route-section">
          <div class="input-wrapper grow">
            <input 
              type="text" 
              v-model="route.origin" 
              placeholder="Da: Città o Aeroporto"
              class="underline-input"
            />
            <span class="input-icon">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#666" stroke-width="2">
                <path d="M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z"/>
              </svg>
            </span>
          </div>

          <button class="swap-btn" @click="swapRoute" title="Scambia destinazioni">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#002F6C" stroke-width="2">
              <path d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4" />
            </svg>
          </button>

          <div class="input-wrapper grow">
            <input 
              type="text" 
              v-model="route.destination" 
              placeholder="A: Città o Aeroporto"
              class="underline-input"
            />
            <span class="input-icon">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#666" stroke-width="2">
                <path d="M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z"/>
              </svg>
            </span>
          </div>
        </div>

        <div class="row type-section">
          <div class="btn-group">
            <button 
              :class="['option-btn', { active: tripType === 'roundtrip' }]"
              @click="setTripType('roundtrip')">
              ⇄ Andata e ritorno
            </button>
            <button 
              :class="['option-btn', { active: tripType === 'oneway' }]"
              @click="setTripType('oneway')">
              → Andata
            </button>
            <button class="option-btn disabled" disabled>
              ⇶ Multidestinazione ->
            </button>
          </div>
        </div>

        <div class="row date-section">
          <div class="input-wrapper date-wrapper">
            <input 
              :type="dateInputs.startType" 
              v-model="dates.start"
              class="underline-input"
              @focus="dateInputs.startType = 'date'"
              @blur="handleDateBlur('start')"
              placeholder="Data Partenza"
            />
          </div>

          <div class="input-wrapper date-wrapper" v-if="tripType === 'roundtrip'">
            <input 
              :type="dateInputs.endType" 
              v-model="dates.end"
              class="underline-input"
              @focus="dateInputs.endType = 'date'"
              @blur="handleDateBlur('end')"
              placeholder="Data Ritorno"
            />
          </div>

          <div class="checkbox-wrapper">
            <label class="flex-check">
              <input type="checkbox" v-model="isFlexible">
              <span class="checkmark"></span>
              {{ flexibleLabel }}
            </label>
          </div>
        </div>

        <div class="row options-grid">
          
          <div class="passenger-container">
            <div class="input-wrapper clickable" @click.stop="togglePassengerModal">
              <input 
                type="text" 
                readonly 
                :value="passengersSummary" 
                class="underline-input cursor-pointer"
              />
              <span class="input-icon">▼</span>
            </div>

            <div class="passenger-modal" v-if="showPassengerModal" @click.stop>
              <div class="modal-header">Who is flying?</div>
              
              <div class="p-row">
                <span>Adulti <small>(12+)</small></span>
                <div class="counter">
                  <button @click="updatePax('adults', -1)" :disabled="passengers.adults <= 1">-</button>
                  <span>{{ passengers.adults }}</span>
                  <button @click="updatePax('adults', 1)" :disabled="passengers.adults >= 4">+</button>
                </div>
              </div>

              <div class="p-row">
                <span>Bambini <small>(2-11)</small></span>
                <div class="counter">
                  <button @click="updatePax('children', -1)" :disabled="passengers.children <= 0">-</button>
                  <span>{{ passengers.children }}</span>
                  <button @click="updatePax('children', 1)" :disabled="passengers.children >= 3">+</button>
                </div>
              </div>

              <div class="p-row">
                <span>Neonati <small>(0-2)</small></span>
                <div class="counter">
                  <button @click="updatePax('infants', -1)" :disabled="passengers.infants <= 0">-</button>
                  <span>{{ passengers.infants }}</span>
                  <button @click="updatePax('infants', 1)" :disabled="passengers.infants >= 3">+</button>
                </div>
              </div>

              <div class="modal-footer">
                <button class="ok-btn" @click="showPassengerModal = false">OK</button>
              </div>
            </div>
          </div>

          <div class="class-selector">
            <div class="btn-group">
              <button 
                :class="['option-btn', { active: travelClass === 'economy' }]"
                @click="travelClass = 'economy'">
                Economy
              </button>
              <button 
                :class="['option-btn', { active: travelClass === 'business' }]"
                @click="travelClass = 'business'">
                Business
              </button>
              <button 
                :class="['option-btn', { active: travelClass === 'first' }]"
                @click="travelClass = 'first'">
                Prima
              </button>
            </div>
          </div>
        </div>

        <div class="form-footer">
          <div class="footer-left">
             <div class="input-wrapper promo-wrapper">
              <input 
                type="text" 
                v-model="promoCode" 
                placeholder="Codice promozionale"
                class="underline-input"
              />
              <span class="input-icon">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#666" stroke-width="2">
                  <line x1="19" y1="5" x2="5" y2="19"></line>
                  <circle cx="6.5" cy="6.5" r="2.5"></circle>
                  <circle cx="17.5" cy="17.5" r="2.5"></circle>
                </svg>
              </span>
            </div>
            <a href="#" class="help-link">Procedura guidata e domande frequenti</a>
          </div>

          <div class="footer-right">
            <button class="search-btn">
              Cerca Voli
            </button>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FlightForm',
  data() {
    return {
      // Dati Tratta
      route: {
        origin: '',
        destination: ''
      },
      
      // Tipo Viaggio
      tripType: 'roundtrip', // 'roundtrip' | 'oneway'

      // Date
      dates: {
        start: '',
        end: ''
      },
      // Gestione visualizzazione input date (text vs date)
      dateInputs: {
        startType: 'text',
        endType: 'text'
      },
      isFlexible: false,

      // Passeggeri
      passengers: {
        adults: 1,
        children: 0,
        infants: 0
      },
      showPassengerModal: false,

      // Classe
      travelClass: 'economy',

      // Promo
      promoCode: ''
    };
  },
  computed: {
    // Testo dinamico Checkbox
    flexibleLabel() {
      const days = this.tripType === 'oneway' ? 7 : 3;
      return `Date di viaggio flessibili (+ / - ${days} giorni)`;
    },
    // Riepilogo Passeggeri
    passengersSummary() {
      const { adults, children, infants } = this.passengers;
      const total = adults + children + infants;
      let text = `${adults} Adulti`;
      if (children > 0) text += `, ${children} Bambini`;
      if (infants > 0) text += `, ${infants} Neonati`;
      return text;
    }
  },
  watch: {
    // Logica Date: Se Partenza cambia e supera Ritorno, Ritorno = Partenza
    'dates.start'(newStart) {
      if (this.tripType === 'roundtrip' && this.dates.end) {
        if (newStart > this.dates.end) {
          this.dates.end = newStart;
        }
      }
    },
    // Logica Date: Se Ritorno cambia ed è prima di Partenza, resetta o adegua
    'dates.end'(newEnd) {
      if (newEnd && this.dates.start && newEnd < this.dates.start) {
        // Forza la data di ritorno ad essere almeno quella di partenza
        this.dates.end = this.dates.start; 
      }
    }
  },
  methods: {
    // Scambia Origine e Destinazione
    swapRoute() {
      const temp = this.route.origin;
      this.route.origin = this.route.destination;
      this.route.destination = temp;
    },
    
    // Imposta tipo viaggio
    setTripType(type) {
      this.tripType = type;
      // Reset data ritorno se si passa a solo andata
      if (type === 'oneway') {
        this.dates.end = '';
        this.dateInputs.endType = 'text';
      }
    },

    // Gestione input date focus/blur
    handleDateBlur(field) {
      const val = this.dates[field];
      // Se vuoto, torna a text per mostrare placeholder
      if (!val) {
        this.dateInputs[field + 'Type'] = 'text';
      }
    },

    // Gestione Modale Passeggeri
    togglePassengerModal() {
      this.showPassengerModal = !this.showPassengerModal;
    },

    // Aggiorna contatori passeggeri
    updatePax(type, delta) {
      const newVal = this.passengers[type] + delta;
      
      // Limiti specifici
      if (type === 'adults') {
        if (newVal >= 1 && newVal <= 4) this.passengers.adults = newVal;
      } else if (type === 'children') {
        if (newVal >= 0 && newVal <= 3) this.passengers.children = newVal;
      } else if (type === 'infants') {
        if (newVal >= 0 && newVal <= 3) this.passengers.infants = newVal;
      }
    }
  },
  mounted() {
    // Chiusura modale al click esterno
    document.addEventListener('click', (e) => {
      const modal = this.$el.querySelector('.passenger-container');
      if (modal && !modal.contains(e.target)) {
        this.showPassengerModal = false;
      }
    });
  },
  beforeUnmount() {
    document.removeEventListener('click', this.closeModal);
  }
};
</script>

<style scoped>
/* RESET & STRUTTURA */
* {
  box-sizing: border-box;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: rgba(30, 30, 30, 0.9); /* Sfondo scuro overlay */
  padding: 2rem;
}

.booking-card {
  background: white;
  width: 100%;
  min-width: 900px;
  max-width: 1000px;
  padding: 3rem;
  border-radius: 4px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

/* 1. HEADER TABS */
.tabs-header {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  border-bottom: 1px solid #eee;
}

.tab-item {
  padding-bottom: 10px;
  font-size: 1rem;
  cursor: pointer;
  color: #888;
}

.tab-item.active {
  color: #000;
  font-weight: 700;
  border-bottom: 2px solid #E3000F;
}

.tab-item.disabled {
  cursor: default;
  color: #ccc;
}

/* INPUT STYLE COMUNE */
.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.underline-input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 10px 30px 10px 0; /* Padding destro per icona */
  font-size: 1.1rem;
  color: #333;
  outline: none;
  background: transparent;
  transition: border-color 0.3s;
  height: 45px;
}

.underline-input:focus {
  border-bottom: 2px solid #002F6C;
}

.input-icon {
  position: absolute;
  right: 0;
  bottom: 12px;
  pointer-events: none;
  color: #666;
}

/* 2. ROUTE SECTION */
.row {
  display: flex;
  margin-bottom: 2rem;
  align-items: flex-end; /* Allinea input e bottoni alla base */
}

.route-section {
  justify-content: space-between;
  gap: 1rem;
}

.grow {
  flex-grow: 1;
}

.swap-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #ddd;
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background 0.2s, transform 0.2s;
  flex-shrink: 0;
  margin-bottom: 5px; /* Allineamento ottico con la linea dell'input */
}

.swap-btn:hover {
  background: #f0f4f8;
  transform: rotate(180deg);
}

/* 3. TRIP TYPE & BUTTONS */
.btn-group {
  display: flex;
  gap: 1rem;
}

.option-btn {
  padding: 0.8rem 1.5rem;
  border: 1px solid #ccc;
  background: white;
  color: #333;
  font-size: 0.95rem;
  cursor: pointer;
  border-radius: 4px; /* Rettangolari ma leggermente smussati */
  transition: all 0.2s;
}

.option-btn.active {
  background-color: #002F6C;
  color: white;
  border-color: #002F6C;
}

.option-btn.disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background: #f9f9f9;
}

/* 4. DATE SECTION */
.date-section {
  gap: 2rem;
}

.date-wrapper {
  flex: 0 0 200px;
}

.checkbox-wrapper {
  flex-grow: 1;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  height: 45px; /* Match input height */
}

.flex-check {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-size: 0.95rem;
  color: #555;
  user-select: none;
}

.flex-check input {
  margin-right: 10px;
  width: 16px;
  height: 16px;
  accent-color: #002F6C;
}

/* 5. PASSENGERS & CLASS */
.options-grid {
  justify-content: space-between;
  gap: 2rem;
}

.passenger-container {
  flex: 0 0 40%;
  position: relative;
}

.cursor-pointer {
  cursor: pointer;
}

/* MODALE PASSEGGERI */
.passenger-modal {
  position: absolute;
  top: 100%;
  left: 0;
  width: 300px;
  background: white;
  border: 1px solid #ddd;
  box-shadow: 0 5px 20px rgba(0,0,0,0.15);
  z-index: 100;
  padding: 1.5rem;
  border-radius: 4px;
  margin-top: 10px;
}

.modal-header {
  font-weight: bold;
  font-size: 1.1rem;
  margin-bottom: 1rem;
  color: #002F6C;
}

.p-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  font-size: 0.95rem;
}

.counter {
  display: flex;
  align-items: center;
  gap: 10px;
}

.counter button {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #002F6C;
  font-weight: bold;
}

.counter button:disabled {
  opacity: 0.3;
  cursor: default;
}

.modal-footer {
  text-align: right;
  margin-top: 1rem;
  border-top: 1px solid #eee;
  padding-top: 1rem;
}

.ok-btn {
  background: #002F6C;
  color: white;
  border: none;
  padding: 5px 20px;
  border-radius: 4px;
  cursor: pointer;
}

/* 6. FOOTER */
.form-footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end; /* Allinea input e bottone grosso sul fondo */
  margin-top: 3rem;
  border-top: 1px solid #f0f0f0;
  padding-top: 2rem;
}

.footer-left {
  width: 40%;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.promo-wrapper {
  width: 100%;
}

.help-link {
  font-size: 0.85rem;
  color: #666;
  text-decoration: underline;
  cursor: pointer;
}

.search-btn {
  background-color: #E3000F;
  color: white;
  border: none;
  font-size: 1.2rem;
  font-weight: bold;
  padding: 1rem 3rem;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.3s;
  box-shadow: 0 4px 6px rgba(227, 0, 15, 0.2);
}

.search-btn:hover {
  background-color: #c2000d;
}

/* Utilities */
button:focus {
  outline: none;
}
</style>