<template>
  <div class="container py-5">
    <h1 class="text-center mb-4">Моя коллекция книг</h1>

    <div class="row mb-4">
      <div class="col-lg-8 mx-auto">
        <form @submit.prevent="addBook" class="card p-3 shadow-sm">
          <div class="mb-3">
            <label class="form-label">Название</label>
            <input
              v-model="newBook.title"
              type="text"
              class="form-control"
              placeholder="Введите название"
              required
            />
          </div>

          <div class="mb-3">
            <label class="form-label">Описание</label>
            <textarea
              v-model="newBook.description"
              class="form-control"
              placeholder="Введите описание"
              rows="3"
              required
            ></textarea>
          </div>

          <div class="mb-3">
            <label class="form-label">Ссылка на фото</label>
            <input
              v-model="newBook.image"
              type="url"
              class="form-control"
              placeholder="https://..."
              required
            />
          </div>

          <button class="btn btn-primary" type="submit">Добавить</button>
        </form>
      </div>
    </div>

    <div class="row mb-4">
      <div class="col-lg-4 mx-auto">
        <label class="form-label">Сортировка</label>
        <select v-model="sortOrder" class="form-select">
          <option value="asc">По алфавиту (А-Я)</option>
          <option value="desc">По алфавиту (Я-А)</option>
        </select>
      </div>
    </div>

    <div class="row">
      <div
        v-for="book in sortedBooks"
        :key="book.id"
        class="col-md-6 col-lg-4 mb-4"
      >
        <div class="card h-100 shadow-sm">
          <img
            :src="book.image"
            class="card-img-top"
            alt="Обложка книги"
            style="height: 250px; object-fit: cover;"
          />
          <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ book.title }}</h5>
            <p class="card-text">{{ book.description }}</p>
            <button
              @click="removeBook(book.id)"
              class="btn btn-danger mt-auto"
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
import { ref, computed } from 'vue'

const books = ref([
  {
    id: 1,
    title: 'Гарри Поттер',
    description: 'Фэнтези-роман о юном волшебнике.',
    image: 'https://images.unsplash.com/photo-1544947950-fa07a98d237f?q=80&w=1200&auto=format&fit=crop'
  },
  {
    id: 2,
    title: 'Мастер и Маргарита',
    description: 'Знаменитый роман Михаила Булгакова.',
    image: 'https://images.unsplash.com/photo-1512820790803-83ca734da794?q=80&w=1200&auto=format&fit=crop'
  }
])

const newBook = ref({
  title: '',
  description: '',
  image: ''
})

const sortOrder = ref('asc')

const addBook = () => {
  books.value.push({
    id: Date.now(),
    title: newBook.value.title,
    description: newBook.value.description,
    image: newBook.value.image
  })

  newBook.value = {
    title: '',
    description: '',
    image: ''
  }
}

const removeBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

const sortedBooks = computed(() => {
  return [...books.value].sort((a, b) => {
    if (sortOrder.value === 'asc') {
      return a.title.localeCompare(b.title, 'ru')
    }
    return b.title.localeCompare(a.title, 'ru')
  })
})
</script>