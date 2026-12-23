<template>
  <v-dialog v-model="dialogOpen" persistent max-width="560">
    <v-card class="rounded-xl">
      <v-card-title class="d-flex align-center justify-space-between">
        <div class="d-flex align-center">
          <v-icon color="primary" class="mr-2">mdi-file-excel-outline</v-icon>
          <span class="text-h6 font-weight-bold">Proses Export Excel</span>
        </div>
        <v-btn
          icon
          small
          :disabled="isActiveState && !cancelling"
          @click="closeModal"
        >
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </v-card-title>

      <v-divider />

      <v-card-text class="pt-4">
        <v-alert v-if="status === 'QUEUED'" type="info" dense outlined class="mb-4">
          Permintaan masuk antrean server export (Posisi:
          <strong>#{{ queuePosition || 1 }}</strong>).
        </v-alert>

        <v-alert v-else-if="status === 'PROCESSING'" type="info" dense outlined class="mb-4">
          Sedang menulis file Excel ({{ processed }} / {{ total }} baris)...
          <div class="text-caption mt-1">
            Jangan tutup tab ini sebelum unduhan dimulai.
          </div>
        </v-alert>

        <v-alert v-else-if="status === 'READY'" type="success" dense outlined class="mb-4">
          File Excel siap diunduh ({{ total }} baris). File sementara di server
          otomatis dihapus setelah unduhan tuntas.
        </v-alert>

        <v-alert v-else-if="status === 'FAILED'" type="error" dense outlined class="mb-4">
          {{ errorMessage || "Proses export gagal." }}
        </v-alert>

        <v-alert v-else-if="status === 'CANCELLED'" type="warning" dense outlined class="mb-4">
          Proses export dibatalkan.
        </v-alert>

        <div class="mb-3">
          <div class="d-flex justify-space-between text-caption mb-1">
            <span>Progress Baris</span>
            <span>{{ progressPercent }}% ({{ processed }} / {{ total }})</span>
          </div>
          <v-progress-linear
            :value="progressPercent"
            :indeterminate="status === 'QUEUED'"
            :color="progressColor"
            height="12"
            rounded
          />
        </div>

        <v-chip v-if="fileSizeLabel" small outlined>
          Ukuran File: {{ fileSizeLabel }}
        </v-chip>
      </v-card-text>

      <v-divider />

      <v-card-actions class="px-4 py-3 justify-end">
        <v-btn
          v-if="isActiveState"
          color="warning"
          outlined
          :loading="cancelling"
          @click="cancelJob"
        >
          Batalkan Proses
        </v-btn>

        <v-btn
          v-if="status === 'READY' && downloadUrl"
          color="primary"
          @click="triggerDownload"
        >
          <v-icon left small>mdi-download</v-icon>
          Download Excel
        </v-btn>

        <v-btn v-if="!isActiveState" text @click="closeModal">
          Tutup
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script>
export default {
  name: "ProgressDistribusiModal",
  props: {
    show: { type: Boolean, default: false },
    jobId: { type: String, default: "" },
    totalExpected: { type: Number, default: 0 },
  },
  data() {
    return {
      status: "QUEUED",
      queuePosition: 1,
      processed: 0,
      total: 0,
      fileName: "",
      fileSizeBytes: 0,
      downloadToken: "",
      errorMessage: "",
      pollTimer: null,
      cancelling: false,
      hasAutoDownloaded: false,
    };
  },
  computed: {
    dialogOpen: {
      get() {
        return this.show;
      },
      set(val) {
        if (!val) this.closeModal();
      },
    },
    isActiveState() {
      return ["QUEUED", "PROCESSING"].includes(this.status);
    },
    progressPercent() {
      if (!this.total) return 0;
      return Math.min(100, Math.round((this.processed / this.total) * 100));
    },
    progressColor() {
      if (this.status === "FAILED") return "error";
      if (this.status === "CANCELLED") return "warning";
      if (this.status === "READY") return "success";
      return "primary";
    },
    fileSizeLabel() {
      if (!this.fileSizeBytes) return "";
      const mb = this.fileSizeBytes / (1024 * 1024);
      if (mb >= 1) return `${mb.toFixed(2)} MB`;
      return `${Math.max(1, Math.round(this.fileSizeBytes / 1024))} KB`;
    },
    downloadUrl() {
      if (!this.jobId || !this.downloadToken) return "";
      const base = String(this.$_config.baseUrlExport || "").replace(/\/+$/, "");
      return `${base}/export/progress-distribusi/download/${encodeURIComponent(
        this.jobId
      )}?token=${encodeURIComponent(this.downloadToken)}`;
    },
  },
  watch: {
    show(val) {
      if (val && this.jobId) {
        this.resetState();
        this.pollStatus();
      } else {
        this.stopPolling();
      }
    },
  },
  beforeDestroy() {
    this.stopPolling();
  },
  methods: {
    resetState() {
      this.stopPolling();
      this.status = "QUEUED";
      this.queuePosition = 1;
      this.processed = 0;
      this.total = this.totalExpected || 0;
      this.fileName = "";
      this.fileSizeBytes = 0;
      this.downloadToken = "";
      this.errorMessage = "";
      this.cancelling = false;
      this.hasAutoDownloaded = false;
    },
    stopPolling() {
      if (this.pollTimer) {
        clearTimeout(this.pollTimer);
        this.pollTimer = null;
      }
    },
    async pollStatus() {
      if (!this.show || !this.jobId) return;

      try {
        const res = await this.$_api.get(`progress-distribusi/status/${this.jobId}`);
        const data = res && res.data ? res.data : null;
        if (data) {
          this.status = data.status;
          this.queuePosition = data.queue_position || 0;
          this.processed = data.processed || 0;
          this.total = data.total || this.totalExpected || 0;
          this.fileName = data.file_name || "";
          this.fileSizeBytes = data.file_size_bytes || 0;
          this.downloadToken = data.download_token || "";
          this.errorMessage = data.error_message || "";
        }

        if (this.status === "READY" && !this.hasAutoDownloaded) {
          this.hasAutoDownloaded = true;
          this.triggerDownload();
        }
      } catch (err) {
        this.status = "FAILED";
        this.errorMessage =
          (err && err.data && err.data.message) ||
          "Gagal memantau status export.";
      }

      if (this.show && this.isActiveState) {
        this.pollTimer = setTimeout(() => this.pollStatus(), 2500);
      }
    },
    triggerDownload() {
      if (!this.downloadUrl) return;
      const link = document.createElement("a");
      link.href = this.downloadUrl;
      if (this.fileName) {
        link.setAttribute("download", this.fileName);
      }
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
    },
    async cancelJob() {
      if (!this.jobId || this.cancelling) return;
      this.cancelling = true;
      try {
        await this.$_api.post(`progress-distribusi/cancel/${this.jobId}`, {});
        await this.pollStatus();
      } catch (err) {
        this.$_alert.error("Gagal membatalkan proses export.");
      } finally {
        this.cancelling = false;
      }
    },
    closeModal() {
      this.stopPolling();
      this.$emit("close");
    },
  },
};
</script>
