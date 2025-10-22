<template>
  <div class="popup-settings-page">
    <div class="page-header">
      <h1>弹窗设置</h1>
      <p class="page-description">管理前端弹窗的文本内容</p>
    </div>

    <div class="settings-container">
      <div class="loading-overlay" v-if="loading">
        <div class="loading-spinner">
          <el-icon class="is-loading"><Loading /></el-icon>
          <span>加载设置中...</span>
        </div>
      </div>

      <!-- 弹窗内容设置 -->
      <div class="settings-section">
        <h2>弹窗内容设置</h2>
        <div class="settings-form">
          <div class="form-item">
            <label>语言选择</label>
            <el-select 
              v-model="settings.language" 
              placeholder="请选择语言"
              style="width: 100%"
              @change="onLanguageChange"
            >
              <el-option label="English" value="en"></el-option>
              <el-option label="中文" value="zh"></el-option>
              <el-option label="한국어" value="ko"></el-option>
              <el-option label="日本語" value="ja"></el-option>
              <el-option label="Tiếng Việt" value="vi"></el-option>
              <el-option label="German" value="de"></el-option>
              <el-option label="French" value="fr"></el-option>
              <el-option label="Español" value="es"></el-option>
              <el-option label="Русский" value="ru"></el-option>
            </el-select>
            <div class="description">选择弹窗显示的语言</div>
          </div>
          
          <div class="form-item">
            <label>弹窗标题</label>
            <el-input 
              v-model="settings.title" 
              placeholder="请输入弹窗标题..."
            ></el-input>
            <div class="description">弹窗显示的标题文本</div>
          </div>
          
          <div class="form-item">
            <label>弹窗内容</label>
            <el-input 
              v-model="settings.content" 
              type="textarea"
              :rows="6"
              placeholder="请输入弹窗内容..."
            ></el-input>
            <div class="description">弹窗显示的主要内容文本</div>
          </div>
        </div>
      </div>

      <!-- 保存按钮 -->
      <div class="save-section">
        <el-button type="primary" @click="saveSettings" :loading="saving" size="large">
          <el-icon><Check /></el-icon> 保存设置
        </el-button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, onMounted } from 'vue'
import { ElMessage } from 'element-plus'
import { Loading, Check } from '@element-plus/icons-vue'

export default {
  name: 'PopupSettings',
  components: {
    Loading,
    Check
  },
  setup() {
    const loading = ref(false)
    const saving = ref(false)

    const settings = reactive({
      language: 'zh',
      title: '',
      content: '',
      // 存储所有语言的内容
      languageContents: {
        language_en_pop: '',
        language_zh_pop: '',
        language_ko_pop: '',
        language_ja_pop: '',
        language_vi_pop: '',
        language_de_pop: '',
        language_fr_pop: '',
        language_es_pop: '',
        language_ru_pop: ''
      },
      // 存储所有语言的标题
      languageTitles: {
        language_en_pop: '',
        language_zh_pop: '',
        language_ko_pop: '',
        language_ja_pop: '',
        language_vi_pop: '',
        language_de_pop: '',
        language_fr_pop: '',
        language_es_pop: '',
        language_ru_pop: ''
      }
    })

    // 语言代码映射
    const languageMap = {
      'en': 'language_en_pop',
      'zh': 'language_zh_pop',
      'ko': 'language_ko_pop',
      'ja': 'language_ja_pop',
      'vi': 'language_vi_pop',
      'de': 'language_de_pop',
      'fr': 'language_fr_pop',
      'es': 'language_es_pop',
      'ru': 'language_ru_pop'
    }

    // 更新当前语言的内容和标题
    const updateCurrentContent = () => {
      const currentLangKey = languageMap[settings.language]
      settings.title = settings.languageTitles[currentLangKey] || ''
      settings.content = settings.languageContents[currentLangKey] || ''
    }

    // 语言切换处理
    const onLanguageChange = () => {
      updateCurrentContent()
    }

    // 标题变化时更新对应语言的标题
    const onTitleChange = () => {
      const currentLangKey = languageMap[settings.language]
      settings.languageTitles[currentLangKey] = settings.title
    }

    // 内容变化时更新对应语言的内容
    const onContentChange = () => {
      const currentLangKey = languageMap[settings.language]
      settings.languageContents[currentLangKey] = settings.content
    }

    // 获取设置
    const fetchSettings = async () => {
      loading.value = true
      try {
        const response = await fetch('http://dadmin.kytech.me/api/get_popup_settings.php')
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }
        
        const result = await response.json()
        
        if (result.code === '0' && result.data) {
          // 加载所有语言的内容
          settings.languageContents = {
            language_en_pop: result.data.language_en_pop || '',
            language_zh_pop: result.data.language_zh_pop || '',
            language_ko_pop: result.data.language_ko_pop || '',
            language_ja_pop: result.data.language_ja_pop || '',
            language_vi_pop: result.data.language_vi_pop || '',
            language_de_pop: result.data.language_de_pop || '',
            language_fr_pop: result.data.language_fr_pop || '',
            language_es_pop: result.data.language_es_pop || '',
            language_ru_pop: result.data.language_ru_pop || ''
          }
          // 加载所有语言的标题（假设接口返回的字段名是 title_xx_pop）
          settings.languageTitles = {
            language_en_pop: result.data.title_en_pop || '',
            language_zh_pop: result.data.title_zh_pop || '',
            language_ko_pop: result.data.title_ko_pop || '',
            language_ja_pop: result.data.title_ja_pop || '',
            language_vi_pop: result.data.title_vi_pop || '',
            language_de_pop: result.data.title_de_pop || '',
            language_fr_pop: result.data.title_fr_pop || '',
            language_es_pop: result.data.title_es_pop || '',
            language_ru_pop: result.data.title_ru_pop || ''
          }
          // 设置当前选中语言的内容和标题
          updateCurrentContent()
        } else {
          throw new Error(result.msg || '获取设置失败')
        }
      } catch (error) {
        ElMessage.error('获取设置失败，请刷新页面重试')
        console.error('获取设置失败:', error)
      } finally {
        loading.value = false
      }
    }

    // 保存设置
    const saveSettings = async () => {
      saving.value = true
      try {
        // 直接更新当前语言的标题和内容
        const currentLangKey = languageMap[settings.language]
        settings.languageTitles[currentLangKey] = settings.title
        settings.languageContents[currentLangKey] = settings.content
        
        console.log('当前语言:', settings.language)
        console.log('当前标题:', settings.title)
        console.log('当前内容:', settings.content)
        console.log('languageTitles:', settings.languageTitles)
        console.log('languageContents:', settings.languageContents)
        
        // 手动构建提交数据，确保包含标题字段
        const saveData = {
          // 内容字段
          language_en_pop: settings.languageContents.language_en_pop || '',
          language_zh_pop: settings.languageContents.language_zh_pop || '',
          language_ko_pop: settings.languageContents.language_ko_pop || '',
          language_ja_pop: settings.languageContents.language_ja_pop || '',
          language_vi_pop: settings.languageContents.language_vi_pop || '',
          language_de_pop: settings.languageContents.language_de_pop || '',
          language_fr_pop: settings.languageContents.language_fr_pop || '',
          language_es_pop: settings.languageContents.language_es_pop || '',
          language_ru_pop: settings.languageContents.language_ru_pop || '',
          // 标题字段
          title_en_pop: settings.languageTitles.language_en_pop || '',
          title_zh_pop: settings.languageTitles.language_zh_pop || '',
          title_ko_pop: settings.languageTitles.language_ko_pop || '',
          title_ja_pop: settings.languageTitles.language_ja_pop || '',
          title_vi_pop: settings.languageTitles.language_vi_pop || '',
          title_de_pop: settings.languageTitles.language_de_pop || '',
          title_fr_pop: settings.languageTitles.language_fr_pop || '',
          title_es_pop: settings.languageTitles.language_es_pop || '',
          title_ru_pop: settings.languageTitles.language_ru_pop || ''
        }
        
        console.log('提交的数据:', saveData)
        
        const response = await fetch('http://dadmin.kytech.me/api/action_pop.php', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify(saveData)
        })
        
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }
        
        const result = await response.json()
        
        if (result.code === '0') {
          ElMessage.success('设置已成功保存')
        } else {
          ElMessage.error(result.msg || '保存设置失败')
        }
      } catch (error) {
        ElMessage.error('保存设置失败，请稍后重试')
        console.error('保存设置失败:', error)
      } finally {
        saving.value = false
      }
    }

    onMounted(() => {
      fetchSettings()
    })

    return {
      loading,
      saving,
      settings,
      saveSettings,
      onLanguageChange,
      onTitleChange,
      onContentChange
    }
  }
}
</script>

<style scoped>
.popup-settings-page {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: calc(100vh - 60px);
}

.page-header {
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 1px solid #e4e7ed;
}

.page-header h1 {
  margin: 0;
  font-size: 24px;
  color: #303133;
  font-weight: 600;
}

.page-description {
  margin: 8px 0 0 0;
  color: #909399;
  font-size: 14px;
}

.settings-container {
  position: relative;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  padding: 20px;
}

.save-section {
  text-align: center;
  margin-bottom: 30px;
  padding: 20px;
  background-color: #f8f9fa;
  border-radius: 8px;
  border: 1px solid #e9ecef;
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(255, 255, 255, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 100;
  border-radius: 8px;
}

.loading-spinner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.settings-section {
  margin-bottom: 30px;
}

.settings-section h2 {
  font-size: 18px;
  font-weight: 600;
  color: #303133;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 1px solid #ebeef5;
}

.settings-form {
  padding: 0 10px;
}

.form-item {
  margin-bottom: 25px;
}

.form-item label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #606266;
}

.description {
  margin-top: 8px;
  font-size: 13px;
  color: #909399;
  line-height: 1.4;
}

@media (max-width: 768px) {
  .popup-settings-page {
    padding: 15px;
  }
  
  .settings-container {
    padding: 15px;
  }
}
</style>
