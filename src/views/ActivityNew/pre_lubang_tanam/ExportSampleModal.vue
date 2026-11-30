<template>
    <v-dialog v-model="isOpen" max-width="650px" :persistent="isExporting">
        <v-card>
            <v-card-title class="headline bg-success text-white d-flex justify-space-between align-center">
                <span>Export Data Lahan Sampel (Excel)</span>
                <v-btn icon dark :disabled="isExporting" @click="isOpen = false">
                    <v-icon>mdi-close</v-icon>
                </v-btn>
            </v-card-title>

            <v-card-text class="pt-5">
                <geko-input v-model="exportBy" :item="exportByConfig" />

                <ValidationObserver ref="exportForm" v-slot="{ handleSubmit }">
                    <form @submit.prevent="handleSubmit(submitExport)" autocomplete="off">
                        <v-row>
                            <v-col cols="12" v-if="isOpen && activeInputConfig">
                                <geko-input :key="exportBy" v-model="selectedValues" :item="activeInputConfig"
                                    :disabled="isExporting" />
                            </v-col>
                        </v-row>

                        <v-card-actions class="px-0 pt-2">
                            <v-spacer></v-spacer>
                            <v-btn text color="grey darken-1" :disabled="isExporting" @click="isOpen = false">
                                Batal
                            </v-btn>
                            <v-btn color="success" type="submit" :loading="isExporting" :disabled="isExporting">
                                <v-icon left>mdi-microsoft-excel</v-icon>
                                <span>Export Excel</span>
                            </v-btn>
                        </v-card-actions>
                    </form>
                </ValidationObserver>
            </v-card-text>
        </v-card>
    </v-dialog>
</template>

<script>
import axios from "axios";

const PAYLOAD_KEY_MAP = {
    ff: "ff_no",
    fc: "fc_no",
    ta: "area_code",
    mu: "mu_no",
};

export default {
    name: "ExportSampleModal",
    data() {
        return {
            isOpen: false,
            isExporting: false,
            programYear: "",
            exportBy: "ff",
            selectedValues: [],
            exportByConfig: {
                type: "select-radio",
                label: "Export By",
                validation: ["required"],
                option: {
                    list_pointer: {
                        label: "label",
                        code: "code",
                        display: ["label"],
                    },
                    default_options: [
                        { label: "Field Facilitator", code: "ff" },
                        { label: "Field Coordinator", code: "fc" },
                        { label: "Target Area", code: "ta" },
                        { label: "Management Unit", code: "mu" },
                    ],
                },
            },
        };
    },
    computed: {
        activeInputConfig() {
            const configs = {
                ff: {
                    label: "Field Facilitator",
                    placeholder: "Pilih Field Facilitator",
                    type: "select",
                    validation: ["required"],
                    api: "GetFFAllWeb_new",
                    param: {
                        program_year: this.programYear,
                        limit: 20,
                    },
                    option: {
                        multiple: true,
                        list_pointer: {
                            label: "name",
                            code: "ff_no",
                            display: ["name", "ff_no"],
                        },
                    },
                },
                fc: {
                    label: "Field Coordinator",
                    placeholder: "Pilih Field Coordinator",
                    type: "select",
                    validation: ["required"],
                    api: "getEmployeeList_new",
                    param: {
                        page: 1,
                        per_page: 20,
                        position_no: 19,
                    },
                    option: {
                        multiple: true,
                        list_pointer: {
                            label: "name",
                            code: "nik",
                            display: ["name", "nik"],
                        },
                    },
                },
                ta: {
                    label: "Target Area",
                    placeholder: "Pilih Target Area",
                    type: "select",
                    validation: ["required"],
                    api: "GetTargetAreaAdmin",
                    param: {
                        page: 1,
                        per_page: 20,
                        program_year: this.programYear,
                    },
                    option: {
                        multiple: true,
                        getterKey: "data.result",
                        list_pointer: {
                            label: "name",
                            code: "area_code",
                            display: ["name"],
                        },
                    },
                },
                mu: {
                    label: "Management Unit",
                    placeholder: "Pilih Management Unit",
                    type: "select",
                    validation: ["required"],
                    api: "GetManagementUnitAdmin",
                    param: {
                        page: 1,
                        per_page: 20,
                    },
                    option: {
                        multiple: true,
                        getterKey: "data.result",
                        list_pointer: {
                            label: "name",
                            code: "mu_no",
                            display: ["name"],
                        },
                    },
                },
            };
            return configs[this.exportBy] || null;
        },
    },
    watch: {
        exportBy() {
            this.selectedValues = [];
            this.$nextTick(() => {
                if (this.$refs.exportForm) {
                    this.$refs.exportForm.reset();
                }
            });
        },
        isOpen(val) {
            if (!val) {
                this.resetState();
            }
        },
    },
    methods: {
        open(programYear) {
            this.programYear = String(programYear || this.$store.state.tmpProgramYear || "");
            this.exportBy = "ff";
            this.selectedValues = [];
            this.isExporting = false;
            this.isOpen = true;
        },
        resetState() {
            this.selectedValues = [];
            this.isExporting = false;
            if (this.$refs.exportForm) {
                this.$refs.exportForm.reset();
            }
        },
        async submitExport() {
            this.isExporting = true;
            const token = localStorage.getItem("token");
            try {
                const filterKey = PAYLOAD_KEY_MAP[this.exportBy];
                const payload = {
                    program_year: this.programYear,
                    [filterKey]: this.selectedValues,
                    token: token,
                };

                const res = await axios({
                    method: "POST",
                    url: `${this.$_config.baseUrlExport}export/pre-planting-hole/samples/excel`,
                    responseType: "arraybuffer",
                    data: payload,
                    headers: {
                        "content-type": "application/json",
                        Authorization: `Bearer ${token}`,
                    },
                });

                const blob = new Blob([res.data], {
                    type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                });
                const url = URL.createObjectURL(blob);
                const link = document.createElement("a");
                link.href = url;
                link.setAttribute(
                    "download",
                    `Export_Sampel_Pra_Penlub_${this.exportBy.toUpperCase()}_${this.programYear}.xlsx`
                );
                document.body.appendChild(link);
                link.click();
                link.remove();
                URL.revokeObjectURL(url);

                this.$_alert.success("Berhasil meng-export data lahan sampel.");
                this.isOpen = false;
            } catch (err) {
                let message = "Gagal meng-export data lahan sampel.";
                if (err?.response?.data) {
                    try {
                        const text = new TextDecoder().decode(err.response.data);
                        const parsed = JSON.parse(text);
                        if (parsed.message) message = parsed.message;
                    } catch (_) {
                        // Ignore non-JSON error body
                    }
                }
                this.$_alert.error(message);
            } finally {
                this.isExporting = false;
            }
        },
    },
};
</script>
