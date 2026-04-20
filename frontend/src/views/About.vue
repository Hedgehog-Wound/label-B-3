<template>
  <div class="about">
    <header class="page-header">
      <a-typography-title :heading="2">资源中心</a-typography-title>
      <p class="subtitle">聚合前端工程能力与交付标准，确保体验一致、视觉高级。</p>
    </header>

    <div class="grid">
      <section class="card glass">
        <div class="card-header">
          <IconCode />
          <h3>技术栈</h3>
        </div>
        <div class="tech-list">
          <div v-for="item in techStack" :key="item.label" class="tech-item">
            <span>{{ item.label }}</span>
            <a-tag :color="item.color" bordered>{{ item.value }}</a-tag>
          </div>
        </div>
      </section>

      <section class="card glass">
        <div class="card-header">
          <IconStar />
          <h3>设计原则</h3>
        </div>
        <div class="feature-list">
          <div v-for="item in features" :key="item.title" class="feature-item">
            <span class="dot" :style="{ background: item.color }"></span>
            <div>
              <div class="feature-title">{{ item.title }}</div>
              <div class="feature-desc">{{ item.desc }}</div>
            </div>
          </div>
        </div>
      </section>
    </div>

    <section class="highlight glass">
      <div class="highlight-text">
        <h3>交付规范</h3>
        <p>采用多阶段构建与统一资产输出策略，保证开发与部署体验一致。</p>
      </div>
      <div class="highlight-visual">
        <div class="orb"></div>
        <div class="orb small"></div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { IconCode, IconStar } from '@arco-design/web-vue/es/icon'

const techStack = [
  { label: '框架', value: 'Vue 3', color: 'green' },
  { label: '构建', value: 'Vite', color: 'blue' },
  { label: 'UI', value: 'Arco Design', color: 'arcoblue' },
  { label: '语言', value: 'TypeScript', color: 'orangered' },
  { label: '状态', value: 'Pinia', color: 'purple' },
  { label: '部署', value: 'Docker', color: 'cyan' },
]

const features = [
  { title: '视觉一致', desc: '统一的间距、色彩与组件风格，保证界面高级感。', color: '#6366f1' },
  { title: '组件驱动', desc: '模块化结构便于维护与扩展。', color: '#10b981' },
  { title: '动效细节', desc: '微交互与过渡增强操作反馈。', color: '#f59e0b' },
]
</script>

<style scoped>
.about {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.page-header {
  margin-bottom: 8px;
}

.subtitle {
  color: var(--text-muted);
  font-size: 16px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 24px;
}

.card {
  padding: 28px;
  border-radius: 20px;
}

.card-header {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 700;
  margin-bottom: 20px;
  color: var(--text-strong);
}

.tech-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
}

.tech-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 12px;
  background: rgba(15, 23, 42, 0.03);
  border-radius: 12px;
  font-size: 14px;
  font-weight: 600;
  color: var(--text-muted);
}

.feature-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.feature-item {
  display: flex;
  gap: 12px;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 999px;
  margin-top: 6px;
}

.feature-title {
  font-weight: 700;
  color: var(--text-strong);
}

.feature-desc {
  font-size: 14px;
  color: var(--text-muted);
  line-height: 1.5;
}

.highlight {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
  padding: 32px;
  border-radius: 24px;
  position: relative;
  overflow: hidden;
}

.highlight-text h3 {
  margin-top: 0;
  font-size: 22px;
  font-weight: 800;
}

.highlight-text p {
  color: var(--text-muted);
  line-height: 1.6;
  margin-bottom: 24px;
}

.highlight-visual {
  position: relative;
}

.orb {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  background: radial-gradient(circle, #c7d2fe, transparent 70%);
  position: absolute;
  top: 10px;
  right: 20px;
}

.orb.small {
  width: 90px;
  height: 90px;
  top: 90px;
  right: 90px;
  background: radial-gradient(circle, #fdba74, transparent 70%);
}

@media (max-width: 768px) {
  .highlight {
    grid-template-columns: 1fr;
  }
  .tech-list {
    grid-template-columns: 1fr;
  }
}
</style>
