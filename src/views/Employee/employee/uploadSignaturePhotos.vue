<template>
  <v-dialog v-model="isOpen" max-width="760px" :persistent="loading">
    <v-card>
      <v-card-title class="d-flex justify-space-between align-center">
        <span class="text-h6">Bulk Upload Foto Tanda Tangan Employee</span>
        <v-btn icon @click="closeModal" :disabled="loading">
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </v-card-title>

      <v-card-text class="pt-2">
        <v-alert type="info" dense text class="mb-3">
          Format nama file wajib menggunakan <strong>NIK Employee</strong> (contoh:
          <code>2021001.png</code> atau <code>2021001.jpg</code>). Anda dapat memilih banyak foto
          sekaligus atau mengunggah 1 file <code>.zip</code> yang berisi foto-foto tersebut.
        </v-alert>

        <div
          class="text-center border p-5 d-flex flex-column align-center justify-center cursor-pointer"
          style="border-style: dashed !important; border-radius: 8px;"
          @click="!loading && $refs.signatureFiles.click()"
        >
          <v-icon size="40" color="primary">mdi-file-image-plus-outline</v-icon>
          <p class="mt-2 mb-1 font-weight-medium">
            Klik untuk memilih foto tanda tangan (multi-file) atau file .zip
          </p>
          <span class="text-caption grey--text">
            Mendukung .png, .jpg, .jpeg, .webp, .zip (maks. 5 MB per foto)
          </span>
          <input
            ref="signatureFiles"
            type="file"
            class="d-none"
            multiple
            accept=".png,.jpg,.jpeg,.webp,.zip"
            @change="handleFilesChange"
          />
        </div>

        <div v-if="loading" class="mt-4">
          <div class="d-flex justify-space-between text-caption mb-1">
            <span>{{ progressText }}</span>
            <span>{{ uploadedCount }} / {{ items.length }}</span>
          </div>
          <v-progress-linear :value="progressPercent" height="8" rounded color="primary" />
        </div>

        <div v-if="items.length > 0" class="mt-4">
          <div class="d-flex justify-space-between align-center mb-2">
            <span class="font-weight-bold">
              {{ items.length }} foto siap di-upload
            </span>
            <v-btn small text color="error" @click="clearItems" :disabled="loading">
              Kosongkan Daftar
            </v-btn>
          </div>

          <v-simple-table dense fixed-header height="300px">
            <template v-slot:default>
              <thead>
                <tr>
                  <th>Preview</th>
                  <th>NIK</th>
                  <th>Nama File</th>
                  <th>Ukuran</th>
                  <th>Status</th>
                  <th class="text-right">Aksi</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(item, idx) in items" :key="item.id">
                  <td class="py-1">
                    <img
                      :src="item.previewUrl"
                      alt="Preview"
                      style="max-width: 80px; max-height: 40px; object-fit: contain; border: 1px solid #e0e0e0; border-radius: 4px; background: #fff;"
                    />
                  </td>
                  <td class="font-weight-bold">{{ item.nik }}</td>
                  <td class="text-truncate" style="max-width: 180px;">{{ item.fileName }}</td>
                  <td>{{ formatSize(item.file.size) }}</td>
                  <td>
                    <v-chip
                      x-small
                      :color="statusColor(item.status)"
                      text-color="white"
                    >
                      {{ statusLabel(item.status) }}
                    </v-chip>
                  </td>
                  <td class="text-right">
                    <v-btn icon x-small @click="removeItem(idx)" :disabled="loading">
                      <v-icon small color="error">mdi-delete</v-icon>
                    </v-btn>
                  </td>
                </tr>
              </tbody>
            </template>
          </v-simple-table>
        </div>

        <v-alert v-if="notFoundNiks.length > 0" type="warning" dense text class="mt-3 mb-0">
          NIK berikut tidak ditemukan di database Employee:
          <strong>{{ notFoundNiks.join(", ") }}</strong>
        </v-alert>
      </v-card-text>

      <v-card-actions>
        <v-spacer />
        <v-btn text color="grey darken-1" @click="closeModal" :disabled="loading">Batal</v-btn>
        <v-btn
          color="primary"
          @click="submitBulkUpload"
          :loading="loading"
          :disabled="items.length === 0 || loading"
        >
          Upload & Simpan ({{ items.length }})
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script>
import JSZip from "jszip";

const ALLOWED_IMAGE_EXT = ["png", "jpg", "jpeg", "webp"];
const MAX_FILE_BYTES = 5 * 1024 * 1024;

export default {
  name: "upload-signature-photos",
  props: {
    dataKey: {
      type: Number,
      default: 0,
    },
  },
  data() {
    return {
      isOpen: false,
      loading: false,
      items: [],
      uploadedCount: 0,
      progressText: "",
      notFoundNiks: [],
    };
  },
  computed: {
    progressPercent() {
      if (this.items.length === 0) return 0;
      return Math.round((this.uploadedCount / this.items.length) * 100);
    },
  },
  watch: {
    dataKey(val) {
      if (val > 0) {
        this.resetState();
        this.isOpen = true;
      }
    },
  },
  beforeDestroy() {
    this.revokePreviews();
  },
  methods: {
    resetState() {
      this.revokePreviews();
      this.items = [];
      this.uploadedCount = 0;
      this.progressText = "";
      this.notFoundNiks = [];
      this.loading = false;
    },
    revokePreviews() {
      for (const item of this.items) {
        if (item.previewUrl) URL.revokeObjectURL(item.previewUrl);
      }
    },
    closeModal() {
      if (this.loading) return;
      this.resetState();
      this.isOpen = false;
    },
    clearItems() {
      this.revokePreviews();
      this.items = [];
      this.notFoundNiks = [];
    },
    removeItem(idx) {
      const [removed] = this.items.splice(idx, 1);
      if (removed && removed.previewUrl) URL.revokeObjectURL(removed.previewUrl);
    },
    parseNikAndExt(fileName) {
      const baseName = String(fileName || "").split("/").pop().split("\\").pop();
      const dotIdx = baseName.lastIndexOf(".");
      if (dotIdx <= 0) return null;
      const nik = baseName.slice(0, dotIdx).trim();
      const ext = baseName.slice(dotIdx + 1).toLowerCase();
      if (!nik || !ALLOWED_IMAGE_EXT.includes(ext)) return null;
      return { nik, ext, baseName };
    },
    addImageFile(file, fileNameOverride = null) {
      const parsed = this.parseNikAndExt(fileNameOverride || file.name);
      if (!parsed) return { skipped: "format" };
      if (file.size > MAX_FILE_BYTES) return { skipped: "size" };

      const existingIdx = this.items.findIndex((x) => x.nik === parsed.nik);
      const entry = {
        id: `${parsed.nik}_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`,
        nik: parsed.nik,
        fileName: parsed.baseName,
        file,
        previewUrl: URL.createObjectURL(file),
        status: "ready",
        uploadedPath: null,
      };

      if (existingIdx >= 0) {
        if (this.items[existingIdx].previewUrl) {
          URL.revokeObjectURL(this.items[existingIdx].previewUrl);
        }
        this.$set(this.items, existingIdx, entry);
      } else {
        this.items.push(entry);
      }
      return { skipped: null };
    },
    async handleFilesChange(event) {
      const selected = Array.from(event.target.files || []);
      if (selected.length === 0) return;

      this.notFoundNiks = [];
      let skippedFormat = 0;
      let skippedSize = 0;

      for (const file of selected) {
        const lower = file.name.toLowerCase();
        if (lower.endsWith(".zip")) {
          try {
            const zip = await JSZip.loadAsync(file);
            const entries = Object.values(zip.files);
            for (const entry of entries) {
              if (entry.dir || entry.name.startsWith("__MACOSX/")) continue;
              const parsed = this.parseNikAndExt(entry.name);
              if (!parsed) {
                skippedFormat++;
                continue;
              }
              const blob = await entry.async("blob");
              const mime = parsed.ext === "jpg" ? "image/jpeg" : `image/${parsed.ext}`;
              const extractedFile = new File([blob], parsed.baseName, { type: mime });
              const res = this.addImageFile(extractedFile, parsed.baseName);
              if (res.skipped === "size") skippedSize++;
              else if (res.skipped === "format") skippedFormat++;
            }
          } catch (err) {
            console.error("Gagal ekstrak zip:", err);
            this.$_alert.error(`Gagal membaca file zip: ${file.name}`);
          }
        } else {
          const res = this.addImageFile(file);
          if (res.skipped === "size") skippedSize++;
          else if (res.skipped === "format") skippedFormat++;
        }
      }

      if (skippedFormat > 0 || skippedSize > 0) {
        const notes = [];
        if (skippedFormat > 0) notes.push(`${skippedFormat} file format tidak valid`);
        if (skippedSize > 0) notes.push(`${skippedSize} file melebihi 5 MB`);
        this.$_alert.warning(`Sebagian file dilewati: ${notes.join(", ")}.`);
      }

      if (this.$refs.signatureFiles) {
        this.$refs.signatureFiles.value = "";
      }
    },
    async uploadSingleItem(item) {
      item.status = "uploading";
      try {
        const param = {
          nama: `${item.nik}_${Date.now()}`,
          dir: "images",
          type: "photo",
          fileToUpload: item.file,
        };
        const responseName = await this.$_api.upload("employees/upload.php", param);
        item.uploadedPath = `employees/${responseName}`;
        item.status = "uploaded";
      } catch (err) {
        console.error(`Gagal upload TTD ${item.nik}:`, err);
        item.status = "failed";
      } finally {
        this.uploadedCount++;
      }
    },
    async runWithPool(tasks, concurrency = 5) {
      let cursor = 0;
      const workers = Array.from({ length: Math.min(concurrency, tasks.length) }, async () => {
        while (cursor < tasks.length) {
          const idx = cursor++;
          await tasks[idx]();
        }
      });
      await Promise.all(workers);
    },
    async submitBulkUpload() {
      if (this.loading || this.items.length === 0) return;
      this.loading = true;
      this.uploadedCount = 0;
      this.notFoundNiks = [];
      this.progressText = "Mengunggah foto tanda tangan ke server asset...";

      try {
        const tasks = this.items.map((item) => () => this.uploadSingleItem(item));
        await this.runWithPool(tasks, 5);

        const uploadedEntries = this.items
          .filter((item) => item.status === "uploaded" && item.uploadedPath)
          .map((item) => ({ nik: item.nik, signature: item.uploadedPath }));

        if (uploadedEntries.length === 0) {
          this.$_alert.error("Semua foto gagal diunggah ke server asset.");
          return;
        }

        this.progressText = "Menyimpan data tanda tangan ke database Employee...";
        const chunkSize = 200;
        let totalUpdated = 0;
        const missingNiks = [];

        for (let i = 0; i < uploadedEntries.length; i += chunkSize) {
          const chunk = uploadedEntries.slice(i, i + chunkSize);
          const res = await this.$_api.post("employees/bulk-update/signature", {
            data: chunk,
          });
          totalUpdated += Number(res?.updated_count || 0);
          if (Array.isArray(res?.not_found_niks)) {
            missingNiks.push(...res.not_found_niks);
          }
        }

        this.notFoundNiks = missingNiks;
        const failedUploads = this.items.filter((x) => x.status === "failed").length;

        if (missingNiks.length === 0 && failedUploads === 0) {
          this.$_alert.success(`Berhasil memperbarui tanda tangan untuk ${totalUpdated} employee.`);
          this.$emit("refresh");
          this.isOpen = false;
          this.resetState();
        } else {
          this.$_alert.warning(
            `Selesai: ${totalUpdated} employee diperbarui, ${missingNiks.length} NIK tidak ditemukan, ${failedUploads} gagal upload.`
          );
          if (totalUpdated > 0) this.$emit("refresh");
        }
      } catch (err) {
        console.error("Bulk update signature error:", err);
        this.$_alert.error(
          err?.data?.message || err?.response?.data?.message || "Gagal menyimpan bulk tanda tangan."
        );
      } finally {
        this.loading = false;
        this.progressText = "";
      }
    },
    formatSize(bytes) {
      if (bytes < 1024) return `${bytes} B`;
      if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`;
      return `${(bytes / (1024 * 1024)).toFixed(2)} MB`;
    },
    statusColor(status) {
      if (status === "uploaded") return "success";
      if (status === "uploading") return "info";
      if (status === "failed") return "error";
      return "grey";
    },
    statusLabel(status) {
      if (status === "uploaded") return "Terunggah";
      if (status === "uploading") return "Mengunggah...";
      if (status === "failed") return "Gagal";
      return "Siap";
    },
  },
};
</script>
