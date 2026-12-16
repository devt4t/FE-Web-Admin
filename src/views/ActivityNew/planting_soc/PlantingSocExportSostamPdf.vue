<template>
    <v-dialog v-model="isOpen" width="50%">
        <template v-slot:default="{ isActive }">
            <v-card>
                <v-card-title>
                    <span>Export PDF Sostam by Field Facilitator</span>
                </v-card-title>

                <v-card-text class="farmer-assign-wrapper mt-3">
                    <ValidationObserver ref="firstForm" v-slot="{ handleSubmit }">
                        <form @submit.prevent="handleSubmit(onSubmit)" autocomplete="off">
                            <v-row>
                                <v-col lg="12">
                                    <geko-input v-model="ffNo" :item="{
                                        label: 'Field Facilitator',
                                        placeholder: 'Pilih Field Facilitator',
                                        type: 'select',
                                        validation: ['required'],
                                        api: 'GetFFAllWeb_new',
                                        param: {
                                            program_year: $store.state.tmpProgramYear,
                                            limit: 20,
                                        },
                                        option: {
                                            multiple: false,
                                            list_pointer: {
                                                label: 'name',
                                                code: 'ff_no',
                                                display: ['name', 'ff_no'],
                                            },
                                        },
                                    }" />
                                </v-col>

                                <v-col lg="12">
                                    <v-btn variant="danger" type="submit" :disabled="loading">
                                        <v-icon v-if="!loading">mdi-file-pdf-box</v-icon>
                                        <v-progress-circular v-else :size="20" color="white"
                                            indeterminate></v-progress-circular>
                                        <span class="ml-1">Export PDF (Landscape)</span>
                                    </v-btn>
                                </v-col>
                            </v-row>
                        </form>
                    </ValidationObserver>
                </v-card-text>
            </v-card>
        </template>
    </v-dialog>
</template>

<script>
import axios from "axios";
import moment from "moment";
export default {
    name: "planting-soc-export-sostam-pdf",
    data() {
        return {
            ffNo: null,
            isOpen: false,
            loading: false,
        };
    },
    props: {
        dataKey: {
            required: false,
            default: false,
        },
    },

    watch: {
        dataKey(t) {
            if (t > 0) {
                this.isOpen = true;
            } else {
                this.ffNo = null;
            }
        },
    },

    methods: {
        getExportData() {
            return this.$_api.get("GetSosisalisasiTanamAdmin", {
                program_year: this.$store.state.tmpProgramYear,
                ff_no: this.ffNo,
                typegetdata: "all",
                limit: 10000,
                offset: 0,
                export: true,
            });
        },

        async onSubmit() {
            if (this.loading) return;

            try {
                this.loading = true;
                const ffData = await this.getExportData().catch(() => false);
                const rows = ffData && Array.isArray(ffData.data) ? ffData.data : null;

                if (!rows) {
                    throw "Gagal mengambil data sostam";
                }

                if (rows.length === 0) {
                    this.$_alert.error({}, "Tidak ada data");
                    return;
                }

                const token = this.$store.state.token || localStorage.getItem("token");

                const axiosConfig = {
                    method: "POST",
                    url: `${this.$_config.baseUrlExport}export/planting-soc/lahan/pdf`,
                    responseType: "arraybuffer",
                    data: {
                        data: rows,
                        program_year: this.$store.state.tmpProgramYear,
                        fe_base_url: window.location.origin,
                        filter_by: "ff",
                        ff_no: this.ffNo,
                    },
                    headers: {
                        "content-type": "application/json",
                        ...(token ? { Authorization: `Bearer ${token}` } : {}),
                    },
                };

                const exported = await axios(axiosConfig)
                    .then((res) => res)
                    .catch(() => false);

                if (!exported || !exported.data) {
                    throw "Gagal generate file PDF";
                }

                const ffName = (rows[0].field_facilitators_name || "").replace(/\s+/g, "");
                const namePart = ffName ? `${ffName}-${this.ffNo}` : this.ffNo;
                const exportFilename = `Export-SosialisasiTanam-${namePart}-${moment().format("DD-MM-YYYY-HH:mm:ss")}.pdf`;

                const url = URL.createObjectURL(new Blob([exported.data], { type: "application/pdf" }));
                const link = document.createElement("a");
                link.href = url;
                link.setAttribute("download", exportFilename);
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                URL.revokeObjectURL(url);

                this.$_alert.success("Successfully");
                this.isOpen = false;
            } catch (err) {
                if (typeof err === "string") {
                    this.$_alert.error(err);
                }
            } finally {
                this.loading = false;
            }
        },
    },
};
</script>
