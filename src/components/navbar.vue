<template>
  <header class="app-header">
    <h1 class="title">琳奈电子设定集</h1>
    <!-- 在线人数展示 -->
    <div class="online-count" v-if="onlineCount !== null">
      当前在线：<span class="count">{{ onlineCount }}人</span>
    </div>

    <button
      class="hamburger"
      @click="toggleMobileNav"
      aria-label="Toggle navigation"
    >
      <span :class="{ open: mobileNavOpen }"></span>
      <span :class="{ open: mobileNavOpen }"></span>
      <span :class="{ open: mobileNavOpen }"></span>
    </button>

    <!-- 普通导航 & 移动端下拉导航 -->
    <nav :class="['nav-links', { 'mobile-open': mobileNavOpen }]">
      <RouterLink
        v-for="item in navItems"
        :key="item.name"
        :to="item.path"
        class="nav-item"
        active-class="active-link"
        @click="mobileNavOpen = false"
      >
        {{ item.name }}
      </RouterLink>

      <a
        href="http://36.150.237.25/#/redirector"
        target="_blank"
        rel="noopener"
        class="nav-item"
        active-class="active-link"
        @click="mobileNavOpen = false"
      >
        霜落映界
      </a>
    </nav>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from "vue";
import { io } from "socket.io-client";

const navItems = [
  { name: "首页", path: "/" },
  { name: "前瞻档案", path: "/guide" },
  { name: "角色介绍", path: "/timeLine" },
  { name: "留言板", path: "/message" },
  { name: "图集", path: "/gallery" },
  { name: "资源分享", path: "/resources" },
  { name: "AI对话", path: "/talk" },
  { name: "AI语音", path: "/voice" },
  { name: "曲库", path: "/music" },
  { name: "文本分享", path: "/wiki" },
  { name: "鸣谢", path: "/thanks" },
];

const mobileNavOpen = ref(false);
function toggleMobileNav() {
  mobileNavOpen.value = !mobileNavOpen.value;
}

const siteId = "linnai";

const onlineCount = ref<number | null>(null);

// 连接时带上 query.siteId
const socket: any = io(import.meta.env.VITE_API_BASE_URL, {
  query: { siteId },
});
onMounted(() => {
  socket.on("onlineCount", (count: number) => {
    onlineCount.value = count;
  });
});

onBeforeUnmount(() => {
  socket.disconnect();
});
</script>
<style scoped lang="scss">
/* 琳奈 — 梦泉映影：薄荷珊瑚 / 全息光泽 / 软金属 + 珠光雾 */
.app-header {
  /* 主色系 */
  --bg-mint-start: #e9fef9; /* 左上高光 / 纸感 */
  --bg-mint-end: #dffbf6; /* 主体柔和渐变 */
  --mint-core: #37c9b8; /* 琳奈标识薄荷绿 */
  --seafoam: #9feee2; /* 柔光 */
  --iridescent: linear-gradient(
    90deg,
    #71e9d1 0%,
    #73dcf7 55%,
    #f394c8 100%
  ); /* 全息渐变 */
  --pearl: #ffffff; /* 珠光高光 */
  --coral-accent: #ff9bbf; /* 珊瑚/粉色点缀（泡泡糖）*/
  --muted-text: #05393a; /* 主文字（在浅底上）*/
  --sub-text: rgba(5, 57, 58, 0.62);
  --glass-border: rgba(56, 201, 184, 0.12);
  --soft-shadow: rgba(6, 29, 29, 0.08);

  position: fixed;
  inset: 0 0 auto 0;
  z-index: 1000;
  height: 68px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 36px;
  background: linear-gradient(180deg, var(--bg-mint-start), var(--bg-mint-end));
  backdrop-filter: blur(6px) saturate(1.06);
  box-shadow: 0 8px 20px var(--soft-shadow),
    inset 0 1px 0 rgba(255, 255, 255, 0.6);
  border-bottom: 1px solid var(--glass-border);
  overflow: visible;
  animation: ln-fadeIn 0.36s ease-out both;

  .title {
    position: relative;
    font-family: "Noto Serif SC", "Inter", sans-serif;
    font-size: 26px;
    font-weight: 800;
    color: var(--muted-text);
    background: var(--iridescent);
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    letter-spacing: 0.6px;
    text-shadow: 0 6px 18px rgba(255, 255, 255, 0.06);
    transition: transform 0.22s ease, text-shadow 0.22s ease;
    animation: ln-glint 6.4s linear infinite;

    &:hover {
      transform: translateY(-2px) scale(1.02);
      text-shadow: 0 14px 30px rgba(3, 20, 18, 0.08);
    }

    /* 标题左侧：泡泡糖徽章（呼应角色口香糖造型） */
    &::before {
      content: "";
      display: inline-block;
      width: 12px;
      height: 12px;
      margin-right: 12px;
      vertical-align: middle;
      border-radius: 50%;
      background: radial-gradient(
        circle at 30% 30%,
        rgba(255, 255, 255, 0.95),
        rgba(255, 255, 255, 0.65) 10%,
        var(--coral-accent) 30%,
        var(--mint-core) 70%
      );
      box-shadow: 0 6px 18px rgba(55, 201, 184, 0.14),
        0 0 26px rgba(198, 145, 220, 0.06) inset;
      transform: translateY(0);
    }
  }

  .online-count {
    position: relative;
    margin-left: 14px;
    padding: 6px 12px;
    font-family: "Noto Sans SC", "PingFang SC", sans-serif;
    font-size: 0.94rem;
    color: var(--muted-text);
    background: linear-gradient(
      180deg,
      rgba(255, 255, 255, 0.72),
      rgba(255, 255, 255, 0.6)
    );
    border: 1px solid rgba(63, 210, 187, 0.08);
    border-radius: 16px;
    box-shadow: 0 6px 14px var(--soft-shadow);
    backdrop-filter: blur(4px);
    cursor: default;
    transition: transform 0.18s ease, box-shadow 0.18s ease;

    &:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 28px rgba(6, 29, 29, 0.1);
    }

    .count {
      display: inline-block;
      margin-left: 10px;
      font-weight: 800;
      color: var(--coral-accent);
      background: linear-gradient(90deg, var(--mint-core), var(--coral-accent));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-shadow: 0 0 6px rgba(255, 140, 180, 0.06);
    }
  }

  .nav-links {
    display: flex;
    gap: 18px;
    align-items: center;

    .nav-item {
      position: relative;
      color: var(--muted-text);
      font-weight: 600;
      text-decoration: none;
      transition: color 0.16s ease, transform 0.14s ease;
      padding: 8px 10px;
      border-radius: 12px;
      font-family: "Inter", "Noto Sans SC", sans-serif;
      letter-spacing: 0.2px;
      cursor: pointer;

      /* 全息下划线（默认收缩，hover 展开）*/
      &::after {
        content: "";
        position: absolute;
        left: 50%;
        bottom: -10px;
        width: 0;
        height: 6px;
        border-radius: 6px;
        transform: translateX(-50%) skewX(-6deg);
        background: linear-gradient(
          90deg,
          rgba(63, 210, 187, 0),
          rgba(63, 210, 187, 0.95),
          rgba(255, 155, 191, 0.85)
        );
        opacity: 0.96;
        filter: blur(0.8px) contrast(1.02);
        transition: width 0.34s cubic-bezier(0.2, 0.9, 0.2, 1), left 0.34s,
          opacity 0.22s;
        background-size: 220% 100%;
        animation: ln-ripple 7.8s ease-in-out infinite;
      }

      /* 细微丝带光点（hover） */
      &::before {
        content: "";
        position: absolute;
        right: 14%;
        top: -8px;
        width: 8px;
        height: 8px;
        border-radius: 4px;
        background: radial-gradient(
          circle at 30% 30%,
          #fff,
          rgba(255, 255, 255, 0.7) 10%,
          var(--seafoam) 50%
        );
        opacity: 0;
        transform: translateY(-6px) scale(0.9) rotate(6deg);
        transition: opacity 0.22s, transform 0.32s;
        box-shadow: 0 6px 14px rgba(55, 201, 184, 0.08);
      }

      &:hover {
        color: var(--mint-core);
        transform: translateY(-2px);
      }

      &:hover::after {
        width: 72%;
        opacity: 1;
      }

      &:hover::before {
        opacity: 1;
        transform: translateY(0) scale(1) rotate(0deg);
      }
    }

    .active-link {
      font-weight: 700;
      background: linear-gradient(
        180deg,
        rgba(63, 210, 187, 0.06),
        rgba(255, 155, 191, 0.03)
      );
      padding: 8px 12px;
      box-shadow: 0 6px 18px rgba(55, 201, 184, 0.06);
      border-radius: 12px;

      /* 太阳标识（右侧小徽章）*/
      &::before {
        content: "";
        position: absolute;
        right: -14px;
        top: 50%;
        transform: translateY(-50%);
        width: 12px;
        height: 12px;
        border-radius: 50%;
        background: radial-gradient(
          circle at 40% 35%,
          #fff,
          #fff4 6%,
          var(--coral-accent) 35%,
          var(--mint-core) 70%
        );
        box-shadow: 0 6px 18px rgba(255, 150, 190, 0.06);
        filter: drop-shadow(0 4px 10px rgba(63, 210, 187, 0.06));
      }

      &::after {
        width: 86%;
        opacity: 1;
      }
    }
  }

  .hamburger {
    display: none;
    flex-direction: column;
    justify-content: space-around;
    width: 30px;
    height: 24px;
    background: none;
    border: none;
    cursor: pointer;
    padding: 0;

    span {
      display: block;
      width: 100%;
      height: 3px;
      background: linear-gradient(
        90deg,
        rgba(63, 210, 187, 0.95),
        rgba(255, 155, 191, 0.9)
      );
      border-radius: 3px;
      transition: transform 0.28s ease, opacity 0.28s ease, background 0.28s;
      box-shadow: 0 2px 6px rgba(6, 29, 29, 0.08);
    }

    span.open:nth-child(1) {
      transform: translateY(10px) rotate(45deg);
      background: var(--iridescent);
    }

    span.open:nth-child(2) {
      opacity: 0;
    }

    span.open:nth-child(3) {
      transform: translateY(-10px) rotate(-45deg);
      background: var(--iridescent);
    }
  }

  @media (max-width: 768px) {
    padding: 0 16px;

    .title {
      display: block;
      font-size: 20px;
    }

    .hamburger {
      display: flex;
    }

    .nav-links {
      position: absolute;
      top: 68px;
      left: 8px;
      right: 8px;
      flex-direction: column;
      background: linear-gradient(
        180deg,
        rgba(255, 255, 255, 0.92),
        rgba(245, 255, 253, 0.96)
      );
      backdrop-filter: blur(10px);
      gap: 0;
      overflow: hidden;
      max-height: 0;
      transition: max-height 0.34s ease;
      border-radius: 12px;

      border: 1px solid rgba(63, 210, 187, 0.06);

      &.mobile-open {
        max-height: 520px;
      }

      .nav-item {
        padding: 14px 18px;
        border-bottom: 1px solid rgba(6, 29, 29, 0.02);
      }
    }
  }
}

/* 动效关键帧（琳奈：柔和全息闪 / 珠光脉动 / 丝带波动） */
@keyframes ln-glint {
  0% {
    transform: translateY(0);
    filter: drop-shadow(0 2px 6px rgba(6, 29, 29, 0.06));
  }
  45% {
    transform: translateY(-1.8px);
    filter: drop-shadow(0 10px 20px rgba(6, 29, 29, 0.08));
  }
  100% {
    transform: translateY(0);
    filter: drop-shadow(0 2px 6px rgba(6, 29, 29, 0.06));
  }
}

@keyframes ln-fadeIn {
  0% {
    opacity: 0;
    transform: translateY(-8px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes ln-ripple {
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
</style>
