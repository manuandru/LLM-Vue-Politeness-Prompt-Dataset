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
      <div class="route">
        <div class="input-underline">
          <input type="text" v-model="from" placeholder="Città/Aeroporto" />
          <span class="icon">✈</span>
        </div>

        <button class="swap" @click="swapRoute">⇄</button>

        <div class="input-underline">
          <input type="text" v-model="to" placeholder="Città/Aeroporto" />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- TIPO VIAGGIO -->
      <div class="trip-type">
        <button
          :class="tripClass('roundtrip')"
          @click="setTripType('roundtrip')"
        >⇄ Andata e ritorno</button>

        <button
          :class="tripClass('oneway')"
          @click="setTripType('oneway')"
        >→ Andata</button>

        <button class="disabled">⇶ Multidestinazione →</button>
      </div>

      <!-- DATE + CHECKBOX -->
      <div class="dates-row">
        <div class="dates">
          <input
            :type="departType"
            placeholder="Data Partenza"
            v-model="departureDate"
            @focus="departType = 'date'"
            @blur="handleDepartBlur"
          />

          <input
            v-if="tripType === 'roundtrip'"
            :type="returnType"
            placeholder="Data Ritorno"
            v-model="returnDate"
            :min="departureDate"
            @focus="returnType = 'date'"
            @blur="handleReturnBlur"
          />
        </div>

        <label class="flexible">
          <input type="checkbox" v-model="flexibleDates" />
          Date di viaggio flessibili {{ flexibleLabel }}
        </label>
      </div>

      <!-- PASSEGGERI -->
      <div class="passengers-wrapper">
        <div class="input-underline passengers-input" @click="togglePassengers">
          <input type="text" :value="passengerSummary" readonly />
          <span class="icon">👤</span>
        </div>

        <div v-if="showPassengers" class="passengers-overlay">
          <div class="overlay-header">Who is flying?</div>

          <div class="row" v-for="p in passengerTypes" :key="p.key">
            <span>{{ p.label }}</span>
            <div class="counter">
              <button @click="decrease(p.key)">-</button>
              <span>{{ passengers[p.key] }}</span>
              <button @click="increase(p.key)">+</button>
            </div>
          </div>

          <button class="ok" @click="togglePassengers">OK</button>
        </div>
      </div>

      <!-- CLASSE -->
      <div class="class-type">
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
        <div class="footer-left">
          <div class="input-underline">
            <input type="text" placeholder="Codice promozionale" />
            <span class="icon">%</span>
          </div>
          <a href="#">Procedura guidata e domande frequenti</a>
        </div>

        <button class="submit">Cerca Voli</button>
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
      tripType: "roundtrip",

      departureDate: "",
      returnDate: "",
      departType: "text",
      returnType: "text",
      flexibleDates: false,

      showPassengers: false,
      passengers: {
        adults: 1,
        children: 0,
        infants: 0
      },

      travelClass: "Economy",

      classes: ["Economy", "Business", "Prima"],

      passengerTypes: [
        { key: "adults", label: "Adulti", max: 4, min: 1 },
        { key: "children", label: "Bambini", max: 3, min: 0 },
        { key: "infants", label: "Neonati", max: 3, min: 0 }
      ]
    };
  },

  computed: {
    flexibleLabel() {
      return this.tripType === "oneway"
        ? "(+ / - 7 giorni)"
        : "(+ / - 3 giorni)";
    },

    passengerSummary() {
      return `${this.passengers.adults} Adulti, ${this.passengers.children} Bambini, ${this.passengers.infants} Neonati`;
    }
  },

  watch: {
    departureDate(newVal) {
      if (this.returnDate && newVal > this.returnDate) {
        this.returnDate = newVal;
      }
    }
  },

  methods: {
    swapRoute() {
      const temp = this.from;
      this.from = this.to;
      this.to = temp;
    },

    setTripType(type) {
      this.tripType = type;
      if (type === "oneway") {
        this.returnDate = "";
      }
    },

    handleDepartBlur() {
      if (!this.departureDate) this.departType = "text";
    },

    handleReturnBlur() {
      if (!this.returnDate) this.returnType = "text";
    },

    togglePassengers() {
      this.showPassengers = !this.showPassengers;
    },

    increase(key) {
      const rule = this.passengerTypes.find(p => p.key === key);
      if (this.passengers[key] < rule.max) {
        this.passengers[key]++;
      }
    },

    decrease(key) {
      const rule = this.passengerTypes.find(p => p.key === key);
      if (this.passengers[key] > rule.min) {
        this.passengers[key]--;
      }
    },

    tripClass(type) {
      return {
        active: this.tripType === type
      };
    }
  }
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
  min-width: 900px;
  max-width: 1000px;
  padding: 3rem;
}

.tabs {
  display: flex;
  gap: 2rem;
  list-style: none;
  padding: 0;
  margin-bottom: 2rem;
}

.tabs li {
  padding-bottom: 0.5rem;
}

.tabs .active {
  font-weight: bold;
  border-bottom: 2px solid red;
}

.tabs .disabled {
  color: #aaa;
}

.route {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.input-underline {
  position: relative;
  flex: 1;
}

.input-underline input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #999;
  padding: 0.5rem 2rem 0.5rem 0;
}

.icon {
  position: absolute;
  right: 0;
  bottom: 0.5rem;
}

.swap {
  border-radius: 50%;
  border: 1px solid #999;
  background: #fff;
  padding: 0.5rem;
}

.trip-type,
.class-type {
  display: flex;
  gap: 1rem;
  margin: 2rem 0;
}

.trip-type button,
.class-type button {
  padding: 0.7rem 1.5rem;
  border: 1px solid #ccc;
  background: #fff;
}

.trip-type .active,
.class-type .active {
  background: #002f6c;
  color: #fff;
  border: none;
}

.trip-type .disabled {
  opacity: 0.5;
}

.dates-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.dates {
  display: flex;
  gap: 1rem;
}

.passengers-wrapper {
  position: relative;
  margin: 2rem 0;
}

.passengers-input {
  width: 40%;
}

.passengers-overlay {
  position: absolute;
  right: 0;
  top: 2.5rem;
  width: 300px;
  background: #fff;
  border: 1px solid #ccc;
}

.overlay-header {
  background: #002f6c;
  color: #fff;
  padding: 0.7rem;
}

.row {
  display: flex;
  justify-content: space-between;
  padding: 0.5rem 1rem;
}

.counter button {
  margin: 0 0.5rem;
}

.ok {
  width: 100%;
  padding: 0.7rem;
}

.footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: 3rem;
}

.footer-left {
  width: 40%;
}

.submit {
  background: #e3000f;
  color: #fff;
  padding: 1rem 2rem;
  border-radius: 6px;
  border: none;
}
</style>
