<template>
  <label
    class="radio group flex flex-col p-4 border rounded-lg transition-all"
    :class="{
      '!border-green ring-1 ring-green': value === modelValue && !disabled,
      'cursor-pointer bg-white border-grey-light': !disabled,
      'cursor-not-allowed bg-grey-light border-grey': disabled,
    }"
    :for="id"
  >
    <div class="flex">
      <input
        :id="id"
        :ref="name"
        class="sr-only peer"
        type="radio"
        :name="name"
        :value="value"
        :checked="value === modelValue"
        :disabled="disabled"
        @change="emit('update:modelValue', $event.target.value)"
        @focus="emit('focus', $event)"
      >
      <div
        class="
                radio-icon
                relative
                block
                w-6
                h-6
                mr-2
                border border-grey
                rounded-xl
                transition-all
                ease-out
                shrink-0
                bg-white
                peer-enabled:hover:border-grey-dark
                group-hover:peer-enabled:border-grey-dark
                peer-focus:border-green peer-focus:ring-4
                ring-green/40
                peer-checked:border-green
                peer-enabled:peer-checked:hover:border-green-dark
                group-hover:peer-enabled:peer-checked:border-green-dark
                group-hover:peer-enabled:peer-checked:after:bg-green-dark
                peer-checked:after:absolute
                peer-checked:after:content-['']
                peer-checked:after:w-3
                peer-checked:after:h-3
                peer-checked:after:mt-[0.3125rem]
                peer-checked:after:ml-[0.3125rem]
                peer-checked:after:rounded-xl
                peer-checked:after:transition-all
                peer-checked:after:bg-green
                peer-disabled:bg-grey-light
                peer-disabled:border-grey
                peer-disabled:after:bg-grey
                peer-disabled:cursor-not-allowed
            "
      />

      <div class="flex flex-col w-full">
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
  modelValue: [String, Boolean],
  checked: Boolean,
  disabled: Boolean,
  advice: Boolean,
  adviceLabel: String,
  tooltip: Boolean,
  labelSecondary: String,
  price: Number,
})
</script>
