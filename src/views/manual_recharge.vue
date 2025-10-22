<template>
  <div class="manual-recharge-page">
    <div class="page-header">
      <h1>手工充值</h1>
      <p class="subtitle">为用户账户手动添加余额</p>
    </div>

    <!-- 调试信息 -->
    <!-- <div class="debug-info" style="background: #f0f9ff; padding: 15px; border-radius: 8px; margin-bottom: 20px; border-left: 3px solid #1890ff;">
      <h4 style="margin: 0 0 10px 0; color: #1890ff;">调试信息</h4>
      <p style="margin: 5px 0; font-size: 14px;">
        <strong>路由查询参数:</strong> {{ JSON.stringify(route.query) }}
      </p>
      <p style="margin: 5px 0; font-size: 14px;">
        <strong>用户名参数:</strong> {{ username }}
      </p>
      <p style="margin: 5px 0; font-size: 14px;">
        <strong>表单用户名:</strong> {{ form.username }}
      </p>
    </div> -->

    <div class="recharge-container">
      <div class="recharge-form-card">
        <div class="card-header">
          <h2>充值信息</h2>
        </div>
        
        <div class="card-body">
          <form @submit.prevent="handleSubmit" class="recharge-form">
            <!-- 用户名输入 -->
            <div class="form-group">
              <label for="username" class="form-label">
                <i class="fas fa-user"></i>
                用户名
              </label>
              <input 
                type="text" 
                id="username" 
                v-model="form.username" 
                placeholder="请输入用户名"
                :class="{ 'error-input': errors.username }"
                class="form-input"
                :readonly="!!username"
                :disabled="!!username"
              />
              <p v-if="errors.username" class="error-message">{{ errors.username }}</p>
              <p v-if="username" class="form-hint">
                <i class="fas fa-info-circle"></i>
                当前操作用户：{{ username }}
              </p>
            </div>

            <!-- 充值金额输入 -->
            <div class="form-group">
              <label for="amount" class="form-label">
                <i class="fas fa-dollar-sign"></i>
                充值金额
              </label>
              <div class="amount-input-wrapper">
                <span class="currency-symbol">¥</span>
                <input 
                  type="number" 
                  id="amount" 
                  v-model="form.amount" 
                  placeholder="请输入充值金额"
                  :class="{ 'error-input': errors.amount }"
                  class="form-input amount-input"
                  step="0.01"
                  min="0"
                />
              </div>
              <p v-if="errors.amount" class="error-message">{{ errors.amount }}</p>
            </div>

            <!-- 充值备注 -->
            <div class="form-group">
              <label for="remark" class="form-label">
                <i class="fas fa-comment"></i>
                充值备注
              </label>
              <textarea 
                id="remark" 
                v-model="form.remark" 
                placeholder="请输入充值备注（可选）"
                class="form-textarea"
                rows="3"
              ></textarea>
            </div>

            <!-- 是否虚拟充值 -->
            <div class="form-group">
              <label class="form-label">
                <i class="fas fa-ghost"></i>
                充值类型
              </label>
              <div class="radio-group">
                <label class="radio-item">
                  <input 
                    type="radio" 
                    v-model="form.isVirtual" 
                    value="0"
                    name="isVirtual"
                  />
                  <span class="radio-text">真实充值</span>
                </label>
                <label class="radio-item">
                  <input 
                    type="radio" 
                    v-model="form.isVirtual" 
                    value="1"
                    name="isVirtual"
                  />
                  <span class="radio-text">虚拟充值</span>
                </label>

                <p style="width: 100%; font-size: 12px; color: #999;  margin-top: -10px;">
                    虚拟充值将不会计算在销售报表里
                  </p>
              </div>
            </div>

            <!-- 是否显示记录 -->
            <div class="form-group">
              <label class="form-label">
                <i class="fas fa-eye"></i>
                记录显示
              </label>
              <div class="radio-group">
                <label class="radio-item">
                  <input 
                    type="radio" 
                    v-model="form.showRecord" 
                    value="1"
                    name="showRecord"
                  />
                  <span class="radio-text">显示记录</span>
                </label>
                <label class="radio-item">
                  <input 
                    type="radio" 
                    v-model="form.showRecord" 
                    value="0"
                    name="showRecord"
                  />
                  <span class="radio-text">不显示记录</span>
                </label>
                <p style="width: 100%; font-size: 12px; color: #999;  margin-top: -10px;">
                    启动后用户看不到看到此记录 
                  </p>
              </div>
            </div>

            <!-- 操作按钮 -->
            <div class="form-actions">
              <button 
                type="button" 
                @click="goBack" 
                class="btn btn-secondary"
              >
                <i class="fas fa-arrow-left"></i>
                返回
              </button>
              <button 
                type="submit" 
                :disabled="loading" 
                class="btn btn-primary"
              >
                <i class="fas fa-plus-circle" v-if="!loading"></i>
                <i class="fas fa-spinner fa-spin" v-if="loading"></i>
                {{ loading ? '充值中...' : '确认充值' }}
              </button>
            </div>
          </form>
        </div>
      </div>

      <!-- 充值记录 -->
      <div class="recent-records" v-if="recentRecords.length > 0">
        <h3>最近充值记录</h3>
        <div class="records-list">
          <div class="record-item" v-for="record in recentRecords" :key="record.id">
            <div class="record-info">
              <div class="record-user">{{ record.username }}</div>
              <div class="record-amount">+¥{{ record.amount }}</div>
            </div>
            <div class="record-time">{{ record.createTime }}</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 成功提示弹窗 -->
    <div class="modal" v-if="showSuccessModal">
      <div class="modal-content success-modal">
        <div class="modal-body">
          <div class="success-icon">
            <i class="fas fa-check-circle"></i>
          </div>
          <h3>充值成功！</h3>
          <p>已为用户 <strong>{{ form.username }}</strong> 充值 <strong>¥{{ form.amount }}</strong></p>
          <p v-if="form.remark" class="remark-info">备注：{{ form.remark }}</p>
          <div class="success-details">
            <p class="detail-item">
              <span class="detail-label">充值类型:</span>
              <span class="detail-value">{{ form.isVirtual === '1' ? '虚拟充值' : '真实充值' }}</span>

            </p>
            <p class="detail-item">
              <span class="detail-label">记录显示:</span>
              <span class="detail-value">{{ form.showRecord === '1' ? '显示记录' : '不显示记录' }}</span>
            </p>
          </div>
          <div class="modal-actions">
            <button @click="closeSuccessModal" class="btn btn-primary">确定</button>
            <button @click="continueRecharge" class="btn btn-secondary">继续充值</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, computed } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { API_CONFIG } from '@/api'

// 路由实例
const router = useRouter()

// 表单数据
const form = reactive({
  username: '',
  amount: '',
  remark: '',
  isVirtual: '0',  // 默认真实充值
  showRecord: '1'  // 默认显示记录
})

// 表单错误信息
const errors = reactive({
  username: '',
  amount: ''
})

// 页面状态
const loading = ref(false)
const showSuccessModal = ref(false)
const recentRecords = ref([])

// 从路由获取用户名
const route = useRoute()
const username = computed(() => route.query.username || '')

// 表单验证
const validateForm = () => {
  let valid = true
  
  // 重置错误信息
  errors.username = ''
  errors.amount = ''
  
  // 验证用户名
  if (!username.value) {
    // 如果没有用户名参数，需要手动输入用户名
    if (!form.username.trim()) {
      errors.username = '用户名不能为空'
      valid = false
    } else if (form.username.trim().length < 2) {
      errors.username = '用户名长度不能少于2位'
      valid = false
    }
  }
  
  // 验证金额
  if (!form.amount) {
    errors.amount = '充值金额不能为空'
    valid = false
  } else if (parseFloat(form.amount) <= 0) {
    errors.amount = '充值金额必须大于0'
    valid = false
  } else if (parseFloat(form.amount) > 1000000) {
    errors.amount = '单次充值金额不能超过100万'
    valid = false
  }
  
  return valid
}

// 提交充值表单
const handleSubmit = async () => {
  if (!validateForm()) return
  
  loading.value = true
  
  try {
    // 构建请求数据
    const requestData = {
      username: username.value || form.username.trim(),
      amount: parseFloat(form.amount),
      remark: form.remark.trim() || '手工充值',
      isVirtual: form.isVirtual,
      showRecord: form.showRecord
    }
    
    console.log('发送充值请求数据:', requestData)
    
    // 发送充值请求到指定接口
    const response = await fetch('http://dadmin.kytech.me/api/manual_recharge.php', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(requestData)
    })
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }
    
    const result = await response.json()
    
    if (result.code === '0') {
      // 充值成功
      showSuccessModal.value = true
      // 添加到最近记录
      recentRecords.value.unshift({
        id: Date.now(),
        username: form.username,
        amount: form.amount,
        createTime: new Date().toLocaleString('zh-CN')
      })
    } else {
      // 充值失败
      alert(`充值失败：${result.msg || '未知错误'}`)
    }
  } catch (error) {
    console.error('充值失败:', error)
    alert('充值失败，请检查网络连接或联系管理员')
  } finally {
    loading.value = false
  }
}

// 关闭成功提示弹窗
const closeSuccessModal = () => {
  showSuccessModal.value = false
  resetForm()
}

// 继续充值
const continueRecharge = () => {
  showSuccessModal.value = false
  resetForm()
}

// 重置表单
const resetForm = () => {
  form.username = ''
  form.amount = ''
  form.remark = ''
  form.isVirtual = '0'  // 重置为真实充值
  form.showRecord = '1' // 重置为显示记录
  errors.username = ''
  errors.amount = ''
}

// 返回上一页
const goBack = () => {
  router.go(-1)
}

// 获取最近充值记录
const fetchRecentRecords = async () => {
  try {
    const response = await fetch(`${API_CONFIG.BASE_URL}/api/recent_recharge.php?limit=5`)
    if (response.ok) {
      const result = await response.json()
      if (result.code === '0' && result.data) {
        recentRecords.value = result.data
      }
    }
  } catch (error) {
    console.error('获取最近充值记录失败:', error)
  }
}

// 设置用户名到表单
const setUsernameToForm = () => {
  console.log('路由查询参数:', route.query)
  console.log('用户名参数:', username.value)
  
  if (username.value) {
    form.username = username.value
    console.log('已设置用户名到表单:', form.username)
  } else {
    console.log('没有接收到用户名参数')
  }
}

// 页面加载时获取最近记录和设置用户名
onMounted(() => {
  console.log('页面加载完成')
  console.log('当前路由:', route.path)
  console.log('当前查询参数:', route.query)
  
//   fetchRecentRecords()
  setUsernameToForm()
  
  // 延迟检查，确保路由参数已经更新
  setTimeout(() => {
    console.log('延迟检查 - 路由查询参数:', route.query)
    console.log('延迟检查 - 用户名:', username.value)
    if (username.value && !form.username) {
      form.username = username.value
      console.log('延迟设置用户名:', form.username)
    }
  }, 100)
})
</script>

<style scoped>
.manual-recharge-page {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

.page-header {
  text-align: center;
  margin-bottom: 30px;
}

.page-header h1 {
  font-size: 28px;
  color: #2c3e50;
  margin: 0 0 10px 0;
}

.subtitle {
  color: #7f8c8d;
  font-size: 14px;
  margin: 0;
}

.recharge-container {
  max-width: 600px;
  margin: 0 auto;
}

.recharge-form-card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  margin-bottom: 30px;
}

.card-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px;
  text-align: center;
}

.card-header h2 {
  margin: 0;
  font-size: 20px;
  font-weight: 600;
}

.card-body {
  padding: 30px;
}

.recharge-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 8px;
  font-size: 14px;
}

.form-label i {
  color: #667eea;
  font-size: 16px;
}

.form-input {
  padding: 12px 16px;
  border: 2px solid #e1e8ed;
  border-radius: 8px;
  font-size: 14px;
  transition: all 0.3s;
  background-color: #fff;
}

.form-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-input.error-input {
  border-color: #e74c3c;
  background-color: #fdf2f2;
}

.amount-input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.currency-symbol {
  position: absolute;
  left: 16px;
  color: #667eea;
  font-weight: bold;
  font-size: 16px;
  z-index: 1;
}

.amount-input {
  padding-left: 40px;
}

.form-textarea {
  padding: 12px 16px;
  border: 2px solid #e1e8ed;
  border-radius: 8px;
  font-size: 14px;
  resize: vertical;
  min-height: 80px;
  font-family: inherit;
  transition: all 0.3s;
}

.form-textarea:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.error-message {
  color: #e74c3c;
  font-size: 12px;
  margin: 5px 0 0 0;
  display: flex;
  align-items: center;
  gap: 5px;
}

.form-hint {
  color: #1890ff;
  font-size: 12px;
  margin: 5px 0 0 0;
  display: flex;
  align-items: center;
  gap: 5px;
  background-color: #f0f9ff;
  padding: 8px 12px;
  border-radius: 6px;
  border-left: 3px solid #1890ff;
}

.form-hint i {
  color: #1890ff;
}

/* 单选按钮组样式 */
.radio-group {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.radio-item {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  padding: 8px 12px;
  border-radius: 6px;
  transition: all 0.3s;
  border: 2px solid transparent;
}

.radio-item:hover {
  background-color: #f0f9ff;
  border-color: #1890ff;
}

.radio-item input[type="radio"] {
  width: 16px;
  height: 16px;
  accent-color: #1890ff;
  cursor: pointer;
}

.radio-item input[type="radio"]:checked + .radio-text {
  color: #1890ff;
  font-weight: 600;
}

.radio-text {
  font-size: 14px;
  color: #374151;
  cursor: pointer;
  user-select: none;
}

.form-actions {
  display: flex;
  gap: 15px;
  margin-top: 10px;
}

.btn {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s;
  flex: 1;
  justify-content: center;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.btn-secondary {
  background-color: #95a5a6;
  color: white;
}

.btn-secondary:hover {
  background-color: #7f8c8d;
  transform: translateY(-2px);
}

/* 最近充值记录 */
.recent-records {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  padding: 20px;
}

.recent-records h3 {
  margin: 0 0 15px 0;
  color: #2c3e50;
  font-size: 18px;
  border-bottom: 2px solid #ecf0f1;
  padding-bottom: 10px;
}

.records-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.record-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px;
  background-color: #f8fafc;
  border-radius: 8px;
  border-left: 4px solid #52c41a;
}

.record-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.record-user {
  font-weight: 600;
  color: #2c3e50;
}

.record-amount {
  color: #52c41a;
  font-weight: bold;
}

.record-time {
  color: #7f8c8d;
  font-size: 12px;
}

/* 成功提示弹窗 */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  max-width: 400px;
  width: 90%;
}

.success-modal .modal-body {
  padding: 30px;
  text-align: center;
}

.success-icon {
  margin-bottom: 20px;
}

.success-icon i {
  font-size: 48px;
  color: #52c41a;
}

.success-modal h3 {
  margin: 0 0 15px 0;
  color: #2c3e50;
  font-size: 20px;
}

.success-modal p {
  color: #7f8c8d;
  margin: 0 0 15px 0;
  line-height: 1.5;
}

.remark-info {
  color: #1890ff;
  font-size: 14px;
  font-style: italic;
  background-color: #f0f9ff;
  padding: 8px 12px;
  border-radius: 6px;
  border-left: 3px solid #1890ff;
  margin: 15px 0;
}

.success-details {
  background-color: #f8fafc;
  border-radius: 8px;
  padding: 15px;
  margin: 15px 0;
  border: 1px solid #e2e8f0;
}

.detail-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 8px 0;
  padding: 8px 0;
  border-bottom: 1px solid #f1f5f9;
}

.detail-item:last-child {
  border-bottom: none;
}

.detail-label {
  font-weight: 600;
  color: #64748b;
  font-size: 14px;
}

.detail-value {
  color: #1e293b;
  font-weight: 500;
  font-size: 14px;
}

.modal-actions {
  display: flex;
  gap: 10px;
}

.modal-actions .btn {
  flex: 1;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .manual-recharge-page {
    padding: 15px;
  }
  
  .card-body {
    padding: 20px;
  }
  
  .form-actions {
    flex-direction: column;
  }
  
  .page-header h1 {
    font-size: 24px;
  }
}

/* 动画效果 */
.recharge-form-card {
  animation: slideUp 0.5s ease-out;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fa-spin {
  animation: fa-spin 1s infinite linear;
}

@keyframes fa-spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}
</style>
