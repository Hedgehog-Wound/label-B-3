<template>
  <div class="workspace">
    <section class="workspace-header glass">
      <div>
        <a-typography-title :heading="2" class="title">工作区</a-typography-title>
        <p class="subtitle">管理你的项目与资源状态，快速进入关键模块。</p>
      </div>

    </section>

    <section class="workspace-grid">
      <a-card v-for="item in cards" :key="item.title" :bordered="false" class="workspace-card glass">
        <div class="card-top">
          <div class="card-icon" :style="{ backgroundColor: item.bg }">
            <component :is="item.icon" :style="{ color: item.color }" />
          </div>
          <a-tag :color="item.tagColor" size="small">{{ item.tag }}</a-tag>
        </div>
        <h3 class="card-title">{{ item.title }}</h3>
        <p class="card-desc">{{ item.desc }}</p>
        <div class="card-footer">
          <span class="card-meta">更新于 {{ item.updatedAt }}</span>
        </div>
      </a-card>
    </section>

    <section class="workspace-panel glass">
      <div class="panel-text">
        <h3>工作流状态</h3>
        <p>当前共有 3 条自动化流程正在运行，建议优先查看性能告警与部署进度。</p>
      </div>
      <div class="panel-stats">
        <div class="panel-item">
          <span>运行中</span>
          <strong>3</strong>
        </div>
        <div class="panel-item">
          <span>待处理</span>
          <strong>5</strong>
        </div>
        <div class="panel-item">
          <span>已完成</span>
          <strong>18</strong>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { IconCloud, IconCalendar, IconApps, IconCommand } from '@arco-design/web-vue/es/icon'

const cards = [
  {
    title: '项目管理',
    desc: '统一查看全部服务与部署记录。',
    icon: IconApps,
    color: '#6366f1',
    bg: '#eef2ff',
    tag: 'Active',
    tagColor: 'green',
    updatedAt: '刚刚'
  },
  {
    title: '发布日历',
    desc: '把控上线节奏，减少风险窗口。',
    icon: IconCalendar,
    color: '#0ea5e9',
    bg: '#e0f2fe',
    tag: 'Planned',
    tagColor: 'arcoblue',
    updatedAt: '1 天前'
  },
  {
    title: '自动化流程',
    desc: '持续集成与环境检测状态一览。',
    icon: IconCommand,
    color: '#f59e0b',
    bg: '#fef3c7',
    tag: 'Monitoring',
    tagColor: 'orange',
    updatedAt: '3 小时前'
  },
  {
    title: '云资源池',
    desc: '实时掌握集群容量与成本趋势。',
    icon: IconCloud,
    color: '#10b981',
    bg: '#ecfdf3',
    tag: 'Stable',
    tagColor: 'cyan',
    updatedAt: '昨天'
  }
]
</script>

<style scoped>
.workspace {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.workspace-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  padding: 28px;
  border-radius: 24px;
}

.title {
  margin: 0 0 8px;
}

.subtitle {
  color: var(--text-muted);
  margin: 0;
}


.workspace-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}

.workspace-card {
  padding: 18px;
  border-radius: 20px;
}

.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.card-icon {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.card-title {
  margin: 0 0 8px;
  font-size: 18px;
  font-weight: 700;
}

.card-desc {
  margin: 0 0 16px;
  color: var(--text-muted);
  line-height: 1.5;
}

.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.card-meta {
  font-size: 12px;
  color: var(--text-muted);
}

.workspace-panel {
  padding: 28px;
  border-radius: 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
}

.panel-text h3 {
  margin: 0 0 8px;
  font-size: 18px;
}

.panel-text p {
  margin: 0;
  color: var(--text-muted);
}

.panel-stats {
  display: flex;
  gap: 16px;
}

.panel-item {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  padding: 12px 16px;
  background: rgba(15, 23, 42, 0.04);
  border-radius: 12px;
  min-width: 90px;
}

.panel-item strong {
  font-size: 20px;
  margin-top: 4px;
}

@media (max-width: 768px) {
  .workspace-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  .workspace-panel {
    flex-direction: column;
    align-items: flex-start;
  }
  .panel-stats {
    width: 100%;
    justify-content: space-between;
  }
}
</style>
