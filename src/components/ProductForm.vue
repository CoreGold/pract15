<template>
  <div class="row">
    <div class="col-md-8 offset-md-2">
      <form @submit.prevent="$emit('add-product')" class="mb-4 p-4 border rounded bg-light">
        <h4 class="mb-3">Добавить новую карточку</h4>
        
        <div class="mb-3">
          <label class="form-label">Название *</label>
          <input 
            v-model="product.name" 
            type="text" 
            class="form-control" 
            :class="{ 'is-invalid': submitted && !product.name }"
            placeholder="Введите название"
          >
          <div v-if="submitted && !product.name" class="invalid-feedback">
            Название обязательно
          </div>
        </div>
        
        <div class="mb-3">
          <label class="form-label">Описание</label>
          <textarea 
            v-model="product.description" 
            class="form-control" 
            rows="3"
            placeholder="Введите описание"
          ></textarea>
        </div>
        
        <div class="mb-3">
          <label class="form-label">Дата выхода *</label>
          <input 
            v-model="product.releaseDate" 
            type="date" 
            class="form-control" 
            :class="{ 'is-invalid': submitted && !product.releaseDate }"
          >
          <div v-if="submitted && !product.releaseDate" class="invalid-feedback">
            Дата выхода обязательна
          </div>
        </div>
        
        <div class="mb-3">
          <label class="form-label">Постер</label>
          <input 
            type="file" 
            class="form-control" 
            @change="$emit('image-select', $event)" 
            accept="image/*"
            ref="fileInput"
          >
          
          <div v-if="product.image" class="mt-2">
            <img 
              :src="product.image" 
              alt="Предпросмотр" 
              class="img-thumbnail" 
              style="max-height: 100px;"
            >
            <p class="text-success mt-1 small">
              Выбран файл: {{ product.imageName }}
            </p>
          </div>
        </div>
        
        <button type="submit" class="btn btn-primary" :disabled="loading">
          {{ loading ? 'Добавление...' : 'Добавить фильм' }}
        </button>
        <button v-if="product.image" type="button" @click="$emit('clear-image')" class="btn btn-outline-secondary ms-2">
          Очистить изображение
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
defineProps({
  product: Object,
  loading: Boolean,
  submitted: Boolean
})

defineEmits(['add-product', 'image-select', 'clear-image'])
</script>