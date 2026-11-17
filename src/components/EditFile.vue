<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import {
  Save,
  FileJson,
  Printer,
  Upload,
  Palette,
  Download,
  FilePenLine,
  Type,
  FileText,
  Monitor
} from 'lucide-vue-next'

type PaperSize = 'A4' | 'Letter'

const props = defineProps<{
  cvData: any
  settings: {
    paperSize: PaperSize
    lineSpacing: number
    fontFamily: string
    fontSize: number
    paragraphSpacing: number
    marginTop: number
    marginBottom: number
    marginLeft: number
    marginRight: number
    themeColor: string
    pageBackground: string
  }
  fileName: string
}>()

const { t } = useI18n()

const emit = defineEmits<{
  (e: 'update:settings', value: any): void
  (e: 'update:fileName', value: string): void
  (e: 'save'): void
  (e: 'exportJSON'): void
  (e: 'importJSON', file: File): void
  (e: 'printPDF'): void
}>()

const localFileName = computed({
  get: () => props.fileName || props.cvData?.fileName || 'Nuevo_CV',
  set: (val: string) => emit('update:fileName', val)
})

const updateSetting = (key: keyof typeof props.settings, value: any) => {
  emit('update:settings', { ...props.settings, [key]: value })
}

const handleImportChange = (e: Event) => {
  const input = e.target as HTMLInputElement
  const file = input.files?.[0]
  if (file) emit('importJSON', file)
  input.value = ''
}

const themeColors = ['#000000', '#1F2937', '#0F766E', '#2563EB', '#7C2D12', '#B91C1C']
const bgColors = ['#ffffff', '#F9FAFB', '#FEF3C7', '#E0F2FE', '#FCE7F3', '#E5E7EB']

const applyPreset = (type: 'classic' | 'modern' | 'creative') => {
  const base = { ...props.settings }
  if (type === 'classic') {
    base.fontFamily = 'Times New Roman, serif'
    base.themeColor = '#000000'
    base.pageBackground = '#ffffff'
    base.lineSpacing = 1.3
    base.paragraphSpacing = 8
  } else if (type === 'modern') {
    base.fontFamily = 'Arial, sans-serif'
    base.themeColor = '#2563EB'
    base.pageBackground = '#F9FAFB'
    base.lineSpacing = 1.5
    base.paragraphSpacing = 10
  } else if (type === 'creative') {
    base.fontFamily = 'Garamond, serif'
    base.themeColor = '#7C2D12'
    base.pageBackground = '#FEF3C7'
    base.lineSpacing = 1.4
    base.paragraphSpacing = 12
  }
  emit('update:settings', base)
}
</script>

<template>
  <div class="flex flex-col h-full bg-white dark:bg-gray-800 custom-scrollbar overflow-y-auto">
    <!-- ARCHIVO -->
    <div class="p-5 border-b border-gray-200 dark:border-gray-700">
      <div class="flex items-center gap-2 text-xs font-bold uppercase tracking-wide text-gray-500 mb-4">
        <Download :size="14" /> {{ t('fileSection') }}
      </div>

      <div class="space-y-3">
        <div class="flex items-center gap-2 bg-gray-100 dark:bg-gray-900 p-2 rounded border border-gray-200 dark:border-gray-700">
          <FilePenLine :size="14" class="text-gray-500" />
          <input
            v-model="localFileName"
            class="bg-transparent text-sm w-full outline-none text-gray-800 dark:text-white font-semibold"
            :placeholder="t('fileNameLabel')"
          />
        </div>

        <div class="grid grid-cols-2 gap-2">
          <button @click="$emit('save')" class="btn-action" type="button"><Save :size="14" /> {{ t('save') }}</button>
          <button @click="$emit('printPDF')" class="btn-action" type="button"><Printer :size="14" /> PDF</button>
          <button @click="$emit('exportJSON')" class="btn-action" type="button"><FileJson :size="14" /> JSON</button>

          <label class="btn-action cursor-pointer">
            <Upload :size="14" /> {{ t('importFile') }}
            <input type="file" accept=".json,.pdf,.docx" class="hidden" @change="handleImportChange" />
          </label>
        </div>
        <p class="text-[10px] leading-snug text-gray-500 dark:text-gray-400">
          {{ t('importHint') }}
        </p>
      </div>
    </div>

    <!-- DISEÑO -->
    <div class="p-5 space-y-6">
      <div class="flex items-center gap-2 text-xs font-bold uppercase tracking-wide text-gray-500">
        <Palette :size="14" /> {{ t('design') }}
      </div>

      <!-- Estilos Predefinidos -->
      <div class="space-y-2">
        <div class="flex items-center gap-2 text-gray-500 dark:text-gray-400 font-semibold uppercase tracking-wide text-[11px]">
          <Palette :size="14" />
          <span>{{ t('quickStyles') }}</span>
        </div>
        <div class="grid grid-cols-3 gap-2">
          <button @click="applyPreset('classic')" class="preset-btn" type="button">
            {{ t('classic') }}
          </button>
          <button @click="applyPreset('modern')" class="preset-btn" type="button">
            {{ t('modern') }}
          </button>
          <button @click="applyPreset('creative')" class="preset-btn" type="button">
            {{ t('creative') }}
          </button>
        </div>
      </div>

      <!-- Tamaño de página -->
      <div class="space-y-1">
        <div class="flex items-center gap-2 text-gray-500 dark:text-gray-400 font-semibold uppercase tracking-wide text-[11px]">
          <FileText :size="14" />
          <span>{{ t('paperSize') }}</span>
        </div>
        <select
          :value="props.settings.paperSize"
          @change="updateSetting('paperSize', (($event.target as HTMLSelectElement).value as PaperSize))"
          class="w-32 bg-white dark:bg-gray-900 border border-gray-300 dark:border-gray-700 rounded px-2 py-1 text-xs text-gray-800 dark:text-gray-100"
        >
          <option value="A4">{{ t('paperA4') }}</option>
          <option value="Letter">{{ t('paperLetter') }}</option>
        </select>
      </div>

      <!-- Colores -->
      <div class="space-y-2">
        <div class="flex items-center gap-2 text-gray-500 dark:text-gray-400 font-semibold uppercase tracking-wide text-[11px]">
          <Palette :size="14" />
          <span>{{ t('colors') }}</span>
        </div>

        <div class="flex items-center gap-2 flex-wrap">
          <span class="text-[10px] text-gray-400 mr-1">
            {{ t('headings') }}
          </span>
          <button
            v-for="c in themeColors"
            :key="c"
            class="w-5 h-5 rounded-full border"
            :class="c === props.settings.themeColor ? 'border-blue-500 ring-2 ring-blue-300' : 'border-gray-300'"
            :style="{ backgroundColor: c }"
            @click="updateSetting('themeColor', c)"
            type="button"
          ></button>
          <input
            :value="props.settings.themeColor"
            type="color"
            class="w-8 h-6 border border-gray-300 dark:border-gray-700 rounded cursor-pointer"
            @input="updateSetting('themeColor', ($event.target as HTMLInputElement).value)"
          />
        </div>

        <div class="flex items-center gap-2 flex-wrap">
          <span class="text-[10px] text-gray-400 mr-1">
            {{ t('pageBackground') }}
          </span>
          <button
            v-for="c in bgColors"
            :key="c"
            class="w-5 h-5 rounded-full border"
            :class="c === props.settings.pageBackground ? 'border-blue-500 ring-2 ring-blue-300' : 'border-gray-300'"
            :style="{ backgroundColor: c }"
            @click="updateSetting('pageBackground', c)"
            type="button"
          ></button>
          <input
            :value="props.settings.pageBackground"
            type="color"
            class="w-8 h-6 border border-gray-300 dark:border-gray-700 rounded cursor-pointer"
            @input="updateSetting('pageBackground', ($event.target as HTMLInputElement).value)"
          />
        </div>
      </div>

      <!-- Tipografía -->
      <div class="space-y-1">
        <div class="flex items-center gap-2 text-gray-500 dark:text-gray-400 font-semibold uppercase tracking-wide text-[11px]">
          <Type :size="14" />
          <span>{{ t('fontFamily') }}</span>
        </div>
        <select
          :value="props.settings.fontFamily"
          @change="updateSetting('fontFamily', ($event.target as HTMLSelectElement).value)"
          class="w-full bg-white dark:bg-gray-900 border border-gray-300 dark:border-gray-700 rounded px-2 py-1 text-xs text-gray-800 dark:text-gray-100"
        >
          <option value="Times New Roman, serif">Times New Roman</option>
          <option value="Georgia, serif">Georgia</option>
          <option value="Garamond, serif">Garamond</option>
          <option value="Arial, sans-serif">Arial</option>
          <option value="Helvetica, sans-serif">Helvetica</option>
        </select>
      </div>

      <!-- Tamaño fuente -->
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2 text-gray-500 dark:text-gray-400 font-semibold uppercase tracking-wide text-[11px]">
            <Type :size="14" />
            <span>{{ t('fontSize') }}</span>
          </div>
          <span class="text-[10px] text-gray-400">{{ props.settings.fontSize }}pt</span>
        </div>
        <input
          type="range"
          min="9"
          max="16"
          step="1"
          :value="props.settings.fontSize"
          @input="updateSetting('fontSize', Number(($event.target as HTMLInputElement).value))"
          class="w-full accent-orange-400"
        />
      </div>

      <!-- Párrafos -->
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2 text-gray-500 dark:text-gray-400 font-semibold uppercase tracking-wide text-[11px]">
            <FileText :size="14" />
            <span>{{ t('paragraphSpacing') }}</span>
          </div>
          <span class="text-[10px] text-gray-400">{{ props.settings.paragraphSpacing }}px</span>
        </div>
        <input
          type="range"
          min="0"
          max="32"
          step="2"
          :value="props.settings.paragraphSpacing"
          @input="updateSetting('paragraphSpacing', Number(($event.target as HTMLInputElement).value))"
          class="w-full accent-orange-400"
        />
      </div>

      <!-- Interlineado -->
      <div class="space-y-1">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2 text-gray-500 dark:text-gray-400 font-semibold uppercase tracking-wide text-[11px]">
            <Monitor :size="14" />
            <span>{{ t('lineSpacing') }}</span>
          </div>
          <span class="text-[10px] text-gray-400">{{ props.settings.lineSpacing.toFixed(2) }}</span>
        </div>
        <input
          type="range"
          min="1"
          max="2"
          step="0.05"
          :value="props.settings.lineSpacing"
          @input="updateSetting('lineSpacing', Number(($event.target as HTMLInputElement).value))"
          class="w-full accent-orange-400"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.btn-action {
  @apply w-full inline-flex items-center justify-center gap-2 px-2 py-1.5 rounded hover:bg-gray-100 dark:hover:bg-gray-700 text-xs text-gray-700 dark:text-gray-200 transition border border-gray-200 dark:border-gray-600 font-semibold;
}
.preset-btn {
  @apply text-[10px] font-bold uppercase py-1.5 px-1 rounded border border-gray-300 dark:border-gray-600 bg-gray-50 dark:bg-gray-700 hover:bg-gray-200 dark:hover:bg-gray-600 text-gray-700 dark:text-gray-200 transition text-center;
}
.custom-scrollbar::-webkit-scrollbar { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
.custom-scrollbar::-webkit-scrollbar-thumb { background-color: rgba(156, 163, 175, 0.5); border-radius: 20px; }
</style>