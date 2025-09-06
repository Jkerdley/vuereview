<script setup>
defineProps({
  author: {
    type: String,
    required: true,
  },
  text: {
    type: String,
    required: true,
  },
  liked: {
    type: Boolean,
    default: false,
    required: true,
  },
  rating: {
    type: Number,
    required: true,
  },
})
</script>
<template>
  <div class="review">
    <div class="review__header">
      <p class="review__author">{{ author }}</p>
      <div class="review__rating">
        <span v-for="n in 5" :key="`star-${n}`" class="star">
          {{ n <= rating ? '★' : '☆' }}
        </span>
      </div>
    </div>
    <p class="review__text">"{{ text }}"</p>
    <div class="review__actions">
      <button @click="$emit('toggle-like', review)" class="btn btn--like">
        {{ liked ? '❤️' : '🤍' }}
      </button>
      <button @click="$emit('remove', index)" class="btn btn--delete">Удалить</button>
    </div>
  </div>
</template>
<style scoped>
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
