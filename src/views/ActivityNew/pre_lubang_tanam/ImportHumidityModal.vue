<template>
    <v-dialog v-model="isOpen" max-width="820px" :persistent="loading">
        <v-card>
            <v-card-title class="headline bg-warning d-flex justify-space-between align-center">
                <div class="d-flex align-center flex-wrap">
                    <span>Import Excel Kelembapan Lahan</span>
                    <v-chip small color="white" text-color="warning darken-3" class="ml-3 font-weight-bold">
                        Tahun Program: {{ programYear || "-" }}
                    </v-chip>
                </div>
                <v-btn icon dark :disabled="loading" @click="isOpen = false">
                    <v-icon>mdi-close</v-icon>
                </v-btn>
            </v-card-title>

            <v-card-text class="pt-5">
                <div class="d-flex justify-space-between align-center flex-wrap mb-4">
                    <div class="text-caption text--secondary">
                        Upload file Excel (.xlsx / .xls) berisi data kelembapan lahan sampel Pra-Penlub.
                    </div>
                    <v-btn small outlined color="primary" :disabled="loading" @click="downloadTemplate">
                        <v-icon small left>mdi-download</v-icon>
                        Download Template
                    </v-btn>
                </div>

                <!-- Upload Area -->
                <div v-if="!file">
                    <div class="upload-file-wrapper text-center border p-5 d-flex flex-column align-center justify-center cursor-pointer"
                        style="border-style: dashed !important; border-radius: 8px;" @click="triggerFileInput">
                        <v-icon size="42" color="success">mdi-file-excel</v-icon>
                        <p class="mt-3 mb-1 font-weight-medium">Klik Untuk Memilih File Excel</p>
                        <p class="text-caption text--secondary mb-0">
                            Kolom wajib: Kode Lahan, Kelembapan, Waktu Cek, Hujan H-2 (maks. {{ maxRows }} baris)
                        </p>
                    </div>
                    <input ref="excelFile" type="file" class="d-none" accept=".xlsx, .xls" @change="handleFileChange" />
                </div>

                <!-- File Selected Preview -->
                <div v-else class="text-center border p-4 mb-4" style="border-radius: 8px;">
                    <v-icon size="38" color="success" class="mb-2">mdi-check-circle</v-icon>
                    <p class="text-success mb-1 font-weight-bold">{{ file.name }}</p>
                    <p class="mb-2 text-subtitle-1">
                        Terdapat <strong>{{ parsedRows.length }}</strong> baris siap di-import.
                    </p>
                    <v-btn small text color="error" :disabled="loading" @click="resetSelection">
                        <v-icon small left>mdi-refresh</v-icon>
                        Ganti File
                    </v-btn>
                </div>

                <!-- Result Summary -->
                <div v-if="importResult" class="mt-4">
                    <v-alert :type="(importResult.summary && importResult.summary.imported_count > 0) ? 'success' : 'warning'"
                        dense outlined class="mb-3">
                        {{ importResult.message }}
                    </v-alert>

                    <v-row dense class="mb-3" v-if="importResult.summary">
                        <v-col cols="6" sm="3">
                            <v-card outlined class="pa-3 text-center">
                                <div class="text-caption text--secondary">Total Baris</div>
                                <div class="text-h6 font-weight-bold">{{ importResult.summary.total_rows }}</div>
                            </v-card>
                        </v-col>
                        <v-col cols="6" sm="3">
                            <v-card outlined class="pa-3 text-center">
                                <div class="text-caption text--secondary">Berhasil Di-import</div>
                                <div class="text-h6 font-weight-bold text-success">
                                    {{ importResult.summary.imported_count }}
                                </div>
                            </v-card>
                        </v-col>
                        <v-col cols="6" sm="3">
                            <v-card outlined class="pa-3 text-center">
                                <div class="text-caption text--secondary">FF Complete / Parsial</div>
                                <div class="text-h6 font-weight-bold text-primary">
                                    {{ importResult.summary.completed_ff_count }} / {{ importResult.summary.partial_ff_count }}
                                </div>
                            </v-card>
                        </v-col>
                        <v-col cols="6" sm="3">
                            <v-card outlined class="pa-3 text-center">
                                <div class="text-caption text--secondary">Baris Di-skip</div>
                                <div class="text-h6 font-weight-bold text-danger">
                                    {{ importResult.summary.skipped_count }}
                                </div>
                            </v-card>
                        </v-col>
                    </v-row>

                    <div v-if="importResult.skipped_rows && importResult.skipped_rows.length > 0">
                        <div class="d-flex justify-space-between align-center mb-2">
                            <span class="font-weight-bold text-subtitle-2">
                                Daftar Baris Di-skip ({{ importResult.skipped_rows.length }})
                            </span>
                            <v-btn small outlined color="error" @click="downloadSkippedReport">
                                <v-icon small left>mdi-download</v-icon>
                                Download Laporan Skip (.xlsx)
                            </v-btn>
                        </div>
                        <v-data-table dense :headers="skippedHeaders" :items="importResult.skipped_rows"
                            :items-per-page="5" class="elevation-1" />
                    </div>
                </div>
            </v-card-text>

            <v-card-actions>
                <v-spacer />
                <v-btn text color="grey darken-1" :disabled="loading" @click="isOpen = false">
                    Tutup
                </v-btn>
                <v-btn color="primary" :loading="loading"
                    :disabled="!file || parsedRows.length === 0 || Boolean(importResult)" @click="submitImportExcel">
                    <v-icon left small>mdi-upload</v-icon>
                    Import
                </v-btn>
            </v-card-actions>
        </v-card>
    </v-dialog>
</template>

<script>
import * as XLSX from "xlsx";
import { IMPORT_HUMIDITY_MAX_ROWS } from "./PreLubangTanamConstant";

export default {
    name: "ImportHumidityModal",
    data() {
        return {
            isOpen: false,
            loading: false,
            programYear: "",
            file: null,
            parsedRows: [],
            importResult: null,
            maxRows: IMPORT_HUMIDITY_MAX_ROWS,
            skippedHeaders: [
                { text: "Baris Excel", value: "row_number", width: "110px" },
                { text: "Kode Lahan", value: "lahan_no", width: "170px" },
                { text: "Alasan Skip", value: "reason" },
            ],
        };
    },
    methods: {
        open(programYear) {
            this.programYear = String(programYear || this.$store.state.tmpProgramYear || "");
            this.resetSelection();
            this.loading = false;
            this.isOpen = true;
        },
        resetSelection() {
            this.file = null;
            this.parsedRows = [];
            this.importResult = null;
            if (this.$refs.excelFile) {
                this.$refs.excelFile.value = "";
            }
        },
        triggerFileInput() {
            if (this.$refs.excelFile) {
                this.$refs.excelFile.click();
            }
        },
        downloadTemplate() {
            const templateSheet = XLSX.utils.json_to_sheet([
                {
                    "Kode Lahan": "10_0000098727",
                    "Kelembapan": "Lembab",
                    "Waktu Cek": "Pagi",
                    "Hujan H-2": "Tidak Ada",
                },
            ]);

            const guideSheet = XLSX.utils.json_to_sheet([
                { Kolom: "Kode Lahan", Wajib: "Ya", Format_Nilai: "Kode lahan sampel yang sudah di-assign (contoh: 10_0000098727)" },
                { Kolom: "Kelembapan", Wajib: "Ya", Format_Nilai: "Lembab (0), Normal (1), atau Kering (2)" },
                { Kolom: "Waktu Cek", Wajib: "Ya", Format_Nilai: "Pagi (0), Siang (1), atau Sore (2)" },
                { Kolom: "Hujan H-2", Wajib: "Ya", Format_Nilai: "Tidak Ada / Tidak (0) atau Ada / Ya (1)" },
            ]);

            const wb = XLSX.utils.book_new();
            XLSX.utils.book_append_sheet(wb, templateSheet, "Template_Kelembapan");
            XLSX.utils.book_append_sheet(wb, guideSheet, "Panduan_Pengisian");
            XLSX.writeFile(wb, "Template_Import_Kelembapan_Pra_Penlub.xlsx");
        },
        pickCell(row, keys) {
            for (const key of keys) {
                if (row[key] !== undefined && row[key] !== null && String(row[key]).trim() !== "") {
                    return String(row[key]).trim();
                }
            }
            return "";
        },
        handleFileChange(event) {
            const selectedFile = event.target.files[0];
            if (!selectedFile) return;

            this.importResult = null;
            const reader = new FileReader();

            reader.onerror = () => {
                console.error("[ImportHumidityModal] FileReader error:", reader.error);
                this.$_alert.error("Gagal membaca file Excel.");
                this.resetSelection();
            };

            reader.onload = (e) => {
                try {
                    const data = new Uint8Array(e.target.result);
                    const workbook = XLSX.read(data, { type: "array" });
                    const firstSheetName = workbook.SheetNames[0];
                    if (!firstSheetName) {
                        this.$_alert.error("File Excel tidak memiliki sheet.");
                        this.resetSelection();
                        return;
                    }

                    const worksheet = workbook.Sheets[firstSheetName];
                    const rawJson = XLSX.utils.sheet_to_json(worksheet, { defval: "" });

                    if (rawJson.length === 0) {
                        this.$_alert.error("File Excel kosong.");
                        this.resetSelection();
                        return;
                    }

                    const mappedRows = rawJson
                        .map((row, idx) => ({
                            row_number: idx + 2,
                            lahan_no: this.pickCell(row, ["Kode Lahan", "lahan_no", "No Lahan", "No. Lahan"]),
                            humidity: this.pickCell(row, ["Kelembapan", "humidity"]),
                            time_checking: this.pickCell(row, ["Waktu Cek", "time_checking"]),
                            is_raining: this.pickCell(row, ["Hujan H-2", "is_raining"]),
                        }))
                        .filter((r) => r.lahan_no || r.humidity || r.time_checking || r.is_raining);

                    if (mappedRows.length === 0) {
                        this.$_alert.error("Format salah! Tidak ada data yang dapat dibaca.");
                        this.resetSelection();
                        return;
                    }

                    const hasKodeLahan = mappedRows.some((r) => r.lahan_no !== "");
                    if (!hasKodeLahan) {
                        this.$_alert.error("Format salah! Kolom 'Kode Lahan' tidak ditemukan.");
                        this.resetSelection();
                        return;
                    }

                    if (mappedRows.length > this.maxRows) {
                        this.$_alert.error(`Maksimal ${this.maxRows} baris dalam 1 kali import.`);
                        this.resetSelection();
                        return;
                    }

                    this.file = selectedFile;
                    this.parsedRows = mappedRows;
                    if (this.$refs.excelFile) {
                        this.$refs.excelFile.value = "";
                    }
                } catch (parseErr) {
                    console.error("[ImportHumidityModal] Parse error:", parseErr);
                    this.$_alert.error("File Excel tidak valid atau rusak.");
                    this.resetSelection();
                }
            };

            reader.readAsArrayBuffer(selectedFile);
        },
        async submitImportExcel() {
            if (!this.programYear) {
                this.$_alert.error("Tahun program belum dipilih pada filter halaman.");
                return;
            }

            this.loading = true;
            this.importResult = null;
            this.$_alert.suppress = true;

            try {
                const res = await this.$_api.post("pre-planting-hole/import-humidity", {
                    program_year: String(this.programYear),
                    rows: this.parsedRows,
                });
                this.$_alert.suppress = false;

                const payload = res?.summary ? res : (res?.data || res);
                this.importResult = payload;

                if ((payload?.summary?.imported_count || 0) > 0) {
                    this.$_alert.success(payload.message || "Import data kelembapan selesai.");
                    this.$emit("refresh");
                } else {
                    this.$_alert.error(payload?.message || "Tidak ada data yang berhasil di-import.");
                }
            } catch (err) {
                this.$_alert.suppress = false;
                console.error("[ImportHumidityModal] submitImportExcel Error:", err);
                const errMsg =
                    err?.data?.message ||
                    err?.data?.error ||
                    err?.message ||
                    "Gagal melakukan import data kelembapan.";
                this.$_alert.error(errMsg);
            } finally {
                this.loading = false;
            }
        },
        downloadSkippedReport() {
            const skippedRows = this.importResult?.skipped_rows || [];
            if (skippedRows.length === 0) return;

            const exportRows = skippedRows.map((row) => ({
                "Baris Excel": row.row_number,
                "Kode Lahan": row.lahan_no || "-",
                "Alasan Skip": row.reason,
            }));

            const ws = XLSX.utils.json_to_sheet(exportRows);
            const wb = XLSX.utils.book_new();
            XLSX.utils.book_append_sheet(wb, ws, "Baris_Di_Skip");
            XLSX.writeFile(wb, `Laporan_Skip_Import_Kelembapan_${this.programYear || "ALL"}.xlsx`);
        },
    },
};
</script>
