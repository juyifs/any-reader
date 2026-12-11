<template>
  <div class="h-full w-full flex flex-col overflow-hidden">
    <div
      id="text-container"
      class="relative flex flex-1 flex-col overflow-hidden whitespace-pre-wrap break-words p-10 text-[#b3b3b3] lh-1.5em"
      :class="{ 'epub-reader': isLocalEpub }"
      :style="{
        fontSize: settingStore.data.readStyle.fontSize + 'px',
        letterSpacing: settingStore.data.readStyle.letterSpacing + 'px'
      }"
    >
      <!-- 加载 -->
      <a-spin v-if="loading" :spinning="loading" class="h-full w-full items-center justify-center !flex" />
      <!-- 阅读区域 -->
      <div
        ref="contentRef"
        v-focus
        tabindex="0"
        class="relative h-full flex flex-1 flex-col overflow-y-auto text-justify indent-2em outline-none sm:px-60 sm:text-left"
        :class="{ 'reader-paged-container': pageTurnMode === 'tap' }"
        @click="handleReaderClick"
      >
        <div :class="['reader-pages-wrap', { 'reader-pages-wrap--paged': pageTurnMode === 'tap' }]">
          <div ref="readerPagesRef" class="reader-pages" :class="{ 'reader-pages--paged': pageTurnMode === 'tap' }">
            <!-- 漫画 -->
            <template v-if="contentType === ContentType.MANGA">
              <img v-for="(row, idx) in content" :key="idx" class="reader-page-image" :src="row" />
            </template>
            <!-- 小说 -->
            <template v-else>
              <div
                v-for="(row, idx) in displayContent"
                :key="idx"
                class="center-row transition-300 transition-color ease"
                :data-idx="idx"
                v-html="row"
              ></div>
            </template>
          </div>
          <div
            v-if="pageTurnMode === 'tap'"
            class="reader-pages-end-spacer"
            :style="{ left: `${readerPagesEnd}px`, width: `${readerPagesEndPadding}px` }"
            aria-hidden="true"
          ></div>
        </div>

        <!-- 上下章节按钮 -->
        <div v-if="!settingStore.data.autoNextChapter && pageTurnMode !== 'tap'" class="flex justify-center">
          <a-button-group class="reader-toolbar-buttons">
            <a-button
              type="text"
              :disabled="!lastChapter"
              :style="{ color: settingStore.data.readStyle.textColor }"
              :title="readStore.preTitle"
              @click="onPrevChapter"
            >
              <LeftOutlined />
              上一章
            </a-button>
            <a-button type="text" :style="{ color: settingStore.data.readStyle.textColor }" @click="showChapters">目录</a-button>
            <a-button type="text" :style="{ color: settingStore.data.readStyle.textColor }" :title="readStore.title" @click="init(true)"
              >重载</a-button
            >
            <a-button
              type="text"
              :disabled="!nextChapter"
              :style="{ color: settingStore.data.readStyle.textColor }"
              :title="readStore.nextTitle"
              @click="onNextChapter"
            >
              下一章
              <RightOutlined />
            </a-button>
            <a-button type="text" :style="{ color: settingStore.data.readStyle.textColor }" @click="settingBox.emit">
              <SettingOutlined />
              设置
            </a-button>
            <a-button type="text" :style="{ color: settingStore.data.readStyle.textColor }" @click="ttsStatus ? stopTTS() : toggleTTS()">
              <StopOutlined v-if="ttsStatus" />
              <PlayCircleOutlined v-else />
              {{ ttsStatus ? '停止朗读' : '开始朗读' }}
            </a-button>
            <a-button
              type="text"
              :style="{ color: settingStore.data.readStyle.textColor }"
              :title="isStarred ? '取消收藏' : '收藏'"
              @click="toggleFavorite"
            >
              <StarFilled v-if="isStarred" />
              <StarOutlined v-else />
              {{ isStarred ? '取消收藏' : '收藏' }}
            </a-button>
          </a-button-group>
        </div>
      </div>
      <div
        v-if="(settingStore.data.autoNextChapter || pageTurnMode === 'tap') && readerControlsVisible"
        class="absolute bottom-20 left-50% z-10 translate-x--50% rounded-8 bg-[--background-color] px-5 py-2 shadow-lg"
        @click.stop="resetReaderControlsTimer"
      >
        <a-button-group class="reader-toolbar-buttons">
          <a-button
            type="text"
            :disabled="!lastChapter"
            :style="{ color: settingStore.data.readStyle.textColor }"
            :title="readStore.preTitle"
            @click="onPrevChapter"
          >
            <LeftOutlined />
            上一章
          </a-button>
          <a-button type="text" :style="{ color: settingStore.data.readStyle.textColor }" @click="showChapters">目录</a-button>
          <a-button type="text" :style="{ color: settingStore.data.readStyle.textColor }" :title="readStore.title" @click="init(true)">重载</a-button>
          <a-button
            type="text"
            :disabled="!nextChapter"
            :style="{ color: settingStore.data.readStyle.textColor }"
            :title="readStore.nextTitle"
            @click="onNextChapter"
          >
            下一章
            <RightOutlined />
          </a-button>
          <a-button type="text" :style="{ color: settingStore.data.readStyle.textColor }" @click="settingBox.emit">
            <SettingOutlined />
            设置
          </a-button>
          <a-button type="text" :style="{ color: settingStore.data.readStyle.textColor }" @click="ttsStatus ? stopTTS() : toggleTTS()">
            <StopOutlined v-if="ttsStatus" />
            <PlayCircleOutlined v-else />
            {{ ttsStatus ? '停止朗读' : '开始朗读' }}
          </a-button>
          <a-button
            type="text"
            :style="{ color: settingStore.data.readStyle.textColor }"
            :title="isStarred ? '取消收藏' : '收藏'"
            @click="toggleFavorite"
          >
            <StarFilled v-if="isStarred" />
            <StarOutlined v-else />
            {{ isStarred ? '取消收藏' : '收藏' }}
          </a-button>
        </a-button-group>
      </div>
      <a-back-top class="hidden sm:block" :visibility-height="100" :target="topTarget" />
    </div>
  </div>

  <!-- 目录 -->
  <div v-if="chaptersVisible" class="fixed bottom-0 left-0 right-0 top-0 z-10 bg-[#000000cc]">
    <div
      ref="chaptersRef"
      class="fixed left-0 right-0 top-0 h-400 flex flex-col overflow-hidden sm:left-50% sm:top-5 sm:w-400 sm:translate-x--50% sm:rounded-4"
      :style="{
        boxShadow: '0px 0px 5px 5px rgba(0, 0, 0, 0.2)',
        color: settingStore.data.readStyle.textColor,
        backgroundColor: settingStore.data.readStyle.backgroundColor
      }"
    >
      <div
        class="app-region-drag mb-4 overflow-hidden text-ellipsis whitespace-nowrap b-b-1 b-b-[#00000033] b-b-solid p-10 pb-4 text-center"
        :title="readStore.title"
      >
        {{ readStore.title || '-' }}
      </div>

      <div ref="chapterListRef" class="h-full overflow-auto" style="scrollbar-width: none">
        <div
          v-for="chapter in chaptersStore.chapters"
          :key="chapter.name"
          :title="chapter.name"
          :aria-current="readStore.path === chapter.chapterPath ? 'true' : undefined"
          :class="[
            'px-10 overflow-hidden whitespace-nowrap text-ellipsis lh-24 hover:bg-[#00000026] cursor-pointer',
            readStore.path === chapter.chapterPath ? 'bg-[#00000026]' : ''
          ]"
          @click="toChapter(chapter.chapterPath)"
        >
          {{ chapter.name }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ContentType } from '@any-reader/rule-utils';
import { PlayCircleOutlined, SettingOutlined, StarFilled, StarOutlined, StopOutlined } from '@ant-design/icons-vue';
import { onClickOutside, useResizeObserver } from '@vueuse/core';
import { useChaptersStore } from '@/stores/chapters';
import { useFavoritesStore } from '@/stores/favorites';
import { useReadStore } from '@/stores/read';
import { useBus, EVENT_CHAPTERS_BOX, EVENT_SETTING_BOX } from '@/utils/bus';
import { useContent, useTheme } from '@/pages/common/content';

const chaptersStore = useChaptersStore();
const favoritesStore = useFavoritesStore();
const readStore = useReadStore();
const route = useRoute();
const isLocalEpub = computed(() => !route.query.ruleId && /\.epub$/i.test(String(route.query.filePath || '')));

const chaptersVisible = ref(false);
const readerControlsVisible = ref(false);
const contentRef = ref();
const chaptersRef = ref();
const chapterListRef = ref<HTMLElement>();
const readerPagesRef = ref<HTMLElement>();
const readerPagesEnd = ref(0);
const readerPagesEndPadding = ref(0);
let readerControlsTimer: ReturnType<typeof setTimeout> | undefined;

const topTarget = () => contentRef.value as HTMLElement;
const settingBox = useBus(EVENT_SETTING_BOX);
const favoriteRow = computed(() => ({
  url: String(route.query.filePath || ''),
  ruleId: String(route.query.ruleId || '')
}));
const isStarred = computed(() => favoritesStore.starred(favoriteRow.value));

onClickOutside(chaptersRef, () => (chaptersVisible.value = false));

const {
  settingStore,
  content,
  displayContent,
  contentType,
  toChapter,
  lastChapter,
  nextChapter,
  onPrevChapter,
  onNextChapter,
  ttsStatus,
  toggleTTS,
  stopTTS,
  onPageUp,
  onPageDown,
  loading,
  init
} = useContent(contentRef);
const pageTurnMode = computed(() =>
  contentType.value === ContentType.MANGA ? settingStore.data.mangaPageTurnMode : settingStore.data.novelPageTurnMode
);
useTheme(contentRef);

function updateReaderPageSize() {
  const element = contentRef.value as HTMLElement | undefined;
  if (!element) return;
  const style = getComputedStyle(element);
  const horizontalPadding = parseFloat(style.paddingLeft) + parseFloat(style.paddingRight);
  const pageWidth = Math.max(0, element.clientWidth - horizontalPadding);
  element.style.setProperty('--reader-page-width', `${pageWidth}px`);
  element.style.setProperty('--reader-page-gap', `${horizontalPadding}px`);
}

useResizeObserver(contentRef, () => {
  updateReaderPageSize();
  requestAnimationFrame(updateReaderPagesEnd);
});

watch(
  [content, pageTurnMode, () => settingStore.data.readStyle],
  async () => {
    await nextTick();
    updateReaderPageSize();
    if (pageTurnMode.value === 'tap') {
      await new Promise<void>((resolve) => requestAnimationFrame(() => resolve()));
      await new Promise<void>((resolve) => requestAnimationFrame(() => resolve()));
    }
    updateReaderPagesEnd();
  },
  { deep: true, flush: 'post' }
);

function updateReaderPagesEnd() {
  if (pageTurnMode.value !== 'tap' || !contentRef.value || !readerPagesRef.value) return;
  readerPagesEnd.value = readerPagesRef.value.scrollWidth;
  readerPagesEndPadding.value = parseFloat(getComputedStyle(contentRef.value).paddingRight) || 0;
}

function toggleFavorite() {
  if (!favoriteRow.value.url || !favoriteRow.value.ruleId) return;
  favoritesStore.star(favoriteRow.value);
}

function resetReaderControlsTimer() {
  if (readerControlsTimer) {
    clearTimeout(readerControlsTimer);
  }
  readerControlsTimer = setTimeout(() => {
    readerControlsVisible.value = false;
  }, 3000);
}

function handleReaderClick(event: MouseEvent) {
  if ((event.target as HTMLElement).closest('a, button, input, textarea') || window.getSelection()?.toString()) {
    return;
  }

  const bounds = contentRef.value.getBoundingClientRect();
  const relativeX = (event.clientX - bounds.left) / bounds.width;

  if (pageTurnMode.value === 'tap') {
    if (relativeX <= 0.3) {
      onPageUp();
      return;
    }

    if (relativeX >= 0.7) {
      onPageDown();
      return;
    }
  }

  if (!settingStore.data.autoNextChapter && pageTurnMode.value !== 'tap') return;

  const isCenterClick = event.clientY >= bounds.top + bounds.height / 3 && event.clientY <= bounds.bottom - bounds.height / 3;
  if (isCenterClick) {
    if (readerControlsVisible.value) {
      readerControlsVisible.value = false;
      if (readerControlsTimer) {
        clearTimeout(readerControlsTimer);
        readerControlsTimer = undefined;
      }
      return;
    }

    readerControlsVisible.value = true;
    resetReaderControlsTimer();
  }
}

onUnmounted(() => {
  if (readerControlsTimer) {
    clearTimeout(readerControlsTimer);
  }
});

function scrollCurrentChapterIntoView() {
  const list = chapterListRef.value;
  const currentChapter = list?.querySelector<HTMLElement>('[aria-current="true"]');
  if (!list || !currentChapter) return;

  const listBounds = list.getBoundingClientRect();
  const chapterBounds = currentChapter.getBoundingClientRect();
  list.scrollTop += chapterBounds.top - listBounds.top - (list.clientHeight - currentChapter.offsetHeight) / 2;
}

function showChapters() {
  chaptersVisible.value = true;
  nextTick(scrollCurrentChapterIntoView);
}

useBus(EVENT_CHAPTERS_BOX).on(showChapters);
</script>

<style scoped>
:deep(.reader-toolbar-buttons) {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  max-width: calc(100vw - 16px);
}

:deep(p) {
  margin: 0 !important;
  padding: 0 !important;
}
:deep(img) {
  max-width: 100%;
  margin: 0 auto;
  display: block;
}

#text-container {
  font-family: var(--font);
  background-color: var(--background-color);
  color: var(--text-color);
  line-height: var(--line-height);
}

.center-row {
  margin-bottom: calc(var(--section-spacing) * 1px);
  font-weight: var(--font-weight);
  opacity: var(--text-opacity);
}

.epub-reader .center-row {
  white-space: normal !important;
}

.reader-pages-wrap--paged {
  position: relative;
  width: var(--reader-page-width);
  height: 100%;
  flex: none;
}

.reader-paged-container {
  overflow: hidden !important;
  scrollbar-width: none;
}

.reader-paged-container::-webkit-scrollbar {
  display: none;
}

.reader-pages--paged {
  position: absolute;
  top: 0;
  left: 0;
  width: var(--reader-page-width);
  height: 100%;
  margin-right: var(--reader-page-gap);
  column-width: var(--reader-page-width);
  column-gap: var(--reader-page-gap);
  column-fill: auto;
}

.reader-pages-end-spacer {
  position: absolute;
  top: 0;
  height: 1px;
  pointer-events: none;
}

.reader-page-image {
  width: 100%;
  max-height: 100%;
  break-inside: avoid;
  object-fit: contain;
}
</style>
