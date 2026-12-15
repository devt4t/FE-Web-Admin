<template>
  <v-dialog v-model="dialogOpen" persistent max-width="620">
    <v-card class="rounded-xl">
      <v-card-title class="d-flex align-center justify-space-between">
        <div class="d-flex align-center">
          <v-icon color="primary" class="mr-2">mdi-file-pdf-box</v-icon>
          <span class="text-h6 font-weight-bold">Proses Bulk Export MoU</span>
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
        <v-alert
          v-if="status === 'QUEUED'"
          type="info"
          dense
          outlined
          class="mb-4"
        >
          <div>
            Permintaan masuk antrean server export (Posisi antrean:
            <strong>#{{ queuePosition || 1 }}</strong>).
          </div>
          <div class="text-caption mt-1">
            Server memproses 1 paket bulk dalam satu waktu agar export lain
            tetap stabil.
          </div>
        </v-alert>

        <v-alert
          v-else-if="status === 'PROCESSING'"
          type="info"
          dense
          outlined
          class="mb-4"
        >
          <div>
            Sedang membuat PDF & mengemas ZIP ({{ processed }} / {{ total }}
            dokumen)...
          </div>
          <div class="text-caption mt-1">
            Jangan tutup tab ini sebelum proses unduhan ZIP selesai.
          </div>
        </v-alert>

        <v-alert
          v-else-if="status === 'READY'"
          type="success"
          dense
          outlined
          class="mb-4"
        >
          <div>
            Paket ZIP selesai dibuat ({{ successCount }} berhasil
            <span v-if="failedCount > 0">, {{ failedCount }} gagal</span>).
          </div>
          <div class="text-caption mt-1">
            File ZIP otomatis dihapus dari server segera setelah unduhan
            tuntas.
          </div>
        </v-alert>

        <v-alert
          v-else-if="status === 'FAILED'"
          type="error"
          dense
          outlined
          class="mb-4"
        >
          {{ errorMessage || "Proses bulk export MoU gagal." }}
        </v-alert>

        <v-alert
          v-else-if="status === 'CANCELLED'"
          type="warning"
          dense
          outlined
          class="mb-4"
        >
          Proses bulk export dibatalkan.
        </v-alert>

        <div class="mb-3">
          <div class="d-flex justify-space-between text-caption mb-1">
            <span>Progress Dokumen</span>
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

        <div class="d-flex flex-wrap text-body-2 mb-3">
          <v-chip small color="success" outlined class="mr-2 mb-1">
            Sukses: {{ successCount }}
          </v-chip>
          <v-chip
            v-if="failedCount > 0"
            small
            color="error"
            outlined
            class="mr-2 mb-1"
          >
            Gagal: {{ failedCount }}
          </v-chip>
          <v-chip v-if="fileSizeLabel" small outlined class="mb-1">
            Ukuran ZIP: {{ fileSizeLabel }}
          </v-chip>
        </div>

        <div v-if="failedItems.length > 0" class="mt-3">
          <div class="text-subtitle-2 font-weight-bold error--text mb-1">
            Daftar Item Gagal ({{ failedItems.length }})
          </div>
          <v-simple-table dense class="grey lighten-5 rounded">
            <thead>
              <tr>
                <th>Key / Lahan</th>
                <th>Alasan Error</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(errItem, idx) in failedItems" :key="idx">
                <td>{{ errItem.lahan_no || errItem.item_key }}</td>
                <td>{{ errItem.error }}</td>
              </tr>
            </tbody>
          </v-simple-table>
        </div>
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
          Download ZIP
        </v-btn>

        <v-btn
          v-if="!isActiveState"
          text
          @click="closeModal"
        >
          Tutup
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script>
export default {
  name: "BulkMouExportModal",
  props: {
    show: {
      type: Boolean,
      default: false,
    },
    jobId: {
      type: String,
      default: "",
    },
    totalSelected: {
      type: Number,
      default: 0,
    },
  },
  data() {
    return {
      status: "QUEUED",
      queuePosition: 1,
      processed: 0,
      total: 0,
      successCount: 0,
      failedCount: 0,
      failedItems: [],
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
        if (!val) {
          this.closeModal();
        }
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
      return `${base}/export/bulk-mou/download/${encodeURIComponent(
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
      this.total = this.totalSelected || 0;
      this.successCount = 0;
      this.failedCount = 0;
      this.failedItems = [];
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
        const res = await this.$_api.get(`bulk-mou/status/${this.jobId}`);
        const data = res && res.data ? res.data : null;
        if (data) {
          this.status = data.status;
          this.queuePosition = data.queue_position || 0;
          this.processed = data.processed || 0;
          this.total = data.total || this.totalSelected || 0;
          this.successCount = data.success_count || 0;
          this.failedCount = data.failed_count || 0;
          this.failedItems = Array.isArray(data.failed_items)
            ? data.failed_items
            : [];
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
          "Gagal memantau status job export.";
      }

      if (this.show && this.isActiveState) {
        this.pollTimer = setTimeout(() => this.pollStatus(), 3000);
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
        await this.$_api.post(`bulk-mou/cancel/${this.jobId}`, {});
        await this.pollStatus();
      } catch (err) {
        this.$_alert.error("Gagal membatalkan proses bulk export.");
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
