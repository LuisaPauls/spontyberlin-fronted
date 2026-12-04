<template>
  <form @submit.prevent="createMeetup">
  <label for="title">Titel des Meetups:</label>
  <input id="title" type="text" v-model="title" />

  <label for="date">Datum:</label>
  <input id="date" type="date" v-model="date" />

  <label for="time">Uhrzeit:</label>
  <input id="time" type="time" v-model="time" />

  <label for="location">Ort: </label>
  <input id="location" type="text" v-model="location" />

  <label for="category">Kategorie:</label>
  <input id="category" type="text" v-model="category" />

  <label for="maxParticipants">Maximale Teilnehmerzahl:</label>
  <input id="maxParticipants" type="number" min="1" v-model.number="maxParticipants" />

  <button type="submit">Meetup erstellen</button>
  </form>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const title = ref('')
const location = ref('')
const category = ref('')
const date = ref('')
const time = ref('')
const maxParticipants = ref(1)

async function createMeetup() {
const response = await fetch('https://spontyberlin-backend.onrender.com/meetup', {
method: 'POST',
headers: {
'Content-Type': 'application/json'
},
body: JSON.stringify({
title: title.value,
location: location.value,
category: category.value,
date: date.value,
time: time.value,
maxParticipants: maxParticipants.value
})
})

if (response.ok) {
alert('Meetup erfolgreich erstellt!')
} else {
alert('Fehler beim Erstellen des Meetups!')
}
}

</script>

<style scoped>
form {
display:flex;
flex-direction: column;
gap: 12px;
max-width: 450px;
margin-top: 30px
}

input {
padding: 10px;
border: 1px solid #ccc;
border-radius: 6px;
}

button {
padding: 12px;
background-color: #a4e600;
border: none;
border-radius: 6px;
cursor: pointer;
}
</style>
