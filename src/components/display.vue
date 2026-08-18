template>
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
      <strong>Ev