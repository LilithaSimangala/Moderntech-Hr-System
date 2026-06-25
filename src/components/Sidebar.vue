<template>
  <div class="bg-white border-end p-3" style="width: 220px; min-height: 100vh;">

    <h5 class="mb-3">HR Menu</h5>

    <ul class="list-unstyled">

      <!-- Dashboard -->
      <li
        class="mb-2"
        style="cursor:pointer"
        @click="$emit('change-view', 'dashboard')"
      >
        📊 Dashboard
      </li>

      <!-- Employees -->
      <li
        class="mb-2"
        style="cursor:pointer"
        @click="$emit('change-view', 'employees')"
      >
        👨‍💼 Employees
      </li>

      <!-- Attendance -->
      <li
        class="mb-2"
        style="cursor:pointer"
        @click="$emit('change-view', 'attendance')"
      >
        📅 Attendance
      </li>

      <!-- Leave -->
      <li
        class="mb-2"
        style="cursor:pointer"
        @click="$emit('change-view', 'leave')"
      >
        📩 Leave Requests
      </li>

    </ul>

  </div>
</template>

<script>
export default {
  // eslint-disable-next-line vue/multi-word-component-names
  name: "Sidebar"
}
</script>