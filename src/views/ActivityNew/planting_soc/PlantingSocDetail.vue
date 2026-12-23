<template>
    <v-row class="planting-soc-detail">
        <planting-soc-farmer-edit v-if="!loading" @success="getData()" :dataKey="farmerEditKey"
            :data="farmerEditData" />

        <planting-soc-farmer-create v-if="!loading" :dataKey="farmerCreateKey" :data="farmerCreateData"
            @success="getData()" />
        <v-col md="12">
            <v-card data-aos="fade-up" data-aos-delay="100" data-aos-duration="800"
                class="scooping-visit-detail-card mb-5">
                <v-card-title>
                    <v-icon large class="mr-2" @click="$router.go(-1)">mdi-arrow-left-circle</v-icon>
                    <h5 class="mb-0 pb-0">Detail Sosialisasi Tanam</h5>
                </v-card-title>

                <div class="card-body" v-if="data">

                    <v-row>
                        <v-col lg="7">
                            <div class="planting-soc-table-wrapper">
                                <table class="planting-soc-table">
                                    <tr>
                                        <td>No Sostam</td>
                                        <td>
                                            <span class="text-link d-block">#{{ data.soc_no }}</span>
                                            <span class="text-09-em">{{ data.soc_date | parse('date') }}</span>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>Field Facilitator</td>
                                        <td>
                                            <span class="font-weight-400">{{ data.field_facilitator_name }}</span>
                                            <div class="d-flex flex-row">
                                                <span class="badge bg-light d-block">
                                                    {{ data.ff_no }}
                                                </span>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>Unit Management</td>
                                        <td>
                                            <span>{{ data.management_unit_name }}</span>
                                            <span class="d-block font-weight-300">{{ data.target_area_name }}</span>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>Materi Pelatihan</td>
                                        <td>
                                            <span>{{ data.training_material_name }}</span>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>Distribusi</td>
                                        <td>
                                            <div class="distribution-wrapper">
                                                <div class="distribution-start">
                                                    <v-icon>mdi-tanker-truck</v-icon>
                                                    <span class="d-block title">Nursery
                                                        <strong>{{ getNurseryLocation(data.nursery_location_id)
                                                        }}</strong></span>
                                                    <span class="badge bg-info distribution-seed">
                                                        <strong>{{ data.total_seed | parse('ts') }}</strong> bibit
                                                    </span>
                                                </div>

                                                <div class="distribution-progress">
                                                    <span class="line"></span>
                                                    <span class="date">{{ dateFormat(data.distribution_date, "D MMMM Y")
                                                        }}</span>
                                                </div>

                                                <div class="distribution-end">
                                                    <v-icon>mdi-map-marker-radius</v-icon>
                                                    <span class="d-block location">{{ data.distribution_location
                                                    }}</span>
                                                </div>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>Foto Absensi</td>
                                        <td>
                                            <div class="d-flex flex-row flex-wrap image-list">
                                                <template v-if="data.absent">
                                                    <div class="image-item"
                                                        v-for="(img, idx) in String(data.absent).split(',').filter(Boolean)"
                                                        :key="'absent1-' + idx"
                                                        @click="showLightbox(`${$_config.baseUrlUpload}/${img.trim()}`, 0)"
                                                        v-bind:style="{ 'background-image': 'url(' + `${$_config.baseUrlUpload}/${img.trim()}` + ')' }">
                                                    </div>
                                                </template>
                                                <template v-if="data.absent2">
                                                    <div class="image-item"
                                                        v-for="(img, idx) in String(data.absent2).split(',').filter(Boolean)"
                                                        :key="'absent2-' + idx"
                                                        @click="showLightbox(`${$_config.baseUrlUpload}/${img.trim()}`, 0)"
                                                        v-bind:style="{ 'background-image': 'url(' + `${$_config.baseUrlUpload}/${img.trim()}` + ')' }">
                                                    </div>
                                                </template>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>Foto Tanda Tangan FC</td>
                                        <td>
                                            <div class="d-flex flex-row image-list" v-if="data.employee_fc_signature || data.fc_signature">
                                                <div v-if="data.employee_fc_signature" class="d-flex flex-column align-center mr-3">
                                                    <div class="image-item"
                                                        @click="showLightbox(`${$_config.baseUrlUpload}/${data.employee_fc_signature}`, 0)"
                                                        v-bind:style="{ 'background-image': 'url(' + `${$_config.baseUrlUpload}/${data.employee_fc_signature}` + ')' }">
                                                    </div>
                                                    <span v-if="data.fc_signature && data.fc_signature !== data.employee_fc_signature"
                                                        class="text-caption grey--text mt-1">Master Employee</span>
                                                </div>
                                                <div v-if="data.fc_signature && data.fc_signature !== data.employee_fc_signature" class="d-flex flex-column align-center">
                                                    <div class="image-item"
                                                        @click="showLightbox(`${$_config.baseUrlUpload}/${data.fc_signature}`, 0)"
                                                        v-bind:style="{ 'background-image': 'url(' + `${$_config.baseUrlUpload}/${data.fc_signature}` + ')' }">
                                                    </div>
                                                    <span v-if="data.employee_fc_signature"
                                                        class="text-caption grey--text mt-1">Arsip Sostam</span>
                                                </div>
                                            </div>
                                            <span v-else>-</span>
                                        </td>
                                    </tr>
                                </table>
                            </div>
                        </v-col>

                        <v-col lg="5">
                            <div class="planting-soc-maps">
                                <h6 class="map-label mb-3">KOORDINAT LOKASI DISTRIBUSI</h6>

                                <div ref="mapContainer" id="mapContainer" class="map-container"
                                    style="width: 100%; height: 600px;"></div>
                            </div>
                        </v-col>
                    </v-row>
                </div>
            </v-card>
        </v-col>

        <v-col md="12" v-if="!loading" class="d-none">
            <v-data-table :headers="headersFFDistribution" :items="farmers" :search="''"
                class="rounded-xl elevation-1 mx-3 pa-1 planting-soc-detail-farmer" :footer-props="{
                    showCurrentPage: false,
                    showFirstLastPage: false,
                }">
                <template v-slot:top>
                    <div class="geko-list-header mb-3 d-flex flex-row justify-content-between px-5 py-3 mt-1">
                        <div class="pr-5 mr-5">
                            <h4>Kalendar Distribusi</h4>
                        </div>


                    </div>
                </template>
            </v-data-table>
        </v-col>

        <v-col md="12" v-if="!loading">
            <v-data-table :headers="headers" :items="farmers" :search="''"
                class="rounded-xl elevation-1 mx-3 pa-1 planting-soc-detail-farmer" :footer-props="{
                    showCurrentPage: false,
                    showFirstLastPage: false,
                }">
                <template v-slot:top>
                    <div class="geko-list-header mb-3 d-flex flex-row justify-content-between px-5 py-3 mt-1">
                        <div class="pr-5 mr-5">
                            <h4>Petani</h4>
                        </div>

                        <div>

                            <v-btn variant="warning" v-if="$_sys.isAllowed('sosialisasi-tanam-update')"
                                :disabled="syncLoading || !farmers.length"
                                @click="syncSeed()">
                                <v-icon>mdi-sync</v-icon>
                                <span>{{ syncLoading ? 'Menyinkronkan...' : 'Sync Ulang Bibit' }}</span>
                            </v-btn>

                            <v-btn variant="success" v-if="$_sys.isAllowed('sosialisasi-tanam-update')"
                                @click="openFarmerCreateModal()">
                                <v-icon>mdi-add</v-icon>
                                <span>Tambah Petani</span>
                            </v-btn>
                        </div>

                    </div>

                    <div class="statistics mb-3 mx-3 d-flex flex-row">
                        <div class="statistic-item light">
                            <v-icon>mdi-account-group</v-icon>
                            <div class="statistic-data">
                                <p class="mb-0 label">Total Petani</p>
                                <p class="mb-0 value">
                                    {{[
                                        ...new Map(
                                            farmers.map(item => [item.farmer_no, item])
                                        ).values()
                                    ].length ?? 0}}
                                </p>
                            </div>
                        </div>

                        <div class="statistic-item light">
                            <v-icon>mdi-land-fields</v-icon>
                            <div class="statistic-data">
                                <p class="mb-0 label">Total Lahan</p>
                                <p class="mb-0 value">{{ farmers.length ?? 0 }}</p>
                            </div>
                        </div>

                        <div class="statistic-item light">
                            <v-icon>mdi-land-fields</v-icon>
                            <div class="statistic-data">
                                <p class="mb-0 label">Progress Penlub</p>
                                <p class="mb-0 value">{{farmers.filter(t => t.planting_hole != null).length}}/{{
                                    farmers.length ?? 0 }}</p>
                            </div>
                        </div>

                    </div>
                </template>

                <template v-slot:item.action="{ item, index }">
                    <div class="d-flex flex-col flex-column">
                        <v-btn v-if="!item.validation && $_sys.isAllowed('sosialisasi-tanam-update')" variant="warning"
                            small @click="openEditModal(item)" class="mb-2">
                            <v-icon small>mdi-pencil</v-icon>
                            <span> Update Kehadiran</span>
                        </v-btn>
                        <v-btn v-if="
                            $store.state.tmpProgramYear == '2026' &&
                            (item.validation == 1 || item.project_no === 'PJ00044')" variant="danger"
                            :outlined="item.validation == 1" small @click="exportMou(item)">
                            <v-icon small>mdi-file-pdf-box</v-icon>
                            <span> {{ item.validation == 1 ? 'Export Mou' : 'Export Draft Mou' }}</span>
                        </v-btn>
                    </div>
                </template>


                <template v-slot:item.index="{ item, index }">
                    <span>{{ index + 1 }}</span>
                </template>


                <template v-slot:item.form_no="{ item }">
                    <span class="text-link">#{{ item.form_no }}</span>
                </template>


                <template v-slot:item.farmer_no="{ item }">
                    <span class="d-block">{{ item.farmer_name }}</span>
                    <div class="d-flex flex-row">
                        <span class="badge bg-light">{{ item.farmer_no }}</span>
                    </div>
                </template>


                <template v-slot:item.lahan_no="{ item }">
                    <span class="d-block">{{ item.no_lahan }}</span>
                    <span class="badge bg-light">{{ item.no_document }}</span>
                </template>
                <template v-slot:item.planting_hole_date="{ item }">
                    <span @click="openPagePenlub(item.planting_hole)"
                        class="d-block min-w-100px badge cursor-pointer bg-primary">
                        {{ dateFormat(item.planting_hole_date_start, "DD MMMM Y") }}
                        <v-icon v-if="item.planting_hole" size="small" class="text-success">mdi-tree</v-icon>
                    </span>
                    <p class="text-center"> ~ </p>
                    <span @click="openPagePenlub(item.planting_hole)"
                        class="d-block min-w-150px badge cursor-pointer bg-info">
                        {{ dateFormat(item.planting_hole_date_end, "DD MMMM Y") }}
                        <v-icon v-if="item.planting_hole" size="small" class="text-success">mdi-tree</v-icon>
                    </span>
                </template>
                <template v-slot:item.planting_date="{ item }">
                    <span class="d-block min-w-150px badge bg-primary">
                        {{ dateFormat(item.planting_date_start, "DD MMMMY") }}
                    </span>
                    <p class="text-center">~ </p> <span class="d-block min-w-150px badge bg-info">{{
                        dateFormat(item.planting_date_end, "DD MMMM Y") }}</span>
                </template>
                <!-- <template v-slot:item.planting_hole_date_end="{ item }">
                    <span class="d-block"></span>
                </template> -->

                <template v-slot:item.seed_type="{ item }">
                    <div class="d-flex flex-col flex-column min-w-200px">
                        <ul class="p-0 m-0" style="padding: 0 !important">
                            <li class="seed-item d-flex flex-row align-items-center" v-for="(item, i) in item.seeds">
                                <v-icon class="text-success">mdi-tree</v-icon>
                                <span class="d-block">{{ item.tree_name }} </span>
                                <span class="d-block font-weight-bold"> : {{ item.total_seed | parse('ts') }}
                                    bibit</span>
                            </li>
                        </ul>
                    </div>
                </template>

                <template v-slot:item.seed_total="{ item }">
                    <span class="d-block min-w-100px font-weight-bold">
                        {{ item.total_seed_detail | parse('ts') }} bibit
                    </span>
                </template>

                <template v-slot:item.understory_crop_type="{ item }">
                    <div class="d-flex flex-col flex-column min-w-200px">
                        <ul v-if="item.understory_crop_type" class="p-0 m-0" style="padding: 0 !important">
                            <li class="seed-item d-flex flex-row align-items-center"
                                v-for="(item, i) in item.understory_crops">
                                <v-icon class="text-success">mdi-tree</v-icon>
                                <span class="d-block">{{ item.crop_name }}</span>
                                <span class="d-block font-weight-bold"> : {{ item.amount | parse('ts') }} bibit</span>
                            </li>
                        </ul>
                        <span v-else> - </span>
                    </div>
                </template>

                <template v-slot:item.signature="{ item }">
                    <img v-if="item.signature" :src="`${$_config.baseUrlUpload}/${item.signature}`"
                        style="height: 30px;" />
                    <span v-else>-</span>
                </template>

                <template v-slot:item.attendance="{ item }">
                    <div class="d-flex flex-row">
                        <span class="badge" :class="{
                            'bg-success': item.attendance == 1,
                            'bg-danger': !item.attendance
                        }">{{ item.attendance ? 'Hadir' : 'Tidak Hadir' }}</span>
                    </div>
                </template>


            </v-data-table>
        </v-col>

    </v-row>
</template>


<script>
import moment from "moment";
import axios from "axios";
import PlantingSocFarmerEdit from './PlantingSocFarmerEdit.vue';
import PlantingSocFarmerCreate from './PlantingSocFarmerCreate.vue';

export default {
    name: 'planting-soc-detail',
    components: {
        PlantingSocFarmerEdit,
        PlantingSocFarmerCreate
    },
    data() {
        return {
            data: null,
            ready: false,
            loading: false,
            exportingMou: false,
            farmers: [],
            farmerEditKey: 1,
            farmerEditData: null,
            headers: [

                {
                    text: "#",
                    key: "action",
                    value: "action",
                    class: "sticky-left",
                    sortable: false,
                },
                {
                    text: "No",
                    key: "index",
                    value: "index",
                    sortable: false,
                },
                {
                    text: "No. Form",
                    key: "form_no",
                    value: "form_no",
                    sortable: false,
                },
                {
                    text: "Petani",
                    key: "farmer_no",
                    value: "farmer_no",
                    sortable: false,
                },
                {
                    text: "Lahan",
                    key: "lahan_no",
                    value: "lahan_no",
                    sortable: false,
                },
                {
                    text: "Tanggal Penilikan Lubang",
                    key: "planting_hole_date",
                    value: "planting_hole_date",
                    sortable: false,
                },
                {
                    text: "Tanggal Penanaman",
                    key: "planting_date",
                    value: "planting_date",
                    sortable: false,
                },
                {
                    text: "Jenis Bibit",
                    key: "seed_type",
                    value: "seed_type",
                    sortable: false,
                },
                {
                    text: "Total Bibit",
                    key: "seed_total",
                    value: "seed_total",
                    sortable: false,
                },
                {
                    text: "Jenis & Jumlah Tanaman Bawah di Pohon",
                    key: "understory_crop_type",
                    value: "understory_crop_type",
                    sortable: false,
                },
                {
                    text: "Tanda Tangan Petani",
                    key: "signature",
                    value: "signature",
                    sortable: false,
                },
                {
                    text: "Kehadiran",
                    key: "attendance",
                    value: "attendance",
                    sortable: false,
                },
            ],
            headersFFDistribution: [

                {
                    text: "#",
                    key: "action",
                    value: "action",
                    class: "sticky-left",
                    sortable: false,
                },
                {
                    text: "No",
                    key: "index",
                    value: "index",
                    sortable: false,
                },
                {
                    text: "No. Form",
                    key: "form_no",
                    value: "form_no",
                    sortable: false,
                },
                {
                    text: "Petani",
                    key: "farmer_no",
                    value: "farmer_no",
                    sortable: false,
                },
                {
                    text: "Lahan",
                    key: "lahan_no",
                    value: "lahan_no",
                    sortable: false,
                },
                {
                    text: "Tanggal Penilikan Lubang",
                    key: "planting_hole_date",
                    value: "planting_hole_date",
                    sortable: false,
                },
                {
                    text: "Tanggal Penanaman",
                    key: "planting_date",
                    value: "planting_date",
                    sortable: false,
                },
                {
                    text: "Jenis Bibit",
                    key: "seed_type",
                    value: "seed_type",
                    sortable: false,
                },
                {
                    text: "Total Bibit",
                    key: "seed_total",
                    value: "seed_total",
                    sortable: false,
                },
                {
                    text: "Tanda Tangan Petani",
                    key: "signature",
                    value: "signature",
                    sortable: false,
                },
                {
                    text: "Kehadiran",
                    key: "attendance",
                    value: "attendance",
                    sortable: false,
                },
                {
                    id: "distribution_date",
                    label: "Waktu Distribusi",
                    methods: {
                        list: {
                            transform: "date",
                        },
                        detail: true,
                        filter: {
                            label: "Tanggal Distribusi",
                            validation: ["required"],
                            type: "daterange",
                            col_size: 6,
                            getter: "updated_at",
                            setter: "distribution_date",
                            icon: "calendar-edit",
                            main: true,
                        },
                    },
                },
            ],
            farmerCreateData: null,
            farmerCreateKey: 1,
            syncLoading: false
        }
    },
    mounted() {
        this.getData()
    },
    methods: {
        openPagePenlub(planting_hole) {
            if (!planting_hole) return;
            const routeData = this.$router.resolve({
                path: "LubangTanamV2",
                query: {
                    view: "detail",
                    id: planting_hole.id,
                    ph_form_no: planting_hole.ph_form_no
                },
            });
            window.open(routeData.href, "_blank");
        },

        async syncSeed() {
            if (this.syncLoading || !this.farmers.length) return

            const isConfirmed = await this.$_alert.confirm('Sync Ulang Bibit', 'Apakah anda yakin akan melakukan sync ulang data bibit?', 'Ya', 'Tidak')
            if (!isConfirmed.isConfirmed) return

            this.syncLoading = true
            this.$_alert.loading('Sedang menyinkronkan data bibit...')
            const failed = []

            try {
                for (const farmer of this.farmers) {
                    try {
                        this.$_alert.suppress = true
                        await this.$_api.post('new-sostam/add-on/refresh-seed', {
                            form_no: farmer.form_no,
                            lahan_no: farmer.no_lahan,
                            program_year: this.$store.state.tmpProgramYear
                        })
                    } catch (err) {
                        const reason = err?.data?.error_message || err?.data?.message || 'Gagal sinkronisasi'
                        failed.push(`${farmer.no_lahan} (${reason})`)
                    } finally {
                        this.$_alert.suppress = false
                    }
                }
            } finally {
                this.syncLoading = false
            }

            await this.getData()

            if (failed.length === 0) {
                this.$_alert.success('Data bibit berhasil disinkronkan')
            } else {
                const allFailed = failed.length === this.farmers.length
                await this.$_alert.custom({
                    title: allFailed ? 'Sinkronisasi Gagal' : 'Sinkronisasi Selesai Sebagian',
                    text: `${failed.length} dari ${this.farmers.length} lahan gagal disinkronkan: ${failed.join(', ')}`,
                    icon: allFailed ? 'error' : 'warning',
                    confirmButtonText: 'Tutup'
                })
            }
        },

        async exportMou(item) {
            if (this.exportingMou) return;

            const prompt =
                await this.$_alert.custom({
                    title: 'Export Data?',
                    text: 'Mulai proses Export Data MOU petani ini?',
                    icon: 'info',
                    showCancelButton: true,
                    confirmButtonColor: '#17a2b8',
                    cancelButtonColor: '#868e96',
                    confirmButtonText: 'Ya, Export Data!',
                    cancelButtonText: 'Batal'
                });

            if (!prompt.isConfirmed) {
                return;
            }

            this.exportingMou = true;
            try {
                this.$_alert.loading("Sedang mempersiapkan dokumen MoU...");
                const payload = {
                    farmer_no: item.farmer_no,
                    lahan_no: item.no_lahan,
                    soc_no: this.data.soc_no,
                    distribution_date: this.data.distribution_date,
                    program_year: this.$store.state.tmpProgramYear
                };

                const response = await this.$_api.post("sostam/mou/prepare-export", payload);
                if (response && response.data) {
                    const exportData = response.data;
                    const exportUrl = `${this.$_config.baseUrlExport}export/mou/sostam/pdf`; // Assuming a PDF endpoint in export service

                    this.$_alert.loading("Sedang mengekspor MoU...");

                    const axiosConfig = {
                        method: 'post',
                        url: exportUrl,
                        data: exportData,
                        responseType: 'blob' // Important for file download
                    };

                    const exportRes = await axios(axiosConfig);

                    // Trigger download
                    const url = window.URL.createObjectURL(new Blob([exportRes.data]));
                    const link = document.createElement('a');
                    link.href = url;
                    link.setAttribute('download', `MoU_Sostam_${item.farmer_name}_${item.no_lahan}.pdf`);
                    document.body.appendChild(link);
                    link.click();
                    link.parentNode.removeChild(link);

                    this.$_alert.success("MoU berhasil di-export!");
                } else {
                    this.$_alert.error("Gagal mengambil data MoU dari server.");
                }
            } catch (err) {
                console.error("Export MoU error:", err);
                this.mouError = "Gagal mengambil data MoU. Pastikan data petani dan lahan valid.";
                this.$_alert.error("Terjadi kesalahan saat meng-export MoU.");
            } finally {
                this.exportingMou = false;
            }
        },

        showLightbox(imgs, index) {
            if (imgs) this.$store.state.lightbox.imgs = imgs;

            if (index) this.$store.state.lightbox.index = index;
            else this.$store.state.lightbox.index = 0;

            this.$store.state.lightbox.show = true;
        },
        getNurseryLocation(nurseryLocationId) {
            const config = {
                1: 'Ciminyak',
                2: 'Soreang',
                3: 'Cirasea',
                4: 'Kebumen',
                5: 'Pati',
                6: 'SMG Testing',
                7: 'Semarang',
                8: 'Citanduy',
                9: 'Cidaun',
                10: 'Bali Barat',
            }

            try {
                return config[nurseryLocationId]
            }
            catch {
                return ''
            }
        },
        async getData() {
            try {
                if (this.loading) return;
                this.loading = true


                let response = await this.$_api.get('sostam/detail', {
                    soc_no: this.$route.query.soc_no,
                    program_year: this.$store.state.tmpProgramYear
                }).catch(() => false)

                if (!response) throw true

                let seedTotal = 0;
                // for (const farmer of response.farmers.filter(d=>d.signature!=null)) {
                //     seedTotal += farmer.total_seed
                //     console.log(farmer.total_seed);
                // }

                seedTotal = response.farmers.filter(d => d.signature != null).reduce((f, c) => {
                    return +f + c.seeds.reduce((a, b) => +a + b.total_seed, 0);
                }, 0);

                response.data.total_seed = seedTotal
                response.data.distribution_location = response.farmers[0].distribution_location
                response.data.distribution_coordinates = response.farmers[0].distribution_coordinates
                this.farmers = response.farmers

                // const calendar = await this.$_api.get('new-sostam/detail/calendar-list', {
                //     program_year: this.$store.state.tmpProgramYear,
                //     nursery_location_id: response.data.nursery_location_id
                // });

                // console.log({ calendar })

                this.data = response.data
                this.loading = false
            }
            catch {
                this.loading = false
            }

        },


        async initializeMap() {
            mapboxgl.accessToken = this.$_config.mapBoxApi;
            let mapLatitude = -7.024947076120682
            let mapLongitude = 110.41467292861057
            try {
                let coord = this.farmers[0].distribution_coordinates;
                mapLatitude = coord.split(' ')[0]
                mapLongitude = coord.split(' ')[1]
            }
            catch { }
            this.maps = await new mapboxgl.Map({
                container: "mapContainer",
                style: this.$_config.mapBoxStyle,
                zoom: 12,
                projection: "globe",
                maxZoom: 100,
                preserveDrawingBuffer: true,
                center: [mapLongitude, mapLatitude],
            });

            const geolocate = new mapboxgl.GeolocateControl({
                positionOptions: {
                    enableHighAccuracy: true,
                },
                trackUserLocation: true,
                showUserHeading: true,
            });
            await this.maps.dragRotate.disable();
            await this.maps.touchZoomRotate.disableRotation();
            await this.maps.addControl(new mapboxgl.FullscreenControl());
            await this.maps.addControl(new mapboxgl.NavigationControl());
            await this.maps.addControl(geolocate);
            this.marker = new mapboxgl.Marker({ color: "red", anchor: "center" })
                .setLngLat([mapLongitude, mapLatitude])
                .addTo(this.maps);
            // this.maps.on("click", (data) => {
            //     this.marker.setLngLat(data.lngLat);
            // });
        },
        openEditModal(item) {
            item.farmers_name = this.data.farmer_name
            item.field_facilitators_name = this.data.field_facilitator_name
            this.farmerEditData = item
            this.farmerEditKey += 1
        },

        openFarmerCreateModal() {
            let item = JSON.parse(JSON.stringify(this.data))
            item.farmers_name = this.data.farmer_name
            item.field_facilitators_name = this.data.field_facilitator_name
            item.ff_no = this.data.ff_no
            item.soc_no = this.data.soc_no
            this.farmerCreateData = item
            this.farmerCreateKey += 1
        },
        dateFormat(date, format) {
            return moment(date).format(format);
        },

    },
    watch: {
        data: {
            deep: true,
            handler(t) {
                if (t && !this.loading) {
                    setTimeout(() => {
                        this.initializeMap()
                    }, 2000);

                }
            }
        }
    }
}
</script>