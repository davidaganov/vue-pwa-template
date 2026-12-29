<script setup lang="ts">
import { computed } from "vue"
import { TactButton } from "tact-ui"
import type { RouteLocationRaw } from "vue-router"

const props = withDefaults(
  defineProps<{
    type?: "primary" | "secondary" | "outline"
    disabled?: boolean
    loading?: boolean
    to?: RouteLocationRaw
  }>(),
  {
    type: "primary",
    disabled: false,
    loading: false,
    to: undefined
  }
)

const emit = defineEmits<{
  (e: "click", event: MouseEvent): void
}>()

const variant = computed(() => {
  if (props.type === "outline") return "outline"
  if (props.type === "secondary") return "soft"
  return "solid"
})

const color = computed(() => (props.type === "secondary" ? "neutral" : "primary"))
</script>

<template>
  <TactButton
    class="w-full"
    :color="color"
    :variant="variant"
    :disabled="disabled"
    :loading="loading"
    :to="to"
    @click="emit('click', $event)"
  >
    <slot />
  </TactButton>
</template>
