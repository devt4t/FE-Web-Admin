<template>
    <v-dialog v-model="isOpen" width="50%">
        <template v-slot:default="{ isActive }">
            <v-card>
                <v-card-title>
                    <span>Export PDF Sostam by Management Unit</span>
                </v-card-title>

                <v-card-text class="farmer-assign-wrapper mt-3">
                    <ValidationObserver ref="firstForm" v-slot="{ handleSubmit }">
                        <form @submit.prevent="handleSubmit(onSubmit)" autocomplete="off">
                            <v-row>
                                <v-col lg="12">
                                    <geko-input v-model="muNo" :item="{
                                        label: 'Unit Management',
                                        placeholder: 'Pilih Unit Management',
                                        type: 'select',
                                        validation: ['required'],
                                        api: 'new-utilities/management-units',
                                        param: {
                                            limit: 1000,
                                        },
                                        option: {
                                            multiple: false,
                                            list_pointer: {
                                                label: 'name',
                                                code: 'mu_no',
                                                display: ['name', 'mu_no'],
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
    name: "planting-soc-export-sostam-pdf-mu",
    data() {
        return {
            muNo: null,
            isOpen: false,
            loading: false,
            exportData: [],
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
                this.muNo = null;
            }
        },
    },

    methods: {
        getExportData(offset, limit = 50) {
            return new Promise((resolve, reject) => {
                this.$_api
                    .get("sostam/export-by/mu", {
                        mu_no: this.muNo,
                        program_year: this.$store.state.tmpProgramYear,
                        limit: limit,
                        offset: offset,
                    })
                    .then((res) => resolve(res.data))
                    .catch(() => reject(false));
            });
        },

        getNurseryLocations() {
            return this.$_api
                .get("new-utilities/nursery-locations", { limit: 100 })
                .then((res) => {
                    if (Array.isArray(res?.data)) return res.data;
                    if (Array.isArray(res?.data?.data)) return res.data.data;
                    return [];
                })
                .catch(() => []);
        },

        async onSubmit() {
            if (this.loading) return;

            try {
                this.loading = true;
                this.exportData = [];

                const limit = 50;
                let offset = 0;
                while (true) {
                    const result = await this.getExportData(offset, limit);
                    if (!Array.isArray(result)) {
                        throw "Gagal mengambil data sostam";
                    }

                    if (result.length === 0 && this.exportData.length === 0) {
                        this.$_alert.error({}, "Tidak ada data");
                        return;
                    }

                    this.exportData = [...this.exportData, ...result];
                    if (result.length < limit) break;
                    offset += limit;
                }

                const nurseries = await this.getNurseryLocations();
                const token = this.$store.state.token || localStorage.getItem("token");

                const axiosConfig = {
                    method: "POST",
                    url: `${this.$_config.baseUrlExport}export/planting-soc/mu/it/pdf`,
                    responseType: "arraybuffer",
                    data: {
                        data: this.exportData,
                        program_year: this.$store.state.tmpProgramYear,
                        nurseries: nurseries,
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

                const exportFilename = `Export-SosialisasiTanam-FF-${this.muNo}-${moment().format('DD-MM-YYYY-HH:mm:ss')}.pdf`;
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
