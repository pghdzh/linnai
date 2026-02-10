<template>
  <div class="megumi-message-board" aria-live="polite">
    <!-- 背景轮播（两组用于桌面/移动不同裁切） -->
    <div class="carousel carousel1" aria-hidden="true">
      <img
        v-for="(src, idx) in randomFive"
        :key="idx"
        :src="src"
        class="carousel-image"
        :class="{ active: idx === currentIndex }"
      />
    </div>
    <div class="carousel carousel2" aria-hidden="true">
      <img
        v-for="(src, idx) in randomFive2"
        :key="idx"
        :src="src"
        class="carousel-image"
        :class="{ active: idx === currentIndex }"
      />
    </div>
    <!-- 半透明顶部标题 -->
    <header class="board-header" role="banner">
      <div class="title-wrap">
        <h1>留言板</h1>
        <span class="title-count">（共{{ count }}条）</span>

        <p class="subtitle">收集世界投来的光谱。</p>
      </div>
    </header>

    <!-- 留言展示区 -->
    <section class="message-list">
      <transition-group name="msg" tag="div" class="message-list-inner">
        <div v-if="loading" class="skeleton-wrap" key="skeleton">
          <div class="skeleton" v-for="i in 1" :key="i">
            <div class="sk-avatar"></div>
            <div class="sk-lines">
              <div class="sk-line short"></div>
              <div class="sk-line"></div>
            </div>
          </div>
        </div>
        <div
          v-for="(msg, idx) in messages"
          :key="msg.id || msg._tempId || idx"
          class="message-card"
          :data-index="idx"
          tabindex="0"
          role="article"
          :aria-label="`留言来自 ${msg.name || '匿名'}，内容：${msg.content}`"
        >
          <div class="message-meta">
            <div class="left-meta">
              <div class="name-avatar" :title="msg.name || '匿名'">
                {{ getInitial(msg.name) }}
              </div>
              <div class="meta-texts">
                <div class="message-name">{{ msg.name || "匿名" }}</div>
                <div class="message-time">{{ formatTime(msg.created_at) }}</div>
              </div>
            </div>
          </div>

          <p class="message-content">{{ msg.content }}</p>
        </div>
      </transition-group>
    </section>

    <!-- 底部发送区 -->
    <section class="message-form" aria-label="写下你的留言">
      <label class="sr-only" for="mb-name">你的昵称</label>
      <input
        id="mb-name"
        v-model="name"
        type="text"
        placeholder="你的昵称"
        @keydown.enter.prevent
      />

      <label class="sr-only" for="mb-content">留言内容</label>
      <textarea
        id="mb-content"
        v-model="content"
        placeholder="写下你的留言..."
        @keydown.ctrl.enter.prevent="submitMessage"
        @input="autoGrow"
        ref="textareaRef"
      />

      <div class="form-row">
        <div class="hint">按 <kbd>Ctrl</kbd> + <kbd>Enter</kbd> 快捷发送</div>
        <button @click="submitMessage" :disabled="isSending || !content.trim()">
          <span v-if="!isSending">发送</span>
          <span v-else>发送中…</span>
        </button>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick, onBeforeUnmount } from "vue";
import { getMessageList, createMessage } from "@/api/modules/message";

const messages = ref<any[]>([]);
const count = ref(0);
const name = ref(localStorage.getItem("message_name") || "");
const content = ref("");
const loading = ref(true);
const isSending = ref(false);

const textareaRef = ref<HTMLTextAreaElement | null>(null);

const fetchMessages = async () => {
  loading.value = true;
  try {
    const res = await getMessageList({ page: 1, pageSize: 999 });
    messages.value = res.data || [];
    count.value = res.pagination.total;
    await nextTick();
  } catch (err) {
    console.error(err);
  } finally {
    loading.value = false;
  }
};

const submitMessage = async () => {
  if (!content.value.trim() || isSending.value) return;
  isSending.value = true;
  const payload = { name: name.value || "匿名", content: content.value };
  try {
    localStorage.setItem("message_name", name.value);
    content.value = "";
    await nextTick();
    // 发送请求
    await createMessage(payload);
    // 重新同步列表（更可靠）
    await fetchMessages();
  } catch (err) {
    console.error(err);
  } finally {
    isSending.value = false;
  }
};

const formatTime = (time: string) => {
  if (!time) return "";
  const d = new Date(time);
  // 例如：2025-08-11 15:30
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, "0");
  const day = String(d.getDate()).padStart(2, "0");
  const hh = String(d.getHours()).padStart(2, "0");
  const mm = String(d.getMinutes()).padStart(2, "0");
  return `${y}-${m}-${day} ${hh}:${mm}`;
};

const getInitial = (n?: string) => {
  if (!n) return "匿";
  return n.trim().slice(0, 1).toUpperCase();
};

const autoGrow = (e?: Event) => {
  const ta = textareaRef.value;
  if (!ta) return;
  ta.style.height = "auto";
  const h = Math.min(ta.scrollHeight, 220);
  ta.style.height = h + "px";
};

// ========== 背景图片导入与轮播 ==========
const modules = import.meta.glob("@/assets/images1/*.{jpg,png,jpeg,webp}", {
  eager: true,
});
const allSrcs: string[] = Object.values(modules).map((mod: any) => mod.default);

const modules2 = import.meta.glob("@/assets/images2/*.{jpg,png,jpeg,webp}", {
  eager: true,
});
const allSrcs2: string[] = Object.values(modules2).map(
  (mod: any) => mod.default
);

function shuffle<T>(arr: T[]): T[] {
  const a = arr.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
const randomFive = ref<string[]>(shuffle(allSrcs).slice(0, 5));
const randomFive2 = ref<string[]>(shuffle(allSrcs2).slice(0, 5));

const currentIndex = ref(0);
let Imgtimer: number | undefined;

onMounted(() => {
  fetchMessages();
  Imgtimer = window.setInterval(() => {
    currentIndex.value =
      (currentIndex.value + 1) % Math.max(1, randomFive.value.length);
  }, 5200);
  nextTick(() => autoGrow());
});

onBeforeUnmount(() => {
  if (Imgtimer) clearInterval(Imgtimer);
});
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

/* ========== 全局容器 ========== */
.megumi-message-board {
  position: relative;
  min-height: 100vh;
  padding-top: 110px;
  display: flex;
  flex-direction: column;
 
  font-family: "Noto Sans SC", "Noto Sans", system-ui, -apple-system, "Segoe UI",
    Roboto, Arial;
  color: $text-deep;
  overflow: hidden;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;





  /* 背景轮播 */
  .carousel {
    position: absolute;
    inset: 0;
    z-index: 0;
    pointer-events: none;

    mix-blend-mode: multiply;



    .carousel-image {
      position: absolute;
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0;
      transition: opacity 1200ms ease;
    
      &.active {
        opacity: 1;
      }
    }
  }

  .carousel2 {
    display: none;
  }

  /* ========== 顶部板头（珠光玻璃质感） ========== */
  .board-header {
    position: absolute;
    top: 72px;
    left: 50%;
    transform: translateX(-50%);
    width: calc(100% - 32px);
    max-width: 960px;
    padding: 18px 24px;
    border-radius: 20px;
    box-shadow: 0 8px 32px rgba(5, 57, 56, 0.08),
      0 2px 8px rgba($pearl, 0.8) inset, 0 -1px 2px rgba(5, 57, 56, 0.05) inset;
    backdrop-filter: blur(20px) saturate(1.8);
    -webkit-backdrop-filter: blur(20px) saturate(1.8);
    z-index: 6;
    border: 1px solid rgba($pearl, 0.5);
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.85) 0%,
      rgba($mint-start, 0.7) 100%
    );
    overflow: hidden;

    /* 珠光闪烁效果 */
    &::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: linear-gradient(
          45deg,
          transparent 45%,
          rgba($pearl, 0.3) 50%,
          transparent 55%
        ),
        linear-gradient(
          -45deg,
          transparent 45%,
          rgba($pearl, 0.2) 50%,
          transparent 55%
        );
      background-size: 200% 200%;
      animation: pearl-shimmer 8s ease-in-out infinite;
      pointer-events: none;
      z-index: -1;
    }

    /* 珊瑚色装饰线 */
    &::after {
      content: "";
      position: absolute;
      bottom: 0;
      left: 24px;
      right: 24px;
      height: 2px;
      background: linear-gradient(
        90deg,
        transparent 0%,
        rgba($coral-accent, 0.4) 20%,
        rgba($coral-accent, 0.6) 50%,
        rgba($coral-accent, 0.4) 80%,
        transparent 100%
      );
      border-radius: 1px;
    }

    .title-wrap {
      display: flex;
      align-items: center;
      gap: 16px;
      position: relative;
      z-index: 2;
    }

    .title-wrap h1 {
      margin: 0;
      font-size: 24px;
      background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      letter-spacing: 1px;
      font-weight: 900;
      text-shadow: 0 2px 4px rgba($pearl, 0.5);
    }

    .title-count {
      color: $mint-core;
      font-size: 14px;
      font-weight: 700;
      margin-left: 8px;
      opacity: 0.8;
    }

    .subtitle {
      margin-left: auto;
      color: $text-muted;
      font-size: 14px;
      font-weight: 600;
      letter-spacing: 2px;
      padding: 4px 12px;
      background: rgba($pearl, 0.5);
      border-radius: 12px;
      border: 1px solid rgba($mint-core, 0.1);
    }
  }

  /* ========== 留言列表区 ========== */
  .message-list {
    z-index: 2;
    position: relative;
    flex: 1;
    overflow-y: auto;
    padding: 28px 20px 340px;
    margin-top: 18px;

    .message-list-inner {
      max-width: 960px;
      max-height: 80vh;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 20px;
      position: relative;
      z-index: 2;
      overflow-y: auto;
    }

    /* 骨架屏 */
    .skeleton-wrap {
      display: flex;
      flex-direction: column;
      gap: 16px;

      .skeleton {
        display: flex;
        gap: 16px;
        align-items: center;
        padding: 16px;
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.9) 0%,
          rgba($mint-start, 0.6) 100%
        );
        border-radius: 16px;
        box-shadow: 0 4px 16px rgba(5, 57, 56, 0.08),
          0 1px 4px rgba($pearl, 0.5) inset;
        border: 1px solid rgba($pearl, 0.6);
        animation: shimmer 2s infinite linear;
        background-size: 200% 100%;
        background-image: linear-gradient(
          90deg,
          rgba($pearl, 0.9) 0%,
          rgba($pearl, 0.7) 50%,
          rgba($pearl, 0.9) 100%
        );
      }

      .sk-avatar {
        width: 48px;
        height: 48px;
        border-radius: 12px;
        background: linear-gradient(90deg, $seafoam, $mint-core);
        box-shadow: 0 4px 12px rgba($mint-core, 0.2),
          inset 0 1px 2px rgba($pearl, 0.6);
      }

      .sk-lines {
        flex: 1;
        .sk-line {
          height: 12px;
          border-radius: 8px;
          background: linear-gradient(
            90deg,
            rgba($mint-core, 0.1),
            rgba($seafoam, 0.2)
          );
          margin-bottom: 10px;
        }
        .sk-line.short {
          width: 40%;
        }
      }
    }
  }

  /* ========== 单条消息卡 ========== */
  .message-card {
    border-radius: 20px;
    padding: 20px;
    margin: 8px auto;
    width: calc(100% - 48px);
    max-width: 960px;
    border: 1px solid rgba($pearl, 0.8);
    transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
    transform-origin: center;
    position: relative;
    z-index: 3;
   
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.95) 0%,
      rgba($mint-start, 0.8) 100%
    );
    box-shadow: 0 4px 24px rgba(5, 57, 56, 0.08),
      0 2px 8px rgba($pearl, 0.6) inset;

    /* 全息边框效果 */
    &::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 20px;
      padding: 1px;
      background: linear-gradient(
        135deg,
        rgba($mint-core, 0.3),
        rgba($coral-accent, 0.2),
        rgba($seafoam, 0.3)
      );
      -webkit-mask: linear-gradient(#fff 0 0) content-box,
        linear-gradient(#fff 0 0);
      mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
      opacity: 0;
      transition: opacity 400ms ease;
      pointer-events: none;
    }

    &:hover {
      transform: translateY(-8px) scale(1.01);
      box-shadow: 0 16px 48px rgba(5, 57, 56, 0.12),
        0 4px 16px rgba($pearl, 0.6) inset;
      border-color: rgba($pearl, 0.9);

      &::before {
        opacity: 1;
      }
    }

    /* 消息元信息区域 */
    .message-meta {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
      margin-bottom: 16px;

      .left-meta {
        display: flex;
        gap: 16px;
        align-items: center;

        .name-avatar {
          width: 56px;
          height: 56px;
          border-radius: 16px;
          display: inline-flex;
          align-items: center;
          justify-content: center;
          font-weight: 900;
          color: $pearl;
          background: linear-gradient(
            135deg,
            $mint-core 0%,
            color.adjust($mint-core, $lightness: 15%) 100%
          );
          box-shadow: 0 4px 16px rgba($mint-core, 0.3),
            inset 0 1px 2px rgba($pearl, 0.4);
          font-size: 20px;
          flex-shrink: 0;
          position: relative;
          transition: all 300ms ease;

          &:hover {
            transform: scale(1.05) rotate(5deg);
            box-shadow: 0 8px 24px rgba($mint-core, 0.4),
              inset 0 1px 4px rgba($pearl, 0.6);
          }
        }

        .meta-texts {
          .message-name {
            font-size: 18px;
            color: $text-deep;
            font-weight: 800;
            line-height: 1.2;
            text-shadow: 0 1px 2px rgba($pearl, 0.5);
          }
          .message-time {
            font-size: 14px;
            color: $text-muted;
            margin-top: 4px;
            font-weight: 500;
          }
        }
      }
    }

    /* 正文内容 */
    .message-content {
      display: block;
      color: $text-deep;
      padding: 20px;
      border-radius: 16px;
      font-size: 17px;
      line-height: 1.8;
      letter-spacing: 0.3px;
      word-break: break-word;
      white-space: pre-wrap;
      margin: 0;
      background: linear-gradient(
        135deg,
        rgba($pearl, 0.7) 0%,
        rgba($mint-start, 0.4) 100%
      );
      box-shadow: inset 0 2px 8px rgba($pearl, 0.6),
        inset 0 -1px 4px rgba(5, 57, 56, 0.05);
      border: 1px solid rgba($pearl, 0.5);
      transition: all 300ms ease;
      position: relative;

      &::before {
        content: "";
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        height: 1px;
        background: linear-gradient(
          90deg,
          transparent,
          rgba($coral-accent, 0.3),
          transparent
        );
      }

      a {
        color: $mint-core;
        text-decoration: none;
        border-bottom: 2px solid rgba($coral-accent, 0.3);
        font-weight: 600;
        transition: all 200ms ease;

        &:hover {
          color: $coral-accent;
          border-bottom-color: $coral-accent;
        }
      }

      code,
      pre {
        background: rgba($seafoam, 0.3);
        padding: 6px 12px;
        border-radius: 8px;
        font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, "Roboto Mono",
          monospace;
        font-size: 0.9em;
        color: $text-deep;
        border: 1px solid rgba($mint-core, 0.2);
        box-shadow: inset 0 1px 4px rgba($pearl, 0.5);
      }
    }

    @media (max-width: 720px) {
      padding: 16px;
      .message-content {
        padding: 16px;
        font-size: 16px;
        line-height: 1.7;
        border-radius: 12px;
      }
      .name-avatar {
        width: 48px;
        height: 48px;
        font-size: 18px;
      }
    }
  }

  /* ========== 底部输入区 ========== */
  .message-form {
    position: fixed;
    left: 50%;
    transform: translateX(-50%);
    bottom: 24px;
    width: calc(100% - 32px);
    max-width: 960px;
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.95) 0%,
      rgba($mint-start, 0.85) 100%
    );
    padding: 20px;
    border-radius: 24px;
    display: flex;
    flex-direction: column;
    gap: 16px;
    box-shadow: 0 8px 48px rgba(5, 57, 56, 0.12),
      0 4px 16px rgba($pearl, 0.6) inset, 0 -2px 8px rgba(5, 57, 56, 0.05) inset;
    z-index: 6;
    border: 1px solid rgba($pearl, 0.8);
    will-change: transform, opacity;
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);

    /* 珊瑚色装饰角 */
    &::before {
      content: "";
      position: absolute;
      top: -1px;
      left: 20px;
      right: 20px;
      height: 3px;
      background: linear-gradient(
        90deg,
        $coral-accent 0%,

        $coral-accent 100%
      );
      border-radius: 2px;
      opacity: 0.6;
    }

    input,
    textarea {
      padding: 16px 20px;
      border-radius: 16px;
      border: 1px solid rgba($pearl, 0.8);
      font-size: 16px;
      outline: none;
      transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
      background: linear-gradient(
        135deg,
        rgba($pearl, 0.9) 0%,
        rgba($mint-start, 0.6) 100%
      );
      box-shadow: inset 0 2px 8px rgba($pearl, 0.6),
        inset 0 -1px 4px rgba(5, 57, 56, 0.05);
      color: $text-deep;
      resize: none;
      -webkit-appearance: none;
      -moz-appearance: none;
      font-family: inherit;

      &::placeholder {
        color: $text-muted;
        font-weight: 500;
      }

      &:focus {
        border-color: $mint-core;
        box-shadow: 0 0 0 3px rgba($mint-core, 0.1),
          inset 0 2px 12px rgba($pearl, 0.8);
        transform: translateY(-2px);
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.95) 0%,
          rgba($mint-start, 0.7) 100%
        );
      }
    }

    textarea {
      min-height: 80px;
      max-height: 240px;
      line-height: 1.6;
    }

    .form-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin-top: 8px;

      .hint {
        color: $text-muted;
        font-size: 14px;
        display: flex;
        align-items: center;
        gap: 8px;
        font-weight: 500;

        kbd {
          background: linear-gradient(
            135deg,
            rgba($pearl, 0.9) 0%,
            rgba($mint-start, 0.6) 100%
          );
          border-radius: 8px;
          padding: 4px 8px;
          border: 1px solid rgba($pearl, 0.8);
          font-size: 12px;
          box-shadow: inset 0 1px 4px rgba($pearl, 0.6),
            0 2px 4px rgba(5, 57, 56, 0.08);
          color: $mint-core;
          font-weight: 700;
          letter-spacing: 0.6px;
          min-width: 24px;
          text-align: center;
        }
      }

      button {
        padding: 12px 32px;
        background: linear-gradient(
          135deg,
          $mint-core 0%,
          color.adjust($mint-core, $lightness: 10%) 100%
        );
        color: $pearl;
        border: none;
        border-radius: 16px;
        cursor: pointer;
        font-weight: 800;
        font-size: 16px;
        letter-spacing: 0.5px;
        box-shadow: 0 4px 20px rgba($mint-core, 0.3),
          0 2px 8px rgba($pearl, 0.4) inset,
          0 -1px 4px rgba(5, 57, 56, 0.1) inset;
        transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
        display: inline-flex;
        align-items: center;
        gap: 10px;
        position: relative;
        overflow: hidden;

        /* 珊瑚色装饰点 */
        &::before {
          content: "";
          display: inline-block;
          width: 8px;
          height: 8px;
          border-radius: 50%;
          background: radial-gradient(
            circle at 40% 40%,
            $coral-accent 0%,
            $coral-accent 40%,
            transparent 60%
          );
          box-shadow: 0 0 12px rgba($coral-accent, 0.4);
        }

        /* 光泽效果 */
        &::after {
          content: "";
          position: absolute;
          top: 0;
          left: -100%;
          width: 100%;
          height: 100%;
          background: linear-gradient(
            90deg,
            transparent,
            rgba($pearl, 0.4),
            transparent
          );
          transform: skewX(-15deg);
        }

        &:hover {
          transform: translateY(-4px) scale(1.05);
          box-shadow: 0 12px 36px rgba($mint-core, 0.4),
            0 4px 16px rgba($pearl, 0.5) inset;

          &::after {
            animation: button-shine 0.8s ease;
          }
        }

        &:active {
          transform: translateY(-2px) scale(1.02);
          box-shadow: 0 6px 20px rgba($mint-core, 0.3),
            0 2px 8px rgba($pearl, 0.4) inset;
        }
      }

      button:disabled {
        opacity: 0.6;
        cursor: not-allowed;
        transform: none !important;
        background: linear-gradient(
          135deg,
          rgba($text-muted, 0.3) 0%,
          rgba($text-muted, 0.2) 100%
        );
        color: rgba($text-deep, 0.4);
        box-shadow: 0 2px 8px rgba(5, 57, 56, 0.05),
          inset 0 1px 4px rgba($pearl, 0.4);

        &::before {
          background: radial-gradient(
            circle at 40% 40%,
            rgba($text-muted, 0.4) 0%,
            rgba($text-muted, 0.2) 40%,
            transparent 60%
          );
          box-shadow: none;
        }
      }
    }

    &.pulse {
      animation: formPulse 1200ms ease-in-out 1;
    }
  }

  /* ========== 动画定义 ========== */
  @keyframes formPulse {
    0% {
      transform: translateX(-50%) scale(1);
      box-shadow: 0 8px 48px rgba(5, 57, 56, 0.12);
    }
    40% {
      transform: translateX(-50%) scale(1.02);
      box-shadow: 0 16px 64px rgba($mint-core, 0.2),
        0 4px 24px rgba($pearl, 0.6) inset;
    }
    100% {
      transform: translateX(-50%) scale(1);
      box-shadow: 0 8px 48px rgba(5, 57, 56, 0.12);
    }
  }

  @keyframes pearl-shimmer {
    0% {
      background-position: -200% -200%;
    }
    100% {
      background-position: 200% 200%;
    }
  }

  @keyframes holo-drift {
    0% {
      transform: translateX(0) rotate(15deg);
    }
    100% {
      transform: translateX(calc(100vw + 300px)) rotate(15deg);
    }
  }

  @keyframes bubble-float {
    0% {
      transform: translateY(0) rotate(0deg);
      opacity: 0.4;
    }
    25% {
      transform: translateY(-40px) rotate(90deg);
      opacity: 0.7;
    }
    50% {
      transform: translateY(-80px) rotate(180deg);
      opacity: 0.4;
    }
    75% {
      transform: translateY(-40px) rotate(270deg);
      opacity: 0.7;
    }
    100% {
      transform: translateY(0) rotate(360deg);
      opacity: 0.4;
    }
  }

  @keyframes button-shine {
    0% {
      left: -100%;
    }
    100% {
      left: 100%;
    }
  }

  @keyframes shimmer {
    0% {
      background-position: -200% 0;
    }
    100% {
      background-position: 200% 0;
    }
  }

  /* ========== 响应式设计 ========== */
  @media (max-width: 980px) {
    padding-top: 90px;

    .carousel1 {
      display: none;
    }
    .carousel2 {
      display: block;
    }

    .board-header {
      left: 16px;
      transform: none;
      width: calc(100% - 32px);
      padding: 16px 20px;

      .subtitle {
        display: none;
      }
    }

    .message-list {
      padding: 20px 16px 280px;
      .message-list-inner {
        gap: 16px;
      }
    }

    .message-card {
      width: calc(100% - 32px);
      border-radius: 18px;
      padding: 16px;
    }

    .message-form {
      left: 16px;
      transform: none;
      width: calc(100% - 32px);
      bottom: 16px;
      padding: 16px;

      .form-row {
        flex-direction: column;
        align-items: stretch;
        gap: 12px;

        .hint {
          justify-content: center;
        }
      }
    }
  }

  /* 无障碍隐藏 */
  .sr-only {
    position: absolute !important;
    width: 1px !important;
    height: 1px !important;
    padding: 0 !important;
    margin: -1px !important;
    overflow: hidden !important;
    clip: rect(0, 0, 0, 0) !important;
    white-space: nowrap !important;
    border: 0 !important;
  }
}
</style>