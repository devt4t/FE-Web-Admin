<template>
  <v-container fluid class="py-4">
    <bulk-mou-export-modal :show="progressModal.show" :jobId="progressModal.jobId" :totalSelected="selectedItems.length"
      @close="progressModal.show = false" />

    <v-card class="rounded-xl elevation-2 mb-4">
      <v-card-title class="d-flex flex-wrap align-center justify-space-between">
        <div class="d-flex align-center">
          <v-icon color="primary" large class="mr-2">mdi-file-export-outline</v-icon>
          <div>
            <h4 class="mb-0 font-weight-bold">Bulk Export MoU</h4>
            <div class="text-caption grey--text">
              Download MoU Petani atau MoU Sosialisasi Tanam dalam format ZIP
            </div>
          </div>
        </div>
        <v-chip color="primary" outlined small>
          Batas Maksimal: {{ maxItems }} Dokumen / Export
        </v-chip>
      </v-card-title>

      <v-card-text>
        <!-- <v-alert type="info" dense outlined class="mb-4">
          Untuk menjaga performa server PDF, maksimal
          <strong>{{ maxItems }} dokumen MoU</strong> dapat diunduh dalam 1
          paket ZIP. Gunakan filter bantu (Project/MU/FC/FF) atau fitur
          <strong>Paste Daftar ID</strong> dari Excel untuk memilih target dengan
          cepat.
        </v-alert> -->

        <v-row dense>
          <v-col cols="12" md="4">
            <v-select v-model="filters.mou_type" :items="mouTypeOptions" item-text="label" item-value="value"
              label="Tipe MoU" outlined dense hide-details @change="onMouTypeOrYearChanged" />
          </v-col>
          <v-col cols="12" md="4">
            <v-select v-model="filters.program_year" :items="programYearOptions" label="Tahun Program" outlined dense
              hide-details @change="onMouTypeOrYearChanged" />
          </v-col>
          <v-col cols="12" md="4">
            <v-select v-model="filters.status_filter" :items="statusFilterOptions" item-text="label" item-value="value"
              label="Filter Status Kelengkapan" outlined dense hide-details />
          </v-col>
        </v-row>

        <v-tabs v-model="inputModeTab" class="mt-4" color="primary">
          <v-tab>Filter & Pilih di Tabel</v-tab>
          <v-tab>Paste Daftar ID (Dari Excel)</v-tab>
        </v-tabs>

        <v-tabs-items v-model="inputModeTab" class="pt-4">
          <v-tab-item>
            <v-row dense>
              <!-- <v-col cols="12" md="3">
                <v-autocomplete v-model="filters.project_nos" :items="filterOptions.projects" item-text="project_name"
                  item-value="project_no" label="Project (Opsional)" outlined dense multiple chips small-chips
                  deletable-chips clearable hide-details />
              </v-col> -->
              <v-col cols="12" md="3">
                <v-autocomplete v-model="filters.mu_nos" :items="filterOptions.management_units" item-text="name"
                  item-value="mu_no" label="Management Unit (Opsional)" outlined dense multiple chips small-chips
                  deletable-chips clearable hide-details @change="onMuOrFcChanged" />
              </v-col>
              <v-col cols="12" md="3">
                <v-autocomplete v-model="filters.fc_niks" :items="filterOptions.fcs" item-text="name" item-value="nik"
                  label="Field Coordinator (Opsional)" outlined dense multiple chips small-chips deletable-chips
                  clearable hide-details @change="onMuOrFcChanged" />
              </v-col>
              <v-col cols="12" md="3">
                <v-autocomplete v-model="filters.ff_nos" :items="filterOptions.ffs" item-text="name" item-value="ff_no"
                  label="Field Facilitator (Opsional)" outlined dense multiple chips small-chips deletable-chips
                  clearable hide-details />
              </v-col>
              <v-col cols="12" md="6" class="mt-2">
                <v-text-field v-model="filters.search" label="Cari Nama Petani / No. Lahan / Kode Petani / No. Sostam"
                  outlined dense clearable hide-details prepend-inner-icon="mdi-magnify" @keyup.enter="runPreview(1)" />
              </v-col>
            </v-row>
          </v-tab-item>

          <v-tab-item>
            <v-textarea v-model="pastedIdsRaw" outlined rows="4"
              label="Tempel daftar ID Lahan atau Kode Petani (pisahkan dengan enter, koma, atau spasi)"
              placeholder="Contoh:10_0000000001,10_0000000006 atau F00000002,10_TEST000X23" hide-details />
            <div class="d-flex align-center justify-space-between mt-2">
              <span class="text-caption grey--text">
                Terdeteksi {{ parsedPastedIds.length }} ID unik.
              </span>
              <span v-if="parsedPastedIds.length > maxItems" class="text-caption error--text font-weight-bold">
                Jumlah ID melebihi batas {{ maxItems }} per export — silakan bagi
                menjadi beberapa batch.
              </span>
            </div>

            <v-alert v-if="summary.unmatched_ids && summary.unmatched_ids.length > 0" type="warning" dense outlined
              class="mt-3 mb-0">
              <strong>{{ summary.unmatched_ids.length }} ID tidak ditemukan</strong>
              pada tipe/tahun terpilih:
              <span class="text-caption">
                {{ summary.unmatched_ids.slice(0, 20).join(", ") }}
                <template v-if="summary.unmatched_ids.length > 20">
                  dan {{ summary.unmatched_ids.length - 20 }} lainnya
                </template>
              </span>
            </v-alert>
          </v-tab-item>
        </v-tabs-items>

        <div class="d-flex flex-wrap align-center mt-4">
          <v-btn color="primary" :loading="loadingPreview" class="mr-2 mb-2" @click="runPreview(1)">
            <v-icon left small>mdi-magnify</v-icon>
            Tampilkan Data
          </v-btn>
          <v-btn outlined class="mb-2" @click="resetFilters">
            Reset Filter
          </v-btn>
        </div>
      </v-card-text>
    </v-card>

    <v-card class="rounded-xl elevation-2">
      <v-card-title class="d-flex flex-wrap align-center justify-space-between">
        <div class="d-flex flex-wrap align-center">
          <span class="text-subtitle-1 font-weight-bold mr-3">
            Hasil Pencarian
          </span>
          <v-chip small class="mr-2 mb-1">
            Total Cocok: {{ summary.total_matched }}
          </v-chip>
          <v-chip small color="success" outlined class="mr-2 mb-1">
            Lengkap: {{ summary.complete_count }}
          </v-chip>
          <v-chip small color="warning" outlined class="mr-2 mb-1">
            Belum Lengkap / Draft: {{ summary.incomplete_count }}
          </v-chip>
        </div>

        <div class="d-flex flex-wrap align-center">
          <v-chip small :color="selectedItems.length > maxItems ? 'error' : 'primary'" class="mr-2 mb-1">
            Terpilih: {{ selectedItems.length }} / {{ maxItems }}
          </v-chip>
          <v-btn small outlined color="primary" class="mr-2 mb-1"
            :disabled="loadingPreview || summary.total_filtered === 0" @click="selectFirst100">
            Pilih {{ Math.min(maxItems, summary.total_filtered) }} Teratas
          </v-btn>
          <v-btn small text class="mr-2 mb-1" :disabled="selectedItems.length === 0" @click="selectedItems = []">
            Reset Pilihan
          </v-btn>
          <v-btn color="success" class="mb-1" :loading="startingExport" :disabled="!canStartExport"
            @click="startBulkExport">
            <v-icon left small>mdi-folder-zip</v-icon>
            Export ZIP MoU ({{ selectedItems.length }})
          </v-btn>
        </div>
      </v-card-title>

      <v-alert v-if="selectedItems.length > maxItems" type="error" dense tile class="mb-0">
        Anda memilih {{ selectedItems.length }} dokumen. Kurangi pilihan agar
        maksimal {{ maxItems }} dokumen per unduhan ZIP.
      </v-alert>

      <v-data-table v-model="selectedItems" :headers="tableHeaders" :items="items" :loading="loadingPreview"
        :options.sync="tableOptions" :server-items-length="summary.total_filtered"
        :footer-props="{ 'items-per-page-options': [25, 50, 100] }" item-key="item_key" show-select class="elevation-0">
        <template v-slot:item.farmer="{ item }">
          <div class="font-weight-medium">{{ item.farmer_name }}</div>
          <div class="text-caption grey--text">{{ item.farmer_no }}</div>
        </template>

        <template v-slot:item.lahan="{ item }">
          <div class="font-weight-medium">{{ item.lahan_no }}</div>
          <div v-if="item.soc_no" class="text-caption grey--text">
            {{ item.soc_no }}
          </div>
        </template>

        <template v-slot:item.project_mu="{ item }">
          <div>{{ item.project_no }}</div>
          <div class="text-caption grey--text">{{ item.mu_name }}</div>
        </template>

        <template v-slot:item.fc_ff="{ item }">
          <div>FC: {{ item.fc_name }}</div>
          <div class="text-caption grey--text">FF: {{ item.ff_name }}</div>
        </template>

        <template v-slot:item.completeness="{ item }">
          <v-chip v-if="item.is_complete_audit" x-small color="success" dark>
            Lengkap
          </v-chip>
          <div v-else>
            <v-chip x-small color="warning" dark>
              Draft / Belum Lengkap
            </v-chip>
            <div class="text-caption error--text mt-1">
              {{ item.missing_notes }}
            </div>
          </div>
        </template>
      </v-data-table>
    </v-card>
  </v-container>
</template>

<script>
import config from "./BulkMouExportConfig.js";
import BulkMouExportModal from "./BulkMouExportModal.vue";

export default {
  name: "bulk-mou-export",
  components: {
    BulkMouExportModal,
  },
  data() {
    return {
      config,
      maxItems: 100,
      inputModeTab: 0,
      pastedIdsRaw: "",
      loadingOptions: false,
      loadingPreview: false,
      startingExport: false,
      hasLoadedOnce: false,
      filters: {
        mou_type: "mou_sostam",
        program_year: "2026",
        status_filter: "all",
        project_nos: [],
        mu_nos: [],
        fc_niks: [],
        ff_nos: [],
        search: "",
      },
      filterOptions: {
        projects: [],
        management_units: [],
        fcs: [],
        ffs: [],
      },
      summary: {
        total_matched: 0,
        total_filtered: 0,
        complete_count: 0,
        incomplete_count: 0,
        unmatched_ids: [],
      },
      items: [],
      selectedItems: [],
      tableOptions: {
        page: 1,
        itemsPerPage: 50,
      },
      progressModal: {
        show: false,
        jobId: "",
      },
      mouTypeOptions: [
        { label: "MoU Sosialisasi Tanam (per Lahan)", value: "mou_sostam" },
        { label: "MoU Petani (per Petani)", value: "mou_farmer" },
      ],
      statusFilterOptions: [
        { label: "Semua Status", value: "all" },
        { label: "Hanya Lengkap (Siap Audit)", value: "complete_only" },
        { label: "Hanya Belum Lengkap / Draft", value: "incomplete_only" },
      ],
    };
  },
  computed: {
    programYearOptions() {
      const storeOptions = (this.$store.state.programYear && this.$store.state.programYear.options) || [];
      const valid = storeOptions.filter((y) => Number(y) >= 2026);
      return valid.length > 0 ? valid : ["2026"];
    },
    parsedPastedIds() {
      if (!this.pastedIdsRaw) return [];
      const parts = this.pastedIdsRaw
        .split(/[\r\n,;\s]+/)
        .map((s) => s.trim())
        .filter(Boolean);
      return Array.from(new Set(parts));
    },
    tableHeaders() {
      return [
        { text: "Petani", value: "farmer", sortable: false },
        { text: "Lahan / No. Sostam", value: "lahan", sortable: false },
        { text: "Project / MU", value: "project_mu", sortable: false },
        { text: "FC / FF", value: "fc_ff", sortable: false },
        { text: "Status Kelengkapan", value: "completeness", sortable: false },
      ];
    },
    canStartExport() {
      return (
        !this.startingExport &&
        this.selectedItems.length > 0 &&
        this.selectedItems.length <= this.maxItems
      );
    },
  },
  watch: {
    "tableOptions.page"(newVal, oldVal) {
      if (this.hasLoadedOnce && newVal !== oldVal) {
        this.runPreview(newVal);
      }
    },
    "tableOptions.itemsPerPage"(newVal, oldVal) {
      if (this.hasLoadedOnce && newVal !== oldVal) {
        this.runPreview(1);
      }
    },
  },
  mounted() {
    this.loadFilterOptions();
  },
  methods: {
    buildPreviewPayload(page, perPageOverride = null) {
      const base = {
        mou_type: this.filters.mou_type,
        program_year: this.filters.program_year,
        status_filter: this.filters.status_filter,
        page,
        per_page: perPageOverride || this.tableOptions.itemsPerPage || 50,
      };

      if (this.inputModeTab === 1) {
        return {
          ...base,
          pasted_ids: this.parsedPastedIds,
        };
      }

      return {
        ...base,
        project_nos: this.filters.project_nos,
        mu_nos: this.filters.mu_nos,
        fc_niks: this.filters.fc_niks,
        ff_nos: this.filters.ff_nos,
        search: this.filters.search,
      };
    },
    async loadFilterOptions() {
      this.loadingOptions = true;
      try {
        const res = await this.$_api.get("bulk-mou/filter-options", {
          program_year: this.filters.program_year,
          mu_nos: this.filters.mu_nos,
          fc_niks: this.filters.fc_niks,
        });
        if (res && res.data) {
          this.filterOptions = res.data;
        }
      } catch (err) {
        console.error("Gagal memuat filter options bulk MoU:", err);
      } finally {
        this.loadingOptions = false;
      }
    },
    onMouTypeOrYearChanged() {
      this.selectedItems = [];
      this.items = [];
      this.summary = {
        total_matched: 0,
        total_filtered: 0,
        complete_count: 0,
        incomplete_count: 0,
        unmatched_ids: [],
      };
      this.loadFilterOptions();
    },
    onMuOrFcChanged() {
      this.filters.ff_nos = [];
      this.loadFilterOptions();
    },
    resetFilters() {
      this.filters.project_nos = [];
      this.filters.mu_nos = [];
      this.filters.fc_niks = [];
      this.filters.ff_nos = [];
      this.filters.search = "";
      this.pastedIdsRaw = "";
      this.selectedItems = [];
      this.loadFilterOptions();
    },
    async runPreview(page = 1) {
      if (this.inputModeTab === 1 && this.parsedPastedIds.length === 0) {
        this.$_alert.error("Masukkan minimal 1 ID Lahan atau Kode Petani.");
        return;
      }

      this.loadingPreview = true;
      this.tableOptions.page = page;

      try {
        const res = await this.$_api.post(
          "bulk-mou/preview",
          this.buildPreviewPayload(page)
        );
        const data = res && res.data ? res.data : null;
        if (data) {
          this.summary = data.summary || this.summary;
          this.items = Array.isArray(data.items) ? data.items : [];
          this.hasLoadedOnce = true;

          if (
            this.inputModeTab === 1 &&
            this.items.length > 0 &&
            this.items.length <= this.maxItems &&
            page === 1
          ) {
            this.selectedItems = [...this.items];
          }
        }
      } catch (err) {
        console.error("Preview bulk MoU error:", err);
      } finally {
        this.loadingPreview = false;
      }
    },
    async selectFirst100() {
      this.loadingPreview = true;
      try {
        const res = await this.$_api.post(
          "bulk-mou/preview",
          this.buildPreviewPayload(1, this.maxItems)
        );
        const data = res && res.data ? res.data : null;
        if (data && Array.isArray(data.items)) {
          this.selectedItems = data.items.slice(0, this.maxItems);
        }
      } catch (err) {
        console.error("Gagal memilih 100 item teratas:", err);
      } finally {
        this.loadingPreview = false;
      }
    },
    async startBulkExport() {
      if (!this.canStartExport) return;

      const incompleteSelected = this.selectedItems.filter(
        (x) => !x.is_complete_audit
      ).length;

      const warningText =
        incompleteSelected > 0
          ? `Akan mengekspor ${this.selectedItems.length} MoU (${incompleteSelected} di antaranya belum lengkap/draft). Log audit legalitas akan dicatat untuk setiap dokumen.`
          : `Akan mengekspor ${this.selectedItems.length} MoU ke dalam paket ZIP. Log audit legalitas akan dicatat untuk setiap dokumen.`;

      const confirm = await this.$_alert.custom({
        title: "Mulai Bulk Export MoU?",
        text: warningText,
        icon: "info",
        showCancelButton: true,
        confirmButtonColor: "#17a2b8",
        cancelButtonColor: "#868e96",
        confirmButtonText: "Ya, Export ZIP!",
        cancelButtonText: "Batal",
      });

      if (!confirm.isConfirmed) return;

      this.startingExport = true;
      try {
        const payloadItems = this.selectedItems.map((item) => ({
          item_key: item.item_key,
          farmer_no: item.farmer_no,
          lahan_no: item.lahan_no || null,
          soc_no: item.soc_no || null,
          form_no: item.form_no || null,
          project_no: item.project_no || null,
        }));

        const res = await this.$_api.post("bulk-mou/start", {
          mou_type: this.filters.mou_type,
          program_year: this.filters.program_year,
          items: payloadItems,
        });

        const jobId = res && res.data ? res.data.job_id : "";
        if (!jobId) {
          this.$_alert.error("Gagal mendapatkan ID job export dari server.");
          return;
        }

        this.progressModal.jobId = jobId;
        this.progressModal.show = true;
      } catch (err) {
        console.error("Start bulk MoU error:", err);
      } finally {
        this.startingExport = false;
      }
    },
  },
};
</script>
