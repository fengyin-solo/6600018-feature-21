<template>
  <div class="flex h-screen">
    <!-- Left: Document list -->
    <div class="w-64 bg-gray-900 p-4 flex flex-col gap-3 border-r border-gray-800">
      <h1 class="text-lg font-bold text-amber-400">古籍 OCR 标注平台</h1>

      <div>
        <label class="block bg-amber-500 text-black text-center py-2 rounded cursor-pointer hover:bg-amber-400 text-sm font-medium">
          上传古籍图片
          <input ref="fileInput" type="file" accept="image/*" @change="onUpload" class="hidden" />
        </label>
      </div>

      <button @click="store.loadMockDocument()" class="bg-gray-800 py-2 rounded text-sm hover:bg-gray-700">
        加载示例文档
      </button>

      <!-- Search -->
      <div>
        <input v-model="store.searchQuery" @input="store.searchInDocuments(store.searchQuery)"
          placeholder="全文检索..." class="w-full bg-gray-800 rounded px-3 py-2 text-sm" />
        <div v-if="store.searchResults.length" class="mt-1 space-y-1">
          <div v-for="r in store.searchResults" :key="r.id" class="bg-gray-800 rounded p-1 text-xs">
            {{ r.text }} <span class="text-gray-500">{{ (r.confidence * 100).toFixed(0) }}%</span>
          </div>
        </div>
      </div>

      <!-- Document list -->
      <div class="flex-1 overflow-y-auto space-y-1">
        <div v-for="d in store.documents" :key="d.id" @click="store.currentDoc = d"
          class="bg-gray-800 rounded p-2 cursor-pointer text-sm"
          :class="store.currentDoc?.id === d.id ? 'ring-1 ring-amber-500' : ''">
          <div class="flex items-center justify-between">
            <span class="truncate">{{ d.name }}</span>
            <span v-if="d.status === 'processing'" class="text-amber-400 text-xs ml-1 flex items-center">
              <svg class="animate-spin w-3 h-3 mr-1" fill="none" viewBox="0 0 24 24">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
              </svg>
              处理中
            </span>
            <span v-else-if="d.status === 'failed'" class="text-red-400 text-xs ml-1">失败</span>
          </div>
          <div v-if="d.status === 'success'" class="text-xs text-gray-500">{{ d.results.length }} 行识别</div>
          <div v-else-if="d.status === 'processing'" class="text-xs text-gray-500">正在识别...</div>
          <div v-else-if="d.status === 'failed'" class="text-xs text-red-500 truncate">{{ d.errorMessage }}</div>
        </div>
      </div>

      <!-- Export -->
      <button @click="doExport" class="bg-green-700 py-2 rounded text-sm hover:bg-green-600">
        导出 TEI/XML
      </button>
    </div>

    <!-- Center: Image + OCR overlay -->
    <div class="flex-1 relative bg-gray-950 overflow-hidden">
      <template v-if="store.currentDoc">
        <ImageCanvas v-if="store.currentDoc.status === 'success'" />
        <div v-else-if="store.currentDoc.status === 'processing'"
          class="flex flex-col items-center justify-center h-full text-gray-400">
          <svg class="animate-spin w-12 h-12 text-amber-400 mb-4" fill="none" viewBox="0 0 24 24">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
            <path class="opacity-75" fill="currentColor"
              d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z">
            </path>
          </svg>
          <div class="text-lg font-medium text-amber-300">正在识别文字...</div>
          <div class="text-sm text-gray-500 mt-2">请稍候，古籍 OCR 识别需要一些时间</div>
        </div>
        <div v-else-if="store.currentDoc.status === 'failed'"
          class="flex flex-col items-center justify-center h-full text-gray-400">
          <svg class="w-12 h-12 text-red-500 mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
          </svg>
          <div class="text-lg font-medium text-red-400">识别失败</div>
          <div class="text-sm text-gray-500 mt-2 max-w-md text-center">{{ store.currentDoc.errorMessage }}</div>
          <button @click="retryUpload" class="mt-4 px-4 py-2 bg-amber-500 text-black text-sm rounded hover:bg-amber-400">
            重新上传
          </button>
        </div>
      </template>
      <div v-else class="flex items-center justify-center h-full text-gray-600">
        请上传古籍图片或加载示例文档
      </div>
    </div>

    <!-- Right: OCR results & annotations -->
    <div class="w-80 bg-gray-900 p-4 flex flex-col gap-3 border-l border-gray-800 overflow-y-auto">
      <h3 class="text-amber-300 font-bold text-sm">OCR 识别结果</h3>
      <template v-if="store.currentDoc">
        <div v-if="store.currentDoc.status === 'processing'" class="text-center py-8">
          <svg class="animate-spin w-8 h-8 text-amber-400 mx-auto mb-3" fill="none" viewBox="0 0 24 24">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
            <path class="opacity-75" fill="currentColor"
              d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z">
            </path>
          </svg>
          <div class="text-sm text-gray-400">正在识别中...</div>
        </div>
        <div v-else-if="store.currentDoc.status === 'failed'" class="text-center py-8">
          <svg class="w-8 h-8 text-red-500 mx-auto mb-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
          </svg>
          <div class="text-sm text-red-400">识别失败</div>
          <div class="text-xs text-gray-500 mt-1">{{ store.currentDoc.errorMessage }}</div>
        </div>
        <div v-else-if="store.currentDoc.status === 'success'" class="space-y-2">
          <div v-for="r in store.currentDoc.results" :key="r.id"
            class="bg-gray-800 rounded p-2 text-sm">
            <div class="flex justify-between">
              <span class="text-white font-medium">{{ r.text }}</span>
              <span class="text-xs px-2 py-0.5 rounded"
                :class="r.confidence > 0.9 ? 'bg-green-900 text-green-400' : 'bg-yellow-900 text-yellow-400'">
                {{ (r.confidence * 100).toFixed(0) }}%
              </span>
            </div>
            <div class="text-xs text-gray-400 mt-1">
              简体: {{ store.convertVariant(r.text) }}
            </div>
            <input v-model="r.corrected" placeholder="人工校正..."
              class="w-full bg-gray-700 rounded px-2 py-1 text-xs mt-1" />
          </div>
        </div>
      </template>

      <h3 class="text-amber-300 font-bold text-sm mt-4">标注列表</h3>
      <div v-if="store.currentDoc && store.currentDoc.status === 'success'" class="space-y-1">
        <div v-for="a in store.currentDoc.annotations" :key="a.id"
          class="bg-gray-800 rounded p-2 text-xs flex justify-between">
          <span>[{{ a.type }}] {{ a.label }}: {{ a.content }}</span>
          <button @click="store.removeAnnotation(a.id)" class="text-red-400 hover:underline">删除</button>
        </div>
        <div v-if="!store.currentDoc.annotations.length" class="text-gray-600 text-xs">
          在图片上拖拽框选区域添加标注
        </div>
      </div>
      <div v-else-if="store.currentDoc && store.currentDoc.status !== 'success'" class="text-gray-600 text-xs">
        识别完成后可添加标注
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useOcrStore } from './store/ocr'
import ImageCanvas from './components/ImageCanvas.vue'

const store = useOcrStore()
const fileInput = ref<HTMLInputElement | null>(null)

function onUpload(e: Event) {
  const file = (e.target as HTMLInputElement).files?.[0]
  if (file) store.uploadAndOCR(file)
}

function retryUpload() {
  if (fileInput.value) {
    fileInput.value.value = ''
    fileInput.value.click()
  }
}

function doExport() {
  const tei = store.exportTEI()
  if (!tei) return
  const blob = new Blob([tei], { type: 'application/xml' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `${store.currentDoc?.name || 'export'}.xml`
  a.click()
  URL.revokeObjectURL(url)
}
</script>
