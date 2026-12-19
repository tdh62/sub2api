<template>
  <BaseDialog :show="true" :title="t('admin.accounts.quotaStats.title')" @close="emit('close')">
    <div class="space-y-4 text-sm text-gray-700 dark:text-dark-200" aria-live="polite">
      <div class="flex items-center gap-2">
        <label class="min-w-0 flex-1">
          <span class="sr-only">{{ t('admin.accounts.quotaStats.group') }}</span>
          <select v-model="group" class="input w-full">
            <option value="">{{ t('admin.accounts.allGroups') }}</option>
            <option value="ungrouped">{{ t('admin.accounts.ungroupedGroup') }}</option>
            <option v-for="item in groups" :key="item.id" :value="String(item.id)">{{ item.name }}</option>
          </select>
        </label>
        <button type="button" class="btn btn-secondary" :disabled="loading" @click="load">
          <Icon name="refresh" size="sm" :class="{ 'animate-spin': loading }" />
          {{ t('common.refresh') }}
        </button>
      </div>
      <p v-if="loading">{{ t('common.loading') }}</p>
      <p v-else-if="failed" class="text-red-500">{{ t('admin.accounts.quotaStats.failed') }}</p>
      <p v-else-if="!total">{{ t('admin.accounts.quotaStats.empty') }}</p>
      <template v-else>
        <p>{{ t('admin.accounts.quotaStats.total', { count: total }) }}</p>
        <section v-for="row in rows" :key="row.window" class="space-y-2 border-t border-gray-200 pt-3 dark:border-dark-700">
          <div class="flex items-center justify-between font-medium">
            <span>{{ t('admin.accounts.quotaStats.remaining', { window: row.window }) }}</span>
            <span class="tabular-nums">{{ row.known ? `${row.percent.toFixed(2)}%` : '—' }}</span>
          </div>
          <div class="h-2 overflow-hidden rounded-full bg-gray-100 dark:bg-dark-700">
            <div class="h-full bg-emerald-500" :style="{ width: `${row.percent}%` }"></div>
          </div>
          <div class="flex flex-wrap justify-between gap-1 text-xs">
            <span v-if="row.known">{{ t('admin.accounts.quotaStats.equivalent', { count: row.equivalent.toFixed(2) }) }}</span>
            <span>{{ t('admin.accounts.quotaStats.coverage', { known: row.known, missing: total - row.known }) }}</span>
          </div>
        </section>
        <p class="text-xs text-gray-500 dark:text-dark-400">
          {{ t('admin.accounts.quotaStats.note', { ratio: FIVE_HOUR_SHARE_OF_WEEK_PERCENT }) }}
        </p>
      </template>
    </div>
  </BaseDialog>
</template>

<script setup lang="ts">
import { onUnmounted, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { adminAPI } from '@/api/admin'
import BaseDialog from '@/components/common/BaseDialog.vue'
import Icon from '@/components/icons/Icon.vue'
import type { AdminGroup, CodexUsageSnapshot } from '@/types'

const FIVE_HOUR_SHARE_OF_WEEK_PERCENT = 16

const props = defineProps<{ groups: AdminGroup[]; initialGroup: string }>()
const emit = defineEmits<{ close: [] }>()
const { t } = useI18n()
const group = ref(props.initialGroup)
const loading = ref(false)
const failed = ref(false)
const total = ref(0)
const rows = ref<{ window: string; known: number; percent: number; equivalent: number }[]>([])
let request: AbortController | undefined

function remaining(snapshot: CodexUsageSnapshot | undefined, window: '5h' | '7d', now: number) {
  const used = snapshot?.[`codex_${window}_used_percent`]
  if (!snapshot || typeof used !== 'number' || !Number.isFinite(used)) return null

  // Match the usage cell: once a saved window resets, its old utilization no longer applies.
  let reset = Date.parse(snapshot[`codex_${window}_reset_at`] ?? '')
  const delay = snapshot[`codex_${window}_reset_after_seconds`]
  if (!Number.isFinite(reset) && delay && delay > 0) {
    reset = Date.parse(snapshot.codex_usage_updated_at ?? '') + delay * 1000
  }
  return reset <= now ? 100 : 100 - Math.max(0, Math.min(100, used))
}

async function load() {
  request?.abort()
  request = new AbortController()
  const { signal } = request
  loading.value = true
  failed.value = false
  const filters = { platform: 'openai', group: group.value, lite: '1', sort_by: 'id', sort_order: 'asc' as const }
  const seen = new Set<number>()
  const now = Date.now()
  const stats = (['5h', '7d'] as const).map(window => ({ window, known: 0, sum: 0 }))
  try {
    for (let page = 1; ; page++) {
      const data = await adminAPI.accounts.list(page, 100, filters, { signal })
      if (signal.aborted) return
      for (const account of data.items) {
        if (account.platform !== 'openai' || seen.has(account.id)) continue
        seen.add(account.id)
        const snapshot = account.extra ?? undefined
        const fiveHour = remaining(snapshot, '5h', now)
        const weekly = remaining(snapshot, '7d', now)
        const available = {
          '5h': fiveHour !== null && weekly !== null
            ? Math.min(fiveHour, weekly * 100 / FIVE_HOUR_SHARE_OF_WEEK_PERCENT)
            : fiveHour,
          '7d': weekly
        }
        for (const stat of stats) {
          const value = available[stat.window]
          if (value === null) continue
          stat.known++
          stat.sum += value
        }
      }
      if (page >= data.pages || !data.items.length) break
    }
    total.value = seen.size
    rows.value = stats.map(({ window, known, sum }) => ({
      window, known, percent: known ? sum / known : 0, equivalent: sum / 100
    }))
  } catch {
    if (!signal.aborted) failed.value = true
  } finally {
    if (!signal.aborted) loading.value = false
  }
}

watch(group, load, { immediate: true })
onUnmounted(() => request?.abort())
</script>
