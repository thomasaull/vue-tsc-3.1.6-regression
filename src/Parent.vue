<script setup lang="ts">
import Child from './Child.vue'

defineProps<{
  multiple?: boolean
}>()
</script>

<template>
  <!-- Case A: plain binding (no v-for, no v-bind) -->
  <Child :multiple="multiple" />
</template>
