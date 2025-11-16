<template>
  <div class="modal-backdrop" @click.self="$emit('cancel')">
    <div class="modal-content">
      <div class="modal-header">
        <h2>Confirm Deletion</h2>
      </div>
      <p>Are you sure you want to delete <strong>{{ itemName || 'this item' }}</strong>? This action cannot be undone.</p>
      <div class="modal-footer">
        <button type="button" @click="$emit('cancel')" class="btn btn-secondary">Cancel</button>
        <button type="button" @click="$emit('confirm')" class="btn btn-danger">Delete</button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  itemName: String,
});
defineEmits(['cancel', 'confirm']);
</script>

<style scoped>
p {
  color: var(--color-black); 
  line-height: 1.6;
  font-size: 1rem;
}
p strong {
  color: var(--color-danger);
  font-weight: 700;
}
</style>