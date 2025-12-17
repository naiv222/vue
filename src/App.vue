<template>
  <div class="app">

    <!-- 상단 헤더 -->
    <header class="header">
      <div class="logo">LOGO</div>
      <input class="search" placeholder="검색어를 입력하세요" />
    </header>

    <!-- 네비게이션 바 -->
    <nav class="nav">
      <ul class="nav-menu">
        <li>홈</li>
        <li>베스트</li>
        <li>신상품</li>
      </ul>

      <button class="compare-btn" @click="compare">
        비교하기
      </button>
    </nav>

    <!-- 본문 -->
    <div class="content">

      <!-- 좌측 카테고리 -->
      <aside class="category">
        <ul>
          <li v-for="c in categories" :key="c">{{ c }}</li>
        </ul>
      </aside>

      <!-- 우측 상품 리스트 -->
<section class="products">
  <div
    class="product-box"
    v-for="p in products"
    :key="p.pcode"
  >
    <input
      type="checkbox"
      class="checkbox"
      :value="p.pcode"
      v-model="selected"
      :disabled="isDisabled(p.pcode)"
    />

    <!-- 이미지 -->
    <img
      :src="`http://localhost:8080/images/${p.imageFile}`"
      class="product-image"
      alt="상품 이미지"
    />

    <!-- 텍스트 -->
    <div class="product-name">{{ p.productName }}</div>

    <div class="product-price">
      {{ typeof p.minPrice === 'number'
          ? p.minPrice.toLocaleString()
          : '-' }}원
    </div>
  </div>
</section>



    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

/* 카테고리 */
const categories = ['기저귀', '분유', '이유식']

/* 상품 리스트 (DB 연동) */
const products = ref([])

/* 선택된 상품 */
const selected = ref([])


/* 상품 조회 API */
const fetchProducts = async () => {
  try {
    const res = await axios.get('http://localhost:8080/api/products')
    products.value = res.data
  } catch (e) {
    console.error('상품 조회 실패', e)
  }
}

/* 체크박스 제한 */
const isDisabled = (id) => {
  return selected.value.length >= 2 && !selected.value.includes(id)
}

/* 비교하기 */
const compare = () => {
  if (selected.value.length !== 2) {
    alert('상품 두 개를 선택해 주세요')
    return
  }
  console.log('비교 상품:', selected.value)
}

/* 최초 로딩 */
onMounted(fetchProducts)
</script>

<style scoped>
.app {
  font-family: Arial, sans-serif;
}

/* 헤더 */
.header {
  display: flex;
  align-items: center;
  padding: 12px 20px;
  border-bottom: 1px solid #ddd;
}
.logo {
  font-weight: bold;
  margin-right: 20px;
}
.search {
  flex: 1;
  padding: 6px;
}

/* 네비게이션 */
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  border-bottom: 1px solid #ccc;
}
.nav-menu {
  display: flex;
  gap: 20px;
  list-style: none;
  padding: 0;
}
.compare-btn {
  padding: 6px 14px;
  cursor: pointer;
}

/* 본문 */
.content {
  display: flex;
}

/* 카테고리 */
.category {
  width: 200px;
  border-right: 1px solid #ddd;
  padding: 10px;
}

/* 상품 리스트 */
.products {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 16px;
  padding: 16px;
  flex: 1;
}

.product-box {
  position: relative;
  border: 1px solid #ddd;
  padding: 12px;
}

.checkbox {
  position: absolute;
  top: 6px;
  left: 6px;
}

.product-image {
  width: 100%;
  height: 140px;
  object-fit: cover;
  margin-bottom: 8px;
}

</style>
