<template>
  <div class="row">
    <div v-if="products.length === 0" class="col-12 text-center py-5">
      <p class="text-muted">Карточек пока нет.</p>
    </div>
    
    <div 
      v-for="product in products" 
      :key="product.id" 
      class="col-md-4 mb-1"
    >
      <div class="card h-100">
        <div class="card-img-top bg-light text-center" style="height: 450px; overflow: hidden;">
          <img 
            v-if="product.image" 
            :src="product.image" 
            class="img-fluid" 
            :alt="product.name"
            style="width: 100%; height: 100%; object-fit: cover;"
          >
          <div v-else class="d-flex align-items-center justify-content-center h-100">
            <span class="text-muted">Нет изображения</span>
          </div>
        </div>
        
        <div class="card-body">
          <h5 class="card-title">{{ product.name }}</h5>
          <p class="card-text text-muted">{{ product.description || 'Нет описания' }}</p>
          
          <!-- Компонент выбора оценки -->
          <RatingStars 
            :productId="product.id"
            :rating="product.rating"
            @update-rating="$emit('update-rating', product.id, $event)"
          />
          
          <div class="mb-1">
            <div class="d-flex align-items-center mb-1">
              <span>Дата выхода:</span>
              <span class="ms-2">{{ formatDate(product.releaseDate) }}</span>
            </div>
            
            <div class="d-flex align-items-center text-muted small">
              <span>Добавлен: {{ formatDateTime(product.createdAt) }}</span>
            </div>
          </div>
          
          <div class="d-flex justify-content-end">
            <button 
              @click="$emit('remove-product', product.id)" 
              class="btn btn-sm btn-outline-danger"
            >
              Удалить
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import RatingStars from './RatingStars.vue'

defineProps({
  products: Array
})

defineEmits(['remove-product', 'update-rating'])

const formatDate = (dateString) => {
  if (!dateString) return 'Не указана'
  const date = new Date(dateString)
  return date.toLocaleDateString('ru-RU')
}

const formatDateTime = (date) => {
  return new Date(date).toLocaleString('ru-RU')
}
</script>