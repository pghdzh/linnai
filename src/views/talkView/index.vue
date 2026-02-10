<template>
  <div class="chat-page">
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

    <div class="chat-container">
      <!-- 统计面板（放在聊天容器顶部） -->
      <div class="stats-panel">
        <div class="stat-item">
          总对话次数：<span>{{ stats.totalChats }}</span>
        </div>
        <div class="stat-item">
          首次使用：<span>{{
            new Date(stats.firstTimestamp).toISOString().slice(0, 10)
          }}</span>
        </div>
        <div class="stat-item">
          活跃天数：<span>{{ stats.activeDates.length }}</span> 天
        </div>
        <div class="stat-item">
          今日对话：<span>{{
            stats.dailyChats[new Date().toISOString().slice(0, 10)] || 0
          }}</span>
          次
        </div>
        <button class="detail-btn" @click="showModal = true">全部</button>
      </div>
      <div class="messages" ref="msgList">
        <transition-group name="msg" tag="div">
          <div
            v-for="msg in chatLog"
            :key="msg.id"
            :class="[
              'message',
              msg.role,
              { error: msg.isError, egg: msg.isEgg },
            ]"
          >
            <div class="avatar" :class="msg.role"></div>
            <div class="bubble">
              <div class="content" v-html="msg.text"></div>
            </div>
          </div>
          <div v-if="loading" class="message bot" key="loading">
            <div class="avatar bot"></div>
            <div class="bubble loading">
              正在思考中
              <span class="dots">
                <span class="dot">.</span>
                <span class="dot">.</span>
                <span class="dot">.</span>
              </span>
            </div>
          </div>
        </transition-group>
      </div>
      <form class="input-area" @submit.prevent="sendMessage">
        <textarea
          v-model="input"
          placeholder="向琳奈提问…"
          :disabled="loading"
          @keydown="handleKeydown"
          rows="1"
        ></textarea>

        <div class="btn-group">
          <button
            type="button"
            class="clear-btn"
            @click="clearChat"
            :disabled="loading"
            title="清空对话"
          >
            ✖
          </button>
        </div>
        <button
          type="button"
          class="copy-btn"
          :disabled="!chatLog.length || loading"
          @click="() => copyChat()"
        >
          {{ copyButtonText }}
        </button>
        <!-- 发送按钮 -->
        <button
          type="submit"
          class="send-btn"
          :disabled="!input.trim() || loading"
        >
          发送
        </button>

        <!-- 统计数据按钮 -->
        <button
          type="button"
          class="Alldetail-btn"
          @click="showModal = true"
          title="查看统计"
        >
          统计数据
        </button>
      </form>
    </div>

    <!-- 详细统计弹窗 -->
    <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
      <div class="modal-content">
        <h3>详细统计</h3>
        <ul class="detail-list">
          <li>总对话次数：{{ stats.totalChats }}</li>
          <li>
            首次使用：{{
              new Date(stats.firstTimestamp).toISOString().slice(0, 10)
            }}
          </li>
          <li>活跃天数：{{ stats.activeDates.length }} 天</li>
          <li>
            今日对话：{{
              stats.dailyChats[new Date().toISOString().slice(0, 10)] || 0
            }}
            次
          </li>
          <li>总使用时长：{{ formatDuration(stats.totalTime) }}</li>
          <li>当前连续活跃：{{ stats.currentStreak }} 天</li>
          <li>最长连续活跃：{{ stats.longestStreak }} 天</li>
          <li>
            最活跃日：{{ mostActiveDayComputed }} （{{
              stats.dailyChats[mostActiveDayComputed] || 0
            }}
            次）
          </li>
        </ul>
        <button class="close-btn" @click="showModal = false">关闭</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import {
  reactive,
  ref,
  computed,
  onMounted,
  nextTick,
  watch,
  onBeforeUnmount,
} from "vue";
import { sendMessageToHui } from "@/api/deepseekApi";

const STORAGE_KEY = "hui_chat_log";

// 本地存储键名
const STORAGE_STATS_KEY = "hui_chat_stats";
const showModal = ref(false);
// Stats 类型声明，确保所有字段都有默认值
interface Stats {
  firstTimestamp: number; // 首次使用时间戳
  totalChats: number; // 总对话次数
  activeDates: string[]; // 有发言的日期列表（yyyy‑mm‑dd）
  dailyChats: Record<string, number>; // 每日对话次数
  currentStreak: number; // 当前连续活跃天数
  longestStreak: number; // 历史最长连续活跃天数

  totalTime: number; // 累计使用时长（毫秒）
}

// 默认值，用于补齐本地存储中可能缺失的字段
const defaultStats: Stats = {
  firstTimestamp: Date.now(),
  totalChats: 0,
  activeDates: [],
  dailyChats: {},
  currentStreak: 0,
  longestStreak: 0,

  totalTime: 0,
};

// 从 localStorage 加载并合并默认值
function loadStats(): Stats {
  const saved = localStorage.getItem(STORAGE_STATS_KEY);
  if (saved) {
    try {
      const parsed = JSON.parse(saved);
      return { ...defaultStats, ...parsed };
    } catch {
      console.warn("加载统计数据失败，使用默认值");
    }
  }
  return { ...defaultStats };
}

// 保存到 localStorage
function saveStats() {
  localStorage.setItem(STORAGE_STATS_KEY, JSON.stringify(stats));
}

// 更新「活跃天数」及「连续活跃」逻辑
function updateActive(date: string) {
  if (!stats.activeDates.includes(date)) {
    stats.activeDates.push(date);
    updateStreak();
    saveStats(); // 持久化活跃天数变化
  }
}
function updateStreak() {
  const dates = [...stats.activeDates].sort();
  let curr = 0,
    max = stats.longestStreak,
    prevTs = 0;
  const todayStr = new Date().toISOString().slice(0, 10);
  dates.forEach((d) => {
    const ts = new Date(d).getTime();
    if (prevTs && ts - prevTs === 86400000) curr++;
    else curr = 1;
    max = Math.max(max, curr);
    prevTs = ts;
  });
  stats.currentStreak = dates[dates.length - 1] === todayStr ? curr : 0;
  stats.longestStreak = max;
  saveStats();
}

// 更新「每日对话次数」
function updateDaily(date: string) {
  stats.dailyChats[date] = (stats.dailyChats[date] || 0) + 1;
  saveStats(); // 持久化活跃天数变化
}

// 计算最活跃日
const mostActiveDayComputed = computed(() => {
  let day = "",
    max = 0;
  for (const [d, c] of Object.entries(stats.dailyChats)) {
    if (c > max) {
      max = c;
      day = d;
    }
  }
  return day || new Date().toISOString().slice(0, 10);
});

// 格式化总使用时长
function formatDuration(ms: number): string {
  const totalMin = Math.floor(ms / 60000);
  const h = Math.floor(totalMin / 60);
  const m = totalMin % 60;
  return h ? `${h} 小时 ${m} 分钟` : `${m} 分钟`;
}

// —— Vue 响应式状态 ——
const stats = reactive<Stats>(loadStats());
// 会话开始时间，用于计算本次时长
const sessionStart = Date.now();

interface ChatMsg {
  id: number;
  role: "user" | "bot";
  text: string;
  isError?: boolean;
  isEgg?: boolean;
}

const chatLog = ref<ChatMsg[]>(loadChatLog());
const input = ref("");
const loading = ref(false);
const msgList = ref<HTMLElement>();

const encourageEggs = [
  {
    file: "audio (0).mp3",
    text: "嗯~这块墙面的底色不错，今天要给它添点什么好呢？啊，你可别告诉老师我又在‘美化’学院设施啦",
  },
  {
    file: "audio (1).mp3",
    text: "有时候，看着拉海洛永远明亮的星炬，会想起一些…漆黑没有尽头的夜晚。不过，现在的风，是暖的。",
  },
  {
    file: "audio (2).mp3",
    text: "这抹金色，当初染的时候还犹豫过…现在看来，和学院制服的白色还挺配。至少，镜子里的这个人，越来越像‘琳奈’了。",
  },
  {
    file: "audio (3).mp3",
    text: "嘿，你说，如果故事能像涂鸦一样，把不满意的地方直接覆盖掉，该多好…不过，有些线条，大概已经刻得太深了。",
  },
  {
    file: "audio (4).mp3",
    text: "新喷罐、给学姐修的零件、收到的糖……不知不觉房间就堆满了。以前我可是连盆花都不敢养，生怕哪天就得离开。",
  },
  {
    file: "audio (5).mp3",
    text: "刚来时，我常做噩梦，总怕这样的好日子会突然到头……所以现在，我常想‘如果今天是最后一天，我要怎么过？’。结果嘛……通常就变成逃课了。",
  },
  {
    file: "audio (6).mp3",
    text: "要问我最爱什么？果然还是在拉海洛的天空下飙车！不过最近让我上瘾的事越来越多，爱好清单还在加长呢！",
  },
  {
    file: "audio (7).mp3",
    text: "嘶…这新口味的汽水，怪得还挺有层次？你品品，是不是有点像我们上次在冰原闻到的未知矿石味儿？",
  },
  {
    file: "audio (8).mp3",
    text: "看，这是上次帮学姐修载具多出来的，我稍微改了下……现在是个绝无仅有的徽章了！送你了。",
  },
  {
    file: "audio (9).mp3",
    text: "以前我的‘行李’永远不超过一个背包。现在嘛……（看着满墙涂鸦和架子）这些‘家当’，可是我用无数份检讨换来的，一样都舍不得丢。",
  },
  {
    file: "audio (10).mp3",
    text: "你知道吗？有时候最完美的伪装，不是变成另一个人，而是让人相信，你展现出的那一面就是全部。",
  },
  {
    file: "audio (11).mp3",
    text: "我的过去不怎么光彩，你的未来或许很沉重。不过正好，我们可以一起，把中间这段‘现在’过得足够耀眼。",
  },
  {
    file: "audio (12).mp3",
    text: "如果哪天你觉得脚下的路太黑了，就跟我说。别的不敢保证，但搞点‘不合规矩’的光来照亮前路，我可是专家。",
  },
  {
    file: "audio (13).mp3",
    text: "你问我为什么总拉着你？因为和你在一起时，我不用分辨哪句是任务，哪句是真心。这种感觉……对我来说很奢侈。",
  },
  {
    file: "audio (14).mp3",
    text: "排队买限量蛋糕、为选修课发愁、和朋友争论哪部电影更好看……这些‘普通的麻烦’，我以前觉得毫无意义，现在却觉得……挺珍贵的。",
  },
  {
    file: "audio (15).mp3",
    text: "‘归属感’……我以前只从任务简报里理解这个词。现在好像有点懂了，虽然我大概还是不会加入任何社团。",
  },
  {
    file: "audio (16).mp3",
    text: "有时候我在想，如果你早一点遇见我，遇见那个还穿着黑衣服、眼睛里没什么光的我……你还会像现在这样，坐在我旁边吗？",
  },
  {
    file: "audio (17).mp3",
    text: "我们之间的信任，就像我的涂鸦，没有草稿，落笔无悔。所以……我相信你的选择，就像相信我自己一样。",
  },
  {
    file: "audio (18).mp3",
    text: "未来会怎样，我不知道。但至少现在，和你一起看到的风景，都是真的。",
  },
];

function playVoice(name: string) {
  const audio = new Audio(`/voice/${name}`);
  audio.play().catch((e) => console.warn("音频播放失败：", e));
}

let lastEggTime = 0; // 记录最后一次触发彩蛋的时间戳
let coolDownPeriod = 1 * 60 * 1000; // 冷却1分钟（毫秒）
const triggeredVoices = new Set(
  JSON.parse(localStorage.getItem("triggeredVoices") || "[]")
);

async function sendMessage() {
  if (!input.value.trim()) return;
  if (stats.totalChats === 0 && !localStorage.getItem(STORAGE_STATS_KEY)) {
    stats.firstTimestamp = Date.now();
    saveStats();
  }
  const date = new Date().toISOString().slice(0, 10); // 每次都取最新“今天”
  stats.totalChats++;
  updateActive(date);
  updateDaily(date);
  saveStats();

  const userText = input.value;
  chatLog.value.push({
    id: Date.now(),
    role: "user",
    text: userText,
  });
  input.value = "";
  loading.value = true;

  try {
    //  throw new Error("测试错误");
    const history = chatLog.value.filter((msg) => !msg.isEgg && !msg.isError);
    const botReply = await sendMessageToHui(userText, history);
    if (botReply == "error") {
      chatLog.value.push({
        id: Date.now() + 2,
        role: "bot",
        text: "API余额耗尽了，去b站提醒我充钱吧",
        isError: true,
      });
    } else {
      chatLog.value.push({
        id: Date.now() + 1,
        role: "bot",
        text: botReply,
      });
      // —— 鼓励彩蛋：5% 概率触发 ——
      if (Date.now() - lastEggTime > coolDownPeriod && Math.random() < 0.05) {
        // 随机挑一条
        let voiceId = Math.floor(Math.random() * encourageEggs.length);
        const egg = encourageEggs[voiceId];

        // 记录触发过的语音编号
        triggeredVoices.add(voiceId || 0);

        // 保存到 localStorage
        localStorage.setItem(
          "triggeredVoices",
          JSON.stringify([...triggeredVoices])
        );

        // 播放对应语音（不带 .mp3 后缀）
        playVoice(egg.file);
        // 推入带标记的彩蛋消息
        chatLog.value.push({
          id: Date.now() + 2,
          role: "bot",
          text: `<p style="color:#3fcbb7; font-style: italic;font-weight: bold">${egg.text}</p>`,
          isEgg: true,
        });
        lastEggTime = Date.now();
      }
      // —— 彩蛋结束 ——
    }
  } catch (e) {
    console.error(e);
  } finally {
    loading.value = false;
    await scrollToBottom();
  }
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === "Enter") sendMessage();
}

function clearChat() {
  if (confirm("确定要清空全部对话吗？")) {
    chatLog.value = [
      {
        id: Date.now(),
        role: "bot",
        text: "初次见面，我是琳奈！嗯，只是琳奈。现在和你一样，是星炬学院的预科新生。那么……请多指教哦。",
      },
    ];
    localStorage.removeItem(STORAGE_KEY);
  }
}

function loadChatLog(): ChatMsg[] {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved) {
    try {
      return JSON.parse(saved);
    } catch (e) {
      console.error("chatLog 解析失败：", e);
    }
  }
  return [
    {
      id: Date.now(),
      role: "bot",
      text: "初次见面，我是琳奈！嗯，只是琳奈。现在和你一样，是星炬学院的预科新生。那么……请多指教哦。",
    },
  ];
}

async function scrollToBottom() {
  await nextTick();
  if (msgList.value) {
    msgList.value.scrollTop = msgList.value.scrollHeight;
  }
}

//复制文本相关
// 复制按钮文字与定时器（加入到 script setup）
const copyButtonText = ref("复制");
let _copyTimer: number | null = null;

// 把 HTML 文本转为纯文本（保留 <br> 换行）
function stripHtml(html = ""): string {
  if (typeof document === "undefined") {
    // SSR 安全返回
    return html.replace(/<br\s*\/?>/gi, "\n").replace(/<[^>]+>/g, "");
  }
  const div = document.createElement("div");
  const withBreaks = String(html).replace(/<br\s*\/?>/gi, "\n");
  div.innerHTML = withBreaks;
  return div.textContent || div.innerText || "";
}

// 根据 chatLog.build 出可读的纯文本（含时间戳）
function buildChatPlainText(): string {
  // chatLog 是你已有的 ref<ChatMsg[]>
  return chatLog.value
    .map((msg) => {
      // 尝试把 msg.id 当作时间戳（你的代码里确实用 Date.now() 作为 id）
      const time = new Date(msg.id).toLocaleString();
      const who = msg.role === "user" ? "你" : "琳奈";
      const text = stripHtml(msg.text);
      return `[${time}] ${who}: ${text}`;
    })
    .join("\n\n");
}

// 回退复制：execCommand
function fallbackCopyText(text: string) {
  const textarea = document.createElement("textarea");
  textarea.value = text;
  textarea.style.position = "fixed"; // 防止滚动到页面底部
  textarea.style.left = "-9999px";
  textarea.style.top = "0";
  document.body.appendChild(textarea);
  textarea.select();
  textarea.setSelectionRange(0, textarea.value.length);
  const ok = document.execCommand("copy");
  document.body.removeChild(textarea);
  if (!ok) throw new Error("execCommand copy failed");
}

// 主复制函数（在模板里绑定 @click="copyChat"）
async function copyChat() {
  const text = buildChatPlainText();
  if (!text) {
    copyButtonText.value = "无内容可复制";
    clearTimeout(_copyTimer as number);
    _copyTimer = window.setTimeout(() => (copyButtonText.value = "复制"), 1600);
    return;
  }

  try {
    if (navigator.clipboard && navigator.clipboard.writeText) {
      await navigator.clipboard.writeText(text);
    } else {
      fallbackCopyText(text);
    }
    copyButtonText.value = "已复制";
  } catch (err) {
    try {
      // 再试一次回退方案
      fallbackCopyText(text);
      copyButtonText.value = "已复制";
    } catch (e) {
      console.error("复制失败：", e);
      copyButtonText.value = "复制失败";
    }
  } finally {
    clearTimeout(_copyTimer as number);
    _copyTimer = window.setTimeout(() => (copyButtonText.value = "复制"), 1600);
  }
}

watch(
  chatLog,
  async () => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(chatLog.value));
    await scrollToBottom();
  },
  { deep: true }
);

function handleBeforeUnload() {
  stats.totalTime += Date.now() - sessionStart;
  saveStats();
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
  scrollToBottom();
  window.addEventListener("beforeunload", handleBeforeUnload);
  Imgtimer = window.setInterval(() => {
    currentIndex.value =
      (currentIndex.value + 1) % Math.max(1, randomFive.value.length);
  }, 5200);
});

onBeforeUnmount(() => {
  window.removeEventListener("beforeunload", handleBeforeUnload);
  if (Imgtimer) clearInterval(Imgtimer);
  if (_copyTimer) clearTimeout(_copyTimer);
});
</script>

<style scoped lang="scss">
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

/* 半透明变体 */
$mint-core-08: rgba(63, 203, 183, 0.08);
$mint-core-12: rgba(63, 203, 183, 0.12);
$mint-core-20: rgba(63, 203, 183, 0.2);
$mint-core-30: rgba(63, 203, 183, 0.3);
$coral-accent-08: rgba(255, 155, 191, 0.08);
$coral-accent-12: rgba(255, 155, 191, 0.12);
$coral-accent-20: rgba(255, 155, 191, 0.2);
$seafoam-10: rgba(159, 238, 226, 0.1);
$pearl-80: rgba(255, 255, 255, 0.8);
$pearl-60: rgba(255, 255, 255, 0.6);
$pearl-40: rgba(255, 255, 255, 0.4);
$text-deep-80: rgba(5, 57, 56, 0.8);
$text-deep-60: rgba(5, 57, 56, 0.6);

/* ====== 琳奈风格 · 聊天页（薄荷珊瑚全息版） ====== */
.chat-page {
  padding-top: 64px;
  min-height: 100vh;
  font-family: "Noto Sans SC", "PingFang SC", "Helvetica Neue", Arial,
    sans-serif;
  color: $text-deep;
  display: flex;
  flex-direction: column;
  background: linear-gradient(
    135deg,
    $mint-start 0%,
    $mint-end 50%,
    $seafoam 100%
  );
  position: relative;
  overflow-x: hidden;

  /* 全息光效层 */
  &::before {
    content: "";
    position: fixed;
    inset: 0;
    background: radial-gradient(
        600px 160px at 10% 8%,
        $seafoam-10,
        transparent 12%
      ),
      radial-gradient(420px 120px at 78% 18%, $coral-accent-08, transparent 12%),
      radial-gradient(
        300px 100px at 50% 90%,
        rgba(155, 232, 216, 0.15),
        transparent 10%
      );
    pointer-events: none;
    z-index: 0;
    mix-blend-mode: overlay;
    filter: blur(4px);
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
    background-size: 30px 30px;
    pointer-events: none;
    z-index: 0;
    opacity: 0.6;
  }

  .carousel {
    position: absolute;
    inset: 0;
    z-index: 0;
    pointer-events: none;

    &::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(
        180deg,
        rgba(233, 255, 251, 0.15),
        rgba(215, 255, 246, 0.25)
      );
      pointer-events: none;
      z-index: 1;
      mix-blend-mode: soft-light;
    }

    .carousel-image {
      position: absolute;
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0;
      filter: blur(0.6px) saturate(1.1) brightness(1.05) contrast(0.98);
      transition: opacity 560ms ease,
        transform 760ms cubic-bezier(0.2, 0.9, 0.2, 1);

      &.active {
        opacity: 1;
        transform: scale(1.02);
      }
    }
  }

  .carousel2 {
    display: none;
  }

  .chat-container {
    flex: 1;
    width: 920px;
    max-width: calc(100% - 32px);
    margin: 0 auto;
    padding: 24px;
    display: flex;
    flex-direction: column;
    gap: 16px;
    z-index: 9;
    position: relative;
  }

  /* 统计面板：珠光玻璃 + 薄荷边框 */
  .stats-panel {
    display: flex;
    align-items: center;
    background: linear-gradient(135deg, $pearl-80, rgba(255, 255, 255, 0.9));
    padding: 12px 20px;
    border-radius: 16px;
    font-size: 14px;
    color: $text-muted;
    justify-content: space-around;
    box-shadow: 0 12px 34px rgba(6, 29, 29, 0.08), inset 0 1px 0 $pearl,
      0 0 0 1px $glass-border;
    border: 1px solid $glass-border;
    backdrop-filter: blur(8px) saturate(1.2);
    position: relative;
    overflow: hidden;

    /* 全息装饰线 */
    &::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 2px;
      background: $holo-grad;
      opacity: 0.4;
      z-index: 1;
    }

    .stat-item {
      display: flex;
      flex-direction: row;
      align-items: center;

      .label {
        font-size: 11px;
        color: $text-muted;
        margin-bottom: 4px;
        font-weight: 500;
        text-transform: uppercase;
        letter-spacing: 0.5px;
      }

      span {
        color: $mint-core;
        font-weight: 800;
        font-size: 16px;
        text-shadow: 0 0 8px rgba(63, 203, 183, 0.1);
      }
    }

    .detail-btn {
      background: $mint-core;
      border: none;
      border-radius: 10px;
      color: $pearl;
      padding: 8px 16px;
      cursor: pointer;
      font-size: 13px;
      font-weight: 700;
      transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
      box-shadow: 0 6px 20px rgba(63, 203, 183, 0.2),
        inset 0 1px 0 rgba(255, 255, 255, 0.3);

      &:hover {
        background: rgba($mint-core, 5%);
        transform: translateY(-2px);
        box-shadow: 0 12px 28px rgba(63, 203, 183, 0.3),
          inset 0 1px 0 rgba(255, 255, 255, 0.4);
      }

      &:active {
        transform: translateY(0);
      }

      &:focus-visible {
        outline: none;
        box-shadow: 0 0 0 3px rgba(63, 203, 183, 0.2),
          0 6px 20px rgba(63, 203, 183, 0.2);
      }
    }
  }

  .messages {
    flex: 1;
    overflow-y: auto;
    padding: 16px 0 140px;
    overscroll-behavior: contain;
    scroll-behavior: smooth;
    max-height: 72vh;
    z-index: 6;
  }

  /* 消息气泡：薄荷珊瑚风格 */
  .message {
    display: flex;
    align-items: flex-start;
    margin-bottom: 18px;
    color: $text-deep;
    position: relative;

    &.user {
      flex-direction: row-reverse;
    }

    &.error .bubble {
      background: linear-gradient(
        135deg,
        rgba(255, 155, 191, 0.1),
        rgba(255, 155, 191, 0.05)
      );
      border: 1px solid rgba(255, 155, 191, 0.2);
      box-shadow: 0 8px 26px rgba(255, 155, 191, 0.1);

      &::after {
        background: linear-gradient(
          90deg,
          rgba(255, 155, 191, 0.1),
          rgba(255, 155, 191, 0.05)
        );
      }
    }

    &.egg .bubble {
      border: 1px solid $glass-border;
      box-shadow: 0 8px 26px rgba(63, 203, 183, 0.1),
        0 0 20px rgba(255, 155, 191, 0.1);
      transition: all 0.28s cubic-bezier(0.2, 0.9, 0.2, 1);
    }

    .avatar {
      width: 52px;
      height: 52px;
      border-radius: 50%;
      margin: 0 14px;
      background-size: cover;
      background-position: center;
      flex-shrink: 0;
      z-index: 10;
      box-shadow: 0 8px 28px rgba(6, 29, 29, 0.1), inset 0 1px 0 $pearl;
      border: 2px solid $pearl;
      background-clip: padding-box;
      transition: all 0.3s ease;

      &.bot {
        background-image: url("@/assets/avatar/changli.png");
        box-shadow: 0 10px 34px rgba(63, 203, 183, 0.15), inset 0 1px 0 $pearl;
        border: 2px solid $mint-core;

        &:hover {
          transform: scale(1.05) rotate(5deg);
          box-shadow: 0 15px 40px rgba(63, 203, 183, 0.25), inset 0 1px 0 $pearl;
        }
      }

      &.user {
        background: linear-gradient(135deg, $pearl, $pearl-80);
        box-shadow: 0 8px 22px rgba(6, 29, 29, 0.1), inset 0 1px 0 $pearl;
        border: 2px solid $coral-accent;

        &:hover {
          transform: scale(1.05) rotate(-5deg);
          box-shadow: 0 15px 40px rgba(255, 155, 191, 0.2), inset 0 1px 0 $pearl;
        }
      }
    }

    .bubble {
      max-width: 78%;
      background: linear-gradient(135deg, $pearl-80, $pearl-60);
      border: 1px solid $glass-border;
      padding: 16px 20px;
      border-radius: 20px;
      line-height: 1.7;
      word-break: break-word;
      box-shadow: 0 10px 30px rgba(6, 29, 29, 0.08), inset 0 1px 0 $pearl;
      transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
      color: $text-deep;
      position: relative;
      overflow: visible;
      backdrop-filter: blur(4px) saturate(1.2);

      /* 全息内衬高光条 */
      &::after {
        content: "";
        position: absolute;
        left: 10px;
        right: 10px;
        top: 8px;
        height: 8px;
        border-radius: 8px;
        background: $holo-grad;
        opacity: 0.3;
        pointer-events: none;
        mix-blend-mode: overlay;
        filter: blur(2px);
        z-index: 1;
      }

      &:hover {
        box-shadow: 0 18px 44px rgba(6, 29, 29, 0.12),
          0 0 30px rgba(63, 203, 183, 0.08);
        transform: translateY(-3px);
      }

      &.loading {
        color: $text-deep-80;
        opacity: 0.9;
      }

      /* bot 消息气泡 */
      .message.bot & {
        border-radius: 20px 20px 20px 8px;
        background: linear-gradient(
          135deg,
          $pearl-80,
          rgba(159, 238, 226, 0.2)
        );
        border-left: 3px solid $mint-core;
        box-shadow: 0 12px 36px rgba(63, 203, 183, 0.1), inset 0 1px 0 $pearl;
      }

      /* user 消息气泡 */
      .message.user & {
        border-radius: 20px 20px 8px 20px;
        background: linear-gradient(
          135deg,
          $pearl-80,
          rgba(255, 155, 191, 0.15)
        );
        border-right: 3px solid $coral-accent;
      }

      .dots {
        display: inline-flex;
        align-items: center;
        margin-left: 8px;

        .dot {
          opacity: 0;
          font-size: 18px;
          animation: blink 1.2s infinite;
          color: $mint-core;

          &:nth-child(1) {
            animation-delay: 0s;
          }
          &:nth-child(2) {
            animation-delay: 0.2s;
          }
          &:nth-child(3) {
            animation-delay: 0.4s;
          }
        }

        @keyframes blink {
          0%,
          100% {
            opacity: 0;
            transform: translateY(0);
          }
          50% {
            opacity: 1;
            transform: translateY(-4px);
            color: $mint-core;
          }
        }
      }
    }
  }

  /* 输入区：珠光玻璃 + 全息按钮 */
  .input-area {
    position: sticky;
    bottom: 16px;
    display: flex;
    align-items: center;
    background: linear-gradient(135deg, $pearl-80, $pearl-60);
    backdrop-filter: blur(10px) saturate(1.2);
    padding: 16px;
    gap: 12px;
    z-index: 30;
    border-radius: 20px;
    box-shadow: 0 18px 44px rgba(6, 29, 29, 0.12), inset 0 1px 0 $pearl,
      0 0 0 1px $glass-border;
    border: 1px solid $glass-border;

    textarea {
      flex: 1;
      padding: 14px 18px;
      background: $pearl;
      border: 1px solid $glass-border;
      color: $text-deep;
      font-size: 16px;
      line-height: 1.5;
      outline: none;
      resize: none;
      overflow: hidden;
      min-height: 52px;
      max-height: 160px;
      border-radius: 14px;
      box-shadow: inset 0 2px 6px rgba(6, 29, 29, 0.05), 0 1px 0 $pearl;
      transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);

      &::placeholder {
        color: $text-muted;
        font-weight: 500;
      }

      &:focus {
        border-color: $mint-core-30;
        box-shadow: 0 0 0 3px rgba(63, 203, 183, 0.1),
          inset 0 2px 6px rgba(6, 29, 29, 0.05);
        transform: translateY(-2px);
      }
    }

    .btn-group {
      display: flex;
      gap: 8px;

      button {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        width: 44px;
        height: 44px;
        padding: 0;
        border: none;
        border-radius: 12px;
        background: linear-gradient(135deg, $pearl, $pearl-80);
        color: $mint-core;
        cursor: pointer;
        transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
        box-shadow: 0 6px 18px rgba(6, 29, 29, 0.08), inset 0 1px 0 $pearl;
        border: 1px solid $glass-border;
        font-size: 18px;
        font-weight: bold;

        &:hover {
          transform: translateY(-3px) scale(1.05);
          background: $mint-core;
          color: $pearl;
          box-shadow: 0 12px 28px rgba(63, 203, 183, 0.2),
            inset 0 1px 0 rgba(255, 255, 255, 0.3);
        }

        &:active {
          transform: translateY(-1px) scale(1);
        }

        &:disabled {
          opacity: 0.5;
          cursor: not-allowed;
          transform: none;
        }
      }

      .clear-btn {
        font-size: 20px;
        line-height: 1;
      }
    }

    .send-btn {
      padding: 0 24px;
      height: 44px;
      border: none;
      border-radius: 22px;
      background: $holo-grad;
      color: $text-deep;
      font-weight: 800;
      font-size: 16px;
      cursor: pointer;
      box-shadow: 0 12px 36px rgba(63, 203, 183, 0.2),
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
        transform: translateY(-4px);
        box-shadow: 0 18px 46px rgba(63, 203, 183, 0.3),
          inset 0 1px 0 rgba(255, 255, 255, 0.5);

        &::before {
          left: 100%;
        }
      }

      &:disabled {
        opacity: 0.5;
        cursor: not-allowed;
        box-shadow: none;
        transform: none;
      }

      &:focus-visible {
        outline: none;
        box-shadow: 0 0 0 4px rgba(63, 203, 183, 0.2),
          0 12px 36px rgba(63, 203, 183, 0.2);
      }
    }

    .Alldetail-btn {
      display: none;
      margin-left: 4px;
      background: $mint-core;
      border: none;
      border-radius: 10px;
      padding: 10px 16px;
      color: $pearl;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 6px 20px rgba(63, 203, 183, 0.2),
        inset 0 1px 0 rgba(255, 255, 255, 0.3);

      &:hover {
        background: rgba($mint-core, 5%);
        transform: translateY(-2px);
        box-shadow: 0 12px 28px rgba(63, 203, 183, 0.3),
          inset 0 1px 0 rgba(255, 255, 255, 0.4);
      }
    }

    .copy-btn {
      margin-left: 8px;
      padding: 0 18px;
      height: 44px;
      border-radius: 14px;
      border: none;
      cursor: pointer;
      font-weight: 700;
      font-size: 14px;
      background: linear-gradient(135deg, $pearl, $pearl-80);
      color: $mint-core;
      box-shadow: 0 8px 20px rgba(6, 29, 29, 0.08), inset 0 1px 0 $pearl;
      transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
      border: 1px solid $glass-border;

      &:hover:not(:disabled) {
        transform: translateY(-3px);
        box-shadow: 0 12px 28px rgba(63, 203, 183, 0.15), inset 0 1px 0 $pearl;
        background: $mint-core;
        color: $pearl;
      }

      &:disabled {
        opacity: 0.45;
        cursor: not-allowed;
        transform: none;
      }
    }
  }

  /* 模态框（珠光玻璃箱） */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: linear-gradient(
      135deg,
      rgba(233, 255, 251, 0.9),
      rgba(215, 255, 246, 0.95)
    );
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 2000;
    padding: 16px;
    backdrop-filter: blur(6px);

    .modal-content {
      width: 400px;
      max-width: 100%;
      background: linear-gradient(135deg, $pearl-80, $pearl-60);
      backdrop-filter: blur(12px) saturate(1.2);
      border-radius: 20px;
      padding: 28px;
      color: $text-deep;
      box-shadow: 0 20px 60px rgba(6, 29, 29, 0.15), inset 0 1px 0 $pearl,
        0 0 0 1px $glass-border;
      border: 1px solid $glass-border;
      animation: fadeInUp 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
      position: relative;
      overflow: hidden;

      /* 全息装饰角 */
      &::before {
        content: "";
        position: absolute;
        top: 0;
        right: 0;
        width: 80px;
        height: 80px;
        background: $holo-grad;
        border-radius: 0 20px 0 80px;
        opacity: 0.15;
        pointer-events: none;
      }

      h3 {
        margin: 0 0 20px 0;
        font-size: 22px;
        font-weight: 800;
        text-align: center;
        background: $holo-grad;
        -webkit-background-clip: text;
        background-clip: text;
        -webkit-text-fill-color: transparent;
        color: transparent;
        padding-bottom: 12px;
        border-bottom: 2px solid $glass-border;
        position: relative;
        z-index: 1;
      }

      .detail-list {
        list-style: none;
        padding: 0;
        margin: 20px 0 28px;
        line-height: 1.7;
        font-size: 15px;
        color: $text-deep-80;
        position: relative;
        z-index: 1;

        li {
          margin-bottom: 12px;
          padding: 8px 12px;
          background: rgba(255, 255, 255, 0.5);
          border-radius: 10px;
          border-left: 3px solid $mint-core;
          transition: all 0.2s ease;

          &:nth-child(even) {
            border-left-color: $coral-accent;
          }

          &:hover {
            background: rgba(255, 255, 255, 0.7);
            transform: translateX(4px);
          }

          &:last-child {
            margin-bottom: 0;
          }
        }
      }

      .close-btn {
        display: block;
        margin: 0 auto;
        padding: 12px 28px;
        background: $holo-grad;
        color: $text-deep;
        border: none;
        border-radius: 14px;
        cursor: pointer;
        font-weight: 800;
        font-size: 16px;
        box-shadow: 0 12px 36px rgba(63, 203, 183, 0.2),
          inset 0 1px 0 rgba(255, 255, 255, 0.4);
        transition: all 0.3s cubic-bezier(0.2, 0.9, 0.2, 1);
        position: relative;
        overflow: hidden;
        z-index: 1;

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

        &:hover {
          transform: translateY(-4px);
          box-shadow: 0 18px 46px rgba(63, 203, 183, 0.3),
            inset 0 1px 0 rgba(255, 255, 255, 0.5);

          &::before {
            left: 100%;
          }
        }

        &:active {
          transform: translateY(-2px);
        }

        &:focus-visible {
          outline: none;
          box-shadow: 0 0 0 4px rgba(63, 203, 183, 0.2),
            0 12px 36px rgba(63, 203, 183, 0.2);
        }
      }
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(20px) scale(0.98);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    @media (max-width: 480px) {
      .modal-content {
        width: 100%;
        padding: 20px;
        border-radius: 16px;

        h3 {
          font-size: 20px;
        }

        .close-btn {
          width: 100%;
          padding: 14px;
          border-radius: 12px;
        }
      }
    }
  }

  /* 响应式设计 */
  @media (max-width: 768px) {
    padding-top: 48px;

    .carousel1 {
      display: none;
    }

    .carousel2 {
      display: block;
    }

    .stats-panel {
      display: none;
    }

    .chat-container {
      width: 100%;
      max-width: 100%;
      padding: 16px;
      gap: 12px;
    }

    .messages {
      padding: 12px 0 120px;
      max-height: 65vh;
    }

    .message {
      margin-bottom: 16px;

      .avatar {
        width: 42px;
        height: 42px;
        margin: 0 10px;
      }

      .bubble {
        padding: 14px 16px;
        font-size: 15px;
        max-width: 82%;
        border-radius: 18px;

        .message.bot & {
          border-radius: 18px 18px 18px 6px;
        }

        .message.user & {
          border-radius: 18px 18px 6px 18px;
        }
      }
    }

    .input-area {
      flex-direction: column;
      align-items: stretch;
      padding: 12px;
      border-radius: 16px;
      gap: 10px;

      textarea {
        width: 100%;
        min-height: 48px;
        font-size: 15px;
      }

      .btn-group {
        width: 100%;
        justify-content: center;

        button {
          width: 42px;
          height: 42px;
          font-size: 16px;
        }
      }

      .send-btn,
      .copy-btn {
        width: 100%;
        height: 44px;
        font-size: 15px;
      }

      .Alldetail-btn {
        display: block;
        width: 100%;
        margin-left: 0;
        margin-top: 8px;
      }
    }
  }
}

/* ====== 轻量动效关键帧 ====== */
@keyframes tide-flow {
  0% {
    transform: translateY(0) translateX(0) rotate(-2deg);
    opacity: 0.8;
  }
  50% {
    transform: translateY(-8px) translateX(-6px) rotate(2deg);
    opacity: 1;
  }
  100% {
    transform: translateY(0) translateX(0) rotate(-2deg);
    opacity: 0.8;
  }
}

@keyframes ripple {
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

/* 消息过渡动画 */
.msg-enter-active,
.msg-leave-active {
  transition: all 0.4s cubic-bezier(0.2, 0.9, 0.2, 1);
}

.msg-enter-from {
  opacity: 0;
  transform: translateY(20px) scale(0.95);
}

.msg-enter-to {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.msg-leave-from {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.msg-leave-to {
  opacity: 0;
  transform: translateY(-20px) scale(0.95);
}
</style>