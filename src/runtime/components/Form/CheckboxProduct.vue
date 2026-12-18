<template>
  <label
    class="checkbox group flex flex-col p-4 border rounded-lg transition-all"
    :class="{
      '!border-green ring-1 ring-green': modelValue && !disabled,
      'cursor-pointer border-grey-light hover:border-grey': !disabled,
      'cursor-not-allowed border-grey bg-grey-light': disabled,
    }"
    :for="id"
  >
    <div class="flex pb-4">
      <input
        :id="id"
        :ref="name"
        class="sr-only peer"
        type="checkbox"
        :name="name"
        :value="value"
        :checked="modelValue"
        :disabled="disabled"
        @change="emit('update:modelValue', $event.target.checked)"
        @focus="emit('focus', $event)"
      >
      <div class="checkbox-icon " />

      <div class="flex flex-col w-full ml-2">
        <div class="flex">
          <span
            class="font-serif text-purple-dark font-bold"
            :class="{ 'text-grey-dark': disabled }"
          >{{ label }}</span>

          <Icon
            v-if="tooltip"
            name="eva:info-outline"
            class="ml-2 cursor-pointer text-grey-dark"
          />
        </div>

        <p
          v-if="labelSecondary"
          class="text-grey-dark"
        >{{ labelSecondary }}</p>

        <IndPriceQuote
          v-if="price"
          :price="price"
          :without-symbol="true"
          text-append=" per maand"
          class="font-semibold text-grey-darker"
        />

        <IndPill
          v-if="advice"
          class="mt-1 self-start"
          color="brand-primary"
          :label="adviceLabel"
        />
      </div>
    </div>

    <slot />
  </label>
</template>

<script setup>
const emit = defineEmits(['update:modelValue', 'focus'])

defineProps({
  id: String,
  name: String,
  label: String,
  value: String,
  disabled: Boolean,
  advice: Boolean,
  adviceLabel: String,
  tooltip: Boolean,
  labelSecondary: String,
  price: Number,
  modelValue: Boolean,
})
</script>
