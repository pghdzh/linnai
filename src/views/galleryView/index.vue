<template>
  <div class="gallery-container">
    <button class="upload-btn" @click="openUploadModal">上传图片</button>

    <section class="gallery section">
      <div class="sort-controls">
        <button @click="toggleSort" class="sort-btn">
          按 {{ sortBy === "like_count" ? "点赞量" : "最新上传" }} 排序
        </button>
      </div>
      <div class="gallery-grid">
        <div
          v-for="(img, index) in images"
          :key="img.id"
          class="card"
          @click="openLightbox(index)"
          ref="cards"
        >
          <div class="card-inner">
            <img
              :src="img.src"
              :alt="img.alt"
              loading="lazy"
              @load="onImageLoad($event)"
            />
            <div class="overlay">
              <span>查看大图</span>
            </div>
            <button class="like-btn" @click.stop="handleLike(img)">
              <i class="heart" :class="{ liked: img.liked }"></i>
              <span class="like-count">{{ img.likeCount }}</span>
            </button>
          </div>
        </div>
      </div>
      <!-- sentinel：用于触发无限滚动 -->
      <div ref="sentinel" class="sentinel"></div>
      <!-- 可选：加载中/结束提示 -->
      <div class="loading" v-if="loading">加载中...</div>
      <div class="finished" v-if="finished">已全部加载</div>
    </section>
    <aside class="ranking-panel">
      <div class="panel-header" @click="expanded = !expanded">
        <h3 class="ranking-title">排行榜</h3>
        <span>共{{ imgTotal }}张</span>
        <span class="toggle-icon">{{ expanded ? "▾" : "▸" }}</span>
      </div>
      <transition name="fade">
        <ul v-if="expanded" class="ranking-list">
          <li
            v-for="(item, idx) in rankingList"
            :key="idx"
            class="ranking-item"
            :class="`rank-${idx + 1}`"
          >
            <span class="rank">{{ idx + 1 }}</span>
            <span class="name">{{ item.nickname }}</span>
            <span class="count">{{ item.count }} 张</span>
          </li>
        </ul>
      </transition>
    </aside>
    <!-- Lightbox Modal -->
    <div v-if="lightboxOpen" class="lightbox" @click.self="closeLightbox">
      <span class="close" @click="closeLightbox">✕</span>
      <span class="prev" @click.stop="prevImage">‹</span>
      <img :src="images[currentIndex].src" :alt="images[currentIndex].alt" />
      <span class="next" @click.stop="nextImage">›</span>
    </div>

    <!-- 上传弹窗 -->
    <div
      v-if="uploadModalOpen"
      class="upload-modal-overlay"
      @click.self="closeUploadModal"
    >
      <div class="upload-modal">
        <h3>批量上传图片</h3>
        <div class="tip-container">
          <ul class="tips-list">
            <li>
              审核规则： 1.不要色情倾向（不要露三点，我怕被封）
              2.要我能认出是琳奈。
            </li>
            <li>
              由于没有用户系统，我这边不好做审核反馈，但只要显示上传成功，我这边肯定能收到。
            </li>
            <li>
              如果图片数量较多请在b站私信联系我给我网盘链接，因为我云服务器比较小一次性上传太多图片可能会导致上传不上，感谢理解。
            </li>
            <li>
              因为审核上传一次比较麻烦，所以审核时间不定，最晚一周，感谢谅解。
            </li>
          </ul>
        </div>
        <p class="stats">
          今日已上传：<strong>{{ uploadedToday }}</strong> 张，
          剩余可上传：<strong>{{ remaining }}</strong> 张
        </p>
        <label>
          昵称（必填）：
          <input v-model="nickname" type="text" placeholder="请输入昵称" />
        </label>
        <label>
          选择图片（最多 {{ remaining }} 张）：
          <input
            ref="fileInput"
            type="file"
            multiple
            accept="image/*"
            @change="handleFileSelect"
          />
        </label>
        <p class="tip" v-if="selectedFiles.length">
          已选 {{ selectedFiles.length }} 张
        </p>
        <div class="modal-actions">
          <button :disabled="!canSubmit || isUploading" @click="submitUpload">
            {{ isUploading ? "上传中..." : "立即上传" }}
          </button>
          <button class="cancel" @click="closeUploadModal">取消</button>
        </div>
      </div>
    </div>

    <div class="floating-chibis">
      <img
        v-for="(pet, i) in chibiList"
        :key="i"
        :src="pet.src"
        :style="{ top: pet.top + 'px', left: pet.left + 'px' }"
        class="chibi-img"
      />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, onMounted, computed, nextTick, onBeforeUnmount } from "vue";
import { uploadImages } from "@/api/modules/images"; // 前面封装的上传接口
import { getRankingList } from "@/api/modules/ranking"; // 根据你的实际路径调整
import { gsap } from "gsap"; // ← 本地引入
import { getImagesLikesList, likeImage } from "@/api/modules/imagesLikes";
import { debounce } from "lodash";
import { ElMessage } from "element-plus";
const sortBy = ref<"uploaded_at" | "like_count">("like_count");
const order = ref<"asc" | "desc">("desc");
function toggleSort() {
  if (sortBy.value === "uploaded_at") {
    sortBy.value = "like_count";
    order.value = "desc";
  } else {
    sortBy.value = "uploaded_at";
    order.value = "desc";
  }
  pageImage.value = 1;
  images.value = [];
  finished.value = false;
  window.scrollTo(0, 0);
  loadNextPage();
}
// 获取已点赞 ID 数组
function getLikedIds(): number[] {
  const data = localStorage.getItem("likedImageIds");
  return data ? JSON.parse(data) : [];
}

// 保存已点赞 ID 数组
function setLikedIds(ids: number[]) {
  localStorage.setItem("likedImageIds", JSON.stringify(ids));
}

async function handleLike(img: ImageItem) {
  if (img.liked) return; // 已点过就不重复调用

  try {
    await likeImage(img.id); // 调用后端接口
    img.likeCount += 1; // 本地更新点赞数
    img.liked = true; // 标记已点赞

    // 更新 localStorage
    const likedIds = getLikedIds();
    likedIds.push(img.id);
    setLikedIds(likedIds);
  } catch (error) {
    console.error("点赞失败", error);
    alert("点赞失败，请稍后重试");
  }
}

interface ImageItem {
  src: string;
  alt: string;
  likeCount: number;
  id: number;
  liked: Boolean;
}

interface RankingItem {
  id?: number; // 如果接口返回有 id，可加上
  nickname: string;
  count: number;
}
const rankingList = ref<RankingItem[]>([]);
const expanded = ref(true);

// 默认分页参数（如不分页可省略）
const page = 1;
const pageSize = 99;

const fetchRanking = async () => {
  const res = await getRankingList({
    page,
    pageSize,
    character_key: "linnai",
  });
  if (res.success) {
    rankingList.value = res.data;
  } else {
    console.error("获取排行榜失败", res.message);
  }
};

// 响应式存放最终图片列表
const images = ref<ImageItem[]>([]);

const pageImage = ref(1);
const limit = ref(10);
const loading = ref(false);
const finished = ref(false);

const sentinel = ref<HTMLElement | null>(null);

// 1. 在外层创建一个单例 observerCard
const observerCard = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add("visible");
        observerCard.unobserve(entry.target);
      }
    });
  },
  { threshold: 0.1 }
);
// 2. 每次有新卡片时，都调用这个方法去挂载观察
async function observeNewCards(startIndex = 0) {
  await nextTick();
  const cards = document.querySelectorAll<HTMLElement>(".card");
  for (let i = startIndex; i < cards.length; i++) {
    observerCard.observe(cards[i]);
  }
}
const imgTotal = ref(0);
const fixImageUrl = (url: string): string => {
  if (url.includes('127.0.0.1')) {
    // 将 127.0.0.1 替换为当前页面的完整源（协议+域名）
    return url.replace('http://127.0.0.1', window.location.origin);
  }
  return url;
};
async function loadNextPage() {
  if (loading.value || finished.value) return;
  loading.value = true;
  try {
    const res = await getImagesLikesList({
      page: pageImage.value,
      limit: limit.value,
      sortBy: sortBy.value,
      character_key: "linnai",
      order: order.value,
    });
    imgTotal.value = res.total;
    const likedIds = getLikedIds();
    const list = (
      res.images as Array<{ url: string; like_count: number; id: number }>
    ).map((item) => ({
      src: fixImageUrl(item.url),
      alt: "",
      likeCount: item.like_count,
      id: item.id, // 如果需要的话，方便点赞用
      liked: likedIds.includes(item.id),
    }));
    if (list.length === 0) {
      finished.value = true;
      return;
    }
    // 记录加载前的长度，方便后面找出“新增”节点
    const oldLength = images.value.length;
    const existingIds = new Set(images.value.map((i) => i.id));
    const filtered = list.filter((item) => !existingIds.has(item.id));
    images.value.push(...filtered);
    pageImage.value++;

    observeNewCards(oldLength);
  } catch (err) {
    console.error(err);
  } finally {
    loading.value = false;
  }
}

// 3. 给 loadNextPage 包装一个防抖版
const debouncedLoad = debounce(
  () => {
    loadNextPage();
  },
  200,
  { leading: true, trailing: false }
);

const lightboxOpen = ref(false);
const currentIndex = ref(0);

function openLightbox(index: number) {
  currentIndex.value = index;
  lightboxOpen.value = true;
}
function closeLightbox() {
  lightboxOpen.value = false;
}
function prevImage() {
  currentIndex.value =
    (currentIndex.value + images.value.length - 1) % images.value.length;
}
function nextImage() {
  currentIndex.value = (currentIndex.value + 1) % images.value.length;
}

// 渐显＆Blur‑Up 效果
function onImageLoad(e: Event) {
  const img = e.target as HTMLImageElement;
  const card = img.closest(".card");
  card?.classList.add("loaded");
}

// 上传弹窗逻辑

const uploadModalOpen = ref(false);
const nickname = ref("");
const fileInput = ref<HTMLInputElement>();
const selectedFiles = ref<File[]>([]);

// 从 localStorage 读取“今天”已上传数量
function getTodayKey() {
  return `uploaded_${new Date().toISOString().slice(0, 10)}`;
}
const uploadedToday = ref<number>(
  Number(localStorage.getItem(getTodayKey()) || 0)
);
const remaining = computed(() => Math.max(27 - uploadedToday.value, 0));

// 控制提交按钮
const canSubmit = computed(() => {
  return (
    nickname.value.trim().length > 0 &&
    selectedFiles.value.length > 0 &&
    selectedFiles.value.length <= remaining.value
  );
});

// 放在 script 顶部，或者 utils 里
function clearOldUploadRecords() {
  const today = new Date();
  const storage = window.localStorage;
  for (const key of Object.keys(storage)) {
    if (!key.startsWith("uploaded_")) continue;

    // key 格式 uploaded_YYYY-MM-DD
    const dateStr = key.slice("uploaded_".length);
    const recordDate = new Date(dateStr);
    if (isNaN(recordDate.getTime())) continue;

    // 计算相差天数
    const diffMs = today.getTime() - recordDate.getTime();
    const diffDays = diffMs / (1000 * 60 * 60 * 24);

    // 如果超过 2 天，就删掉
    if (diffDays > 2) {
      storage.removeItem(key);
    }
  }
}

function openUploadModal() {
  clearOldUploadRecords();
  nickname.value = "";
  selectedFiles.value = [];
  if (fileInput.value) fileInput.value.value = "";
  // 每次打开重新刷新已上传数
  uploadedToday.value = Number(localStorage.getItem(getTodayKey()) || 0);
  uploadModalOpen.value = true;
}
function closeUploadModal() {
  uploadModalOpen.value = false;
}

// 本地截断到剩余数量
function handleFileSelect(e: Event) {
  const files = Array.from((e.target as HTMLInputElement).files || []);

  if (!files) return;

  const validFiles: File[] = [];
  for (const file of files) {
    if (file.size > 20 * 1024 * 1024) {
      alert(`文件太大：${file.name}，请控制在 20MB 内`);
      continue;
    }
    validFiles.push(file);
  }

  if (validFiles.length === 0) return;

  if (validFiles.length > remaining.value) {
    alert(
      `今天最多还能上传 ${remaining.value} 张，已为你截取前 ${remaining.value} 张`
    );
    selectedFiles.value = files.slice(0, remaining.value);
  } else {
    selectedFiles.value = files;
  }
}
const isUploading = ref(false);
async function submitUpload() {
  if (!canSubmit.value) {
    ElMessage.warning("请填写昵称和选择要上传的图片");
    return;
  }
  isUploading.value = true;
  try {
    const res = await uploadImages(
      selectedFiles.value,
      nickname.value.trim(),
      "linnai"
    );
    const uploadedCount = res.data.length;
    // 更新 localStorage
    uploadedToday.value += uploadedCount;
    localStorage.setItem(getTodayKey(), String(uploadedToday.value));

    alert(`成功上传 ${uploadedCount} 张图片`);
    closeUploadModal();
    // …可选：刷新画廊列表或把新图片追加到 images …
  } catch (err: any) {
    console.error(err);
    alert(err.message || "上传失败");
  } finally {
    isUploading.value = false;
  }
}

interface Chibi {
  src: string;
  top: number;
  left: number;
}

const chibiList = ref<Chibi[]>([]);
let sentinelObserver: IntersectionObserver;
// Scroll-triggered lazy animation
onMounted(async () => {
  // 1. 拉排行榜
  await fetchRanking();

  // 2. 拉第一页图片并挂载动画 observer
  await loadNextPage(); // 内部会调用 observeNewCards(oldLen)
  // 对首次卡片做一次完整 observe
  observeNewCards(0);

  // 3. 初始化 sentinelObserver，再 observe
  sentinelObserver = new IntersectionObserver(
    (entries) => {
      if (entries[0].isIntersecting) debouncedLoad();
    },
    { rootMargin: "0px", threshold: 0.1 }
  );
  if (sentinel.value) {
    sentinelObserver.observe(sentinel.value);
  }
  // 1. 基础配置信息
  const total = 6;
  let pickCount = 3; // 每次抽取 3 张
  const vw = window.innerWidth;
  const vh = window.innerHeight;
  const isMobile = window.innerWidth <= 768;
  // 如果已知单张小人图片的宽高，可避免超出边界；
  // 假设小人图片宽 100px、高 100px，按需替换：
  const imgWidth = 100;
  const imgHeight = 100;

  // 2. Fisher–Yates 洗牌函数
  function shuffle(array) {
    for (let i = array.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [array[i], array[j]] = [array[j], array[i]];
    }
    return array;
  }

  // 3. 随机选出 3 个编号
  if (isMobile) {
    pickCount = 1;
  }
  const nums = shuffle(Array.from({ length: total }, (_, k) => k + 1));
  const picks = nums.slice(0, pickCount);

  // 4. 生成随机位置并填充 chibiList
  chibiList.value = []; // 先清空
  picks.forEach((i) => {
    chibiList.value.push({
      src: `/QImages/1 (${i}).webp`,
      left: Math.random() * (vw - imgWidth), // 保证不超出左右边界
      top: Math.random() * (vh - imgHeight), // 保证不超出上下边界
    });
  });

  // 2. 等 img 渲染到 DOM
  await nextTick();

  // 3. 给每个小人绑定 GSAP 动画
  const imgs = document.querySelectorAll<HTMLImageElement>(".chibi-img");
  imgs.forEach((img, index) => {
    const padding = 200; // 边缘预留空间
    // ✅ 初始出场动画（闪现）
    gsap.fromTo(
      img,
      { opacity: 0, scale: 0.5 },
      {
        opacity: 1,
        scale: 1,
        duration: 0.8,
        ease: "back.out(2)",
        delay: 0.2 * index,
      }
    );

    // ✅ 鼠标靠近闪避
    img.addEventListener("mouseenter", () => {
      gsap.killTweensOf(img);

      gsap.to(img, {
        x: "+=" + ((Math.random() - 0.5) * 400).toFixed(0),
        y: "+=" + ((Math.random() - 0.5) * 400).toFixed(0),
        duration: 1.2,
        ease: "back.out(2)",
        onComplete: () => {
          // 闪避完成后，再重新启用动画
          animate(img);
        },
      });
    });

    const animate = (img: HTMLImageElement) => {
      let { x, y } = img.getBoundingClientRect();
      let deltaX = (Math.random() - 0.5) * 200;
      let deltaY = (Math.random() - 0.5) * 200;

      // 预测一下偏移后的位置
      let nextX = x + deltaX;
      let nextY = y + deltaY;

      // 校正：防漂出左、右、上、下边界
      if (nextX < padding) deltaX = padding - x;
      if (nextX + img.width > window.innerWidth - padding)
        deltaX = window.innerWidth - padding - (x + img.width);
      if (nextY < padding) deltaY = padding - y;
      if (nextY + img.height > window.innerHeight - padding)
        deltaY = window.innerHeight - padding - (y + img.height);

      gsap.to(img, {
        x: `+=${deltaX.toFixed(0)}`,
        y: `+=${deltaY.toFixed(0)}`,
        rotation: `+=${((Math.random() - 0.5) * 60).toFixed(0)}`,
        duration: 2 + Math.random() * 2,
        ease: "power1.inOut",
        onComplete: () => animate(img),
      });
    };
    animate(img);
  });
});

onBeforeUnmount(() => {
  observerCard.disconnect();
  sentinelObserver.disconnect();
  // 以及你在 onMounted 里新建的其它 Observer
});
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

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* ========== 浮动chibi层 ========== */
.floating-chibis {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 99;
}

.chibi-img {
  position: absolute;
  width: 80px;
  user-select: none;
  transform-origin: center center;
  pointer-events: auto;
  z-index: 99;
  filter: drop-shadow(0 8px 20px rgba(5, 57, 56, 0.2)) saturate(1.1);
}

/* ========== 画廊容器（琳奈风） ========== */
.gallery-container {
  background: linear-gradient(180deg, $mint-start 0%, $mint-end 100%);
  color: $text-deep;
  min-height: 100vh;
  padding-bottom: 60px;
  padding-top: 20px;
  position: relative;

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

  .section {
    padding: 80px 20px;
    max-width: 1200px;
    margin: 0 auto;
    position: relative;
    z-index: 2;

    .sort-controls {
      margin: 24px 0 36px;
      display: flex;
      justify-content: center;

      .sort-btn {
        display: inline-flex;
        align-items: center;
        gap: 12px;
        padding: 14px 32px 14px 64px;
        font-size: 16px;
        line-height: 1;
        font-family: "Noto Sans SC", system-ui, sans-serif;
        cursor: pointer;
        border-radius: 30px;
        position: relative;
        overflow: hidden;
        border: 1px solid rgba($pearl, 0.8);
        color: $text-deep;
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.9) 0%,
          rgba($mint-start, 0.7) 100%
        );
        box-shadow: 0 6px 24px rgba(5, 57, 56, 0.1),
          0 2px 8px rgba($pearl, 0.5) inset;
        transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
        will-change: transform, box-shadow;
        font-weight: 700;

        /* 薄荷叶图标 */
        &::before {
          content: "";
          position: absolute;
          left: 20px;
          top: 50%;
          transform: translateY(-50%);
          width: 24px;
          height: 24px;
          background: linear-gradient(135deg, $mint-core 0%, $seafoam 100%);
          clip-path: polygon(50% 0%, 100% 35%, 85% 100%, 15% 100%, 0% 35%);
          box-shadow: 0 4px 12px rgba($mint-core, 0.3),
            inset 0 1px 2px rgba($pearl, 0.4);
          transition: all 300ms ease;
        }

        &:hover {
          transform: translateY(-5px) scale(1.05);
          box-shadow: 0 16px 48px rgba(5, 57, 56, 0.15),
            0 4px 16px rgba($pearl, 0.6) inset;
          border-color: rgba($mint-core, 0.4);

          &::before {
            transform: translateY(-50%) rotate(90deg);
            box-shadow: 0 8px 24px rgba($mint-core, 0.4),
              inset 0 1px 4px rgba($pearl, 0.6);
          }
        }

        &:active {
          transform: translateY(-2px) scale(1.02);
        }

        &:focus-visible {
          outline: none;
          box-shadow: 0 16px 48px rgba(5, 57, 56, 0.15),
            0 0 0 4px rgba($mint-core, 0.2);
        }
      }
    }

    /* 画廊网格 */
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 28px;

      .card {
        perspective: 1200px;
        opacity: 0;
        transform: translateY(20px);
        border-radius: 20px;
        overflow: hidden;

        &.visible {
          animation: fadeInUp 0.6s ease forwards;
        }

        &.loaded {
          .card-inner img {
            filter: none;
            opacity: 1;
          }
        }

        .card-inner {
          position: relative;
          border-radius: 20px;
          overflow: hidden;
          box-shadow: 0 8px 32px rgba(5, 57, 56, 0.12),
            0 2px 8px rgba($pearl, 0.5) inset;
          transform-style: preserve-3d;
          transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
          background: linear-gradient(
            135deg,
            rgba($pearl, 0.9) 0%,
            rgba($mint-start, 0.7) 100%
          );
          border: 1px solid rgba($pearl, 0.8);

          &:hover {
            transform: rotateY(8deg) rotateX(4deg) scale(1.05);
            box-shadow: 0 24px 64px rgba(5, 57, 56, 0.2),
              0 8px 24px rgba($pearl, 0.6) inset,
              0 0 0 1px rgba($mint-core, 0.3);
          }

          img {
            width: 100%;
            height: 280px;
            object-fit: cover;
            display: block;
            filter: blur(15px) saturate(0.8);
            opacity: 0.8;
            transition: filter 800ms ease, opacity 800ms ease;
          }

          .overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(
              to bottom,
              transparent 60%,
              rgba($text-deep, 0.2) 100%
            );
            display: flex;
            align-items: flex-end;
            justify-content: center;
            padding: 24px;
            opacity: 0;
            transform: translateY(10px);
            transition: all 400ms ease;

            span {
              color: $pearl;
              font-size: 16px;
              font-weight: 700;
              padding: 10px 24px;
              background: linear-gradient(
                135deg,
                rgba($mint-core, 0.9) 0%,
                rgba($seafoam, 0.8) 100%
              );
              border-radius: 30px;
              box-shadow: 0 4px 16px rgba(5, 57, 56, 0.2);
              border: 1px solid rgba($pearl, 0.5);
            }
          }

          &:hover .overlay {
            opacity: 1;
            transform: translateY(0);
          }

          .like-btn {
            position: absolute;
            top: 16px;
            right: 16px;
            background: rgba($pearl, 0.9);
            border: none;
            cursor: pointer;
            z-index: 6;
            display: flex;
            align-items: center;
            gap: 6px;
            padding: 8px 12px;
            border-radius: 30px;
            transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
            will-change: transform;
            box-shadow: 0 4px 16px rgba(5, 57, 56, 0.1),
              0 1px 4px rgba($pearl, 0.5) inset;
            border: 1px solid rgba($pearl, 0.8);

            &:hover {
              transform: scale(1.15) rotate(8deg);
              background: rgba($pearl, 0.95);
              box-shadow: 0 8px 24px rgba(5, 57, 56, 0.2),
                0 2px 8px rgba($pearl, 0.6) inset;
            }

            .heart {
              width: 24px;
              height: 24px;
              background: url("/icons/heart-red-outline.svg") no-repeat center;
              background-size: contain;
              transition: all 300ms ease;
              filter: drop-shadow(0 2px 4px rgba($coral-accent, 0.3));
            }

            .liked {
              background: url("/icons/heart-red-filled.svg") no-repeat center;
              background-size: contain;
              animation: pop 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
              position: relative;

              &::after {
                content: "";
                position: absolute;
                top: 50%;
                left: 50%;
                width: 40px;
                height: 40px;
                background: rgba($coral-accent, 0.15);
                border-radius: 50%;
                transform: translate(-50%, -50%) scale(0);
                animation: pulse 1.2s ease-out infinite;
                pointer-events: none;
              }
            }

            .like-count {
              font-size: 14px;
              color: $coral-accent;
              font-weight: 800;
              text-shadow: 0 1px 2px rgba($pearl, 0.5);
            }
          }

          @keyframes pulse {
            0% {
              transform: translate(-50%, -50%) scale(0.6);
              opacity: 0.8;
            }
            50% {
              transform: translate(-50%, -50%) scale(1.2);
              opacity: 0;
            }
            100% {
              transform: translate(-50%, -50%) scale(0.6);
              opacity: 0;
            }
          }

          @keyframes pop {
            0% {
              transform: scale(0.8);
              opacity: 0.6;
            }
            70% {
              transform: scale(1.2);
              opacity: 1;
            }
            100% {
              transform: scale(1);
              opacity: 1;
            }
          }
        }
      }
    }

    /* sentinel 和加载状态 */
    .sentinel {
      height: 1px;
      margin: 40px 0;
    }

    .loading {
      text-align: center;
      padding: 24px;
      color: $mint-core;
      font-weight: 700;
      font-size: 16px;
    }

    .finished {
      text-align: center;
      padding: 24px;
      color: $text-muted;
      font-size: 14px;
    }
  }

  /* ========== Lightbox（珠光幕布） ========== */
  .lightbox {
    position: fixed;
    inset: 0;
    background: rgba(233, 255, 251, 0.95);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 10;
    opacity: 0;
    animation: lightboxFadeIn 300ms ease forwards;

    img {
      max-width: 85%;
      max-height: 85%;
      border-radius: 16px;
      box-shadow: 0 24px 72px rgba(5, 57, 56, 0.2),
        0 8px 32px rgba($pearl, 0.5) inset;
      border: 1px solid rgba($pearl, 0.9);
      animation: imageZoomIn 400ms cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }

    .close,
    .prev,
    .next {
      position: absolute;
      color: $text-deep;
      font-size: 32px;
      cursor: pointer;
      user-select: none;
      padding: 12px;
      background: rgba($pearl, 0.9);
      border-radius: 50%;
      transition: all 300ms ease;
      border: 1px solid rgba($pearl, 0.8);
      box-shadow: 0 4px 16px rgba(5, 57, 56, 0.1),
        0 1px 4px rgba($pearl, 0.5) inset;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 56px;
      height: 56px;

      &:hover {
        transform: translateY(-4px) scale(1.1);
        background: $pearl;
        box-shadow: 0 8px 24px rgba(5, 57, 56, 0.2),
          0 2px 8px rgba($pearl, 0.6) inset;
        color: $mint-core;
      }
    }

    .close {
      top: 24px;
      right: 24px;
    }

    .prev {
      left: 24px;
      top: 50%;
      transform: translateY(-50%);
    }

    .next {
      right: 24px;
      top: 50%;
      transform: translateY(-50%);
    }

    @keyframes lightboxFadeIn {
      from {
        opacity: 0;
      }
      to {
        opacity: 1;
      }
    }

    @keyframes imageZoomIn {
      from {
        transform: scale(0.9);
        opacity: 0;
      }
      to {
        transform: scale(1);
        opacity: 1;
      }
    }
  }

  /* ========== 上传按钮（薄荷主色） ========== */
  .upload-btn {
    position: fixed;
    bottom: 32px;
    left: 24px;
    display: inline-flex;
    align-items: center;
    gap: 12px;
    padding: 16px 32px;
    font-size: 16px;
    z-index: 10;
    cursor: pointer;
    user-select: none;
    color: $pearl;
    background: linear-gradient(
      135deg,
      $mint-core 0%,
      color.adjust($mint-core, $lightness: 10%) 100%
    );
    border-radius: 30px;
    backdrop-filter: blur(10px);
    box-shadow: 0 12px 40px rgba($mint-core, 0.25),
      0 4px 16px rgba($pearl, 0.5) inset;
    transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
    border: 1px solid rgba($pearl, 0.8);
    font-weight: 700;

    /* 上传图标 */
    &::before {
      content: "+";
      font-size: 24px;
      font-weight: 300;
      width: 24px;
      height: 24px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    &:hover {
      transform: translateY(-6px) scale(1.08);
      box-shadow: 0 24px 64px rgba($mint-core, 0.35),
        0 8px 24px rgba($pearl, 0.6) inset;
      background: linear-gradient(
        135deg,
        color.adjust($mint-core, $lightness: 5%) 0%,
        color.adjust($mint-core, $lightness: 15%) 100%
      );
    }

    &:active {
      transform: translateY(-2px) scale(1.02);
    }
  }

  /* ========== 上传弹窗（珠光玻璃） ========== */
  .upload-modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 2000;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba($mint-start, 0.9);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    animation: overlayFadeIn 300ms ease;

    @keyframes overlayFadeIn {
      from {
        opacity: 0;
      }
      to {
        opacity: 1;
      }
    }
  }

  .upload-modal {
    position: relative;
    width: 720px;
    max-width: calc(100% - 40px);
    padding: 36px;
    border-radius: 24px;
    overflow: hidden;
    z-index: 2100;
    color: $text-deep;
    font-family: "Noto Sans SC", sans-serif;
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.95) 0%,
      rgba($mint-start, 0.9) 100%
    );
    border: 1px solid rgba($pearl, 0.8);
    backdrop-filter: blur(20px);
    box-shadow: 0 32px 96px rgba(5, 57, 56, 0.15),
      0 8px 32px rgba($pearl, 0.5) inset;
    animation: modalSlideIn 400ms cubic-bezier(0.34, 1.56, 0.64, 1);

    /* 珊瑚色装饰边框 */
    &::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 24px;
      padding: 2px;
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
      pointer-events: none;
    }

    @keyframes modalSlideIn {
      from {
        transform: translateY(40px) scale(0.95);
        opacity: 0;
      }
      to {
        transform: translateY(0) scale(1);
        opacity: 1;
      }
    }

    h3 {
      margin: 0 0 24px 0;
      font-size: 24px;
      color: $text-deep;
      font-weight: 900;
      text-align: center;
      background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .stats {
      margin: 18px 0;
      font-size: 16px;
      text-align: center;
      color: $text-deep;
      font-weight: 500;

      strong {
        color: $mint-core;
        font-weight: 800;
      }
    }

    .tip-container {
      margin: 24px 0;
      padding: 20px;
      background: linear-gradient(
        135deg,
        rgba($pearl, 0.8) 0%,
        rgba($mint-start, 0.6) 100%
      );
      border-left: 4px solid $coral-accent;
      border-radius: 16px;
      border: 1px solid rgba($pearl, 0.6);

      .tips-list {
        list-style: none;
        margin: 0;
        padding: 0;

        li {
          position: relative;
          padding-left: 28px;
          margin-bottom: 12px;
          font-size: 14px;
          color: $text-deep;
          line-height: 1.6;

          &::before {
            content: "•";
            position: absolute;
            left: 8px;
            top: 0;
            color: $coral-accent;
            font-size: 20px;
          }

          &:last-child {
            margin-bottom: 0;
          }
        }
      }
    }

    label {
      display: block;
      margin-bottom: 20px;
      font-size: 15px;
      color: $text-deep;
      font-weight: 600;

      input[type="text"],
      input[type="file"] {
        width: 100%;
        margin-top: 8px;
        padding: 14px 18px;
        border-radius: 16px;
        border: 1px solid rgba($pearl, 0.8);
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.9) 0%,
          rgba($mint-start, 0.7) 100%
        );
        color: $text-deep;
        font-size: 15px;
        outline: none;
        transition: all 300ms ease;
        box-shadow: inset 0 2px 8px rgba($pearl, 0.5),
          inset 0 -1px 4px rgba(5, 57, 56, 0.05);

        &:focus {
          border-color: $mint-core;
          box-shadow: 0 0 0 3px rgba($mint-core, 0.1),
            inset 0 2px 12px rgba($pearl, 0.6);
          transform: translateY(-2px);
        }

        &::placeholder {
          color: $text-muted;
        }
      }
    }

    .tip {
      margin: 12px 0;
      color: $mint-core;
      font-size: 14px;
      font-weight: 600;
      text-align: center;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 16px;
      margin-top: 32px;
      flex-wrap: wrap;

      button {
        padding: 14px 32px;
        border: none;
        border-radius: 20px;
        cursor: pointer;
        font-weight: 800;
        font-size: 15px;
        transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
        min-width: 120px;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
      }

      button:not(.cancel) {
        background: linear-gradient(
          135deg,
          $mint-core 0%,
          color.adjust($mint-core, $lightness: 10%) 100%
        );
        color: $pearl;
        box-shadow: 0 8px 24px rgba($mint-core, 0.2),
          0 2px 8px rgba($pearl, 0.5) inset;

        &:hover:not(:disabled) {
          transform: translateY(-4px) scale(1.05);
          box-shadow: 0 16px 48px rgba($mint-core, 0.3),
            0 4px 16px rgba($pearl, 0.6) inset;
        }

        &:disabled {
          opacity: 0.6;
          cursor: not-allowed;
          transform: none;
          box-shadow: 0 4px 12px rgba(5, 57, 56, 0.1),
            0 1px 4px rgba($pearl, 0.5) inset;
          background: linear-gradient(
            135deg,
            rgba($text-muted, 0.3) 0%,
            rgba($text-muted, 0.2) 100%
          );
        }
      }

      button.cancel {
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.8) 0%,
          rgba($mint-start, 0.6) 100%
        );
        border: 1px solid rgba($pearl, 0.8);
        color: $text-deep;

        &:hover {
          transform: translateY(-2px);
          background: linear-gradient(
            135deg,
            rgba($pearl, 0.9) 0%,
            rgba($mint-start, 0.7) 100%
          );
          box-shadow: 0 8px 24px rgba(5, 57, 56, 0.1),
            0 2px 8px rgba($pearl, 0.5) inset;
        }
      }
    }
  }

  /* ========== 右侧排行面板（琳奈风） ========== */
  .ranking-panel {
    width: 260px;
    padding: 20px;
    position: fixed;
    top: 80px;
    right: 20px;
    z-index: 1200;
    color: $text-deep;
    font-family: "Noto Sans SC", sans-serif;
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.95) 0%,
      rgba($mint-start, 0.9) 100%
    );
    border-radius: 20px;
    border: 1px solid rgba($pearl, 0.8);
    backdrop-filter: blur(20px);
    box-shadow: 0 20px 60px rgba(5, 57, 56, 0.12),
      0 8px 24px rgba($pearl, 0.5) inset;
    transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);

    &.collapsed {
      height: auto;
    }

    .panel-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      cursor: pointer;
      user-select: none;
      padding-bottom: 12px;
      border-bottom: 1px solid rgba($mint-core, 0.1);

      .ranking-title {
        margin: 0;
        font-size: 18px;
        font-weight: 900;
        color: $text-deep;
        background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
        -webkit-background-clip: text;
        background-clip: text;
        color: transparent;
      }

      span:not(.toggle-icon) {
        font-size: 12px;
        color: $text-muted;
        font-weight: 500;
      }

      .toggle-icon {
        font-size: 20px;
        color: $mint-core;
        width: 32px;
        height: 32px;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 50%;
        background: rgba($pearl, 0.8);
        border: 1px solid rgba($pearl, 0.6);
        transition: all 300ms ease;
      }

      &:hover {
        .toggle-icon {
          transform: rotate(90deg);
          background: $pearl;
          box-shadow: 0 4px 12px rgba($mint-core, 0.2),
            0 1px 4px rgba($pearl, 0.5) inset;
        }
      }
    }

    .ranking-list {
      list-style: none;
      padding: 0;
      margin: 16px 0 0;
      overflow-y: auto;
      max-height: 60vh;

      &::-webkit-scrollbar {
        width: 6px;
      }

      &::-webkit-scrollbar-thumb {
        background: linear-gradient(
          135deg,
          rgba($mint-core, 0.4),
          rgba($seafoam, 0.3)
        );
        border-radius: 3px;
      }

      &::-webkit-scrollbar-track {
        background: rgba($mint-start, 0.2);
        border-radius: 3px;
      }

      .ranking-item {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 12px 16px;
        margin-bottom: 10px;
        border-radius: 16px;
        cursor: default;
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.8) 0%,
          rgba($mint-start, 0.6) 100%
        );
        border: 1px solid rgba($pearl, 0.6);
        transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
        position: relative;
        overflow: hidden;

        &:hover {
          transform: translateY(-6px) scale(1.02);
          box-shadow: 0 16px 48px rgba(5, 57, 56, 0.15),
            0 4px 16px rgba($pearl, 0.5) inset;
          border-color: rgba($mint-core, 0.3);
        }

        .rank {
          width: 36px;
          text-align: center;
          font-weight: 900;
          font-size: 18px;
          color: $mint-core;
          flex-shrink: 0;
        }

        .name {
          flex: 1;
          padding: 0 12px;
          font-size: 14px;
          color: $text-deep;
          font-weight: 700;
          white-space: normal;
          word-break: break-word;
          line-height: 1.4;
        }

        .count {
          font-size: 14px;
          color: $coral-accent;
          font-weight: 800;
          min-width: 36px;
          text-align: right;
          flex-shrink: 0;
        }

        /* 排名特殊样式 */
        &.rank-1 {
          background: linear-gradient(
            135deg,
            rgba($mint-core, 0.9) 0%,
            rgba($seafoam, 0.8) 100%
          );
          border-color: rgba($mint-core, 0.5);

          .rank,
          .name,
          .count {
            color: $pearl;
          }
        }

        &.rank-2 {
          background: linear-gradient(
            135deg,
            rgba($seafoam, 0.8) 0%,
            rgba($mint-core, 0.4) 100%
          );
          border-color: rgba($seafoam, 0.5);

          .rank {
            color: $pearl;
          }
        }

        &.rank-3 {
          background: linear-gradient(
            135deg,
            rgba($pearl, 0.9) 0%,
            rgba($seafoam, 0.6) 100%
          );
          border-color: rgba($seafoam, 0.3);

          .rank {
            color: $mint-core;
          }
        }
      }
    }

    .fade-enter-active,
    .fade-leave-active {
      transition: opacity 0.3s ease, transform 0.3s ease;
    }

    .fade-enter-from,
    .fade-leave-to {
      opacity: 0;
      transform: translateY(-10px);
    }
  }
}

/* ========== 响应式设计 ========== */
@media (max-width: 1100px) {
  .gallery-container .ranking-panel {
    display: none;
  }
}

@media (max-width: 768px) {
  .gallery-container {
    padding-top: 10px;

    .section {
      padding: 40px 16px;

      .sort-controls {
        margin: 20px 0 30px;

        .sort-btn {
          padding: 12px 24px 12px 48px;
          font-size: 14px;

          &::before {
            left: 16px;
            width: 20px;
            height: 20px;
          }
        }
      }

      .gallery-grid {
        grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
        gap: 20px;
      }
    }

    .upload-btn {
      bottom: 20px;
      left: 16px;
      padding: 12px 24px;
      font-size: 14px;
    }

    .upload-modal {
      padding: 24px;
      max-width: calc(100% - 32px);

      .modal-actions {
        flex-direction: column;
        gap: 12px;

        button {
          width: 100%;
          justify-content: center;
        }
      }
    }
  }
}

@media (max-width: 480px) {
  .gallery-container .section .gallery-grid {
    grid-template-columns: 1fr;
    gap: 16px;
  }
}
</style>