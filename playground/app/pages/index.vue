<template>
  <IndHeader />

  <main class="min-h-screen bg-interface py-8">
    <div class="grid-container grid-main">
      <header class="mb-8 col-span-12">
        <h1 class="h1">
          DS2 Vue Components
        </h1>
      </header>

      <form class="col-span-8">
        <IndFormFieldset
          title="Persoonlijke gegevens"
          class="card--first"
          :step="true"
          :section="{ state: 'editing' }"
        >
          <template #editing>
            <IndFormRow grid>
              <IndFormInput
                v-model="form.firstName"
                class="col-span-2"
                name="first-name"
                label="Voornaam"
                autocomplete="given-name"
                type="text"
              />

              <IndFormInput
                v-model="form.lastName"
                class="col-span-2"
                name="last-name"
                label="Achternaam"
                autocomplete="family-name"
                type="text"
              />
            </IndFormRow>

            <IndFormRow grid>
              <IndFormSelect
                v-model="form.product"
                class="col-span-2"
                name="product"
                label="Product"
                leading-icon="eva:briefcase-outline"
                :options="productOptions"
                default-option="Maak een keuze..."
              />

              <IndFormInput
                v-model="form.amount"
                class="col-span-2"
                name="amount"
                label="Bedrag"
                leading-icon="eva:credit-card-outline"
                type="number"
                inputmode="numeric"
                min="0"
                step="100"
                @step-up="form.amount += 100"
                @step-down="form.amount = Math.max(0, form.amount - 100)"
              />
            </IndFormRow>

            <IndFormRow>
              <IndFormInput
                v-model="form.electricityUsage"
                name="electricity-usage"
                label="Wat is je stroomverbruik?"
                leading-icon="eva:flash-outline"
                suffix="kWh per jaar"
                type="number"
                inputmode="numeric"
                min="0"
              />
            </IndFormRow>

            <IndFormRow>
              <IndFormCombobox
                v-model="form.supplier"
                name="supplier"
                label="Van wie krijg je nu energie?"
                :options="['Eneco', 'Essent', 'Vattenfall']"
                button-label="Toon energieleveranciers"
                empty-message="Geen leverancier gevonden."
              />
            </IndFormRow>

            <IndFormRow>
              <IndFormTextarea
                v-model="form.notes"
                name="notes"
                label="Opmerkingen"
                placeholder="Voeg hier je opmerkingen toe"
              />
            </IndFormRow>
          </template>
        </IndFormFieldset>

        <IndFormFieldset
          title="Voorkeuren"
          class="card--last"
          :step="true"
          :section="{ state: 'editing' }"
        >
          <template #editing>
            <IndFormRow>
              <IndFormTabs
                v-model="form.customerType"
                :options="customerTypeOptions"
              />
            </IndFormRow>

            <IndFormRow>
              <IndFormRadio
                id="contact-email"
                v-model="form.contact"
                name="contact"
                label="E-mail"
                value="email"
                advice
                advice-label="Snelst"
              />

              <IndFormRadio
                id="contact-phone"
                v-model="form.contact"
                name="contact"
                label="Telefoon"
                value="phone"
              />
            </IndFormRow>

            <IndFormRow>
              <IndFormCheckbox
                id="newsletter"
                v-model="form.newsletter"
                name="newsletter"
                label="Stuur mij productupdates"
                advice
              >
                <span class="mt-1 text-grey-dark">
                  Handig voor wijzigingen in dekking en voorwaarden.
                </span>
              </IndFormCheckbox>

              <IndFormCheckbox
                id="terms"
                v-model="form.terms"
                name="terms"
                label="Ik ga akkoord met de voorwaarden"
              />
            </IndFormRow>

            <IndFormRow>
              <IndFormRadioGroup
                name="disabled-radio"
                label="Uitgeschakelde radio-opties"
                model-value="selected"
                :options="[
                  { id: 'disabled-radio-checked', value: 'selected', label: 'Radio: geselecteerd' },
                  { id: 'disabled-radio-unchecked', value: 'unselected', label: 'Radio: niet geselecteerd' },
                ]"
                disabled
              />
            </IndFormRow>

            <IndFormRow>
              <IndFormCheckboxGroup
                name="disabled-checkbox"
                label="Uitgeschakelde checkbox-opties"
                :model-value="['selected']"
                :options="[
                  { id: 'disabled-checkbox-checked', value: 'selected', label: 'Checkbox: aangevinkt' },
                  { id: 'disabled-checkbox-unchecked', value: 'unselected', label: 'Checkbox: niet aangevinkt' },
                ]"
                disabled
              />
            </IndFormRow>

            <div class="mt-8 flex flex-wrap items-center gap-4">
              <IndButton
                label="Versturen"
                tone="filled-yellow"
                icon="eva:paper-plane-outline"
              />

              <IndButton
                label="Secundaire actie"
                tone="wire-purple"
              />

              <IndButton
                label="Link actie"
                tone="link"
              />

              <IndButtonToggle
                :state="showSummary"
                icon-primary="eva:eye-outline"
                label-primary="Toon samenvatting"
                icon-secondary="eva:eye-off-outline"
                label-secondary="Verberg samenvatting"
                @click="showSummary = !showSummary"
              />
            </div>
          </template>
        </IndFormFieldset>
      </form>

      <aside class="col-span-4">
        <IndShoppingcart>
          <template #summary>
            <IndShoppingcartSummary
              company="VGZbewuzt"
              logo="https://www.independer-static.nl/images/logos/maatschappijen/thumb/vgzbewuzt.svg"
              product="Basisverzekering"
            />
          </template>

          <template #content>
            Content
          </template>

          <template #footer>
            <IndShoppingcartFooter
              period="Je betaalt per maand"
              :price="13.31"
            />
          </template>
        </IndShoppingcart>
      </aside>
    </div>
  </main>

  <IndFooter />
</template>

<script setup>
defineOptions({
  name: 'BaseFormDemoPage',
})

const form = reactive({
  electricityUsage: '',
  firstName: '',
  lastName: '',
  product: '',
  supplier: null,
  amount: 1000,
  city: '',
  notes: '',
  customerType: 'new',
  contact: 'email',
  newsletter: true,
  terms: false,
})

const showSummary = ref(false)

const productOptions = [
  { label: 'Autoverzekering', value: 'car-insurance' },
  { label: 'Zorgverzekering', value: 'health-insurance' },
  { label: 'Hypotheek', value: 'mortgage' },
]

const customerTypeOptions = [
  { id: 'customer-new', name: 'customer-type', label: 'Nieuw', value: 'new' },
  { id: 'customer-existing', name: 'customer-type', label: 'Bestaand', value: 'existing' },
]
</script>
