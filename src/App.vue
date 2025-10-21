<template>
  <el-form :model="formModel" label-position="top">
    <component
      v-for="(inputConfig, index) in inputConfigs"
      :is="getInputType(inputConfig)"
      v-model="formModel[inputConfig.nameForm]"
      :key="index"
      :label="inputConfig.label"
    />
  </el-form>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

import BaseInput from './components/BaseInput.vue'
import DialogInput from './components/DialogInput.vue'

const formModel = reactive<FormState>({
  name: '',
  region: '',
  city: '',
})

// 1. Definición del FormState (Se mantiene igual)
interface FormState {
  name: string
  region: string
  city: string
}

// 2. Define el tipo para las claves de FormState
type FormKeys = keyof FormState // Resultado: 'name' | 'region'

// 3. Define el tipo para la configuración del input
interface InputConfig {
  label: string
  // ⚠️ CAMBIO CLAVE: nameForm solo puede ser una de las claves válidas
  nameForm: FormKeys
  default: string
}

// 4. Aplica el nuevo tipo al array reactivo
const inputConfigs: InputConfig[] = reactive([
  { label: 'Name', nameForm: 'name', default: '' },
  { label: 'Region', nameForm: 'region', default: 'Adrian' },
  { label: 'City', nameForm: 'city', default: '' },
])

const getInputType = (param: InputConfig) => {
  return param.nameForm !== 'city' ? BaseInput : DialogInput
}
</script>
