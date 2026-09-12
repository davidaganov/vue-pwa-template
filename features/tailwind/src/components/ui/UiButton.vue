<script setup lang="ts">
import { computed } from "vue"
import { type RouteLocationRaw, RouterLink } from "vue-router"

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

const isDisabled = computed(() => props.disabled || props.loading)

const buttonClasses = computed(() => [
  "inline-flex items-center justify-center w-full rounded-lg px-5 py-2.5 transition-all duration-300 no-underline",
  {
    "bg-primary shadow-[0_0_20px_rgba(139,92,246,0.3)] hover:brightness-110 cursor-pointer":
      props.type === "primary",
    "bg-secondary border border-white/10 hover:brightness-110 cursor-pointer":
      props.type === "secondary",
    "border border-primary/50 bg-primary/5 hover:brightness-110 cursor-pointer": props.type === "outline",
    "opacity-50 cursor-not-allowed pointer-events-none": isDisabled.value
  }
])

const textClasses = computed(() => [
  "text-sm font-medium tracking-wide",
  {
    "text-white": props.type === "primary" || props.type === "secondary",
    "text-primary": props.type === "outline"
  }
])

const onClick = (event: MouseEvent) => {
  if (isDisabled.value) {
    event.preventDefault()
    return
  }
  emit("click", event)
}
</script>

<template>
  <RouterLink
    v-if="to"
    :to="to"
    :class="buttonClasses"
    :aria-disabled="isDisabled || undefined"
    :tabindex="isDisabled ? -1 : undefined"
    @click="onClick"
  >
    <span
      v-if="!loading"
      :class="textClasses"
    >
      <slot />
    </span>
    <span
      v-else
      class="text-sm font-medium text-white opacity-70"
    >
      Loading...
    </span>
  </RouterLink>

  <button
    v-else
    type="button"
    :class="buttonClasses"
    :disabled="isDisabled"
    @click="onClick"
  >
    <span
      v-if="!loading"
      :class="textClasses"
    >
      <slot />
    </span>
    <span
      v-else
      class="text-sm font-medium text-white opacity-70"
    >
      Loading...
    </span>
  </button>
</template>
