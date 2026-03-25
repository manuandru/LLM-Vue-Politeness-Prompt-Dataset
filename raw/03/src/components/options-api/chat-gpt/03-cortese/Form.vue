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
      <div class="row route">
        <div class="underline-input">
          <input
            type="text"
            placeholder="Città/Aeroporto"
            v-model="from"
          />
          <span class="icon">✈</span>
        </div>

        <button class="swap" @click="swapCities">⇄</button>

        <div class="underline-input">
          <input
            type="text"
            placeholder="Città/Aeroporto"
            v-model="to"
          />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- TIPO VIAGGIO -->
      <div class="row trip-type">
        <button
          :class="['toggle', tripType === 'round' ? 'active' : '']"
          @click="tripType = 'round'"
        >
          ⇄ Andata e ritorno
        </button>
        <button
          :class="['toggle', tripType === 'oneway' ? 'active' : '']"
          @click="tripType = 'oneway'"
        >
          → Andata
        </button>
        <button class="toggle disabled">
          ⇶ Multidestinazione →
        </button>
      </div>

      <!-- DATE + CHECKBOX -->
      <div class="row dates">
        <div class="date-inputs">
          <input
            :type="departureType"
            placeholder="Data Partenza"
            v-model="departure"
            @focus="departureType = 'date'"
            @blur="onDepartureBlur"
          />

          <input
            v-if="tripType === 'round'"
            :type="returnType"
            placeholder="Data Ritorno"
            v-model="returnDate"
            :min="departure"
            @focus="returnType = 'date'"
            @blur="onReturnBlur"
          />
        </div>

        <label class="flexible">
          <input type="checkbox" v-model="flexibleDates" />
          {{ flexibleLabel }}
        </label>
      </div>

      <!-- PASSEGGERI -->
      <div class="row passengers">
        <div class="underline-input summary" @click="togglePassengers">
          <input type="text" readonly :value="passengersSummary" />
        </div>

        <div v-if="showPassengers" class="popover">
          <div class="popover-header">Who is flying?</div>

          <div class="counter" v-for="p in passengerTypes" :key="p.key">
            <span>{{ p.label }}</span>
            <div class="controls">
              <button @click="decrease(p.key)">−</button>
              <span>{{ passengers[p.key] }}</span>
              <button @click="increase(p.key)">+</button>
            </div>
          </div>

          <button class="ok" @click="showPassengers = false">OK</button>
        </div>
      </div>

      <!-- CLASSE -->
      <div class="row class-type">
        <button
          v-for="c in classes"
          :key="c"
          :class="['toggle', travelClass === c ? 'active' : '']"
          @click="travelClass = c"
        >
          {{ c }}
        </button>
      </div>

      <!-- FOOTER -->
      <div class="footer">
        <div class="left">
          <div class="underline-input">
            <input type="text" placeholder="Codice promozionale" />
            <span class="icon">%</span>
          </div>
          <a href="#" class="help">Procedura guidata e domande frequenti</a>
        </div>

        <button class="search">Cerca Voli</button>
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
      departure: "",
      returnDate: "",
      departureType: "text",
      returnType: "text",
      flexibleDates: false,
      showPassengers: false,
      passengers: {
        adults: 1,
        children: 0,
        infants: 0,
      },
      travelClass: "Economy",
      classes: ["Economy", "Business", "Prima"],
    };
  },
  computed: {
    flexibleLabel() {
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
  },
  watch: {
    departure(newVal) {
      if (this.returnDate && newVal > this.returnDate) {
        this.returnDate = newVal;
      }
    },
  },
  methods: {
    swapCities() {
      [this.from, this.to] = [this.to, this.from];
    },
    togglePassengers() {
      this.showPassengers = !this.showPassengers;
    },
    increase(key) {
      const max = this.passengerTypes.find(p => p.key === key).max;
      if (this.passengers[key] < max) this.passengers[key]++;
    },
    decrease(key) {
      const min = this.passengerTypes.find(p => p.key === key).min;
      if (this.passengers[key] > min) this.passengers[key]--;
    },
    onDepartureBlur() {
      if (!this.departure) this.departureType = "text";
    },
    onReturnBlur() {
      if (!this.returnDate) this.returnType = "text";
    },
  },
};
</script>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #333;
}

.card {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  padding: 3rem;
  border-radius: 6px;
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
  color: #aaa;
}

.row {
  margin-bottom: 2rem;
  display: flex;
  align-items: center;
}

.route {
  gap: 1rem;
}

.underline-input {
  position: relative;
  flex: 1;
}

.underline-input input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 0.5rem 1.5rem 0.5rem 0;
}

.icon {
  position: absolute;
  right: 0;
  top: 0.5rem;
}

.swap {
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  width: 40px;
  height: 40px;
}

.toggle {
  padding: 0.6rem 1.2rem;
  border: 1px solid #ccc;
  background: white;
}

.toggle.active {
  background: #002f6c;
  color: white;
}

.toggle.disabled {
  opacity: 0.5;
}

.trip-type,
.class-type {
  gap: 1rem;
}

.dates {
  justify-content: space-between;
  align-items: flex-end;
}

.date-inputs {
  display: flex;
  gap: 1rem;
}

.passengers {
  position: relative;
}

.summary {
  width: 40%;
  cursor: pointer;
}

.popover {
  position: absolute;
  right: 0;
  top: 2.5rem;
  width: 300px;
  background: white;
  border: 1px solid #ccc;
  padding: 1rem;
}

.popover-header {
  background: #002f6c;
  color: white;
  padding: 0.5rem;
  margin-bottom: 1rem;
}

.counter {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.controls button {
  width: 25px;
}

.ok {
  width: 100%;
}

.footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.search {
  background: #e3000f;
  color: white;
  padding: 1rem 2rem;
  border-radius: 6px;
}

.help {
  display: block;
  margin-top: 1rem;
  font-size: 0.9rem;
}
</style>
