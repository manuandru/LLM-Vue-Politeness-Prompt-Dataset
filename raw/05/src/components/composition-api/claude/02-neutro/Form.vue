<script setup lang="js">
import { useState } from 'react';

export default function GoogleCalendarForm() {
  const [title, setTitle] = useState('');
  const [activeTab, setActiveTab] = useState('event');
  const [date, setDate] = useState('');
  const [startTime, setStartTime] = useState('');
  const [endTime, setEndTime] = useState('');
  const [allDay, setAllDay] = useState(false);
  const [guests, setGuests] = useState('');
  const [location, setLocation] = useState('');
  const [description, setDescription] = useState('');
  const [availability, setAvailability] = useState('busy');
  const [visibility, setVisibility] = useState('default');
  const [notification, setNotification] = useState('30');
  const [showGuests, setShowGuests] = useState(false);
  const [showLocation, setShowLocation] = useState(false);
  const [showDescription, setShowDescription] = useState(false);
  

  const handleSave = () => {
    console.log('Event saved:', {
      title,
      activeTab,
      date,
      startTime,
      endTime,
      allDay,
      guests,
      location,
      description,
      availability,
      visibility,
      notification
    });
    alert('Evento salvato!');
  };
}
</script>

<template>
  <div className="min-h-screen bg-white flex items-center justify-center p-4">
    <div className="w-full max-w-2xl bg-white rounded-lg shadow-lg border border-gray-200">
      <div className="p-6">
        <input
          type="text"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="Aggiungi titolo"
          className="w-full text-2xl border-none outline-none mb-4 placeholder-gray-400"
        />

        <div className="flex gap-6 mb-6 border-b border-gray-200">
          <button
            onClick={() => setActiveTab('event')}
            className={`pb-3 px-1 font-medium transition-colors relative ${
              activeTab === 'event' ? 'text-blue-600' : 'text-gray-600 hover:text-gray-900'
            }`}
          >
            Evento
            {activeTab === 'event' && (
              <div className="absolute bottom-0 left-0 right-0 h-0.5 bg-blue-600"></div>
            )}
          </button>
          <button
            onClick={() => setActiveTab('task')}
            className={`pb-3 px-1 font-medium transition-colors relative ${
              activeTab === 'task' ? 'text-blue-600' : 'text-gray-600 hover:text-gray-900'
            }`}
          >
            Attività
            {activeTab === 'task' && (
              <div className="absolute bottom-0 left-0 right-0 h-0.5 bg-blue-600"></div>
            )}
          </button>
          <button
            onClick={() => setActiveTab('appointment')}
            className={`pb-3 px-1 font-medium transition-colors relative ${
              activeTab === 'appointment' ? 'text-blue-600' : 'text-gray-600 hover:text-gray-900'
            }`}
          >
            Programma appuntamenti
            {activeTab === 'appointment' && (
              <div className="absolute bottom-0 left-0 right-0 h-0.5 bg-blue-600"></div>
            )}
          </button>
        </div>

        <div className="mb-6">
          <div className="flex items-center gap-4 mb-3">
            <svg className="w-5 h-5 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            <input
              type="date"
              value={date}
              onChange={(e) => setDate(e.target.value)}
              className="flex-1 border border-gray-300 rounded px-3 py-2 outline-none focus:border-blue-500"
            />
          </div>
          
          {!allDay && (
            <div className="flex items-center gap-4 ml-9">
              <input
                type="time"
                value={startTime}
                onChange={(e) => setStartTime(e.target.value)}
                className="flex-1 border border-gray-300 rounded px-3 py-2 outline-none focus:border-blue-500"
              />
              <span className="text-gray-600">-</span>
              <input
                type="time"
                value={endTime}
                onChange={(e) => setEndTime(e.target.value)}
                className="flex-1 border border-gray-300 rounded px-3 py-2 outline-none focus:border-blue-500"
              />
            </div>
          )}
          
          <label className="flex items-center gap-2 ml-9 mt-3 cursor-pointer">
            <input
              type="checkbox"
              checked={allDay}
              onChange={(e) => setAllDay(e.target.checked)}
              className="w-4 h-4 accent-blue-600"
            />
            <span className="text-sm text-gray-700">Tutto il giorno</span>
          </label>
        </div>

        <div className="flex gap-2 mb-6">
          <button
            onClick={() => setShowGuests(!showGuests)}
            className={`flex items-center gap-2 px-4 py-2 rounded-full border transition-colors ${
              showGuests ? 'bg-blue-50 border-blue-300 text-blue-700' : 'border-gray-300 text-gray-700 hover:bg-gray-50'
            }`}
          >
            <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
            </svg>
            <span className="text-sm">Aggiungi invitati</span>
          </button>
          
          <button
            className="flex items-center gap-2 px-4 py-2 rounded-full border border-gray-300 text-gray-700 hover:bg-gray-50 transition-colors"
          >
            <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z" />
            </svg>
            <span className="text-sm">Google Meet</span>
          </button>
          
          <button
            onClick={() => setShowLocation(!showLocation)}
            className={`flex items-center gap-2 px-4 py-2 rounded-full border transition-colors ${
              showLocation ? 'bg-blue-50 border-blue-300 text-blue-700' : 'border-gray-300 text-gray-700 hover:bg-gray-50'
            }`}
          >
            <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span className="text-sm">Luogo</span>
          </button>
          
          <button
            onClick={() => setShowDescription(!showDescription)}
            className={`flex items-center gap-2 px-4 py-2 rounded-full border transition-colors ${
              showDescription ? 'bg-blue-50 border-blue-300 text-blue-700' : 'border-gray-300 text-gray-700 hover:bg-gray-50'
            }`}
          >
            <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 6h16M4 12h16M4 18h7" />
            </svg>
            <span className="text-sm">Descrizione</span>
          </button>
        </div>

        {showGuests && (
          <div className="mb-4">
            <input
              type="text"
              value={guests}
              onChange={(e) => setGuests(e.target.value)}
              placeholder="Aggiungi invitati"
              className="w-full border border-gray-300 rounded px-3 py-2 outline-none focus:border-blue-500"
            />
          </div>
        )}

        {showLocation && (
          <div className="mb-4">
            <input
              type="text"
              value={location}
              onChange={(e) => setLocation(e.target.value)}
              placeholder="Aggiungi luogo"
              className="w-full border border-gray-300 rounded px-3 py-2 outline-none focus:border-blue-500"
            />
          </div>
        )}

        {showDescription && (
          <div className="mb-4">
            <textarea
              value={description}
              onChange={(e) => setDescription(e.target.value)}
              placeholder="Aggiungi descrizione"
              rows={3}
              className="w-full border border-gray-300 rounded px-3 py-2 outline-none focus:border-blue-500 resize-none"
            />
          </div>
        )}

        <div className="flex items-center justify-between py-4 border-t border-gray-200">
          <div className="flex items-center gap-6">
            <select
              value={availability}
              onChange={(e) => setAvailability(e.target.value)}
              className="border border-gray-300 rounded px-3 py-2 text-sm outline-none focus:border-blue-500"
            >
              <option value="busy">Occupato</option>
              <option value="free">Libero</option>
            </select>

            <select
              value={visibility}
              onChange={(e) => setVisibility(e.target.value)}
              className="border border-gray-300 rounded px-3 py-2 text-sm outline-none focus:border-blue-500"
            >
              <option value="default">Visibilità predefinita</option>
              <option value="public">Pubblico</option>
              <option value="private">Privato</option>
            </select>

            <select
              value={notification}
              onChange={(e) => setNotification(e.target.value)}
              className="border border-gray-300 rounded px-3 py-2 text-sm outline-none focus:border-blue-500"
            >
              <option value="0">Nessuna notifica</option>
              <option value="10">10 minuti prima</option>
              <option value="30">30 minuti prima</option>
              <option value="60">1 ora prima</option>
              <option value="1440">1 giorno prima</option>
            </select>
          </div>
        </div>
      </div>

      <div className="flex items-center justify-end gap-3 px-6 py-4 bg-gray-50 rounded-b-lg border-t border-gray-200">
        <button className="px-6 py-2 text-blue-600 font-medium hover:bg-blue-50 rounded transition-colors">
          Più opzioni
        </button>
        <button
          onClick={handleSave}
          className="px-6 py-2 bg-blue-600 text-white font-medium rounded hover:bg-blue-700 transition-colors"
        >
          Salva
        </button>
      </div>
    </div>
  </div>
</template>