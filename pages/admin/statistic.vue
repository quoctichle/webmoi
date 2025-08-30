<template>
  <div style="display: flex; flex-direction: column; min-height: 100vh; background: #f7f7f7;">
    <AdminTopBar />
    <div style="display: flex; flex: 1; min-height: 0;">
      <SidebarAdmin />
      <main style="flex: 1; padding: 32px;">
      <h1 style="margin-bottom: 8px;">Thống kê giải thưởng</h1>
      <p style="margin-bottom: 24px;">Chào mừng admin! Đây là khu vực thống kê giải thưởng.</p>
      <table border="1" cellpadding="8" style="margin-top:20px; min-width:900px; background: #fff;">
        <thead>
          <tr>
            <th>Mã quay thưởng</th>
            <th>Giải thưởng</th>
            <th>ID</th>
            <th>Facebook</th>
            <th>Link facebook</th>
            <th>Link nguồn</th>
            <th>Trạng thái</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(row, idx) in tableData" :key="idx">
            <td>{{ row[0] || '' }}</td>
            <td style="font-size:10px;">{{ row[5] || '' }}</td>
            <td>{{ row[1] || '' }}</td>
            <td>{{ row[2] || '' }}</td>
            <td>
              <template v-if="row[3]">
                <a :href="row[3]" target="_blank" rel="noopener noreferrer" style="font-size:10px;max-width:120px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;display:inline-block;vertical-align:middle;">{{ row[3] }}</a>
              </template>
              <template v-else>
                <span style="font-size:10px;max-width:120px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;display:inline-block;vertical-align:middle;">{{ row[3] || '' }}</span>
              </template>
            </td>
            <td>
              <template v-if="row[4]">
                <a :href="row[4]" target="_blank" rel="noopener noreferrer" style="font-size:10px;max-width:120px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;display:inline-block;vertical-align:middle;">{{ row[4] }}</a>
              </template>
              <template v-else>
                <span style="font-size:10px;max-width:120px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;display:inline-block;vertical-align:middle;">{{ row[4] || '' }}</span>
              </template>
            </td>
            <td>
              <select
                v-model="row[6]"
                :style="{
                  fontSize: '10px',
                  minWidth: '80px',
                  backgroundColor: row[6] === 'Đủ bước' ? '#d4f8e8' : (row[6] === 'Thiếu bước' ? '#ffd6d6' : '#fff'),
                  color: row[6] === 'Đủ bước' ? 'green' : (row[6] === 'Thiếu bước' ? 'red' : '#333'),
                  border: '1px solid #ccc',
                  borderRadius: '4px',
                  padding: '2px 6px'
                }"
              >
                <option :value="'Đủ bước'">Đủ bước</option>
                <option :value="'Thiếu bước'">Thiếu bước</option>
              </select>
            </td>
          </tr>
        </tbody>
      </table>
      <div class="mb-4">
        <button class="btn" @click="showModalNhapDuLieu = true">Nhập dữ liệu</button>
        <button class="btn" @click="exportData">Xuất dữ liệu</button>
        <button class="btn" @click="showModalMaQuayThuong = true">Nhập mã quay thưởng</button>
        <button class="btn" @click="showModalPhanThuong = true">Nhập phần thưởng</button>
      </div>
      <div v-if="showModalNhapDuLieu" style="position:fixed;top:0;left:0;width:100vw;height:100vh;background:rgba(0,0,0,0.4);display:flex;align-items:center;justify-content:center;z-index:1000;">
        <div style="background:#fff;padding:32px;border-radius:12px;width:70vw;max-width:900px;box-shadow:0 2px 16px #0003;position:relative;margin-left:0;">
          <span style="position:absolute;top:12px;right:16px;font-size:24px;cursor:pointer;" @click="showModalNhapDuLieu = false">&times;</span>
          <h3 style="margin-bottom:16px;">Nhập file Excel cho dữ liệu (cột 2, 3, 4, 5)</h3>
          <input type="file" @change="handleExcel(2, $event)" />
        </div>
      </div>
      <div v-if="showModalMaQuayThuong" style="position:fixed;top:0;left:0;width:100vw;height:100vh;background:rgba(0,0,0,0.4);display:flex;align-items:center;justify-content:center;z-index:1000;">
        <div style="background:#fff;padding:32px;border-radius:12px;width:70vw;max-width:900px;box-shadow:0 2px 16px #0003;position:relative;margin-left:0;">
          <span style="position:absolute;top:12px;right:16px;font-size:24px;cursor:pointer;" @click="showModalMaQuayThuong = false">&times;</span>
          <h3 style="margin-bottom:16px;">Nhập file Excel mã quay thưởng (cột 1)</h3>
          <input type="file" @change="handleExcel(1, $event)" />
        </div>
      </div>
      <div v-if="showModalPhanThuong" style="position:fixed;top:0;left:0;width:100vw;height:100vh;background:rgba(0,0,0,0.4);display:flex;align-items:center;justify-content:center;z-index:1000;">
        <div style="background:#fff;padding:32px;border-radius:12px;width:70vw;max-width:900px;box-shadow:0 2px 16px #0003;position:relative;margin-left:0;">
          <span style="position:absolute;top:12px;right:16px;font-size:24px;cursor:pointer;" @click="showModalPhanThuong = false">&times;</span>
          <h3 style="margin-bottom:16px;">Nhập file Excel phần thưởng (cột 2)</h3>
          <input type="file" @change="handleExcel(5, $event)" />
        </div>
      </div>
      </main>
    </div>
  </div>
</template>
<script setup lang="ts">
import { ref } from 'vue'
import SidebarAdmin from '~/components/SidebarAdmin.vue'
import AdminTopBar from '~/components/AdminTopBar.vue'
const showModalNhapDuLieu = ref(false)
const showModalMaQuayThuong = ref(false)
const showModalPhanThuong = ref(false)
const tableData = ref<string[][]>([])
const handleExcel = async (col: number, e: Event) => {
  const target = e.target as any
  const file = target.files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = async (evt) => {
    const data = evt.target?.result
    const XLSX = await import('xlsx')
    const workbook = XLSX.read(data, { type: 'binary' })
    const sheet = workbook.Sheets[workbook.SheetNames[0]]
    const rows = XLSX.utils.sheet_to_json(sheet, { header: 1 })
    rows.forEach((row: any, idx: number) => {
      if (!tableData.value[idx]) tableData.value[idx] = []
      if (col === 1) {
        tableData.value[idx][0] = row[0]
      } else if (col === 2) {
        const maQuayThuong = row[0]
        for (let i = 0; i < tableData.value.length; i++) {
          if (tableData.value[i][0] === maQuayThuong) {
            for (let j = 1; j <= 4; j++) {
              tableData.value[i][j] = row[j]
            }
          }
        }
      }
      if (col === 6) {
        const maQuayThuong = row[0]
        const giaiThuong = row[1]
        for (let i = 0; i < tableData.value.length; i++) {
          if (tableData.value[i][0] === maQuayThuong) {
            tableData.value[i][5] = giaiThuong
          }
        }
      }
    })
  }
  reader.readAsBinaryString(file)
}
const exportData = () => {
  import('xlsx').then(XLSX => {
    const ws = XLSX.utils.aoa_to_sheet(tableData.value)
    const wb = XLSX.utils.book_new()
    XLSX.utils.book_append_sheet(wb, ws, 'Sheet1')
    XLSX.writeFile(wb, 'export.xlsx')
  })
}
</script>
