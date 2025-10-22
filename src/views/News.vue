<template>
  <div class="news">
    <!-- 页面头部 -->
    <div class="page-header">
      <h1 class="page-title">新闻管理</h1>
      <div class="header-actions">
        <button class="btn btn-primary" @click="showAddForm = true">
          <i class="fas fa-plus"></i>添加新闻
        </button>
        <button class="btn btn-outline" @click="refreshNews">
          <i class="fas fa-refresh"></i>刷新
        </button>
      </div>
    </div>

    <!-- 搜索和筛选区域 -->
    <!-- <div class="search-filter-section">
      <div class="search-box">
        <i class="fas fa-search"></i>
        <input type="text" v-model="searchQuery" placeholder="搜索新闻标题、内容..." @input="handleSearch">
      </div>
      <div class="filter-group">
        <select v-model="statusFilter" @change="handleFilter">
          <option value="">全部状态</option>
          <option value="published">已发布</option>
          <option value="draft">草稿</option>
          <option value="archived">已归档</option>
        </select>
        <select v-model="categoryFilter" @change="handleFilter">
          <option value="">全部分类</option>
          <option value="company">公司新闻</option>
          <option value="industry">行业资讯</option>
          <option value="product">产品动态</option>
          <option value="notice">公告通知</option>
        </select>
        <div class="date-picker">
          <input type="date" v-model="startDate" @change="handleFilter" placeholder="开始日期">
          <span>至</span>
          <input type="date" v-model="endDate" @change="handleFilter" placeholder="结束日期">
        </div>
      </div>
    </div> -->

    <!-- 统计卡片 -->
    <!-- <div class="statistics-cards">
      <div class="stat-card">
        <div class="stat-icon" style="background-color: rgba(24, 144, 255, 0.1);">
          <i class="fas fa-newspaper" style="color: #1890ff;"></i>
        </div>
        <div class="stat-content">
          <h3 class="stat-title">总新闻数</h3>
          <div class="stat-value">{{ totalNews }}</div>
          <div class="stat-change positive">
            <i class="fas fa-arrow-up"></i>
            <span>较上月新增</span>
          </div>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background-color: rgba(82, 196, 26, 0.1);">
          <i class="fas fa-check-circle" style="color: #52c41a;"></i>
        </div>
        <div class="stat-content">
          <h3 class="stat-title">已发布</h3>
          <div class="stat-value">{{ publishedNews }}</div>
          <div class="stat-change positive">
            <i class="fas fa-arrow-up"></i>
            <span>{{ publishRate }}% 发布率</span>
          </div>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background-color: rgba(250, 173, 20, 0.1);">
          <i class="fas fa-edit" style="color: #faad14;"></i>
        </div>
        <div class="stat-content">
          <h3 class="stat-title">草稿</h3>
          <div class="stat-value">{{ draftNews }}</div>
          <div class="stat-change">
            <span>待发布</span>
          </div>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background-color: rgba(245, 34, 45, 0.1);">
          <i class="fas fa-eye" style="color: #f5222d;"></i>
        </div>
        <div class="stat-content">
          <h3 class="stat-title">总浏览量</h3>
          <div class="stat-value">{{ totalViews }}</div>
          <div class="stat-change positive">
            <i class="fas fa-arrow-up"></i>
            <span>日均增长</span>
          </div>
        </div>
      </div>
    </div> -->

    <!-- 新闻列表 -->
    <div class="news-container">
      <div class="news-header">
        <div class="news-info">
          <span>共 {{ totalCount }} 条新闻</span>
          <span class="divider">|</span>
          <span>当前显示 {{ currentPage }} / {{ totalPages }} 页</span>
        </div>
      </div>

      <div class="table-container">
        <div class="table-content" :class="{ 'is-loading': loading }">
          <table class="data-table">
            <thead>
              <tr>
                <th>
                  <input type="checkbox" v-model="selectAll" @change="toggleSelectAll">
                </th>
                <th>标题</th>
                <th>分类</th>
                <th>作者</th>
                <th>状态</th>
                <th>浏览量</th>
                <th>发布时间</th>
                <th>操作</th>
              </tr>
            </thead>
            <tbody v-if="!loading">
              <tr v-for="news in displayedNews" :key="news.id">
                <td>
                  <input type="checkbox" v-model="selectedNews" :value="news.id">
                </td>
                <td class="news-title">
                  <div class="title-content">
                    <h4>{{ news.title }}</h4>
                    <p class="summary">{{ news.summary }}</p>
                  </div>
                </td>
                <td>
                  <span class="category-badge" :class="getCategoryClass(news.category)">
                    {{ getCategoryText(news.category) }}
                  </span>
                </td>
                <td>{{ news.author }}</td>
                <td>
                  <span class="status-badge" :class="getStatusClass(news.status)">
                    {{ getStatusText(news.status) }}
                  </span>
                </td>
                <td class="views-count">{{ formatNumber(news.views) }}</td>
                <td>{{ formatDateTime(news.publishedAt) }}</td>
                <td>
                  <div class="action-buttons">
                    <button class="btn btn-sm btn-outline" @click="viewNews(news)">
                      查看
                    </button>
                    <button class="btn btn-sm btn-outline" @click="editNews(news)">
                      编辑
                    </button>
                    <button 
                      v-if="news.status === 'draft'" 
                      class="btn btn-sm btn-success" 
                      @click="publishNews(news)"
                    >
                      发布
                    </button>
                    <!-- <button 
                      v-if="news.status === 'published'" 
                      class="btn btn-sm btn-warning" 
                      @click="archiveNews(news)"
                    >
                      归档
                    </button> -->
                    <button 
                      class="btn btn-sm btn-danger" 
                      @click="deleteNews(news)"
                    >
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
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- 分页 -->
      <div class="pagination" v-if="!loading && newsList.length > 0">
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

    <!-- 新闻表单弹窗 -->
    <div class="modal" v-if="showAddForm || editingNews">
      <div class="modal-content large">
        <h3>{{ editingNews ? '编辑新闻' : '添加新闻' }}</h3>
        <div class="form-group">
          <label>标题</label>
          <input v-model="newsForm.title" type="text" placeholder="请输入新闻标题">
        </div>
        <div class="form-group">
          <label>摘要</label>
          <textarea v-model="newsForm.summary" placeholder="请输入新闻摘要" rows="3"></textarea>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label>分类</label>
            <select v-model="newsForm.category">
              <option value="company">公司新闻</option>
              <option value="industry">行业资讯</option>
              <option value="product">产品动态</option>
              <option value="notice">公告通知</option>
              <option value="业界新闻">业界新闻</option>
            </select>
          </div>
          <div class="form-group">
            <label>状态</label>
            <select v-model="newsForm.status">
              <option value="draft">草稿</option>
              <option value="published">发布</option>
              <option value="archived">归档</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label>内容</label>
          <textarea v-model="newsForm.content" placeholder="请输入新闻内容" rows="8"></textarea>
        </div>
        <div class="modal-footer">
          <button @click="cancelEdit">取消</button>
          <button @click="saveNews">保存</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, onMounted, computed } from 'vue'

export default {
  name: 'News',
  setup() {
    // 搜索和筛选
    const searchQuery = ref('')
    const statusFilter = ref('')
    const categoryFilter = ref('')
    const startDate = ref('')
    const endDate = ref('')

    // 分页
    const currentPage = ref(1)
    const pageSize = ref(10)
    const totalCount = ref(0)
    const totalPages = computed(() => Math.ceil(totalCount.value / pageSize.value))

    // 加载状态
    const loading = ref(false)

    // 选择状态
    const selectAll = ref(false)
    const selectedNews = ref([])

    // 表单状态
    const showAddForm = ref(false)
    const editingNews = ref(null)

    // 统计数据
    const totalNews = ref(156)
    const publishedNews = ref(132)
    const publishRate = ref(84.6)
    const draftNews = ref(18)
    const totalViews = ref(45328)

    // 新闻列表数据
    const newsList = ref([])

    // 新闻表单
    const newsForm = reactive({
      title: '',
      summary: '',
      content: '',
      category: 'company',
      status: 'draft'
    })

    // 模拟数据
    const mockData = [
      {
        id: 1,
        title: '公司荣获年度最佳创新企业奖',
        summary: '在2024年度科技创新大会上，我公司凭借在人工智能领域的突出贡献，荣获年度最佳创新企业奖。',
        content: '详细新闻内容...',
        category: 'company',
        author: '张三',
        status: 'published',
        views: 2456,
        publishedAt: '2024-12-01 10:30:00'
      },
      {
        id: 2,
        title: '新产品发布：智能管理系统V2.0',
        summary: '全新升级的智能管理系统V2.0正式发布，新增多项实用功能，提升用户体验。',
        content: '详细新闻内容...',
        category: 'product',
        author: '李四',
        status: 'published',
        views: 1823,
        publishedAt: '2024-11-30 14:20:00'
      },
      {
        id: 3,
        title: '行业分析：2024年科技发展趋势',
        summary: '深入分析2024年科技行业发展趋势，探讨未来技术发展方向。',
        content: '详细新闻内容...',
        category: 'industry',
        author: '王五',
        status: 'draft',
        views: 0,
        publishedAt: '2024-11-29 16:15:00'
      },
      {
        id: 4,
        title: '重要通知：系统维护公告',
        summary: '为了提供更好的服务，系统将于本周末进行升级维护，期间可能影响部分功能使用。',
        content: '详细新闻内容...',
        category: 'notice',
        author: '赵六',
        status: 'published',
        views: 3241,
        publishedAt: '2024-11-28 09:00:00'
      },
      {
        id: 5,
        title: '团队建设：员工培训活动圆满结束',
        summary: '为期一周的员工技能培训活动圆满结束，全体员工积极参与，收获颇丰。',
        content: '详细新闻内容...',
        category: 'company',
        author: '钱七',
        status: 'archived',
        views: 1567,
        publishedAt: '2024-11-25 17:30:00'
      }
    ]

    // 获取分类类名
    const getCategoryClass = (category) => {
      const classes = {
        company: 'primary',
        industry: 'info',
        product: 'success',
        notice: 'warning',
        '业界新闻': 'info' // 业界新闻使用info样式
      }
      return classes[category] || 'default'
    }

    // 获取分类文本
    const getCategoryText = (category) => {
      const texts = {
        company: '公司新闻',
        industry: '行业资讯',
        product: '产品动态',
        notice: '公告通知',
        '业界新闻': '业界新闻' // 添加接口返回的中文分类
      }
      return texts[category] || category
    }

    // 获取状态类名
    const getStatusClass = (status) => {
      const classes = {
        published: 'success',
        draft: 'warning',
        archived: 'default'
      }
      return classes[status] || 'default'
    }

    // 获取状态文本
    const getStatusText = (status) => {
      const texts = {
        published: '已发布',
        draft: '草稿',
        archived: '已归档'
      }
      return texts[status] || status
    }

    // 格式化数字
    const formatNumber = (num) => {
      if (num === null || num === undefined || num === '') return '0'
      const numValue = parseInt(num) || 0
      return numValue.toLocaleString('zh-CN')
    }

    // 格式化日期时间
    const formatDateTime = (dateStr) => {
      if (!dateStr) return '-'
      try {
        const date = new Date(dateStr)
        if (isNaN(date.getTime())) {
          // 如果日期无效，尝试直接返回原字符串
          return dateStr
        }
        return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')} ${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')}`
      } catch (error) {
        return dateStr
      }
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
        const url = `http://dadmin.kytech.me/api/news.php?page=${currentPage.value}&pageSize=${pageSize.value}`
        const response = await fetch(url)
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }
        
        const result = await response.json()
        
        if (result.code === '0' && result.data) {
          // 将接口返回的数据映射到newsList，处理字段映射
          newsList.value = result.data.map(item => ({
            id: item.id,
            title: item.title,
            summary: item.summary,
            content: item.info, // 使用info字段作为内容
            category: item.category,
            author: item.author,
            status: item.status,
            views: parseInt(item.views) || 0,
            publishedAt: item.create_time // 使用create_time字段作为发布时间
          }))
          // 如果接口返回了总数，使用接口返回的总数
          if (result.total !== undefined) {
            totalCount.value = parseInt(result.total)
          } else {
            totalCount.value = result.data.length
          }
        } else {
          // 如果接口返回失败或没有数据，使用空数组
          newsList.value = []
          totalCount.value = 0
        }
      } catch (error) {
        console.error('获取新闻列表失败', error)
        // 如果API请求失败，使用空数组
        newsList.value = []
        totalCount.value = 0
      } finally {
        loading.value = false
      }
    }

    // 刷新新闻
    const refreshNews = () => {
      fetchData()
    }

    // 查看新闻
    const viewNews = (news) => {
      console.log('查看新闻', news)
    }

    // 编辑新闻
    const editNews = (news) => {
      editingNews.value = news
      // 正确映射字段
      newsForm.title = news.title || ''
      newsForm.summary = news.summary || ''
      newsForm.content = news.content || news.info || '' // 优先使用content，如果没有则使用info
      newsForm.category = news.category || 'company'
      newsForm.status = news.status || 'draft'
      showAddForm.value = true
    }

    // 发布新闻
    const publishNews = async (news) => {
      try {
        const response = await fetch('http://dadmin.kytech.me/api/action_news.php', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            action: 'edit',
            id: news.id,
            title: news.title,
            summary: news.summary,
            content: news.content || news.info,
            category: news.category,
            status: 'published'
          })
        })

        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }

        const result = await response.json()

        if (result.code === '0') {
          // 发布成功
          alert('新闻发布成功！')
          // 重新获取新闻列表
          fetchData()
        } else {
          // 发布失败，显示错误信息
          alert(`发布失败: ${result.msg || '未知错误'}`)
        }
      } catch (error) {
        console.error('发布新闻失败:', error)
        alert('发布失败，请检查网络连接')
      }
    }

    // 归档新闻
    const archiveNews = (news) => {
      news.status = 'archived'
      console.log('归档新闻', news)
    }

    // 删除新闻
    const deleteNews = async (news) => {
      if (confirm('确定要删除这条新闻吗？')) {
        try {
          const response = await fetch('http://dadmin.kytech.me/api/action_news.php', {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
            },
            body: JSON.stringify({
              action: 'del',
              id: news.id
            })
          })

          if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`)
          }

          const result = await response.json()

          if (result.code === '0') {
            // 删除成功
            alert('新闻删除成功！')
            // 重新获取新闻列表
            fetchData()
          } else {
            // 删除失败，显示错误信息
            alert(`删除失败: ${result.msg || '未知错误'}`)
          }
        } catch (error) {
          console.error('删除新闻失败:', error)
          alert('删除失败，请检查网络连接')
        }
      }
    }

    // 取消编辑
    const cancelEdit = () => {
      showAddForm.value = false
      editingNews.value = null
      resetForm()
    }

    // 保存新闻
    const saveNews = async () => {
      if (!newsForm.title || !newsForm.summary || !newsForm.content) {
        alert('请填写完整信息')
        return
      }

      try {
        const action = editingNews.value ? 'edit' : 'add'
        const requestData = {
          action: action,
          title: newsForm.title,
          summary: newsForm.summary,
          content: newsForm.content,
          category: newsForm.category,
          status: newsForm.status
        }

        // 如果是编辑模式，添加新闻ID
        if (editingNews.value) {
          requestData.id = editingNews.value.id
        }

        const response = await fetch('http://dadmin.kytech.me/api/action_news.php', {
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
          // 保存成功
          alert(editingNews.value ? '新闻编辑成功！' : '新闻添加成功！')
          cancelEdit()
          // 重新获取新闻列表
          fetchData()
        } else {
          // 保存失败，显示错误信息
          alert(`保存失败: ${result.msg || '未知错误'}`)
        }
      } catch (error) {
        console.error('保存新闻失败:', error)
        alert('保存失败，请检查网络连接')
      }
    }

    // 重置表单
    const resetForm = () => {
      newsForm.title = ''
      newsForm.summary = ''
      newsForm.content = ''
      newsForm.category = 'company'
      newsForm.status = 'draft'
    }

    // 切换页面
    const changePage = (page) => {
      currentPage.value = page
      fetchData() // 重新获取对应页的数据
    }

    // 改变每页显示数量
    const changePageSize = () => {
      currentPage.value = 1
      fetchData() // 重新获取第一页的数据
    }

    // 全选/取消全选
    const toggleSelectAll = () => {
      if (selectAll.value) {
        selectedNews.value = newsList.value.map(news => news.id)
      } else {
        selectedNews.value = []
      }
    }

    // 当前页显示的数据（直接从接口获取，不需要切片）
    const displayedNews = computed(() => {
      return newsList.value
    })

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
      searchQuery,
      statusFilter,
      categoryFilter,
      startDate,
      endDate,
      currentPage,
      pageSize,
      totalCount,
      totalPages,
      loading,
      selectAll,
      selectedNews,
      showAddForm,
      editingNews,
      totalNews,
      publishedNews,
      publishRate,
      draftNews,
      totalViews,
      newsList,
      displayedNews,
      newsForm,
      visiblePages,
      getCategoryClass,
      getCategoryText,
      getStatusClass,
      getStatusText,
      formatNumber,
      formatDateTime,
      handleSearch,
      handleFilter,
      refreshNews,
      viewNews,
      editNews,
      publishNews,
      archiveNews,
      deleteNews,
      cancelEdit,
      saveNews,
      changePage,
      changePageSize,
      toggleSelectAll
    }
  }
}
</script>

<style scoped>
.news {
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

/* 新闻列表容器 */
.news-container {
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
  overflow: hidden;
}

.news-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #f0f0f0;
}

.news-info {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #666;
  font-size: 14px;
}

.divider {
  color: #d9d9d9;
}

.table-container {
  padding: 20px;
}

.table-content {
  position: relative;
}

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

.news-title {
  max-width: 300px;
}

.title-content h4 {
  margin: 0 0 4px;
  font-size: 16px;
  color: #1890ff;
  cursor: pointer;
}

.title-content h4:hover {
  text-decoration: underline;
}

.summary {
  margin: 0;
  font-size: 13px;
  color: #666;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.category-badge, .status-badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
}

.category-badge.primary, .status-badge.primary {
  background-color: rgba(24, 144, 255, 0.1);
  color: #1890ff;
}

.category-badge.success, .status-badge.success {
  background-color: rgba(82, 196, 26, 0.1);
  color: #52c41a;
}

.category-badge.warning, .status-badge.warning {
  background-color: rgba(250, 173, 20, 0.1);
  color: #faad14;
}

.category-badge.info, .status-badge.info {
  background-color: rgba(24, 144, 255, 0.1);
  color: #1890ff;
}

.category-badge.default, .status-badge.default {
  background-color: rgba(0, 0, 0, 0.1);
  color: #666;
}

.views-count {
  font-weight: 600;
  color: #f5222d;
}

.action-buttons {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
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

.btn-sm {
  padding: 4px 8px;
  font-size: 12px;
}

/* 分页样式 */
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

/* 弹窗样式 */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  width: 600px;
  max-height: 80vh;
  background-color: white;
  border-radius: 8px;
  padding: 24px;
  overflow-y: auto;
}

.modal-content.large {
  width: 800px;
}

.modal-content h3 {
  margin-bottom: 24px;
  font-size: 18px;
  color: #1f2329;
}

.form-group {
  margin-bottom: 16px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.form-group label {
  display: block;
  margin-bottom: 6px;
  font-weight: 500;
  color: #333;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d9d9d9;
  border-radius: 4px;
  font-size: 14px;
  transition: border-color 0.3s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #1890ff;
}

.form-group textarea {
  resize: vertical;
  font-family: inherit;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
  padding-top: 16px;
  border-top: 1px solid #f0f0f0;
}

.modal-footer button {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
}

.modal-footer button:first-child {
  background-color: #f5f5f5;
  color: #666;
}

.modal-footer button:first-child:hover {
  background-color: #e8e8e8;
}

.modal-footer button:last-child {
  background-color: #1890ff;
  color: white;
}

.modal-footer button:last-child:hover {
  background-color: #40a9ff;
}

/* 骨架屏 */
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
  
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .modal-content {
    width: 90%;
    margin: 20px;
  }
}
</style>