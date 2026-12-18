<template>
  <div>
    <IndFormLabel
      v-if="label"
      :name="name"
      :description="descriptionTop"
      :label="label"
      :label-classes="labelClasses"
      :tooltip="tooltip"
    />

    <div class="relative">
      <Icon
        v-if="leadingIcon"
        :name="leadingIcon"
        class="absolute ml-3 mt-3"
      />

      <div
        v-if="suffix || trailingIcon || steps"
        ref="trailingRef"
        class="pointer-events-none absolute right-3 inset-y-0 flex items-center gap-2"
      >
        <span
          v-if="suffix"
          :id="suffixId"
          class="pointer-events-none whitespace-nowrap text-sm text-grey-dark"
        >
          {{ suffix }}
        </span>

        <Icon
          v-if="trailingIcon"
          :name="trailingIcon"
          class="text-purple"
        />

        <div
          v-if="steps"
          class="pointer-events-auto flex gap-2"
        >
          <button
            class="text-purple hover:text-purple-dark"
            @click.prevent="stepDown"
          >
            <Icon name="eva:minus-circle-outline" />
          </button>

          <button
            class="text-purple hover:text-purple-dark"
            @click.prevent="stepUp"
          >
            <Icon name="eva:plus-circle-outline" />
          </button>
        </div>
      </div>

      <input
        :id="name"
        :ref="name"
        v-maska="mask"
        class="
          block
          h-12
          py-[0.6875rem]
          px-3
          border border-grey
          rounded-lg
          w-full
          transition-all
          ease-out
          bg-white
          hover:border-grey-dark
          outline-none
          appearance-none
          disabled:bg-grey-light
          disabled:border-grey
          disabled:cursor-not-allowed
        "
        :class="{ 'border-red-800': error, 'pl-10': leadingIcon, 'pr-12': trailingIcon, 'pr-20': steps }"
        :style="suffix ? { paddingRight: `calc(${trailingWidth}px + 1.5rem)` } : undefined"
        :aria-describedby="suffix ? suffixId : undefined"
        :type="type"
        :name="name"
        :value="modelValue"
        :inputmode="inputmode"
        :pattern="pattern"
        :min="min"
        :autocomplete="autocomplete"
        :disabled="disabled"
        :placeholder="placeholder"
        @input="emit('update:modelValue', $event.target.value)"
        @blur="emit('blur', $event)"
        @focus="emit('focus', $event)"
      >
    </div>

    <div
      v-if="error"
      class="mt-1 text-red-800"
    >
      {{ error }}
    </div>
    <div
      v-if="description"
      class="mt-2 text-grey-dark"
    >
      {{ description }}
    </div>
  </div>
</template>

<script setup>
import { vMaska } from 'maska/vue'
import { ref, useId } from 'vue'
import { useElementSize } from '@vueuse/core'

const trailingRef = ref(null)
const { width: trailingWidth } = useElementSize(trailingRef)
const suffixId = `${useId()}-suffix`

const emit = defineEmits(['update:modelValue', 'input', 'blur', 'focus', 'step-up', 'step-down'])

defineProps({
  name: String,
  label: String,
  type: String,
  tooltip: {
    type: Boolean,
    default: false,
  },
  modelValue: [String, Number],
  inputmode: String,
  pattern: String,
  min: String,
  autocomplete: String,
  leadingIcon: String,
  trailingIcon: String,
  suffix: String,
  disabled: Boolean,
  steps: Boolean,
  description: String,
  descriptionTop: String,
  placeholder: String,
  labelClasses: String,
  error: String,
  mask: [String, Object],
})

const stepUp = () => {
  emit('step-up')
}

const stepDown = () => {
  emit('step-down')
}
</script>

<style scoped>
input[type='date']::-webkit-calendar-picker-indicator {
    display: none;
}
</style>
