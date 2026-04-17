<script setup lang="ts">
import { ref, computed } from 'vue'

const activeTab = ref<'text-to-base64' | 'base64-to-text' | 'image-to-base64'>('text-to-base64')

const textInput = ref('')
const textToBase64Result = ref('')
const textError = ref('')

const base64Input = ref('')
const base64ToTextResult = ref('')
const base64Error = ref('')

const selectedImage = ref<File | null>(null)
const imagePreview = ref('')
const imageToBase64Result = ref('')
const imageError = ref('')

const textToBase64 = () => {
  textError.value = ''
  if (!textInput.value.trim()) {
    textToBase64Result.value = ''
    return
  }
  try {
    const utf8Bytes = new TextEncoder().encode(textInput.value)
    const binaryString = Array.from(utf8Bytes, byte => String.fromCharCode(byte)).join('')
    textToBase64Result.value = btoa(binaryString)
  } catch (error) {
    textError.value = '转换失败，请检查输入'
    textToBase64Result.value = ''
  }
}

const base64ToText = () => {
  base64Error.value = ''
  if (!base64Input.value.trim()) {
    base64ToTextResult.value = ''
    return
  }
  try {
    const binaryString = atob(base64Input.value.trim())
    const bytes = Uint8Array.from(binaryString, char => char.charCodeAt(0))
    base64ToTextResult.value = new TextDecoder().decode(bytes)
  } catch (error) {
    base64Error.value = '无效的 Base64 字符串，请检查输入'
    base64ToTextResult.value = ''
  }
}

const handleImageSelect = (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (!file) return

  if (!file.type.startsWith('image/')) {
    imageError.value = '请选择图片文件'
    return
  }

  imageError.value = ''
  selectedImage.value = file

  const reader = new FileReader()
  reader.onload = (e) => {
    const result = e.target?.result as string
    imagePreview.value = result
    imageToBase64Result.value = result
  }
  reader.onerror = () => {
    imageError.value = '读取图片失败'
  }
  reader.readAsDataURL(file)
}

const copyToClipboard = async (text: string) => {
  if (!text) return
  try {
    await navigator.clipboard.writeText(text)
  } catch (error) {
    console.error('复制失败:', error)
  }
}

const clearText = () => {
  textInput.value = ''
  textToBase64Result.value = ''
  textError.value = ''
}

const clearBase64 = () => {
  base64Input.value = ''
  base64ToTextResult.value = ''
  base64Error.value = ''
}

const clearImage = () => {
  selectedImage.value = null
  imagePreview.value = ''
  imageToBase64Result.value = ''
  imageError.value = ''
  const fileInput = document.getElementById('image-input') as HTMLInputElement
  if (fileInput) fileInput.value = ''
}

const setActiveTab = (tab: 'text-to-base64' | 'base64-to-text' | 'image-to-base64') => {
  activeTab.value = tab
}

const isTextToBase64 = computed(() => activeTab.value === 'text-to-base64')
const isBase64ToText = computed(() => activeTab.value === 'base64-to-text')
const isImageToBase64 = computed(() => activeTab.value === 'image-to-base64')
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-50 to-slate-100 dark:from-slate-900 dark:to-slate-800 py-8 px-4">
    <div class="max-w-4xl mx-auto">
      <div class="text-center mb-8">
        <h1 class="text-3xl font-bold text-slate-800 dark:text-white mb-2">
          Base64 转换工具
        </h1>
        <p class="text-slate-600 dark:text-slate-400">
          文本与 Base64 互转，图片转 Base64
        </p>
      </div>

      <div class="bg-white dark:bg-slate-800 rounded-xl shadow-lg overflow-hidden">
        <div class="flex border-b border-slate-200 dark:border-slate-700">
          <button
            @click="setActiveTab('text-to-base64')"
            :class="[
              'flex-1 py-4 px-6 text-sm font-medium transition-colors',
              isTextToBase64
                ? 'text-blue-600 dark:text-blue-400 border-b-2 border-blue-600 dark:border-blue-400 bg-blue-50 dark:bg-blue-900/20'
                : 'text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200 hover:bg-slate-50 dark:hover:bg-slate-700/50'
            ]"
          >
            文本转 Base64
          </button>
          <button
            @click="setActiveTab('base64-to-text')"
            :class="[
              'flex-1 py-4 px-6 text-sm font-medium transition-colors',
              isBase64ToText
                ? 'text-blue-600 dark:text-blue-400 border-b-2 border-blue-600 dark:border-blue-400 bg-blue-50 dark:bg-blue-900/20'
                : 'text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200 hover:bg-slate-50 dark:hover:bg-slate-700/50'
            ]"
          >
            Base64 转文本
          </button>
          <button
            @click="setActiveTab('image-to-base64')"
            :class="[
              'flex-1 py-4 px-6 text-sm font-medium transition-colors',
              isImageToBase64
                ? 'text-blue-600 dark:text-blue-400 border-b-2 border-blue-600 dark:border-blue-400 bg-blue-50 dark:bg-blue-900/20'
                : 'text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200 hover:bg-slate-50 dark:hover:bg-slate-700/50'
            ]"
          >
            图片转 Base64
          </button>
        </div>

        <div class="p-6">
          <div v-if="isTextToBase64" class="space-y-6">
            <div>
              <div class="flex justify-between items-center mb-2">
                <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">
                  输入文本
                </label>
                <span class="text-xs text-slate-500 dark:text-slate-400">
                  {{ textInput.length }} 字符
                </span>
              </div>
              <textarea
                v-model="textInput"
                @input="textToBase64"
                placeholder="请输入要转换的文本..."
                class="w-full h-40 p-4 border border-slate-300 dark:border-slate-600 rounded-lg bg-white dark:bg-slate-700 text-slate-900 dark:text-white placeholder-slate-400 dark:placeholder-slate-500 focus:ring-2 focus:ring-blue-500 focus:border-transparent resize-none"
              ></textarea>
            </div>

            <div v-if="textError" class="p-3 bg-red-50 dark:bg-red-900/20 border border-red-200 dark:border-red-800 rounded-lg text-red-600 dark:text-red-400 text-sm">
              {{ textError }}
            </div>

            <div>
              <div class="flex justify-between items-center mb-2">
                <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">
                  转换结果 (Base64)
                </label>
                <div class="flex gap-2">
                  <button
                    @click="copyToClipboard(textToBase64Result)"
                    v-if="textToBase64Result"
                    class="px-3 py-1 text-xs bg-blue-500 hover:bg-blue-600 text-white rounded transition-colors"
                  >
                    复制
                  </button>
                  <button
                    @click="clearText"
                    class="px-3 py-1 text-xs bg-slate-200 dark:bg-slate-600 hover:bg-slate-300 dark:hover:bg-slate-500 text-slate-700 dark:text-slate-300 rounded transition-colors"
                  >
                    清空
                  </button>
                </div>
              </div>
              <textarea
                v-model="textToBase64Result"
                readonly
                placeholder="转换结果将显示在这里..."
                class="w-full h-40 p-4 border border-slate-300 dark:border-slate-600 rounded-lg bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-white placeholder-slate-400 dark:placeholder-slate-500 resize-none font-mono text-sm"
              ></textarea>
            </div>
          </div>

          <div v-if="isBase64ToText" class="space-y-6">
            <div>
              <div class="flex justify-between items-center mb-2">
                <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">
                  输入 Base64
                </label>
                <span class="text-xs text-slate-500 dark:text-slate-400">
                  {{ base64Input.length }} 字符
                </span>
              </div>
              <textarea
                v-model="base64Input"
                @input="base64ToText"
                placeholder="请输入要解码的 Base64 字符串..."
                class="w-full h-40 p-4 border border-slate-300 dark:border-slate-600 rounded-lg bg-white dark:bg-slate-700 text-slate-900 dark:text-white placeholder-slate-400 dark:placeholder-slate-500 focus:ring-2 focus:ring-blue-500 focus:border-transparent resize-none font-mono text-sm"
              ></textarea>
            </div>

            <div v-if="base64Error" class="p-3 bg-red-50 dark:bg-red-900/20 border border-red-200 dark:border-red-800 rounded-lg text-red-600 dark:text-red-400 text-sm">
              {{ base64Error }}
            </div>

            <div>
              <div class="flex justify-between items-center mb-2">
                <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">
                  解码结果 (文本)
                </label>
                <div class="flex gap-2">
                  <button
                    @click="copyToClipboard(base64ToTextResult)"
                    v-if="base64ToTextResult"
                    class="px-3 py-1 text-xs bg-blue-500 hover:bg-blue-600 text-white rounded transition-colors"
                  >
                    复制
                  </button>
                  <button
                    @click="clearBase64"
                    class="px-3 py-1 text-xs bg-slate-200 dark:bg-slate-600 hover:bg-slate-300 dark:hover:bg-slate-500 text-slate-700 dark:text-slate-300 rounded transition-colors"
                  >
                    清空
                  </button>
                </div>
              </div>
              <textarea
                v-model="base64ToTextResult"
                readonly
                placeholder="解码结果将显示在这里..."
                class="w-full h-40 p-4 border border-slate-300 dark:border-slate-600 rounded-lg bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-white placeholder-slate-400 dark:placeholder-slate-500 resize-none"
              ></textarea>
            </div>
          </div>

          <div v-if="isImageToBase64" class="space-y-6">
            <div>
              <label class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-2">
                选择图片文件
              </label>
              <div class="flex items-center gap-4">
                <label
                  class="flex items-center justify-center px-6 py-3 bg-blue-500 hover:bg-blue-600 text-white rounded-lg cursor-pointer transition-colors"
                >
                  <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                  </svg>
                  选择图片
                  <input
                    id="image-input"
                    type="file"
                    accept="image/*"
                    @change="handleImageSelect"
                    class="hidden"
                  />
                </label>
                <button
                  @click="clearImage"
                  v-if="selectedImage"
                  class="px-4 py-2 bg-slate-200 dark:bg-slate-600 hover:bg-slate-300 dark:hover:bg-slate-500 text-slate-700 dark:text-slate-300 rounded-lg transition-colors"
                >
                  清除
                </button>
                <span v-if="selectedImage" class="text-sm text-slate-600 dark:text-slate-400">
                  {{ selectedImage.name }} ({{ (selectedImage.size / 1024).toFixed(2) }} KB)
                </span>
              </div>
            </div>

            <div v-if="imageError" class="p-3 bg-red-50 dark:bg-red-900/20 border border-red-200 dark:border-red-800 rounded-lg text-red-600 dark:text-red-400 text-sm">
              {{ imageError }}
            </div>

            <div v-if="imagePreview" class="space-y-4">
              <div>
                <label class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-2">
                  图片预览
                </label>
                <div class="flex items-center justify-center p-4 bg-slate-100 dark:bg-slate-700 rounded-lg">
                  <img
                    :src="imagePreview"
                    alt="Preview"
                    class="max-w-full max-h-64 object-contain rounded"
                  />
                </div>
              </div>
            </div>

            <div v-if="imageToBase64Result">
              <div class="flex justify-between items-center mb-2">
                <label class="block text-sm font-medium text-slate-700 dark:text-slate-300">
                  转换结果 (Base64 Data URL)
                </label>
                <button
                  @click="copyToClipboard(imageToBase64Result)"
                  class="px-3 py-1 text-xs bg-blue-500 hover:bg-blue-600 text-white rounded transition-colors"
                >
                  复制
                </button>
              </div>
              <textarea
                v-model="imageToBase64Result"
                readonly
                class="w-full h-40 p-4 border border-slate-300 dark:border-slate-600 rounded-lg bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-white resize-none font-mono text-xs"
              ></textarea>
            </div>

            <div v-else-if="!imageError" class="flex items-center justify-center p-8 bg-slate-50 dark:bg-slate-700/50 rounded-lg border-2 border-dashed border-slate-300 dark:border-slate-600">
              <div class="text-center text-slate-500 dark:text-slate-400">
                <svg class="w-12 h-12 mx-auto mb-2 opacity-50" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                </svg>
                <p>点击上方按钮选择图片文件</p>
                <p class="text-xs mt-1">支持 JPG、PNG、GIF、WebP 等格式</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="mt-6 text-center text-xs text-slate-500 dark:text-slate-400">
        <p>所有转换均在浏览器本地完成，不会上传到服务器</p>
        <p class="mt-1">支持 UTF-8 编码的文本转换</p>
      </div>
    </div>
  </div>
</template>
