<template>
    <div class="recharge-list">
      <!-- 页面头部 -->
      <div class="page-header">
        <h1 class="page-title">提款列表</h1>
        <div class="header-actions">
          <button class="btn btn-primary" @click="exportData">
            <i class="fas fa-download"></i>
            导出数据
          </button>
        </div>
      </div>
  
      <!-- 搜索和筛选区域 -->
      <div class="search-filter-section">
        <div class="search-box">
          <i class="fas fa-search"></i>
          <input 
            type="text" 
            v-model="searchQuery" 
            placeholder="搜索用户ID、订单号..."
            @input="handleSearch"
          >
        </div>
        <div class="filter-group">
          <select v-model="statusFilter" @change="handleFilter">
            <option value="">全部状态</option>
            <option value="pending">待处理</option>
            <option value="success">成功</option>
            <option value="failed">失败</option>
            <option value="cancelled">已取消</option>
          </select>
          <select v-model="amountFilter" @change="handleFilter">
            <option value="">全部金额</option>
            <option value="0-100">0-100元</option>
            <option value="100-500">100-500元</option>
            <option value="500-1000">500-1000元</option>
            <option value="1000+">1000元以上</option>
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
                <th>订单号</th>
                <th>用户ID</th>
                <th>用户名</th>
                <th>提现金额</th>
                <th>手续费</th>
                <th>实际到账</th>
                <th>提现方式</th>
                <th>状态</th>
                <th>创建时间</th>
                <th>操作</th>
              </tr>
            </thead>
            <tbody v-if="!loading">
              <tr v-for="item in rechargeList" :key="item.id">
                <td>{{ item.orderNo }}</td>
                <td>{{ item.userId }}</td>
                <td>{{ item.username }}</td>
                <td class="amount">${{ formatNumber(item.amount) }}</td>
                <td class="fee">${{ formatNumber(item.fee) }}</td>
                <td class="real-amount">${{ formatNumber(item.realAmount) }}</td>
                <td>
                  <span class="withdrawal-method">
                    <i :class="getWithdrawalIcon(item.withdrawalMethod)"></i>
                    {{ getWithdrawalText(item.withdrawalMethod) }}
                  </span>
                </td>
                <td>
                  <span class="status-badge" :class="getStatusClass(item.status)">
                    {{ getStatusText(item.status) }}
                  </span>
                </td>
                <td>{{ formatDateTime(item.createdAt) }}</td>
                <td>
                  <div class="action-buttons">
                    <button class="btn btn-sm btn-outline" @click="viewDetail(item)">
                      查看
                    </button>
                    <button 
                      v-if="item.status === 'pending'" 
                      class="btn btn-sm btn-success" 
                      @click="approveWithdraw(item)"
                    >
                      提现通过
                    </button>
                    <button 
                      v-if="item.status === 'pending'" 
                      class="btn btn-sm btn-warning" 
                      @click="rejectWithdraw(item)"
                    >
                      提现拒绝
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
                <td><div class="skeleton-text"></div></td>
              </tr>
            </tbody>
          </table>
        </div>
  
        <!-- 分页 -->
        <div class="pagination" v-if="!loading && rechargeList.length > 0">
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
  
    <!--  详情弹窗 -->
    <div class="modal" v-if="showDetailModal" @click="handleModalClick">
      <div class="modal-content">
        <div class="modal-header">
          <h3>提现详情</h3>
          <button class="close-btn" @click="closeDetailModal">×</button>
        </div>
        
        <div class="detail-content" v-if="selectedRecharge">
          <div class="detail-section">
            <h4>基本信息</h4>
            <div class="detail-row">
              <div class="detail-label">订单号:</div>
              <div class="detail-value">{{ selectedRecharge.orderNo }}</div>
            </div>
            <div class="detail-row">
              <div class="detail-label">用户ID:</div>
              <div class="detail-value">{{ selectedRecharge.userId }}</div>
            </div>
            <div class="detail-row">
              <div class="detail-label">用户名:</div>
              <div class="detail-value">{{ selectedRecharge.username }}</div>
            </div>
            <div class="detail-row">
              <div class="detail-label">提现金额:</div>
              <div class="detail-value amount">${{ formatNumber(selectedRecharge.amount) }}</div>
            </div>
          </div>
          
          <div class="detail-section">
            <h4>提现信息</h4>
            <div class="detail-row">
              <div class="detail-label">提现方式:</div>
              <div class="detail-value">
                <span class="withdrawal-method">
                  <i :class="getWithdrawalIcon(selectedRecharge.withdrawalMethod)"></i>
                  {{ getWithdrawalText(selectedRecharge.withdrawalMethod) }}
                </span>
              </div>
            </div>
            <div class="detail-row">
              <div class="detail-label">手续费:</div>
              <div class="detail-value fee">${{ formatNumber(selectedRecharge.fee) }}</div>
            </div>
            <div class="detail-row">
              <div class="detail-label">实际到账:</div>
              <div class="detail-value real-amount">${{ formatNumber(selectedRecharge.realAmount) }}</div>
            </div>
            <div class="detail-row">
              <div class="detail-label">状态:</div>
              <div class="detail-value">
                <span class="status-badge" :class="getStatusClass(selectedRecharge.status)">
                  {{ getStatusText(selectedRecharge.status) }}
                </span>
              </div>
            </div>
            <div class="detail-row" v-if="selectedRecharge.remark">
              <div class="detail-label">备注:</div>
              <div class="detail-value remark">{{ selectedRecharge.remark }}</div>
            </div>
          </div>
          
          <div class="detail-section">
            <h4>时间信息</h4>
            <div class="detail-row">
              <div class="detail-label">创建时间:</div>
              <div class="detail-value">{{ formatDateTime(selectedRecharge.createdAt) }}</div>
            </div>
          </div>
        </div>
        
        <div class="modal-footer">
          <button class="btn btn-outline" @click="closeDetailModal">关闭</button>
          <button 
            v-if="selectedRecharge && selectedRecharge.status === 'pending'" 
            class="btn btn-success" 
            @click="approveWithdraw(selectedRecharge)"
          >
            提现通过
          </button>
          <button 
            v-if="selectedRecharge && selectedRecharge.status === 'pending'" 
            class="btn btn-warning" 
            @click="rejectWithdraw(selectedRecharge)"
          >
            提现拒绝
          </button>
        </div>
      </div>
    </div>
  </template>
  
  <script>
  import { ref, reactive, onMounted, computed } from 'vue'
  
  export default {
    name: 'RechargeList',
    setup() {
      // 搜索和筛选
      const searchQuery = ref('')
      const statusFilter = ref('')
      const amountFilter = ref('')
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
      const selectedRecharge = ref(null)
  
      // 统计数据
      const totalAmount = ref(1256800)
      const growthRate = ref(12.5)
      const successCount = ref(1256)
      const successRate = ref(95.8)
      const pendingCount = ref(23)
      const failedCount = ref(32)
      const failedRate = ref(4.2)
  
      // 充值列表数据
      const rechargeList = ref([])
  
      // 模拟数据
      const mockData = [
        {
          id: 1,
          orderNo: 'RC20241201001',
          userId: 'U001',
          amount: 1000,
          paymentMethod: 'USDT',
          status: 'success',
          createdAt: '2024-12-01 10:30:00',
          completedAt: '2024-12-01 10:32:15'
        },
        {
          id: 2,
          orderNo: 'RC20241201002',
          userId: 'U002',
          amount: 500,
          paymentMethod: 'wechat',
          status: 'pending',
          createdAt: '2024-12-01 11:15:00',
          completedAt: null
        },
        {
          id: 3,
          orderNo: 'RC20241201003',
          userId: 'U003',
          amount: 2000,
          paymentMethod: 'bank',
          status: 'success',
          createdAt: '2024-12-01 12:00:00',
          completedAt: '2024-12-01 12:05:30'
        },
        {
          id: 4,
          orderNo: 'RC20241201004',
          userId: 'U004',
          amount: 300,
          paymentMethod: 'USDT',
          status: 'failed',
          createdAt: '2024-12-01 13:20:00',
          completedAt: '2024-12-01 13:22:45'
        },
        {
          id: 5,
          orderNo: 'RC20241201005',
          userId: 'U005',
          amount: 800,
          paymentMethod: 'wechat',
          status: 'cancelled',
          createdAt: '2024-12-01 14:10:00',
          completedAt: null
        }
      ]
  
            // 获取提现方式图标
      const getWithdrawalIcon = (method) => {
        const icons = {
          erc20: 'fab fa-ethereum',
          trc20: 'fas fa-coins',
          bep20: 'fab fa-bitcoin',
          usdt: 'fas fa-coins',
          USDT: 'fas fa-coins'
        }
        return icons[method] || 'fas fa-coins'
      }

      // 获取提现方式文本
      const getWithdrawalText = (method) => {
        const texts = {
          erc20: 'ERC20',
          trc20: 'TRC20',
          bep20: 'BEP20',
          usdt: 'USDT',
          USDT: 'USDT'
        }
        return texts[method] || method
      }
  
      // 获取状态类名
      const getStatusClass = (status) => {
        const classes = {
          pending: 'warning',     // 0 - 未处理
          processing: 'primary',  // 1 - 处理中
          success: 'success',     // 2 - 成功
          rejected: 'danger',     // 9 - 拒绝
          unknown: 'default'      // 其他 - 未知状态
        }
        return classes[status] || 'default'
      }
  
      // 获取状态文本
      const getStatusText = (status) => {
        const texts = {
          pending: '未处理',      // 0
          processing: '处理中',   // 1
          success: '成功',        // 2
          rejected: '拒绝',       // 9
          unknown: '未知状态'     // 其他
        }
        return texts[status] || status
      }
  
      // 格式化数字
      const formatNumber = (num) => {
        return num.toLocaleString('zh-CN')
      }
  
      // 格式化日期时间
      const formatDateTime = (dateStr) => {
        const date = new Date(dateStr)
        return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')} ${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')}`
      }
  
      // 搜索处理
      const handleSearch = () => {
        currentPage.value = 1
        fetchData()
      }
  
      // 筛选处理
      const handleFilter = () => {
        currentPage.value = 1
        fetchData()
      }
  
      // 获取数据
      const fetchData = async () => {
        loading.value = true
        try {
          // 构建请求参数
          const params = new URLSearchParams({
            page: currentPage.value.toString(),
            pageSize: pageSize.value.toString()
          })
          
          // 添加搜索参数
          if (searchQuery.value) {
            params.append('search', searchQuery.value)
          }
          
          // 添加状态筛选参数
          if (statusFilter.value) {
            params.append('status', statusFilter.value)
          }
          
          // 添加金额筛选参数
          if (amountFilter.value) {
            params.append('amount', amountFilter.value)
          }
          
          // 添加日期筛选参数
          if (startDate.value) {
            params.append('startDate', startDate.value)
          }
          
          if (endDate.value) {
            params.append('endDate', endDate.value)
          }
          
          const response = await fetch(`http://dadmin.kytech.me/api/withdraw.php?${params.toString()}`)
          if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`)
          }
          
          const result = await response.json()
          
          if (result.code === '0' && result.data) {
            // 将API返回的提现数据转换为组件需要的格式
            const withdrawArray = result.data.map(item => ({
              id: item.id,
              orderNo: `WD${item.id}`, // 生成提现订单号
              userId: item.user_id,
              username: item.username,
              amount: parseFloat(item.amount) || 0,
              fee: parseFloat(item.fee) || 0,
              realAmount: parseFloat(item.real_amount) || 0,
              withdrawalMethod: item.withdrawalMethod || 'USDT',
              remark: item.remark || '', // 添加备注字段
              status: item.status === '0' ? 'pending' : item.status === '1' ? 'processing' : item.status === '2' ? 'success' : item.status === '9' ? 'rejected' : 'unknown',
              createdAt: item.create_time,
              completedAt: null // 提现接口没有完成时间字段
            }))
            
            rechargeList.value = withdrawArray
            totalCount.value = parseInt(result.total) || withdrawArray.length
            
            // 计算统计数据
            calculateStats(withdrawArray)
          } else {
            // 如果接口返回失败或没有数据，使用空数组
            rechargeList.value = []
            totalCount.value = 0
            resetStats()
          }
        } catch (error) {
          console.error('获取提现列表失败:', error)
          // 如果API请求失败，使用空数组
          rechargeList.value = []
          totalCount.value = 0
          resetStats()
        } finally {
          loading.value = false
        }
      }
  
      // 计算统计数据
      const calculateStats = (data) => {
        if (data && data.length > 0) {
          totalAmount.value = data.reduce((sum, item) => sum + item.amount, 0)
          successCount.value = data.filter(item => item.status === 'success').length
          pendingCount.value = data.filter(item => item.status === 'pending').length
          failedCount.value = data.filter(item => item.status === 'rejected').length
          
          // 计算百分比
          successRate.value = totalCount.value > 0 ? Math.round((successCount.value / totalCount.value) * 100) : 0
          failedRate.value = totalCount.value > 0 ? Math.round((failedCount.value / totalCount.value) * 100) : 0
        }
      }
  
      // 重置统计数据
      const resetStats = () => {
        totalAmount.value = 0
        successCount.value = 0
        successRate.value = 0
        pendingCount.value = 0
        failedCount.value = 0
        failedRate.value = 0
      }
  
      // 刷新数据
      const refreshData = () => {
        fetchData()
      }
  
      // 导出数据
      const exportData = () => {
        console.log('导出充值数据')
      }
  
      // 查看详情
      const viewDetail = (item) => {
        selectedRecharge.value = item
        showDetailModal.value = true
      }
  
      // 处理充值
      const processRecharge = (item) => {
        console.log('处理充值', item)
      }
  
            // 提现通过
      const approveWithdraw = async (item) => {
        if (confirm(`确定要通过用户 ${item.username} 的提现申请吗？金额：$${item.amount}`)) {
          try {
            const response = await fetch('http://dadmin.kytech.me/api/action_withdraw.php', {
              method: 'POST',
              headers: {
                'Content-Type': 'application/json',
              },
              body: JSON.stringify({
                action: 'pass',
                id: item.id,
                user_id: item.userId,
                amount: item.amount
              })
            })

            if (!response.ok) {
              throw new Error(`HTTP error! status: ${response.status}`)
            }

            const result = await response.json()

            if (result.code === '0') {
              alert('提现申请已通过！')
              // 重新获取数据
              fetchData()
              // 如果是在弹窗中操作的，关闭弹窗
              if (showDetailModal.value) {
                closeDetailModal()
              }
            } else {
              alert(`操作失败: ${result.msg || '未知错误'}`)
            }
          } catch (error) {
            console.error('提现通过操作失败:', error)
            alert('操作失败，请检查网络连接')
          }
        }
      }

      // 提现拒绝
      const rejectWithdraw = async (item) => {
        const reason = prompt(`请输入拒绝用户 ${item.username} 提现申请的原因：`)
        if (reason !== null) {
          try {
            const response = await fetch('http://dadmin.kytech.me/api/action_withdraw.php', {
              method: 'POST',
              headers: {
                'Content-Type': 'application/json',
              },
              body: JSON.stringify({
                action: 'reject',
                id: item.id,
                user_id: item.userId,
                amount: item.amount,
                remark: reason
              })
            })

            if (!response.ok) {
              throw new Error(`HTTP error! status: ${response.status}`)
            }

            const result = await response.json()

            if (result.code === '0') {
              alert('提现申请已拒绝！')
              // 重新获取数据
              fetchData()
              // 如果是在弹窗中操作的，关闭弹窗
              if (showDetailModal.value) {
                closeDetailModal()
              }
            } else {
              alert(`操作失败: ${result.msg || '未知错误'}`)
            }
          } catch (error) {
            console.error('提现拒绝操作失败:', error)
            alert('操作失败，请检查网络连接')
          }
        }
      }
  
      // 关闭详情弹窗
      const closeDetailModal = () => {
        showDetailModal.value = false
        selectedRecharge.value = null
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
  
      // 处理图片加载错误
      const handleImageError = (event) => {
        event.target.src = 'https://via.placeholder.com/150'; // 替换为默认图片URL
      }
  
      // 验证图片URL是否有效
      const isValidImageUrl = (url) => {
        try {
          new URL(url);
          return true;
        } catch (e) {
          return false;
        }
      };
  
      // 初始化
      onMounted(() => {
        fetchData()
      })
  
      return {
        searchQuery,
        statusFilter,
        amountFilter,
        startDate,
        endDate,
        currentPage,
        totalCount,
        totalPages,
        loading,
        totalAmount,
        growthRate,
        successCount,
        successRate,
        pendingCount,
        failedCount,
        failedRate,
        rechargeList,
        visiblePages,
        getWithdrawalIcon,
        getWithdrawalText,
        getStatusClass,
        getStatusText,
        formatNumber,
        formatDateTime,
        handleSearch,
        handleFilter,
        refreshData,
        exportData,
        viewDetail,
        processRecharge,
        approveWithdraw,
        rejectWithdraw,
        changePage,
        changePageSize,
        calculateStats,
        resetStats,
        showDetailModal,
        selectedRecharge,
        closeDetailModal,
        handleModalClick,
        handleImageError,
        isValidImageUrl
      }
    }
  }
  </script>
  
  <style scoped>
  .recharge-list {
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
  
  /* 搜索和筛选区域 */
  .search-filter-section {
    background-color: #fff;
    border-radius: 8px;
    padding: 20px;
    margin-bottom: 24px;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
  }
  
  .search-box {
    display: flex;
    align-items: center;
    background-color: #f5f7f9;
    border-radius: 4px;
    padding: 8px 12px;
    margin-bottom: 16px;
  }
  
  .search-box i {
    color: #666;
    margin-right: 8px;
  }
  
  .search-box input {
    border: none;
    background: transparent;
    outline: none;
    color: #333;
    width: 100%;
    font-size: 14px;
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
  
  /* 统计卡片 */
  .statistics-cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-bottom: 24px;
  }
  
  .stat-card {
    display: flex;
    background-color: #fff;
    border-radius: 8px;
    padding: 20px;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
    transition: transform 0.3s, box-shadow 0.3s;
  }
  
  .stat-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  }
  
  .stat-icon {
    width: 48px;
    height: 48px;
    border-radius: 8px;
    display: flex;
    justify-content: center;
    align-items: center;
    margin-right: 16px;
    font-size: 24px;
  }
  
  .stat-content {
    flex: 1;
  }
  
  .stat-title {
    margin: 0 0 8px;
    color: #999;
    font-size: 14px;
    font-weight: normal;
  }
  
  .stat-value {
    font-size: 24px;
    font-weight: 600;
    color: #1f2329;
    margin-bottom: 8px;
  }
  
  .stat-change {
    font-size: 13px;
    display: flex;
    align-items: center;
    gap: 4px;
  }
  
  .stat-change.positive {
    color: #52c41a;
  }
  
  .stat-change.negative {
    color: #f5222d;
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
  
  .amount {
    font-weight: 600;
    color: #1890ff;
  }
  
  .fee {
    font-weight: 600;
    color: #faad14;
  }
  
  .real-amount {
    font-weight: 600;
    color: #52c41a;
  }
  
  .withdrawal-method {
    display: flex;
    align-items: center;
    gap: 6px;
  }
  
  .withdrawal-method i {
    font-size: 16px;
  }
  
  .payment-method {
    display: flex;
    align-items: center;
    gap: 6px;
  }
  
  .payment-method i {
    font-size: 16px;
  }
  
  .status-badge {
    display: inline-block;
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 12px;
  }
  
  .status-badge.primary {
    background-color: rgba(24, 144, 255, 0.1);
    color: #1890ff;
  }
  
  .status-badge.success {
    background-color: rgba(82, 196, 26, 0.1);
    color: #52c41a;
  }
  
  .status-badge.warning {
    background-color: rgba(250, 173, 20, 0.1);
    color: #faad14;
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
  
  .btn-page {
    padding: 6px 12px;
    background-color: transparent;
    color: #666;
    border: 1px solid #d9d9d9;
  }
  
  .btn-page.active {
    background-color: #1890ff;
    color: white;
    border-color: #1890ff;
  }
  
  .btn-page:hover:not(.active) {
    border-color: #1890ff;
    color: #1890ff;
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
  
  .divider {
    color: #d9d9d9;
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
  
  /* 响应式分页 */
  @media (max-width: 768px) {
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
  }
  
  /* 充值详情弹窗样式 */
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
  
  .detail-value.amount {
    color: #1890ff;
    font-weight: 600;
  }
  
  .detail-value.address {
    word-break: break-all;
    white-space: pre-wrap;
  }
  
  .detail-value.remark {
    color: #666;
    font-style: italic;
    background-color: #f8f9fa;
    padding: 8px 12px;
    border-radius: 4px;
    border-left: 3px solid #1890ff;
    word-break: break-word;
    white-space: pre-wrap;
  }
  
  .proof-image {
    max-width: 100%;
    max-height: 300px;
    height: auto;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    object-fit: contain;
    border: 1px solid #e8e8e8;
    background-color: #fafafa;
    transition: transform 0.3s ease;
  }
  
  .proof-image:hover {
    transform: scale(1.02);
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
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
  
  .btn-danger:hover {
    background-color: #ff4d4f;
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
  </style> 