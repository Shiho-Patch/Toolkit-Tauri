<template>
  <section class="dashboard-card summary-panel" :class="{ 'is-offline': !isConnected }" v-loading="loading">
    <header class="summary-head">
      <div class="summary-head-title">
        <span class="summary-head-icon" aria-hidden="true">
          <SmartIcon
            name="device"
            :size="20"
            color="var(--color-primary)"
            :show-background="false"
            :show-decoration="false"
          />
        </span>
        <div class="summary-head-text">
          <span class="summary-kicker">Device Passport</span>
          <!-- <h2 class="summary-title">设备遥测档案</h2> -->
        </div>
        <span class="connection-pill" :class="connectionMeta.className">
          <i aria-hidden="true"></i>
          {{ connectionMeta.label }}
        </span>
      </div>
      <div class="summary-actions">
        <el-dropdown
          trigger="click"
          :disabled="!isConnected"
          @command="$emit('reboot', $event)"
        >
          <button
            class="summary-action-button"
            type="button"
            :disabled="!isConnected"
            :class="{ 'is-disabled': !isConnected }"
          >
            <SmartIcon name="reboot" :size="14" color="currentColor" :show-background="false" :show-decoration="false" />
            高级重启
            <SmartIcon name="chevron_down" :size="12" color="currentColor" :show-background="false" :show-decoration="false" />
          </button>
          <template #dropdown>
            <el-dropdown-menu>
              <el-dropdown-item
                v-for="opt in commandOptions"
                :key="opt.label"
                :command="opt"
              >
                <span class="summary-dropdown-item">
                  <SmartIcon :name="opt.icon" :color="opt.color" :size="14" :show-background="false" :show-decoration="false" />
                  <span>
                    <strong>{{ opt.label }}</strong>
                    <small v-if="opt.desc">{{ opt.desc }}</small>
                  </span>
                </span>
              </el-dropdown-item>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
        <button class="wireless-button" type="button" @click="$emit('wireless-adb')">
          <SmartIcon name="wifi" :size="14" color="currentColor" :show-background="false" :show-decoration="false" />
          无线调试
        </button>
      </div>
    </header>

    <div class="summary-resource-grid" aria-label="资源遥测">
      <article
        v-for="(metric, index) in resourceMetrics"
        :key="metric.label"
        class="summary-resource-card"
        :class="{ 'is-muted': !isConnected }"
        :style="getResourceMetricVars(metric, index)"
      >
        <div class="summary-resource-ring" aria-hidden="true">
          <span>{{ normalizedPercent(metric.percent) }}</span>
        </div>
        <div class="summary-resource-main">
          <div class="summary-resource-top">
            <span class="summary-resource-icon" aria-hidden="true">
              <SmartIcon
                :name="metric.icon"
                :color="metric.color"
                :size="16"
                :show-background="false"
                :show-decoration="false"
              />
            </span>
            <span class="summary-resource-label">{{ metric.label }}</span>
          </div>
          <div class="summary-resource-value">
            <strong>{{ normalizedPercent(metric.percent) }}</strong>
            <span class="summary-resource-unit">%</span>
          </div>
          <small class="summary-resource-meta">{{ metric.meta }}</small>
          <div
            class="summary-resource-track"
            role="progressbar"
            :aria-valuenow="normalizedPercent(metric.percent)"
            aria-valuemin="0"
            aria-valuemax="100"
          >
            <span class="summary-resource-track-fill"></span>
          </div>
        </div>
      </article>
    </div>

    <div class="base-info-strip" aria-label="设备基础信息">
      <div
        v-for="(item, index) in baseItems"
        :key="item.key || item.label"
        class="base-info-row"
        :style="{ '--enter-delay': `${index * 34}ms` }"
      >
        <span class="base-info-label">{{ item.label }}</span>
        <strong class="base-info-value" :title="item.value">{{ item.value }}</strong>
      </div>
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
  resourceMetrics: {
    type: Array,
    default: () => [],
  },
  baseItems: {
    type: Array,
    default: () => [],
  },
  commandOptions: {
    type: Array,
    default: () => [],
  },
  isConnected: {
    type: Boolean,
    default: false,
  },
});

defineEmits(['reboot', 'wireless-adb']);

const connectionMeta = computed(() => (
  props.isConnected
    ? { label: '在线', className: 'is-online' }
    : { label: '离线', className: 'is-offline' }
));

const normalizedPercent = (value) => Math.min(Math.max(Number(value) || 0, 0), 100);

const getResourceMetricVars = (metric, index = 0) => ({
  '--summary-resource-accent': metric.color,
  '--summary-resource-accent-soft': metric.accent,
  '--metric-percent': `${normalizedPercent(metric.percent)}%`,
  '--metric-angle': `${normalizedPercent(metric.percent) * 3.6}deg`,
  '--enter-delay': `${index * 54}ms`,
});
</script>

<style lang="scss" scoped>
@use './shared.scss' as *;

.dashboard-card {
  @include overview-dashboard-card-shell;
  @include overview-panel-enter;
}

.summary-panel {
  @include overview-soft-text-palette;
  display: flex;
  flex-direction: column;
  gap: 18px;
  min-width: 0;
  padding: 20px;
  background:
    radial-gradient(circle at 8% 0%, rgba(var(--color-primary-rgb), 0.18), transparent 34%),
    radial-gradient(circle at 92% 8%, rgba(var(--color-success-rgb), 0.13), transparent 36%),
    linear-gradient(135deg, color-mix(in srgb, var(--surface-elevated-strong) 92%, transparent), var(--surface-elevated));
}

.summary-panel::after {
  content: '';
  position: absolute;
  inset: 0;
  background:
    linear-gradient(90deg, color-mix(in srgb, var(--color-primary) 7%, transparent) 1px, transparent 1px),
    linear-gradient(180deg, color-mix(in srgb, var(--color-primary) 5%, transparent) 1px, transparent 1px);
  background-size: 46px 46px;
  mask-image: linear-gradient(180deg, rgba(0, 0, 0, 0.5), transparent 70%);
  opacity: 0.32;
  pointer-events: none;
}

.summary-panel > * {
  position: relative;
  z-index: 1;
}

.summary-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

.summary-head-title {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}

.summary-head-icon {
  @include overview-icon-box-elevated(
    40px,
    14px,
    linear-gradient(135deg, rgba(var(--color-primary-rgb), 0.2), rgba(var(--color-primary-rgb), 0.08)),
    var(--color-primary),
    (inset 0 0 0 1px var(--border-strong), 0 10px 22px rgba(var(--color-primary-rgb), 0.16))
  );
  position: relative;

  &::after {
    content: '';
    position: absolute;
    inset: -2px;
    border-radius: inherit;
    box-shadow: 0 0 0 0 rgba(var(--color-primary-rgb), 0.32);
    animation: overview-pulse-ring 2.6s ease-out infinite;
    pointer-events: none;

    @media (prefers-reduced-motion: reduce) {
      animation: none;
    }
  }
}

.summary-head-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
  min-width: 0;
}

.summary-kicker {
  color: var(--overview-text-body);
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

.summary-title {
  margin: 0;
  color: var(--overview-text-strong);
  font-size: 17px;
  font-weight: 800;
  line-height: 1.2;
  letter-spacing: 0.02em;
}

.connection-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 28px;
  padding: 0 10px;
  border-radius: 999px;
  border: 1px solid color-mix(in srgb, var(--connection-color, var(--color-success)) 26%, transparent);
  background: color-mix(in srgb, var(--connection-color, var(--color-success)) 10%, transparent);
  color: color-mix(in srgb, var(--connection-color, var(--color-success)) 84%, var(--overview-text-body) 16%);
  font-size: 12px;
  font-weight: 800;
}

.connection-pill i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: currentColor;
  box-shadow: 0 0 0 4px color-mix(in srgb, currentColor 15%, transparent);
}

.connection-pill.is-offline {
  --connection-color: var(--overview-text-subtle);
}

.connection-pill.is-online {
  --connection-color: var(--color-success);
}

.summary-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  flex-wrap: wrap;
  gap: 8px;
}

.summary-action-button,
.wireless-button {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  height: 36px;
  padding: 0 13px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 800;
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease, background 0.18s ease;
}

.summary-action-button {
  @include overview-focus-ring(var(--color-primary));
  border: 1px solid rgba(var(--color-primary-rgb), 0.24);
  background:
    linear-gradient(180deg, color-mix(in srgb, var(--color-primary) 12%, var(--surface-elevated-strong)), var(--surface-elevated));
  color: var(--overview-primary-text);
}

.summary-action-button:hover:not(.is-disabled) {
  transform: translateY(-1px);
  border-color: rgba(var(--color-primary-rgb), 0.4);
  box-shadow: 0 12px 22px rgba(var(--color-primary-rgb), 0.16);
}

.summary-action-button.is-disabled {
  cursor: not-allowed;
  opacity: 0.58;
}

.summary-dropdown-item {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  min-width: 154px;
}

.summary-dropdown-item span {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.summary-dropdown-item strong {
  font-size: 13px;
  font-weight: 800;
  line-height: 1.2;
}

.summary-dropdown-item small {
  color: var(--overview-text-subtle);
  font-size: 11px;
}

.wireless-button {
  @include overview-focus-ring(var(--color-success));
  border: 1px solid rgba(var(--color-success-rgb), 0.24);
  background:
    linear-gradient(180deg, color-mix(in srgb, var(--color-success) 12%, var(--surface-elevated-strong)), var(--surface-elevated));
  color: var(--overview-success-text);
}

.wireless-button:hover {
  transform: translateY(-1px);
  border-color: rgba(var(--color-success-rgb), 0.4);
  box-shadow: 0 12px 22px rgba(var(--color-success-rgb), 0.14);
}

.summary-resource-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
  min-width: 0;
}

.summary-resource-card {
  @include overview-fine-border(0.36);
  position: relative;
  display: grid;
  grid-template-columns: 72px minmax(0, 1fr);
  gap: 10px;
  min-width: 0;
  min-height: 132px;
  padding: 13px 14px;
  border: 1px solid color-mix(in srgb, var(--summary-resource-accent) 22%, var(--color-border));
  border-radius: 18px;
  background:
    radial-gradient(circle at top right, var(--summary-resource-accent-soft), transparent 56%),
    linear-gradient(180deg, color-mix(in srgb, var(--surface-elevated-strong) 96%, transparent), var(--surface-elevated));
  overflow: hidden;
  transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
  animation: overview-panel-enter 360ms ease-out both;
  animation-delay: var(--enter-delay, 0ms);

  @media (prefers-reduced-motion: reduce) {
    animation: none;
    transition: none;
  }
}

.summary-resource-card:hover {
  transform: translateY(-2px);
  border-color: color-mix(in srgb, var(--summary-resource-accent) 52%, var(--color-border));
  box-shadow: 0 18px 32px -20px color-mix(in srgb, var(--summary-resource-accent) 66%, transparent);
}

.summary-resource-card.is-muted {
  filter: saturate(0.72);
}

.summary-resource-ring {
  align-self: center;
  display: grid;
  place-items: center;
  width: 66px;
  height: 66px;
  border-radius: 50%;
  background:
    conic-gradient(var(--summary-resource-accent) var(--metric-angle), color-mix(in srgb, var(--summary-resource-accent) 13%, transparent) 0deg),
    color-mix(in srgb, var(--surface-panel) 76%, transparent);
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--summary-resource-accent) 22%, transparent);
}

.summary-resource-ring::before {
  content: '';
  position: absolute;
  width: 46px;
  height: 46px;
  border-radius: 50%;
  background: var(--surface-elevated-strong);
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--color-border) 54%, transparent);
}

.summary-resource-ring span {
  position: relative;
  z-index: 1;
  color: color-mix(in srgb, var(--summary-resource-accent) 82%, var(--overview-text-body) 18%);
  font-size: 15px;
  font-weight: 900;
  font-feature-settings: 'tnum' 1;
}

.summary-resource-main {
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-width: 0;
}

.summary-resource-top {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--overview-text-body);
  font-size: 12px;
  font-weight: 800;
}

.summary-resource-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border-radius: 9px;
  background: color-mix(in srgb, var(--summary-resource-accent) 16%, transparent);
  color: color-mix(in srgb, var(--summary-resource-accent) 82%, var(--overview-text-body) 18%);
}

.summary-resource-label {
  flex: 1;
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.summary-resource-value {
  display: inline-flex;
  align-items: baseline;
  gap: 2px;
  margin-top: 10px;
  color: var(--overview-text-strong);
  line-height: 1;
  font-feature-settings: 'tnum' 1;
}

.summary-resource-value strong {
  font-size: 24px;
  // font-weight: 900;
  letter-spacing: -0.03em;
}

.summary-resource-unit {
  font-size: 12px;
  // font-weight: 800;
  color: var(--overview-text-body);
}

.summary-resource-meta {
  display: block;
  min-height: 16px;
  margin-top: 5px;
  color: var(--overview-text-subtle);
  font-size: 11px;
  font-weight: 700;
  line-height: 1.45;
  letter-spacing: 0.01em;
  word-break: break-all;
}

.summary-resource-track {
  position: relative;
  width: 100%;
  height: 7px;
  margin-top: 12px;
  overflow: hidden;
  border-radius: 999px;
  background: color-mix(in srgb, var(--summary-resource-accent) 13%, rgba(148, 163, 184, 0.18));
}

.summary-resource-track-fill {
  position: relative;
  display: block;
  width: var(--metric-percent);
  height: 100%;
  border-radius: inherit;
  background:
    linear-gradient(120deg, transparent 30%, rgba(255, 255, 255, 0.45) 50%, transparent 70%) 0 0 / 220% 100% no-repeat,
    linear-gradient(90deg, var(--summary-resource-accent), color-mix(in srgb, var(--summary-resource-accent) 60%, white 40%));
  background-blend-mode: overlay, normal;
  animation: overview-progress-shimmer 2.4s linear infinite;
  transition: width 0.6s cubic-bezier(0.22, 1, 0.36, 1);

  @media (prefers-reduced-motion: reduce) {
    animation: none;
  }
}

.base-info-strip {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 9px;
  min-height: 0;
}

.base-info-row {
  position: relative;
  display: grid;
  gap: 5px;
  min-height: 64px;
  padding: 11px 12px;
  border-radius: 16px;
  background:
    linear-gradient(135deg, color-mix(in srgb, var(--color-primary) 5%, transparent), transparent 62%),
    color-mix(in srgb, var(--surface-panel) 82%, transparent);
  border: 1px solid color-mix(in srgb, var(--color-border) 62%, transparent);
  overflow: hidden;
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
  animation: overview-panel-enter 320ms ease-out both;
  animation-delay: var(--enter-delay, 0ms);

  @media (prefers-reduced-motion: reduce) {
    animation: none;
    transition: none;
  }
}

.base-info-row::before {
  content: '';
  position: absolute;
  left: 0;
  top: 18%;
  bottom: 18%;
  width: 2px;
  border-radius: 0 2px 2px 0;
  background: linear-gradient(180deg, var(--color-primary), color-mix(in srgb, var(--color-primary) 60%, transparent));
  opacity: 0.52;
  transition: opacity 0.2s ease, transform 0.2s ease;
  transform: scaleY(0.56);
  transform-origin: center;
}

.base-info-row:hover {
  transform: translateY(-1px);
  border-color: color-mix(in srgb, var(--color-primary) 32%, var(--color-border));
  box-shadow: 0 10px 22px -16px rgba(var(--color-primary-rgb), 0.32);
}

.base-info-row:hover::before {
  opacity: 1;
  transform: scaleY(1);
}

.base-info-label {
  color: var(--overview-text-body);
  font-size: 12px;
  font-weight: 700;
}

.base-info-value {
  min-width: 0;
  overflow: hidden;
  color: var(--overview-text-strong);
  font-size: 13px;
  font-weight: 800;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.summary-panel:deep(.el-loading-mask) {
  border-radius: inherit;
  background-color: color-mix(in srgb, var(--surface-overlay) 74%, transparent);
}

@media (max-width: 1080px) {
  .summary-resource-grid,
  .base-info-strip {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 768px) {
  .summary-panel {
    gap: 14px;
    padding: 14px;
  }

  .summary-head,
  .summary-actions {
    align-items: stretch;
  }

  .summary-actions {
    width: 100%;
  }

  .summary-action-button,
  .wireless-button {
    justify-content: center;
    flex: 1;
  }

  .summary-resource-grid,
  .base-info-strip {
    grid-template-columns: 1fr;
  }

  .summary-resource-card {
    min-height: 132px;
  }
}
</style>
