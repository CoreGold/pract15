<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Мои фильмы</h1>
    
    <!-- Форма добавления товара -->
    <ProductForm 
      :loading="loading"
      :submitted="submitted"
      @add-product="addProduct"
      @image-select="onImageSelect"
      @clear-image="clearImage"
      v-model:product="newProduct"
      ref="fileInput"
    />

    <!-- Панель сортировки -->
    <SortPanel 
      v-model:sortBy="sortBy"
      v-model:sortOrder="sortOrder"
      :hasRatings="hasRatings"
    />

    <!-- Список товаров -->
    <ProductList 
      :products="sortedProducts"
      @remove-product="removeProduct"
      @update-rating="updateRating"
    />
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'
import ProductForm from './components/ProductForm.vue'
import SortPanel from './components/SortPanel.vue'
import ProductList from './components/ProductList.vue'

// Состояние для нового товара
const newProduct = reactive({
  name: '',
  description: '',
  releaseDate: '',
  image: null,
  imageName: ''
})

// Список товаров
const products = ref([])
const loading = ref(false)
const submitted = ref(false)
const fileInput = ref(null)

// Параметры сортировки
const sortBy = ref('releaseDate')
const sortOrder = ref('desc')

// Выбор изображения
const onImageSelect = (event) => {
  const file = event.target.files[0]
  if (file) {
    if (!file.type.startsWith('image/')) {
      alert('Пожалуйста, выберите изображение')
      clearImage()
      return
    }
    
    newProduct.imageName = file.name
    const reader = new FileReader()
    reader.onload = (e) => {
      newProduct.image = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

// Очистка изображения
const clearImage = () => {
  newProduct.image = null
  newProduct.imageName = ''
  if (fileInput.value) {
    fileInput.value.value = ''
  }
}

// Проверка наличия товаров с оценками
const hasRatings = computed(() => {
  return products.value.some(p => p.rating !== null && p.rating !== undefined)
})

// Добавление товара
const addProduct = () => {
  submitted.value = true
  
  if (!newProduct.name || !newProduct.releaseDate) {
    return
  }
  
  loading.value = true
  
  setTimeout(() => {
    products.value.push({
      id: Date.now(),
      name: newProduct.name,
      description: newProduct.description,
      releaseDate: newProduct.releaseDate,
      rating: null,
      image: newProduct.image,
      createdAt: new Date()
    })
    
    // Очистка формы
    newProduct.name = ''
    newProduct.description = ''
    newProduct.releaseDate = ''
    clearImage()
    submitted.value = false
    loading.value = false
  }, 500)
}

// Обновление оценки товара
const updateRating = (productId, rating) => {
  const product = products.value.find(p => p.id === productId)
  if (product) {
    product.rating = rating
  }
}

// Удаление товара
const removeProduct = (id) => {
  if (confirm('Удалить этот товар из коллекции?')) {
    products.value = products.value.filter(product => product.id !== id)
  }
}

// Сортировка товаров
const sortedProducts = computed(() => {
  const sorted = [...products.value]
  
  if (sortBy.value === 'releaseDate') {
    sorted.sort((a, b) => {
      const dateA = new Date(a.releaseDate)
      const dateB = new Date(b.releaseDate)
      return sortOrder.value === 'asc' ? dateA - dateB : dateB - dateA
    })
  } else if (sortBy.value === 'rating') {
    sorted.sort((a, b) => {
      const ratingA = a.rating || 0
      const ratingB = b.rating || 0
      return sortOrder.value === 'asc' ? ratingA - ratingB : ratingB - ratingA
    })
  }
  
  return sorted
})
</script>