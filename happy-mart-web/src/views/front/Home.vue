<script setup>
/**
 * 首页组件
 * 包含 Banner 轮播、分类快捷入口、热门商品推荐三个区域
 * 套用 FrontLayout 布局，作为路由的默认首页
 */
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { getHotProducts } from '@/api/product'
import { getCategoryTree } from '@/api/category'
import StateBlock from '@/components/StateBlock.vue'   // 统一加载/空/错误状态展示

// 路由实例，用于页面跳转
const router = useRouter()

/**
 * 分类图标映射表
 * 将分类名称映射到 Element Plus 图标组件名
 * 所有图标已在 main.js 中全局注册
 */
const categoryIconMap = {
  '手机数码': 'Cellphone',    // Element Plus 图标名是 Cellphone 不是 Smartphone
  '电脑办公': 'Monitor',
  '家用电器': 'Refresh',
  '服装鞋帽': 'Tickets',
  '食品生鲜': 'Apple',
  '图书教育': 'Reading',
  '母婴玩具': 'Present',
  '运动户外': 'TrendCharts'
}

/**
 * Banner 轮播数据
 * 3 张促销横幅，使用 picsum.photos 占位图
 */
const banners = [
  { id: 1, image: 'https://picsum.photos/seed/homebanner1/1400/400', title: '618 年中大促', kicker: 'MID-YEAR SALE' },
  { id: 2, image: 'https://picsum.photos/seed/homebanner2/1400/400', title: '新品首发', kicker: 'NEW ARRIVALS' },
  { id: 3, image: 'https://picsum.photos/seed/homebanner3/1400/400', title: '品牌特卖', kicker: 'BRAND DEALS' }
]

/**
 * 分类列表
 * 从后端 API 获取全部分类，取前 8 个一级分类用于快捷入口展示
 */
const categoryList = ref([])

/**
 * 热门商品列表
 * 从后端 API 获取销量 Top 8 商品，用于热门推荐展示
 */
const hotProducts = ref([])

/**
 * 热门推荐区加载状态（仅用于展示骨架屏，数据请求逻辑未变）
 */
const hotLoading = ref(true)

/**
 * 热门推荐区加载失败标记（仅用于展示错误提示，可点击重试）
 */
const hotError = ref(false)

/**
 * 跳转到分类商品列表
 * @param {number} categoryId - 分类ID
 */
function goToCategory(categoryId) {
  router.push({ name: 'Products', query: { categoryId } })
}

/**
 * 跳转到商品详情页
 * @param {number} id - 商品ID
 */
function goToProduct(id) {
  router.push({ name: 'ProductDetail', params: { id } })
}

/**
 * 组件挂载时加载分类和热门商品数据
 */
onMounted(async () => {
  try {
    // 获取分类树，取前 8 个一级分类作为快捷入口
    const tree = await getCategoryTree()
    categoryList.value = tree.slice(0, 8)
  } catch (err) {
    console.error('加载分类数据失败:', err)
    categoryList.value = []
  }

  // 加载热门商品 Top 8（loading/error 仅用于展示，接口调用与参数保持原样）
  hotLoading.value = true
  hotError.value = false
  try {
    hotProducts.value = await getHotProducts()
  } catch (err) {
    console.error('加载热门商品失败:', err)
    hotProducts.value = []
    hotError.value = true
  } finally {
    hotLoading.value = false
  }
})

/**
 * 重新加载热门推荐（供 StateBlock 的 retry 事件调用）
 * 复用同一接口，不新增请求参数
 */
async function reloadHotProducts() {
  hotLoading.value = true
  hotError.value = false
  try {
    hotProducts.value = await getHotProducts()
  } catch (err) {
    console.error('重新加载热门商品失败:', err)
    hotProducts.value = []
    hotError.value = true
  } finally {
    hotLoading.value = false
  }
}
</script>

<template>
  <div class="home-page">
    <!-- ==================== Banner 轮播区域 ==================== -->
    <section class="banner-section hm-reveal">
      <el-carousel
        height="380px"
        indicator-position="outside"
        arrow="always"
        :interval="4000"
      >
        <el-carousel-item v-for="banner in banners" :key="banner.id">
          <div class="banner-item">
            <div class="hero-copy">
              <div class="hero-status">
                <span class="hero-status__dot"></span>
                <span>今日精选 · 限时好价</span>
              </div>
              <span class="hero-kicker">{{ banner.kicker }}</span>
              <h1>{{ banner.title }}</h1>
              <p>把日常所需，一次买齐。<br>手机数码到食品生鲜，热门好物安心选。</p>
              <router-link to="/products" class="hero-cta hm-sweep">
                去逛逛
                <span aria-hidden="true">→</span>
              </router-link>
            </div>
            <div v-if="hotProducts[banner.id - 1]" class="hero-visual">
              <div class="hero-image-wrap">
                <img
                  :src="hotProducts[banner.id - 1].image"
                  :alt="hotProducts[banner.id - 1].name"
                  class="hero-image"
                >
              </div>
              <div class="hero-price-tag">
                <span>热门爆款</span>
                <strong>¥{{ hotProducts[banner.id - 1].price.toFixed(2) }}</strong>
              </div>
            </div>
            <div v-else class="hero-placeholder">
              <span>众</span>
            </div>
          </div>
        </el-carousel-item>
      </el-carousel>
    </section>

    <!-- ==================== 分类快捷入口区域 ==================== -->
    <section class="category-section hm-reveal">
      <div class="hm-section-head">
        <h2 class="hm-section-title">分类快捷入口</h2>
        <router-link to="/products" class="hm-section-head__more">全部分类 →</router-link>
      </div>
      <div class="category-grid">
        <div
          v-for="(cat, index) in categoryList"
          :key="cat.id"
          class="category-item"
          :style="{ '--hm-stagger-index': index }"
          @click="goToCategory(cat.id)"
        >
          <div class="category-icon">
            <el-icon :size="22">
              <component :is="categoryIconMap[cat.name]" />
            </el-icon>
          </div>
          <span class="category-name">{{ cat.name }}</span>
        </div>
      </div>
    </section>

    <!-- ==================== 热门商品推荐区域 ==================== -->
    <section class="hot-section hm-reveal">
      <div class="hm-section-head">
        <h2 class="hm-section-title">热门推荐</h2>
        <router-link to="/products" class="hm-section-head__more">查看全部 →</router-link>
      </div>

      <!-- 加载中：骨架屏占位，避免布局跳动 -->
      <StateBlock
        v-if="hotLoading"
        type="loading"
        compact
        :rows="4"
        message="正在加载热门推荐…"
      />

      <!-- 加载失败：提示并可重试（复用同一接口） -->
      <StateBlock
        v-else-if="hotError"
        type="error"
        compact
        message="热门推荐加载失败"
        @retry="reloadHotProducts"
      />

      <!-- 无数据：空状态提示 -->
      <StateBlock
        v-else-if="hotProducts.length === 0"
        type="empty"
        compact
        message="暂无热门推荐"
        description="稍后再来看看"
      />

      <!-- 有数据：4 列商品卡片网格 -->
      <div v-else class="hm-product-grid hm-stagger">
        <div
          v-for="(product, index) in hotProducts"
          :key="product.id"
          class="hm-product-card"
          :style="{ '--hm-stagger-index': index }"
          @click="goToProduct(product.id)"
        >
          <div class="hm-product-card__thumb">
            <span class="hm-product-card__flag">热卖</span>
            <el-image
              :src="product.image"
              :alt="product.name"
              fit="cover"
            />
          </div>
          <div class="hm-product-card__info">
            <div class="hm-product-card__name" :title="product.name">{{ product.name }}</div>
            <div class="hm-product-card__price-row">
              <span class="hm-product-card__price">¥{{ product.price.toFixed(2) }}</span>
              <span class="hm-product-card__orig">¥{{ product.originalPrice.toFixed(2) }}</span>
            </div>
            <div class="hm-product-card__meta">
              <span class="meta-rating">★ {{ product.rating }}</span>
              <span>已售 {{ product.sales }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.home-page {
  min-width: 0;
}

/* ==================== 主视觉：深空夜蓝展示框 ==================== */
.banner-section {
  margin-bottom: var(--hm-space-4);
}
.banner-item {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  gap: var(--hm-space-10);
  padding: 40px 64px 44px;
  overflow: hidden;
  border-radius: 22px;
  background:
    radial-gradient(900px 380px at 88% 8%, rgba(37, 99, 235, 0.28), transparent 62%),
    radial-gradient(620px 300px at 4% 104%, rgba(56, 189, 248, 0.12), transparent 60%),
    linear-gradient(125deg, #0b1120 0%, #121c31 52%, #0d1526 100%);
  box-shadow: var(--hm-shadow-md);
  box-sizing: border-box;
}
/* 细网格纹理：给深底一点精密感 */
.banner-item::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.035) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.035) 1px, transparent 1px);
  background-size: 36px 36px;
  pointer-events: none;
}
.hero-copy {
  position: relative;
  z-index: 1;
  flex: 1.1;
  min-width: 0;
}
.hero-status {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin-bottom: var(--hm-space-4);
  padding: 5px 12px;
  border: 1px solid rgba(148, 163, 184, 0.28);
  border-radius: var(--hm-radius-pill);
  background: rgba(255, 255, 255, 0.06);
  color: #cbd5e1;
  font-size: 11px;
  letter-spacing: 1px;
}
.hero-status__dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #60a5fa;
}
.hero-kicker {
  display: block;
  margin-bottom: var(--hm-space-2);
  color: #60a5fa;
  font-size: 11px;
  font-weight: var(--hm-fw-bold);
  letter-spacing: 3px;
}
.hero-copy h1 {
  margin: 0;
  color: #ffffff;
  font-size: 44px;
  font-weight: 700;
  line-height: 1.18;
  letter-spacing: 1px;
}
.hero-copy p {
  margin: var(--hm-space-4) 0 0;
  color: #94a3b8;
  font-size: var(--hm-font-md);
  line-height: 1.9;
}
.hero-cta {
  display: inline-flex;
  align-items: center;
  gap: var(--hm-space-2);
  height: 44px;
  margin-top: var(--hm-space-6);
  padding: 0 26px;
  border-radius: var(--hm-radius-md);
  background: #ffffff;
  color: var(--hm-ink-900);
  font-size: var(--hm-font-md);
  font-weight: var(--hm-fw-bold);
  transition: all var(--hm-transition);
}
.hero-cta:hover {
  background: #e2e8f0;
  transform: translateY(-2px);
}

/* 主图展台：正放、无倾斜、细边 */
.hero-visual {
  position: relative;
  z-index: 1;
  flex: 1;
  height: 270px;
  min-width: 0;
}
.hero-image-wrap {
  position: absolute;
  top: 0;
  right: 24px;
  width: 270px;
  height: 270px;
  padding: 8px;
  border-radius: 26px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.14);
  backdrop-filter: blur(10px);
  box-shadow: 0 30px 60px -24px rgba(0, 0, 0, 0.7);
}
.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 19px;
}
.hero-price-tag {
  position: absolute;
  right: 0;
  bottom: -6px;
  min-width: 124px;
  padding: 10px 16px;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: var(--hm-radius-lg);
  background: rgba(15, 23, 42, 0.86);
  backdrop-filter: blur(12px);
  box-shadow: 0 18px 36px -18px rgba(0, 0, 0, 0.8);
}
.hero-price-tag span {
  display: block;
  color: #94a3b8;
  font-size: var(--hm-font-xs);
  letter-spacing: 0.5px;
}
.hero-price-tag strong {
  display: block;
  margin-top: 2px;
  color: #ffffff;
  font-size: var(--hm-font-lg);
  font-variant-numeric: tabular-nums;
}
.hero-placeholder {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}
.hero-placeholder span {
  display: grid;
  place-items: center;
  width: 170px;
  height: 170px;
  border-radius: 36px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: rgba(255, 255, 255, 0.06);
  color: #60a5fa;
  font-size: 64px;
  font-weight: 700;
}

/* 轮播控件 */
.banner-section :deep(.el-carousel__indicators) {
  margin-top: 16px;
}
.banner-section :deep(.el-carousel__button) {
  width: 18px;
  height: 4px;
  background: var(--hm-ink-300);
  opacity: 1;
  border-radius: 999px;
}
.banner-section :deep(.el-carousel__indicator.is-active .el-carousel__button) {
  width: 30px;
  background: var(--hm-ink-900);
}
.banner-section :deep(.el-carousel__arrow) {
  background: rgba(255, 255, 255, 0.92);
  border: 1px solid var(--hm-ink-200);
  color: var(--hm-ink-700);
  box-shadow: var(--hm-shadow-sm);
}
.banner-section :deep(.el-carousel__arrow:hover) {
  background: var(--hm-ink-900);
  border-color: var(--hm-ink-900);
  color: #fff;
}

/* ==================== 分类快捷入口 ==================== */
.category-section,
.hot-section {
  margin-bottom: var(--hm-space-8);
}
.category-grid {
  display: grid;
  grid-template-columns: repeat(8, minmax(0, 1fr));
  gap: var(--hm-space-3);
}
.category-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  min-height: 98px;
  padding: var(--hm-space-4) var(--hm-space-2);
  border: 1px solid var(--hm-ink-200);
  border-radius: var(--hm-radius-lg);
  background: var(--hm-bg-surface);
  cursor: pointer;
  transition: all var(--hm-transition);
}
.category-item:hover {
  border-color: var(--hm-accent-border);
  background: var(--hm-bg-surface);
  transform: translateY(-3px);
  box-shadow: var(--hm-shadow-md);
}
.category-icon {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border-radius: 13px;
  background: var(--hm-ink-050);
  color: var(--hm-ink-700);
  transition: all var(--hm-transition);
}
.category-item:hover .category-icon {
  background: var(--hm-accent);
  color: #fff;
}
.category-name {
  color: var(--hm-ink-700);
  font-size: var(--hm-font-sm);
  white-space: nowrap;
}

/* 评分：轻量文本星标，替代厚重 el-rate */
.meta-rating {
  color: var(--hm-ink-600);
  font-weight: var(--hm-fw-medium);
}

/* ==================== 响应式 ==================== */
@media (max-width: 1024px) {
  .banner-item {
    padding: 34px 44px 38px;
  }
  .hero-copy h1 {
    font-size: 36px;
  }
  .hero-image-wrap {
    right: 10px;
    width: 230px;
    height: 230px;
  }
  .hero-visual {
    height: 240px;
  }
  .category-grid {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

@media (max-width: 768px) {
  .banner-item {
    padding: 30px 28px 34px;
  }
  .hero-copy h1 {
    font-size: 30px;
  }
  .hero-copy p {
    font-size: var(--hm-font-base);
  }
  .hero-visual,
  .hero-placeholder {
    display: none;
  }
  .banner-section :deep(.el-carousel__arrow) {
    display: none;
  }
}

@media (max-width: 480px) {
  .banner-section :deep(.el-carousel__container) {
    height: 300px !important;
  }
  .banner-item {
    padding: 26px 22px 30px;
    border-radius: var(--hm-radius-xl);
  }
  .hero-copy h1 {
    font-size: 26px;
    letter-spacing: 0.5px;
  }
  .hero-copy p {
    font-size: var(--hm-font-sm);
  }
  .hero-cta {
    height: 40px;
    padding: 0 22px;
    font-size: var(--hm-font-base);
  }
  .category-grid {
    gap: var(--hm-space-2);
  }
  .category-item {
    min-height: 86px;
    padding: var(--hm-space-3) 2px;
  }
  .category-icon {
    width: 38px;
    height: 38px;
    border-radius: 11px;
  }
  .category-name {
    font-size: var(--hm-font-xs);
  }
}
</style>
