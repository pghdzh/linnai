<template>
  <section
    class="cantarella-player"
    @keydown.space.prevent="onSpace"
    tabindex="0"
    ref="rootEl"
    aria-label="琳奈 音乐播放器"
  >
    <div class="stage">
      <!-- 左侧：封面与控制 -->
      <div class="left" role="region" aria-label="播放器控制区">
        <div class="cover" :style="coverStyle">
          <!-- video 作为纯装饰性背景，屏读器隐藏 -->

          <img
            class="video-background"
            :class="videoClass"
            :src="videoSrc"
            alt=""
          />
          <!-- 加载遮罩 -->
          <div v-if="loadingAudio" class="loading-overlay" aria-hidden="true">
            <div class="spinner" />
            <div class="loading-text">加载中…</div>
          </div>
        </div>

        <div class="controls">
          <div class="title" :title="current?.title || '未选择曲目'">
            {{ current?.title || "未选择曲目" }}
          </div>

          <div class="meta">
            <span class="time">{{ formatTime(currentTime) }}</span>
            <span class="divider">/</span>
            <span class="time">{{ formatTime(duration) }}</span>
          </div>

          <!-- 进度条（Pointer 支持）-->
          <div
            class="progress-wrap"
            ref="progressWrap"
            @click="seekByClick"
            @pointerdown.prevent="onPointerDownProgress"
            role="slider"
            :aria-valuemin="0"
            :aria-valuemax="duration"
            :aria-valuenow="currentTime"
            aria-label="进度条"
          >
            <div class="progress-bar">
              <div
                class="progress"
                :style="{ width: progressPercent + '%' }"
              ></div>
            </div>
            <div
              class="progress-handle"
              :style="{ left: progressPercent + '%' }"
              aria-hidden="true"
            ></div>
          </div>

          <!-- 控件行 -->
          <div class="btns">
            <button class="icon" @click="prev" aria-label="上一首">⟵</button>

            <button
              class="play"
              @click="togglePlay"
              :aria-pressed="playing"
              :aria-label="playing ? '暂停' : '播放'"
            >
              <span v-if="!playing">▶</span>
              <span v-else>▌▌</span>
            </button>

            <button class="icon" @click="next" aria-label="下一首">⟶</button>

            <div class="modes" role="group" aria-label="播放模式">
              <button
                :class="{ active: shuffle }"
                @click="toggleShuffle"
                title="随机播放"
              >
                🔀
              </button>
              <button
                :class="{ active: repeatMode !== 'off' }"
                @click="toggleRepeat"
                title="循环模式"
              >
                🔁
              </button>
            </div>

            <div class="volume" aria-label="音量控制">
              <input
                type="range"
                min="0"
                max="1"
                step="0.01"
                v-model.number="volume"
                aria-label="音量"
              />
            </div>
          </div>

          <div v-if="errorMessage" class="error-msg" role="status">
            {{ errorMessage }}
          </div>
        </div>
      </div>

      <!-- 右侧：播放列表 -->
      <div
        class="right"
        :class="{ collapsed: !playlistOpen && isMobile }"
        role="region"
        aria-label="播放列表"
      >
        <div class="playlist-header">
          <div class="left-head">
            <h3>播放列表</h3>
            <!-- 文本展开/收起按钮（替换文件夹图标） -->
            <button
              class="toggle-list-text"
              @click="togglePlaylist"
              :title="playlistOpen ? '收起播放列表' : '展开播放列表'"
            >
              {{ playlistOpen ? "收起" : "展开" }}
            </button>
            <div class="api-hint">
              {{ loading ? "加载中…" : list.length ? "" : "目录为空" }}
            </div>
          </div>

          <div class="search-wrap">
            <input
              v-model="searchTerm"
              @input="onSearchInput"
              placeholder="搜索曲名..."
              aria-label="搜索曲目"
            />
            <button
              v-if="searchTerm"
              class="clear"
              @click="clearSearch"
              aria-label="清除搜索"
            >
              ✕
            </button>
          </div>
        </div>

        <div class="list-area">
          <div v-if="loading" class="list-loading">
            <div class="small-spinner" />
            加载目录...
          </div>

          <ul class="playlist" role="list">
            <li
              v-for="(item, idx) in filteredList"
              :key="item.name || idx"
              :class="{ active: idx === index }"
              @click="selectTrack(idx)"
              tabindex="0"
              @keyup.enter="selectTrack(idx)"
              role="listitem"
              :aria-current="idx === index ? 'true' : 'false'"
            >
              <div class="left-col">
                <div class="dot" aria-hidden="true"></div>
                <!-- 尽量显示完整名称：允许换行，窄屏时限制为两行 -->
                <div class="title" :title="item.title">{{ item.title }}</div>
              </div>
              <div class="right-col">
                <div class="len">
                  {{ item.duration ? formatTime(item.duration) : "--:--" }}
                </div>
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>

    <!-- audio 元素 -->
    <audio
      ref="audioRef"
      @timeupdate="onTimeUpdate"
      @ended="onEnded"
      @loadedmetadata="onLoadedMetadata"
      @error="onAudioError"
      preload="metadata"
    ></audio>
  </section>
</template>

<script setup lang="ts">
import {
  ref,
  computed,
  onMounted,
  onBeforeUnmount,
  watch,
  nextTick,
} from "vue";
import { getMusicList, getMusicUrl } from "@/api/modules/music"; // 请确认路径

type MusicItem = {
  name: string;
  title: string;
  url?: string;
  duration?: number | null;
};

const list = ref<MusicItem[]>([]);
const loading = ref(false);
const index = ref<number>(-1);
const playing = ref(false);
const audioRef = ref<HTMLAudioElement | null>(null);
const currentTime = ref<number>(0);
const duration = ref<number>(0);
const volume = ref<number>(
  Number(localStorage.getItem("cantarella_volume") ?? 0.8)
);
const shuffle = ref<boolean>(false);
const repeatMode = ref<"off" | "one" | "all">("off");

const rootEl = ref<HTMLElement | null>(null);
const progressWrap = ref<HTMLElement | null>(null);
const dragging = ref(false);
const playlistOpen = ref(true);
const errorMessage = ref<string | null>(null);
const loadingAudio = ref(false);

// 根据窗口宽度判断移动端
const isMobile = ref<boolean>(window.innerWidth <= 920);
window.addEventListener("resize", () => {
  isMobile.value = window.innerWidth <= 920;
});

// 随机选择视频源（mp1/mp2 里）
const videoSrc = ref("");
const videoClass = ref(""); // "landscape" or "portrait"

// 搜索相关
const searchTerm = ref("");
let searchTimer: any = null;
const searchDebounceMs = 240;

// 当前曲目与进度计算
const current = computed(() =>
  index.value >= 0 && list.value[index.value] ? list.value[index.value] : null
);
const progressPercent = computed(() =>
  duration.value
    ? Math.min(100, Math.max(0, (currentTime.value / duration.value) * 100))
    : 0
);

// 封面渐变（琳奈风格）
const coverStyle = computed(() => {
  const t = current.value?.title || "cantarella";
  let hash = 0;
  for (let i = 0; i < t.length; i++)
    hash = (hash << 5) - hash + t.charCodeAt(i);
  const r1 = (Math.abs(hash) % 120) + 40;
  const r2 = (Math.abs(hash * 3) % 120) + 40;
  return {
    background: `radial-gradient(circle at 28% 28%, rgba(95,224,255,0.06), transparent 12%), linear-gradient(135deg, rgba(${r1},${r2},255,0.08), rgba(111,92,230,0.08))`,
  };
});

// 过滤后的列表（基于搜索）
const filteredList = computed(() => {
  const term = (searchTerm.value || "").trim().toLowerCase();
  if (!term) return list.value;
  return list.value.filter((i) => (i.title || "").toLowerCase().includes(term));
});

// 获取列表
async function fetchList() {
  loading.value = true;
  try {
    const res = await getMusicList();
    const items =
      res?.ok && Array.isArray(res.list)
        ? res.list
        : Array.isArray(res)
        ? res
        : res?.list ?? [];
    list.value = items.map((it: any) => ({
      name: it.name,
      title: it.title ?? (it.name ? it.name.replace(/\.mp3$/i, "") : "未知"),
      url: getMusicUrl(it.name),
      duration: null,
    }));
  } catch (e) {
    console.error("获取音乐列表失败", e);
    list.value = [];
    errorMessage.value = "加载目录失败";
  } finally {
    loading.value = false;
  }
}

// 设置并预检音源
async function safeSetSrc(url: string) {
  const a = audioRef.value!;
  errorMessage.value = null;
  loadingAudio.value = true;
  try {
    try {
      const head = await fetch(url, { method: "HEAD" });
      if (!head.ok) throw new Error(`资源响应 ${head.status}`);
      const ct = head.headers.get("content-type") || "";
      if (!ct.includes("audio")) {
        console.warn("content-type 不是 audio:", ct);
      }
    } catch (e) {
      // 忽略 HEAD 失败
    }
    a.src = url;
    a.load();
  } catch (err) {
    console.error("设置音源失败", err);
    errorMessage.value = "无法加载音频资源";
    throw err;
  } finally {
    // loadingAudio 会在 loadedmetadata 或 error 中被关闭
  }
}

async function loadCurrent(doPlay = false) {
  const a = audioRef.value;
  const curr = current.value;
  if (!a || !curr) return;
  a.pause();
  duration.value = 0;
  currentTime.value = 0;
  try {
    await safeSetSrc(curr.url || getMusicUrl(curr.name));
    if (doPlay) await play();
  } catch {
    playing.value = false;
    loadingAudio.value = false;
  }
}

async function play() {
  const a = audioRef.value;
  if (!a) return;
  try {
    await a.play();
    playing.value = true;
    errorMessage.value = null;
  } catch (e: any) {
    console.warn("播放失败", e);
    playing.value = false;
    errorMessage.value = "播放被浏览器阻止或资源不可用";
  }
}
function pause() {
  audioRef.value?.pause();
  playing.value = false;
}
function togglePlay() {
  if (!audioRef.value) return;
  if (playing.value) pause();
  else play();
}

function selectTrack(i: number) {
  if (i < 0 || i >= list.value.length) return;
  index.value = i;
  loadCurrent(true);
}

// 音频事件
function onTimeUpdate(e: Event) {
  const t = e.target as HTMLAudioElement;
  currentTime.value = t.currentTime || 0;
}
function onLoadedMetadata(e: Event) {
  const t = e.target as HTMLAudioElement;
  duration.value = isFinite(t.duration) ? t.duration : 0;
  if (current.value && !current.value.duration)
    current.value.duration = duration.value;
  loadingAudio.value = false;
}
function onEnded() {
  loadingAudio.value = false;
  if (repeatMode.value === "one") {
    if (audioRef.value) {
      audioRef.value.currentTime = 0;
      play();
    }
    return;
  }
  if (shuffle.value) {
    playRandom();
    return;
  }
  if (index.value < list.value.length - 1) selectTrack(index.value + 1);
  else {
    if (repeatMode.value === "all") selectTrack(0);
    else playing.value = false;
  }
}
function onAudioError(e: Event) {
  const a = audioRef.value;
  console.error("audio error", a?.error);
  errorMessage.value = "音频播放出错";
  playing.value = false;
  loadingAudio.value = false;
}

// 上一/下一/随机
function next() {
  if (!list.value.length) return;
  if (shuffle.value) {
    playRandom();
    return;
  }
  if (index.value < list.value.length - 1) selectTrack(index.value + 1);
  else if (repeatMode.value === "all") selectTrack(0);
}
function prev() {
  if (!audioRef.value) return;
  if (audioRef.value.currentTime > 4) {
    audioRef.value.currentTime = 0;
    return;
  }
  if (index.value > 0) selectTrack(index.value - 1);
  else if (repeatMode.value === "all") selectTrack(list.value.length - 1);
}
function playRandom() {
  if (!list.value.length) return;
  if (list.value.length === 1) {
    selectTrack(0);
    return;
  }
  let i = index.value;
  while (i === index.value) i = Math.floor(Math.random() * list.value.length);
  selectTrack(i);
}

// 进度条：点击 & 拖拽
function seekByClick(e: MouseEvent | TouchEvent) {
  if (!progressWrap.value || !duration.value || !audioRef.value) return;
  const rect = progressWrap.value.getBoundingClientRect();
  const clientX =
    (e as MouseEvent).clientX ?? (e as TouchEvent).touches?.[0]?.clientX;
  if (clientX == null) return;
  const x = Math.min(Math.max(0, clientX - rect.left), rect.width);
  const ratio = x / rect.width;
  audioRef.value.currentTime = ratio * duration.value;
  currentTime.value = audioRef.value.currentTime;
}
function onPointerDownProgress(e: PointerEvent) {
  if (!progressWrap.value || !audioRef.value || !duration.value) return;
  dragging.value = true;
  (e.target as Element).setPointerCapture?.(e.pointerId);
  window.addEventListener("pointermove", onPointerMoveProgress);
  window.addEventListener("pointerup", onPointerUpProgress);
  handlePointer(e);
}
function onPointerMoveProgress(e: PointerEvent) {
  handlePointer(e);
}
function onPointerUpProgress(e: PointerEvent) {
  dragging.value = false;
  window.removeEventListener("pointermove", onPointerMoveProgress);
  window.removeEventListener("pointerup", onPointerUpProgress);
}
function handlePointer(e: PointerEvent) {
  if (!progressWrap.value || !audioRef.value || !duration.value) return;
  const rect = progressWrap.value.getBoundingClientRect();
  const x = Math.min(Math.max(0, e.clientX - rect.left), rect.width);
  const ratio = x / rect.width;
  audioRef.value.currentTime = ratio * duration.value;
  currentTime.value = audioRef.value.currentTime;
}

// 音量持久化
watch(volume, (v) => {
  if (audioRef.value) audioRef.value.volume = v;
  localStorage.setItem("cantarella_volume", String(v));
});

// 模式切换
function toggleShuffle() {
  shuffle.value = !shuffle.value;
}
function toggleRepeat() {
  if (repeatMode.value === "off") repeatMode.value = "all";
  else if (repeatMode.value === "all") repeatMode.value = "one";
  else repeatMode.value = "off";
}

// 键盘空格
function onSpace() {
  if (
    document.activeElement &&
    ["INPUT", "TEXTAREA"].includes(document.activeElement.tagName)
  )
    return;
  togglePlay();
}

// 切换播放列表（文字）
function togglePlaylist() {
  playlistOpen.value = !playlistOpen.value;
  if (playlistOpen.value)
    nextTick(() => {
      const el = document.querySelector(".playlist li.active");
      el?.scrollIntoView({ block: "center", behavior: "smooth" });
    });
}

// 搜索防抖
function onSearchInput() {
  if (searchTimer) clearTimeout(searchTimer);
  searchTimer = setTimeout(() => {
    // 过滤由 computed filteredList 完成
    searchTimer = null;
  }, searchDebounceMs);
}
function clearSearch() {
  searchTerm.value = "";
}

// 格式化时间
function formatTime(sec?: number) {
  if (!sec || !isFinite(sec)) return "--:--";
  const s = Math.floor(sec % 60);
  const m = Math.floor(sec / 60);
  return `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
}

// 生命周期：绑定 audio ref、初始化列表和 videoSrc
onMounted(async () => {
  audioRef.value =
    (document.querySelector(".cantarella-player audio") as HTMLAudioElement) ??
    null;
  if (audioRef.value) audioRef.value.volume = volume.value;

  // 设置 videoSrc 与 class：桌面优先横屏(mp1), 移动优先竖屏(mp2)
  const isM = isMobile.value;
  const folder = isM ? "/mp2" : "/mp1";
  // 随机选择 1..4，如果没有资源请保证路径存在
  const idx = Math.floor(Math.random() * 2) + 1;
  videoSrc.value = `${folder}/1 (${idx}).webp`;
  videoClass.value = isM ? "landscape" : "portrait";

  await fetchList();

  window.addEventListener("keydown", globalKeydown);
});

onBeforeUnmount(() => {
  window.removeEventListener("keydown", globalKeydown);
});

// 全局键盘
function globalKeydown(e: KeyboardEvent) {
  if (e.code === "Space") {
    if (
      document.activeElement &&
      ["INPUT", "TEXTAREA"].includes(document.activeElement.tagName)
    )
      return;
    e.preventDefault();
    togglePlay();
  } else if (e.code === "Escape") {
    pause();
  }
}
</script>

<style scoped lang="scss">
@use "sass:color";

/* ========== 琳奈风格变量 ========== */
$mint-start: #e9fffb; // 顶部高光（偏纸感）
$mint-end: #d7fff6; // 主体柔和渐变
$mint-core: #3fcbb7; // 薄荷主色（标识）
$seafoam: #9feee2; // 柔光
$coral-accent: #ff9bbf; // 珊瑚点缀（口香糖粉）
$pearl: #ffffff; // 珠光高光
$text-deep: #053938; // 主文字（浅底上）
$text-muted: rgba(5, 57, 56, 0.62);
$glass-border: rgba(63, 210, 187, 0.08);
$soft-shadow: rgba(6, 29, 29, 0.06);
$holo-grad: linear-gradient(90deg, #9be8d8 0%, #b6f0ff 55%, #ffd1ea 100%);

/* 基础动画 */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* ========== 页面基底（琳奈风格） ========== */
.cantarella-player {
  padding: 20px;
  min-height: 100vh;
  background: linear-gradient(180deg, $mint-start 0%, $mint-end 100%);
  color: $text-deep;
  padding-top: 84px;
  font-family: "Noto Sans SC", "Inter", system-ui, -apple-system, "Segoe UI",
    Roboto, Arial;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  position: relative;
  overflow: hidden;

  &:focus {
    outline: none;
  }

  /* 全息光线纹理 */
  &::before {
    content: "";
    position: fixed;
    inset: 0;
    background: radial-gradient(
        ellipse at 20% 15%,
        rgba($mint-core, 0.1) 0%,
        transparent 40%
      ),
      radial-gradient(
        ellipse at 80% 85%,
        rgba($coral-accent, 0.08) 0%,
        transparent 40%
      ),
      repeating-linear-gradient(
        45deg,
        transparent,
        transparent 2px,
        rgba($pearl, 0.1) 2px,
        rgba($pearl, 0.1) 4px
      );
    z-index: 0;
    pointer-events: none;
    mix-blend-mode: overlay;
  }
}

/* 主区域布局 */
.stage {
  display: flex;
  gap: 28px;
  max-width: 1200px;
  margin: 0 auto;
  align-items: flex-start;
  z-index: 6;
  position: relative;

  @media (max-width: 920px) {
    flex-direction: column;
    gap: 20px;
  }
}

/* 左侧卡片：珠光玻璃质感 */
.left {
  width: 480px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.95) 0%,
    rgba($mint-start, 0.8) 100%
  );
  border: 1px solid rgba($pearl, 0.8);
  border-radius: 24px;
  padding: 24px;
  box-shadow: 0 20px 60px rgba(5, 57, 56, 0.12),
    0 8px 32px rgba($pearl, 0.5) inset;
  position: relative;
  min-height: 420px;
  transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);

  @media (max-width: 920px) {
    width: 100%;
    min-height: auto;
  }

  @media (max-width: 480px) {
    padding: 20px;
    border-radius: 20px;
  }
}

/* cover 区：珠光画框 */
.cover {
  width: 100%;
  height: 320px;
  border-radius: 20px;
  background: linear-gradient(
    135deg,
    rgba($mint-core, 0.1),
    rgba($coral-accent, 0.05)
  );
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  position: relative;
  box-shadow: inset 0 2px 8px rgba($pearl, 0.6),
    inset 0 -4px 12px rgba(5, 57, 56, 0.1);
  border: 1px solid rgba($pearl, 0.8);

  @media (max-width: 768px) {
    height: 240px;
  }

  @media (max-width: 480px) {
    height: 200px;
    border-radius: 16px;
  }
}

/* 视频背景控制 */
.video-background {
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.9;
  transform: scale(1.02);
  filter: saturate(1.1) contrast(1.05) brightness(1.1);
  border-radius: 18px;
}
.video-background.landscape {
  aspect-ratio: 16/9;
}
.video-background.portrait {
  aspect-ratio: 9/16;
  width: auto;
  height: 120%;
}

/* 加载遮罩（薄荷色） */
.loading-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.9) 0%,
    rgba($mint-start, 0.7) 100%
  );
  border-radius: 20px;
  z-index: 8;
}
.spinner,
.small-spinner {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 4px solid rgba($mint-core, 0.1);
  border-top-color: $mint-core;
  animation: spin 1s linear infinite;
}
.small-spinner {
  width: 24px;
  height: 24px;
  border-width: 3px;
  border-top-color: $coral-accent;
  margin-right: 12px;
}
.loading-text {
  margin-top: 12px;
  color: $text-deep;
  font-weight: 700;
  font-size: 16px;
}

/* 控件区域 */
.controls {
  margin-top: 24px;
}
.title {
  font-size: 20px;
  font-weight: 900;
  color: $text-deep;
  letter-spacing: 0.2px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  padding-bottom: 8px;
  border-bottom: 2px solid rgba($mint-core, 0.1);
}
.meta {
  margin-top: 12px;
  font-size: 14px;
  color: $text-muted;
  display: flex;
  gap: 8px;
  align-items: center;
  font-weight: 600;
}

/* 进度条：薄荷色主题 */
.progress-wrap {
  margin-top: 24px;
  cursor: pointer;
  touch-action: none;
  position: relative;

  &:hover {
    .progress-handle {
      opacity: 1;
      transform: translateX(-50%) scale(1.2);
    }
  }
}
.progress-bar {
  height: 12px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.8) 0%,
    rgba($mint-start, 0.6) 100%
  );
  border-radius: 12px;
  overflow: hidden;
  position: relative;
  border: 1px solid rgba($pearl, 0.8);
  box-shadow: inset 0 2px 8px rgba($pearl, 0.5),
    inset 0 -1px 4px rgba(5, 57, 56, 0.05);
}
.progress {
  height: 100%;
  width: 0%;
  background: linear-gradient(90deg, $mint-core 0%, $seafoam 100%);
  box-shadow: inset 0 4px 12px rgba($pearl, 0.3),
    0 2px 8px rgba($mint-core, 0.2);
  transition: width 120ms linear;
  border-radius: 12px;
}
.progress-handle {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: $pearl;
  transform: translateX(-50%);
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%);
  box-shadow: 0 8px 24px rgba(5, 57, 56, 0.2),
    0 4px 12px rgba($pearl, 0.6) inset, 0 0 0 2px $mint-core;
  border: 1px solid rgba($pearl, 0.9);
  opacity: 0;
  transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
  z-index: 2;
}

/* 按钮组 */
.btns {
  margin-top: 24px;
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  align-items: center;
}
.icon,
.play {
  border: none;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.9) 0%,
    rgba($mint-start, 0.7) 100%
  );
  color: $text-deep;
  font-size: 20px;
  cursor: pointer;
  padding: 12px;
  border-radius: 16px;
  transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
  border: 1px solid rgba($pearl, 0.8);
  box-shadow: 0 6px 20px rgba(5, 57, 56, 0.1), 0 2px 8px rgba($pearl, 0.5) inset;
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 52px;
  min-height: 52px;

  &:hover {
    transform: translateY(-4px) scale(1.05);
    box-shadow: 0 12px 32px rgba(5, 57, 56, 0.15),
      0 4px 16px rgba($pearl, 0.6) inset;
  }

  &:active {
    transform: translateY(-1px) scale(1.02);
  }
}
.play {
  background: linear-gradient(
    135deg,
    $mint-core 0%,
    color.adjust($mint-core, $lightness: 10%) 100%
  );
  color: $pearl;
  font-size: 24px;
  padding: 16px;
  border-radius: 20px;
  box-shadow: 0 10px 32px rgba($mint-core, 0.25),
    0 4px 16px rgba($pearl, 0.5) inset;

  &:hover {
    box-shadow: 0 16px 48px rgba($mint-core, 0.35),
      0 8px 24px rgba($pearl, 0.6) inset;
  }
}

.modes {
  display: flex;
  gap: 8px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.8) 0%,
    rgba($mint-start, 0.6) 100%
  );
  border-radius: 16px;
  padding: 8px;
  border: 1px solid rgba($pearl, 0.8);

  button {
    background: transparent;
    border: 1px solid rgba($pearl, 0.8);
    padding: 10px 14px;
    border-radius: 12px;
    cursor: pointer;
    color: $text-muted;
    font-size: 18px;
    transition: all 300ms ease;

    &:hover {
      transform: translateY(-2px);
      background: rgba($pearl, 0.9);
    }

    &.active {
      background: linear-gradient(
        135deg,
        rgba($mint-core, 0.9) 0%,
        rgba($seafoam, 0.8) 100%
      );
      border-color: rgba($mint-core, 0.5);
      color: $pearl;
      box-shadow: 0 4px 16px rgba($mint-core, 0.2),
        0 2px 8px rgba($pearl, 0.5) inset;
    }
  }
}

.volume {
  display: flex;
  align-items: center;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.8) 0%,
    rgba($mint-start, 0.6) 100%
  );
  border-radius: 20px;
  padding: 8px 16px;
  border: 1px solid rgba($pearl, 0.8);

  input[type="range"] {
    width: 120px;
    height: 6px;
    -webkit-appearance: none;
    appearance: none;
    background: linear-gradient(90deg, $mint-core, $seafoam);
    border-radius: 3px;
    outline: none;

    &::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: $pearl;
      cursor: pointer;
      border: 2px solid $mint-core;
      box-shadow: 0 4px 12px rgba(5, 57, 56, 0.2),
        0 2px 8px rgba($pearl, 0.5) inset;
    }

    &::-moz-range-thumb {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: $pearl;
      cursor: pointer;
      border: 2px solid $mint-core;
      box-shadow: 0 4px 12px rgba(5, 57, 56, 0.2),
        0 2px 8px rgba($pearl, 0.5) inset;
    }
  }
}

.toggle-list-text {
  padding: 10px 16px;
  border-radius: 16px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.9) 0%,
    rgba($mint-start, 0.7) 100%
  );
  border: 1px solid rgba($pearl, 0.8);
  color: $text-deep;
  cursor: pointer;
  font-weight: 700;
  font-size: 14px;
  transition: all 300ms ease;
  display: none;

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(5, 57, 56, 0.1),
      0 2px 8px rgba($pearl, 0.5) inset;
  }

  @media (max-width: 920px) {
    display: block;
  }
}

/* 错误提示（珊瑚色） */
.error-msg {
  margin-top: 16px;
  color: $coral-accent;
  font-weight: 700;
  font-size: 14px;
  padding: 12px 16px;
  background: rgba($coral-accent, 0.1);
  border-radius: 16px;
  border: 1px solid rgba($coral-accent, 0.2);
}

/* 右侧列表（珠光玻璃） */
.right {
  flex: 1;
  max-height: 68vh;
  overflow: hidden;
  border-radius: 24px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.95) 0%,
    rgba($mint-start, 0.8) 100%
  );
  border: 1px solid rgba($pearl, 0.8);
  padding: 24px;
  box-shadow: 0 20px 60px rgba(5, 57, 56, 0.12),
    0 8px 32px rgba($pearl, 0.5) inset;
  display: flex;
  flex-direction: column;
  transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);

  @media (max-width: 920px) {
    width: 100%;
    max-height: none;
  }

  @media (max-width: 480px) {
    padding: 20px;
    border-radius: 20px;
  }
}

/* 折叠态 */
.right.collapsed {
  max-height: 64px;

  @media (max-width: 920px) {
    max-height: 60px;
  }
}

/* header */
.playlist-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  gap: 16px;
  padding-bottom: 20px;
  border-bottom: 1px solid rgba($mint-core, 0.1);

  @media (max-width: 768px) {
    flex-direction: column;
    align-items: stretch;
    gap: 16px;
  }
}
.left-head {
  display: flex;
  gap: 16px;
  align-items: center;

  h3 {
    margin: 0;
    color: $text-deep;
    font-weight: 900;
    font-size: 22px;
    background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
  }
}
.api-hint {
  color: $text-muted;
  font-size: 14px;
  font-weight: 600;
}

/* 搜索 */
.search-wrap {
  display: flex;
  align-items: center;
  gap: 8px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.9) 0%,
    rgba($mint-start, 0.7) 100%
  );
  border-radius: 20px;
  padding: 8px 16px;
  border: 1px solid rgba($pearl, 0.8);

  input {
    padding: 10px 16px;
    border-radius: 16px;
    border: none;
    background: transparent;
    color: $text-deep;
    width: 240px;
    font-size: 15px;
    outline: none;

    &::placeholder {
      color: $text-muted;
    }

    &:focus {
      background: rgba($pearl, 0.5);
    }
  }

  .clear {
    background: transparent;
    border: none;
    color: $text-muted;
    cursor: pointer;
    font-size: 18px;
    width: 32px;
    height: 32px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    transition: all 300ms ease;

    &:hover {
      background: rgba($coral-accent, 0.1);
      color: $coral-accent;
    }
  }
}

/* 列表区域 */
.list-area {
  position: relative;
  flex: 1;
  overflow: hidden;
}
.list-loading {
  display: flex;
  align-items: center;
  gap: 12px;
  color: $text-muted;
  padding: 24px 0;
  font-weight: 600;
}

/* 播放列表 */
.playlist {
  list-style: none;
  padding: 0;
  margin: 0;
  overflow-y: auto;
  max-height: calc(68vh - 100px);

  &::-webkit-scrollbar {
    width: 8px;
  }

  &::-webkit-scrollbar-thumb {
    background: linear-gradient(
      135deg,
      rgba($mint-core, 0.4),
      rgba($seafoam, 0.3)
    );
    border-radius: 4px;
  }

  &::-webkit-scrollbar-track {
    background: rgba($mint-start, 0.2);
    border-radius: 4px;
  }

  @media (max-width: 920px) {
    max-height: 400px;
  }
}
.playlist li {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 16px;
  align-items: center;
  padding: 16px 20px;
  border-radius: 20px;
  cursor: pointer;
  transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.8) 0%,
    rgba($mint-start, 0.6) 100%
  );
  border: 1px solid rgba($pearl, 0.8);
  margin-bottom: 12px;

  &:last-child {
    margin-bottom: 0;
  }

  &:hover {
    transform: translateY(-4px) translateX(8px);
    box-shadow: 0 16px 48px rgba(5, 57, 56, 0.15),
      0 8px 24px rgba($pearl, 0.5) inset;
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.9) 0%,
      rgba($mint-start, 0.7) 100%
    );
  }
}

/* 选中态动效 */
.playlist li.active {
  background: linear-gradient(
    135deg,
    rgba($mint-core, 0.9) 0%,
    rgba($seafoam, 0.8) 100%
  );
  border: 1px solid rgba($mint-core, 0.5);
  box-shadow: 0 16px 48px rgba($mint-core, 0.25),
    0 8px 24px rgba($pearl, 0.6) inset;
  position: relative;
  animation: selected-glow 2s ease-in-out infinite;

  .dot {
    background: $pearl;
    box-shadow: 0 0 20px rgba($pearl, 0.8), 0 0 40px rgba($mint-core, 0.3);
  }

  .title,
  .len {
    color: $pearl;
  }
}

@keyframes selected-glow {
  0%,
  100% {
    box-shadow: 0 16px 48px rgba($mint-core, 0.25),
      0 8px 24px rgba($pearl, 0.6) inset;
  }
  50% {
    box-shadow: 0 24px 64px rgba($mint-core, 0.35),
      0 12px 32px rgba($pearl, 0.7) inset;
  }
}

/* 左列内容 */
.left-col {
  display: flex;
  gap: 16px;
  align-items: center;
  min-width: 0;
}
.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: linear-gradient(135deg, $mint-core, $seafoam);
  box-shadow: 0 4px 12px rgba($mint-core, 0.3),
    0 2px 8px rgba($pearl, 0.5) inset;
  flex: 0 0 auto;
  transition: all 300ms ease;
}
.title {
  font-weight: 700;
  color: $text-deep;
  overflow-wrap: anywhere;
  max-width: 100%;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  text-overflow: ellipsis;
  line-height: 1.5;
}

/* 时长/右列 */
.len {
  color: $text-muted;
  font-weight: 700;
  min-width: 60px;
  text-align: right;
  font-size: 14px;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .stage {
    padding: 0 16px;
  }

  .playlist-header {
    flex-direction: column;
    align-items: stretch;
  }

  .search-wrap input {
    width: 100%;
  }

  .btns {
    justify-content: center;
  }

  .volume input[type="range"] {
    width: 100px;
  }
}

@media (max-width: 480px) {
  .cantarella-player {
    padding: 16px;
    padding-top: 72px;
  }

  .left,
  .right {
    padding: 20px;
  }

  .title {
    font-size: 18px;
  }

  .play {
    min-width: 48px;
    min-height: 48px;
    font-size: 20px;
  }

  .modes button {
    padding: 8px 12px;
    font-size: 16px;
  }
}
</style>