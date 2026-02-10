<template>
  <div class="wiki-page">
    <!-- 背景轮播放在最底层 -->
    <div class="carousel">
      <img
        v-for="(src, idx) in randomFive"
        :key="idx"
        :src="src"
        class="carousel-image"
        :class="{ active: idx === currentIndex }"
      />
    </div>
    <header class="wiki-header">
      <div class="title">
        <h1>琳奈文本分享</h1>
        <!-- <p class="subtitle">赤痕视界，冰语刻印</p> -->
      </div>
      <div class="actions">
        <input
          v-model="search"
          class="search"
          placeholder="搜索标题或者标签..."
        />
        <button class="btn btn-new" @click="openCreate">新建词条</button>
      </div>
    </header>

    <main class="wiki-body">
      <div v-if="filteredEntries.length === 0" class="empty">
        没有找到匹配的词条 ✨
      </div>

      <ul class="entry-list">
        <li v-for="entry in filteredEntries" :key="entry.id" class="entry-card">
          <div class="entry-head">
            <div class="entry-meta">
              <div class="entry-title-wrap" @click="openDetail(entry)">
                <h2 class="entry-title">{{ entry.title }}</h2>
                <span class="entry-badge">#{{ entry.slug || "未设置" }}</span>
              </div>
              <div class="entry-info">
                <span class="meta-item">作者：{{ entry.author }}</span>
                <span class="meta-item"
                  >时间：{{ formatTime(entry.updatedAt) }}</span
                >
              </div>
            </div>

            <div class="entry-actions">
              <button
                class="like"
                :class="{ active: isLiked(entry.id) }"
                :aria-pressed="isLiked(entry.id)"
                @click.stop="toggleLike(entry.id)"
              >
                <img
                  :src="
                    isLiked(entry.id)
                      ? '/icons/heart-red-filled.svg'
                      : '/icons/heart-red-outline.svg'
                  "
                  alt="like"
                />
                <span class="like-count">{{ entry.likes }}</span>
              </button>
              <div class="edit-delete" v-if="canEdit(entry.id)">
                <button class="small" @click="openEdit(entry)">编辑</button>
                <button class="small danger" @click="remove(entry.id)">
                  删除
                </button>
              </div>
            </div>
          </div>
        </li>
      </ul>
    </main>

    <!-- Edit/Create Modal -->
    <transition name="fade-zoom">
      <div class="modal-overlay" v-if="showModal">
        <div class="modal">
          <header class="modal-header">
            <h3>{{ editing ? "编辑词条" : "新建词条" }}</h3>
            <button class="close" @click="closeModal">✕</button>
          </header>
          <section class="modal-body">
            <label>
              标题
              <input v-model="form.title" placeholder="输入标题" />
            </label>

            <label>
              词条（短标签）
              <input
                v-model="form.slug"
                placeholder="比如：彩蛋、考据、点位等等"
              />
            </label>

            <label>
              作者
              <input v-model="form.author" placeholder="作者昵称" />
            </label>

            <label>
              内容
              <textarea
                v-model="form.content"
                rows="8"
                placeholder="在这里输入词条内容"
              ></textarea>
            </label>
          </section>
          <footer class="modal-footer">
            <button class="btn ghost" @click="closeModal">取消</button>
            <button class="btn" @click="submit">
              {{ editing ? "保存" : "创建" }}
            </button>
          </footer>
        </div>
      </div>
    </transition>

    <!-- Detail Modal -->
    <transition name="fade-zoom">
      <div class="modal-overlay" v-if="detailEntry">
        <div class="modal detail-modal">
          <header class="modal-header">
            <h3>{{ detailEntry.title }}</h3>
            <button class="close" @click="detailEntry = null">✕</button>
          </header>
          <section class="modal-body">
            <div class="detail-content">{{ detailEntry.content }}</div>
          </section>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed, onMounted, onUnmounted } from "vue";
import { ElMessage } from "element-plus";
import {
  getWikiList,
  createWiki,
  updateWiki,
  deleteWiki,
  likeWiki,
} from "@/api/modules/wiki";

// 本地存储自己创建的词条 ID
const LS_MY_WIKI_IDS = "yuzuriha:wiki:my_ids";
const myWikiIds: string[] = JSON.parse(
  localStorage.getItem(LS_MY_WIKI_IDS) || "[]"
);
const markAsMine = (id: string | number) => {
  if (!myWikiIds.includes(String(id))) {
    myWikiIds.push(String(id));
    localStorage.setItem(LS_MY_WIKI_IDS, JSON.stringify(myWikiIds));
  }
};
const canEdit = (id: string | number) => myWikiIds.includes(String(id));

// 数据状态
const entries = ref<any[]>([]);

// 本地存储键
const LS_LIKED_IDS = "yuzuriha:wiki:liked_ids";
// 从 localStorage 读取已点赞 id 列表（字符串形式）
const likedIds = ref<string[]>(
  JSON.parse(localStorage.getItem(LS_LIKED_IDS) || "[]")
);

const showModal = ref(false);
const editing = ref(false);
const editingId = ref<string | number | null>(null);
const detailEntry = ref<any>(null);
const form = reactive({ title: "", slug: "", author: "", content: "" });
const search = ref("");

// 时间格式化
function formatTime(ts: string | number | null | undefined) {
  if (!ts) return "未知时间";
  const date = new Date(ts);
  if (isNaN(date.getTime())) return "未知时间";
  return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(
    2,
    "0"
  )}-${String(date.getDate()).padStart(2, "0")}`;
}

// 加载词条列表
async function loadEntries() {
  try {
    const res: any = await getWikiList();
    entries.value = res.data.map((e: any) => ({
      ...e,
      createdAt: e.createdAt || e.created_at,
      updatedAt: e.updatedAt || e.updated_at,
    }));
  } catch (err) {
    console.error(err);
    ElMessage.error("加载词条失败");
  }
}

// 打开/关闭弹窗
function openCreate() {
  editing.value = false;
  editingId.value = null;
  form.title = "";
  form.slug = "";

  form.content = "";
  showModal.value = true;
}
function openEdit(entry: any) {
  if (!canEdit(entry.id)) {
    ElMessage.warning("只有创建者可以编辑");
    return;
  }
  editing.value = true;
  editingId.value = entry.id;
  form.title = entry.title;
  form.slug = entry.slug;
  form.author = entry.author;
  form.content = entry.content;
  showModal.value = true;
}
function closeModal() {
  showModal.value = false;
}

const canSubmit = computed(() => form.title.trim() && form.content.trim());

// 提交
async function submit() {
  if (!canSubmit.value) {
    ElMessage.warning("请填写标题和内容");
    return;
  }
  const payload = {
    title: form.title.trim(),
    author: form.author.trim() || "匿名",
    content: form.content.trim(),
    slug: null,
  };
  if (form.slug.trim()) payload.slug = form.slug.trim();
  try {
    if (editing.value && editingId.value) {
      await updateWiki(editingId.value, payload);
      ElMessage.success("编辑成功");
    } else {
      const res: any = await createWiki(payload);
      markAsMine(res.data.id);
      editingId.value = res.data.id;
      ElMessage.success("创建成功");
    }
    showModal.value = false;
    loadEntries();
  } catch (err) {
    console.error(err);
    ElMessage.error("提交失败");
  }
}

// 删除
async function remove(id: string | number) {
  if (!canEdit(id)) {
    ElMessage.warning("只有创建者可以删除");
    return;
  }
  if (!confirm("确认删除该词条？此操作不可撤销")) return;
  try {
    await deleteWiki(id);
    const index = myWikiIds.indexOf(String(id));
    if (index !== -1) myWikiIds.splice(index, 1);
    localStorage.setItem(LS_MY_WIKI_IDS, JSON.stringify(myWikiIds));
    ElMessage.success("删除成功");
    loadEntries();
  } catch (err) {
    console.error(err);
    ElMessage.error("删除失败");
  }
}

// 点赞
function persistLikedIds() {
  try {
    localStorage.setItem(LS_LIKED_IDS, JSON.stringify(likedIds.value));
  } catch (e) {
    console.warn("保存 likedIds 失败", e);
  }
}

// 判断是否已点赞（供模板绑定 class/aria-pressed）
function isLiked(id: string | number) {
  return likedIds.value.includes(String(id));
}

// 点赞 / 取消点赞（乐观更新，本地仅存 id，点赞数使用 entry.likes）
async function toggleLike(id: string | number) {
  const entry = entries.value.find((e) => e.id === id);
  if (!entry) return;

  const idStr = String(id);
  const wasLiked = likedIds.value.includes(idStr);

  // 乐观更新 UI（立即反映）
  if (wasLiked) {
    // 取消点赞：保证不低于 0
    entry.likes = Math.max(0, (entry.likes || 0) - 1);
    likedIds.value = likedIds.value.filter((x) => x !== idStr);
  } else {
    // 点赞
    entry.likes = (entry.likes || 0) + 1;
    likedIds.value.push(idStr);
  }
  persistLikedIds();

  try {
    // 调用后端（action: 'like' | 'unlike' | 'toggle'）
    // 我们明确传 'like' 或 'unlike'
    const action = wasLiked ? "unlike" : "like";
    await likeWiki(id, action);

    // 可选：如果后端在响应中返回了最新的 likes 数（res.data.likes），
    // 你可以在这里用后端值覆盖本地（示例注释）
    // const res = await likeWiki(id, action)
    // if (res?.data?.likes !== undefined) entry.likes = res.data.likes
  } catch (err) {
    // 出错则回滚乐观更新
    console.error("toggleLike error", err);
    if (wasLiked) {
      // 取消点赞失败 -> 重新标记为已点赞
      entry.likes = (entry.likes || 0) + 1;
      if (!likedIds.value.includes(idStr)) likedIds.value.push(idStr);
    } else {
      // 点赞失败 -> 取消之前增加的 count
      entry.likes = Math.max(0, (entry.likes || 0) - 1);
      likedIds.value = likedIds.value.filter((x) => x !== idStr);
    }
    persistLikedIds();
    ElMessage.error("点赞失败，请稍后重试");
  }
}

// 详情弹窗
async function openDetail(entry: any) {
  detailEntry.value = entry;
}

// 搜索过滤
const filteredEntries = computed(() => {
  const q = String(search.value || "")
    .trim()
    .toLowerCase();
  let list = entries.value;

  // 搜索过滤
  if (q) {
    list = list.filter(
      (e) =>
        (e.title || "").toLowerCase().includes(q) ||
        (e.slug || "").toLowerCase().includes(q)
    );
  }

  // 按点赞数排序（默认降序：点赞多的在前）
  return [...list].sort((a, b) => (b.likes || 0) - (a.likes || 0));
});

// 1. 分别导入两套图
const pcModules = import.meta.glob("@/assets/images1/*.{jpg,png,jpeg,webp}", {
  eager: true,
});
const mobileModules = import.meta.glob(
  "@/assets/images2/*.{jpg,png,jpeg,webp}",
  { eager: true }
);

const pcSrcs: string[] = Object.values(pcModules).map((m: any) => m.default);
const mobileSrcs: string[] = Object.values(mobileModules).map(
  (m: any) => m.default
);

// 洗牌函数
function shuffle<T>(arr: T[]): T[] {
  const a = arr.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

const randomFive = ref<string[]>([]);
const currentIndex = ref(0);
let timer: number;

function pickImages() {
  const isMobile = window.innerWidth < 768;
  const all = isMobile ? mobileSrcs : pcSrcs;
  randomFive.value = shuffle(all).slice(0, 5);
}

onMounted(() => {
  loadEntries();
  pickImages(); // 首次判断
  // 监听窗口大小变化
  window.addEventListener("resize", pickImages);

  // 轮播
  timer = window.setInterval(() => {
    if (randomFive.value.length > 0) {
      currentIndex.value = (currentIndex.value + 1) % randomFive.value.length;
    }
  }, 5000);
});

onUnmounted(() => {
  clearInterval(timer);
  window.removeEventListener("resize", pickImages);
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

/* 整体页面 */
.wiki-page {
  min-height: 100vh;
  color: $text-deep;
  padding: 20px;
  box-sizing: border-box;
  padding-top: 84px;
  background: linear-gradient(180deg, $mint-start 0%, $mint-end 100%);
  font-family: "Noto Sans SC", "PingFang SC", "Inter", system-ui, -apple-system,
    "Segoe UI", Roboto, Arial;
  -webkit-font-smoothing: antialiased;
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
}

/* 背景轮播 */
.wiki-page .carousel {
  position: absolute;
  inset: 0;
  z-index: -9;
  pointer-events: none;
  opacity: 0.1;
  mix-blend-mode: multiply;

  &::before {
    content: "";
    position: absolute;
    inset: 0;
    background: linear-gradient(
      180deg,
      rgba($mint-end, 0.7) 0%,
      transparent 100%
    );
    z-index: 1;
    pointer-events: none;
  }

  .carousel-image {
    position: absolute;
    width: 100%;
    height: 100%;
    object-fit: cover;
    opacity: 0;
    transition: opacity 1s ease;
    filter: blur(4px) saturate(0.8) brightness(1.1);

    &.active {
      opacity: 1;
    }
  }
}

/* 头部（珠光玻璃质感） */
.wiki-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
  padding: 24px;
  background: linear-gradient(
    135deg,
    rgba($pearl, 0.95) 0%,
    rgba($mint-start, 0.8) 100%
  );
  border-radius: 24px;
  box-shadow: 0 12px 48px rgba(5, 57, 56, 0.12),
    0 4px 16px rgba($pearl, 0.5) inset;
  flex-wrap: wrap;
  border: 1px solid rgba($pearl, 0.8);
  position: relative;
  margin-bottom: 28px;
  overflow: hidden;

  /* 珊瑚色装饰线 */
  &::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 3px;
    background: linear-gradient(
      90deg,
      $coral-accent 0%,
      #ffe8f0 50%,
      $coral-accent 100%
    );
    border-radius: 2px;
  }

  .title {
    display: flex;
    flex-direction: column;
    gap: 8px;

    h1 {
      margin: 0;
      font-size: 28px;
      background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      font-weight: 900;
      letter-spacing: 0.3px;
      text-shadow: 0 2px 4px rgba($pearl, 0.5);
    }

    .subtitle {
      font-size: 16px;
      color: $text-muted;
      font-weight: 600;
      letter-spacing: 1px;
    }
  }

  .actions {
    display: flex;
    gap: 16px;
    align-items: center;
    flex-wrap: wrap;

    @media (max-width: 768px) {
      width: 100%;
      justify-content: space-between;
    }
  }

  .search {
    padding: 12px 20px;
    border-radius: 20px;
    border: 1px solid rgba($pearl, 0.8);
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.9) 0%,
      rgba($mint-start, 0.7) 100%
    );
    color: $text-deep;
    font-size: 15px;
    width: 280px;
    box-shadow: inset 0 2px 8px rgba($pearl, 0.5),
      inset 0 -1px 4px rgba(5, 57, 56, 0.05);
    transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);

    &::placeholder {
      color: $text-muted;
    }

    &:focus {
      border-color: $mint-core;
      box-shadow: 0 0 0 3px rgba($mint-core, 0.1),
        inset 0 2px 12px rgba($pearl, 0.6);
      outline: none;
      transform: translateY(-2px);
      width: 320px;
    }

    @media (max-width: 768px) {
      width: 100%;

      &:focus {
        width: 100%;
      }
    }
  }

  .btn-new {
    background: linear-gradient(
      135deg,
      $mint-core 0%,
      color.adjust($mint-core, $lightness: 10%) 100%
    );
    color: $pearl;
    border: none;
    border-radius: 20px;
    padding: 12px 28px;
    font-size: 16px;
    font-weight: 800;
    cursor: pointer;
    box-shadow: 0 8px 24px rgba($mint-core, 0.2),
      0 2px 8px rgba($pearl, 0.5) inset;
    transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
    display: flex;
    align-items: center;
    gap: 8px;

    &:hover {
      transform: translateY(-4px) scale(1.05);
      box-shadow: 0 16px 48px rgba($mint-core, 0.3),
        0 4px 16px rgba($pearl, 0.6) inset;
    }

    &:active {
      transform: translateY(-1px) scale(1.02);
    }
  }
}

/* 正文与条目列表 */
.wiki-body {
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
    border-radius: 20px;
    border: 2px dashed rgba($mint-core, 0.3);
    margin: 20px 0;
  }

  .entry-list {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    gap: 24px;
  }

  .entry-card {
  
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.95) 0%,
      rgba($mint-start, 0.8) 100%
    );
    border-radius: 24px;
    padding: 28px;
    box-shadow: 0 8px 32px rgba(5, 57, 56, 0.12),
      0 4px 16px rgba($pearl, 0.5) inset;
    transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
    border: 1px solid rgba($pearl, 0.8);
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
    }

    .entry-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 24px;
      flex-wrap: wrap;

      .entry-meta {
        flex: 1;
        min-width: 0;

        .entry-title-wrap {
          display: flex;
          align-items: center;
          gap: 16px;
          margin-bottom: 16px;
          flex-wrap: wrap;
            cursor: pointer;
        }

        .entry-title {
          font-size: 22px;
          margin: 0;
          color: $text-deep;
          font-weight: 900;
          line-height: 1.3;
          background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
          -webkit-background-clip: text;
          background-clip: text;
          color: transparent;
          transition: all 300ms ease;

          @media (max-width: 768px) {
            font-size: 20px;
          }
        }

        .entry-badge {
          display: inline-block;
          padding: 6px 16px;
          border-radius: 30px;
          background: linear-gradient(
            135deg,
            rgba($coral-accent, 0.1) 0%,
            rgba($coral-accent, 0.05) 100%
          );
          color: $coral-accent;
          font-size: 14px;
          font-weight: 700;
          border: 1px solid rgba($coral-accent, 0.2);
          box-shadow: 0 2px 8px rgba(5, 57, 56, 0.05),
            inset 0 1px 4px rgba($pearl, 0.3);
        }

        .entry-info {
          display: flex;
          flex-wrap: wrap;
          gap: 16px;
          margin-top: 8px;

          .meta-item {
            font-size: 14px;
            color: $text-muted;
            background: linear-gradient(
              135deg,
              rgba($pearl, 0.8) 0%,
              rgba($mint-start, 0.6) 100%
            );
            border-radius: 20px;
            padding: 8px 16px;
            border: 1px solid rgba($pearl, 0.8);
            font-weight: 600;
            box-shadow: 0 2px 8px rgba(5, 57, 56, 0.05),
              inset 0 1px 4px rgba($pearl, 0.3);
          }
        }
      }

      .entry-actions {
        display: flex;
        gap: 16px;
        align-items: center;
        flex-wrap: wrap;

        .like {
          background: linear-gradient(
            135deg,
            rgba($pearl, 0.9) 0%,
            rgba($mint-start, 0.7) 100%
          );
          border: 1px solid rgba($pearl, 0.8);
          display: flex;
          align-items: center;
          gap: 8px;
          cursor: pointer;
          transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
          padding: 10px 16px;
          border-radius: 20px;
          box-shadow: 0 4px 16px rgba(5, 57, 56, 0.1),
            0 2px 8px rgba($pearl, 0.5) inset;

          img {
            width: 24px;
            height: 24px;
            transition: all 300ms ease;
          }

          .like-count {
            font-size: 16px;
            color: $text-deep;
            font-weight: 800;
          }

          &:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 8px 28px rgba(5, 57, 56, 0.15),
              0 4px 16px rgba($pearl, 0.6) inset;
          }

          &.active {
            background: linear-gradient(
              135deg,
              rgba($coral-accent, 0.9) 0%,
              color.adjust($coral-accent, $lightness: 10%) 100%
            );
            border-color: rgba($coral-accent, 0.5);

            .like-count {
              color: $pearl;
            }
          }
        }

        .edit-delete {
          display: flex;
          gap: 12px;

          @media (max-width: 480px) {
            width: 100%;
            justify-content: space-between;
          }
        }

        .small {
          padding: 10px 20px;
          border-radius: 20px;
          background: linear-gradient(
            135deg,
            rgba($pearl, 0.9) 0%,
            rgba($mint-start, 0.7) 100%
          );
          border: 1px solid rgba($pearl, 0.8);
          color: $text-deep;
          font-size: 14px;
          font-weight: 700;
          cursor: pointer;
          transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
          box-shadow: 0 4px 16px rgba(5, 57, 56, 0.1),
            0 2px 8px rgba($pearl, 0.5) inset;

          &:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 24px rgba(5, 57, 56, 0.15),
              0 4px 16px rgba($pearl, 0.6) inset;
          }

          &.danger {
            background: linear-gradient(
              135deg,
              rgba(228, 92, 92, 0.9) 0%,
              rgba(228, 92, 92, 0.7) 100%
            );
            color: $pearl;
            border-color: rgba(228, 92, 92, 0.5);

            &:hover {
              background: linear-gradient(
                135deg,
                rgba(228, 92, 92, 1) 0%,
                rgba(228, 92, 92, 0.8) 100%
              );
            }
          }
        }
      }
    }
  }
}

/* 模态框 / 覆盖层（珠光玻璃） */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba($mint-start, 0.6);
  backdrop-filter: blur(2px);
  -webkit-backdrop-filter: blur(20px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  animation: overlayFadeIn 300ms ease;

  @keyframes overlayFadeIn {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }

  .modal {
    width: min(720px, 94%);
    max-height: 90vh;
    overflow-y: auto;
    background: linear-gradient(
      135deg,
      rgba($pearl, 0.95) 0%,
      rgba($mint-start, 0.9) 100%
    );

    border-radius: 24px;
    padding: 32px;
    box-shadow: 0 32px 96px rgba(5, 57, 56, 0.15),
      0 8px 32px rgba($pearl, 0.5) inset;
    border: 1px solid rgba($pearl, 0.8);
    animation: modalSlideIn 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
    position: relative;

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

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 24px;
      border-bottom: 1px solid rgba($mint-core, 0.1);
      margin-bottom: 24px;
      h3 {
        margin: 0;
        font-size: 24px;
        background: linear-gradient(135deg, $text-deep 0%, $mint-core 100%);
        -webkit-background-clip: text;
        background-clip: text;
        color: transparent;
        font-weight: 900;
      }

      .close {
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.9) 0%,
          rgba($mint-start, 0.7) 100%
        );
        border: 1px solid rgba($pearl, 0.8);
        font-size: 20px;
        color: $text-deep;
        cursor: pointer;
        width: 44px;
        height: 44px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: all 300ms ease;

        &:hover {
          transform: rotate(90deg) scale(1.1);
          background: $pearl;
          box-shadow: 0 8px 24px rgba(5, 57, 56, 0.15),
            0 2px 8px rgba($pearl, 0.5) inset;
        }
      }
    }

    .modal-body {
      color: $text-deep;
      font-size: 16px;
      line-height: 1.6;
      display: flex;
      flex-direction: column;
      gap: 24px;

      .detail-content {
        white-space: pre-wrap;
        color: $text-deep;
        line-height: 1.8;
        padding: 24px;
        background: linear-gradient(
          135deg,
          rgba($pearl, 0.8) 0%,
          rgba($mint-start, 0.6) 100%
        );
        border-radius: 20px;
        border: 1px solid rgba($pearl, 0.8);
      }

      label {
        display: flex;
        flex-direction: column;
        gap: 12px;
        font-weight: 600;
        color: $text-deep;

        input,
        textarea {
          background: linear-gradient(
            135deg,
            rgba($pearl, 0.9) 0%,
            rgba($mint-start, 0.7) 100%
          );
          color: $text-deep;
          border: 1px solid rgba($pearl, 0.8);
          border-radius: 16px;
          padding: 16px 20px;
          font-size: 15px;
          transition: all 300ms ease;
          box-shadow: inset 0 2px 8px rgba($pearl, 0.5),
            inset 0 -1px 4px rgba(5, 57, 56, 0.05);

          &::placeholder {
            color: $text-muted;
          }

          &:focus {
            border-color: $mint-core;
            box-shadow: 0 0 0 3px rgba($mint-core, 0.1),
              inset 0 2px 12px rgba($pearl, 0.6);
            outline: none;
            transform: translateY(-2px);
          }
        }

        textarea {
          min-height: 200px;
          resize: vertical;
          font-family: inherit;
        }
      }
    }

    .modal-footer {
      display: flex;
      justify-content: flex-end;
      gap: 16px;
      margin-top: 32px;
      padding-top: 24px;
      border-top: 1px solid rgba($mint-core, 0.1);

      .btn {
        padding: 14px 32px;
        border-radius: 20px;
        border: none;
        font-weight: 800;
        font-size: 16px;
        cursor: pointer;
        transition: all 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
        min-width: 120px;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
      }

      .btn.ghost {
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

      .btn:not(.ghost) {
        background: linear-gradient(
          135deg,
          $mint-core 0%,
          color.adjust($mint-core, $lightness: 10%) 100%
        );
        color: $pearl;
        box-shadow: 0 8px 24px rgba($mint-core, 0.2),
          0 2px 8px rgba($pearl, 0.5) inset;

        &:hover {
          transform: translateY(-4px) scale(1.05);
          box-shadow: 0 16px 48px rgba($mint-core, 0.3),
            0 4px 16px rgba($pearl, 0.6) inset;
        }
      }
    }
  }

  .detail-modal {
    max-width: 800px;

    .modal-body {
      padding: 0;
    }
  }
}

/* 进入/离开动画类 */
.fade-zoom-enter-active,
.fade-zoom-leave-active {
  transition: all 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
}

.fade-zoom-enter-from,
.fade-zoom-leave-to {
  opacity: 0;
  transform: scale(0.95);
}

/* 响应式：移动端调整 */
@media (max-width: 768px) {
  .wiki-page {
    padding: 16px;
    padding-top: 72px;
  }

  .wiki-header {
    padding: 20px;
    border-radius: 20px;
    flex-direction: column;
    align-items: stretch;
    gap: 20px;

    .title h1 {
      font-size: 24px;
    }

    .actions {
      flex-direction: column;
      align-items: stretch;
    }
  }

  .entry-card {
    padding: 20px;
    border-radius: 20px;

    .entry-head {
      flex-direction: column;
      align-items: stretch;
      gap: 20px;

      .entry-actions {
        justify-content: space-between;
      }
    }
  }

  .modal {
    padding: 24px;
    border-radius: 20px;
  }
}

@media (max-width: 480px) {
  .wiki-header .title h1 {
    font-size: 22px;
  }

  .entry-card .entry-meta .entry-title {
    font-size: 18px;
  }

  .modal-footer {
    flex-direction: column;

    .btn {
      width: 100%;
      justify-content: center;
    }
  }
}
</style>