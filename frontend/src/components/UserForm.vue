<template>
  <div class="modal-backdrop" @click.self="$emit('close')">
    <div class="modal-content">
      <div class="modal-header">
        <h2>{{ formTitle }}</h2>
        <button @click="$emit('close')" class="btn-icon btn-icon-close">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
        </button>
      </div>
      <form @submit.prevent="submitForm">
        <div class="form-group">
          <label for="name">Full Name</label>
          <input id="name" type="text" v-model="formData.name" placeholder="e.g., Alice Johnson" required />
        </div>
        <div class="form-group">
          <label for="email">Email Address</label>
          <input id="email" type="email" v-model="formData.email" placeholder="e.g., alice@email.com" required />
        </div>
        <div class="form-group">
          <label for="age">Age</label>
          <input id="age" type="number" v-model.number="formData.age" placeholder="e.g., 25" />
        </div>
        <div class="modal-footer">
          <button type="button" @click="$emit('close')" class="btn btn-secondary">Cancel</button>
          <button type="submit" class="btn btn-primary">Save User</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
// --- SCRIPT AY HINDI NAGBAGO ---
import { ref, computed, watchEffect } from 'vue';
const props = defineProps({ userToEdit: { type: Object, default: null, }, });
const emit = defineEmits(['close', 'save']);
const defaultForm = () => ({ id: null, name: '', email: '', age: null, });
const formData = ref(defaultForm());
watchEffect(() => { if (props.userToEdit) { formData.value = { ...props.userToEdit }; } else { formData.value = defaultForm(); }});
const formTitle = computed(() => { return props.userToEdit ? 'Edit User' : 'Add New User'; });
const submitForm = () => { const dataToSave = { ...formData.value, age: formData.value.age || null }; emit('save', dataToSave); };
</script>

<style scoped>
.btn-icon-close {
  color: var(--color-gray-text);
}
.btn-icon-close:hover {
  background-color: var(--color-light-bg);
  color: var(--color-black);
}
</style>