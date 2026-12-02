<template>
  <div>
    <ValidationProvider mode="eager" :name="item.label" :rules="item.validation ? item.validation.join('|') : ''"
      v-slot="{ classes, errors }" class="geko-input" ref="provider">
      <!-- <v-tooltip top>
        <template v-slot:activator="{ on }">
          <span v-on="on" class="text-09-em d-block font-weight-500">{{
            "Just a testing"
          }}</span>
        </template>
<label v-if="!item.hide_label" :for="item.view_data" :class="{
            required:
              Array.isArray(item.validation) &&
              item.validation.includes('required'),
          }">{{ item.label || "Tolong Gunakan Label Ya..." }}</label>
</v-tooltip> -->
      <v-tooltip top v-if="item.tooltip">
        <template v-slot:activator="{ on }">
          <span v-on="on" class="cursor-pointer tooltip-label">
            <label v-if="!item.hide_label" :for="item.view_data" :class="{
              'cursor-pointer': true,
              required:
                Array.isArray(item.validation) &&
                item.validation.includes('required'),
            }">{{ item.label || "Tolong Gunakan Label Ya..." }}
              <v-icon :size="18">mdi-help-circle</v-icon></label>
          </span>
        </template>
        <span style="display: block" v-bind:style="{ width: item.tooltip_width || '10em' }">{{ item.tooltip }}</span>
      </v-tooltip>
      <label v-if="!item.hide_label && !item.tooltip" :for="item.view_data" :class="{
        required:
          Array.isArray(item.validation) &&
          item.validation.includes('required'),
      }">{{ item.label }}</label>
      <div class="d-flex flex-row input-group-wrapper" :class="{
        invalid: errors.length > 0,
      }">
        <v-icon v-if="item.icon">{{ `mdi-${item.icon}` }}</v-icon>
        <input v-model="tmpValue" v-if="['text', 'number'].includes(item.type)" :id="item.view_data"
          :type="item.type || 'text'" v-on:input="$emit('input', $event.target.value)"
          v-on:change="$emit('change', errors[0] ? '' : $event.target.value)" :placeholder="item.placeholder || ''"
          v-bind:value="value" :disabled="disabled" min="0" />

        <date-picker v-else-if="['date', 'daterange'].includes(item.type)" v-model="tmpValue" valueType="format"
          class="w-100 date" :placeholder="item.placeholder || ''" :class="{
            invalid: errors.length > 0,
          }" :range="item.type === 'daterange'"></date-picker>

        <textarea v-model="tmpValue" v-else-if="['textarea'].includes(item.type)" :id="item.view_data"
          :type="item.type || 'text'" v-on:input="$emit('input', $event.target.value)"
          v-on:change="$emit('change', errors[0] ? '' : $event.target.value)" :placeholder="item.placeholder || ''"
          v-bind:value="value" :class="{
            invalid: errors.length > 0,
          }" :disabled="disabled"></textarea>

        <geko-select v-else-if="['select'].includes(item.type)" class="vs-style" :class="{
          invalid: errors.length > 0,
          [item.ic || '']: true,
          [item.ic == 'filter-select' && item.placeholder
            ? `mw-${item.placeholder.length}`
            : '']: true,
        }" :placeholder="item.placeholder || null" :disabled="disabled" :options="selectOptions"
          @option:selected="$emit('selected', $event)" @option:deselected="$emit('deselected', $event)"
          @open="selectGetInitData" :reduce="(x) => x[item.option?.list_pointer.code || 'code']" v-model="tmpValue"
          @search="selectSearchData" :appendToBody="true" :label="item.option && item.option.list_pointer
            ? item.option.list_pointer.label
            : 'label'
            " :searchable="typeof item.searchable === 'boolean' ? item.searchable : true
              " :multiple="item.option && item.option.multiple ? true : false">
          <template #no-options="{ search, searching, loading }">
            <span v-if="isLoading"><v-progress-circular color="success" indeterminate :size="17" :width="2"
                class="mr-2"></v-progress-circular>
              <span class="text-09-em text-grey">{{
                `Loading data ${item.label ? item.label.toLowerCase() : ""}...`
              }}</span></span>
            <span v-else>{{
              `Tidak ada data ${item.label ? item.label.toLowerCase() : ""}`
            }}</span>
          </template>
        </geko-select>

        <VueEditor v-else-if="['editor'].includes(item.type)" v-model="tmpValue" :disabled="disabled"
          :placeholder="item.placeholder || ''" :class="{
            'vue-editor': true,
            invalid: errors.length > 0,
          }" />

        <div class="select-radio-row" v-else-if="['select-radio'].includes(item.type)">
          <div class="select-radio-item" :class="{
            active:
              tmpValue ===
              data[
              item.option && item.option.list_pointer.code
                ? item.option.list_pointer.code || 'code'
                : 'code'
              ],
          }" v-for="(data, i) in item.option.default_options" :key="'i' + item.view_data + i"
            @click="onSelectRadio(data)">
            <v-icon class="select-radio-radio">{{
              data[
                item.option && item.option.list_pointer
                  ? item.option.list_pointer.code || "code"
                  : "code"
              ] == tmpValue
                ? "mdi-radiobox-marked"
                : "mdi-radiobox-blank"
            }}</v-icon>
            <v-icon class="select-radio-icon" v-if="data.icon">{{
              data.icon
            }}</v-icon>
            <span>{{ data.label }}</span>
          </div>
        </div>
        <input v-else-if="['upload'].includes(item.type)" :type="'file'" :id="item.view_data" :accept="item.upload_type"
          @change="handleFileUpload($event)" />

        <div class="upload-wrapper" v-if="['upload'].includes(item.type)">
          <label :for="item.view_data" class="file-upload" :class="{
            uploaded: tmpImage,
          }" :style="{
            'background-image': tmpImage ? 'url(' + tmpImage + ')' : item.path,
          }">
            <v-icon v-if="!tmpImage">{{
              item.option && item.option.icon ? item.option.icon : "mdi-image"
            }}</v-icon>
          </label>

          <div class="upload-label" v-if="!item.option || (item.option && !item.option.hide_label)">
            <h6>
              {{
                item.option
                  ? item.option.label_hint
                  : "Klik gambar untuk memilih berkas yang akan diunggah"
              }}
            </h6>
            <span class="d-block" v-if="item.option && item.option.max_size">Ukuran berkas maksimal {{
              item.option.max_size }}
              Mb
              <span v-if="item.option && item.option.max">( Maksimal {{ item.option.max }} foto)</span></span>
            <span class="d-block text-danger mt-1 font-weight-bold font-italic" style="font-size: 0.85em;"
              v-if="item.require_gps">
              <v-icon color="red" small class="mr-1">mdi-map-marker-alert</v-icon>
              Memerlukan Data Geotag/GPS
            </span>

            <div class="preview-image-list">
              <div class="preview-image" v-for="(image, i) in tmpImages" :key="item.label + i" :style="{
                'background-image': image ? 'url(' + image + ')' : 'unset',
              }">
                <button type="button" @click.prevent="removeImage(i)">
                  <v-icon>mdi-close-circle</v-icon>
                </button>
              </div>
            </div>

            <v-btn v-if="tmpImage" variant="danger" small class="mt-2" @click="onRemoveImage">
              Hapus
            </v-btn>
          </div>
        </div>

        <div class="input-group-append" v-if="item.append">
          <span>{{ item.append }}</span>
        </div>

        <span v-if="errors.length > 0" class="error-message text-danger text-xs mt-1">{{ errors[0] }}</span>
      </div>
    </ValidationProvider>
  </div>
</template>

<script>
// filter: {
//   setter: "master_location_nurserys",
//   getter: "master_location_nurserys",
//   type: "lookup-radio",
//   option: {
//     list_pointer: {
//       label: "name_location_nursery",
//       code: "id",
//       display: ["name_location_nursery"]
//     }
//   }

import _ from "lodash";
import exifr from "exifr";
export default {
  name: "geko-input",
  props: {
    item: {
      type: Object,
      required: true,
      default: () => { },
    },
    value: {
      required: false,
    },
    disabled: {
      required: false,
      default: false,
    },
  },

  data() {
    return {
      tmpValue: null,
      tmpImage: null,
      tmpImages: [],
      selectOptions: [],
      isLoading: false,
    };
  },

  mounted() {
    if (this.item.option && Array.isArray(this.item.option.default_options)) {
      this.selectOptions = this.item.option.default_options;
    }
    if (![undefined, null, ""].includes(this.value)) {
      this.setDefaultValue();
    } else {
      console.log("mounted", this.item.type);

    }
  },

  methods: {
    selectSearchData: _.debounce(function (search, loading, limit = 10) {
      if (this.item.option && Array.isArray(this.item.option.default_options))
        return;
      if (!this.item.api || !search) return;

      if (loading instanceof Function) loading(true);

      let params = {
        search: search,
        search_value: search,
        limit:
          this.item.param && this.item.param.limit
            ? this.item.param.limit
            : limit,
      };

      this.selectGetInitData(params, loading);
    }, 1000),
    async setDefaultValue() {
      if (
        this.item.option &&
        Array.isArray(this.item.option.default_options) &&
        this.item.type === "select"
      ) {
        if (this.item.option && this.item.option.multiple) {
          this.tmpValue = this.value;
        } else {
          this.tmpValue = this.item.option.default_options.find(
            (x) => x[this.item.option.list_pointer.code || "code"] == this.value
          );
        }
      } else if (this.item.type === "select-radio") {
        this.tmpValue = this.value;

        await this.$refs.provider.validate(this.tmpValue);
      } else if (this.item.type === "select") {
        if (this.item.option && this.item.option.multiple) {
          this.tmpValue = this.value;
        } else {
          this.tmpValue = {
            [this.item.option.list_pointer.code || "code"]: this.value,
            [this.item.option.list_pointer.label || "label"]: this.item
              .default_label
              ? this.item.default_label
              : this.item.option.default_label,
          };
        }
      } else if (this.item.type === "upload") {
        if (this.item.option && this.item.option.multiple) {
          let _tmpImages = JSON.parse(JSON.stringify(this.value));
          if (!Array.isArray(this.value)) {
            _tmpImages = [JSON.parse(JSON.stringify(this.value))];
          }

          for (let i = 0; i < _tmpImages.length; i++) {
            _tmpImages[i] = `${this.$_config.baseUrlUpload}/${_tmpImages[i]}`;
          }

          console.log("1");
          this.tmpImages = _tmpImages;
          this.tmpValue = this.value;
          await this.$refs.provider.validate(this.tmpValue);
        } else {
          console.log("2");
          this.tmpImage = `${this.$_config.baseUrlUpload}/${this.value}`;
          this.tmpValue = this.value;
          await this.$refs.provider.validate(this.tmpValue);
        }
      } else {
        this.tmpValue = this.value;
        await this.$refs.provider.validate(this.tmpValue);
      }
    },
    async selectGetInitData(extParams = {}, loading) {
      if (typeof extParams !== "object") return;
      if (!this.item.api) return;

      if (Array.isArray(this.item.option.default_options)) {
        return;
      }

      this.isLoading = true;

      let payload = {};

      if (this.item.param) {
        if (!this.item.param.page) payload.limit = 10;
        if (!this.item.param.per_page) payload.offset = 0;
        for (const _param of Object.keys(this.item.param)) {
          payload[_param] = this.item.param[_param];
        }
      } else {
        payload.limit = 10;
        payload.offset = 0;
      }

      const _payload = Object.assign(payload, extParams);

      const result = await this.$_api
        .get(this.item.api, _payload)
        .catch((err) => {
          this.isLoading = false;
          return {
            error: true,
            not_found: err ? err.not_found : false,
          };
        });

      if (result.error && !result.not_found) return;

      let responseData = result.not_found
        ? []
        : this.item.option.getterKey
          ? this.getListDataKey(result, this.item.option.getterKey)
          : result.data;

      if (this.item.option.filterBy) {
        if (this.item.option.filterBy.value != 'all') responseData = responseData
          .filter((x) => x[this.item.option.filterBy.key] == this.item.option.filterBy.value)
      }

      let processedData = [];
      for (const _data of responseData) {
        const _display = Array.isArray(this.item.option.list_pointer.display)
          ? this.item.option.list_pointer.display
          : [this.item.option.list_pointer.label || "label"];
        const _separator = this.item.option.list_pointer.separator || "-";

        let _label = [];
        for (const _d of _display) {
          if (_data[_d]) {
            _label.push(_data[_d]);
          }
        }

        processedData.push({
          ...(this.$listeners.selected instanceof Function ? _data : {}),

          [this.item.option.list_pointer.label || "label"]: _label.join(
            ` ${_separator} `
          ),
          [this.item.option.list_pointer.code || "code"]:
            _data[this.item.option.list_pointer.code || "code"],
        });
      }
      this.isLoading = false;
      if (loading instanceof Function) {
        loading(false);
      }
      this.selectOptions = processedData;
    },

    getListDataKey(data, _key) {
      const keys = _key.split(".");
      let tmpData = data;
      for (const key of keys) {
        tmpData = tmpData[key];
      }

      return tmpData;
    },

    async handleFileUpload(data) {
      const file = data.target.files && data.target.files[0];
      if (!file) return;

      if (this.item.require_gps) {
        try {
          const gps = await exifr.gps(file);
          const hasValidGPS = gps && typeof gps.latitude === 'number' && typeof gps.longitude === 'number';
          if (!hasValidGPS) {
            this.$_alert.error(
              "Foto ditolak",
              "Foto ditolak",
              "Foto tidak memiliki metadata GPS/Geotag lokasi. Pastikan GPS kamera aktif dan bukan foto dari WhatsApp/Screenshot"
            );
            data.target.value = "";
            return;
          }

          this.$emit("gps-captured", {
            field: this.item.setter || this.item.view_data,
            lat: gps.latitude,
            lng: gps.longitude,
          });
        } catch (err) {
          console.error("Gagal membaca exif GPS:", err);
          this.$_alert.error(
            "Gagal Membaca File",
            "Format file tidak valid atau rusak."
          );
          data.target.value = "";
          return;
        }
      }

      let param = {
        nama: Date.now().toString(),
        dir: this.item.directory,
        fileToUpload: data.target.files[0],
      };

      if (this.item.upload_type) {
        param.type = this.item.upload_type == ".kml" ? "polygon" : "photo";
      }

      const response = await this.$_api.upload(this.item.api, param);

      if (this.item.option && this.item.option.multiple) {
        this.tmpImages.push(URL.createObjectURL(data.target.files[0]));
      } else {
        this.tmpImage = URL.createObjectURL(data.target.files[0]);
      }

      const imageFolder = this.item.api.split("/")[0];
      const imageUrl = `${imageFolder}/${response}`;
      if (this.item.option && this.item.option.multiple) {
        if (!Array.isArray(this.tmpValue)) {
          this.tmpValue = [imageUrl];
        } else {
          this.tmpValue.push(imageUrl);
        }
      } else {
        this.tmpValue = imageUrl;
      }

      await this.$refs.provider.validate(this.tmpValue);
    },

    onRemoveImage() {
      this.tmpImage = null;
      this.tmpValue = null;
    },
    async onSelectRadio(data) {
      this.tmpValue = data[this.item.option.list_pointer.code] || "code";
      this.$emit("input", data[this.item.option.list_pointer.code || "code"]);

      await this.$refs.provider.validate(this.tmpValue);
    },

    removeImage(i) {
      this.tmpImages.splice(i, 1);
      if (Array.isArray(this.tmpValue)) {
        this.tmpValue.splice(i, 1);
      }
    },
  },

  watch: {
    tmpValue(t, f) {
      if ([null, undefined].includes(t) && [null, undefined].includes(f))
        return;

      if (
        typeof this.tmpValue === "object" &&
        !Array.isArray(this.tmpValue) &&
        this.tmpValue !== null
      ) {
        this.$emit(
          "input",
          this.tmpValue[this.item.option.list_pointer.code || "code"]
        );

        if (this.item.type === "upload") {
          if (this.item.option && this.item.option.multiple) {
            this.tmpImages = [];
          } else {
            this.tmpImage = null;
          }
        }
      } else {
        this.$emit("input", this.tmpValue);
      }
    },

    value(t, f) {
      this.tmpValue = t;
    },
    // 'item.option': {
    //   immediate: false,
    //   deep: true,
    //   handler(v) {
    //     if (v && v.default_options) {
    //       this.setDefaultValue()
    //     }
    //   }
    // }
  },
};
</script>
