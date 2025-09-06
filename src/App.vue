<script setup>
import { reactive, computed } from 'vue'
import FilterPanel from './components/FilterPanel.vue'
import ReviewsList from './components/ReviewsList.vue'

const reviews = reactive([
  { id: 1, author: 'Иван Иванов', text: 'Отличный сервис!', liked: true, rating: 5 },
  { id: 2, author: 'Мария Смирнова', text: 'Довольна качеством товара.', liked: false, rating: 4 },
  { id: 3, author: 'Дмитрий Кузнецов', text: 'Быстрая доставка.', liked: true, rating: 3 },
  { id: 4, author: 'Аноним', text: 'Такое себе', liked: false, rating: 2 },
])

const filterOptions = reactive([
  { value: 'all', label: 'Все', active: true },
  { value: 'liked', label: '❤️ Понравившиеся', active: false },
  { value: 'notLiked', label: '👎 Без лайка', active: false },
  { value: 'highRating', label: '⭐ 4 и выше', active: false },
])

const filter = computed(() => {
  return filterOptions.find((f) => f.active).value
})

const filteredReviews = computed(() => {
  if (filter.value === 'liked') return reviews.filter((r) => r.liked)
  if (filter.value === 'notLiked') return reviews.filter((r) => !r.liked)
  if (filter.value === 'highRating') return reviews.filter((r) => r.rating >= 4)
  return reviews
})

const toggleLike = (review) => {
  review.liked = !review.liked
}

const removeReview = (index) => {
  reviews.splice(index, 1)
}

const setFilter = (value) => {
  filterOptions.forEach((f) => {
    f.active = f.value === value
  })
}
</script>

<template>
  <div class="container reviews">
    <h1 class="reviews__title">Отзывы</h1>

    <FilterPanel :filter-options="filterOptions" @set-filter="setFilter" />
    <ReviewsList :reviews="filteredReviews" @toggle-like="toggleLike" @remove="removeReview" />
  </div>
</template>

<style scoped>
.container {
  max-width: 1200px;
  margin: 2rem auto;
  padding: 1rem;
  font-family: sans-serif;
}

.reviews__title {
  text-align: center;
  margin-bottom: 1rem;
}

.btn {
  border: none;
  cursor: pointer;
  border-radius: 4px;
}

.btn--filter {
  padding: 6px 12px;
  background: #eee;
  border-radius: 4px;
}

.btn--active {
  background-color: #333;
  color: #fff;
}

.review-tiles {
  display: flex;
  flex-wrap: wrap;
  list-style: none;
  gap: 1rem;
  padding: 0;
}

.review-tiles__item {
  flex-basis: calc(100% / 3 - 5rem);
  border: 1px solid #bebcbd;
  border-radius: 10px;
  padding: 1rem 2rem;
}

.reviews-tiles__item--empty {
  text-align: center;
  padding: 1rem;
  font-style: italic;
  color: #777;
}

@media screen and (max-width: 850px) {
  .review-tiles__item {
    flex-basis: calc(100% - 2rem);
  }
}

.review__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 1rem;
}

.review__text {
  color: #807d7e;
  margin-bottom: 1.5rem;
}

.review__author {
  font-weight: bold;
  margin-bottom: 0.3rem;
}

.review__rating {
  color: gold;
  font-size: 1.2rem;
}

.review__actions {
  display: flex;
  gap: 10px;
}

.btn--like,
.btn--delete {
  padding: 4px 10px;
}

.btn--like {
  background: #f9f9f9;
}

.btn--delete {
  background: #ffdddd;
}
</style>
