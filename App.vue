<template>
  <div class="app">
    <h1>📱 通讯录管理系统</h1>
    
    <div class="header">
      <button 
        class="btn btn-primary"
        @click="showForm = true"
        :disabled="showForm"
      >
        ➕ 添加联系人
      </button>
    </div>

    <!-- 表单区域 -->
    <div v-if="showForm" class="form-container">
      <h2>{{ editingId ? '编辑联系人' : '添加联系人' }}</h2>
      <form @submit.prevent="editingId ? handleUpdate() : handleAdd()">
        <div class="form-group">
          <label>姓名 *</label>
          <input
            type="text"
            v-model="formData.name"
            required
            placeholder="请输入姓名"
          />
        </div>
        
        <div class="form-group">
          <label>电话 *</label>
          <input
            type="tel"
            v-model="formData.phone"
            required
            placeholder="请输入电话号码"
          />
        </div>
        
        <div class="form-group">
          <label>邮箱</label>
          <input
            type="email"
            v-model="formData.email"
            placeholder="请输入邮箱（可选）"
          />
        </div>
        
        <div class="form-group">
          <label>地址</label>
          <input
            type="text"
            v-model="formData.address"
            placeholder="请输入地址（可选）"
          />
        </div>
        
        <div class="form-actions">
          <button type="submit" class="btn btn-primary">
            {{ editingId ? '更新' : '添加' }}
          </button>
          <button type="button" class="btn btn-secondary" @click="handleCancel">
            取消
          </button>
        </div>
      </form>
    </div>

    <!-- 联系人列表 -->
    <div class="contacts-list">
      <h2>联系人列表 ({{ contacts.length }})</h2>
      <p v-if="contacts.length === 0" class="empty-message">
        暂无联系人，点击上方按钮添加
      </p>
      <div v-else class="contacts-grid">
        <div 
          v-for="contact in contacts" 
          :key="contact.id" 
          class="contact-card"
        >
          <div class="contact-info">
            <h3>{{ contact.name }}</h3>
            <p>📞 {{ contact.phone }}</p>
            <p v-if="contact.email">📧 {{ contact.email }}</p>
            <p v-if="contact.address">📍 {{ contact.address }}</p>
          </div>
          <div class="contact-actions">
            <button 
              class="btn btn-edit"
              @click="handleEdit(contact.id)"
            >
              ✏️ 编辑
            </button>
            <button 
              class="btn btn-delete"
              @click="handleDelete(contact.id)"
            >
              🗑️ 删除
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const API_BASE = '/api/contacts'

// 响应式数据
const contacts = ref([])
const showForm = ref(false)
const editingId = ref(null)
const formData = ref({
  name: '',
  phone: '',
  email: '',
  address: ''
})

// 加载联系人列表
const loadContacts = async () => {
  try {
    const response = await axios.get(API_BASE)
    if (response.data.success) {
      contacts.value = response.data.data
    }
  } catch (error) {
    alert('加载联系人失败: ' + error.message)
  }
}

// 添加联系人
const handleAdd = async () => {
  try {
    const response = await axios.post(API_BASE, formData.value)
    if (response.data.success) {
      alert('添加成功！')
      showForm.value = false
      formData.value = { name: '', phone: '', email: '', address: '' }
      await loadContacts()
    } else {
      alert('添加失败: ' + response.data.message)
    }
  } catch (error) {
    alert('添加失败: ' + error.message)
  }
}

// 编辑联系人 - 从后端数据库读取
const handleEdit = async (id) => {
  try {
    // 从后端重新读取数据，不使用缓存
    const response = await axios.get(`${API_BASE}/${id}`)
    if (response.data.success) {
      formData.value = { ...response.data.data }
      editingId.value = id
      showForm.value = true
    }
  } catch (error) {
    alert('读取联系人失败: ' + error.message)
  }
}

// 更新联系人
const handleUpdate = async () => {
  try {
    const response = await axios.put(`${API_BASE}/${editingId.value}`, formData.value)
    if (response.data.success) {
      alert('更新成功！')
      showForm.value = false
      editingId.value = null
      formData.value = { name: '', phone: '', email: '', address: '' }
      await loadContacts()
    } else {
      alert('更新失败: ' + response.data.message)
    }
  } catch (error) {
    alert('更新失败: ' + error.message)
  }
}

// 删除联系人
const handleDelete = async (id) => {
  if (!confirm('确定要删除这个联系人吗？')) return

  try {
    const response = await axios.delete(`${API_BASE}/${id}`)
    if (response.data.success) {
      alert('删除成功！')
      await loadContacts()
    } else {
      alert('删除失败: ' + response.data.message)
    }
  } catch (error) {
    alert('删除失败: ' + error.message)
  }
}

// 取消编辑
const handleCancel = () => {
  showForm.value = false
  editingId.value = null
  formData.value = { name: '', phone: '', email: '', address: '' }
}

// 组件挂载时加载数据
onMounted(() => {
  loadContacts()
})
</script>

<style scoped>
.app {
  background: white;
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

h1 {
  text-align: center;
  color: #1976d2;
  margin-bottom: 30px;
  font-size: 2.5rem;
}

h2 {
  color: #333;
  margin-bottom: 20px;
  font-size: 1.5rem;
}

.header {
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
}

.btn {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 600;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: linear-gradient(135deg, #2196f3 0%, #1976d2 100%);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(33, 150, 243, 0.4);
}

.btn-secondary {
  background: #6c757d;
  color: white;
  margin-left: 10px;
}

.btn-secondary:hover {
  background: #5a6268;
}

.btn-edit {
  background: #28a745;
  color: white;
  padding: 8px 16px;
  font-size: 14px;
}

.btn-edit:hover {
  background: #218838;
}

.btn-delete {
  background: #dc3545;
  color: white;
  padding: 8px 16px;
  font-size: 14px;
  margin-left: 10px;
}

.btn-delete:hover {
  background: #c82333;
}

.form-container {
  background: #f8f9fa;
  padding: 30px;
  border-radius: 12px;
  margin-bottom: 30px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  color: #333;
  font-weight: 600;
}

.form-group input {
  width: 100%;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s ease;
}

.form-group input:focus {
  outline: none;
  border-color: #2196f3;
}

.form-actions {
  display: flex;
  justify-content: flex-start;
  margin-top: 25px;
}

.contacts-list {
  margin-top: 30px;
}

.empty-message {
  text-align: center;
  color: #6c757d;
  font-size: 18px;
  padding: 40px;
  background: #f8f9fa;
  border-radius: 12px;
}

.contacts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.contact-card {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.contact-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
}

.contact-info h3 {
  color: #333;
  margin-bottom: 10px;
  font-size: 1.3rem;
}

.contact-info p {
  color: #555;
  margin: 5px 0;
  font-size: 14px;
}

.contact-actions {
  margin-top: 15px;
  display: flex;
  justify-content: flex-start;
}
</style>


