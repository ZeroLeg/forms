<template>
  <el-form-item :label="label">
    <el-input :modelValue="modelValue" @update:modelValue="emit('update:modelValue', $event)">
      <template #suffix>
        <el-icon class="el-input__icon find-icon" @click="dialogVisible = true">
          <Search />
        </el-icon>
      </template>
    </el-input>
    <el-dialog v-model="dialogVisible" title="Tips" width="500">
      <TableComponent @row-selected="handleRowSelected" />
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="dialogVisible = false">Cancel</el-button>
          <el-button type="primary" @click="dialogVisible = false"> Confirm </el-button>
        </div>
      </template>
    </el-dialog>
  </el-form-item>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import TableComponent from './TableComponent.vue'

defineProps<{
  label: string
  modelValue: string
}>()

const dialogVisible = ref(false)

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
}>()

const handleRowSelected = (user: { id: number; name: string }) => {
  emit('update:modelValue', user.name)
  dialogVisible.value = false
}
</script>
<style>
.find-icon {
  cursor: pointer;
}
</style>
