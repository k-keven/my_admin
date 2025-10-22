<template>
  <div class="user-reports-page">
    <div class="page-header">
      <h1>用户报表</h1>
      <div class="header-actions">
        <button @click="refreshData" class="btn-refresh">
          <i class="fas fa-sync-alt"></i>
          刷新
        </button>
        <button @click="exportData" class="btn-export">
          <i class="fas fa-download"></i>
          导出
        </button>
      </div>
    </div>

    <!-- 统计信息 -->
    <div class="stats-section">
      <div class="stat-card">
        <div class="stat-icon">
          <i class="fas fa-users"></i>
        </div>
        <div class="stat-content">
          <div class="stat-number">{{ totalUsers }}</div>
          <div class="stat-label">总用户数</div>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon">
          <i class="fas fa-money-bill-wave"></i>
        </div>
        <div class="stat-content">
          <div class="stat-number">${{ totalTaskCommission }}</div>
          <div class="stat-label">总任务佣金</div>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon">
          <i class="fas fa-gift"></i>
        </div>
        <div class="stat-content">
          <div class="stat-number">${{ totalRegistrationGift }}</div>
          <div class="stat-label">总注册赠送</div>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon">
          <i class="fas fa-chart-line"></i>
        </div> 
      </div>
    </div>

    <!-- 用户列表 -->
    <div class="user-list">
      <div class="list-header">
        <h3>用户列表</h3>
        <div class="list-info">
          共 {{ totalUsers }} 个用户
        </div>
      </div>
      
      <div class="data-table">
        <table>
          <thead>
            <tr>
              <th>ID</th>
              <th>用户名</th>
              <th>任务佣金</th>
              <th>注册赠送</th> 
            </tr>
          </thead>
          <tbody>
            <tr v-for="user in userList" :key="user.id">
              <td>{{ user.id }}</td>
              <td class="username">{{ user.username }}</td>
              <td class="amount task-commission">${{ user.TaskCommission }}</td>
              <td class="amount registration-gift">${{ user.registration_gift }}</td>
               
            </tr>
          </tbody>
        </table>
      </div>

      <!-- 空状态 -->
      <div v-if="userList.length === 0" class="empty-state">
        <i class="fas fa-users"></i>
        <p>暂无用户数据</p>
      </div>

      <!-- 加载状态 -->
      <div v-if="loading" class="loading-state">
        <div class="loading-spinner">
          <i class="fas fa-spinner fa-spin"></i>
          <span>加载中...</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// 响应式数据
const userList = ref([])
const totalUsers = ref(0)
const loading = ref(false)

// 计算属性
const totalTaskCommission = computed(() => {
  if (!userList.value || userList.value.length === 0) return '0.00'
  const total = userList.value.reduce((sum, user) => {
    return sum + parseFloat(user.TaskCommission || 0)
  }, 0)
  return total.toFixed(2)
})

const totalRegistrationGift = computed(() => {
  if (!userList.value || userList.value.length === 0) return '0.00'
  const total = userList.value.reduce((sum, user) => {
    return sum + parseFloat(user.registration_gift || 0)
  }, 0)
  return total.toFixed(2)
})

const totalAmount = computed(() => {
  if (!userList.value || userList.value.length === 0) return '0.00'
  const total = userList.value.reduce((sum, user) => {
    return sum + calculateTotalAmount(user)
  }, 0)
  return total.toFixed(2)
})

// 生命周期
onMounted(() => {
  fetchUserReports()
})

// 获取用户报表数据
const fetchUserReports = async () => {
  loading.value = true
  try {
    console.log('获取用户报表数据...')
    
    const response = await fetch('http://dadmin.kytech.me/api/user_reports.php')
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }
    
    const result = await response.json()
    console.log('用户报表接口返回数据:', result)
    
    if (result.code === '0' && result.data) {
      // 将对象数据转换为数组
      const userArray = Object.values(result.data)
      userList.value = userArray
      totalUsers.value = result.total || userArray.length
    } else {
      userList.value = []
      totalUsers.value = 0
      console.error('获取用户报表失败:', result.msg)
    }
  } catch (error) {
    console.error('获取用户报表数据失败:', error)
    userList.value = []
    totalUsers.value = 0
  } finally {
    loading.value = false
  }
}

// 计算用户总金额
const calculateTotalAmount = (user) => {
  if (!user) return 0
  const taskCommission = parseFloat(user.TaskCommission || 0)
  const registrationGift = parseFloat(user.registration_gift || 0)
  return taskCommission + registrationGift
}

// 查看用户详情
const viewUserDetail = (user) => {
  console.log('查看用户详情:', user)
  // 这里可以实现查看用户详情的逻辑
  alert(`用户详情：\nID：${user.id}\n用户名：${user.username}\n任务佣金：$${user.TaskCommission}\n注册赠送：$${user.registration_gift}`)
}

// 编辑用户
const editUser = (user) => {
  console.log('编辑用户:', user)
  // 这里可以实现编辑用户的逻辑
  alert(`编辑用户：${user.username}`)
}

// 刷新数据
const refreshData = () => {
  fetchUserReports()
}

// 导出数据
const exportData = () => {
  // 这里可以实现导出数据的逻辑
  const csvContent = generateCSV()
  downloadCSV(csvContent, 'user-reports.csv')
}

// 生成CSV内容
const generateCSV = () => {
  const headers = ['ID', '用户名', '任务佣金', '注册赠送', '总金额']
  const rows = userList.value.map(user => [
    user.id,
    user.username,
    user.TaskCommission,
    user.registration_gift,
    calculateTotalAmount(user)
  ])
  
  const csvContent = [headers, ...rows]
    .map(row => row.map(cell => `"${cell}"`).join(','))
    .join('\n')
  
  return csvContent
}

// 下载CSV文件
const downloadCSV = (content, filename) => {
  const blob = new Blob([content], { type: 'text/csv;charset=utf-8;' })
  const link = document.createElement('a')
  
  if (link.download !== undefined) {
    const url = URL.createObjectURL(blob)
    link.setAttribute('href', url)
    link.setAttribute('download', filename)
    link.style.visibility = 'hidden'
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
  }
}
</script>

<style scoped>
.user-reports-page {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.page-header h1 {
  margin: 0;
  color: #1f2937;
  font-size: 28px;
  font-weight: 600;
}

.header-actions {
  display: flex;
  gap: 12px;
}

.btn-refresh,
.btn-export {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-refresh {
  background-color: #3b82f6;
  color: white;
}

.btn-refresh:hover {
  background-color: #2563eb;
}

.btn-export {
  background-color: #10b981;
  color: white;
}

.btn-export:hover {
  background-color: #059669;
}

/* 统计信息样式 */
.stats-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-bottom: 20px;
}

.stat-card {
  background-color: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  gap: 15px;
}

.stat-icon {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
}

.stat-card:nth-child(1) .stat-icon {
  background-color: #dbeafe;
  color: #1e40af;
}

.stat-card:nth-child(2) .stat-icon {
  background-color: #d1fae5;
  color: #065f46;
}

.stat-card:nth-child(3) .stat-icon {
  background-color: #fef3c7;
  color: #92400e;
}

.stat-card:nth-child(4) .stat-icon {
  background-color: #e0e7ff;
  color: #3730a3;
}

.stat-content {
  flex: 1;
}

.stat-number {
  font-size: 24px;
  font-weight: bold;
  color: #1f2937;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 14px;
  color: #6b7280;
}

/* 用户列表样式 */
.user-list {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #e5e7eb;
}

.list-header h3 {
  margin: 0;
  color: #1f2937;
  font-size: 18px;
  font-weight: 600;
}

.list-info {
  color: #6b7280;
  font-size: 14px;
}

.data-table {
  overflow-x: auto;
}

.data-table table {
  width: 100%;
  border-collapse: collapse;
}

.data-table th,
.data-table td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #e5e7eb;
}

.data-table th {
  background-color: #f9fafb;
  font-weight: 600;
  color: #374151;
  font-size: 14px;
}

.data-table td {
  color: #374151;
  font-size: 14px;
}

.username {
  font-weight: 500;
  color: #2563eb;
}

.amount {
  font-weight: 600;
  font-family: 'Courier New', monospace;
}

.task-commission {
  color: #059669;
}

.registration-gift {
  color: #7c3aed;
}

.total-amount {
  color: #dc2626;
  font-weight: 700;
}

.actions {
  display: flex;
  gap: 8px;
}

.actions button {
  width: 32px;
  height: 32px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  font-size: 12px;
}

.btn-view {
  background-color: #3b82f6;
  color: white;
}

.btn-view:hover {
  background-color: #2563eb;
}

.btn-edit {
  background-color: #f59e0b;
  color: white;
}

.btn-edit:hover {
  background-color: #d97706;
}

/* 空状态样式 */
.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: #9ca3af;
}

.empty-state i {
  font-size: 48px;
  margin-bottom: 15px;
  opacity: 0.6;
}

.empty-state p {
  margin: 0;
  font-size: 16px;
}

/* 加载状态样式 */
.loading-state {
  text-align: center;
  padding: 40px 20px;
  color: #6b7280;
}

.loading-spinner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.loading-spinner i {
  font-size: 24px;
  color: #3b82f6;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .page-header {
    flex-direction: column;
    gap: 15px;
    align-items: flex-start;
  }
  
  .stats-section {
    grid-template-columns: 1fr;
  }
  
  .data-table {
    font-size: 12px;
  }
  
  .data-table th,
  .data-table td {
    padding: 8px;
  }
  
  .actions {
    flex-direction: column;
    gap: 4px;
  }
  
  .actions button {
    width: 28px;
    height: 28px;
  }
  
  .list-header {
    flex-direction: column;
    gap: 10px;
    align-items: flex-start;
  }
}
</style>
