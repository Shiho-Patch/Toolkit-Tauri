<template>
  <section class="dashboard-card inspection-report" v-loading="loading">
    <header class="inspection-main-head">
      <div class="inspection-head-title">
        <span class="inspection-head-icon" aria-hidden="true">
          <SmartIcon
            name="info"
            :size="18"
            color="var(--brand-violet)"
            :show-background="false"
            :show-decoration="false"
          />
        </span>
        <div class="inspection-head-text">
          <span class="inspection-kicker">Inspection Archive</span>
          <!-- <h2 class="inspection-title">检测档案柜</h2> -->
        </div>
      </div>
      <span class="inspection-count">
        <span>{{ items.length }}</span>
        <small>项</small>
      </span>
    </header>

    <div class="report-groups">
      <article
        v-for="(group, groupIndex) in reportGroups"
        :key="group.key"
        class="report-group-card"
        :style="getGroupVars(group, groupIndex)"
      >
        <header class="report-group-head">
          <span class="report-group-icon" aria-hidden="true">
            <SmartIcon
              :name="group.icon"
              :size="16"
              color="currentColor"
              :show-background="false"
              :show-decoration="false"
            />
          </span>
          <div class="report-group-titlebox">
            <span class="report-group-kicker">{{ group.kicker }}</span>
            <h3>{{ group.title }}</h3>
          </div>
          <span class="report-group-count">{{ group.items.length }}</span>
        </header>

        <div class="report-info-list">
          <div
            v-for="(item, rowIndex) in group.items"
            :key="item.key || item.label"
            class="report-info-item"
            :class="{ 'is-long-value': isLongValue(item.key) }"
            :style="{ '--enter-delay': `${(groupIndex * 5 + rowIndex) * 34}ms` }"
          >
            <span class="report-item-name">{{ item.label }}</span>
            <strong class="report-value" :title="item.currentValue">{{ item.currentValue }}</strong>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue';
import SmartIcon from '@/components/common/SmartIcon.vue';

const props = defineProps({
  loading: {
    type: Boolean,
    default: false,
  },
  items: {
    type: Array,
    default: () => [],
  },
});

const REPORT_GROUP_CONFIG = [
  {
    key: 'system',
    title: '系统概览',
    kicker: 'System',
    icon: 'system',
    accent: 'var(--color-primary)',
    fields: ['state', 'android_version', 'vndk_version', 'uptime', 'security_patch', 'vendor_security_patch', 'ab_slot'],
  },
  {
    key: 'build',
    title: '构建档案',
    kicker: 'Build',
    icon: 'terminal',
    accent: 'var(--brand-violet)',
    fields: ['build_date', 'build_incremental', 'build_type', 'build_tags', 'fingerprint', 'kernel_version', 'baseband_version'],
  },
  {
    key: 'hardware',
    title: '硬件画像',
    kicker: 'Hardware',
    icon: 'cpu',
    accent: 'var(--brand-teal)',
    fields: [
      'manufacturer',
      'product_model',
      'product_name',
      'cpu_codename',
      'cpu_arch',
      'hardware_platform',
      'board_id',
    ],
  },
  {
    key: 'runtime',
    title: '运行统计',
    kicker: 'Runtime',
    icon: 'monitor',
    accent: 'var(--color-success)',
    fields: ['display_density', 'cpu_abilist', 'soc_manufacturer', 'soc_model', 'system_count', 'user_count', 'total_count'],
  },
];

const LONG_VALUE_KEYS = new Set(['fingerprint', 'kernel_version', 'cpu_abilist', 'baseband_version']);

const reportGroups = computed(() => {
  const itemMap = props.items.reduce((acc, item) => {
    if (item?.key) acc[item.key] = item;
    return acc;
  }, {});

  const usedKeys = new Set();
  const groups = REPORT_GROUP_CONFIG.map((group) => {
    const groupItems = group.fields
      .map((key) => itemMap[key])
      .filter(Boolean);

    groupItems.forEach((item) => usedKeys.add(item.key));

    return {
      ...group,
      items: groupItems,
    };
  }).filter((group) => group.items.length > 0);

  const restItems = props.items.filter((item) => item?.key && !usedKeys.has(item.key));
  if (restItems.length) {
    groups.push({
      key: 'other',
      title: '其他信息',
      kicker: 'Other',
      icon: 'about',
      accent: 'var(--color-info)',
      items: restItems,
    });
  }

  return groups;
});

const isLongValue = (key) => LONG_VALUE_KEYS.has(key);

const getGroupVars = (group, index = 0) => ({
  '--report-group-accent': group.accent,
  '--enter-delay': `${index * 64}ms`,
});
</script>

<style lang="scss" scoped>
@use './shared.scss' as *;

.dashboard-card {
  @include overview-dashboard-card-shell;
  @include overview-panel-enter(60ms);
}

.inspection-report {
  @include overview-soft-text-palette;
  display: flex;
  flex-direction: column;
  gap: 16px;
  width: 100%;
  min-height: 0;
  flex-shrink: 0;
  padding: 20px;
  background:
    radial-gradient(circle at 100% 0%, rgba(168, 85, 247, 0.12), transparent 36%),
    radial-gradient(circle at 0% 0%, rgba(var(--color-primary-rgb), 0.09), transparent 32%),
    linear-gradient(180deg, var(--surface-elevated-strong), var(--surface-elevated));
}

.inspection-report::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, transparent 0 42%, color-mix(in srgb, var(--brand-violet) 8%, transparent) 42% 43%, transparent 43% 100%);
  opacity: 0.42;
  pointer-events: none;
}

.inspection-report > * {
  position: relative;
  z-index: 1;
}

.inspection-main-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

.inspection-head-title {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}

.inspection-head-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 38px;
  height: 38px;
  border-radius: 13px;
  background: linear-gradient(135deg, rgba(168, 85, 247, 0.18), rgba(168, 85, 247, 0.06));
  border: 1px solid rgba(168, 85, 247, 0.24);
  color: var(--overview-violet-text);
  box-shadow: inset 0 0 0 1px var(--border-strong), 0 10px 18px rgba(168, 85, 247, 0.12);
}

.inspection-head-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
  min-width: 0;
}

.inspection-kicker {
  color: var(--overview-text-body);
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

.inspection-title {
  margin: 0;
  color: var(--overview-text-strong);
  font-size: 17px;
  font-weight: 800;
  line-height: 1.2;
  letter-spacing: 0.02em;
}

.inspection-count {
  display: inline-flex;
  align-items: baseline;
  gap: 4px;
  padding: 5px 11px;
  border-radius: 999px;
  background: color-mix(in srgb, var(--brand-violet) 9%, transparent);
  border: 1px solid color-mix(in srgb, var(--brand-violet) 22%, transparent);
  color: var(--overview-violet-text);
  font-size: 14px;
  font-weight: 900;
  font-feature-settings: 'tnum' 1;
}

.inspection-count small {
  font-size: 10px;
  font-weight: 800;
  color: var(--overview-text-body);
  letter-spacing: 0.08em;
}

.report-groups {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
  min-height: 0;
  flex-shrink: 0;
  overflow: visible;
}

.report-group-card {
  @include overview-fine-border(0.34);
  position: relative;
  display: flex;
  flex-direction: column;
  min-width: 0;
  overflow: hidden;
  border: 1px solid color-mix(in srgb, var(--report-group-accent) 20%, var(--color-border));
  border-radius: 20px;
  background:
    radial-gradient(circle at 100% 0%, color-mix(in srgb, var(--report-group-accent) 15%, transparent), transparent 44%),
    linear-gradient(180deg, color-mix(in srgb, var(--surface-elevated-strong) 96%, transparent), var(--surface-elevated));
  transition: transform 0.22s ease, border-color 0.22s ease, box-shadow 0.22s ease;
  animation: overview-panel-enter 340ms ease-out both;
  animation-delay: var(--enter-delay, 0ms);

  @media (prefers-reduced-motion: reduce) {
    animation: none;
    transition: none;
  }
}

.report-group-card:hover {
  transform: translateY(-2px);
  border-color: color-mix(in srgb, var(--report-group-accent) 44%, var(--color-border));
  box-shadow: 0 18px 34px -24px color-mix(in srgb, var(--report-group-accent) 62%, transparent);
}

.report-group-head {
  display: flex;
  align-items: center;
  gap: 10px;
  min-height: 64px;
  padding: 14px 14px 12px;
  border-bottom: 1px solid color-mix(in srgb, var(--color-border) 48%, transparent);
}

.report-group-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 12px;
  background: color-mix(in srgb, var(--report-group-accent) 14%, transparent);
  color: var(--report-group-accent);
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--report-group-accent) 22%, transparent);
}

.report-group-titlebox {
  display: flex;
  flex: 1;
  min-width: 0;
  flex-direction: column;
  gap: 2px;
}

.report-group-kicker {
  color: var(--overview-text-subtle);
  font-size: 10px;
  font-weight: 900;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

.report-group-titlebox h3 {
  margin: 0;
  color: var(--overview-text-strong);
  font-size: 14px;
  font-weight: 900;
  line-height: 1.2;
}

.report-group-count {
  display: inline-grid;
  place-items: center;
  min-width: 28px;
  height: 28px;
  padding: 0 8px;
  border-radius: 999px;
  background: color-mix(in srgb, var(--report-group-accent) 10%, transparent);
  color: color-mix(in srgb, var(--report-group-accent) 78%, var(--overview-text-body) 22%);
  font-size: 12px;
  font-weight: 900;
  font-feature-settings: 'tnum' 1;
}

.report-info-list {
  display: grid;
  min-width: 0;
}

.report-info-item {
  position: relative;
  display: grid;
  grid-template-columns: minmax(82px, 0.34fr) minmax(0, 1fr);
  gap: 12px;
  align-items: center;
  min-height: 40px;
  padding: 9px 14px;
  border-bottom: 1px solid color-mix(in srgb, var(--color-border) 34%, transparent);
  transition: background 0.18s ease;
  animation: overview-panel-enter 280ms ease-out both;
  animation-delay: var(--enter-delay, 0ms);

  @media (prefers-reduced-motion: reduce) {
    animation: none;
    transition: none;
  }
}

.report-info-item::before {
  content: '';
  position: absolute;
  left: 0;
  top: 24%;
  bottom: 24%;
  width: 2px;
  border-radius: 0 2px 2px 0;
  background: linear-gradient(180deg, var(--report-group-accent), color-mix(in srgb, var(--report-group-accent) 50%, transparent));
  opacity: 0;
  transform: scaleY(0.6);
  transition: opacity 0.18s ease, transform 0.18s ease;
}

.report-info-item:nth-child(odd) {
  background: color-mix(in srgb, var(--surface-panel) 58%, transparent);
}

.report-info-item:hover {
  background: color-mix(in srgb, var(--report-group-accent) 6%, var(--surface-panel));
}

.report-info-item:hover::before {
  opacity: 1;
  transform: scaleY(1);
}

.report-info-item:last-child {
  border-bottom: 0;
}

.report-item-name {
  color: var(--overview-text-body);
  font-size: 12px;
  font-weight: 800;
}

.report-value {
  min-width: 0;
  overflow: hidden;
  color: var(--overview-text-strong);
  font-size: 13px;
  font-weight: 800;
  text-align: right;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-feature-settings: 'tnum' 1;
}

.report-info-item.is-long-value {
  align-items: start;
}

.report-info-item.is-long-value .report-value {
  display: -webkit-box;
  overflow: hidden;
  white-space: normal;
  word-break: break-all;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
}

.inspection-report:deep(.el-loading-mask) {
  border-radius: inherit;
  background-color: color-mix(in srgb, var(--surface-overlay) 74%, transparent);
}

@media (max-width: 1080px) {
  .report-groups {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .inspection-report {
    gap: 14px;
    padding: 14px;
  }

  .report-info-item {
    grid-template-columns: 1fr;
    gap: 5px;
  }

  .report-value {
    text-align: left;
  }
}
</style>
