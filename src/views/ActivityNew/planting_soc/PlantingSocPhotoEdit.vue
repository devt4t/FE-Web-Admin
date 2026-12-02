<template>
  <v-dialog v-model="isOpen" width="60%" persistent>
    <v-card>
      <v-card-title class="d-flex justify-space-between align-center">
        <span>{{ hasExistingPhoto ? 'Edit Foto Absensi/Dokumentasi Sostam' : 'Upload Foto Absensi/Dokumentasi Sostam'
          }}</span>
        <v-btn icon @click="onCancel" :disabled="loading">
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </v-card-title>

      <v-card-text class="pt-3">
        <ValidationObserver ref="photoForm" v-slot="{ handleSubmit }" v-if="isOpen && socData" :key="dataKey">
          <form @submit.prevent="handleSubmit(onSubmit)" autocomplete="off">
            <v-row>
              <v-col cols="12" class="pb-0">
                <div class="text-body-2 grey--text text--darken-1 mb-2">
                  No. Sostam: <strong>{{ socData.soc_no }}</strong>
                </div>
              </v-col>

              <v-col cols="12">
                <geko-input v-model="formData.fc_signature" :item="{
                  label: 'Foto Tanda Tangan FC',
                  validation: ['required'],
                  type: 'upload',
                  api: 'planting-socs/upload.php',
                  directory: 'images',
                  upload_type: 'image/*',
                  setter: 'fc_signature',
                  view_data: 'fc_signature',
                  option: {
                    label_hint: 'Klik gambar untuk memilih berkas foto yang akan diunggah',
                    max_size: 5,
                    multiple: false,
                  },
                }" />
              </v-col>

              <v-col cols="12">
                <geko-input v-model="formData.absent1" :item="{
                  label: 'Foto Absensi/Dokumentasi',
                  validation: ['required'],
                  type: 'upload',
                  api: 'planting-socs/upload.php',
                  directory: 'images',
                  upload_type: 'image/*',
                  require_gps: true,
                  setter: 'absent1',
                  view_data: 'absent1',
                  option: {
                    label_hint: 'Klik gambar untuk memilih berkas foto ber-geotag yang akan diunggah',
                    max_size: 5,
                    max: 5,
                    multiple: true,
                  },
                }" />
              </v-col>

              <v-col cols="12">
                <geko-input v-model="formData.absent2" :item="{
                  label: 'Foto Absensi/Dokumentasi 2 (Opsional)',
                  validation: [],
                  type: 'upload',
                  api: 'planting-socs/upload.php',
                  directory: 'images',
                  upload_type: 'image/*',
                  require_gps: true,
                  setter: 'absent2',
                  view_data: 'absent2',
                  option: {
                    label_hint: 'Klik gambar untuk memilih berkas foto ber-geotag tambahan (opsional)',
                    max_size: 5,
                    max: 5,
                    multiple: true,
                  },
                }" />
              </v-col>
            </v-row>

            <div class="d-flex flex-row justify-content-end mt-4">
              <v-btn variant="light" @click="onCancel" :disabled="loading">Batal</v-btn>
              <v-btn class="ml-2" variant="primary" type="submit" :disabled="loading">
                <v-progress-circular v-if="loading" indeterminate size="18" class="mr-2"></v-progress-circular>
                <v-icon v-else left small>mdi-content-save-outline</v-icon>
                <span>Simpan Foto</span>
              </v-btn>
            </div>
          </form>
        </ValidationObserver>
      </v-card-text>
    </v-card>
  </v-dialog>
</template>

<script>
export default {
  name: "planting-soc-photo-edit",
  props: {
    data: {
      required: false,
      default: null,
    },
    dataKey: {
      required: true,
      type: Number,
      default: 0,
    },
  },
  data() {
    return {
      isOpen: false,
      loading: false,
      socData: null,
      formData: {
        fc_signature: '',
        absent1: [],
        absent2: [],
      },
    };
  },
  computed: {
    hasExistingPhoto() {
      return Boolean(this.socData && this.socData.absent && this.socData.fc_signature);
    },
  },
  watch: {
    dataKey(val) {
      if (val > 0 && this.data) {
        this.socData = this.data;
        this.formData = {
          fc_signature: this.data.fc_signature ? String(this.data.fc_signature).trim() : "",
          absent1: this.parsePhotos(this.data.absent),
          absent2: this.parsePhotos(this.data.absent2),
        };
        this.isOpen = true;
      }
    },
  },
  methods: {
    parsePhotos(val) {
      if (!val) return [];
      if (Array.isArray(val)) return val.map((item) => String(item).trim()).filter(Boolean);
      return String(val)
        .split(",")
        .map((item) => item.trim())
        .filter(Boolean);
    },
    onCancel() {
      if (this.loading) return;
      this.isOpen = false;
      this.socData = null;
      this.formData = {
        fc_signature: '',
        absent1: [],
        absent2: [],
      };
    },
    async onSubmit() {
      if (this.loading || !this.socData) return;

      const fcSignature = String(this.formData.fc_signature || "").trim();
      const absent1List = this.parsePhotos(this.formData.absent1);
      const absent2List = this.parsePhotos(this.formData.absent2);

      if(!fcSignature){
        this.$_alert.error("Foto Tanda Tangan FC wajib diunggah");
        return;
      }

      if (absent1List.length === 0) {
        this.$_alert.error("Foto Absensi 1 wajib diunggah.");
        return;
      }

      this.loading = true;
      const payload = {
        soc_no: this.socData.soc_no,
        program_year: String(this.socData.program_year || this.$store.state.tmpProgramYear || ""),
        fc_signature: fcSignature,
        absent: absent1List.join(","),
        absent2: absent2List.length > 0 ? absent2List.join(",") : null,
      };

      await this.$_api
        .post("sostam/photo/update", payload)
        .then(() => {
          this.$_alert.success("Foto tanda tangan FC dan dokumentasi sostam berhasil diperbarui");
          this.isOpen = false;
          this.socData = null;
          this.$emit("success", true);
        })
        .catch((err) => {
          if (err && err.status && ![400, 422, 500, 401].includes(err.status)) {
            this.$_alert.error(err.data?.message || "Gagal memperbarui foto absensi sostam");
          }
        })
        .finally(() => {
          this.loading = false;
        });
    },
  },
};
</script>
