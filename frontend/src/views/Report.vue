<template>
  <div class="report">
    <section class="report-header glass">
      <div>
        <a-typography-title :heading="2" class="title">运营报告</a-typography-title>
        <p class="subtitle">汇总关键指标，帮助你快速定位增长机会与风险点。</p>
      </div>
      <a-tag color="arcoblue" size="small">2026 / Q1</a-tag>
    </section>

    <section class="metrics-grid">
      <a-card v-for="metric in metrics" :key="metric.title" :bordered="false" class="metric-card glass">
        <div class="metric-top">
          <div class="metric-icon" :style="{ backgroundColor: metric.bg }">
            <component :is="metric.icon" :style="{ color: metric.color }" />
          </div>
          <a-tag size="small" :color="metric.tagColor">{{ metric.tag }}</a-tag>
        </div>
        <div class="metric-body">
          <span class="metric-label">{{ metric.title }}</span>
          <div class="metric-value">
            <a-statistic :value="metric.value" :precision="metric.precision" animation />
            <span v-if="metric.suffix" class="metric-suffix">{{ metric.suffix }}</span>
          </div>
        </div>
      </a-card>
    </section>

    <section class="report-content">
      <div class="summary-card glass">
        <div class="section-header">
          <h3>关键结论</h3>
          <a-tag color="green" size="small">稳定</a-tag>
        </div>
        <ul class="summary-list">
          <li>活跃用户保持稳定增长，环比提升 12%。</li>
          <li>核心业务请求成功率保持在 99.2% 以上。</li>
          <li>新增用户集中在移动端入口，转化率提升明显。</li>
        </ul>
      </div>

      <div class="trend-card glass">
        <div class="section-header">
          <h3>趋势概览</h3>
          <a-radio-group type="button" size="small" default-value="季度">
            <a-radio value="季度">季度</a-radio>
          </a-radio-group>
        </div>
        <div class="trend-container">
          <div class="trend-bars">
            <div v-for="(height, index) in trendBars" :key="index" class="trend-bar" :style="{ height: `${height}%` }"></div>
          </div>
          <div class="trend-timeline">
            <span v-for="label in timeline" :key="label">{{ label }}</span>
          </div>
        </div>
      </div>
    </section>

    <section class="report-footer glass">
      <div>
        <h3>下一步建议</h3>
        <p>建议在高活跃时段加强容量保障，并持续优化首页转化路径。</p>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { IconArrowRise, IconUserGroup, IconSafe } from '@arco-design/web-vue/es/icon'

const metrics = [
  {
    title: '新增用户',
    value: 2140,
    precision: 0,
    icon: IconUserGroup,
    color: '#6366f1',
    bg: '#eef2ff',
    tag: '+8.4%',
    tagColor: 'green'
  },
  {
    title: '转化率',
    value: 24.6,
    precision: 1,
    suffix: '%',
    icon: IconArrowRise,
    color: '#0ea5e9',
    bg: '#e0f2fe',
    tag: '+3.1%',
    tagColor: 'arcoblue'
  },
  {
    title: '稳定性',
    value: 99.2,
    precision: 1,
    suffix: '%',
    icon: IconSafe,
    color: '#10b981',
    bg: '#ecfdf3',
    tag: 'Healthy',
    tagColor: 'cyan'
  }
]

const trendBars = [62, 48, 72, 55, 80, 66, 74, 58, 90, 64, 78, 70]

const timeline = [
  '2026-01-01 00:00:00',
  '2026-02-01 00:00:00',
  '2026-03-01 00:00:00',
  '2026-03-31 00:00:00'
]
</script>

<style scoped>
.report {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.report-header {
  padding: 24px;
  border-radius: 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.title {
  margin: 0 0 8px;
}

.subtitle {
  margin: 0;
  color: var(--text-muted);
}

.metrics-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}

.metric-card {
  padding: 20px;
  border-radius: 20px;
}

.metric-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.metric-icon {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.metric-label {
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.4px;
  color: var(--text-muted);
  font-weight: 600;
}

.metric-value {
  display: flex;
  align-items: baseline;
  gap: 6px;
}

:deep(.arco-statistic-value) {
  font-size: 28px;
  font-weight: 700;
  color: var(--text-strong);
}

.metric-suffix {
  color: var(--text-muted);
  font-weight: 600;
}

.report-content {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 20px;
}

.summary-card,
.trend-card {
  padding: 24px;
  border-radius: 24px;
}

.trend-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.section-header h3 {
  margin: 0;
}

.summary-list {
  margin: 0;
  padding-left: 18px;
  color: var(--text-muted);
  line-height: 1.7;
}

.trend-bars {
  height: 200px;
  display: flex;
  align-items: flex-end;
  gap: 10px;
}

.trend-timeline {
  display: flex;
  justify-content: space-between;
  padding: 8px 4px 0;
  border-top: 1px solid rgba(148, 163, 184, 0.1);
}

.trend-timeline span {
  font-size: 10px;
  color: var(--text-muted);
  font-weight: 500;
  white-space: nowrap;
  transform: scale(0.85);
  transform-origin: left center;
}

.trend-bar {
  flex: 1;
  background: linear-gradient(180deg, #6366f1 0%, #a855f7 100%);
  border-radius: 8px 8px 4px 4px;
  opacity: 0.85;
  transition: all 0.25s ease;
}

.trend-bar:hover {
  opacity: 1;
  transform: scaleY(1.04);
}

.report-footer {
  padding: 24px;
  border-radius: 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.report-footer h3 {
  margin: 0 0 8px;
}

.report-footer p {
  margin: 0;
  color: var(--text-muted);
}

@media (max-width: 1024px) {
  .report-content {
    grid-template-columns: 1fr;
  }
  .report-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  .report-footer {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
