<template>
  <div class="app-container">
    <h2 class="title">Sei un nuovo tesserato?</h2>

    <form class="form-container">
      <!-- Nome -->
      <div class="form-row">
        <label>Nome <span class="required">*</span></label>
        <input type="text" placeholder="Nome" />
      </div>

      <!-- Cognome -->
      <div class="form-row">
        <label>Cognome <span class="required">*</span></label>
        <input type="text" placeholder="Cognome" />
      </div>

      <!-- Data di nascita -->
      <div class="form-row">
        <label>Data di nascita <span class="required">*</span></label>
        <input type="date" />
      </div>

      <!-- Sesso -->
      <div class="form-row">
        <label>Sesso <span class="required">*</span></label>
        <select>
          <option value="">Seleziona sesso</option>
          <option>Maschio</option>
          <option>Femmina</option>
          <option>Altro</option>
        </select>
      </div>

      <!-- Provincia di nascita -->
      <div class="form-row">
        <label>Provincia di nascita <span class="required">*</span></label>
        <select>
          <option value="">Seleziona provincia</option>
          <option v-for="provincia in province" :key="provincia">
            {{ provincia }}
          </option>
        </select>
      </div>

      <!-- Comune di nascita -->
      <div class="form-row">
        <label>Comune di nascita <span class="required">*</span></label>
        <select>
          <option value="">Seleziona comune</option>
          <option v-for="comune in comuni" :key="comune">
            {{ comune }}
          </option>
        </select>
      </div>

      <!-- Codice fiscale -->
      <div class="form-row">
        <label>Codice fiscale <span class="required">*</span></label>
        <input type="text" placeholder="Codice fiscale" />
      </div>

      <!-- Cittadinanza -->
      <div class="form-row">
        <label>Cittadinanza <span class="required">*</span></label>
        <select>
          <option value="">Seleziona cittadinanza</option>
          <option v-for="nazione in cittadinanze" :key="nazione">
            {{ nazione }}
          </option>
        </select>
      </div>

      <!-- Provincia di residenza -->
      <div class="form-row">
        <label>Provincia di residenza <span class="required">*</span></label>
        <select>
          <option value="">Seleziona provincia</option>
          <option v-for="provincia in province" :key="provincia">
            {{ provincia }}
          </option>
        </select>
      </div>

      <!-- Comune di residenza -->
      <div class="form-row">
        <label>Comune di residenza <span class="required">*</span></label>
        <select>
          <option value="">Seleziona comune</option>
          <option v-for="comune in comuni" :key="comune">
            {{ comune }}
          </option>
        </select>
      </div>

      <!-- CAP -->
      <div class="form-row">
        <label>CAP di residenza <span class="required">*</span></label>
        <input type="text" placeholder="CAP" />
      </div>

      <!-- Indirizzo -->
      <div class="form-row">
        <label>Indirizzo di residenza <span class="required">*</span></label>
        <input type="text" placeholder="Indirizzo di residenza" />
      </div>

      <!-- Telefono -->
      <div class="form-row">
        <label>Telefono</label>
        <input type="text" placeholder="Telefono" />
      </div>

      <!-- Pulsante -->
      <div class="button-row">
        <button type="button">Verifica dati</button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      province: [
        "AG","AL","AN","AO","AR","AP","AT","AV","BA","BT","BL","BN","BG","BI","BO",
        "BZ","BS","BR","CA","CL","CB","CI","CE","CT","CZ","CH","CO","CS","CR","KR",
        "CN","EN","FM","FE","FI","FG","FC","FR","GE","GO","GR","IM","IS","AQ","SP",
        "LT","LE","LC","LI","LO","LU","MC","MN","MS","MT","ME","MI","MO","MB","NA",
        "NO","NU","OR","PD","PA","PR","PV","PG","PU","PE","PC","PI","PT","PN","PZ",
        "PO","RG","RA","RC","RE","RI","RN","RM","RO","SA","SS","SV","SI","SR","SO",
        "TA","TE","TR","TO","TP","TN","TV","TS","UD","VA","VE","VB","VC","VR","VV","VI","VT"
      ],
      comuni: [
        "Roma","Milano","Torino","Napoli","Bologna","Firenze","Venezia",
        "Genova","Palermo","Catania","Bari","Verona","Padova","Trieste"
      ],
      cittadinanze: [
        "Italiana","Francese","Tedesca","Spagnola","Svizzera","Austriaca",
        "Britannica","Statunitense","Canadese","Brasiliana","Argentina",
        "Rumena","Albanese","Marocchina","Cinese","Indiana"
      ]
    };
  }
};
</script>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 40px auto;
  padding: 30px;
  background-color: whitesmoke;
  border-radius: 6px;
}

.title {
  text-align: left;
  margin-bottom: 25px;
}

.form-container {
  width: 100%;
}

.form-row {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

.form-row label {
  width: 250px;
  font-weight: 500;
}

.required {
  color: red;
}

.form-row input,
.form-row select {
  flex: 1;
  padding: 8px 10px;
  font-size: 14px;
  box-sizing: border-box;
}

.button-row {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

.button-row button {
  background-color: #0b2a4a;
  color: white;
  border: none;
  padding: 10px 25px;
  font-size: 15px;
  cursor: pointer;
  border-radius: 4px;
}
</style>
