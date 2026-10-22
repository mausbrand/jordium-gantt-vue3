<template>
  <div class="gantt-calendar-month-view">
    <div class="gantt-calendar-month-header">
      <div v-for="label in weekdayLabels" :key="label" class="gantt-calendar-month-weekday">
        {{ label }}
      </div>
    </div>

    <div
      ref="gridRef"
      class="gantt-calendar-month-grid"
      @mousedown="handleMouseDown"
      @mousemove="onCursorMove"
      @mouseleave="cursor.visible = false"
    >
      <div
        v-for="(week, weekIndex) in monthGrid"
        :key="weekIndex"
        class="gantt-calendar-month-week"
      >
        <div
          v-for="(day, dayIndex) in week"
          :key="dayIndex"
          class="gantt-calendar-month-day"
          :class="{
            'is-other-month': !day.isCurrentMonth,
            'is-weekend': day.isWeekend,
            'is-today': day.isToday,
            'is-drop-target': dragOverDate && isSameDay(dragOverDate, day.date),
          }"
          :data-week-index="weekIndex"
          :data-day-index="dayIndex"
        >
          <div class="gantt-calendar-month-day-number">{{ day.date.getDate() }}</div>
          <div class="gantt-calendar-month-tasks">
            <!-- PATCH (viur): Platz für die Balken der Woche, die liegen darüber (siehe unten) -->
            <div :style="{ height: `${weekLayouts[weekIndex].lanes * BAR_STEP}px` }" />
            <button
              v-if="weekLayouts[weekIndex].hidden[dayIndex] > 0"
              type="button"
              class="gantt-calendar-more-trigger"
              @click.stop="openMorePopover(day.date, $event)"
            >
              <!-- PATCH (viur): ohne festen chinesischen Text, die Zahl allein sagt genug -->
              +{{ weekLayouts[weekIndex].hidden[dayIndex] }}
            </button>
          </div>
        </div>
        <!-- PATCH (viur): ein Termin über mehrere Tage als ein Balken je Woche statt eines Chips je Tag -->
        <div
          v-for="bar in weekLayouts[weekIndex].bars"
          :key="bar.task.id"
          class="gantt-calendar-task-chip gantt-calendar-month-bar"
          :class="{
            'is-task-dragging': draggingTaskId === bar.task.id,
            'continues-before': bar.continuesBefore,
            'continues-after': bar.continuesAfter,
          }"
          :style="{
            left: `calc(${bar.from} * 100% / 7 + 1px)`,
            width: `calc(${bar.to - bar.from} * 100% / 7 - 2px)`,
            top: `${BAR_TOP + bar.lane * BAR_STEP}px`,
            backgroundColor: bar.task.barColor || 'var(--gantt-primary)',
            // PATCH (viur): linker Rand in accentColor, siehe Task.accentColor
            ...(bar.task.accentColor ? { borderLeft: `4px solid ${bar.task.accentColor}` } : {}),
          }"
          @mouseenter="onBarHover(bar.task, $event)"
          @mousemove="onBarHover(bar.task, $event)"
          @mouseleave="hoverBar = null"
          @mousedown="handleTaskMouseDown(bar.task, dateAtPointer(weekIndex, $event), $event)"
        >
          {{ bar.task.name }}
        </div>
        <!-- PATCH (viur): Schatten des aufgezogenen Zeitraums, wie die Vorschau der Timeline -->
        <div
          v-if="draftBars[weekIndex]"
          class="gantt-calendar-month-shadow"
          :style="{
            left: `calc(${draftBars[weekIndex]!.from} * 100% / 7 + 1px)`,
            width: `calc(${draftBars[weekIndex]!.to - draftBars[weekIndex]!.from} * 100% / 7 - 2px)`,
            top: `${BAR_TOP + weekLayouts[weekIndex].lanes * BAR_STEP}px`,
          }"
        />
      </div>

      <!-- PATCH (viur): beim Aufziehen zeigt der Schatten den Zeitraum, die Tagesfläche nur Abweisen/Prüfen -->
      <CalendarSelectionLayer
        :rect="selectionState === 'active' ? null : selectionRect"
        :state="selectionState"
      />
    </div>

    <CalendarMoreTasksPopover
      v-if="morePopover"
      :date="morePopover.date"
      :tasks="tasksForDay(morePopover.date)"
      :anchor="morePopover.anchor"
      @close="morePopover = null"
      @task-click="(task, event) => emit('task-click', task, event)"
    />

    <!-- PATCH (viur): Datum am Cursor, beim Aufziehen die ganze Spanne - wie das Badge der Timeline -->
    <Teleport to="body">
      <div
        v-if="showTimeCursor && cursor.visible && !hoverBar"
        class="jg-time-cursor-badge"
        :style="{ left: `${cursor.x + 14}px`, top: `${cursor.y + 18}px` }"
      >
        {{ cursorLabel }}
      </div>
      <!-- PATCH (viur): Tooltip eines Balkens, Name und die Zeilen aus Task.tooltipRows -->
      <div
        v-if="hoverBar && draggingTaskId === null && !selection.isDragging.value"
        class="gantt-calendar-month-tooltip"
        :style="{ left: `${hoverBar.x + 14}px`, top: `${hoverBar.y + 18}px` }"
      >
        <strong>{{ hoverBar.task.name }}</strong>
        <div v-for="row in hoverBar.task.tooltipRows ?? []" :key="row.label" class="gantt-calendar-month-tooltip-row">
          <span class="gantt-calendar-month-tooltip-label">{{ row.label }}</span>
          <span>{{ row.value }}</span>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import CalendarSelectionLayer from './CalendarSelectionLayer.vue'
import CalendarMoreTasksPopover from './CalendarMoreTasksPopover.vue'
import { useI18n } from '../../composables/useI18n'
import { useCalendarSelection } from '../../composables/useCalendarSelection'
import { useCalendarTaskDrag } from '../../composables/useCalendarTaskDrag'
import {
  generateMonthGrid,
  isSameDay,
  isTaskOnDate,
  snapToDayStart,
  formatTaskDateTime,
  parseTaskDateTime,
} from '../../utils/calendarTimeUtils'
import type {
  CalendarSelectionDraft,
  CalendarTaskMovePayload,
} from '../../models/types/CalendarTypes'
import type { Task } from '../../models/classes/Task'
import type { WorkCalendarException } from '../../models/types/ResourceUsageTypes'

interface Props {
  anchorDate: Date
  tasks?: Task[]
  resourceId?: string | number
  disabled?: boolean
  /** v1.14.1 工作日历例外，影响月视图日格的 isWeekend 展示（与 Timeline/ResourceUsageView 共享同一份配置） */
  workCalendarExceptions?: WorkCalendarException[]
  /** PATCH (viur): Datum unter dem Cursor als Badge zeigen */
  showTimeCursor?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  tasks: () => [],
  disabled: false,
  showTimeCursor: false,
})

const emit = defineEmits<{
  'selection-complete': [range: CalendarSelectionDraft]
  'selection-cancel': [reason: 'before-hook-rejected' | 'user-cancelled']
  'task-click': [task: Task, event: MouseEvent]
  'task-move': [payload: CalendarTaskMovePayload]
}>()

// PATCH (viur): Wochentage aus der Übersetzung; die beginnt mit Sonntag, der Monat mit Montag
const { t } = useI18n()
const weekdayLabels = computed(() => [...t.value.weekDays.slice(1), t.value.weekDays[0]])

const gridRef = ref<HTMLElement>()
const monthGrid = computed(() => generateMonthGrid(props.anchorDate, props.workCalendarExceptions))

const morePopover = ref<{ date: Date; anchor: HTMLElement } | null>(null)
const openMorePopover = (date: Date, event: MouseEvent) => {
  morePopover.value = { date, anchor: event.currentTarget as HTMLElement }
}

const parseTaskDate = parseTaskDateTime

const tasksForDay = (date: Date): Task[] => {
  return props.tasks.filter(task => {
    const start = parseTaskDate(task.startDate)
    const end = parseTaskDate(task.endDate)
    if (!start || !end) return false
    return isTaskOnDate(start, end, date)
  })
}

// PATCH (viur): Balken je Woche, zeitgenau. Ein Tag ist eine Achse von 0 bis 24 Uhr, die Woche läuft
// von 0 bis 7: ein Termin ab Montag 12:00 beginnt bei 0.5. Jeder Termin liegt in einer Spur; die ersten
// MAX_LANES Spuren werden gezeichnet, was darüber hinausgeht, zählt je Tag als "+N".
const MAX_LANES = 3
const BAR_TOP = 26 // unter der Tageszahl (Zellenrand 4px + Zahl 20px + Abstand)
const BAR_STEP = 20 // Balkenhöhe 18px + 2px Abstand
const SNAP_MINUTES = 15 // Raster für Cursor und Aufziehen

interface WeekBar {
  task: Task
  from: number // Position in der Woche, 0 bis 7
  to: number
  lane: number
  continuesBefore: boolean
  continuesAfter: boolean
}

/** Position eines Zeitpunkts in der Woche: Tag plus Anteil des Tages (Tageslänge je Tag, wegen Sommerzeit) */
const weekPosition = (weekStart: Date, date: Date): number => {
  const day = snapToDayStart(date)
  const next = new Date(day)
  next.setDate(next.getDate() + 1)
  const col = Math.round((day.getTime() - weekStart.getTime()) / 86_400_000)
  return col + (date.getTime() - day.getTime()) / (next.getTime() - day.getTime())
}

const layoutWeek = (week: { date: Date }[]) => {
  const weekStart = snapToDayStart(week[0].date)
  const weekEnd = snapToDayStart(week[6].date)
  weekEnd.setDate(weekEnd.getDate() + 1)
  const items: Omit<WeekBar, 'lane'>[] = []
  for (const task of props.tasks) {
    const start = parseTaskDate(task.startDate)
    const end = parseTaskDate(task.endDate)
    if (!start || !end || start >= weekEnd || end <= weekStart) continue
    items.push({
      task,
      from: start < weekStart ? 0 : weekPosition(weekStart, start),
      to: end >= weekEnd ? 7 : weekPosition(weekStart, end),
      continuesBefore: start < weekStart,
      continuesAfter: end > weekEnd,
    })
  }
  // Früher Beginnende zuerst, bei gleichem Beginn die Längeren - so bleiben die Spuren dicht.
  items.sort((a, b) => a.from - b.from || b.to - a.to)
  const laneEnds: number[] = []
  const bars: WeekBar[] = []
  const hidden = [0, 0, 0, 0, 0, 0, 0]
  for (const item of items) {
    let lane = laneEnds.findIndex(laneEnd => laneEnd <= item.from)
    if (lane < 0) lane = laneEnds.length
    laneEnds[lane] = item.to
    if (lane < MAX_LANES) {
      bars.push({ ...item, lane })
    } else {
      const last = Math.max(Math.floor(item.from), Math.ceil(item.to) - 1)
      for (let col = Math.floor(item.from); col <= last; col++) hidden[col]++
    }
  }
  return { bars, hidden, lanes: Math.min(laneEnds.length, MAX_LANES) }
}

const weekLayouts = computed(() => monthGrid.value.map(layoutWeek))

/** Tag der Woche unter dem Mauszeiger - ein Balken deckt mehrere Tage, gezogen wird ab dem gegriffenen */
const dateAtPointer = (weekIndex: number, event: MouseEvent): Date => {
  const weekEl = (event.currentTarget as HTMLElement).parentElement as HTMLElement
  const rect = weekEl.getBoundingClientRect()
  const col = Math.min(6, Math.max(0, Math.floor(((event.clientX - rect.left) / rect.width) * 7)))
  return monthGrid.value[weekIndex][col].date
}

/**
 * Zeitpunkt unter dem Mauszeiger: der Tag der Zelle, die Uhrzeit aus der waagrechten Lage in ihr
 * (links 0 Uhr, rechts 24 Uhr), gerundet auf SNAP_MINUTES. Sucht die Zelle unter allen Elementen,
 * die Balken liegen darüber.
 */
const resolvePointFromEvent = (clientX: number, clientY: number): Date | null => {
  const cellEl = document
    .elementsFromPoint(clientX, clientY)
    .find(el => el.classList.contains('gantt-calendar-month-day')) as HTMLElement | undefined
  if (!cellEl) return null
  const cell = monthGrid.value[Number(cellEl.dataset.weekIndex)]?.[Number(cellEl.dataset.dayIndex)]
  if (!cell) return null
  const rect = cellEl.getBoundingClientRect()
  const share = Math.min(1, Math.max(0, (clientX - rect.left) / rect.width))
  const minutes = Math.round((share * 24 * 60) / SNAP_MINUTES) * SNAP_MINUTES
  const day = snapToDayStart(cell.date)
  return new Date(day.getFullYear(), day.getMonth(), day.getDate(), 0, minutes)
}

// ------ 拖拽选区（天粒度） ------

const dragStartDate = ref<Date | null>(null)

const resolveDayFromEvent = (event: MouseEvent): Date | null => {
  const target = (event.target as HTMLElement)?.closest(
    '.gantt-calendar-month-day'
  ) as HTMLElement | null
  if (!target) return null
  const weekIndex = Number(target.dataset.weekIndex)
  const dayIndex = Number(target.dataset.dayIndex)
  const cell = monthGrid.value[weekIndex]?.[dayIndex]
  return cell ? snapToDayStart(cell.date) : null
}

const resolveDraft = (event: MouseEvent): CalendarSelectionDraft | null => {
  // PATCH (viur): mit Uhrzeit, siehe resolvePointFromEvent
  const date = resolvePointFromEvent(event.clientX, event.clientY)
  if (!date || !dragStartDate.value) return null
  return {
    startDate: dragStartDate.value,
    endDate: date,
    resourceId: props.resourceId,
    scale: 'month',
  }
}

const disabledRef = computed(() => props.disabled)

const selection = useCalendarSelection({
  disabled: disabledRef,
  resolveDraft,
  onSelectionComplete: range => emit('selection-complete', range),
  onSelectionCancel: reason => emit('selection-cancel', reason),
})

// PATCH (viur): Schatten je Woche für den aufgezogenen Zeitraum, Lage wie die Balken (weekPosition)
const draftBars = computed(() => {
  const draft = selection.draft.value
  const shown =
    selection.isDragging.value || selection.isPending.value || selection.isConfirmed.value
  if (!draft || !shown) return []
  const [from, to] = [draft.startDate, draft.endDate].sort((a, b) => a.getTime() - b.getTime())
  return monthGrid.value.map(week => {
    const weekStart = snapToDayStart(week[0].date)
    const weekEnd = snapToDayStart(week[6].date)
    weekEnd.setDate(weekEnd.getDate() + 1)
    if (to <= weekStart || from >= weekEnd) return null
    return {
      from: from < weekStart ? 0 : weekPosition(weekStart, from),
      to: to >= weekEnd ? 7 : weekPosition(weekStart, to),
    }
  })
})

const handleMouseDown = (event: MouseEvent) => {
  if (props.disabled) return
  if (!resolveDayFromEvent(event)) return
  dragStartDate.value = resolvePointFromEvent(event.clientX, event.clientY)
  selection.handleMouseDown(event)
}

// ------ 任务卡片点击/拖拽移动（天粒度，可拖拽至其他日期 cell） ------

const draggingSourceDate = ref<Date | null>(null)
const dragOverDate = ref<Date | null>(null)

const resolveCellDateFromPoint = (clientX: number, clientY: number): Date | null => {
  // PATCH (viur): die Balken liegen über den Zellen, deshalb die Zelle unter allen Elementen suchen
  const cellEl = document
    .elementsFromPoint(clientX, clientY)
    .find(el => el.classList.contains('gantt-calendar-month-day')) as HTMLElement | undefined
  if (!cellEl) return null
  const weekIndex = Number(cellEl.dataset.weekIndex)
  const dayIndex = Number(cellEl.dataset.dayIndex)
  const cell = monthGrid.value[weekIndex]?.[dayIndex]
  return cell ? cell.date : null
}

const { draggingTaskId, handleMouseDown: handleTaskMouseDownRaw } = useCalendarTaskDrag({
  disabled: disabledRef,
  onClick: (task, event) => emit('task-click', task, event),
  onDragMove: (_task, _delta, event) => {
    dragOverDate.value = resolveCellDateFromPoint(event.clientX, event.clientY)
  },
  onDragEnd: (task, _delta, event) => {
    dragOverDate.value = null
    const targetDate = resolveCellDateFromPoint(event.clientX, event.clientY)
    const sourceDate = draggingSourceDate.value
    draggingSourceDate.value = null
    if (!targetDate || !sourceDate || isSameDay(targetDate, sourceDate)) return

    const start = parseTaskDate(task.startDate)
    const end = parseTaskDate(task.endDate)
    if (!start || !end) return

    const dayDiffMs = snapToDayStart(targetDate).getTime() - snapToDayStart(sourceDate).getTime()
    const newStart = new Date(start.getTime() + dayDiffMs)
    const newEnd = new Date(end.getTime() + dayDiffMs)

    const updatedTask: Task = {
      ...task,
      startDate: formatTaskDateTime(newStart),
      endDate: formatTaskDateTime(newEnd),
    }
    emit('task-move', {
      task: updatedTask,
      previousStartDate: start,
      previousEndDate: end,
      newStartDate: newStart,
      newEndDate: newEnd,
      resourceId: props.resourceId,
    })
  },
})

const handleTaskMouseDown = (task: Task, date: Date, event: MouseEvent) => {
  draggingSourceDate.value = date
  handleTaskMouseDownRaw(task, event)
}

/** 月视图选区为天粒度，直接以高亮起止两端所覆盖的格子范围呈现（拖拽中或已确认/等待 TaskDrawer 处理时均展示） */
const selectionRect = computed(() => {
  const draft = selection.draft.value
  if (!draft || (!selection.isDragging.value && !selection.isConfirmed.value)) return null
  const gridEl = gridRef.value
  const startEl = gridEl?.querySelector(
    `[data-week-index] .gantt-calendar-month-day`
  ) as HTMLElement | null
  if (!gridEl || !startEl) return null

  const findCellEl = (date: Date): HTMLElement | null => {
    for (let w = 0; w < monthGrid.value.length; w++) {
      for (let d = 0; d < 7; d++) {
        if (isSameDay(monthGrid.value[w][d].date, date)) {
          return gridEl.querySelector(
            `[data-week-index="${w}"][data-day-index="${d}"]`
          ) as HTMLElement | null
        }
      }
    }
    return null
  }

  const startCell = findCellEl(draft.startDate)
  const endCell = findCellEl(draft.endDate)
  if (!startCell || !endCell) return null

  const gridRect = gridEl.getBoundingClientRect()
  const sRect = startCell.getBoundingClientRect()
  const eRect = endCell.getBoundingClientRect()

  const top = Math.min(sRect.top, eRect.top) - gridRect.top
  const left = Math.min(sRect.left, eRect.left) - gridRect.left
  const right = Math.max(sRect.right, eRect.right) - gridRect.left
  const bottom = Math.max(sRect.bottom, eRect.bottom) - gridRect.top

  return { top, left, width: right - left, height: bottom - top }
})

const selectionState = computed(() => {
  if (selection.isRejected.value) return 'rejected'
  if (selection.isPending.value) return 'pending'
  return 'active'
})

// PATCH (viur): Cursor-Badge mit Datum und Uhrzeit, beim Aufziehen die Spanne (wie in der Timeline).
const cursor = ref({ visible: false, x: 0, y: 0, date: null as Date | null })
const pad2 = (n: number): string => String(n).padStart(2, '0')
const formatPoint = (date: Date): string =>
  `${pad2(date.getDate())}.${pad2(date.getMonth() + 1)}.${date.getFullYear()} ${pad2(date.getHours())}:${pad2(date.getMinutes())}`

const hoverBar = ref<{ task: Task; x: number; y: number } | null>(null)
const onBarHover = (task: Task, event: MouseEvent) => {
  hoverBar.value = { task, x: event.clientX, y: event.clientY }
}

const onCursorMove = (event: MouseEvent) => {
  if (!props.showTimeCursor) return
  const date = resolvePointFromEvent(event.clientX, event.clientY)
  cursor.value = { visible: !!date, x: event.clientX, y: event.clientY, date }
}

const cursorLabel = computed(() => {
  const draft = selection.draft.value
  if (selection.isDragging.value && draft) {
    const [from, to] = [draft.startDate, draft.endDate].sort((a, b) => a.getTime() - b.getTime())
    const [start, end] = [formatPoint(from), formatPoint(to)]
    return isSameDay(from, to) ? `${start} - ${end.slice(11)}` : `${start} - ${end}`
  }
  return cursor.value.date ? formatPoint(cursor.value.date) : ''
})

defineExpose({ clearSelection: () => selection.clear() })
</script>

<style scoped>
.gantt-calendar-month-view {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  background-color: var(--gantt-bg-primary);
}

.gantt-calendar-month-header {
  display: flex;
  border-bottom: 1px solid var(--gantt-border-medium);
}

.gantt-calendar-month-weekday {
  flex: 1;
  text-align: center;
  font-size: 12px;
  padding: 6px 0;
  color: var(--gantt-text-header);
  background-color: var(--gantt-bg-secondary);
}

.gantt-calendar-month-grid {
  position: relative;
  display: flex;
  flex-direction: column;
  flex: 1;
  user-select: none;
}

.gantt-calendar-month-week {
  /* PATCH (viur): Bezug für die Balken über mehrere Tage */
  position: relative;
  display: flex;
  flex: 1;
}

/* PATCH (viur): Balken über die Tage einer Woche; läuft er über die Woche hinaus, ist die Seite eckig */
.gantt-calendar-month-bar {
  position: absolute;
  min-width: 6px; /* ein kurzer Termin bleibt greifbar */
  height: 18px;
  line-height: 16px;
  box-sizing: border-box;
}

.gantt-calendar-month-shadow {
  position: absolute;
  z-index: 40;
  height: 18px;
  min-width: 6px;
  box-sizing: border-box;
  pointer-events: none;
  border-radius: 4px;
  background: color-mix(in srgb, var(--gantt-primary, #007bff) 45%, transparent);
  border: 2px dashed var(--gantt-primary, #007bff);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
}

.gantt-calendar-month-bar.continues-before {
  border-top-left-radius: 0;
  border-bottom-left-radius: 0;
}

.gantt-calendar-month-bar.continues-after {
  border-top-right-radius: 0;
  border-bottom-right-radius: 0;
}

.gantt-calendar-month-day {
  flex: 1;
  /* PATCH (viur): ohne min-width wächst die Zelle mit einem langen Terminnamen und verschiebt die
     Spalten der Woche; so schneidet der Chip den Namen ab */
  min-width: 0;
  min-height: 88px;
  border-right: 1px solid var(--gantt-border-light);
  border-bottom: 1px solid var(--gantt-border-light);
  padding: 4px;
  box-sizing: border-box;
  background-color: var(--gantt-bg-primary);
}

.gantt-calendar-month-day.is-other-month {
  background-color: var(--gantt-bg-tertiary);
  color: var(--gantt-text-muted);
}

.gantt-calendar-month-day.is-weekend {
  background-color: var(--gantt-bg-secondary);
}

/* v1.13.0 任务卡片拖拽悬停至该日期格时高亮提示放下目标 */
.gantt-calendar-month-day.is-drop-target {
  background-color: color-mix(in srgb, var(--gantt-primary) 15%, transparent);
  box-shadow: inset 0 0 0 2px var(--gantt-primary);
}

.gantt-calendar-month-day.is-today .gantt-calendar-month-day-number {
  color: var(--gantt-text-white);
  background-color: var(--gantt-primary);
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
}

.gantt-calendar-month-day-number {
  font-size: 12px;
  margin-bottom: 2px;
}

.gantt-calendar-month-tasks {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.gantt-calendar-task-chip {
  font-size: 11px;
  color: var(--gantt-text-white);
  padding: 1px 4px;
  border-radius: 3px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  cursor: grab;
}

/* v1.13.0 拖拽移动任务时，凸显当前被拖拽的卡片 */
.gantt-calendar-task-chip.is-task-dragging {
  z-index: 50;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  opacity: 0.92;
  cursor: grabbing;
  transform: scale(1.05);
  pointer-events: none;
}

.jg-time-cursor-badge {
  position: fixed;
  pointer-events: none;
  z-index: 9999;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
  line-height: 1.4;
  white-space: nowrap;
  background: var(--gantt-primary, rgba(0, 0, 0, 0.82));
  color: #fff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
}

.gantt-calendar-month-tooltip {
  position: fixed;
  pointer-events: none;
  z-index: 9999;
  max-width: 320px;
  padding: 6px 10px;
  border-radius: 4px;
  font-size: 12px;
  line-height: 1.5;
  background: var(--gantt-bg-primary, #fff);
  color: var(--gantt-text-primary, #111);
  border: 1px solid var(--gantt-border-medium, #ddd);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
}

.gantt-calendar-month-tooltip-row {
  display: flex;
  gap: 8px;
}

.gantt-calendar-month-tooltip-label {
  color: var(--gantt-text-muted, #666);
  min-width: 70px;
}

.gantt-calendar-more-trigger {
  font-size: 11px;
  color: var(--gantt-primary);
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  text-align: left;
}
</style>
