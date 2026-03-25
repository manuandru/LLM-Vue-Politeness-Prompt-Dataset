<template>
  <div class="page">
    <div class="card">

      <!-- HEADER TABS -->
      <ul class="tabs">
        <li class="active">Prenota un volo</li>
        <li class="disabled">Accedi alle mie prenotazioni</li>
        <li class="disabled">Check-in</li>
        <li class="disabled">Stato del volo</li>
      </ul>

      <!-- TRATTA -->
      <div class="route-row">
        <div class="input-underline">
          <input
            type="text"
            placeholder="Città/Aeroporto"
            v-model="from"
          />
          <span class="icon">✈</span>
        </div>

        <button class="swap-btn" @click="swapCities">⇄</button>

        <div class="input-underline">
          <input
            type="text"
            placeholder="Città/Aeroporto"
            v-model="to"
          />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- TIPO VIAGGIO -->
      <div class="trip-type">
        <button
          :class="{ active: tripType === 'round' }"
          @click="tripType = 'round'"
        >
          ⇄ Andata e ritorno
        </button>

        <button
          :class="{ active: tripType === 'oneway' }"
          @click="tripType = 'oneway'"
        >
          → Andata
        </button>

        <button class="disabled">
          ⇶ Multidestinazione →
        </button>
      </div>

      <!-- DATE + CHECKBOX -->
      <div class="dates-row">
        <div class="dates">
          <div class="input-underline">
            <input
              :type="departureInputType"
              placeholder="Data Partenza"
              v-model="departureDate"
              @focus="departureInputType = 'date'"
              @blur="handleDepartureBlur"
            />
          </div>

          <div
            v-if="tripType === 'round'"
            class="input-underline"
          >
            <input
              :type="returnInputType"
              placeholder="Data Ritorno"
              v-model="returnDate"
              :min="departureDate"
              @focus="returnInputType = 'date'"
              @blur="handleReturnBlur"
            />
          </div>
        </div>

        <label class="flexible">
          <input type="checkbox" v-model="flexibleDates" />
          {{ flexibleText }}
        </label>
      </div>

      <!-- PASSEGGERI -->
      <div class="passengers-wrapper">
        <div
          class="input-underline passengers-input"
          @click="togglePassengers"
        >
          <input
            type="text"
            readonly
            :value="passengersSummary"
            placeholder="Passeggeri"
          />
        </div>

        <div v-if="showPassengers" class="passengers-panel">
          <div class="panel-header">Who is flying?</div>

          <div
            class="counter"
            v-for="p in passengerTypes"
            :key="p.key"
          >
            <span>{{ p.label }}</span>
            <div class="controls">
              <button @click="decrease(p.key)">−</button>
              <span>{{ passengers[p.key] }}</span>
              <button @click="increase(p.key)">+</button>
            </div>
          </div>

          <button class="ok-btn" @click="showPassengers = false">
            OK
          </button>
        </div>
      </div>

      <!-- CLASSE -->
      <div class="travel-class">
        <button
          v-for="c in classes"
          :key="c"
          :class="{ active: travelClass === c }"
          @click="travelClass = c"
        >
          {{ c }}
        </button>
      </div>

      <!-- FOOTER -->
      <div class="footer">
        <div class="promo">
          <div class="input-underline">
            <input
              type="text"
              placeholder="Codice promozionale"
              v-model="promoCode"
            />
            <span class="icon">%</span>
          </div>

          <a href="#" class="help-link">
            Procedura guidata e domande frequenti
          </a>
        </div>

        <button class="submit-btn">
          Cerca Voli
        </button>
      </div>

    </div>
  </div>
</template>

<script>
export default {
  name: "Form",

  data() {
    return {
      from: "",
      to: "",
      tripType: "round",

      departureDate: "",
      returnDate: "",
      departureInputType: "text",
      returnInputType: "text",

      flexibleDates: false,

      showPassengers: false,
      passengers: {
        adults: 1,
        children: 0,
        infants: 0,
      },

      travelClass: "Economy",
      promoCode: "",
    };
  },

  computed: {
    flexibleText() {
      return this.tripType === "oneway"
        ? "Date di viaggio flessibili (+ / - 7 giorni)"
        : "Date di viaggio flessibili (+ / - 3 giorni)";
    },

    passengersSummary() {
      const { adults, children, infants } = this.passengers;
      return `${adults} Adulti, ${children} Bambini, ${infants} Neonati`;
    },

    passengerTypes() {
      return [
        { key: "adults", label: "Adulti", min: 1, max: 4 },
        { key: "children", label: "Bambini", min: 0, max: 3 },
        { key: "infants", label: "Neonati", min: 0, max: 3 },
      ];
    },

    classes() {
      return ["Economy", "Business", "Prima"];
    },
  },

  watch: {
    departureDate(newVal) {
      if (this.returnDate && newVal > this.returnDate) {
        this.returnDate = newVal;
      }
    },
  },

  methods: {
    swapCities() {
      const temp = this.from;
      this.from = this.to;
      this.to = temp;
    },

    handleDepartureBlur() {
      if (!this.departureDate) {
        this.departureInputType = "text";
      }
    },

    handleReturnBlur() {
      if (!this.returnDate) {
        this.returnInputType = "text";
      }
    },

    togglePassengers() {
      this.showPassengers = !this.showPassengers;
    },

    increase(type) {
      const limits = this.passengerTypes.find(p => p.key === type);
      if (this.passengers[type] < limits.max) {
        this.passengers[type]++;
      }
    },

    decrease(type) {
      const limits = this.passengerTypes.find(p => p.key === type);
      if (this.passengers[type] > limits.min) {
        this.passengers[type]--;
      }
    },
  },
};
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #2b2b2b;
  display: flex;
  justify-content: center;
  align-items: center;
}

.card {
  background: #fff;
  padding: 3rem;
  min-width: 900px;
  max-width: 1000px;
  box-sizing: border-box;
}

.tabs {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
  list-style: none;
  padding: 0;
}

.tabs li {
  padding-bottom: 0.5rem;
}

.tabs .active {
  font-weight: bold;
  border-bottom: 2px solid #e3000f;
}

.tabs .disabled {
  color: #999;
}

.route-row,
.trip-type,
.travel-class {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.input-underline {
  position: relative;
  flex: 1;
}

.input-underline input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 0.5rem 1.5rem 0.5rem 0;
  font-size: 1rem;
  outline: none;
}

.input-underline .icon {
  position: absolute;
  right: 0;
  bottom: 0.5rem;
}

.swap-btn {
  border-radius: 50%;
  border: 1px solid #ccc;
  width: 40px;
  height: 40px;
  background: #fff;
  cursor: pointer;
}

.trip-type button,
.travel-class button {
  padding: 0.7rem 1.5rem;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
}

.trip-type .active,
.travel-class .active {
  background: #002f6c;
  color: #fff;
  border: none;
}

.trip-type .disabled {
  color: #aaa;
  cursor: not-allowed;
}

.dates-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 2rem;
}

.dates {
  display: flex;
  gap: 1rem;
  width: 60%;
}

.flexible {
  font-size: 0.9rem;
}

.passengers-wrapper {
  position: relative;
  width: 40%;
  margin-bottom: 2rem;
}

.passengers-panel {
  position: absolute;
  top: 100%;
  right: 0;
  background: #fff;
  border: 1px solid #ccc;
  width: 300px;
  z-index: 10;
}

.panel-header {
  background: #002f6c;
  color: #fff;
  padding: 0.8rem;
}

.counter {
  display: flex;
  justify-content: space-between;
  padding: 0.8rem;
}

.controls button {
  width: 30px;
}

.ok-btn {
  width: 100%;
  padding: 0.8rem;
}

.footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.promo {
  width: 40%;
}

.help-link {
  display: block;
  margin-top: 0.5rem;
  font-size: 0.85rem;
}

.submit-btn {
  background: #e3000f;
  color: #fff;
  padding: 1rem 2rem;
  border-radius: 6px;
  border: none;
  font-size: 1rem;
  cursor: pointer;
}
</style>
