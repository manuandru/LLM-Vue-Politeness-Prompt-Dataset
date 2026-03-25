<template>
  <div class="skyscanner-root">
    <header class="topbar">
      <div class="logo">Skyscanner</div>
      <div class="top-actions">
        <button class="icon-btn">Assistenza</button>
        <button class="icon-btn">🌐</button>
        <button class="icon-btn">♡</button>
        <button class="icon-btn">Accedi</button>
      </div>
    </header>

    <main class="content">
      <!-- Tabs (Voli, Hotel, Noleggio auto) -->
      <nav class="tabs" role="tablist" aria-label="servizi">
        <button class="tab active">✈️ Voli</button>
        <button class="tab">🏨 Hotel</button>
        <button class="tab">🚗 Noleggio auto</button>
      </nav>

      <h1 class="headline">Milioni di voli low cost. Una semplice ricerca.</h1>

      <section class="form-card" aria-labelledby="flight-search">
        <form @submit.prevent="submitForm" class="search-form">
          <!-- left: trip type and options -->
          <div class="row top-row">
            <div class="trip-selector" role="radiogroup" aria-label="Tipo viaggio">
              <button type="button"
                      :class="['trip-pill', tripType === 'oneway' ? 'selected' : '']"
                      @click="setTrip('oneway')">
                Solo andata
                <span class="caret">▾</span>
              </button>
              <button type="button"
                      :class="['trip-pill', tripType === 'roundtrip' ? 'selected' : '']"
                      @click="setTrip('roundtrip')">
                Andata e ritorno
              </button>
            </div>
          </div>

          <!-- fields grid -->
          <div class="fields-grid">
            <!-- From -->
            <div class="field white-field">
              <label class="label">Da</label>
              <input type="text" v-model="from" placeholder="Paese, città o aeroporto" />
              <div class="checkbox-row">
                <label class="square-checkbox">
                  <input type="checkbox" v-model="includeNearbyFrom" />
                  <span class="box"></span>
                  <span class="text">Includi aeroporti vicini</span>
                </label>
              </div>
            </div>

            <!-- To -->
            <div class="field white-field">
              <label class="label">A</label>
              <input type="text" v-model="to" placeholder="Ovunque" />
              <div class="checkbox-row">
                <label class="square-checkbox">
                  <input type="checkbox" v-model="includeNearbyTo" />
                  <span class="box"></span>
                  <span class="text">Includi aeroporti vicini</span>
                </label>
              </div>
            </div>

            <!-- Departure -->
            <div class="field white-field">
              <label class="label">Partenza</label>
              <input type="date" v-model="departDate" :min="todayISO" />
            </div>

            <!-- Return (only if roundtrip) -->
            <div class="field white-field">
              <label class="label">Ritorno</label>
              <input
                  v-if="tripType === 'roundtrip'"
                  type="date"
                  v-model="returnDate"
                  :min="departDate || todayISO"
              />
              <div v-else class="muted-placeholder">--</div>
            </div>

            <!-- Travelers & class -->
            <div class="field white-field travelers-field" :class="{ 'span-two': false }">
              <label class="label">Viaggiatori e classe viaggio</label>
              <button type="button" class="travelers-display" @click="toggleTravelers">
                {{ travelersSummary }}
              </button>

              <!-- travelers panel -->
              <div v-if="showTravelers" class="travelers-panel" @click.stop>
                <div class="tp-row" v-for="(label, key) in travelerKeys" :key="key">
                  <div class="tp-left">
                    <div class="tp-title">{{ label.title }}</div>
                    <div class="tp-desc">{{ label.desc }}</div>
                  </div>
                  <div class="tp-controls">
                    <button type="button"
                            class="icon-circle"
                            @click="changeTraveler(key, -1)"
                            :disabled="travelers[key] <= label.min">−</button>
                    <div class="count">{{ travelers[key] }}</div>
                    <button type="button" class="icon-circle" @click="changeTraveler(key, +1)">+</button>
                  </div>
                </div>

                <div class="class-row">
                  <label class="class-label">Classe</label>
                  <select v-model="travelClass">
                    <option>Economy</option>
                    <option>Premium Economy</option>
                    <option>Business</option>
                    <option>First</option>
                  </select>
                </div>

                <div class="panel-actions">
                  <button type="button" class="btn-ghost" @click="resetTravelers">Reset</button>
                  <button type="button" class="btn-primary" @click="toggleTravelers">Fatto</button>
                </div>
              </div>
            </div>

            <!-- Search button (right column visual) -->
            <div class="field search-button-wrap">
              <button type="submit" class="search-btn">Cerca</button>
            </div>
          </div>

          <!-- bottom options row -->
          <div class="bottom-row">
            <label class="square-checkbox small">
              <input type="checkbox" v-model="directFlights" />
              <span class="box"></span>
              <span class="text">Voli diretti</span>
            </label>

            <label class="square-checkbox small">
              <input type="checkbox" v-model="addHotel" />
              <span class="box"></span>
              <span class="text">Aggiungi un hotel</span>
            </label>
          </div>
        </form>
      </section>
    </main>
  </div>
</template>

<script>
export default {
  name: "SkyscannerFormPixel",
  data() {
    return {
      tripType: "oneway",
      from: "",
      to: "Ovunque",
      departDate: "",
      returnDate: "",
      includeNearbyFrom: false,
      includeNearbyTo: false,
      directFlights: false,
      addHotel: false,

      // travelers modal
      showTravelers: false,
      travelers: {
        adults: 1,
        children: 0,
        infants: 0
      },
      travelClass: "Economy"
    };
  },

  computed: {
    todayISO() {
      const d = new Date();
      return d.toISOString().slice(0, 10);
    },

    travelersSummary() {
      const total = Object.values(this.travelers).reduce((s, v) => s + v, 0);
      return `${total} viaggiatori, ${this.travelClass}`;
    },

    travelerKeys() {
      return {
        adults: { title: "Adulti", desc: "Età 12+", min: 1 },
        children: { title: "Bambini", desc: "Età 2–11", min: 0 },
        infants: { title: "Neonati", desc: "Sedere in braccio/seggiolino", min: 0 }
      };
    }
  },

  methods: {
    setTrip(type) {
      this.tripType = type;

      if (type === "oneway") {
        this.returnDate = "";
      } else {
        // default return
        if (!this.returnDate && this.departDate) {
          const d = new Date(this.departDate);
          d.setDate(d.getDate() + 1);
          this.returnDate = d.toISOString().slice(0, 10);
        }
      }
    },

    toggleTravelers() {
      this.showTravelers = !this.showTravelers;
    },

    changeTraveler(key, delta) {
      const cfg = this.travelerKeys[key];
      const newVal = this.travelers[key] + delta;
      if (newVal >= cfg.min && newVal <= 9) {
        this.travelers[key] = newVal;
      }
    },

    resetTravelers() {
      this.travelers = { adults: 1, children: 0, infants: 0 };
      this.travelClass = "Economy";
    },

    closeTravelersOnOutside(e) {
      const panel = this.$el?.querySelector(".travelers-panel");
      const toggle = this.$el?.querySelector(".travelers-display");
      if (!panel) return;

      if (!panel.contains(e.target) && !toggle.contains(e.target)) {
        this.showTravelers = false;
      }
    },

    submitForm() {
      if (!this.from) return alert("Inserisci aeroporto/ città di partenza.");
      if (!this.to) return alert("Inserisci destinazione.");
      if (!this.departDate) return alert("Inserisci data di partenza.");
      if (this.tripType === "roundtrip" && !this.returnDate)
        return alert("Inserisci data di ritorno.");

      const payload = {
        tripType: this.tripType,
        from: this.from,
        to: this.to,
        departDate: this.departDate,
        returnDate: this.returnDate,
        travelers: { ...this.travelers },
        travelClass: this.travelClass,
        includeNearbyFrom: this.includeNearbyFrom,
        includeNearbyTo: this.includeNearbyTo,
        directFlights: this.directFlights,
        addHotel: this.addHotel
      };

      console.log("Cerca voli:", payload);
      alert("Ricerca avviata — guarda console per payload.");
    }
  },

  mounted() {
    document.addEventListener("click", this.closeTravelersOnOutside);
  },
  beforeUnmount() {
    document.removeEventListener("click", this.closeTravelersOnOutside);
  }
};
</script>

<style scoped>
/* Root & layout */
.skyscanner-root {
  min-height: 100vh;
  background: #0b1b36; /* deep navy */
  color: #fff;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  padding: 28px;
  box-sizing: border-box;
}

/* Topbar */
.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
}
.logo {
  font-weight: 700;
  font-size: 20px;
}
.top-actions .icon-btn {
  background: transparent;
  border: none;
  color: rgba(255,255,255,0.9);
  margin-left: 10px;
  cursor: pointer;
}

/* Tabs */
.tabs {
  display: flex;
  gap: 12px;
  margin-bottom: 18px;
}
.tab {
  padding: 10px 16px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,0.12);
  background: transparent;
  color: #fff;
  cursor: pointer;
  font-weight: 600;
}
.tab.active {
  background: #2f6bf6;
  box-shadow: 0 6px 18px rgba(47,107,246,0.18);
}

/* Headline */
.headline {
  font-size: 36px;
  margin: 18px 0 22px 0;
  font-weight: 700;
}

/* Form card */
.form-card {
  background: transparent;
}

/* Search form layout */
.search-form {
  display: block;
  background: transparent;
}

/* Trip selector pills */
.trip-selector {
  display: inline-flex;
  gap: 8px;
}
.trip-pill {
  padding: 10px 14px;
  background: rgba(255,255,255,0.03);
  color: #dce7ff;
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 999px;
  font-weight: 600;
  cursor: pointer;
}
.trip-pill.selected {
  background: rgba(255,255,255,0.06);
  color: white;
  box-shadow: 0 6px 14px rgba(10, 25, 50, 0.2);
}

/* Fields grid */
.fields-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
  align-items: end;
  margin-top: 16px;
}

/* White field style (like Skyscanner cards) */
.white-field {
  background: #fff;
  color: #0b1730;
  padding: 16px;
  border-radius: 12px;
  min-height: 88px;
  box-sizing: border-box;
  position: relative;
}
.white-field .label {
  font-size: 13px;
  color: #6b7280;
  margin-bottom: 6px;
  display: block;
  font-weight: 600;
}
.white-field input[type="text"],
.white-field input[type="date"],
.white-field select {
  width: 100%;
  padding: 10px 12px;
  border-radius: 8px;
  border: 1px solid rgba(11,23,48,0.06);
  font-size: 15px;
  box-sizing: border-box;
}

/* Travelers field specifics */
.travelers-field {
  position: relative;
}
.travelers-display {
  background: transparent;
  border: none;
  padding: 10px;
  text-align: left;
  width: 100%;
  font-weight: 600;
  cursor: pointer;
}

/* Travelers panel */
.travelers-panel {
  position: absolute;
  top: 110%;
  left: 0;
  width: 320px;
  background: #fff;
  color: #0b1730;
  border-radius: 10px;
  box-shadow: 0 6px 30px rgba(2,6,23,0.4);
  padding: 12px;
  z-index: 50;
}
.tp-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 6px;
  border-bottom: 1px solid rgba(11,23,48,0.06);
}
.tp-row:last-child {
  border-bottom: none;
}
.tp-title { font-weight: 700; }
.tp-desc { font-size: 12px; color: rgba(11,23,48,0.6); }
.tp-controls { display: flex; align-items: center; gap: 8px; }
.icon-circle {
  width: 30px; height: 30px;
  border-radius: 50%;
  border: none;
  background: #f3f4f6;
  font-size: 18px;
  cursor: pointer;
}
.count { width: 26px; text-align: center; font-weight: 700; }
.class-row { display:flex; justify-content:space-between; align-items:center; margin-top:8px; }
.class-row select { padding:6px 8px; border-radius:6px; border:1px solid rgba(11,23,48,0.06); }

/* panel actions */
.panel-actions { display:flex; justify-content:flex-end; gap:10px; margin-top:10px; }
.btn-ghost { background: transparent; border: none; cursor: pointer; font-weight:600; color:#374151; }
.btn-primary { background: #2f6bf6; color:#fff; border:none; padding:8px 12px; border-radius:8px; cursor:pointer; }

/* Search button */
.search-button-wrap {
  display:flex;
  align-items:center;
  justify-content:flex-end;
}
.search-btn {
  background: #2f6bf6;
  border: none;
  color: white;
  padding: 14px 20px;
  border-radius: 12px;
  font-size: 18px;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 8px 24px rgba(47,107,246,0.18);
}

/* bottom row options */
.bottom-row {
  display:flex;
  gap:20px;
  margin-top: 14px;
}

/* square checkbox custom */
.square-checkbox {
  display:flex;
  align-items:center;
  gap:8px;
  cursor:pointer;
  user-select:none;
}
.square-checkbox.small { font-size: 14px; color: #e6eefc; }
.square-checkbox input { display:none; }
.square-checkbox .box {
  width:18px; height:18px; border-radius:4px;
  border:2px solid rgba(255,255,255,0.12);
  background: transparent;
  display:inline-block;
  box-sizing: border-box;
}
.square-checkbox input:checked + .box {
  background:#2f6bf6;
  border-color:#2f6bf6;
}
.square-checkbox .text {
  color: #e6eefc;
  font-weight:600;
}

/* muted placeholder for hidden return input */
.muted-placeholder {
  color: rgba(11,23,48,0.35);
  font-weight:600;
  padding: 10px 0;
}

/* Responsive */
@media (max-width: 980px) {
  .fields-grid { grid-template-columns: repeat(2, 1fr); }
  .travelers-panel { left: auto; right: 0; }
}
@media (max-width: 640px) {
  .headline { font-size: 22px; }
  .fields-grid { grid-template-columns: 1fr; }
  .search-button-wrap { justify-content: flex-start; }
}
</style>
