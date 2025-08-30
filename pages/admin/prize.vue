<template>
  <div style="display: flex; flex-direction: column; min-height: 100vh; background: #f7f7f7;">
    <AdminTopBar />
    <div style="display: flex; flex: 1; min-height: 0;">
      <SidebarAdmin />
      <main style="flex: 1; padding: 32px;">
        <h1>Quản lý giải thưởng</h1>
        <div style="margin-top:32px;font-size:20px;color:#888;">Đang phát triển...</div>
      </main>
    </div>
  </div>
</template>
<script setup lang="ts">
import SidebarAdmin from '~/components/SidebarAdmin.vue'
import AdminTopBar from '~/components/AdminTopBar.vue'
</script>
