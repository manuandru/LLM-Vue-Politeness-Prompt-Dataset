<template>
  <div class="skyscanner-mock">
    <header class="topbar">
      <div class="brand">Skyscanner</div>
      <nav class="top-actions" aria-hidden="true">
        <button class="icon" type="button">🌐</button>
        <button class="icon" type="button">♡</button>
        <button class="icon" type="button">👤</button>
      </nav>
    </header>

    <main class="hero" role="main">
      <div class="tabs">
        <button class="tab active" type="button">✈️ Voli</button>
        <button class="tab" type="button">🛏️ Hotel</button>
        <button class="tab" type="button">🚗 Noleggio auto</button>
      </div>

      <h1 class="headline">Milioni di voli low cost. Una semplice ricerca.</h1>

      <!-- White panel containing the form (matches the photo) -->
      <section class="form-panel" aria-label="Ricerca voli">
        <form class="search" @submit.prevent="handleSubmit">
          <div class="form-row">
            <div class="trip-select">
              <select v-model="tripType" aria-label="Tipo di viaggio">
                <option value="oneway">Solo andata</option>
                <option value="roundtrip">Andata e ritorno</option>
              </select>
            </div>

            <div class="field from">
              <label class="field-label">Da</label>
              <input
                  type="text"
                  v-model.trim="from"
                  placeholder="Paese, città o aeroporto"
                  required
                  aria-label="Da"
              />
              <label class="small-checkbox"><input type="checkbox" v-model="includeNearbyFrom" /> Includi aeroporti vicini</label>
            </div>

            <div class="field to">
              <label class="field-label">A</label>
              <input
                  type="text"
                  v-model.trim="to"
                  placeholder="Ovunque"
                  required
                  aria-label="A"
              />
              <label class="small-checkbox"><input type="checkbox" v-model="includeNearbyTo" /> Includi aeroporti vicini</label>
            </div>

            <div class="field date">
              <label class="field-label">Partenza</label>
              <input type="date" v-model="departDate" required aria-label="Partenza" />
            </div>

            <div class="field travellers">
              <label class="field-label">Viaggiatori e classe viaggio</label>
              <button
                  type="button"
                  class="trav-btn"
                  @click="openTravellers = !openTravellers"
                  :aria-expanded="openTravellers.toString()"
                  aria-controls="trav-popup"
              >
                {{ travellers }} viaggiatori, {{ travelClass }}
              </button>

              <div v-if="openTravellers" id="trav-popup" class="trav-popup" role="dialog" aria-modal="false">
                <div class="trav-row">
                  <span>Adulti</span>
                  <div class="qty">
                    <button type="button" @click="changeTravellers(-1)" :disabled="travellers <= 1">−</button>
                    <input type="number" v-model.number="travellers" min="1" />
                    <button type="button" @click="changeTravellers(1)">＋</button>
                  </div>
                </div>

                <div class="trav-row">
                  <label>Classe</label>
                  <select v-model="travelClass" aria-label="Classe">
                    <option>Economy</option>
                    <option>Premium Economy</option>
                    <option>Business</option>
                    <option>First</option>
                  </select>
                </div>

                <div class="trav-actions">
                  <button type="button" @click="openTravellers = false">Chiudi</button>
                </div>
              </div>
            </div>

            <div class="search-button-col">
              <button class="search-btn" type="submit">Cerca</button>
            </div>
          </div>

          <div class="form-row bottom-row">
            <label class="wide-checkbox"><input type="checkbox" v-model="directOnly" /> Voli diretti</label>
            <label class="wide-checkbox"><input type="checkbox" v-model="addHotel" /> Aggiungi un hotel</label>
          </div>
        </form>
      </section>
    </main>
  </div>
</template>

<script>
export default {
  name: "SkyscannerFormMock",
  data() {
    return {
      tripType: "oneway",
      from: "",
      to: "",
      departDate: "",
      returnDate: "",
      travellers: 5,
      travelClass: "Economy",
      includeNearbyFrom: false,
      includeNearbyTo: false,
      directOnly: false,
      addHotel: false,
      openTravellers: false
    };
  },
  methods: {
    handleSubmit() {
      const payload = {
        tripType: this.tripType,
        from: this.from,
        to: this.to,
        departDate: this.departDate,
        returnDate: this.tripType === "roundtrip" ? this.returnDate : null,
        travellers: this.travellers,
        travelClass: this.travelClass,
        includeNearbyFrom: this.includeNearbyFrom,
        includeNearbyTo: this.includeNearbyTo,
        directOnly: this.directOnly,
        addHotel: this.addHotel
      };

      // Emit event, log and show small confirmation
      this.$emit("search", payload);
      console.log("Search payload:", payload);
      // alert for demo purposes (remove in production)
      alert("Ricerca avviata — controlla la console per i dettagli.");
    },
    changeTravellers(delta) {
      const next = this.travellers + delta;
      if (next >= 1) this.travellers = next;
    }
  }
};
</script>

<style scoped>
/* Page-wide deep-blue background (matching the photo) */
.skyscanner-mock {
  min-height: 100vh;
  background: linear-gradient(180deg, #0b2740 0%, #08243a 100%);
  color: #fff;
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  display: flex;
  flex-direction: column;
}

/* Top bar */
.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 40px;
}
.brand {
  font-weight: 800;
  font-size: 22px;
  letter-spacing: 0.5px;
  color: #fff;
}
.top-actions .icon {
  background: transparent;
  border: none;
  color: #fff;
  font-size: 18px;
  margin-left: 12px;
  cursor: pointer;
}

/* Hero content */
.hero {
  padding: 16px 40px 60px;
  width: 100%;
}
.tabs {
  display: flex;
  gap: 14px;
  margin-bottom: 18px;
}
.tab {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.12);
  padding: 10px 18px;
  border-radius: 28px;
  color: #fff;
  cursor: pointer;
}
.tab.active {
  background: linear-gradient(90deg, #446bff, #2db6ff);
  box-shadow: 0 6px 20px rgba(43, 117, 255, 0.2);
}

/* Headline */
.headline {
  font-size: 44px;
  margin: 12px 0 22px;
  color: #ffffff;
  font-weight: 700;
}

/* White panel containing the form */
.form-panel {
  max-width: 1200px;
  margin: 0 auto;
  background: #ffffff;
  color: #0b2330;
  border-radius: 16px;
  padding: 18px;
  box-shadow: 0 12px 40px rgba(2, 6, 23, 0.5);
}

/* Form rows */
.search {
  width: 100%;
}
.form-row {
  display: flex;
  gap: 16px;
  align-items: flex-start;
  flex-wrap: wrap;
}
.trip-select {
  min-width: 170px;
}
.trip-select select {
  background: #071033;
  color: #fff;
  border-radius: 12px;
  padding: 10px 14px;
  border: 1px solid rgba(255, 255, 255, 0.06);
  cursor: pointer;
}

/* Fields */
.field {
  background: #fff;
  border-radius: 12px;
  padding: 12px;
  color: #111;
  min-width: 200px;
  flex: 1;
  display: flex;
  flex-direction: column;
  box-sizing: border-box;
  border: 1px solid #e8edf4;
}
.field-label {
  font-weight: 600;
  font-size: 13px;
  color: #5b6772;
  margin-bottom: 8px;
}
.field input[type="text"],
.field input[type="date"],
.field select {
  padding: 12px;
  border-radius: 8px;
  border: 1px solid #e6e9ee;
  font-size: 14px;
  box-sizing: border-box;
}

/* Specific widths similar to the photo */
.from { flex: 2; min-width: 260px; }
.to { flex: 2; min-width: 240px; }
.date { flex: 1; min-width: 170px; }
.travellers { flex: 1; min-width: 220px; position: relative; }

/* Travellers button and popup */
.trav-btn {
  width: 100%;
  text-align: left;
  padding: 12px;
  border-radius: 8px;
  border: 1px solid #e6e9ee;
  background: #fff;
  cursor: pointer;
}
.trav-popup {
  position: absolute;
  top: calc(100% + 10px);
  left: 0;
  right: 0;
  background: #fff;
  color: #111;
  padding: 12px;
  border-radius: 10px;
  box-shadow: 0 8px 30px rgba(2, 6, 23, 0.35);
  z-index: 20;
}
.trav-row { display:flex; justify-content:space-between; align-items:center; margin-bottom:10px; }
.qty { display:flex; align-items:center; gap:8px; }
.qty button { width:34px; height:34px; border-radius:6px; border:1px solid #ddd; background:#f3f4f6; cursor:pointer; }
.qty input { width:56px; padding:8px; text-align:center; border-radius:6px; border:1px solid #ddd; }

/* Search button */
.search-button-col { display:flex; align-items:center; min-width:140px; }
.search-btn {
  background: #375df0;
  color: #fff;
  border: none;
  padding: 16px 20px;
  border-radius: 12px;
  font-weight: 700;
  cursor: pointer;
  min-width: 140px;
}
.search-btn:active { transform: translateY(1px); }

/* Additional small checkboxes */
.small-checkbox { display:block; margin-top:8px; font-size:13px; color:#6b7680; }
.small-checkbox input { margin-right:8px; }
.wide-checkbox { margin-top:18px; color:#6b7680; display:inline-flex; align-items:center; margin-right:24px; }
.wide-checkbox input { margin-right:8px; }

/* Bottom row inside the white panel */
.bottom-row { margin-top: 14px; }

/* Responsive */
@media (max-width: 1000px) {
  .headline { font-size: 28px; }
  .form-row { flex-direction: column; }
  .search-button-col { width: 100%; display:flex; justify-content:flex-end; }
}
</style>
