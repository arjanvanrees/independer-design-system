<template>
  <fieldset
    :disabled="disabled"
    :aria-describedby="[$slots.default && `${groupId}-description`, error && `${groupId}-error`].filter(Boolean).join(' ') || undefined"
    :aria-invalid="error ? 'true' : undefined"
  >
    <legend class="block mb-1 font-semibold">
      {{ label }}
    </legend>

    <IndFormCheckbox
      v-for="(option, index) in options"
      :id="option.id || `${groupId}-option-${index}`"
      :key="`${typeof option.value}:${option.value}`"
      :name="name"
      :value="option.value"
      :label="option.label"
      :model-value="modelValue.includes(option.value)"
      :disabled="disabled || option.disabled"
      @update:model-value="updateOption(option.value, $event)"
    />

    <div
      v-if="$slots.default"
      :id="`${groupId}-description`"
    >
      <slot />
    </div>

    <p
      v-if="error"
      :id="`${groupId}-error`"
      class="mt-1 text-red-800"
    >
      {{ error }}
    </p>
  </fieldset>
</template>

<script setup lang="ts">
import { useId } from 'vue'

type Value = string | boolean
type Option = { value: Value, label: string, id?: string, disabled?: boolean }

const props = withDefaults(defineProps<{
  name: string
  label: string
  options: Option[]
  modelValue?: Value[]
  disabled?: boolean
  error?: string
}>(), {
  modelValue: () => [],
})

const emit = defineEmits<{
  'update:modelValue': [value: Value[]]
}>()

const groupId = useId()

function updateOption(value: Value, checked: boolean) {
  const values = props.modelValue.filter(selected => selected !== value)
  emit('update:modelValue', checked ? [...values, value] : values)
}
</script>
