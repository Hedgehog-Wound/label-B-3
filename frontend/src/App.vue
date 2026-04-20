<template>
  <div class="app-shell">
    <header class="app-header glass">
      <div class="header-inner">
        <div class="brand">
          <div class="brand-mark"></div>
          <span class="brand-name">VibeCloud</span>
        </div>
        <a-menu mode="horizontal" :selected-keys="[currentPath]" class="nav-menu">
          <a-menu-item key="/">
            <router-link to="/">控制台</router-link>
          </a-menu-item>
          <a-menu-item key="/about">
            <router-link to="/about">资源中心</router-link>
          </a-menu-item>
        </a-menu>

      </div>
    </header>

    <main class="app-main">
      <router-view v-slot="{ Component }">
        <transition name="fade" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </main>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const currentPath = computed(() => route.path)
</script>

<style scoped>
.app-shell {
  min-height: 100vh;
}

.app-header {
  position: sticky;
  top: 0;
  z-index: 10;
  height: 72px;
  display: flex;
  align-items: center;
}

.header-inner {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
  display: flex;
  align-items: center;
  gap: 24px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand-mark {
  width: 32px;
  height: 32px;
  border-radius: 10px;
  background: linear-gradient(135deg, #6366f1 0%, #a855f7 100%);
  transform: rotate(20deg);
}

.brand-name {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: -0.5px;
}

.nav-menu {
  flex: 1;
  background: transparent;
  border: none;
}

:deep(.arco-menu-item) {
  font-weight: 600;
  color: #64748b;
}

:deep(.arco-menu-item.arco-menu-selected) {
  color: var(--primary);
}



.app-main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 36px 24px 72px;
}

@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }
  .header-inner {
    justify-content: space-between;
  }
}
</style>
