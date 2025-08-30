<template>
  <div style="display: flex; flex-direction: column; min-height: 100vh; background: #f7f7f7;">
    <AdminTopBar />
    <div style="display: flex; flex: 1; min-height: 0;">
      <SidebarAdmin />
      <main style="flex: 1; padding: 32px; display: flex; align-items: center; justify-content: center;">
        <div style="font-size: 22px; color: #888;">Chọn chức năng ở sidebar để bắt đầu quản lý</div>
      </main>
    </div>
  </div>
</template>
<script setup lang="ts">
import SidebarAdmin from '~/components/SidebarAdmin.vue'
import AdminTopBar from '~/components/AdminTopBar.vue'
</script>
