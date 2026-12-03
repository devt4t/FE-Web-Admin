<template>
  <div>
    <geko-base-crud ref="crudEmployee" :config="config" @create-success="onCreateSuccess">
      <!-- :hideCreate="!['4', '13'].includes($store.state.User.role)"
    :hideUpdate="!['4', '13'].includes($store.state.User.role)" -->
      <template v-slot:list-indicator="{ item }">
        <div class="indicator-wrapper pt-1">
          <div class="indicator" :class="{
            info: item.job_status == 'Training',
            success: item.job_status == 'Active',
          }"></div>
        </div>
      </template>

      <template v-slot:create-signature="{ formData }">
        <v-col md="6">
          <geko-input v-model="formData.signature" :item="{
            label: 'Tanda Tangan',
            type: 'upload',
            validation: [],
            api: 'employees/upload.php',
            directory: 'images',
            upload_type: 'image/*',
            setter: 'signature',
            view_data: 'signature',
            option: {
              label_hint: 'Klik gambar untuk memilih berkas yang akan diunggah',
              max_size: 5,
              multiple: false,
            },
          }" />
        </v-col>
      </template>

      <template v-slot:update-signature="{ formData }">
        <v-col md="6">
          <geko-input :value="formData.signature === '-' ? null : formData.signature"
            @input="$set(formData, 'signature', $event)" :item="{
              label: 'Tanda Tangan',
              type: 'upload',
              validation: [],
              api: 'employees/upload.php',
              directory: 'images',
              upload_type: 'image/*',
              setter: 'signature',
              view_data: 'signature',
              option: {
                label_hint: 'Klik gambar untuk memilih berkas yang akan diunggah',
                max_size: 5,
                multiple: false,
              },
            }" />
        </v-col>
      </template>

      <template v-slot:detail-signature="{ item }">
        <div v-if="item.signature && item.signature !== '-'">
          <img :src="`${$_config.baseUrlUpload}/${item.signature}`" alt="Tanda Tangan"
            style="max-width: 250px; max-height: 150px; object-fit: contain; border-radius: 6px; border: 1px solid #e0e0e0;" />
        </div>
        <span v-else>-</span>
      </template>

      <template v-slot:list-after-filter>
        <div v-if="canUploadSignature">
          <v-btn variant="primary" @click="uploadSignaturePhotos++">
            <v-icon>mdi-upload-multiple</v-icon>
            <span>Upload Tanda Tangan</span>
          </v-btn>
        </div>
        <upload-signature-photos :data-key="uploadSignaturePhotos" @refresh="onRefreshList" />
      </template>
    </geko-base-crud>

  </div>
</template>

<script>
import employeeConfig from "./employeeConfig";
import uploadSignaturePhotos from "./uploadSignaturePhotos";

export default {
  name: "crud-employee-v2",
  components: {
    uploadSignaturePhotos,
  },
  watch: {},
  mounted() {
    this.$set(this.config, "update_ext_payload", {
      id: this.$route.query.id,
    });
  },
  computed: {
    canUploadSignature() {
      const userRoles = String(this.$store.state.User.role || '');
      return ["13", "4", "3"].includes(userRoles);
    }
  },
  data() {
    return {
      config: {
        title: "Employee",
        // program_year: {
        //     show: false,
        //     model: "2024",
        // },
        model_api: null,
        getter: "getEmployeeList_new",
        setter: "AddEmployee",
        search_key: "search",
        // getterDataKey: "data.result.data",
        // pagination: false,
        // setter_ext_payload: {
        //     project_modul: 'environment',
        // },
        update: "EditEmployee",
        update_ext_payload: {},
        globalFilter: {
          // project_purpose: {
          //   setter: "purpose_code",
          // },
          program_year: {
            setter: "program_year",
          },
        },
        delete: "deleteEmployeeData_new",
        deleteLabel: "employee_no", // field yang dikirim ke API atau lewat API payload nya
        deleteKey: "nik", // field untuk Key yang sesuai di kolom table
        // delete_ext_payload: {
        //     delete_type: "hard_delete",
        //     project_modul: 'environment',
        // },
        pk_field: null,
        // filter_api: {
        //     project_modul: 'environment',
        // },

        formOption: {
          sort: [
            "name",
            "alias",
            "ktp_no",
            "blood_type",
            "religion",
            "marrital",
            "gender",
            "birthplace",
            "birthday",
            "phone",
            "address",
            "village",
            "zip_code",
            "kecamatan",
            "city",
            "province",
            "signature",
            "nik",
            "position_no",
            "email",
            "npwp",
            "bpjs_kesehatan_no",
            "bpjs_tenagakerja_no",
            "bank_account",
            "bank_name",
            "bank_branch",
          ],
        },
        permission: {
          create: "employee-create",
          read: "employee-list",
          update: "employee-update",
          detail: "employee-detail",
          lookup: "employee-lookup",
          delete: "employee-delete",
        },
        slave: [],
        fields: employeeConfig,
        // editanku untuk menampilkan custom alert
        formConfig: {
          hideCreateAlert: true,
        },
      },
      uploadSignaturePhotos: 0,
    };
  },
  methods: {
    onCreateSuccess() {
      this.$_alert.success(null, "Employee berhasil ditambahkan dan akun user telah dibuat!");
    },
    onRefreshList() {
      if (this.$refs.crudEmployee && typeof this.$refs.crudEmployee.onRefresh === "function") {
        this.$refs.crudEmployee.onRefresh();
      }
    },
  },
};
</script>
