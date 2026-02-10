<template>
  <div class="ack-page">
    <div class="ack-container">
      <h1 class="page-title">鸣谢名单</h1>
      <ul class="ack-list">
        <li
          v-for="(item, index) in acknowledgements"
          :key="index"
          class="ack-item"
          :style="{ animationDelay: index * 0.15 + 's' }"
        >
          <span class="nickname">{{ item.nickname }}:</span>

          <span class="suggestion">{{ item.suggestion }}</span>
        </li>
      </ul>
      <div v-if="acknowledgements.length === 0" class="empty">期待大家提出好的功能建议和文案哦！</div>
    </div>
    <footer class="ack-footer">© 2025 琳奈电子设定集 · 感谢所有支持者</footer>
  </div>
</template>

<script setup lang="ts">
import { reactive } from "vue";
const acknowledgements = reactive([
 
]);
</script>

<style lang="scss" scoped>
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

/* ================= 整体页面 ================= */
.ack-page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  padding-top: 84px;
  color: $text-deep;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  background: linear-gradient(180deg, $mint-start 0%, $mint-end 100%);
  position: relative;
  overflow-x: hidden;

  /* 全息光线背景 */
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

  /* 飘动泡泡装饰 */
  &::after {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    background-image: radial-gradient(
        circle at 15% 30%,
        rgba($pearl, 0.3) 0%,
        transparent 20%
      ),
      radial-gradient(
        circle at 85% 60%,
        rgba($coral-accent, 0.1) 0%,
        transparent 20%
      );
    z-index: 1;
    opacity: 0.6;
  }
}

/* 渐变背景动画 */
@keyframes mintGradient {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

/* 容器 */
.ack-container {
  flex: 1;
  padding: 40px 24px;
  max-width: 800px;
  margin: 0 auto;
  position: relative;
  overflow: visible;
  box-sizing: border-box;
  border-radius: 24px;
  z-index: 2;
  width: 100%;

  @media (max-width: 768px) {
    padding: 32px 20px;
    max-width: 94%;
  }

  @media (max-width: 480px) {
    padding: 24px 16px;
  }
}

/* ================= 标题 ================= */
.page-title {
  font-size: 36px;
  text-align: center;
  margin-bottom: 32px;
  font-weight: 900;
  line-height: 1.1;
  background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  text-shadow: 0 2px 8px rgba($pearl, 0.3);
  position: relative;
  padding-bottom: 20px;

  &::after {
    content: "";
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 100px;
    height: 3px;
    background: linear-gradient(
      90deg,
      transparent 0%,
      $coral-accent 20%,
      $mint-core 50%,
      $coral-accent 80%,
      transparent 100%
    );
    border-radius: 2px;
  }

  @media (max-width: 768px) {
    font-size: 28px;
    margin-bottom: 24px;
  }

  @media (max-width: 480px) {
    font-size: 24px;
  }
}

/* 珠光纹理（覆盖层） */
.ack-container::before {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  background-image: radial-gradient(
      circle at 20% 30%,
      rgba($pearl, 0.4) 0%,
      transparent 20%
    ),
    radial-gradient(
      circle at 80% 70%,
      rgba($coral-accent, 0.1) 0%,
      transparent 20%
    ),
    repeating-linear-gradient(
      to right,
      transparent,
      transparent 2px,
      rgba($pearl, 0.05) 2px,
      rgba($pearl, 0.05) 4px
    );
  border-radius: 24px;
  mix-blend-mode: overlay;
  opacity: 0.4;
}

/* ================= 列表与条目 ================= */
.ack-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 20px;

  .ack-item {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 24px;
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.95) 0%,
      rgba($mint-start, 0.8) 100%
    );
    border-radius: 24px;
    border: 1px solid rgba($pearl, 0.8);
    box-shadow: 0 8px 32px rgba(5, 57, 56, 0.12),
      0 4px 16px rgba($pearl, 0.5) inset;
    transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
    opacity: 0;
    transform: translateY(20px);
    animation: itemIn 600ms ease forwards;
    line-height: 1.5;
    will-change: transform, box-shadow;
    position: relative;
    overflow: hidden;

    /* 全息边框效果 */
    &::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 24px;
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
      transform: translateY(-8px);
      box-shadow: 0 24px 64px rgba(5, 57, 56, 0.15),
        0 8px 24px rgba($pearl, 0.6) inset;

      &::before {
        opacity: 1;
      }

      .nickname {
        transform: translateY(-2px) scale(1.05);
      }
    }

    /* 姓名（薄荷色渐变） */
    .nickname {
      font-weight: 900;
      font-size: 18px;
      line-height: 1.2;
      background: linear-gradient(135deg, $mint-core 0%, $text-deep 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      min-width: 120px;
      flex-shrink: 0;
      transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
      text-shadow: 0 1px 2px rgba($pearl, 0.3);
      padding-right: 8px;
      border-right: 2px solid rgba($mint-core, 0.2);

      &::after {
        content: "";
        margin-right: 8px;
      }

      @media (max-width: 768px) {
        min-width: 100px;
        font-size: 16px;
      }

      @media (max-width: 480px) {
        min-width: 80px;
        font-size: 15px;
        border-right: none;
        padding-right: 0;
        border-bottom: 1px solid rgba($mint-core, 0.2);
        padding-bottom: 4px;
      }
    }

    /* 主体内容 */
    .suggestion {
      flex: 1;
      color: $text-deep;
      font-size: 16px;
      line-height: 1.8;
      word-break: break-word;
      white-space: pre-wrap;
      letter-spacing: 0.01em;
      font-weight: 500;
      padding-left: 8px;

      @media (max-width: 480px) {
        font-size: 15px;
        line-height: 1.7;
        padding-left: 0;
        padding-top: 8px;
      }
    }

    /* 印章（珊瑚色点缀） */
    .stamp {
      margin-left: 12px;
      flex-shrink: 0;
      width: 36px;
      height: 36px;
      border-radius: 8px;
      background: linear-gradient(
        135deg,
        rgba($coral-accent, 0.9) 0%,
        color.adjust($coral-accent, $lightness: 10%) 100%
      );
      box-shadow: 0 4px 16px rgba($coral-accent, 0.2),
        0 2px 8px rgba($pearl, 0.5) inset;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      font-weight: 900;
      color: $pearl;
      transform: translateZ(0);
      transition: all 300ms ease;

      &:hover {
        transform: rotate(10deg) scale(1.1);
        box-shadow: 0 8px 24px rgba($coral-accent, 0.3),
          0 4px 16px rgba($pearl, 0.6) inset;
      }
    }

    @media (max-width: 768px) {
      padding: 20px;
      border-radius: 20px;
      gap: 12px;
    }

    @media (max-width: 480px) {
      flex-direction: column;
      align-items: flex-start;
      gap: 8px;
      padding: 16px;
      border-radius: 16px;

      .nickname {
        width: 100%;
        text-align: left;
      }

      .suggestion {
        width: 100%;
      }
    }
  }
}

/* 条目进入动画 */
@keyframes itemIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 空状态 */
.empty {
  text-align: center;
  padding: 60px 20px;
  color: $mint-core;
  font-size: 18px;
  font-weight: 600;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.8) 0%,
    rgba($mint-start, 0.6) 100%
  );
  border-radius: 24px;
  border: 2px dashed rgba($mint-core, 0.3);
  margin: 20px 0;

  @media (max-width: 768px) {
    padding: 40px 20px;
    font-size: 16px;
    border-radius: 20px;
  }
}

/* 页脚（珠光玻璃） */
.ack-footer {
  text-align: center;
  padding: 24px 0;
  color: $text-deep;
  font-size: 14px;
  margin-top: 40px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.95) 0%,
    rgba($mint-start, 0.8) 100%
  );
  border-top: 1px solid rgba($pearl, 0.8);
  border-radius: 24px 24px 0 0;
  position: relative;
  z-index: 2;
  box-shadow: 0 -8px 32px rgba(5, 57, 56, 0.1),
    0 -4px 16px rgba($pearl, 0.5) inset;

  &::before {
    content: "";
    position: absolute;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 200px;
    height: 2px;
    background: linear-gradient(
      90deg,
      transparent 0%,
      $mint-core 20%,
      $coral-accent 50%,
      $mint-core 80%,
      transparent 100%
    );
    border-radius: 1px;
  }

  @media (max-width: 768px) {
    padding: 20px 0;
    font-size: 13px;
    border-radius: 20px 20px 0 0;
    margin-top: 32px;
  }
}

/* 微风浮动动画 */
@keyframes breezeLift {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 0.95;
  }
  50% {
    transform: translateY(-6px) rotate(2deg);
    opacity: 1;
  }
  100% {
    transform: translateY(0) rotate(0deg);
    opacity: 0.95;
  }
}

.breeze {
  animation: breezeLift 8s ease-in-out infinite;
}

/* 泡泡浮动动画 */
@keyframes bubbleFloat {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 0.4;
  }
  25% {
    transform: translateY(-20px) rotate(90deg);
    opacity: 0.7;
  }
  50% {
    transform: translateY(-40px) rotate(180deg);
    opacity: 0.4;
  }
  75% {
    transform: translateY(-20px) rotate(270deg);
    opacity: 0.7;
  }
  100% {
    transform: translateY(0) rotate(360deg);
    opacity: 0.4;
  }
}

/* 响应式调整 */
@media (max-width: 768px) {
  .ack-page {
    padding-top: 72px;
  }

  .ack-list .ack-item .stamp {
    display: none; /* 在小屏幕上隐藏印章 */
  }
}

@media (max-width: 480px) {
  .ack-page {
    padding-top: 64px;
  }

  .ack-list .ack-item {
    animation-duration: 500ms;
  }
}

/* 全息光效 */
@keyframes holoGlow {
  0% {
    opacity: 0.3;
  }
  50% {
    opacity: 0.6;
  }
  100% {
    opacity: 0.3;
  }
}
</style>