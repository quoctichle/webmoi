<template>
  <aside style="width: 220px; background: #015a3b; color: #fff; padding: 32px 0 0 0; box-shadow: 2px 0 8px #0001; height: 100vh; border-right: 2px solid #fff;">
    <nav style="display: flex; flex-direction: column; gap: 16px;">
  <div :style="navStyle('home')" @click="goTo('home')">Trang chủ</div>
  <div :style="navStyle('event')" @click="goTo('event')">Quản lý sự kiện</div>
  <div :style="navStyle('prize')" @click="goTo('prize')">Quản lý giải thưởng</div>
  <div :style="navStyle('statistic')" @click="goTo('statistic')">Thống kê giải thưởng</div>
    </nav>
  </aside>
</template>

<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router'
const router = useRouter()
const route = useRoute()
const navStyle = (type: string) => {
  const isActive = (
    (type === 'home' && route.path === '/admin') ||
    (type === 'event' && route.path === '/admin/event') ||
    (type === 'prize' && route.path === '/admin/prize') ||
    (type === 'statistic' && route.path === '/admin/statistic')
  )
  return {
    padding: '12px 24px',
    cursor: 'pointer',
    fontWeight: 'bold',
    background: isActive ? '#fff' : '',
    color: isActive ? '#222' : '#fff',
    borderRadius: isActive ? '8px 0 0 8px' : '',
  }
}
const goTo = (type: string) => {
  if (type === 'home') router.push('/admin')
  else if (type === 'event') router.push('/admin/event')
  else if (type === 'prize') router.push('/admin/prize')
  else if (type === 'statistic') router.push('/admin/statistic')
  else router.push('/admin')
}
</script>
