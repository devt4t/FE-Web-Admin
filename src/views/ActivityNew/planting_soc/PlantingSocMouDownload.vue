<template>
  <v-container class="py-8">
    <v-row justify="center">
      <v-col cols="12" md="7" lg="6">
        <v-card class="pa-4">
          <v-card-title class="d-flex align-center">
            <v-icon color="primary" class="mr-2">mdi-file-pdf-box</v-icon>
            <span>Unduh Dokumen MoU Sostam</span>
          </v-card-title>

          <v-card-text>
            <div class="mb-4 text-body-2">
              <div><strong>ID Lahan:</strong> {{ lahanNo || "-" }}</div>
              <div><strong>Kode Petani:</strong> {{ farmerNo || "-" }}</div>
              <div><strong>No Sostam:</strong> {{ socNo || "-" }}</div>
              <div><strong>Tahun Program:</strong> {{ programYear }}</div>
            </div>

            <div v-if="downloading" class="d-flex align-center my-4">
              <v-progress-circular indeterminate size="24" color="primary" class="mr-3" />
              <span>{{ statusMessage }}</span>
            </div>

            <v-alert v-else-if="errorMessage" type="error" dense outlined class="my-3">
              {{ errorMessage }}
            </v-alert>

            <v-alert v-else-if="downloaded" type="success" dense outlined class="my-3">
              <div>{{ statusMessage }}</div>
              <div class="text-caption mt-1">
                Pengunduhan tercatat di log audit legalitas.
              </div>
            </v-alert>

            <div class="d-flex flex-wrap mt-4">
              <v-btn
                color="primary"
                class="mr-2 mb-2"
                :disabled="downloading || !canDownload"
                @click="downloadMou"
              >
                <v-icon left small>mdi-download</v-icon>
                <span>{{ downloaded ? "Download Ulang MoU" : "Download MoU" }}</span>
              </v-btn>

              <v-btn outlined class="mb-2" @click="$router.push('/Dashboard')">
                <span>Kembali ke Dashboard</span>
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import axios from "axios";

export default {
  name: "planting-soc-mou-download",
  data() {
    return {
      downloading: false,
      downloaded: false,
      hasAutoTriggered: false,
      canDownload: false,
      statusMessage: "Menyiapkan dokumen MoU...",
      errorMessage: "",
    };
  },
  computed: {
    lahanNo() {
      return this.$route.query.lahan_no || "";
    },
    farmerNo() {
      return this.$route.query.farmer_no || "";
    },
    socNo() {
      return this.$route.query.soc_no || "";
    },
    programYear() {
      return this.$route.query.program_year || this.$store.state.tmpProgramYear || "";
    },
  },
  async mounted() {
    await this.initDownload();
  },
  methods: {
    async ensurePermissionLoaded() {
      if (this.$store.state.permission.length > 0 || localStorage.getItem("permission")) {
        return;
      }
      try {
        const res = await this.$_api.get("getEmployeeTaskRole_new");
        if (Array.isArray(res.role_task)) {
          this.$store.commit("set", ["permission", res.role_task, true]);
        }
      } catch {
        // ditangani oleh validasi permission di bawah
      }
    },
    async initDownload() {
      const token = this.$store.state.token || localStorage.getItem("token");
      if (!token) {
        this.$router.replace({ path: "/", query: { redirect: this.$route.fullPath } });
        return;
      }

      if (!this.lahanNo || !this.farmerNo) {
        this.errorMessage = "Parameter lahan_no dan farmer_no tidak lengkap.";
        return;
      }

      await this.ensurePermissionLoaded();

      const allowed =
        this.$_sys.isAllowed("sosialisasi-tanam-detail") ||
        this.$_sys.isAllowed("sosialisasi-tanam-list");

      if (!allowed) {
        this.errorMessage = "Akses ditolak: Anda tidak memiliki izin mengunduh MoU Sosialisasi Tanam.";
        return;
      }

      this.canDownload = true;
      if (!this.hasAutoTriggered) {
        this.hasAutoTriggered = true;
        await this.downloadMou();
      }
    },
    async downloadMou() {
      if (this.downloading || !this.canDownload) return;

      this.downloading = true;
      this.errorMessage = "";
      this.statusMessage = "Menyiapkan dokumen MoU dan mencatat log audit...";

      try {
        const payload = {
          farmer_no: this.farmerNo,
          lahan_no: this.lahanNo,
          ...(this.socNo ? { soc_no: this.socNo } : {}),
          ...(this.programYear ? { program_year: this.programYear } : {}),
        };

        const response = await this.$_api.post("sostam/mou/prepare-export", payload);
        if (!response || !response.data) {
          throw new Error("Data MoU tidak ditemukan di server.");
        }

        this.statusMessage = "Membuat file PDF MoU...";
        const exportRes = await axios({
          method: "post",
          url: `${this.$_config.baseUrlExport}export/mou/sostam/pdf`,
          data: response.data,
          responseType: "blob",
        });

        const url = window.URL.createObjectURL(new Blob([exportRes.data], { type: "application/pdf" }));
        const link = document.createElement("a");
        link.href = url;
        link.setAttribute("download", `MoU_Sostam_${this.lahanNo}.pdf`);
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        window.URL.revokeObjectURL(url);

        this.downloaded = true;
        this.statusMessage = "Dokumen MoU berhasil diunduh.";
      } catch (err) {
        console.error("Download MoU error:", err);
        this.errorMessage = err?.data?.message || err?.message || "Gagal mengunduh dokumen MoU.";
      } finally {
        this.downloading = false;
      }
    },
  },
};
</script>
