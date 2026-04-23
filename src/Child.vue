<script setup lang="ts">
defineProps<{
  multiple: boolean
}>()
</script>

<template>
  <div>multiple prop on child is: {{ multiple }}</div>
</template>
