<template>
  <div>
    <h2>Listado de Usuarios (Fila Seleccionada con Emit)</h2>

    <el-table
      :data="tableData"
      style="width: 100%"
      border
      stripe
      highlight-current-row
      @row-click="handleRowClick"
      :row-class-name="tableRowClassName"
    >
      <el-table-column prop="id" label="ID" width="180" />
      <el-table-column prop="name" label="Nombre" />
    </el-table>

    <div v-if="selectedUser">
      <el-alert
        :title="`Usuario Seleccionado y EMITIDO: ID ${selectedUser.id} - ${selectedUser.name}`"
        type="success"
        :closable="false"
        style="margin-top: 20px"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 1. Tipado de datos
interface User {
  id: number
  name: string
}

// 2. Definición del evento 'emit' 📢
// Definimos un evento llamado 'row-selected' que enviará un objeto de tipo User.
const emit = defineEmits<{
  (e: 'row-selected', value: User): void
}>()

// 3. Datos de ejemplo
const tableData: User[] = [
  { id: 1, name: 'Alicia Fernández' },
  { id: 2, name: 'Benito García' },
  { id: 3, name: 'Carla Pérez' },
  { id: 4, name: 'David Ruíz' },
]

// 4. Estado para la selección interna (mantener el resaltado)
const selectedUser = ref<User | null>(null)

// 5. Handler del evento @row-click: ¡Aquí es donde se hace el emit!
const handleRowClick = (row: User) => {
  // 1. Actualiza el estado interno para el resaltado visual
  selectedUser.value = row

  // 2. 🔥 EMITE EL EVENTO al componente padre con la fila seleccionada
  emit('row-selected', row)
}

// 6. Clase condicional para resaltar la fila seleccionada (para mejor UX)
const tableRowClassName = ({ row }: { row: User }) => {
  if (selectedUser.value && row.id === selectedUser.value.id) {
    return 'selected-row'
  }
  return ''
}
</script>

<style scoped>
h2 {
  margin-bottom: 20px;
  color: #409eff;
}

.selected-row {
  background-color: #ecf5ff !important;
  font-weight: bold;
}
</style>
