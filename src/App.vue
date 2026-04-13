<script setup>
const primaryNav = [
  { label: '工作台', icon: 'space_dashboard', active: true },
  { label: '产品路标', icon: 'timeline' },
  { label: '需求池', icon: 'assignment' },
  { label: '立项评审', icon: 'fact_check' },
  { label: '版本计划', icon: 'account_tree' },
  { label: '测试发布', icon: 'verified' },
]

const productTabs = ['总览', '市场管理', '需求管理', '开发管理', '生命周期']

const metricGroups = [
  { label: '候选需求', value: '38', hint: '待进入下一轮评审', trend: '+6' },
  { label: '激活项目', value: '12', hint: '跨团队协同进行中', trend: '+2' },
  { label: '里程碑延期', value: '03', hint: '需本周闭环', trend: '-1' },
  { label: '发布窗口', value: '09', hint: '未来 30 天', trend: '+4' },
]

const funnelRows = [
  { name: '概念筛选', owner: '产品委员会', count: 14, progress: 78, accent: 'var(--stage-1)' },
  { name: '业务论证', owner: '商业化负责人', count: 9, progress: 63, accent: 'var(--stage-2)' },
  { name: '方案开发', owner: 'PDT 团队', count: 11, progress: 86, accent: 'var(--stage-3)' },
  { name: '验证上市', owner: '交付与运营', count: 6, progress: 48, accent: 'var(--stage-4)' },
]

const taskRows = [
  {
    title: 'M6 智能协作看板升级',
    stage: '需求澄清',
    owner: '李静 / 产品',
    due: '04-18',
    status: '需评审',
    statusColor: 'orange-8',
    score: 'P1',
  },
  {
    title: '海外版权限域拆分',
    stage: '方案开发',
    owner: '陈皓 / 架构',
    due: '04-20',
    status: '开发中',
    statusColor: 'blue-7',
    score: 'P0',
  },
  {
    title: '销售线索到报价闭环',
    stage: '测试发布',
    owner: '周岚 / 交付',
    due: '04-25',
    status: '待发布',
    statusColor: 'teal-7',
    score: 'P1',
  },
  {
    title: '基础资料统一编码治理',
    stage: '业务论证',
    owner: '许航 / PMO',
    due: '04-28',
    status: '风险中',
    statusColor: 'red-7',
    score: 'P2',
  },
]

const reviewQueue = [
  { title: '需求评审会', subtitle: '确认范围、优先级与商业收益', badge: '今日 14:00' },
  { title: 'TR2 技术评审', subtitle: '架构拆解与资源排期同步', badge: '明日 10:30' },
  { title: '发布门禁检查', subtitle: '验证缺陷趋势与回滚预案', badge: '周五 16:30' },
]

const riskItems = [
  { title: '核心接口未冻结', level: '高', owner: '架构组', detail: '影响两个在途版本的联调节奏。' },
  { title: '海外合规文本待确认', level: '中', owner: '法务', detail: '若延后，M7 发布窗口将压缩 3 天。' },
  { title: '测试环境容量不足', level: '中', owner: '测试平台', detail: '高峰时段执行回归的队列已超过 6 小时。' },
]

const milestoneRows = [
  { name: '概念立项', date: '04-15', status: '已锁定' },
  { name: 'TR2 通过', date: '04-22', status: '准备中' },
  { name: 'Beta 发布', date: '04-29', status: '待校准' },
  { name: '正式上线', date: '05-10', status: '待确认' },
]

const backlogTags = ['客户洞察', '版本路标', '财务回报', '生态接口', '全球化']
</script>

<template>
  <q-layout view="hHh Lpr fFf" class="ipd-shell">
    <q-header class="app-header" bordered>
      <q-toolbar class="toolbar">
        <div class="brand-block">
          <div class="brand-mark">IPD</div>
          <div class="brand-copy">
            <div class="brand-title">集成产品开发</div>
            <div class="brand-subtitle">Zen-style delivery workspace</div>
          </div>
        </div>

        <q-tabs
          inline-label
          indicator-color="transparent"
          active-color="dark"
          class="product-tabs"
        >
          <q-tab
            v-for="tab in productTabs"
            :key="tab"
            :name="tab"
            :label="tab"
            no-caps
            class="tab-item"
          />
        </q-tabs>

        <div class="toolbar-actions">
          <q-input dense outlined rounded placeholder="搜索需求 / 项目 / 评审单" class="search-box">
            <template #prepend>
              <q-icon name="search" />
            </template>
          </q-input>
          <q-btn unelevated color="primary" icon="add_task" label="新建评审" />
          <q-avatar size="38px" color="blue-grey-1" text-color="blue-grey-9">JD</q-avatar>
        </div>
      </q-toolbar>
    </q-header>

    <q-drawer show-if-above :width="236" bordered class="left-rail">
      <div class="rail-section">
        <div class="rail-caption">模块导航</div>
        <q-list padding class="nav-list">
          <q-item
            v-for="item in primaryNav"
            :key="item.label"
            clickable
            :active="item.active"
            active-class="nav-active"
            class="nav-item"
          >
            <q-item-section avatar>
              <q-icon :name="item.icon" />
            </q-item-section>
            <q-item-section>{{ item.label }}</q-item-section>
          </q-item>
        </q-list>
      </div>

      <q-separator inset />

      <div class="rail-section">
        <div class="rail-caption">流程镜像</div>
        <div class="stage-sequence">
          <div class="stage-pill stage-1">M0 市场洞察</div>
          <div class="stage-pill stage-2">M1 需求分析</div>
          <div class="stage-pill stage-3">M2 方案开发</div>
          <div class="stage-pill stage-4">M3 验证发布</div>
        </div>
      </div>

      <q-separator inset />

      <div class="rail-section">
        <div class="rail-caption">最近聚焦</div>
        <div class="focus-chip-wrap">
          <q-chip
            v-for="tag in backlogTags"
            :key="tag"
            outline
            square
            color="grey-7"
            text-color="blue-grey-9"
            class="focus-chip"
          >
            {{ tag }}
          </q-chip>
        </div>
      </div>
    </q-drawer>

    <q-page-container>
      <q-page class="workspace">
        <section class="workspace-grid">
          <main class="main-column">
            <section class="overview-panel surface">
              <div class="overview-head">
                <div>
                  <div class="section-kicker">IPD 总览</div>
                  <h1>产品线正在从概念筛选切入到方案开发。</h1>
                  <p>当前焦点是锁定 P1 需求范围，控制技术评审节奏，并压缩测试发布前的等待时间。</p>
                </div>
                <div class="overview-actions">
                  <q-btn flat icon="sync" label="刷新数据" />
                  <q-btn unelevated color="dark" icon="event" label="查看节点评审" />
                </div>
              </div>

              <div class="metric-strip">
                <article v-for="metric in metricGroups" :key="metric.label" class="metric-item">
                  <div class="metric-label">{{ metric.label }}</div>
                  <div class="metric-value">{{ metric.value }}</div>
                  <div class="metric-foot">
                    <span>{{ metric.hint }}</span>
                    <strong>{{ metric.trend }}</strong>
                  </div>
                </article>
              </div>
            </section>

            <section class="dual-panel">
              <div class="surface panel-block">
                <div class="block-head">
                  <div>
                    <div class="section-kicker">阶段漏斗</div>
                    <h2>从需求池到发布门禁</h2>
                  </div>
                  <q-btn flat icon="tune" label="调整流程" />
                </div>

                <div class="funnel-list">
                  <article v-for="row in funnelRows" :key="row.name" class="funnel-row">
                    <div class="funnel-meta">
                      <div class="funnel-name">{{ row.name }}</div>
                      <div class="funnel-owner">{{ row.owner }}</div>
                    </div>
                    <div class="funnel-progress">
                      <div class="funnel-count">{{ row.count }} 项</div>
                      <q-linear-progress
                        rounded
                        size="10px"
                        :value="row.progress / 100"
                        track-color="blue-grey-1"
                        :style="{ color: row.accent }"
                      />
                    </div>
                    <div class="funnel-rate">{{ row.progress }}%</div>
                  </article>
                </div>
              </div>

              <div class="surface panel-block">
                <div class="block-head">
                  <div>
                    <div class="section-kicker">评审日历</div>
                    <h2>本周关键会议</h2>
                  </div>
                  <q-btn flat icon="calendar_month" label="完整日历" />
                </div>

                <div class="review-list">
                  <article v-for="review in reviewQueue" :key="review.title" class="review-row">
                    <div>
                      <div class="review-title">{{ review.title }}</div>
                      <div class="review-subtitle">{{ review.subtitle }}</div>
                    </div>
                    <q-badge color="blue-grey-1" text-color="blue-grey-9" class="review-badge">
                      {{ review.badge }}
                    </q-badge>
                  </article>
                </div>
              </div>
            </section>

            <section class="surface execution-panel">
              <div class="block-head">
                <div>
                  <div class="section-kicker">执行看板</div>
                  <h2>在途需求与版本任务</h2>
                </div>
                <div class="table-actions">
                  <q-chip square color="amber-1" text-color="amber-10">按优先级排序</q-chip>
                  <q-btn flat icon="download" label="导出清单" />
                </div>
              </div>

              <div class="task-table">
                <div class="task-head task-row">
                  <span>条目</span>
                  <span>阶段</span>
                  <span>负责人</span>
                  <span>截止</span>
                  <span>状态</span>
                  <span>优先级</span>
                </div>

                <div v-for="task in taskRows" :key="task.title" class="task-row task-body">
                  <span class="task-title">{{ task.title }}</span>
                  <span>{{ task.stage }}</span>
                  <span>{{ task.owner }}</span>
                  <span>{{ task.due }}</span>
                  <span>
                    <q-badge rounded :color="task.statusColor" class="status-badge">
                      {{ task.status }}
                    </q-badge>
                  </span>
                  <span class="priority-badge">{{ task.score }}</span>
                </div>
              </div>
            </section>
          </main>

          <aside class="side-column">
            <section class="surface side-panel">
              <div class="block-head compact">
                <div>
                  <div class="section-kicker">风险雷达</div>
                  <h2>需要本周闭环</h2>
                </div>
              </div>

              <div class="risk-list">
                <article v-for="risk in riskItems" :key="risk.title" class="risk-row">
                  <div class="risk-top">
                    <div class="risk-title">{{ risk.title }}</div>
                    <q-badge color="red-1" text-color="red-9">{{ risk.level }}</q-badge>
                  </div>
                  <div class="risk-owner">{{ risk.owner }}</div>
                  <p>{{ risk.detail }}</p>
                </article>
              </div>
            </section>

            <section class="surface side-panel">
              <div class="block-head compact">
                <div>
                  <div class="section-kicker">里程碑</div>
                  <h2>版本推进节点</h2>
                </div>
              </div>

              <div class="milestone-list">
                <article v-for="milestone in milestoneRows" :key="milestone.name" class="milestone-row">
                  <div class="milestone-date">{{ milestone.date }}</div>
                  <div class="milestone-body">
                    <div class="milestone-name">{{ milestone.name }}</div>
                    <div class="milestone-status">{{ milestone.status }}</div>
                  </div>
                </article>
              </div>
            </section>

            <section class="surface side-panel">
              <div class="block-head compact">
                <div>
                  <div class="section-kicker">发布健康度</div>
                  <h2>当前版本门禁</h2>
                </div>
              </div>

              <div class="health-grid">
                <div class="health-row">
                  <span>需求冻结率</span>
                  <strong>82%</strong>
                </div>
                <div class="health-row">
                  <span>测试通过率</span>
                  <strong>91%</strong>
                </div>
                <div class="health-row">
                  <span>缺陷清零率</span>
                  <strong>67%</strong>
                </div>
                <div class="health-row">
                  <span>回滚预案</span>
                  <strong>已准备</strong>
                </div>
              </div>
            </section>
          </aside>
        </section>
      </q-page>
    </q-page-container>
  </q-layout>
</template>
