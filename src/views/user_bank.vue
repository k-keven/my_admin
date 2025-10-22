<template>
  <div class="user-bank">
    <!-- 页面头部 -->
    <div class="page-header">
      <h1 class="page-title">用户银行信息</h1>
      <div class="header-actions">
        <button class="btn btn-primary" @click="exportData">
          <i class="fas fa-download"></i>
          导出数据
        </button>
      </div>
    </div>

    <!-- 筛选区域 -->
    <div class="search-filter-section">
      <div class="filter-group">
        <select v-model="bankFilter" @change="handleFilter">
          <option value="">全部银行</option>
          <option value="工商银行">工商银行</option>
          <option value="建设银行">建设银行</option>
          <option value="农业银行">农业银行</option>
          <option value="中国银行">中国银行</option>
          <option value="招商银行">招商银行</option>
          <option value="其他">其他</option>
        </select>
        <div class="date-picker">
          <input 
            type="date" 
            v-model="startDate" 
            @change="handleFilter"
            placeholder="开始日期"
          >
          <span>至</span>
          <input 
            type="date" 
            v-model="endDate" 
            @change="handleFilter"
            placeholder="结束日期"
          >
        </div>
      </div>
    </div>

    <!-- 数据表格 -->
    <div class="table-container">
      <div class="table-header">
        <div class="table-info">
          <span>共 {{ totalCount }} 条记录</span>
          <span class="divider">|</span>
          <span>当前显示 {{ currentPage }} / {{ totalPages }} 页</span>
        </div>
        <div class="table-actions">
          <button class="btn btn-outline" @click="refreshData">
            <i class="fas fa-refresh"></i>
            刷新
          </button>
        </div>
      </div>
      
      <div class="table-content" :class="{ 'is-loading': loading }">
        <table class="data-table">
          <thead>
            <tr>
              <th>用户ID</th>
              <th>用户名</th>
              <th>银行名称</th>
              <th>银行账号</th>
              <th>账户姓名</th>
              <th>银行地址</th>
              <th>绑定时间</th>
              <th>状态</th>
              <th>操作</th>
            </tr>
          </thead>
          <tbody v-if="!loading">
            <tr v-for="item in bankList" :key="item.id">
              <td>{{ item.userId }}</td>
              <td>{{ item.username }}</td>
              <td>
                <span class="bank-name">
                  <i class="fas fa-university"></i>
                  {{ item.bankName }}
                </span>
              </td>
              <td>
                <span class="bank-account" :title="item.bankAccount">
                  {{ formatBankAccount(item.bankAccount) }}
                </span>
              </td>
              <td>{{ item.accountName }}</td>
              <td>
                <span class="bank-address" :title="item.bankAddress">
                  {{ truncateText(item.bankAddress, 20) }}
                </span>
              </td>
              <td>{{ formatDateTime(item.createTime) }}</td>
              <td>
                <span class="status-badge" :class="getStatusClass(item.status)">
                  {{ getStatusText(item.status) }}
                </span>
              </td>
              <td>
                <div class="action-buttons">
                  <button class="btn btn-sm btn-outline" @click="viewDetail(item)">
                    查看
                  </button>
                  <button class="btn btn-sm btn-primary" @click="editBank(item)">
                    编辑
                  </button>
                  <button class="btn btn-sm btn-danger" @click="deleteBank(item)">
                    删除
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
          <tbody v-else>
            <tr v-for="i in 10" :key="i">
              <td><div class="skeleton-text"></div></td>
              <td><div class="skeleton-text"></div></td>
              <td><div class="skeleton-text"></div></td>
              <td><div class="skeleton-text"></div></td>
              <td><div class="skeleton-text"></div></td>
              <td><div class="skeleton-text"></div></td>
              <td><div class="skeleton-text"></div></td>
              <td><div class="skeleton-text"></div></td>
              <td><div class="skeleton-text"></div></td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- 分页 -->
      <div class="pagination" v-if="!loading && bankList.length > 0">
        <div class="pagination-info">
          <span>共 {{ totalCount }} 条记录</span>
          <span v-if="totalPages > 1" class="divider">|</span>
          <span v-if="totalPages > 1">当前显示 {{ currentPage }} / {{ totalPages }} 页</span>
        </div>
        
        <div v-if="totalPages > 1" class="pagination-controls">
          <button 
            :disabled="currentPage === 1"
            @click="changePage(1)"
            class="page-btn"
            title="第一页"
          >
            <i class="fas fa-angle-double-left"></i>
          </button>
          <button 
            :disabled="currentPage === 1"
            @click="changePage(currentPage - 1)"
            class="page-btn"
            title="上一页"
          >
            <i class="fas fa-angle-left"></i>
          </button>
          
          <div class="page-numbers">
            <button 
              v-for="page in visiblePages" 
              :key="page"
              :class="['page-btn', 'page-number', { active: page === currentPage }]"
              @click="changePage(page)"
            >
              {{ page }}
            </button>
          </div>
          
          <button 
            :disabled="currentPage === totalPages"
            @click="changePage(currentPage + 1)"
            class="page-btn"
            title="下一页"
          >
            <i class="fas fa-angle-right"></i>
          </button>
          <button 
            :disabled="currentPage === totalPages"
            @click="changePage(totalPages)"
            class="page-btn"
            title="最后一页"
          >
            <i class="fas fa-angle-double-right"></i>
          </button>
        </div>
        
        <div class="page-size-selector">
          <span>每页显示：</span>
          <select v-model="pageSize" @change="changePageSize">
            <option value="10">10条</option>
            <option value="20">20条</option>
            <option value="50">50条</option>
            <option value="100">100条</option>
          </select>
        </div>
      </div>
    </div>
  </div>

  <!-- 编辑弹窗 -->
  <div class="modal" v-if="showEditModal" @click="handleEditModalClick">
    <div class="modal-content">
      <div class="modal-header">
        <h3>编辑银行信息</h3>
        <button class="close-btn" @click="closeEditModal">×</button>
      </div>
      
      <div class="edit-content" v-if="editingBank">
        <form @submit.prevent="submitEdit" class="edit-form">
          <div class="form-group">
            <label for="bankName">银行名称 *</label>
            <input 
              type="text" 
              id="bankName" 
              v-model="editForm.bankName" 
              placeholder="请输入银行名称"
              required
            >
          </div>
          
          <div class="form-group">
            <label for="bankAccount">银行账号 *</label>
            <input 
              type="text" 
              id="bankAccount" 
              v-model="editForm.bankAccount" 
              placeholder="请输入银行账号"
              required
            >
          </div>
          
          <div class="form-group">
            <label for="accountName">账户姓名 *</label>
            <input 
              type="text" 
              id="accountName" 
              v-model="editForm.accountName" 
              placeholder="请输入账户姓名"
              required
            >
          </div>
          
            <div class="form-group">
                <label for="bankAddress">银行地址</label>
                <textarea 
                id="bankAddress" 
                v-model="editForm.bankAddress" 
                placeholder="请输入银行地址"
                rows="3"
                ></textarea>
            </div>
            <div class="form-group">
                <label for="usdt_wallet_address">USDT钱包地址</label>
                <input 
              type="text" 
              id="usdt_wallet_address" 
              v-model="editForm.usdt_wallet_address" 
              placeholder="请输入USDT钱包地址"
              required
            >
            </div>
            <div class="form-group">
                <label for="usdt_wallet_address_trc20">USDT钱包地址（TRC20）</label>
                <input 
                type="text" 
                id="usdt_wallet_address_trc20" 
                v-model="editForm.usdt_wallet_address_trc20" 
                placeholder="请输入USDT钱包地址（TRC20）"
                required
            >
            </div>
            <div class="form-group">
                <label for="usdt_wallet_address_erc20">USDT钱包地址（ERC20）</label>
                <input 
                type="text" 
                id="usdt_wallet_address_erc20" 
                v-model="editForm.usdt_wallet_address_erc20" 
                placeholder="请输入USDT钱包地址（ERC20）"
                required
            >
            </div>

          <div class="form-actions">
            <button type="button" @click="closeEditModal" class="btn-cancel">取消</button>
            <button type="submit" class="btn-submit" :disabled="submitting">
              {{ submitting ? '保存中...' : '保存' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <!-- 详情弹窗 -->
  <div class="modal" v-if="showDetailModal" @click="handleModalClick">
    <div class="modal-content">
      <div class="modal-header">
        <h3>银行信息详情</h3>
        <button class="close-btn" @click="closeDetailModal">×</button>
      </div>
      
      <div class="detail-content" v-if="selectedBank">
        <div class="detail-section">
          <h4>用户信息</h4>
          <div class="detail-row">
            <div class="detail-label">用户ID:</div>
            <div class="detail-value">{{ selectedBank.userId }}</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">用户名:</div>
            <div class="detail-value">{{ selectedBank.username }}</div>
          </div>
        </div>
        
        <div class="detail-section">
          <h4>银行信息</h4>
          <div class="detail-row">
            <div class="detail-label">银行名称:</div>
            <div class="detail-value">
              <span class="bank-name">
                <i class="fas fa-university"></i>
                {{ selectedBank.bankName }}
              </span>
            </div>
          </div>
          <div class="detail-row">
            <div class="detail-label">银行账号:</div>
            <div class="detail-value bank-account">{{ selectedBank.bankAccount }}</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">账户姓名:</div>
            <div class="detail-value">{{ selectedBank.accountName }}</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">银行地址:</div>
            <div class="detail-value bank-address">{{ selectedBank.bankAddress }}</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">USDT钱包地址:</div>
            <div class="detail-value">{{ selectedBank.usdt_wallet_address }}</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">USDT钱包地址（TRC20）:</div>
            <div class="detail-value">{{ selectedBank.usdt_wallet_address_trc20 }}</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">USDT钱包地址（ERC20）:</div>
            <div class="detail-value">{{ selectedBank.usdt_wallet_address_erc20 }}</div>
          </div>
          <div class="detail-row">
            <div class="detail-label">状态:</div>
            <div class="detail-value">
              <span class="status-badge" :class="getStatusClass(selectedBank.status)">
                {{ getStatusText(selectedBank.status) }}
              </span>
            </div>
          </div>
        </div>
        
        <div class="detail-section">
          <h4>时间信息</h4>
          <div class="detail-row">
            <div class="detail-label">绑定时间:</div>
            <div class="detail-value">{{ formatDateTime(selectedBank.createTime) }}</div>
          </div>
          <div class="detail-row" v-if="selectedBank.updateTime">
            <div class="detail-label">更新时间:</div>
            <div class="detail-value">{{ formatDateTime(selectedBank.updateTime) }}</div>
          </div>
        </div>
      </div>
      
      <div class="modal-footer">
        <button class="btn btn-outline" @click="closeDetailModal">关闭</button>
        <button class="btn btn-primary" @click="editBank(selectedBank)">
          编辑
        </button>
        <button class="btn btn-danger" @click="deleteBank(selectedBank)">
          删除
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, onMounted, computed } from 'vue'

export default {
  name: 'UserBank',
  setup() {
    // 筛选
    const bankFilter = ref('')
    const startDate = ref('')
    const endDate = ref('')

    // 分页
    const currentPage = ref(1)
    const pageSize = ref(20)
    const totalCount = ref(0)
    const totalPages = computed(() => Math.ceil(totalCount.value / pageSize.value))

    // 加载状态
    const loading = ref(false)

    // 弹窗状态
    const showDetailModal = ref(false)
    const selectedBank = ref(null)
    const showEditModal = ref(false)
    const editingBank = ref(null)
    const submitting = ref(false)

    // 银行列表数据
    const bankList = ref([])

    // 编辑表单数据
    const editForm = reactive({
      bankName: '',
      bankAccount: '',
      accountName: '',
      bankAddress: '',
      usdt_wallet_address: '',
      usdt_wallet_address_trc20: '',
      usdt_wallet_address_erc20: ''
    })

    // 获取数据
    const fetchData = async () => {
      loading.value = true
      try {
        // 构建请求参数
        const params = new URLSearchParams({
          page: currentPage.value.toString(),
          pageSize: pageSize.value.toString()
        })
        

        
        // 添加银行筛选参数
        if (bankFilter.value) {
          params.append('bank', bankFilter.value)
        }
        
        // 添加日期筛选参数
        if (startDate.value) {
          params.append('startDate', startDate.value)
        }
        
        if (endDate.value) {
          params.append('endDate', endDate.value)
        }
        
        const response = await fetch(`http://dadmin.kytech.me/api/user_bank.php?${params.toString()}`)
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }
        
        const result = await response.json()
        
        if (result.code === '0' && result.data) {
          // 将API返回的银行数据转换为组件需要的格式
          // API返回的是对象格式，需要转换为数组
          const bankArray = Object.values(result.data).map(item => ({
            id: item.id,
            userId: item.user_id,
            username: item.username,
            bankName: item.bank_name || '未知银行',
            bankAccount: item.bank_account || '',
            accountName: item.bank_account_name || '',
            bankAddress: item.bank_address || '',
            status: 'active', // API没有返回状态字段，默认为正常
            createTime: item.create_time || new Date().toISOString(),
            updateTime: item.update_time || null,
            usdt_wallet_address: item.usdt_wallet_address || '',
            usdt_wallet_address_trc20: item.usdt_wallet_address_trc20 || '',
            usdt_wallet_address_erc20: item.usdt_wallet_address_erc20 || ''
          }))
          
          bankList.value = bankArray
          totalCount.value = parseInt(result.total) || bankArray.length
        } else {
          // 如果接口返回失败或没有数据，使用模拟数据
          useMockData()
        }
      } catch (error) {
        console.error('获取银行列表失败:', error)
        // 如果API请求失败，使用模拟数据
        useMockData()
      } finally {
        loading.value = false
      }
    }

    // 使用模拟数据
    const useMockData = () => {
      bankList.value = [
        {
          id: 1,
          userId: 'U001',
          username: '张三',
          bankName: '工商银行',
          bankAccount: '6222021234567890123',
          accountName: '张三',
          bankAddress: '北京市朝阳区工商银行支行',
          status: 'active',
          createTime: '2024-01-15 10:30:00',
          updateTime: null
        },
        {
          id: 2,
          userId: 'U002',
          username: '李四',
          bankName: '建设银行',
          bankAccount: '6217001234567890123',
          accountName: '李四',
          bankAddress: '上海市浦东新区建设银行支行',
          status: 'active',
          createTime: '2024-02-20 14:15:00',
          updateTime: null
        },
        {
          id: 3,
          userId: 'U003',
          username: '王五',
          bankName: '农业银行',
          bankAccount: '6228481234567890123',
          accountName: '王五',
          bankAddress: '广州市天河区农业银行支行',
          status: 'disabled',
          createTime: '2024-03-10 09:45:00',
          updateTime: '2024-03-15 16:20:00'
        }
      ]
      totalCount.value = bankList.value.length
    }

    // 格式化银行账号（隐藏中间部分）
    const formatBankAccount = (account) => {
      if (!account) return ''
      if (account.length <= 8) return account
      const start = account.slice(0, 4)
      const end = account.slice(-4)
      const middle = '*'.repeat(account.length - 8)
      return start + middle + end
    }

    // 截断文本
    const truncateText = (text, maxLength) => {
      if (!text) return ''
      if (text.length <= maxLength) return text
      return text.slice(0, maxLength) + '...'
    }

    // 获取状态类名
    const getStatusClass = (status) => {
      const classes = {
        active: 'success',
        disabled: 'danger'
      }
      return classes[status] || 'default'
    }

    // 获取状态文本
    const getStatusText = (status) => {
      const texts = {
        active: '正常',
        disabled: '禁用'
      }
      return texts[status] || status
    }

    // 格式化日期时间
    const formatDateTime = (dateStr) => {
      if (!dateStr) return ''
      const date = new Date(dateStr)
      return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')} ${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')}`
    }



    // 筛选处理
    const handleFilter = () => {
      currentPage.value = 1
      fetchData()
    }

    // 刷新数据
    const refreshData = () => {
      fetchData()
    }

    // 导出数据
    const exportData = () => {
      console.log('导出银行数据')
    }

    // 查看详情
    const viewDetail = (item) => {
      selectedBank.value = item
      showDetailModal.value = true
    }

    // 编辑银行
    const editBank = (item) => {
      // 关闭详情弹窗
      if (showDetailModal.value) {
        closeDetailModal()
      }
      
      // 设置编辑的银行信息
      editingBank.value = item
      
      // 填充表单数据
      editForm.bankName = item.bankName
      editForm.bankAccount = item.bankAccount
      editForm.accountName = item.accountName
      editForm.bankAddress = item.bankAddress
      editForm.usdt_wallet_address = item.usdt_wallet_address
      editForm.usdt_wallet_address_trc20 = item.usdt_wallet_address_trc20
      editForm.usdt_wallet_address_erc20 = item.usdt_wallet_address_erc20
      // 打开编辑弹窗
      showEditModal.value = true
    }

    // 删除银行
    const deleteBank = async (item) => {
      if (confirm(`确定要删除用户 ${item.username} 的银行账户吗？\n银行：${item.bankName}\n账号：${item.bankAccount}`)) {
        try {
          const response = await fetch('http://dadmin.kytech.me/api/action_user_bank.php', {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
            },
            body: JSON.stringify({
              action: 'delete',
              id: item.id,
              user_id: item.userId
            })
          })

          if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`)
          }

          const result = await response.json()

          if (result.code === '0') {
            alert('银行账户已删除！')
            // 重新获取数据
            fetchData()
            // 如果是在弹窗中操作的，关闭弹窗
            if (showDetailModal.value) {
              closeDetailModal()
            }
          } else {
            alert(`删除失败: ${result.msg || '未知错误'}`)
          }
        } catch (error) {
          console.error('删除银行账户失败:', error)
          alert('删除失败，请检查网络连接')
        }
      }
    }

    // 提交编辑
    const submitEdit = async () => {
      if (!editForm.bankName || !editForm.bankAccount || !editForm.accountName) {
        alert('请填写必填字段')
        return
      }
      
      submitting.value = true
      
      try {
        const response = await fetch('http://dadmin.kytech.me/api/action_user_bank.php', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            action: 'edit',
            id: editingBank.value.id,
            user_id: editingBank.value.userId,
            bank_name: editForm.bankName,
            bank_account: editForm.bankAccount,
            bank_account_name: editForm.accountName,
            bank_address: editForm.bankAddress,
            usdt_wallet_address: editForm.usdt_wallet_address,
            usdt_wallet_address_trc20: editForm.usdt_wallet_address_trc20,
            usdt_wallet_address_erc20: editForm.usdt_wallet_address_erc20
          })
        })

        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }

        const result = await response.json()

        if (result.code === '0') {
          alert('银行信息更新成功！')
          // 关闭编辑弹窗
          closeEditModal()
          // 重新获取数据
          fetchData()
        } else {
          alert(`更新失败: ${result.msg || '未知错误'}`)
        }
      } catch (error) {
        console.error('更新银行信息失败:', error)
        alert('更新失败，请检查网络连接')
      } finally {
        submitting.value = false
      }
    }

    // 关闭编辑弹窗
    const closeEditModal = () => {
      showEditModal.value = false
      editingBank.value = null
      // 重置表单
      editForm.bankName = ''
      editForm.bankAccount = ''
      editForm.accountName = ''
      editForm.bankAddress = ''
      editForm.usdt_wallet_address = ''
      editForm.usdt_wallet_address_trc20 = ''
      editForm.usdt_wallet_address_erc20 = ''
    }

    // 点击编辑弹窗外部关闭
    const handleEditModalClick = (event) => {
      if (event.target.classList.contains('modal')) {
        closeEditModal()
      }
    }

    // 关闭详情弹窗
    const closeDetailModal = () => {
      showDetailModal.value = false
      selectedBank.value = null
    }

    // 点击弹窗外部关闭
    const handleModalClick = (event) => {
      if (event.target.classList.contains('modal')) {
        closeDetailModal()
      }
    }

    // 切换页面
    const changePage = (page) => {
      if (page >= 1 && page <= totalPages.value) {
        currentPage.value = page
        fetchData()
      }
    }

    // 改变每页显示数量
    const changePageSize = () => {
      currentPage.value = 1
      fetchData()
    }

    // 可见页码
    const visiblePages = computed(() => {
      const pages = []
      const start = Math.max(1, currentPage.value - 2)
      const end = Math.min(totalPages.value, currentPage.value + 2)
      
      for (let i = start; i <= end; i++) {
        pages.push(i)
      }
      return pages
    })

    // 初始化
    onMounted(() => {
      fetchData()
    })

    return {
      bankFilter,
      startDate,
      endDate,
      currentPage,
      totalCount,
      totalPages,
      loading,
      bankList,
      visiblePages,
      formatBankAccount,
      truncateText,
      getStatusClass,
      getStatusText,
      formatDateTime,
      handleFilter,
      refreshData,
      exportData,
      viewDetail,
      editBank,
      deleteBank,
      changePage,
      changePageSize,
      showDetailModal,
      selectedBank,
      closeDetailModal,
      handleModalClick,
      showEditModal,
      editingBank,
      editForm,
      submitting,
      submitEdit,
      closeEditModal,
      handleEditModalClick
    }
  }
}
</script>

<style scoped>
.user-bank {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

/* 页面头部 */
.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.page-title {
  font-size: 24px;
  font-weight: 600;
  color: #1f2329;
  margin: 0;
}

.header-actions {
  display: flex;
  gap: 12px;
}

/* 筛选区域 */
.search-filter-section {
  background-color: #fff;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 24px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
}

.filter-group {
  display: flex;
  gap: 16px;
  align-items: center;
  flex-wrap: wrap;
}

.filter-group select {
  padding: 8px 12px;
  border: 1px solid #d9d9d9;
  border-radius: 4px;
  background-color: #fff;
  color: #333;
  font-size: 14px;
  cursor: pointer;
}

.date-picker {
  display: flex;
  align-items: center;
  gap: 8px;
}

.date-picker input {
  padding: 8px 12px;
  border: 1px solid #d9d9d9;
  border-radius: 4px;
  background-color: #fff;
  color: #333;
  font-size: 14px;
}

.date-picker span {
  color: #666;
  font-size: 14px;
}

/* 表格容器 */
.table-container {
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
  overflow: hidden;
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #f0f0f0;
}

.table-info {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #666;
  font-size: 14px;
}

.divider {
  color: #d9d9d9;
}

.table-actions {
  display: flex;
  gap: 12px;
}

.table-content {
  padding: 20px;
  position: relative;
}

/* 表格样式 */
.data-table {
  width: 100%;
  border-collapse: collapse;
}

.data-table th,
.data-table td {
  padding: 12px 8px;
  text-align: left;
  border-bottom: 1px solid #f0f0f0;
}

.data-table th {
  font-weight: 600;
  color: #666;
  font-size: 13px;
  background-color: #fafafa;
}

.data-table td {
  font-size: 14px;
  color: #333;
}

.bank-name {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #1890ff;
  font-weight: 500;
}

.bank-name i {
  font-size: 16px;
}

.bank-account {
  font-family: 'Courier New', monospace;
  font-size: 13px;
  color: #333;
  background-color: #f8f9fa;
  padding: 4px 8px;
  border-radius: 4px;
  border: 1px solid #e9ecef;
}

.bank-address {
  color: #666;
  font-size: 13px;
}

.status-badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
}

.status-badge.success {
  background-color: rgba(82, 196, 26, 0.1);
  color: #52c41a;
}

.status-badge.danger {
  background-color: rgba(245, 34, 45, 0.1);
  color: #f5222d;
}

.status-badge.default {
  background-color: rgba(0, 0, 0, 0.1);
  color: #666;
}

.action-buttons {
  display: flex;
  gap: 8px;
}

/* 按钮样式 */
.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.btn-primary {
  background-color: #1890ff;
  color: white;
}

.btn-primary:hover {
  background-color: #40a9ff;
}

.btn-outline {
  background-color: transparent;
  color: #1890ff;
  border: 1px solid #1890ff;
}

.btn-outline:hover {
  background-color: #1890ff;
  color: white;
}

.btn-sm {
  padding: 4px 8px;
  font-size: 12px;
}

.btn-success {
  background-color: #52c41a;
  color: white;
}

.btn-success:hover {
  background-color: #73d13d;
}

.btn-warning {
  background-color: #faad14;
  color: white;
}

.btn-warning:hover {
  background-color: #ffc53d;
}

.btn-danger {
  background-color: #f5222d;
  color: white;
}

.btn-danger:hover {
  background-color: #ff4d4f;
}

/* 分页 */
.pagination {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-top: 1px solid #f0f0f0;
  flex-wrap: wrap;
  gap: 15px;
}

.pagination-info {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #606266;
  font-size: 14px;
}

.pagination-controls {
  display: flex;
  align-items: center;
  gap: 8px;
}

.page-numbers {
  display: flex;
  gap: 4px;
}

.page-btn {
  padding: 8px 12px;
  border: 1px solid #dcdfe6;
  background-color: white;
  color: #606266;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 14px;
  min-width: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.page-btn:hover:not(:disabled) {
  border-color: #1890ff;
  color: #1890ff;
}

.page-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.page-btn.active {
  background-color: #1890ff;
  color: white;
  border-color: #1890ff;
}

.page-btn.page-number {
  min-width: 36px;
}

.page-size-selector {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #606266;
  font-size: 14px;
}

.page-size-selector select {
  padding: 6px 8px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  background-color: white;
  color: #606266;
  font-size: 14px;
  cursor: pointer;
}

.page-size-selector select:focus {
  outline: none;
  border-color: #1890ff;
}

/* 骨架屏 */
.is-loading {
  position: relative;
}

.skeleton-text {
  height: 18px;
  background: linear-gradient(90deg, #f0f2f5 25%, #e6e9ec 50%, #f0f2f5 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
}

@keyframes shimmer {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}

/* 弹窗样式 */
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
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  width: 90%;
  max-width: 600px;
  max-height: 90%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #f0f0f0;
  background-color: #fafafa;
}

.modal-header h3 {
  margin: 0;
  font-size: 20px;
  color: #333;
}

.close-btn {
  background-color: transparent;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #999;
  transition: color 0.3s;
}

.close-btn:hover {
  color: #666;
}

.detail-content {
  padding: 20px;
  overflow-y: auto;
  flex-grow: 1;
}

.detail-section {
  margin-bottom: 20px;
  padding-bottom: 20px;
  border-bottom: 1px solid #f0f0f0;
}

.detail-section:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.detail-section h4 {
  margin-top: 0;
  margin-bottom: 15px;
  font-size: 18px;
  color: #555;
}

.detail-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.detail-label {
  font-size: 14px;
  color: #666;
  font-weight: 500;
  min-width: 100px;
}

.detail-value {
  font-size: 14px;
  color: #333;
  font-weight: 500;
  flex-grow: 1;
  text-align: right;
}

.detail-value.bank-account {
  font-family: 'Courier New', monospace;
  background-color: #f8f9fa;
  padding: 8px 12px;
  border-radius: 4px;
  border: 1px solid #e9ecef;
  word-break: break-all;
}

.detail-value.bank-address {
  word-break: break-word;
  white-space: pre-wrap;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  padding: 16px 20px;
  border-top: 1px solid #f0f0f0;
  background-color: #fafafa;
}

.modal-footer .btn {
  margin-left: 10px;
}

/* 编辑弹窗样式 */
.edit-content {
  padding: 20px;
}

.edit-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.edit-form .form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.edit-form .form-group label {
  font-size: 14px;
  font-weight: 500;
  color: #374151;
}

.edit-form .form-group input,
.edit-form .form-group textarea {
  padding: 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 14px;
  transition: border-color 0.3s, box-shadow 0.3s;
}

.edit-form .form-group input:focus,
.edit-form .form-group textarea:focus {
  outline: none;
  border-color: #1890ff;
  box-shadow: 0 0 0 3px rgba(24, 144, 255, 0.1);
}

.edit-form .form-group textarea {
  resize: vertical;
  min-height: 80px;
}

.form-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  padding-top: 10px;
  border-top: 1px solid #e5e7eb;
}

.btn-cancel,
.btn-submit {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-cancel {
  background-color: #6b7280;
  color: white;
}

.btn-cancel:hover {
  background-color: #4b5563;
}

.btn-submit {
  background-color: #1890ff;
  color: white;
}

.btn-submit:hover:not(:disabled) {
  background-color: #40a9ff;
}

.btn-submit:disabled {
  background-color: #9ca3af;
  cursor: not-allowed;
}

/* 响应式 */
@media (max-width: 768px) {
  .filter-group {
    flex-direction: column;
    align-items: stretch;
  }
  
  .date-picker {
    flex-direction: column;
  }
  
  .action-buttons {
    flex-direction: column;
  }
  
  .pagination {
    flex-direction: column;
    gap: 10px;
  }
  
  .pagination-controls {
    order: 2;
  }
  
  .pagination-info {
    order: 1;
  }
  
  .page-size-selector {
    order: 3;
  }
}
</style>
