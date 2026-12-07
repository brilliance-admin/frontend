<template>

  <div
    class="related-field d-flex align-start ga-2 w-100"
    :class="{ 'related-field-dual': isDualList() }"
  >
    <div class="flex-grow-1" style="min-width: 0">
      <template v-if="!isDualList()">
        <v-autocomplete
          :density="density"
          :variant="variant"
          :clearable="!isReadOnly()"
          v-model="value"
          :label="isFilter ? undefined : field.label"
          :messages="getMessages()"
          :readonly="isReadOnly()"
          :menu-icon="isReadOnly() ? null : undefined"
          :placeholder="isFilter ? undefined : $t('inputStringForSearch')"

          :items="choices"
          :multiple="isMany()"
          :loading="loading || apiLoading"
          chips
          :closable-chips="!isReadOnly()"
          persistent-hint
          no-filter
          hide-selected

          :return-object="true"
          item-value="key"
          item-title="title"

          :append-inner-icon="isMany() ? 'mdi-share-variant' : null"

          :search="search"
          @update:search="updateSearch"
          @update:focused="onFocusUpdate"
          @update:menu="onMenuUpdate"
          @update:modelValue="onChange"
        >
          <template v-if="!isFilter" #label>
            <span class="field-title">{{ field.label }}</span>
            <span v-if="field.required" class="required-star">*</span>
          </template>

          <template v-slot:chip="{ item }">
            <v-chip
              :class="relatedChipClass(item)"
              :href="relatedDetailHref(item)"
              :link="hasRelatedDetail(item)"
              :closable="!isReadOnly()"
              @mousedown.stop
              @click.stop="openRelatedDetail($event, item)"
              @click:close="removeChip(item)"
              :text="item.title"
            ></v-chip>
          </template>

          <template v-slot:item="{ props, item }">
            <v-list-item
              v-bind="props"
              :title="item.title"
            ></v-list-item>
          </template>

        </v-autocomplete>
      </template>

      <template v-else>
        <div class="field-title-section">
          <span class="field-title">{{ field.label }}</span>
          <span v-if="field.required" class="required-star">*</span>
        </div>

        <v-card
          variant="elevated"
          class="dial-list-card"
          :loading="loading || apiLoading"
        >

          <v-card-text>
            <v-row>
              <v-col cols="6 dial-list-col">
                <v-text-field
                  v-model="search"
                  :label="$t('inputStringForSearch')"
                  @update:modelValue="updateSearch"
                  @focus="refreshChoicesIfFormDataUpdated"
                  density="compact"
                    :readonly="isReadOnly()"
                />

                <v-card
                  style="height: 320px;"
                >
                  <v-list
                    style="height: 100%; overflow-y: auto;"
                    density="compact"
                    :disabled="apiLoading || loading"
                    class="dial-list-list-card"
                  >
                    <v-list-item
                      v-for="item in leftChoices"
                      :key="item.key"
                      :title="item.title"
                      @click="addItem(item)"
                      :disabled="isReadOnly()"
                    />
                  </v-list>
                </v-card>
              </v-col>

              <v-col cols="6 dial-list-col">
                <div
                  class="dial-list-selected-text text-caption"
                >
                  <template v-if="!isReadOnly()">
                    {{ $t('selected') }}
                  </template>
                </div>

                <v-card
                  style="height: 320px;"
                >
                  <v-list
                    style="height: 100%; overflow-y: auto;"
                    density="compact"
                    :disabled="apiLoading || loading"
                    class="dial-list-list-card"
                  >
                    <v-list-item
                      v-for="item in rightChoices"
                      :key="item.key"
                      :title="item.title"
                      @click="removeItem(item)"
                      :disabled="isReadOnly()"
                    />
                  </v-list>
                </v-card>
              </v-col>
            </v-row>
          </v-card-text>
        </v-card>
        <div class="field-help-text text-caption mt-1">
          <template v-if="totalChoicesCount !== null">
            {{ $t('relatedCounter', { shown: currentChoicesCount, total: totalChoicesCount }) }}
          </template>
          <template v-else>
            {{ $t('relatedCurrentCounter', { shown: currentChoicesCount }) }}
          </template>
        </div>
        <div v-if="!isFilter && field.help_text" class="field-help-text text-caption mt-1">
          {{ field.help_text }}
        </div>
      </template>
    </div>

    <FormCreate
      v-if="canCreateRelated"
      :title="relatedCategorySchema.title"
      :admin-schema="adminSchema"
      :category-schema="relatedCategorySchema"
      @created="addCreatedRelated"
    >
      <template #activator="{ props }">
        <v-btn
          v-bind="props"
          class="flex-shrink-0"
          icon="mdi-plus"
          size="small"
          variant="flat"
          color="secondary"
        />
      </template>
    </FormCreate>
  </div>
</template>

<script>
import { defaultProps, validateProps } from '/src/utils/fields.js'
import { getTableAutocomplete } from '/src/api/autocomplete'
import { detailUrl } from '/src/api/schema'
import FormCreate from '/src/components/table/FormCreate.vue'

export default {
  props: {
    ...defaultProps,
    formType: {type: String, required: false},
  },
  components: {
    FormCreate,
  },
  emits: ["changed"],
  data(props) {
    return {
      value: null,
      formData: null,
      apiLoading: false,
      choices: [],
      currentChoicesCount: 0,
      totalChoicesCount: null,
      search: '',
      choicesLoaded: false,
      formDataUpdated: false,
    }
  },
  created() {
    validateProps(this)
    if (!this.isFilter) {
      this.value = this.field.default
    }

  },
  computed: {
    relatedCategorySchema() {
      if (!this.adminSchema) return
      if (!this.field.related_group || !this.field.related_category) return

      return this.adminSchema.get_category(
        this.field.related_group,
        this.field.related_category
      )
    },
    canCreateRelated() {
      // В фильтре и readonly-поле создание связи недоступно.
      if (this.isFilter || this.isReadOnly()) return false

      if (!this.relatedCategorySchema) return false

      return this.relatedCategorySchema.getTableInfo().can_create
    },
    rightChoices() {
      return this.value || []
    },
    leftChoices() {
      const selectedKeys = new Set((this.value || []).map(i => i.key))
      return this.choices.filter(i => !selectedKeys.has(i.key))
    },
  },
  methods: {
    addCreatedRelated(createResult) {
      const created = createResult.choice
      if (!created) {
        throw new Error('Created related record does not contain choice')
      }

      // В many новая связь добавляется к выбранным.
      if (this.isMany()) {
        this.value = [...(this.value || []), created]
      }

      // В одиночном поле новая связь заменяет текущую.
      else {
        this.value = created
      }

      this.onChange(this.value)
      this.updateChoices()
    },
    relatedChipClass(item) {
      return {
        'autocomplete-chip': true,
        'autocomplete-chip-link': this.hasRelatedDetail(item),
      }
    },
    hasRelatedDetail(item) {
      return Boolean(this.relatedDetailRoute(item))
    },
    openRelatedDetail(event, item) {
      if (event.target.closest('.v-chip__close')) return

      if (event.ctrlKey || event.metaKey || event.shiftKey) return

      const route = this.relatedDetailRoute(item)
      if (!route) return

      event.preventDefault()

      if (
        this.formType === 'edit'
        && !window.confirm(this.$t('leaveEditPage'))
      ) return

      this.$router.push(route)
    },
    relatedDetailHref(item) {
      const route = this.relatedDetailRoute(item)
      if (!route) return

      return this.$router.resolve(route).href
    },
    relatedDetailRoute(item) {
      // В фильтре ссылка не нужна.
      if (this.isFilter) return undefined

      // Без маршрута переход невозможен.
      if (!this.field.related_group || !this.field.related_category) return undefined

      return detailUrl(
        this.field.related_group,
        this.field.related_category,
        item.key
      )
    },
    isReadOnly() {
      return this.readOnly
    },
    getMessages() {
      if (this.isFilter) return []
      return this.field.help_text || []
    },
    updateFormData(initFormData) {
      this.updateFormContext(initFormData)
      this.value = initFormData[this.fieldSlug]
    },
    updateFormContext(formData) {
      this.formData = formData
      this.formDataUpdated = true
    },
    updateSearch(search) {
      this.search = search
      this.updateChoices()
    },
    onMenuUpdate(isOpen) {
      if (!isOpen) return
      this.refreshChoicesIfFormDataUpdated()
    },
    onFocusUpdate(focused) {
      if (focused) this.refreshChoicesIfFormDataUpdated()
    },
    refreshChoicesIfFormDataUpdated() {
      if (this.apiLoading) return
      if (this.choicesLoaded && !this.formDataUpdated) return

      this.formDataUpdated = false
      this.updateChoices()
    },
    updateChoices() {
      if (this.isReadOnly()) return

      this.apiLoading = true

      var existedChoices = []
      if (this.value) {
        if (this.isMany()) {
          existedChoices = this.value
        }
        else {
          existedChoices = [this.value]
        }
      }

      getTableAutocomplete({
        group: this.categorySchema.group,
        category: this.categorySchema.category,
        subcategory: this.categorySchema.subcategory,
        parent_pk: this.parentPk,

        search_string: this.search || '',
        limit: 30,
        field_slug: this.fieldSlug,
        inline_field_slug: this.inlineFieldSlug,
        is_filter: this.isFilter,
        form_data: this.formData || {},
        existed_choices: existedChoices,
        action_name: this.actionName,
      }).then(response => {
        this.choices = response.data.records
        this.currentChoicesCount = response.data.current_count
        this.totalChoicesCount = response.data.total_count
        this.choicesLoaded = true
        this.apiLoading = false
      }).catch(error => {
        this.choicesLoaded = false
        this.apiLoading = false

        const errorResult = this.$handleError(
          error,
          this.$t('errorTitles.loadChoices', { field: this.fieldSlug })
        )
        if (errorResult.fieldErrors) {
          this.$refs.fieldscontainer.updateErrors(errorResult.fieldErrors)
        }
        if (errorResult.persistentMessage) {
          this.persistentMessageDialog = true
          this.persistentMessage = errorResult.persistentMessage
        }
      })
    },
    onChange(newValue) {
      this.value = newValue
      this.$emit('changed', this.value)
    },
    isMany() {
      return this.field.many
    },
    isDualList() {
      return this.field.dual_list && this.isMany() && !this.isFilter
    },
    addItem(item) {
      if (this.isReadOnly()) return

      if (!this.value) {
        this.value = []
      }
      this.value.push(item)
      this.onChange(this.value)
    },
    removeItem(item) {
      if (this.isReadOnly()) return

      this.value = this.value.filter(i => i.key !== item.key)
      this.onChange(this.value)
    },
    removeChip(item) {
      if (this.isReadOnly()) return

      // У множественного поля удаляется только выбранная связь.
      if (this.isMany()) {
        this.removeItem(item)
        return
      }

      // Одиночное поле очищается целиком.
      this.value = null
      this.onChange(this.value)
    },
  },
}
</script>
