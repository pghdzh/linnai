<template>
  <div class="yuzuki-resources">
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
    <header class="hero">
      <div class="hero-inner">
        <h1>资源分享</h1>
        <p class="subtitle">可自由上传关于琳奈的相关链接</p>
      </div>
    </header>

    <main class="container">
      <section class="uploader" :class="{ collapsed: uploaderCollapsed }">
        <div class="uploader-head">
          <button
            class="toggle"
            @click="toggleUploader"
            :aria-expanded="!uploaderCollapsed"
          >
            <span v-if="uploaderCollapsed">展开上传区</span>
            <span v-else>收起上传区</span>
          </button>
        </div>

        <form
          @submit.prevent="addResource"
          class="upload-form"
          :aria-hidden="uploaderCollapsed"
        >
          <div class="row">
            <input
              v-model="form.title"
              type="text"
              placeholder="标题（必填，如果有解压码之类的也写这里吧）"
              aria-label="标题"
            />
            <input
              v-model="form.type"
              type="text"
              placeholder="链接类型(网页链接、b站视频、网盘链接等等)"
              aria-label="来源"
            />
          </div>

          <div class="row">
            <input
              v-model="form.uploader"
              type="text"
              placeholder="上传人（可选）"
              aria-label="上传人"
            />
            <input
              v-model="form.link"
              type="url"
              placeholder="链接(只输入网址不能有中文)"
              aria-label="链接"
            />
          </div>

          <div class="actions">
            <button type="submit" class="btn primary">上传</button>
          </div>
        </form>
      </section>

      <section class="list">
        <div class="list-header">
          <h2>资源列表（{{ resources.length }}）</h2>
          <div class="sort">
            <label>
              排序：
              <select v-model="sortBy">
                <option value="time">按时间（新→旧）</option>
                <option value="likes">按点赞（高→低）</option>
              </select>
            </label>
          </div>
        </div>

        <ul class="items">
          <li v-for="item in sortedResources" :key="item.id" class="item">
            <a
              :href="item.link"
              target="_blank"
              rel="noopener noreferrer"
              class="title"
              >{{ item.title }}</a
            >

            <div class="meta">
              <div class="left">
                <span class="uploader">{{ item.uploader || "匿名" }}</span>
                <span class="dot">•</span>
                <time :datetime="item.time">{{ formatTime(item.time) }}</time>
              </div>

              <div class="right">
                <button
                  @click.prevent="handleLike(item)"
                  :aria-pressed="likedIds.has(String(item.id))"
                  class="like-btn"
                  :class="{ active: likedIds.has(String(item.id)) }"
                >
                  <img
                    :src="
                      likedIds.has(String(item.id))
                        ? '/icons/heart-red-filled.svg'
                        : '/icons/heart-red-outline.svg'
                    "
                    class="heart-icon"
                    alt="heart"
                  />
                  <span class="count">{{ item.likes }}</span>
                </button>

                <span class="badge">{{ item.type }}</span>
              </div>
            </div>
          </li>
        </ul>

        <p v-if="resources.length === 0" class="empty">
          目前没有资源，快来上传第一条吧！
        </p>
      </section>
    </main>

    <footer class="foot">提示：点击标题将直接跳转</footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from "vue";
// 如果你的工程使用 ts 路径别名 @ 指向 src，可以用 '@/api/resource'，否则根据实际路径调整
import {
  getResourceList,
  createResource,
  likeResource,
} from "@/api/modules/resource";
import { ElMessage } from "element-plus";

interface Resource {
  id: number | string;
  title: string;
  uploader?: string;
  time: string; // ISO 或 created_at
  likes: number;
  link: string;
  type: string;
  role_key?: string;
}

const STORAGE_KEY = "fll_resources_v1";
const DEFAULT_ROLE = "linnai";

const form = ref<{
  title: string;
  uploader: string;
  link: string;
  type: string;
}>({
  title: "",
  uploader: "",
  link: "",
  type: "",
});

const resources = ref<Resource[]>([]);
const likedIds = ref(new Set<string>());
const sortBy = ref<"time" | "likes">("time");
const uploaderCollapsed = ref(false);

function mapServerToLocal(row: any): Resource {
  return {
    id: row.id,
    title: row.title,
    uploader: row.uploader || "匿名",
    time: row.created_at || row.time || new Date().toISOString(),
    likes: row.likes ?? 0,
    link: row.link,
    type: row.storage_type || row.type || "other",
    role_key: row.role_key,
  };
}

async function loadResources() {
  try {
    // 尝试从后端拉取（分页可扩展，这里一次拉足够 demo）
    const res: any = await getResourceList({
      role_key: DEFAULT_ROLE,
      page: 1,
      pageSize: 100,
    });
    if (res && res.success && Array.isArray(res.data)) {
      resources.value = res.data.map(mapServerToLocal);
      // 可恢复本地点赞状态（仅 UI 记忆）
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        try {
          const parsed = JSON.parse(raw);
          if (parsed.liked && Array.isArray(parsed.liked)) {
            parsed.liked.forEach((id: string) => likedIds.value.add(id));
          }
        } catch (e) {
          /* ignore */
        }
      }
      return;
    }
  } catch (err) {
    console.warn("拉取资源失败，使用本地缓存", err);
  }
  // 回退：本地缓存（仅恢复点赞状态）
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (parsed.liked && Array.isArray(parsed.liked)) {
        parsed.liked.forEach((id: string) => likedIds.value.add(id));
      }
    }
  } catch (e) {
    console.warn("本地加载失败", e);
  }
}

function saveLocalCache() {
  try {
    const liked = Array.from(likedIds.value);
    localStorage.setItem(STORAGE_KEY, JSON.stringify({ liked }));
  } catch (e) {
    console.warn("保存本地缓存失败", e);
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
  loadResources();
  Imgtimer = window.setInterval(() => {
    currentIndex.value =
      (currentIndex.value + 1) % Math.max(1, randomFive.value.length);
  }, 5200);
  uploaderCollapsed.value = window.innerWidth <= 640;
});
function toggleUploader() {
  uploaderCollapsed.value = !uploaderCollapsed.value;
}
onBeforeUnmount(() => {
  if (Imgtimer) clearInterval(Imgtimer);
});

async function addResource() {
  const t = form.value.title.trim();
  const l = form.value.link.trim();
  if (!form.value.title.trim() || !form.value.link.trim()) {
    return ElMessage.warning("请填写完整信息");
  }
  if (!/^https?:\/\//i.test(l)) {
    return ElMessage.error("请输入正确的链接(https开头)");
  }
  // 尝试调用后端接口
  try {
    const payload = {
      title: t,
      uploader: form.value.uploader.trim() || "匿名",
      link: l,
      storage_type: form.value.type,
      role_key: DEFAULT_ROLE,
    };
    const res: any = await createResource(payload);
    if (res && res.success && res.data) {
      const added = mapServerToLocal(res.data);
      resources.value.unshift(added);
      // 自动展开到顶部展示（可选）
      saveLocalCache();
      resetForm();
      ElMessage.success("上传成功");
      return;
    }
    ElMessage.error("上传失败");
  } catch (err) {
    console.warn("创建资源失败", err);
  }
}

function resetForm() {
  form.value.title = "";
  form.value.uploader = "";
  form.value.link = "";
  form.value.type = "";
}

async function handleLike(item: Resource) {
  // UI 乐观更新
  const id = item.id;
  const wasLiked = likedIds.value.has(String(id));
  if (wasLiked) {
    likedIds.value.delete(String(id));
    item.likes = Math.max(0, item.likes - 1);
  } else {
    likedIds.value.add(String(id));
    item.likes++;
  }
  saveLocalCache();

  // 同步后端（不依赖返回值进行 UI 回滚，简单处理：若失败则回退）
  try {
    const action = wasLiked ? "unlike" : "like";
    const res: any = await likeResource(id, action);
    if (
      res &&
      res.success &&
      res.data &&
      typeof res.data.likes !== "undefined"
    ) {
      item.likes = res.data.likes;
    }
  } catch (err) {
    console.warn("点赞接口调用失败，回滚本地状态", err);
    // 回滚
    if (wasLiked) {
      // 本来是已赞，取消失败 -> 重新添加
      likedIds.value.add(String(id));
      item.likes++;
    } else {
      likedIds.value.delete(String(id));
      item.likes = Math.max(0, item.likes - 1);
    }
    saveLocalCache();
  }
}

const sortedResources = computed(() => {
  const arr = [...resources.value];
  if (sortBy.value === "time") {
    arr.sort((a, b) => +new Date(b.time) - +new Date(a.time));
  } else {
    arr.sort((a, b) => b.likes - a.likes);
  }
  return arr;
});

function formatTime(iso: string) {
  try {
    const d = new Date(iso);
    return new Intl.DateTimeFormat("zh-CN", {
      month: "2-digit",
      day: "2-digit",
      hour: "2-digit",
      minute: "2-digit",
    }).format(d);
  } catch (e) {
    return iso;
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

/* 全局基底（琳奈风 - 明亮薄荷主题） */
.yuzuki-resources {
  color: $text-deep;
  display: flex;
  flex-direction: column;
  padding-top: 64px;
  font-family: "Noto Sans SC", "PingFang SC", "Inter", system-ui, sans-serif;
  -webkit-font-smoothing: antialiased;
 
  min-height: 100vh;
  position: relative;
  overflow: hidden;


}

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
    transform: scale(1.02);

    &.active {
      opacity: 1;
      transform: scale(1);
    }
  }
}

.carousel2 {
  display: none;
}

/* hero（顶部标题区） */
.hero {
  padding: 28px 20px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.95) 0%,
    rgba($mint-start, 0.8) 100%
  );
  border-bottom: 1px solid rgba($pearl, 0.8);
  z-index: 6;
  position: relative;
  box-shadow: 
    0 4px 24px rgba(5, 57, 56, 0.08),
    0 2px 8px rgba($pearl, 0.5) inset;

  .hero-inner {
    max-width: 1100px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }

  h1 {
    margin: 0;
    font-size: 28px;
    font-weight: 900;
    background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    letter-spacing: 0.5px;
    text-shadow: 0 2px 4px rgba($pearl, 0.5);
  }

  .subtitle {
    margin-top: 8px;
    color: $text-muted;
    font-size: 16px;
    font-weight: 500;
  }
}

/* 主容器 */
.container {
  max-width: 1100px;
  margin: 28px auto;
  padding: 0 20px;
  width: 100%;
  box-sizing: border-box;
  z-index: 8;
  position: relative;
}

/* uploader 卡片（琳奈风格） */
.uploader {
  border-radius: 20px;
  padding: 0;
  box-shadow: 
    0 12px 48px rgba(5, 57, 56, 0.12),
    0 4px 16px rgba($pearl, 0.5) inset;
  border: 1px solid rgba($pearl, 0.8);
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.95) 0%,
    rgba($mint-start, 0.8) 100%
  );
  overflow: hidden;
  transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);

  .uploader-head {
    display: flex;
    justify-content: center;
    padding: 16px;
    background: linear-gradient(
      135deg,
      rgba($mint-core, 0.1) 0%,
      rgba($seafoam, 0.05) 100%
    );
    border-bottom: 1px solid rgba($pearl, 0.5);
  }

  .toggle {
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.9) 0%,
      rgba($mint-start, 0.7) 100%
    );
    border: 1px solid rgba($pearl, 0.8);
    color: $text-deep;
    padding: 10px 24px;
    border-radius: 30px;
    cursor: pointer;
    font-weight: 700;
    font-size: 14px;
    box-shadow: 
      0 4px 16px rgba(5, 57, 56, 0.1),
      0 2px 8px rgba($pearl, 0.5) inset;
    transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
    display: flex;
    align-items: center;
    gap: 8px;

    &:hover {
      transform: translateY(-3px);
      box-shadow: 
        0 8px 28px rgba(5, 57, 56, 0.15),
        0 4px 16px rgba($pearl, 0.6) inset;
      background: linear-gradient(
        135deg,
        rgba($pearl, 0.95) 0%,
        rgba($mint-start, 0.8) 100%
      );
    }

    &:active {
      transform: translateY(-1px);
    }
  }

  .upload-form {
    padding: 28px;
    transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
    max-height: 1200px;
    opacity: 1;

    .row {
      display: flex;
      gap: 16px;
      margin-bottom: 20px;
      align-items: center;

      input,
      select,
      textarea {
        flex: 1 1 0;
        padding: 16px 20px;
        border-radius: 16px;
        border: 1px solid rgba($pearl, 0.8);
        font-size: 15px;
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.9) 0%,
          rgba($mint-start, 0.7) 100%
        );
        color: $text-deep;
        font-weight: 500;
        outline: none;
        transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
        box-shadow: 
          inset 0 2px 8px rgba($pearl, 0.5),
          inset 0 -1px 4px rgba(5, 57, 56, 0.05);

        &:focus {
          border-color: $mint-core;
          box-shadow: 
            0 0 0 3px rgba($mint-core, 0.1),
            inset 0 2px 12px rgba($pearl, 0.6);
          transform: translateY(-2px);
        }

        &::placeholder {
          color: $text-muted;
        }
      }

      select {
        max-width: 180px;
        appearance: none;
        background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' fill='%2359398' viewBox='0 0 16 16'%3E%3Cpath d='M7.247 11.14 2.451 5.658C1.885 5.013 2.345 4 3.204 4h9.592a1 1 0 0 1 .753 1.659l-4.796 5.48a1 1 0 0 1-1.506 0z'/%3E%3C/svg%3E");
        background-repeat: no-repeat;
        background-position: right 16px center;
        padding-right: 48px;
      }
    }

    .actions {
      display: flex;
      justify-content: center;
      gap: 16px;
      align-items: center;
      margin-top: 24px;

      .btn {
        padding: 14px 32px;
        border-radius: 20px;
        border: none;
        font-weight: 800;
        font-size: 15px;
        cursor: pointer;
        transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
        min-width: 120px;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
      }

      .btn.primary {
        background: linear-gradient(
          135deg,
          $mint-core 0%,
          color.adjust($mint-core, $lightness: 10%) 100%
        );
        color: $pearl;
        box-shadow: 
          0 8px 24px rgba($mint-core, 0.2),
          0 2px 8px rgba($pearl, 0.5) inset;

        &:hover {
          transform: translateY(-4px) scale(1.05);
          box-shadow: 
            0 16px 48px rgba($mint-core, 0.3),
            0 4px 16px rgba($pearl, 0.6) inset;
        }
      }

      .btn.secondary {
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
          box-shadow: 
            0 8px 24px rgba(5, 57, 56, 0.1),
            0 2px 8px rgba($pearl, 0.5) inset;
        }
      }

      .btn:active {
        transform: translateY(1px) scale(0.98);
      }
    }
  }

  &.collapsed {
    .upload-form {
      max-height: 0;
      padding: 0 28px;
      opacity: 0;
      overflow: hidden;
    }
  }
}

/* 资源列表区 */
.list {
  margin-top: 36px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.95) 0%,
    rgba($mint-start, 0.8) 100%
  );
  border-radius: 20px;
  padding: 28px;
  box-shadow: 
    0 12px 48px rgba(5, 57, 56, 0.12),
    0 4px 16px rgba($pearl, 0.5) inset;
  border: 1px solid rgba($pearl, 0.8);

  .list-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 28px;
    padding-bottom: 20px;
    border-bottom: 1px solid rgba($mint-core, 0.1);

    h2 {
      font-size: 22px;
      margin: 0;
      background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      font-weight: 900;
    }

    .sort {
      label {
        display: flex;
        align-items: center;
        gap: 10px;
        color: $text-deep;
        font-weight: 600;
        font-size: 14px;
      }

      select {
        padding: 10px 16px;
        border-radius: 16px;
        border: 1px solid rgba($pearl, 0.8);
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.9) 0%,
          rgba($mint-start, 0.7) 100%
        );
        color: $text-deep;
        font-weight: 500;
        outline: none;
        cursor: pointer;
        transition: all 300ms ease;
        box-shadow: 
          inset 0 2px 8px rgba($pearl, 0.5),
          inset 0 -1px 4px rgba(5, 57, 56, 0.05);

        &:focus {
          border-color: $mint-core;
          box-shadow: 
            0 0 0 3px rgba($mint-core, 0.1),
            inset 0 2px 12px rgba($pearl, 0.6);
        }
      }
    }
  }

  .items {
    list-style: none;
    padding: 0;
    margin: 0;
    max-height: 60vh;
    overflow-y: auto;
    padding-right: 8px;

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
  }

  .item {
    border-radius: 20px;
    padding: 24px;
    margin-bottom: 20px;
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.9) 0%,
      rgba($mint-start, 0.7) 100%
    );
    border: 1px solid rgba($pearl, 0.8);
    transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
    box-shadow: 
      0 6px 24px rgba(5, 57, 56, 0.1),
      0 2px 8px rgba($pearl, 0.5) inset;
    position: relative;
    overflow: hidden;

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
      -webkit-mask: 
        linear-gradient(#fff 0 0) content-box,
        linear-gradient(#fff 0 0);
      mask: 
        linear-gradient(#fff 0 0) content-box,
        linear-gradient(#fff 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
      opacity: 0;
      transition: opacity 400ms ease;
      pointer-events: none;
    }

    &:hover {
      transform: translateY(-8px);
      box-shadow: 
        0 24px 64px rgba(5, 57, 56, 0.15),
        0 8px 24px rgba($pearl, 0.6) inset;
      
      &::before {
        opacity: 1;
      }

      .title {
        color: $mint-core;
      }
    }

    .title {
      display: block;
      color: $text-deep;
      font-weight: 800;
      margin-bottom: 16px;
      font-size: 18px;
      text-decoration: none;
      transition: color 300ms ease;
      line-height: 1.5;
      position: relative;
      padding-bottom: 12px;

      &::after {
        content: "";
        position: absolute;
        bottom: 0;
        left: 0;
        width: 40px;
        height: 2px;
        background: linear-gradient(90deg, $mint-core, $seafoam);
        border-radius: 1px;
        transition: width 300ms ease;
      }

      &:hover {
        &::after {
          width: 100px;
        }
      }
    }

    .meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 14px;
      color: $text-muted;

      .left {
        display: flex;
        align-items: center;
        gap: 12px;

        .uploader {
          color: $coral-accent;
          font-weight: 700;
          padding: 4px 12px;
          background: rgba($coral-accent, 0.1);
          border-radius: 12px;
          border: 1px solid rgba($coral-accent, 0.2);
        }
        
        .dot {
          color: $seafoam;
          font-weight: 800;
        }
        
        time {
          color: $text-muted;
          font-weight: 600;
        }
      }

      .right {
        display: flex;
        align-items: center;
        gap: 16px;

        .like-btn {
          background: linear-gradient(
            135deg,
            rgba($pearl, 0.9) 0%,
            rgba($mint-start, 0.7) 100%
          );
          border: 1px solid rgba($pearl, 0.8);
          cursor: pointer;
          padding: 8px 12px;
          border-radius: 20px;
          font-weight: 800;
          display: inline-flex;
          align-items: center;
          gap: 8px;
          color: $text-deep;
          transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
          box-shadow: 
            0 4px 16px rgba(5, 57, 56, 0.1),
            0 1px 4px rgba($pearl, 0.5) inset;

          &:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 
              0 8px 28px rgba(5, 57, 56, 0.15),
              0 2px 8px rgba($pearl, 0.6) inset;
          }

          &.active {
            background: linear-gradient(
              135deg,
              rgba($coral-accent, 0.9) 0%,
              color.adjust($coral-accent, $lightness: 10%) 100%
            );
            border-color: rgba($coral-accent, 0.5);
            color: $pearl;

            .heart-icon {
              filter: brightness(0) invert(1);
            }
          }
        }

        .heart-icon {
          width: 20px;
          height: 20px;
          display: block;
          transition: all 300ms ease;
        }

        .badge {
          padding: 6px 16px;
          border-radius: 30px;
          font-size: 13px;
          font-weight: 700;
          background: linear-gradient(
            135deg,
            rgba($mint-core, 0.1) 0%,
            rgba($seafoam, 0.08) 100%
          );
          color: $mint-core;
          border: 1px solid rgba($mint-core, 0.2);
          box-shadow: 
            0 2px 8px rgba(5, 57, 56, 0.05),
            inset 0 1px 4px rgba($pearl, 0.3);
        }
      }
    }
  }

  .empty {
    text-align: center;
    color: $mint-core;
    padding: 48px 0;
    font-size: 16px;
    font-weight: 600;
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.8) 0%,
      rgba($mint-start, 0.6) 100%
    );
    border-radius: 20px;
    border: 2px dashed rgba($mint-core, 0.3);
    margin: 20px 0;
  }
}

/* 底部提示 */
.foot {
  text-align: center;
  color: $text-muted;
  font-size: 14px;
  margin: 40px 0 60px;
  padding: 16px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.9) 0%,
    rgba($mint-start, 0.7) 100%
  );
  border-radius: 20px;
  max-width: 1100px;
  margin-left: auto;
  margin-right: auto;
  width: calc(100% - 40px);
  box-shadow: 
    0 6px 24px rgba(5, 57, 56, 0.1),
    0 2px 8px rgba($pearl, 0.5) inset;
  border: 1px solid rgba($pearl, 0.8);
}

/* ========== 响应式设计 ========== */
@media (max-width: 768px) {
  .carousel1 {
    display: none;
  }
  
  .carousel2 {
    display: block;
  }

  .hero {
    padding: 20px 16px;
    
    h1 {
      font-size: 24px;
    }
    
    .subtitle {
      font-size: 14px;
    }
  }

  .container {
    padding: 0 16px;
    margin: 20px auto;
  }

  .uploader .upload-form {
    padding: 20px;
    
    .row {
      flex-direction: column;
      gap: 12px;
      
      input, select {
        width: 100%;
        max-width: none;
      }
    }
    
    .actions {
      flex-direction: column;
      
      .btn {
        width: 100%;
        justify-content: center;
      }
    }
  }

  .list {
    padding: 20px;
    
    .list-header {
      flex-direction: column;
      gap: 16px;
      align-items: stretch;
      
      h2 {
        text-align: center;
      }
      
      .sort {
        label {
          justify-content: space-between;
        }
        
        select {
          width: 100%;
        }
      }
    }
    
    .item {
      padding: 20px;
      
      .meta {
        flex-direction: column;
        gap: 16px;
        align-items: stretch;
        
        .left, .right {
          justify-content: center;
        }
      }
    }
  }
  
  .foot {
    margin: 32px 0 40px;
    width: calc(100% - 32px);
    font-size: 13px;
  }
}

@media (max-width: 480px) {
  .hero h1 {
    font-size: 20px;
  }
  
  .list .item {
    .title {
      font-size: 16px;
    }
    
    .meta {
      font-size: 12px;
    }
  }
}
</style>