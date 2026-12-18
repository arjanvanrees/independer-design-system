<template>
  <div>basic</div>

  <IndFormInput
    name="usage"
    label="Electricity usage"
    suffix="kWh per jaar"
    :model-value="2400"
  />
  <IndFormInput
    name="plain-input"
    label="Plain input"
    model-value="Unchanged"
  />

  <IndFormCheckboxGroup
    v-model="products"
    name="products"
    label="Products"
    :options="options"
    error="Select at least one product."
  >
    Select all that apply.
  </IndFormCheckboxGroup>
  <output id="products-value">{{ JSON.stringify(products) }}</output>

  <IndFormCheckboxGroup
    v-model="products"
    name="disabled-products"
    label="Disabled products"
    :options="disabledOptions"
    disabled
  />

  <template
    v-for="(state, index) in states"
    :key="index"
  >
    <IndFormCheckboxProduct
      :id="`checkbox-product-${index}`"
      :name="`checkbox-product-${index}`"
      :label="`Checkbox product ${index}`"
      :model-value="state.checked"
      :disabled="state.disabled"
    />
    <IndFormRadioProduct
      :id="`radio-product-${index}`"
      :name="`radio-product-${index}`"
      :label="`Radio product ${index}`"
      value="selected"
      :model-value="state.checked ? 'selected' : ''"
      :disabled="state.disabled"
    />
  </template>
</template>

<script setup>
import { ref } from 'vue'

const products = ref(['electricity', 'gas', 'unavailable'])
const options = [
  { value: 'electricity', label: 'Electricity', id: 'electricity' },
  { value: false, label: 'Other' },
  { value: 'gas', label: 'Gas', disabled: true },
]
const disabledOptions = options.map(option => ({ ...option, id: undefined }))
const states = [
  { disabled: false, checked: false },
  { disabled: false, checked: true },
  { disabled: true, checked: false },
  { disabled: true, checked: true },
]
</script>
