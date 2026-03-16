<template>
  <div class="mb-1">
    <div class="d-flex align-items-center">
      <span class="me-2">Оценка:</span>
      <div class="rating-stars">
        <span 
          v-for="star in 5" 
          :key="star"
          @click="$emit('update-rating', star)"
          @mouseover="hoverRating = star"
          @mouseleave="hoverRating = null"
          class="star"
          :class="{
            'selected': star <= (hoverRating || rating),
            'selectable': !rating
          }"
        >
          ★
        </span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  productId: [Number, String],
  rating: Number
})

defineEmits(['update-rating'])

const hoverRating = ref(null)
</script>

<style scoped>
.rating-stars {
  display: inline-flex;
  gap: 4px;
}

.star {
  font-size: 1.5rem;
  cursor: pointer;
  color: #ddd;
  transition: color 0.2s;
}

.star.selected {
  color: #ffc107;
}

.star.selectable:hover {
  color: #ffc107;
}

.star.selectable:hover ~ .star {
  color: #ddd;
}
</style>