<template>
  <div v-if="registration" class="display">
    <h2>Registration Details</h2>

    <p>
      <strong>Participant Name:</strong>
      {{ registration.name }}
    </p>

    <p>
      <strong>Student ID:</strong>
      {{ registration.studentId }}
    </p>

    <p>
      <strong>Email:</strong>
      {{ registration.email }}
    </p>

    <p>
      <strong>Event:</strong>
      {{ registration.event }}
    </p>

    <p>
      <strong>Attendance:</strong>
      {{ registration.attendance }}
    </p>

    <p>
      <strong>Confirmation:</strong>
      {{ registration.confirmation ? 'Confirmed' : 'Not Confirmed' }}
    </p>

    <p>
      <strong>Purpose:</strong>
      {{ registration.purpose }}
    </p>
  </div>

  <div v-else class="display">
    <p>No registration submitted yet.</p>
  </div>
</template>

<script setup>
defineProps({
  registration: {
    type: Object,
    default: null
  }
})
</script>

