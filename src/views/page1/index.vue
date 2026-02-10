<template>
  <main class="home">
    <canvas ref="canvasEl" class="rose-canvas" aria-hidden="true"></canvas>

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

    <section class="center" role="main">
      <h1 class="title">折光溢彩 · 琳奈</h1>

      <div class="subtitle" aria-live="polite">
        <span class="typed">{{ typed }}</span
        ><span class="cursor" aria-hidden="true"></span>
      </div>
    </section>

    <footer
      class="shore-footer-simple"
      role="contentinfo"
      aria-label="页面页脚"
    >
      <div class="inner container">
        <div class="center">
          <div class="slogan">
            群青、炽橙、明黄、新绿……猜猜看，接下来的色彩会是什么？
          </div>
          <div class="meta">
            © <span>{{ year }}</span> 琳奈电子设定集 · 制作：霜落天亦
          </div>
        </div>
      </div>
    </footer>
  </main>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from "vue";
import violet from "@/assets/violet.png"; // 若希望更贴合风格，可替换为“贝壳/羽毛/萤光点”贴图
const year = new Date().getFullYear();
const canvasEl = ref<HTMLCanvasElement | null>(null);
let ctx: CanvasRenderingContext2D;
let animationId = 0;
let lastTime = 0;
let elapsed = 0;

interface Rose {
  baseX: number;
  y: number;
  size: number;
  speed: number;
  swayAmp: number;
  swayFreq: number;
  phase: number;
  angle: number;
  angularSpeed: number;
}

const roses: Rose[] = [];
const ROSE_COUNT_DESKTOP = 18;
const ROSE_COUNT_MOBILE = 6;
const ROSE_IMG = new Image();
ROSE_IMG.src = violet;

function initRoses(count: number) {
  roses.length = 0;
  const canvas = canvasEl.value!;
  const w = canvas.width / (window.devicePixelRatio || 1);
  const h = canvas.height / (window.devicePixelRatio || 1);

  for (let i = 0; i < count; i++) {
    const baseX = Math.random() * w;
    roses.push({
      baseX,
      y: Math.random() * -h,
      size: 48 + Math.random() * 28, // 稍微精简尺寸
      speed: 12 + Math.random() * 36, // 速度更缓
      swayAmp: 12 + Math.random() * 26,
      swayFreq: 0.15 + Math.random() * 0.7,
      phase: Math.random() * Math.PI * 2,
      angle: Math.random() * Math.PI * 2,
      angularSpeed: (Math.random() - 0.5) * 1.2,
    });
  }
  elapsed = 0;
}

let resizeTimeout: number;
function resizeCanvas() {
  window.clearTimeout(resizeTimeout);
  resizeTimeout = window.setTimeout(() => {
    cancelAnimationFrame(animationId);
    const canvas = canvasEl.value!;
    const parent = canvas.parentElement!;
    const dpr = window.devicePixelRatio || 1;
    const w = parent.clientWidth;
    const h = Math.max(parent.clientHeight, 420); // 给个最小高度，避免太窄时粒子不明显

    canvas.style.width = w + "px";
    canvas.style.height = h + "px";
    canvas.width = w * dpr;
    canvas.height = h * dpr;

    ctx.setTransform(1, 0, 0, 1, 0, 0);
    ctx.scale(dpr, dpr);

    const isMobile = w < 768;
    initRoses(isMobile ? ROSE_COUNT_MOBILE : ROSE_COUNT_DESKTOP);
    lastTime = 0;
    animationId = requestAnimationFrame(tickCanvas);
  }, 160);
}

function tickCanvas(now: number) {
  if (!lastTime) lastTime = now;
  const dt = (now - lastTime) / 1000;
  lastTime = now;
  elapsed += dt;

  const canvas = canvasEl.value!;
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;

  ctx.clearRect(0, 0, w, h);

  // 轻微整体雾层，增强深度（透明度低，避免影响可读性）
  ctx.fillStyle = "rgba(2,8,14,0.08)";
  ctx.fillRect(0, 0, w, h);

  roses.forEach((r) => {
    r.y += r.speed * dt;
    const sway = r.swayAmp * Math.sin(r.phase + elapsed * r.swayFreq);
    const x = r.baseX + sway;
    r.angle += r.angularSpeed * dt;

    if (r.y > h + r.size) {
      r.y = -r.size * 0.6;
      r.baseX = Math.random() * w;
      r.phase = Math.random() * Math.PI * 2;
    }

    if (x > w + r.size || x < -r.size) return;

    // 计算透明度：越远看上去越淡
    const alpha = Math.max(0, Math.min(1, 1 - (r.y / h) * 0.6));

    ctx.save();
    ctx.globalAlpha = alpha;
    ctx.translate(x, r.y);
    ctx.rotate(r.angle);

    if (ROSE_IMG && ROSE_IMG.complete && ROSE_IMG.naturalWidth > 0) {
      // 使用图片绘制，但加上一层冷色调叠加（globalCompositeOperation 简单处理）
      ctx.drawImage(ROSE_IMG, -r.size / 2, -r.size / 2, r.size, r.size);

      // 轻微冷光叠加，提升风格一致性
      ctx.globalCompositeOperation = "lighter";
      const grad = ctx.createRadialGradient(0, 0, 0, 0, 0, r.size);
      grad.addColorStop(0, `rgba(79,233,223,${0.08 * alpha})`);
      grad.addColorStop(1, "rgba(0,0,0,0)");
      ctx.fillStyle = grad;
      ctx.fillRect(-r.size / 2, -r.size / 2, r.size, r.size);
      ctx.globalCompositeOperation = "source-over";
    }

    ctx.restore();
  });

  animationId = requestAnimationFrame(tickCanvas);
}

// ========== 打字机文案 ==========
// 适合琳奈风格的副标题（偏长句，已为打字器准备）
const lines = [
  "琳奈不歪，玩到关服",
  "许愿琳奈不歪",
  "欧皇附体，十连三金",
  "网站文案征集中...",
];

const typed = ref("");
let lineIndex = 0;
let charIndex = 0;
let deleting = false;
let timer: number | null = null;

const TYPING = 120;
const DELETING = 40;
const PAUSE = 1200;

function tick() {
  const cur = lines[lineIndex];
  if (!deleting) {
    typed.value = cur.slice(0, charIndex + 1);
    charIndex++;
    if (charIndex >= cur.length) {
      timer = window.setTimeout(() => {
        deleting = true;
        tick();
      }, PAUSE);
      return;
    }
    timer = window.setTimeout(tick, TYPING);
  } else {
    typed.value = cur.slice(0, charIndex - 1);
    charIndex--;
    if (charIndex <= 0) {
      deleting = false;
      lineIndex = (lineIndex + 1) % lines.length;
      timer = window.setTimeout(tick, 360);
      return;
    }
    timer = window.setTimeout(tick, DELETING);
  }
}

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
  timer = window.setTimeout(tick, 420);

  Imgtimer = window.setInterval(() => {
    currentIndex.value =
      (currentIndex.value + 1) % Math.max(1, randomFive.value.length);
  }, 5200);

  const canvas = canvasEl.value!;
  ctx = canvas.getContext("2d")!;

  // 当图片加载或资源就绪后调整 canvas 大小并启动渲染
  ROSE_IMG.onload = () => {
    resizeCanvas();
  };
  // 如果图片已经加载完（缓存情况），也要触发 init
  if (ROSE_IMG.complete && ROSE_IMG.naturalWidth > 0) {
    resizeCanvas();
  }

  window.addEventListener("resize", resizeCanvas);
});

onBeforeUnmount(() => {
  if (Imgtimer) clearInterval(Imgtimer);
  if (timer) window.clearTimeout(timer);

  cancelAnimationFrame(animationId);
  window.removeEventListener("resize", resizeCanvas);
});
</script>

<style lang="scss" scoped>
@use "sass:color";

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
$holo-grad: linear-gradient(90deg, #9be8d8 0%, #b6f0ff 55%, #ffd1ea 100%);

/* 基本布局 */
.home {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  overflow: hidden;
  color: $text-deep;
  font-family: Inter, "PingFang SC", "Noto Sans CJK SC", "Microsoft YaHei",
    sans-serif;
  background: radial-gradient(
      circle at 14% 18%,
      rgba($mint-core, 0.06),
      transparent 8%
    ),
    radial-gradient(circle at 82% 72%, rgba($seafoam, 0.04), transparent 12%),
    linear-gradient(180deg, $mint-start 0%, $mint-end 100%);

  /* 轻微珠光纹理 */
  &::before {
    content: "";
    position: absolute;
    inset: -6% -8%;
    z-index: 1;
    background-image: repeating-linear-gradient(
      135deg,
      rgba(255, 255, 255, 0.018) 0px,
      rgba(255, 255, 255, 0) 3px,
      rgba(255, 255, 255, 0) 28px
    );
    opacity: 0.6;
    mix-blend-mode: overlay;
    pointer-events: none;
    transform: translateY(-1%);
    filter: saturate(1.02) contrast(0.98);
  }

  /* 背景占位区（可挂立绘 svg / 泉光粒子） */
  .rose-canvas {
    position: absolute;
    inset: 0;
    z-index: 2;
    pointer-events: none;
    /* 推荐在此插入 .crystal-ribbon / svg 泉光效果，使用 mix-blend-mode: screen */
  }

  /* 轮播区：微粒 + 丝带动效 */
  .carousel {
    position: absolute;
    inset: 0;
    z-index: 0;
    pointer-events: none;

    &::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: repeating-linear-gradient(
        to bottom,
        rgba(255, 255, 255, 0.006) 0px,
        rgba(255, 255, 255, 0.006) 1px,
        transparent 1px,
        transparent 20px
      );
      opacity: 0.045;
      mix-blend-mode: overlay;
      z-index: 2;
      transform: translateY(-1%);
      animation: ln-wave 20s linear infinite;
      pointer-events: none;
    }

    .carousel-image {
      position: absolute;
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0;
      transition: opacity 700ms ease, transform 10s linear;
      filter: saturate(1.02) contrast(0.98) brightness(1.02);
      transform: scale(1.02);
      mix-blend-mode: multiply;

      &.active {
        opacity: 1;
        transform: scale(1);
      }
    }
  }

  .carousel2 {
    display: none;
  }

  /* 中央主内容 */
  .center {
    position: relative;
    z-index: 4;
    flex: 1 0 auto;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 48px 24px;
    gap: 12px;

    /* 主标题：珠光全息文字（厚重但梦幻） */
    .title {
      font-size: 4rem;
      font-weight: 900;
      margin: 0;
      line-height: 1;
      background: $holo-grad;
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      color: $text-deep;
      letter-spacing: 0.2px;
      position: relative;
      display: inline-block;
      padding: 8px 12px;
      transform-origin: center;
      transition: transform 0.28s ease, text-shadow 0.28s ease;
      -webkit-text-stroke: 0.32px rgba(5, 57, 56, 0.06);

      /* 柔和珠光光晕 */
      &::after {
        content: "";
        position: absolute;
        inset: -3px -8px;
        background: linear-gradient(
          90deg,
          rgba(255, 255, 255, 0.02),
          rgba(180, 220, 255, 0.02)
        );
        border-radius: 10px;
        z-index: -1;
        filter: blur(8px);
        opacity: 0.7;
        pointer-events: none;
      }

      &:hover {
        transform: translateY(-3px) scale(1.01);
      }
    }

    /* 副标题：书法气质 + 机能感细节 */
    .subtitle {
      font-size: 2rem;
      min-height: 1.6em;
      color: color.scale($text-deep, $lightness: -6%);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      font-family: "STKaiti", "Noto Serif SC", cursive;
      font-weight: 500;
      letter-spacing: 0.02em;
      position: relative;
      padding: 8px 14px;

      /* 半透明珠带底，增强可读性但仍保留背景透感 */
      &::before {
        content: "";
        position: absolute;
        left: 50%;
        top: 50%;
        transform: translate(-50%, -50%);
        width: calc(100% + 40px);
        height: calc(100% + 8px);
        border-radius: 10px;
        background: linear-gradient(
          90deg,
          rgba(255, 255, 255, 0.48),
          rgba(255, 255, 255, 0.34)
        );
        box-shadow: 0 6px 18px rgba(6, 29, 29, 0.03) inset;
        z-index: -1;
        pointer-events: none;
        mix-blend-mode: normal;
        filter: blur(0.6px);
      }

      .typed {
        display: inline-block;
        font-weight: 700;
        color: color.scale($text-deep, $lightness: -10%);
        letter-spacing: 0.04em;
      }

      .cursor {
        width: 10px;
        height: 1.05em;
        margin-left: 6px;
        background: linear-gradient(180deg, $coral-accent, $mint-core);
        border-radius: 2px;
        animation: ln-blink 1s steps(1) infinite;
        transform: translateY(2px);
        filter: drop-shadow(0 6px 14px rgba($coral-accent, 0.06));
      }
    }

    /* 角色徽章 / 泡泡装饰（建议挂在 title 下方或左右） */
    .ln-badges {
      display: flex;
      gap: 12px;
      margin-top: 8px;
      align-items: center;
      justify-content: center;

      .badge {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        padding: 6px 10px;
        border-radius: 999px;
        background: linear-gradient(
          90deg,
          rgba(255, 255, 255, 0.6),
          rgba(255, 255, 255, 0.38)
        );
        border: 1px solid rgba(63, 210, 187, 0.06);
        box-shadow: 0 8px 20px rgba(6, 29, 29, 0.04);
        font-weight: 700;
        color: $text-deep;
        font-size: 0.95rem;

        &.bubble {
          background: radial-gradient(
            circle at 30% 30%,
            rgba(255, 255, 255, 0.95),
            rgba(255, 255, 255, 0.6) 12%,
            $coral-accent 40%,
            $mint-core 80%
          );
          box-shadow: 0 12px 30px rgba(63, 210, 187, 0.06),
            0 0 28px rgba(255, 155, 191, 0.02) inset;
          color: #fff;
        }
      }
    }
  }

  /* 页脚：软收口 + 全息小字 */
  .shore-footer-simple {
    background: linear-gradient(
      180deg,
      rgba(255, 255, 255, 0.64),
      rgba(248, 255, 253, 0.6)
    );
    border-top: 1px solid rgba($mint-core, 0.06);
    color: $text-deep;
    font-size: 13px;
    position: relative;
    overflow: visible;
    z-index: 3;
    backdrop-filter: blur(4px);

    .inner.container {
      width: min(1100px, 94%);
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .center {
      text-align: center;
      flex: 1 1 auto;

      .meta {
        color: rgba($text-deep, 0.66);
        margin-top: 6px;
        font-size: 12px;
      }
    }
  }
}

/* === 动画关键帧（泉光波动 / 珠光闪 / 丝带滑动 / 标记漂浮） === */
@keyframes ln-wave {
  0% {
    transform: translateY(-4%);
    opacity: 0.92;
  }
  50% {
    transform: translateY(4%);
    opacity: 1;
  }
  100% {
    transform: translateY(-4%);
    opacity: 0.92;
  }
}

@keyframes ln-blink {
  0% {
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}

@keyframes ln-shard {
  0% {
    width: 0;
    opacity: 0;
    transform: skewX(-6deg) translateX(-10px);
  }
  40% {
    width: 120%;
    opacity: 1;
    transform: skewX(-6deg) translateX(6px);
  }
  100% {
    width: 0;
    opacity: 0;
    transform: skewX(-6deg) translateX(28px);
  }
}

@keyframes ln-mark-float {
  0% {
    transform: translateY(0) rotate(-2deg) scale(0.99);
    opacity: 0.88;
  }
  50% {
    transform: translateY(-10px) rotate(3deg) scale(1.02);
    opacity: 1;
  }
  100% {
    transform: translateY(0) rotate(-2deg) scale(0.99);
    opacity: 0.88;
  }
}

/* 响应式（移动优先） */
@media (max-width: 720px) {
  .home {
    .carousel {
      display: none;
    }
    .carousel2 {
      display: block;
    }

    .center {
      padding: 18px 14px;

      .title {
        font-size: 2.1rem;
      }
      .subtitle {
        font-size: 1.3rem;
      }
      .ln-badges {
        gap: 8px;
      }
    }
  }
}
</style>
