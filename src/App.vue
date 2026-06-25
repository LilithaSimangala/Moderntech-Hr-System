<template>
  <div>

    <!-- NAVBAR -->
    <AppNavbar />

    <div class="d-flex">

      <!-- SIDEBAR -->
      <Sidebar @change-view="currentView = $event" />

      <!-- MAIN CONTENT -->
      <div class="flex-grow-1 p-4 bg-light" style="min-height: 100vh;">

        <!-- ================= DASHBOARD ================= -->
        <div v-if="currentView === 'dashboard'">

          <div class="row mb-4">

            <div class="col-md-3">
              <div class="card p-3 text-center">
                <h5>Total Employees</h5>
                <h2>{{ totalEmployees }}</h2>
              </div>
            </div>

            <div class="col-md-3">
              <div class="card p-3 text-center">
                <h5>Leave Requests</h5>
                <h2>{{ totalLeaveRequests }}</h2>
              </div>
            </div>

            <div class="col-md-3">
              <div class="card p-3 text-center">
                <h5>Average Salary</h5>
                <h2>R{{ averageSalary }}</h2>
              </div>
            </div>

            <div class="col-md-3">
              <div class="card p-3 text-center" >
                <h5>Total Payroll</h5>
                <h2>R{{ totalPayroll }}</h2>
              </div>
            </div>

          </div>.
          

        </div>

        <!-- ================= EMPLOYEES ================= -->
        <div v-if="currentView === 'employees'">

          <h2 class="mb-4">Employees</h2>

          <div class="row">

            <div
              class="col-md-4 mb-3"
              v-for="emp in employees"
              :key="emp.id"
            >

              <div class="card p-3">

                <h5>{{ emp.name }}</h5>

                <p><strong>Position:</strong> {{ emp.position }}</p>
                <p><strong>Department:</strong> {{ emp.department }}</p>

                <p><strong>Monthly Salary:</strong> R{{ emp.salary }}</p>
                <p><strong>Annual Salary:</strong> R{{ getAnnualSalary(emp.salary) }}</p>
                <p><strong>Bonus:</strong> R{{ getBonus(emp.salary) }}</p>

                <p><strong>Leave Days:</strong> {{ emp.leaveDays }}</p>

                <p><strong>Attendance:</strong>
                <span :class="emp.attendance === 'present' ? 'text-success' : 'text-danger'">
               {{ emp.attendance }}
  </span>
               </p>

                <button
                  class="btn btn-warning btn-sm"
                  @click="takeLeave(emp)"
                >
                  Take Leave
                </button>

                <button  
                class="btn btn-success btn-sm me-2"
                 @click="markPresent(emp)"
                 >
                  
                 Present
                </button>

                <button
               class="btn btn-danger btn-sm"
               @click="markAbsent(emp)"
                >
                  Absent
                </button>

              </div>

            </div>

          </div>

        </div>

      </div>

    <!-- ================= ATTENDANCE ================= -->
<div v-if="currentView === 'attendance'">

  <h2 class="mb-4">Attendance</h2>

  <div class="row">

    <div
      class="col-md-4 mb-3"
      v-for="emp in employees"
      :key="emp.id"
    >

      <div class="card p-3">

        <h5>{{ emp.name }}</h5>

        <p>
          <strong>Status:</strong>
          <span :class="emp.attendance === 'present' ? 'text-success' : 'text-danger'">
            {{ emp.attendance }}
          </span>
        </p>

        <button class="btn btn-success btn-sm me-2" @click="markPresent(emp)">
          Present
        </button>

        <button class="btn btn-danger btn-sm" @click="markAbsent(emp)">
          Absent
        </button>

      </div>

    </div>

  </div>

</div>

<!-- ================= LEAVE REQUESTS ================= -->
<div v-if="currentView === 'leave'">

  <h2 class="mb-4">Leave Requests</h2>

  <!-- LEAVE REQUEST FORM -->
  <div class="card p-3 mb-4">

    <h4>Submit Leave Request</h4>

    <input
      class="form-control mb-2"
      placeholder="Employee Name"
      v-model="newRequest.name"
    />

    <input
      class="form-control mb-2"
      placeholder="Reason"
      v-model="newRequest.reason"
    />

    <input
      type="number"
      class="form-control mb-2"
      placeholder="Days Requested"
      v-model="newRequest.days"
    />

    <button
      class="btn btn-primary"
      @click="submitLeaveRequest"
    >
      Submit Request
    </button>

  </div>

  <!-- LEAVE REQUEST LIST -->
  <div class="card p-3">

    <h4>Submitted Requests</h4>

    <div v-if="leaveRequests.length === 0">
      No requests yet
    </div>

    <div
      v-for="(req, index) in leaveRequests"
      :key="index"
      class="mb-3 border-bottom pb-2"
    >
      <strong>{{ req.name }}</strong>

      <p class="mb-1">
        Reason: {{ req.reason }}
      </p>

      <p class="mb-0">
        Days Requested: {{ req.days }}
      </p>
    </div>

  </div>

</div>

  </div>
  </div>
</template>

<script>
import AppNavbar from './components/AppNavbar.vue'
import Sidebar from './components/Sidebar.vue'
import { employees } from './data/employees.js'

export default {
  name: "App",

  components: {
    AppNavbar,
    Sidebar
  },



  data() {
    return {
      currentView: 'dashboard',
      
      newRequest: {
        name: '',
        reason: '',
        days: 0
      },
      leaveRequests: [],
      employees
    }
  },

  computed: {

  totalEmployees() {
    return this.employees ? this.employees.length : 0
  },

  totalLeaveRequests() {
    return this.leaveRequests ? this.leaveRequests.length : 0
  },

  averageSalary() {

    if (!this.employees || this.employees.length === 0) return 0

    const total = this.employees.reduce((sum, emp) => {
      return sum + (Number(emp.salary) || 0)
    }, 0)

    return (total / this.employees.length).toFixed(2)
  },

  totalPayroll() {
    if (!this.employees) return 0

    return this.employees.reduce((sum, emp) => {
      return sum + (Number(emp.salary) || 0)
    }, 0)
  }

},
  


  methods: {

    submitLeaveRequest() {
      if (
        this.newRequest.name &&
        this.newRequest.reason &&
        this.newRequest.days > 0
      ) {
        this.leaveRequests.push({
          name: this.newRequest.name,
          reason: this.newRequest.reason,
          days: this.newRequest.days
        })

        this.newRequest.name = ''
        this.newRequest.reason = ''
        this.newRequest.days = 1
      }
    },

    getAnnualSalary(salary) {
      return salary * 12
    },

    getBonus(salary) {
      return Math.round(salary * 0.1)
    },

    takeLeave(emp) {
      if (emp.leaveDays > 0) {
        emp.leaveDays--
        alert(`${emp.name} has taken 1 day of leave. Remaining: ${emp.leaveDays}`)
      } else {
        alert(`${emp.name} has no leave days remaining`)
      }
    },

    markPresent(emp) {
      emp.attendance = 'present'
    },

    markAbsent(emp) {
      emp.attendance = 'absent'
    }

  }
}
</script>