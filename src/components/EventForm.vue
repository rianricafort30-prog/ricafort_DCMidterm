<template>
  <div class="form-container">
    <h1>Event Registration Form</h1>

    <form @submit.prevent="submitForm">

      <!-- Participant Name -->
      <div class="form-group">
        <label for="participantName">Participant Name</label>

        <input
          id="participantName"
          type="text"
          v-model="participantName"
          required
        />
      </div>

      <!-- Student ID -->
      <div class="form-group">
        <label for="studentId">Student ID</label>

        <input
          id="studentId"
          type="text"
          v-model="studentId"
          required
        />
      </div>

      <!-- Email -->
      <div class="form-group">
        <label for="email">Email</label>

        <input
          id="email"
          type="email"
          v-model="email"
          required
        />
      </div>

      <!-- Event -->
      <div class="form-group">
        <label for="event">Event</label>

        <select id="event" v-model="event" required>
          <option value="">Select an event</option>
          <option value="Intramurals">Intramurals</option>
          <option value="IT Week">IT Week</option>
          <option value="Technology Summit">
            Technology Summit
          </option>
          <option value="Student Leadership Seminar">
            Student Leadership Seminar
          </option>
        </select>
      </div>

      <!-- Attendance -->
      <div class="form-group">
        <label>Attendance Type</label>

        <div class="radio-group">
          <label>
            <input
              type="radio"
              value="On-site"
              v-model="attendance"
            />
            On-site
          </label>

          <label>
            <input
              type="radio"
              value="Online"
              v-model="attendance"
            />
            Online
          </label>
        </div>
      </div>

      <!-- Confirmation -->
      <div class="form-group checkbox-group">
        <label>
          <input
            type="checkbox"
            v-model="confirmation"
          />

          I confirm my participation in this event.
        </label>
      </div>

      <!-- Purpose -->
      <div class="form-group">
        <label for="purpose">Purpose</label>

        <textarea
          id="purpose"
          v-model="purpose"
          rows="5"
          required
        ></textarea>
      </div>

      <!-- Submit -->
      <button type="submit">
        Register
      </button>

    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const participantName = ref('')
const studentId = ref('')
const email = ref('')
const event = ref('')
const attendance = ref('')
const confirmation = ref(false)
const purpose = ref('')

function submitForm() {

  if (!confirmation.value) {
    alert('Please confirm your participation.')
    return
  }

  const formData = {
    name: participantName.value,
    studentId: studentId.value,
    email: email.value,
    event: event.value,
    attendance: attendance.value,
    confirmation: confirmation.value,
    purpose: purpose.value
  }

  emit('registration-submitted', formData)

  participantName.value = ''
  studentId.value = ''
  email.value = ''
  event.value = ''
  attendance.value = ''
  confirmation.value = false
  purpose.value = ''
}

const emit = defineEmits(['registration-submitted'])
</script>

