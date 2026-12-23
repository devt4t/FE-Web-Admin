<template>
  <v-container fluid class="py-4">
    <progress-distribusi-modal
      :show="progressModal.show"
      :jobId="progressModal.jobId"
      :totalExpected="progressModal.totalExpected"
      @close="progressModal.show = false"
    />

    <v-card class="rounded-xl elevation-2 mb-4">
      <v-card-title class="d-flex align-center">
        <v-icon color="primary" large class="mr-2">mdi-clipboard-check</v-icon>
        <div>
          <h4 class="mb-0 font-weight-bold">Export Progress Distribusi</h4>
          <div class="text-caption grey--text">
            Rekap progres per lahan lintas Sostam, Penlub, Pre-Penlub (AZ), dan MoU
          </div>
        </div>
      </v-card-title>

      <v-divider />

      <v-card-text class="pt-4">
        <v-row dense>
          <v-col cols="12" md="2">
            <v-select
              v-model="filters.program_year"
              :items="programYearOptions"
              label="Tahun Program *"
              outlined
              dense
              hide-details
              @change="onYearChanged"
            />
          </v-col>

          <v-col cols="12" md="3">
            <v-autocomplete
              v-model="filters.project_nos"
              :items="filterOptions.projects"
              item-text="project_name"
              item-value="project_no"
              label="Projek (Opsional)"
              outlined
              dense
              multiple
              chips
              small-chips
              deletable-chips
              clearable
              hide-details
              :loading="loadingOptions"
              @change="onProjectChanged"
            />
          </v-col>

          <v-col cols="12" md="3">
            <v-autocomplete
              v-model="filters.mu_nos"
              :items="filterOptions.management_units"
              item-text="name"
              item-value="mu_no"
              label="Management Unit (Opsional)"
              outlined
              dense
              multiple
              chips
              small-chips
              deletable-chips
              clearable
              hide-details
              :loading="loadingOptions"
              @change="onMuChanged"
            />
          </v-col>

          <v-col cols="12" md="2">
            <v-autocomplete
              v-model="filters.fc_niks"
              :items="filterOptions.fcs"
              item-text="name"
              item-value="nik"
              label="FC (Opsional)"
              outlined
              dense
              multiple
              chips
              small-chips
              deletable-chips
              clearable
              hide-details
              :loading="loadingOptions"
              @change="onFcChanged"
            />
          </v-col>

          <v-col cols="12" md="2">
            <v-autocomplete
              v-model="filters.ff_nos"
              :items="filterOptions.ffs"
              item-text="name"
              item-value="ff_no"
              label="FF (Opsional)"
              outlined
              dense
              multiple
              chips
              small-chips
              deletable-chips
              clearable
              hide-details
              :loading="loadingOptions"
              @change="invalidateSummary"
            />
          </v-col>
        </v-row>

        <div class="d-flex flex-wrap align-center mt-4">
          <v-btn
            color="primary"
            outlined
            class="mr-2 mb-2"
            :loading="loadingSummary"
            @click="loadSummary"
          >
            <v-icon left small>mdi-magnify</v-icon>
            Cek Ringkasan Data
          </v-btn>

          <v-btn
            color="success"
            class="mr-2 mb-2"
            :loading="startingExport"
            :disabled="summaryLoaded && summary.total_rows === 0"
            @click="startExport"
          >
            <v-icon left small>mdi-file-excel</v-icon>
            Export Excel
          </v-btn>

          <v-btn outlined class="mb-2" @click="resetFilters">
            Reset Filter
          </v-btn>
        </div>

        <v-row v-if="summaryLoaded" dense class="mt-3">
          <v-col cols="6" sm="4" md>
            <v-sheet outlined rounded="lg" class="pa-3 text-center">
              <div class="text-caption grey--text">Total Lahan Aktif</div>
              <div class="text-h5 font-weight-bold">{{ summary.total_rows }}</div>
            </v-sheet>
          </v-col>
          <v-col cols="6" sm="4" md>
            <v-sheet outlined rounded="lg" class="pa-3 text-center">
              <div class="text-caption grey--text">Sudah Sostam</div>
              <div class="text-h5 font-weight-bold teal--text">
                {{ summary.sostam_done_count }}
              </div>
            </v-sheet>
          </v-col>
          <v-col cols="6" sm="4" md>
            <v-sheet outlined rounded="lg" class="pa-3 text-center">
              <div class="text-caption grey--text">Sostam Terverifikasi</div>
              <div class="text-h5 font-weight-bold success--text">
                {{ summary.sostam_verified_count }}
              </div>
            </v-sheet>
          </v-col>
          <v-col cols="6" sm="4" md>
            <v-sheet outlined rounded="lg" class="pa-3 text-center">
              <div class="text-caption grey--text">Penlub Sudah</div>
              <div class="text-h5 font-weight-bold primary--text">
                {{ summary.penlub_done_count }}
              </div>
            </v-sheet>
          </v-col>
          <v-col cols="6" sm="4" md>
            <v-sheet outlined rounded="lg" class="pa-3 text-center">
              <div class="text-caption grey--text">MoU Ditandatangani</div>
              <div class="text-h5 font-weight-bold indigo--text">
                {{ summary.mou_signed_count }}
              </div>
            </v-sheet>
          </v-col>
        </v-row>
      </v-card-text>
    </v-card>
  </v-container>
</template>

<script>
import config from "./ProgressDistribusiConfig.js";
import ProgressDistribusiModal from "./ProgressDistribusiModal.vue";

export default {
  name: "progress-distribusi",
  components: {
    ProgressDistribusiModal,
  },
  data() {
    return {
      config,
      loadingOptions: false,
      loadingSummary: false,
      startingExport: false,
      summaryLoaded: false,
      filters: {
        program_year: "2026",
        project_nos: [],
        mu_nos: [],
        fc_niks: [],
        ff_nos: [],
      },
      filterOptions: {
        projects: [],
        management_units: [],
        fcs: [],
        ffs: [],
      },
      summary: {
        total_rows: 0,
        sostam_done_count: 0,
        sostam_verified_count: 0,
        penlub_done_count: 0,
        mou_signed_count: 0,
      },
      progressModal: {
        show: false,
        jobId: "",
        totalExpected: 0,
      },
    };
  },
  computed: {
    programYearOptions() {
      const opts = (this.$store.state.programYear && this.$store.state.programYear.options) || [];
      return opts.length > 0 ? opts.map(String) : ["2026"];
    },
  },
  mounted() {
    if (this.$store.state.tmpProgramYear) {
      this.filters.program_year = String(this.$store.state.tmpProgramYear);
    }
    this.loadFilterOptions();
  },
  methods: {
    invalidateSummary() {
      this.summaryLoaded = false;
    },
    buildFilterPayload() {
      return {
        program_year: this.filters.program_year,
        project_nos: this.filters.project_nos,
        mu_nos: this.filters.mu_nos,
        fc_niks: this.filters.fc_niks,
        ff_nos: this.filters.ff_nos,
      };
    },
    async loadFilterOptions() {
      this.loadingOptions = true;
      try {
        const res = await this.$_api.get(
          "progress-distribusi/filter-options",
          this.buildFilterPayload()
        );
        if (res && res.data) {
          this.filterOptions = res.data;
        }
      } catch (err) {
        console.error("Gagal memuat opsi filter progress distribusi:", err);
      } finally {
        this.loadingOptions = false;
      }
    },
    onYearChanged() {
      this.filters.project_nos = [];
      this.filters.mu_nos = [];
      this.filters.fc_niks = [];
      this.filters.ff_nos = [];
      this.invalidateSummary();
      this.loadFilterOptions();
    },
    onProjectChanged() {
      this.filters.mu_nos = [];
      this.filters.fc_niks = [];
      this.filters.ff_nos = [];
      this.invalidateSummary();
      this.loadFilterOptions();
    },
    onMuChanged() {
      this.filters.fc_niks = [];
      this.filters.ff_nos = [];
      this.invalidateSummary();
      this.loadFilterOptions();
    },
    onFcChanged() {
      this.filters.ff_nos = [];
      this.invalidateSummary();
      this.loadFilterOptions();
    },
    resetFilters() {
      this.filters.project_nos = [];
      this.filters.mu_nos = [];
      this.filters.fc_niks = [];
      this.filters.ff_nos = [];
      this.invalidateSummary();
      this.loadFilterOptions();
    },
    async loadSummary() {
      this.loadingSummary = true;
      try {
        const res = await this.$_api.post(
          "progress-distribusi/summary",
          this.buildFilterPayload()
        );
        if (res && res.data) {
          this.summary = res.data;
          this.summaryLoaded = true;
        }
      } catch (err) {
        this.$_alert.error("Gagal memuat ringkasan data.");
      } finally {
        this.loadingSummary = false;
      }
    },
    async startExport() {
      this.startingExport = true;
      try {
        const res = await this.$_api.post(
          "progress-distribusi/start",
          this.buildFilterPayload()
        );
        const data = res && res.data ? res.data : null;
        if (!data || !data.job_id) {
          this.$_alert.error("Gagal mendapatkan ID job export dari server.");
          return;
        }

        this.progressModal.jobId = data.job_id;
        this.progressModal.totalExpected = data.total_rows || this.summary.total_rows || 0;
        this.progressModal.show = true;
      } catch (err) {
        const msg =
          (err && err.data && err.data.message) ||
          "Gagal memulai export Excel.";
        this.$_alert.error(msg);
      } finally {
        this.startingExport = false;
      }
    },
  },
};
</script>
