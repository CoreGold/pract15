<template>
  <div class="row mb-4">
    <div class="col-md-6 offset-md-3">
      <div class="card">
        <div class="card-body">
          <div class="d-flex justify-content-between align-items-center">
            <span class="fw-bold">Сортировать по:</span>
            <div class="btn-group" role="group">
              <button 
                @click="$emit('update:sortBy', 'releaseDate')" 
                class="btn" 
                :class="sortBy === 'releaseDate' ? 'btn-primary' : 'btn-outline-primary'"
              >
                Дате выхода
              </button>
              <button 
                @click="$emit('update:sortBy', 'rating')" 
                class="btn" 
                :class="sortBy === 'rating' ? 'btn-primary' : 'btn-outline-primary'"
                :disabled="!hasRatings"
              >
                Оценке
              </button>
            </div>
            
            <button 
              @click="$emit('update:sortOrder', sortOrder === 'asc' ? 'desc' : 'asc')" 
              class="btn btn-outline-secondary"
            >
              {{ sortOrder === 'asc' ? '↑' : '↓' }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  sortBy: String,
  sortOrder: String,
  hasRatings: Boolean
})

defineEmits(['update:sortBy', 'update:sortOrder'])
</script>