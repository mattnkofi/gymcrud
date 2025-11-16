<template>
  <div class="management-page">
    <header class="page-header">
      <h1>Gym Membership Management System</h1>
      <button @click="openAddModal" class="btn btn-primary">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
        <span>Add New User</span>
      </button>
    </header>

    <UserList 
      :users="users"
      @edit="openEditModal"
      @delete="openDeleteModal"
    />

    <UserForm
      v-if="isFormVisible" 
      :userToEdit="selectedUser"
      @close="closeForm"
      @save="handleSave"
    />

    <DeleteModal
      v-if="isDeleteModalVisible"
      :itemName="selectedUser?.name"
      @cancel="closeDeleteModal"
      @confirm="handleDeleteConfirm"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import UserList from './components/UserList.vue';
import UserForm from './components/UserForm.vue';
import DeleteModal from './components/DeleteModal.vue';

const users = ref([]);
const isFormVisible = ref(false);
const isDeleteModalVisible = ref(false);
const selectedUser = ref(null);
const fetchUsers = async () => { try { const response = await axios.get('/api/users'); users.value = response.data; } catch (err) { console.error('Error fetching users:', err); }};
onMounted(fetchUsers);
const handleSave = async (userData) => { try { if (userData.id) { await axios.put(`/api/users/${userData.id}`, userData); } else { await axios.post('/api/users', userData); } fetchUsers(); closeForm(); } catch (err) { console.error('Error saving user:', err); }};
const handleDeleteConfirm = async () => { if (selectedUser.value) { try { await axios.delete(`/api/users/${selectedUser.value.id}`); fetchUsers(); closeDeleteModal(); } catch (err) { console.error('Error deleting user:', err); }}};
const openAddModal = () => { selectedUser.value = null; isFormVisible.value = true; };
const openEditModal = (user) => { selectedUser.value = { ...user }; isFormVisible.value = true; };
const openDeleteModal = (user) => { selectedUser.value = user; isDeleteModalVisible.value = true; };
const closeForm = () => { isFormVisible.value = false; selectedUser.value = null; };
const closeDeleteModal = () => { isDeleteModalVisible.value = false; selectedUser.value = null; };
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Oswald:wght@400;500;600&family=Roboto:wght@400;500;700&display=swap');

:root {
  --color-white: #ffffff;
  --color-black: #111111;
  --color-gray-text: #555555;
  --color-border: #eeeeee;
  --color-light-bg: #f9f9f9;
  --color-danger: #d90429;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background-image: url('bg.jpg'); 
  background-color: #000000; 
  background-size: cover;
  background-position: center;
  background-attachment: fixed; 
  
  font-family: 'Roboto', sans-serif; 
  color: var(--color-white); 
}

.management-page {
  width: 100%;
  max-width: 1100px;
  margin: 0 auto;
  padding: 2.5rem 2rem;
  background-color: transparent;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  text-shadow: 0 1px 3px rgba(0,0,0,0.4); 
}

.page-header h1 {
  color: var(--color-white);
  font-family: 'Oswald', sans-serif;
  font-size: 2.75rem; 
  font-weight: 600;
  text-transform: uppercase;
}

.btn {
  padding: 0.75rem 1.25rem;
  border: 1px solid var(--color-black);
  border-radius: 8px;
  font-size: 0.95rem;
  font-weight: 500;
  font-family: 'Roboto', sans-serif;
  cursor: pointer;
  transition: all 0.2s ease;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-primary {
  background-color: var(--color-black);
  color: var(--color-white);
  border-color: var(--color-black);
  text-transform: uppercase;
  font-weight: 700;
}
.btn-primary:hover {
  background-color: #333;
  border-color: #333;
}

.btn-danger {
  background-color: var(--color-danger);
  color: white;
  border-color: var(--color-danger);
}
.btn-danger:hover {
  background-color: #b02a28;
  border-color: #b02a28;
}
.btn-secondary {
  background-color: var(--color-white);
  color: var(--color-black);
  border-color: var(--color-border);
}
.btn-secondary:hover {
  background-color: var(--color-light-bg);
}
.btn-icon {
  background: transparent;
  color: var(--color-gray-text);
  border: none;
  border-radius: 50%;
  width: 36px;
  height: 36px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s ease;
}
.btn-icon:hover {
  background: var(--color-light-bg);
  color: var(--color-black);
}
.btn-icon-danger {
  color: var(--color-danger);
}
.btn-icon-danger:hover {
  background: rgba(217, 4, 41, 0.05);
}

.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.7); 
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background-color: var(--color-white); 
  color: var(--color-black); 
  padding: 2rem;
  border-radius: 12px;
  border: 1px solid var(--color-border);
  width: 100%;
  max-width: 500px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  border-bottom: 1px solid var(--color-border); 
  padding-bottom: 1rem;
}

.modal-header h2 {
  color: var(--color-black);
  font-family: 'Oswald', sans-serif; 
  font-weight: 500;
  text-transform: uppercase; 
  font-size: 1.5rem;
  margin: 0;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 2rem;
}

.form-group {
  margin-bottom: 1.25rem;
}
label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: var(--color-gray-text);
  font-size: 0.9rem;
}

input[type="text"],
input[type="email"],
input[type="number"],
select {
  width: 100%;
  padding: 0.75rem 1rem;
  background-color: var(--color-white);
  border: 1px solid #ccc; 
  border-radius: 8px;
  color: var(--color-black);
  font-size: 1rem;
  font-family: 'Roboto', sans-serif; 
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

input::placeholder {
  color: #aaa;
}

input:focus, select:focus {
  outline: none;
  border-color: var(--color-black); 
  box-shadow: 0 0 0 3px rgba(0, 0, 0, 0.1);
}
</style>