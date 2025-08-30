<template>
  <div>
    <h1 v-if="showNoEvent">Không có sự kiện</h1>
    <p v-if="showNoEvent">Hiện tại không có sự kiện nào đang diễn ra. Vui lòng quay lại sau!</p>
  </div>
</template>
<script setup lang="ts">
import { useRouter } from 'vue-router'
import { onMounted, ref } from 'vue'
const router = useRouter()
const showNoEvent = ref(false)
onMounted(() => {
  const event = localStorage.getItem('activeEvent')
  if (event === 'gapgau') router.replace('/gapgau')
  else if (event === 'vongquay') router.replace('/vongquay')
  else showNoEvent.value = true
  if (event === 'none') showNoEvent.value = true
})
</script>
