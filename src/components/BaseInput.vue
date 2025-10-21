<template>
  <el-form-item :label="label">
    <el-input :modelValue="modelValue" @update:modelValue="emit('update:modelValue', $event)" />
  </el-form-item>
</template>

<script setup lang="ts">
defineProps<{
  label: string
  modelValue: string
}>()

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
}>()
</script>
