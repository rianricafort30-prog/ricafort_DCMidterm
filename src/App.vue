<template>
  <div class="app">
    <h1>Event Registration System</h1>

    <EventForm
      @registration-submitted="handleRegistration"
    />

    <EventDisplay
      :registration="registration"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue'

const registration = ref(null)

function handleRegistration(data) {
  registration.value = data
}
</script>

