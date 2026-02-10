<template>
  <section class="voice-gallery">
    <div class="bg-carousel" aria-hidden="true">
      <transition-group name="bg-fade" tag="div" class="bg-layer">
        <img
          v-for="(src, idx) in activeImages"
          :key="`bg-${idx}-${isMobile ? 'm' : 'd'}`"
          :src="src"
          :class="['bg-img', { active: idx === currentIndex }]"
          alt=""
        />
      </transition-group>
    </div>

    <div class="vg__wrap">
      <header class="vg__header">
        <div class="logo">
          <div class="title-group">
            <h1 class="title">琳奈 · 语音馆</h1>
            <p class="subtitle">和琳奈对话有概率解锁语音彩蛋哦</p>
          </div>
        </div>
      </header>

      <!-- 列表（已解锁放前，未解锁放后） -->
      <ul class="vg__list" role="list">
        <li
          v-for="id in allVoiceIds"
          :key="id"
          class="vg__item"
          :class="{
            unlocked: isUnlocked(id),
            locked: !isUnlocked(id),
            playing: id === currentId,
          }"
        >
          <div class="item__left">
            <div class="index">{{ String(id).padStart(3, "0") }}</div>
            <div class="info">
              <div class="name">语音 {{ String(id).padStart(3, "0") }}</div>
              <div class="note" v-if="isUnlocked(id)">已解锁</div>
              <div class="note note--locked" v-else>未解锁</div>
            </div>
          </div>

          <div class="item__right">
            <button
              class="btn btn--icon"
              :disabled="!isUnlocked(id)"
              @click="playEntry(id)"
              :title="
                isUnlocked(id)
                  ? currentId === id && isPlaying
                    ? '暂停'
                    : '播放'
                  : '尚未解锁'
              "
            >
              <span v-if="!isUnlocked(id)">🔒</span>
              <span v-else-if="currentId === id && isPlaying">❚❚</span>
              <span v-else>▶</span>
            </button>

            <a
              v-if="isUnlocked(id)"
              :href="voicePath(id)"
              :download="`audio_${id}.mp3`"
              title="下载"
            >
              <el-button type="primary" :icon="Download" circle />
            </a>
            <span v-else class="btn btn--hint" aria-hidden="true">—</span>
          </div>
        </li>
      </ul>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount, watch } from "vue";
import { Download } from "@element-plus/icons-vue";
/* ================== 配置 ================== */
const TOTAL_VOICES = 19; // 语音总数，按实际替换
const BG_INTERVAL_MS = 4500; // 背景切换间隔（毫秒）
const MOBILE_BREAKPOINT = 720; // 小于这个宽度视为移动端
/* ========================================= */

/* ========== 导入图片资源（Vite：eager） ========== */
/* 横图（用于 PC） */
const modules: Record<string, any> = import.meta.glob(
  "@/assets/images1/*.{jpg,png,jpeg,webp}",
  { eager: true }
);
const allSrcs: string[] = Object.values(modules).map(
  (m: any) => m.default || m
);

/* 竖图（用于移动端） */
const modules2: Record<string, any> = import.meta.glob(
  "@/assets/images2/*.{jpg,png,jpeg,webp}",
  { eager: true }
);
const allSrcs2: string[] = Object.values(modules2).map(
  (m: any) => m.default || m
);

/* 简单洗牌函数 */
function shuffle<T>(arr: T[]) {
  const a = arr.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

/* 随机取 5 张（若不足 5 张则全部） */
const randomFive = ref<string[]>(
  shuffle(allSrcs).slice(0, Math.min(5, allSrcs.length))
);
const randomFive2 = ref<string[]>(
  shuffle(allSrcs2).slice(0, Math.min(5, allSrcs2.length))
);

/* 轮播索引（共享，但 index 会根据 activeImages 长度做取模） */
const currentIndex = ref(0);
let imgTimer: number | null = null;

/* ========== 设备判断（响应式） ========== */
const isMobile = ref(window.innerWidth < MOBILE_BREAKPOINT);
function handleResize() {
  const nowMobile = window.innerWidth < MOBILE_BREAKPOINT;
  if (nowMobile !== isMobile.value) {
    isMobile.value = nowMobile;
    // 切换图片组时重置索引以避免越界
    currentIndex.value = 0;
  }
}

/* activeImages 根据 isMobile 返回对应数组 */
const activeImages = computed(() =>
  isMobile.value ? randomFive2.value : randomFive.value
);
/* ========== 语音列表与播放逻辑 ========== */

/* 已解锁集合（由 localStorage.triggeredVoices 提供，数组） */
const unlockedSet = ref<Set<number>>(new Set<number>());

function loadUnlocked() {
  try {
    const raw = localStorage.getItem("triggeredVoices") || "[]";
    const arr = JSON.parse(raw);
    const s = new Set<number>();
    if (Array.isArray(arr)) {
      arr.forEach((v: any) => {
        const n = Number(v);
        if (!Number.isNaN(n)) s.add(n);
      });
    }
    unlockedSet.value = s;
  } catch (e) {
    console.warn("读取 triggeredVoices 失败", e);
    unlockedSet.value = new Set<number>();
  }
}

/* 生成所有 id，并保持已解锁在前、未解锁在后 */
const allIds = Array.from({ length: TOTAL_VOICES }, (_, i) => i);
const allVoiceIds = computed(() => {
  const unlocked = Array.from(unlockedSet.value)
    .filter((n) => allIds.includes(n))
    .sort((a, b) => a - b);
  const locked = allIds.filter((id) => !unlockedSet.value.has(id));
  return [...unlocked, ...locked];
});

/* audio 单例 */
let currentAudio: HTMLAudioElement | null = null;
const currentId = ref<number | null>(null);
const isPlaying = ref(false);
const currentTime = ref(0);
const currentDuration = ref(0);

function createAudio(src?: string) {
  destroyAudio();
  currentAudio = new Audio();
  currentAudio.preload = "auto";
  if (src) currentAudio.src = src;
  currentAudio.addEventListener("timeupdate", onTimeUpdate);
  currentAudio.addEventListener("loadedmetadata", onLoadedMeta);
  currentAudio.addEventListener("ended", onEnded);
  currentAudio.addEventListener("error", onAudioError);
}
function destroyAudio() {
  if (!currentAudio) return;
  try {
    currentAudio.pause();
    currentAudio.removeEventListener("timeupdate", onTimeUpdate);
    currentAudio.removeEventListener("loadedmetadata", onLoadedMeta);
    currentAudio.removeEventListener("ended", onEnded);
    currentAudio.removeEventListener("error", onAudioError);
    currentAudio.src = "";
  } catch (e) {}
  currentAudio = null;
}
function onTimeUpdate() {
  if (currentAudio) currentTime.value = currentAudio.currentTime || 0;
}
function onLoadedMeta() {
  if (currentAudio) currentDuration.value = currentAudio.duration || 0;
}
function onEnded() {
  isPlaying.value = false; /* 不自动下一条 */
}
function onAudioError(e?: any) {
  console.error("audio error", e);
  isPlaying.value = false;
}

function voicePath(id: number) {
  return `/voice/audio (${id}).mp3`;
}
function isUnlocked(id: number) {
  return unlockedSet.value.has(id);
}

async function playEntry(id: number) {
  if (!isUnlocked(id)) return;
  // 同一条 -> 切换暂停/恢复
  if (currentId.value === id && isPlaying.value) {
    currentAudio?.pause();
    isPlaying.value = false;
    return;
  }
  if (currentId.value === id && !isPlaying.value && currentAudio) {
    try {
      await currentAudio.play();
      isPlaying.value = true;
    } catch (e) {
      console.warn(e);
    }
    return;
  }

  // 新条目
  currentId.value = id;
  createAudio(voicePath(id));
  try {
    await currentAudio!.play();
    isPlaying.value = true;
  } catch (e) {
    console.warn("播放被阻止或失败", e);
    isPlaying.value = false;
  }
}

/* ========== 背景轮播控制 ========== */
function startBgTimer() {
  stopBgTimer();
  imgTimer = window.setInterval(() => {
    const len = Math.max(1, activeImages.value.length);
    // 保证在当前 activeImages 长度范围内循环
    currentIndex.value = (currentIndex.value + 1) % len;
  }, BG_INTERVAL_MS);
}
function stopBgTimer() {
  if (imgTimer !== null) {
    clearInterval(imgTimer);
    imgTimer = null;
  }
}

/* 监听 storage 事件（跨 tab 更新） */
function onStorage(e: StorageEvent) {
  if (e.key === "triggeredVoices") loadUnlocked();
}

/* 生命周期 */
onMounted(() => {
  loadUnlocked();
  window.addEventListener("storage", onStorage);
  window.addEventListener("resize", handleResize);

  // 如果数组为空（没有图片），也避免报错：确保至少有一个占位空数组
  if (!randomFive.value.length && allSrcs.length)
    randomFive.value = shuffle(allSrcs).slice(0, Math.min(5, allSrcs.length));
  if (!randomFive2.value.length && allSrcs2.length)
    randomFive2.value = shuffle(allSrcs2).slice(
      0,
      Math.min(5, allSrcs2.length)
    );

  // 启动轮播
  startBgTimer();
});

onBeforeUnmount(() => {
  window.removeEventListener("storage", onStorage);
  window.removeEventListener("resize", handleResize);
  stopBgTimer();
  destroyAudio();
});

/* 监听 activeImages 长度变化（切换设备时重置 index 并保持循环） */
watch(activeImages, (nv) => {
  currentIndex.value = 0;
});
</script>

<style lang="scss" scoped>
/* 琳奈风格 — 泉光映影：薄荷 / 珊瑚 / 珠光全息 */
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
$holo-grad: linear-gradient(90deg, #68e4cb 0%, #6bdcf8 55%, #ffd1ea 100%);

/* 半透明变体 */
$mint-core-08: rgba(63, 203, 183, 0.08);
$mint-core-12: rgba(63, 203, 183, 0.12);
$mint-core-20: rgba(63, 203, 183, 0.2);
$mint-core-30: rgba(63, 203, 183, 0.3);
$coral-accent-08: rgba(255, 155, 191, 0.08);
$coral-accent-12: rgba(255, 155, 191, 0.12);
$coral-accent-20: rgba(255, 155, 191, 0.2);
$seafoam-10: rgba(159, 238, 226, 0.1);
$pearl-90: rgba(255, 255, 255, 0.9);
$pearl-80: rgba(255, 255, 255, 0.8);
$pearl-70: rgba(255, 255, 255, 0.7);
$pearl-60: rgba(255, 255, 255, 0.6);
$pearl-40: rgba(255, 255, 255, 0.4);
$text-deep-90: rgba(5, 57, 56, 0.9);
$text-deep-80: rgba(5, 57, 56, 0.8);
$text-deep-60: rgba(5, 57, 56, 0.6);

/* ====== 琳奈风格 · voice-gallery 薄荷珊瑚全息版 ====== */
.voice-gallery {
  position: relative;
  min-height: 560px;
  font-family: "PingFang SC", "Noto Sans SC", system-ui, -apple-system,
    "Segoe UI", Roboto, "Helvetica Neue", Arial;
  color: $text-deep;
  overflow: hidden;
  padding: 28px;
  padding-top: 80px;
  background: linear-gradient(
    135deg,
    $mint-start 0%,
    $mint-end 40%,
    $seafoam 100%
  );
  -webkit-font-smoothing: antialiased;

  /* 全息光效层 */
  &::before {
    content: "";
    position: absolute;
    inset: 0;
    z-index: 0;
    pointer-events: none;
    background: radial-gradient(
        600px 200px at 12% 10%,
        $seafoam-10,
        transparent 12%
      ),
      radial-gradient(420px 140px at 78% 18%, $coral-accent-08, transparent 12%),
      radial-gradient(
        300px 100px at 50% 90%,
        rgba(155, 232, 216, 0.15),
        transparent 10%
      );
    filter: blur(1px);
    mix-blend-mode: overlay;
  }

  /* 微妙的点状纹理 */
  &::after {
    content: "";
    position: fixed;
    inset: 0;
    background-image: radial-gradient(
        circle at 20% 30%,
        rgba(255, 255, 255, 0.03) 1px,
        transparent 1px
      ),
      radial-gradient(
        circle at 80% 70%,
        rgba(255, 255, 255, 0.02) 1px,
        transparent 1px
      );
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
    opacity: 0.5;
  }

  /* 背景轮播层 */
  .bg-carousel {
    position: absolute;
    inset: 0;
    z-index: 0;
    pointer-events: none;

    .bg-layer {
      position: absolute;
      inset: 0;
      overflow: hidden;

      .bg-img {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
        opacity: 0;
        transform: scale(1.02);
        transition: opacity 900ms ease, transform 900ms ease, filter 900ms ease;
        pointer-events: none;
        /* 薄荷珊瑚滤镜 */
        filter: brightness(0.9) contrast(1.1) saturate(1.2) hue-rotate(-5deg);
        mix-blend-mode: multiply;
      }

      .bg-img.active {
        opacity: 1;
        transform: scale(1);
        filter: brightness(1) contrast(1.1) saturate(1.3) hue-rotate(0deg);
      }
    }
  }

  /* 前景容器（珠光玻璃舞台） */
  .vg__wrap {
    position: relative;
    z-index: 2;
    max-width: 980px;
    margin: 0 auto;
    border-radius: 20px;
    padding: 24px;
    box-shadow: 0 20px 60px rgba(6, 29, 29, 0.12), inset 0 1px 0 $pearl,
      0 0 0 1px $glass-border;
    background: linear-gradient(135deg, $pearl-80, $pearl-60);
    border: 1px solid $glass-border;
    backdrop-filter: blur(1px) saturate(1.2);
  }

  /* 头部 */
  .vg__header {
    display: flex;
    gap: 12px;
    align-items: center;
    margin-bottom: 28px;

    .logo {
      display: flex;
      gap: 12px;
      align-items: center;

      /* 呼吸动画 */
      @keyframes mintBreathe {
        0% {
          transform: scale(1);
          opacity: 0.9;
          filter: drop-shadow(0 6px 18px rgba(63, 203, 183, 0.2));
        }
        50% {
          transform: scale(1.03);
          opacity: 1;
          filter: drop-shadow(0 18px 46px rgba(63, 203, 183, 0.3));
        }
        100% {
          transform: scale(1);
          opacity: 0.9;
          filter: drop-shadow(0 6px 18px rgba(63, 203, 183, 0.2));
        }
      }

      @keyframes bubbleFloat {
        0% {
          opacity: 0;
          transform: translateY(0) scale(0.9);
          filter: blur(0);
        }
        35% {
          opacity: 1;
          transform: translateY(-6px) scale(1.05);
          filter: blur(0.2px);
        }
        70% {
          opacity: 0.6;
          transform: translateY(-10px) scale(1.15);
          filter: blur(0.8px);
        }
        100% {
          opacity: 0;
          transform: translateY(-14px) scale(1.25);
          filter: blur(1.6px);
        }
      }

      .title-group {
        display: flex;
        flex-direction: column;

        .title {
          margin: 0;
          font-size: 2rem;
          font-weight: 900;
          background: $holo-grad;
          -webkit-background-clip: text;
          background-clip: text;
          color: transparent;
          -webkit-text-fill-color: transparent;
          text-shadow: 0 4px 12px rgba(6, 29, 29, 0.1);
          letter-spacing: 0.5px;
          animation: mintBreathe 3s ease-in-out infinite;
        }

        .subtitle {
          margin: 8px 0 0;
          color: $text-muted;
          font-size: 1.1rem;
          line-height: 1.4;
          font-weight: 500;
          position: relative;
          padding-left: 20px;

          &::before {
            content: "✨";
            position: absolute;
            left: 0;
            top: 50%;
            transform: translateY(-50%);
            font-size: 1rem;
            opacity: 0.8;
          }
        }
      }
    }
  }

  /* 列表区域 */
  .vg__list {
    display: grid;
    gap: 16px;
    margin: 0;
    padding: 0;
    list-style: none;
    max-height: calc(100vh - 220px);
    overflow-y: auto;
    padding-right: 12px;
    -webkit-overflow-scrolling: touch;
    z-index: 3;

    &::-webkit-scrollbar {
      width: 10px;
    }
    &::-webkit-scrollbar-thumb {
      background: $holo-grad;
      border-radius: 8px;
      border: 2px solid $pearl;
      background-clip: padding-box;
      opacity: 0.6;
    }
    &::-webkit-scrollbar-track {
      background: rgba(255, 255, 255, 0.2);
      border-radius: 8px;
    }
  }

  /* 卡片项（珠光玻璃卡片） */
  .vg__item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    padding: 18px 20px;
    border-radius: 18px;
    background: linear-gradient(135deg, $pearl-80, $pearl-70);
    border: 1px solid $glass-border;
    backdrop-filter: blur(1px);
    transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
    position: relative;
    overflow: hidden;

    /* 全息装饰线 */
    &::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 3px;
      background: $holo-grad;
      opacity: 0.5;
      z-index: 1;
    }

    &.playing {
      transform: translateY(-6px) scale(1.02);
      box-shadow: 0 20px 60px rgba(63, 203, 183, 0.2), inset 0 1px 0 $pearl,
        0 0 0 2px rgba(63, 203, 183, 0.2);
      border-color: $mint-core;

      &::before {
        opacity: 0.8;
        height: 4px;
      }
    }

    &.unlocked {
      .index {
        background: $holo-grad;
        color: $text-deep;
        box-shadow: 0 8px 24px rgba(63, 203, 183, 0.2);
      }
    }

    &.locked {
      opacity: 0.7;
      background: linear-gradient(
        135deg,
        rgba(255, 255, 255, 0.5),
        rgba(255, 255, 255, 0.4)
      );

      .note--locked {
        color: $text-muted;
        font-style: italic;
        font-weight: 500;
      }
    }

    .item__left {
      display: flex;
      gap: 16px;
      align-items: center;

      .index {
        min-width: 64px;
        height: 64px;
        border-radius: 14px;
        display: grid;
        place-items: center;
        background: linear-gradient(135deg, $pearl, $pearl-80);
        color: $mint-core;
        font-weight: 900;
        font-size: 1.2rem;
        box-shadow: 0 8px 24px rgba(6, 29, 29, 0.1), inset 0 1px 0 $pearl;
        text-shadow: 0 1px 2px rgba(255, 255, 255, 0.5);
        border: 2px solid $glass-border;
        transition: all 0.3s ease;
      }

      .info {
        .name {
          color: $text-deep;
          font-weight: 800;
          font-size: 1.2rem;
          letter-spacing: 0.3px;
        }

        .note {
          color: $mint-core;
          font-size: 0.95rem;
          margin-top: 6px;
          font-weight: 600;
          display: inline-flex;
          align-items: center;
          gap: 6px;

          &::before {
            content: "✓";
            font-weight: bold;
          }
        }

        .note--locked {
          color: $text-muted;

          &::before {
            content: "🔒";
          }
        }
      }
    }

    .item__right {
      display: flex;
      gap: 12px;
      align-items: center;

      .btn {
        &--icon {
          width: 56px;
          height: 56px;
          border-radius: 14px;
          border: none;
          display: inline-grid;
          place-items: center;
          background: $holo-grad;
          color: $text-deep;
          font-weight: 900;
          font-size: 1.2rem;
          cursor: pointer;
          box-shadow: 0 8px 28px rgba(63, 203, 183, 0.2),
            inset 0 1px 0 rgba(255, 255, 255, 0.4);
          transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
          position: relative;
          overflow: hidden;

          &::before {
            content: "";
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(
              90deg,
              transparent,
              rgba(255, 255, 255, 0.4),
              transparent
            );
            transition: left 0.6s ease;
          }

          &:hover:not(:disabled) {
            box-shadow: 0 12px 36px rgba(63, 203, 183, 0.3),
              inset 0 1px 0 rgba(255, 255, 255, 0.5);
            transform: translateY(-3px) scale(1.05);

            &::before {
              left: 100%;
            }
          }

          &:disabled {
            background: linear-gradient(135deg, $pearl-60, $pearl-40);
            color: $text-muted;
            cursor: not-allowed;
            box-shadow: none;
          }
        }

        &--hint {
          color: $text-muted;
          font-size: 1.5rem;
          opacity: 0.6;
        }
      }

      a {
        .el-button {
          width: 48px;
          height: 48px;
          background: $holo-grad;
          border: none;
          color: $text-deep;
          transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
          box-shadow: 0 8px 24px rgba(63, 203, 183, 0.2),
            inset 0 1px 0 rgba(255, 255, 255, 0.4);

          &:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 12px 36px rgba(63, 203, 183, 0.3),
              inset 0 1px 0 rgba(255, 255, 255, 0.5);
          }

          :deep(svg) {
            width: 20px;
            height: 20px;
            fill: $text-deep;
          }
        }
      }
    }
  } /* .vg__item */

  /* 背景过渡（淡入淡出） */
  .bg-fade-enter-active,
  .bg-fade-leave-active {
    transition: opacity 900ms ease, transform 900ms ease;
  }
  .bg-fade-enter-from,
  .bg-fade-leave-to {
    opacity: 0;
    transform: scale(1.05);
  }
  .bg-fade-enter-to,
  .bg-fade-leave-from {
    opacity: 0.4;
    transform: scale(1);
  }

  /* 移动端微调 */
  @media (max-width: 720px) {
    padding: 16px;
    padding-top: 70px;
    min-height: 100vh;

    .vg__wrap {
      padding: 20px;
      border-radius: 16px;
    }

    .vg__header {
      flex-direction: column;
      align-items: flex-start;
      gap: 8px;
      margin-bottom: 20px;

      .title-group {
        .title {
          font-size: 1.6rem;
        }

        .subtitle {
          font-size: 1rem;
          padding-left: 0;

          &::before {
            display: none;
          }
        }
      }
    }

    .vg__list {
      gap: 12px;
      max-height: 60vh;
    }

    .vg__item {
      padding: 14px 16px;
      border-radius: 16px;
      gap: 12px;

      .item__left {
        gap: 12px;

        .index {
          min-width: 52px;
          height: 52px;
          font-size: 1rem;
          border-radius: 12px;
        }

        .info {
          .name {
            font-size: 1.1rem;
          }

          .note {
            font-size: 0.9rem;
          }
        }
      }

      .item__right {
        gap: 8px;

        .btn--icon {
          width: 48px;
          height: 48px;
          font-size: 1rem;
        }

        a .el-button {
          width: 42px;
          height: 42px;

          :deep(svg) {
            width: 18px;
            height: 18px;
          }
        }
      }
    }
  }
}

/* 轻量动效 */
@keyframes tide-flow {
  0% {
    transform: translateY(0) scale(1);
    opacity: 0.9;
  }
  50% {
    transform: translateY(-8px) scale(1.02);
    opacity: 1;
  }
  100% {
    transform: translateY(0) scale(1);
    opacity: 0.9;
  }
}

@keyframes mint-ripple {
  0% {
    transform: scale(0.98);
    opacity: 0.2;
  }
  50% {
    transform: scale(1.06);
    opacity: 0.4;
  }
  100% {
    transform: scale(0.98);
    opacity: 0.2;
  }
}
</style>