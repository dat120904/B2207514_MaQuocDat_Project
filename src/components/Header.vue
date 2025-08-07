<template>
  <header class="navbar">
    <div class="logo">
      <img src="@/assets/logo.png" alt="Logo" />
      <span class="brand">sachweb<span class="red">.vn</span></span>
    </div>

    <nav class="nav-links">
      <a href="#">Trang chủ</a>
      <a href="#">Giới thiệu</a>
      <a href="#">Tin tức</a>
      <a href="#">Nạp số dư</a>
      <a href="#">Liên hệ</a>
    </nav>

    <div class="search-bar">
      <input type="text" placeholder="Nhập từ khóa" />
      <span class="search-icon">🔍</span>
    </div>

    <div class="auth-cart">
      <!-- <a href="#">Đăng nhập</a>
      <a href="#">Đăng ký</a>
      <button class="back-button">Trở lại</button>
      <span class="cart-icon">🛒</span> -->
    </div>
  </header>
</template>

<script>
export default {
  name: 'AppHeader'
}
</script>

<style scoped>
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.75rem 1.5rem;
  background-color: #fff;
  border-bottom: 1px solid #ddd;
  flex-wrap: wrap;
  font-size: 22px;

}

.logo {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 22px;
}

.logo img {
  width: 82px;
  height: 82px;
}

.brand {
  font-weight: bold;
  font-size: 1.2rem;
}

.brand .red {
  color: red;
}

.nav-links {
  display: flex;
  gap: 1rem;
}

.nav-links a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

.search-bar {
  display: flex;
  align-items: center;
  border: 1px solid #ccc;
  border-radius: 20px;
  padding: 0.25rem 0.5rem;
}

.search-bar input {
  border: none;
  outline: none;
  padding: 0.25rem 0.5rem;
}

.search-icon {
  margin-left: 0.5rem;
  color: #999;
}

.auth-cart {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.auth-cart a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

.back-button {
  background-color: #ff6b5c;
  color: white;
  border: none;
  padding: 0.3rem 0.75rem;
  border-radius: 20px;
  font-weight: bold;
  cursor: pointer;
}

.cart-icon {
  font-size: 1.25rem;
}
</style>
