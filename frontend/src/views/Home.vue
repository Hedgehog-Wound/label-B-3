<template>
  <div class="home">
    <section class="hero glass">
      <div class="hero-content">
        <a-typography-title :heading="1" class="hero-title">云端运营控制台</a-typography-title>
        <p class="hero-subtitle">以清晰的数据视角驱动业务决策，打造一致、可维护的前端体验。</p>
        <div class="hero-actions">
          <a-button type="primary" shape="round" @click="$router.push('/workspace')">进入工作区</a-button>
          <a-button type="outline" shape="round" @click="$router.push('/report')">查看报告</a-button>
        </div>
      </div>
      <div class="hero-panel">
        <div class="panel-card glass">
          <span class="panel-label">活跃项目</span>
          <span class="panel-value">24</span>
        </div>
        <div class="panel-card glass">
          <span class="panel-label">健康度</span>
          <span class="panel-value">98.2%</span>
        </div>
      </div>
    </section>

    <section class="stats-grid">
      <a-card v-for="stat in stats" :key="stat.title" :bordered="false" class="stat-card glass">
        <div class="stat-header">
          <div class="stat-icon" :style="{ backgroundColor: stat.bg }">
            <component :is="stat.icon" :style="{ color: stat.color }" />
          </div>
          <a-tag size="small" color="green">+12.5%</a-tag>
        </div>
        <div class="stat-body">
          <span class="stat-label">{{ stat.title }}</span>
          <div class="stat-value">
            <a-statistic :value="stat.value" :precision="stat.precision" animation />
            <span v-if="stat.suffix" class="stat-suffix">{{ stat.suffix }}</span>
          </div>
        </div>
      </a-card>
    </section>

    <section class="content-grid">
      <div class="chart-card glass">
        <div class="section-header">
          <h3 class="section-title">性能趋势</h3>
          <a-radio-group type="button" size="small" v-model="timeRange">
            <a-radio value="24h">24h</a-radio>
            <a-radio value="7d">7d</a-radio>
            <a-radio value="30d">30d</a-radio>
          </a-radio-group>
        </div>
        <div class="chart-container">
          <div class="chart-bars">
            <div v-for="(height, index) in bars" :key="index" class="bar" :style="{ height: `${height}%` }"></div>
          </div>
          <div class="chart-timeline">
            <span v-for="label in timeline" :key="label">{{ label }}</span>
          </div>
        </div>
      </div>

      <div class="activity-card glass">
        <div class="section-header">
          <h3 class="section-title">最近动态</h3>
        </div>
        <a-list :bordered="false">
          <a-list-item v-for="item in activities" :key="item.title">
            <a-list-item-meta :title="item.title" :description="item.desc">
              <template #avatar>
                <a-avatar :size="32" :style="{ backgroundColor: item.bg }">
                  <component :is="item.icon" :style="{ color: item.color }" />
                </a-avatar>
              </template>
            </a-list-item-meta>
          </a-list-item>
        </a-list>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { IconUser, IconEye, IconFire, IconCheckCircle, IconThunderbolt } from '@arco-design/web-vue/es/icon'

const stats = [
  { title: '活跃用户', value: 1280, precision: 0, icon: IconUser, color: '#6366f1', bg: '#eef2ff' },
  { title: '访问次数', value: 8848, precision: 0, icon: IconEye, color: '#0ea5e9', bg: '#e0f2fe' },
  { title: '活跃度', value: 98.5, precision: 1, suffix: '%', icon: IconFire, color: '#f59e0b', bg: '#fef3c7' },
]

const timeRange = ref('7d')

const formatDate = (date: Date) => {
  const y = date.getFullYear()
  const m = String(date.getMonth() + 1).padStart(2, '0')
  const d = String(date.getDate()).padStart(2, '0')
  const hh = String(date.getHours()).padStart(2, '0')
  const mm = String(date.getMinutes()).padStart(2, '0')
  const ss = String(date.getSeconds()).padStart(2, '0')
  return `${y}-${m}-${d} ${hh}:${mm}:${ss}`
}

const bars = computed(() => {
  // 模拟不同时间范围的数据变化
  if (timeRange.value === '24h') {
    return [40, 55, 35, 70, 60, 78, 48, 90, 64, 72, 50, 82]
  } else if (timeRange.value === '7d') {
    return [60, 78, 48, 90, 64, 72, 50, 82, 40, 55, 35, 70]
  } else {
    return [50, 82, 40, 55, 35, 70, 60, 78, 48, 90, 64, 72]
  }
})

const timeline = computed(() => {
  const now = new Date('2026-02-05T13:11:22') // 使用用户指定的时间基准
  
  if (timeRange.value === '24h') {
    // 过去 24 小时，每 4 小时一个点
    return [0, 4, 8, 12, 16, 20].map(h => {
      const d = new Date(now.getTime() - (20 - h) * 3600000)
      return formatDate(d)
    })
  } else if (timeRange.value === '7d') {
    // 过去 7 天
    return [6, 5, 4, 3, 2, 1, 0].reverse().map(day => {
      const d = new Date(now.getTime() - day * 86400000)
      return formatDate(d)
    })
  } else {
    // 过去 30 天，每 10 天一个点
    return [30, 20, 10, 0].reverse().map(day => {
      const d = new Date(now.getTime() - day * 86400000)
      return formatDate(d)
    })
  }
})

const activities = [
  { title: 'API 网关已更新', desc: '生产环境部署完成', icon: IconCheckCircle, color: '#10b981', bg: '#ecfdf3' },
  { title: '流量峰值刷新', desc: '过去 24 小时提升 18%', icon: IconThunderbolt, color: '#f97316', bg: '#fff7ed' },
  { title: '组件库升级完成', desc: 'Arco Design 版本已同步', icon: IconCheckCircle, color: '#6366f1', bg: '#eef2ff' },
]
</script>

<style scoped>
.home {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.hero {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
  padding: 32px;
  border-radius: var(--radius-lg);
}

.hero-title {
  font-size: 36px;
  font-weight: 800;
  margin-bottom: 12px;
}

.hero-subtitle {
  color: var(--text-muted);
  line-height: 1.6;
  margin-bottom: 24px;
}

.hero-actions {
  display: flex;
  gap: 12px;
}

.hero-panel {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.panel-card {
  padding: 20px;
  border-radius: 18px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.panel-label {
  color: var(--text-muted);
  font-size: 13px;
}

.panel-value {
  font-size: 28px;
  font-weight: 700;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
}

.stat-card {
  border-radius: 20px;
  padding: 6px;
}

.stat-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.stat-icon {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.stat-label {
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.4px;
  color: var(--text-muted);
  font-weight: 600;
}

.stat-value {
  display: flex;
  align-items: baseline;
  gap: 6px;
}

:deep(.arco-statistic-value) {
  font-size: 30px;
  font-weight: 700;
  color: var(--text-strong);
}

.stat-suffix {
  color: var(--text-muted);
  font-weight: 600;
}

.content-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
}

.chart-card,
.activity-card {
  padding: 24px;
  border-radius: 24px;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.section-title {
  margin: 0;
  font-size: 18px;
  font-weight: 700;
}

.chart-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.chart-bars {
  height: 220px;
  display: flex;
  align-items: flex-end;
  gap: 10px;
}

.chart-timeline {
  display: flex;
  justify-content: space-between;
  padding: 8px 4px 0;
  border-top: 1px solid rgba(148, 163, 184, 0.1);
}

.chart-timeline span {
  font-size: 10px;
  color: var(--text-muted);
  font-weight: 500;
  white-space: nowrap;
  transform: scale(0.85);
  transform-origin: left center;
}

.bar {
  flex: 1;
  background: linear-gradient(180deg, #6366f1 0%, #a855f7 100%);
  border-radius: 8px 8px 4px 4px;
  opacity: 0.85;
  transition: all 0.25s ease;
}

.bar:hover {
  opacity: 1;
  transform: scaleY(1.04);
}

@media (max-width: 1024px) {
  .hero {
    grid-template-columns: 1fr;
  }
  .content-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .hero-actions {
    flex-direction: column;
  }
}
</style>
