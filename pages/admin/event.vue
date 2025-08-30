<template>
  <div style="display: flex; flex-direction: column; min-height: 100vh; background: #f7f7f7;">
    <AdminTopBar />
    <div style="display: flex; flex: 1; min-height: 0;">
      <SidebarAdmin />
          <main style="flex: 1; padding: 32px;">
            <h1>Quản lý sự kiện</h1>
            <div style="display:flex;gap:48px;margin-top:32px;">
              <div style="display:flex;flex-direction:column;align-items:center;">
                <img src="/gapgau.png" alt="Gắp gấu" style="width:120px;margin-bottom:12px;border-radius:12px;box-shadow:0 2px 8px #0002;" />
                <label style="display:flex;align-items:center;gap:8px;font-size:18px;">
                  <input type="radio" name="eventType" value="gapgau" v-model="selectedEvent" style="width:22px;height:22px;border-radius:50%;accent-color:#015a3b;" />
                  Gắp gấu
                </label>
              </div>
              <div style="display:flex;flex-direction:column;align-items:center;">
                <img src="/vongquaymayyman.png" alt="Vòng quay may mắn" style="width:120px;margin-bottom:12px;border-radius:12px;box-shadow:0 2px 8px #0002;" />
                <label style="display:flex;align-items:center;gap:8px;font-size:18px;">
                  <input type="radio" name="eventType" value="vongquay" v-model="selectedEvent" style="width:22px;height:22px;border-radius:50%;accent-color:#015a3b;" />
                  Vòng quay may mắn
                </label>
              </div>
                <div style="display:flex;flex-direction:column;align-items:center;">
                  <div style="width:120px;height:120px;display:flex;align-items:center;justify-content:center;background:#eee;border-radius:12px;margin-bottom:12px;box-shadow:0 2px 8px #0002;font-size:42px;color:#999;">🚫</div>
                  <label style="display:flex;align-items:center;gap:8px;font-size:18px;">
                    <input type="radio" name="eventType" value="none" v-model="selectedEvent" style="width:22px;height:22px;border-radius:50%;accent-color:#015a3b;" />
                    Không có sự kiện
                  </label>
                </div>
            </div>
            <button @click="saveEvent" style="margin-top:32px;padding:10px 32px;background:#015a3b;color:#fff;border:none;border-radius:6px;font-size:18px;font-weight:bold;cursor:pointer;">Lưu lựa chọn</button>
          </main>
    </div>
  </div>
</template>
<script setup lang="ts">
import SidebarAdmin from '@/components/SidebarAdmin.vue'
import AdminTopBar from '@/components/AdminTopBar.vue'
import { ref } from 'vue'
const selectedEvent = ref(localStorage.getItem('activeEvent') || 'gapgau')
const saveEvent = () => {
  localStorage.setItem('activeEvent', selectedEvent.value)
  alert('Đã lưu lựa chọn!')
}
</script>
