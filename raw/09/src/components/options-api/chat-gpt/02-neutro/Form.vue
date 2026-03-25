<template>
  <section class="skyscanner-form">
    <h1 class="visually-hidden">Ricerca voli</h1>

    <!-- Form -->
    <form class="form" @submit.prevent="onSearch" novalidate>
      <!-- Tipo viaggio -->
      <div class="trip-type">
        <label v-for="opt in tripOptions" :key="opt.value" :class="{ active: form.tripType === opt.value }">
          <input type="radio" name="tripType" :value="opt.value" v-model="form.tripType" @change="onTripTypeChange" />
          {{ opt.label }}
        </label>
      </div>

      <!-- Griglia campi -->
      <div class="grid">
        <!-- From -->
        <div class="field big">
          <label>Da</label>
          <input type="text" v-model="form.from" placeholder="Paese, città o aeroporto" />
          <label><input type="checkbox" v-model="form.includeNearbyFrom" /> Includi aeroporti vicini</label>
        </div>

        <!-- To -->
        <div class="field big">
          <label>A</label>
          <input type="text" v-model="form.to" placeholder="Ovunque" />
          <label><input type="checkbox" v-model="form.includeNearbyTo" /> Includi aeroporti vicini</label>
        </div>

        <!-- Partenza -->
        <div class="field">
          <label>Partenza</label>
          <input type="date" v-model="form.departDate" :min="minDate" />
        </div>

        <!-- Ritorno -->
        <div class="field">
          <label>Ritorno</label>
          <input type="date" v-model="form.returnDate" :min="form.departDate || minDate" :disabled="form.tripType==='oneway'" />
        </div>

        <!-- Viaggiatori -->
        <div class="field">
          <label>Viaggiatori e classe viaggio</label>
          <button type="button" class="traveler-btn" @click="travelersOpen = !travelersOpen">
            {{ travelersSummary }}
          </button>

          <div v-if="travelersOpen" class="travelers-pop">
            <div v-for="t in travelerTypes" :key="t.key" class="trav-row">
              <div>
                <div>{{ t.label }}</div>
                <div class="sub">{{ t.desc }}</div>
              </div>
              <div class="controls">
                <button type="button" @click="decrement(t.key)" :disabled="form.travelers[t.key]<=t.min">−</button>
                <span>{{ form.travelers[t.key] }}</span>
                <button type="button" @click="increment(t.key)">+</button>
              </div>
            </div>

            <label>Classe
              <select v-model="form.cabin">
                <option v-for="c in cabins" :key="c">{{ c }}</option>
              </select>
            </label>

            <button type="button" @click="travelersOpen=false" class="apply-btn">Applica</button>
          </div>
        </div>

        <!-- Cerca -->
        <div class="field search-col">
          <button type="submit" class="search-btn">Cerca</button>
        </div>
      </div>

      <!-- Opzioni -->
      <div class="options">
        <label><input type="checkbox" v-model="form.directOnly" /> Voli diretti</label>
        <label><input type="checkbox" v-model="form.addHotel" /> Aggiungi un hotel</label>
      </div>

      <!-- Status -->
      <div class="status">
        <p v-if="error" class="error">{{ error }}</p>
        <p v-if="lastSearch" class="muted">Ultima ricerca: {{ lastSearchSummary }}</p>
      </div>
    </form>
  </section>
</template>

<script>
export default {
  name: "SkyscannerForm",
  data() {
    return {
      form: {
        tripType: "oneway",
        from: "",
        to: "Ovunque",
        includeNearbyFrom: false,
        includeNearbyTo: false,
        departDate: "",
        returnDate: "",
        travelers: { adults: 1, teens: 0, children: 0 },
        cabin: "Economy",
        directOnly: false,
        addHotel: false,
      },
      travelersOpen: false,
      error: "",
      lastSearch: null,
      travelerTypes: [
        { key: "adults", label: "Adulti", desc: "16+", min: 1 },
        { key: "teens", label: "Ragazzi", desc: "12–15", min: 0 },
        { key: "children", label: "Bambini", desc: "0–11", min: 0 },
      ],
      cabins: ["Economy", "Premium Economy", "Business", "First"],
    };
  },
  computed: {
    tripOptions() {
      return [
        { value: "oneway", label: "Solo andata" },
        { value: "roundtrip", label: "Andata e ritorno" },
        { value: "multicity", label: "Multi-tratta" },
      ];
    },
    minDate() {
      const d = new Date();
      return d.toISOString().split("T")[0];
    },
    travelersSummary() {
      const t = this.form.travelers;
      const total = t.adults + t.teens + t.children;
      return `${total} viaggiatori, ${this.form.cabin}`;
    },
    lastSearchSummary() {
      if (!this.lastSearch) return "";
      const s = this.lastSearch;
      return `${s.tripType} • ${s.from} → ${s.to} • ${s.departDate} ${s.returnDate ? "→ "+s.returnDate : ""} • ${s.travelers.adults+s.travelers.teens+s.travelers.children} pax • ${s.cabin}`;
    },
  },
  methods: {
    onTripTypeChange() {
      if (this.form.tripType === "oneway") this.form.returnDate = "";
    },
    increment(key) {
      const total = this.form.travelers.adults + this.form.travelers.teens + this.form.travelers.children;
      if (total < 9) this.form.travelers[key]++;
    },
    decrement(key) {
      const t = this.travelerTypes.find(x=>x.key===key);
      if(this.form.travelers[key]>t.min) this.form.travelers[key]--;
    },
    validate() {
      this.error="";
      if(!this.form.from) { this.error="Seleziona aeroporto partenza"; return false; }
      if(!this.form.to) { this.error="Seleziona aeroporto destinazione"; return false; }
      if(!this.form.departDate) { this.error="Seleziona data partenza"; return false; }
      if(this.form.tripType==="roundtrip" && !this.form.returnDate) { this.error="Seleziona data ritorno"; return false; }
      if(this.form.tripType==="roundtrip" && this.form.returnDate<this.form.departDate) { this.error="Ritorno non può essere prima di partenza"; return false; }
      return true;
    },
    onSearch() {
      if(!this.validate()) return;
      this.lastSearch = JSON.parse(JSON.stringify(this.form));
      console.log("Search payload:", this.form);
      this.travelersOpen=false;
    }
  }
};
</script>

<style scoped>
.visually-hidden {position:absolute; width:1px; height:1px; overflow:hidden; clip:rect(1px,1px,1px,1px);}
.skyscanner-form {max-width:1100px;margin:18px auto;padding:0 12px;font-family:Inter,sans-serif;color:#0b2447;}
.form {background:#0f2540;padding:18px;border-radius:12px;color:#fff;display:flex;flex-direction:column;gap:14px;}
.trip-type {display:flex;gap:10px;margin-bottom:10px;}
.trip-type label {padding:8px 12px;border-radius:999px;background:rgba(255,255,255,0.04);cursor:pointer;}
.trip-type label.active {background:linear-gradient(180deg,#3f7bff,#2d61f3);color:#fff;}
.trip-type input {display:none;}
.grid {display:grid;grid-template-columns:repeat(6,1fr);gap:12px;align-items:end;}
.field {display:flex;flex-direction:column;position:relative;}
.field.big {grid-column:span 2;}
.field.search-col {grid-column:span 1;display:flex;align-items:center;justify-content:center;}
label {font-size:13px;color:#cfe1ff;margin-bottom:6px;}
input[type="text"],input[type="date"],select{padding:10px;border-radius:10px;border:none;font-size:15px;}
input[type="date"]:disabled{opacity:0.5;cursor:not-allowed;}
.traveler-btn{padding:10px;border-radius:10px;border:none;background:#fff;color:#0b2447;text-align:left;}
.travelers-pop{position:absolute;z-index:10;background:#fff;color:#000;padding:12px;border-radius:10px;width:300px;margin-top:8px;box-shadow:0 12px 32px rgba(0,0,0,0.18);}
.trav-row{display:flex;justify-content:space-between;align-items:center;padding:6px 0;border-bottom:1px solid rgba(0,0,0,0.06);}
.trav-row:last-child{border-bottom:none;}
.controls button{width:28px;height:28px;border:none;background:#f3f3f3;border-radius:6px;font-size:16px;cursor:pointer;}
.controls span{margin:0 6px;}
.sub{font-size:12px;color:#666;}
.apply-btn{margin-top:8px;background:linear-gradient(180deg,#3f7bff,#2d61f3);color:#fff;padding:6px 10px;border:none;border-radius:8px;cursor:pointer;}
.search-btn{padding:12px 18px;border-radius:12px;border:none;background:linear-gradient(180deg,#3f7bff,#2d61f3);color:#fff;font-weight:700;width:100%;}
.options{display:flex;gap:18px;margin-top:10px;}
.error{color:#ffdddd;background:rgba(255,0,0,0.08);padding:6px;border-radius:6px;}
.muted{color:rgba(255,255,255,0.74);font-size:13px;}
@media(max-width:900px){.grid{grid-template-columns:repeat(2,1fr);}.field.big{grid-column:span 2;}}
</style>
