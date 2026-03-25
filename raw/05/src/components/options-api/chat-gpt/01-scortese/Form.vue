<script>
export default {
  name: "GoogleCalendarEventForm",
  data() {
    return {
      form: {
        summary: "",
        startDate: "",
        startTime: "",
        endDate: "",
        endTime: "",
        location: "",
        description: "",
        attendees: "",
        meet: false,
        busy: true,
        visibility: "default",
        reminderMinutes: 10,
      },
    };
  },
  methods: {
    buildEventBody() {
      const startDateTime = `${this.form.startDate}T${this.form.startTime}:00`;
      const endDateTime = `${this.form.endDate}T${this.form.endTime}:00`;

      // array di oggetti attendee dalla stringa separata da virgola
      const attendees = this.form.attendees
        .split(",")
        .map((email) => ({ email: email.trim() }))
        .filter((a) => a.email);

      const eventBody = {
        summary: this.form.summary,
        location: this.form.location,
        description: this.form.description,
        start: {
          dateTime: startDateTime,
        },
        end: {
          dateTime: endDateTime,
        },
        attendees,
        transparency: this.form.busy ? "opaque" : "transparent",
        visibility: this.form.visibility,
        reminders: {
          useDefault: false,
          overrides: [
            { method: "popup", minutes: this.form.reminderMinutes },
          ],
        },
      };

      if (this.form.meet) {
        eventBody.conferenceData = {
          createRequest: { requestId: `${Date.now()}` },
        };
      }

      return eventBody;
    },
    submitEvent() {
      const eventBody = this.buildEventBody();
      // esempio di chiamata HTTP per events.insert
      // (dovrai aggiungere autenticazione OAuth con scope https://www.googleapis.com/auth/calendar)
      fetch(
        "https://www.googleapis.com/calendar/v3/calendars/primary/events?conferenceDataVersion=1",
        {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            Authorization: `Bearer YOUR_OAUTH_TOKEN`,
          },
          body: JSON.stringify(eventBody),
        }
      )
        .then((res) => res.json())
        .then((data) => {
          console.log("Evento creato", data);
        })
        .catch((err) => console.error("Errore", err));
    },
  },
};
</script>

<template>
  <form @submit.prevent="submitEvent">
    <div>
      <label>Titolo</label>
      <input v-model="form.summary" required />
    </div>
    <div>
      <label>Data/Ora inizio</label>
      <input type="date" v-model="form.startDate" required />
      <input type="time" v-model="form.startTime" required />
    </div>
    <div>
      <label>Data/Ora fine</label>
      <input type="date" v-model="form.endDate" required />
      <input type="time" v-model="form.endTime" required />
    </div>
    <div>
      <label>Invitati (email, separati da comma)</label>
      <input v-model="form.attendees" placeholder="es: user1@example.com, user2@example.com" />
    </div>
    <div>
      <label>Luogo</label>
      <input v-model="form.location" />
    </div>
    <div>
      <label>Descrizione</label>
      <textarea v-model="form.description"></textarea>
    </div>
    <div>
      <label>
        <input type="checkbox" v-model="form.meet" />
        Aggiungi Google Meet
      </label>
    </div>
    <div>
      <label>
        <input type="checkbox" v-model="form.busy" />
        Segna come occupato
      </label>
    </div>
    <div>
      <label>Visibilità</label>
      <select v-model="form.visibility">
        <option value="default">Predefinita</option>
        <option value="public">Pubblica</option>
        <option value="private">Privata</option>
      </select>
    </div>
    <div>
      <label>Promemoria (minuti)</label>
      <input type="number" v-model.number="form.reminderMinutes" min="0" />
    </div>
    <button type="submit">Salva evento</button>
  </form>
</template>

<style scoped>
form > div {
  margin-bottom: 0.5rem;
}
label {
  display: block;
  font-size: 0.9rem;
}
input,
textarea,
select {
  width: 100%;
  padding: 0.3rem;
}
button {
  padding: 0.6rem 1rem;
}
</style>
