<template>
  <NuxtPage />
import { useRouter } from 'vue-router'
import { onMounted } from 'vue'
const router = useRouter()
onMounted(() => {
  if (router.currentRoute.value.path === '/') {
    const event = localStorage.getItem('activeEvent')
    if (event === 'gapgau') router.replace('/gapgau')
    else if (event === 'vongquay') router.replace('/vongquay')
  }
})
</script>
</template>
